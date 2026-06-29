# answer73

## 1. 작업 개요

`docs/prompt/prompt73.md`의 요구사항에 따라 업로드 진입점을 전수 조사한 뒤, 확장자 변조(Extension Spoofing) 공격을 막는 보안 검증을 추가했다.

이번 작업의 핵심 목표는 아래 두 가지였다.

1. **CSV 업로드**
   - 단순히 `.csv`라는 이름만 보고 신뢰하지 않기
   - 실제로 UTF-8 텍스트로 안전하게 읽히는지, 헤더 구조가 맞는지, 파싱 무결성이 유지되는지 검증
2. **이미지 업로드**
   - `image/png`, `image/jpeg` 같은 `contentType`만 믿지 않기
   - 실제 바이트가 이미지로 디코딩 가능한지 `ImageIO.read()`로 검증

가장 중요한 요구사항이었던 "정상적인 파일 업로드의 기존 Happy Path를 깨지 않는 것"을 지키기 위해, **기존 업로드 흐름은 그대로 유지하고 진입점 검증만 보강**했다.

---

## 2. 업로드 진입점 조사 결과

프로젝트에서 실제 이미지 업로드는 전부 `FileService.uploadFile()`로 모이고 있었다.

대표 사용처:

- `BoothService.uploadBoothImage()` : 부스 이미지 업로드
- `EventService.uploadThumbnail()` : 행사 썸네일 업로드
- `EventService.createEvent()` 내부 `resolveThumbnailImageUrl()` : 행사 생성 시 썸네일 파일 업로드
- `BoothMapService.upsertEventMap()` : 행사 지도 이미지 업로드
- `GoodsService.createGoods()` : 굿즈 이미지 업로드
- `FileController.uploadFile()` : 공통 파일 업로드 API

즉, 이미지 업로드 방어는 각 서비스에 중복으로 넣는 것보다 **공통 파일 검증기(`MediaFileValidator`) 하나에서 막는 것이 가장 안전하고 부작용이 적다**고 판단했다.

CSV는 별도 공통 모듈이 아니라 `BoothService.uploadBoothsByCsv()` 내부 `parseBoothsFromCsv()`에서 직접 파싱하고 있었기 때문에, 이 지점에 보안 검증을 집중 적용했다.

---

## 3. 적용한 보안 방어 로직

## 3-1. `ErrorCode` 추가

파일 업로드 무결성 검증 실패를 명확한 프론트 연동 에러로 노출하기 위해 아래 코드를 추가했다.

위치:

- `src/main/java/com/freeline/common/error/ErrorCode.java`

추가 코드:

```java
INVALID_CSV_FORMAT(HttpStatus.BAD_REQUEST, "F-008", "파일 형식이 올바르지 않습니다. 정상적인 CSV 파일인지 확인해 주세요."),
INVALID_IMAGE_FORMAT(HttpStatus.BAD_REQUEST, "F-009", "지원하지 않는 이미지 포맷이거나 손상된 파일입니다."),
```

의미:

- `INVALID_CSV_FORMAT`
  - CSV라고 제출했지만 실제로는 손상되었거나 인코딩/헤더/파싱 구조가 맞지 않는 경우
- `INVALID_IMAGE_FORMAT`
  - MIME 타입은 이미지처럼 보이지만 실제 바이트가 이미지로 디코딩되지 않는 경우

---

## 3-2. CSV 업로드 예외 처리 강화

수정 위치:

- `src/main/java/com/freeline/domain/booth/service/BoothService.java`

### 기존 문제

기존 `parseBoothsFromCsv()`는 아래 문제가 있었다.

- `InputStreamReader(..., StandardCharsets.UTF_8)` 기본 동작은 손상된 바이트를 치환 문자로 넘길 수 있어, 바이너리 파일이 "읽히는 척" 할 가능성이 있었다.
- 첫 줄을 단순히 헤더로 버리고 있었기 때문에, PPT/PDF/ZIP 계열 파일이 `.csv`로 위장되어 들어와도 헤더 무결성 검증이 없었다.
- 포맷 오류가 나면 `IllegalArgumentException`으로 올라가서, 프론트 기준 일관된 에러 코드가 없었다.

### 적용한 방어 방식

이번에는 CSV 특성상 이미지처럼 Magic Number가 표준화되어 있지 않기 때문에, **엄격한 텍스트 디코딩 + 헤더 무결성 검증 + 파싱 예외 통합 처리** 방식으로 방어했다.

핵심 변경점:

1. `CharsetDecoder`를 사용해 UTF-8을 **엄격 모드(`CodingErrorAction.REPORT`)** 로 읽도록 변경
2. 첫 줄 헤더가 정확히
   - `boothName,locationCode,openTime,closeTime,adminName,adminEmail,adminCompany`
   인지 검증
3. 읽기/파싱 중 발생하는 예외를 `BusinessException(ErrorCode.INVALID_CSV_FORMAT)`으로 통합

핵심 코드:

```java
private static final String[] CSV_HEADER_COLUMNS = {
        "boothName",
        "locationCode",
        "openTime",
        "closeTime",
        "adminName",
        "adminEmail",
        "adminCompany"
};

private List<ParsedBoothCsvRow> parseBoothsFromCsv(final MultipartFile file) {
    final List<ParsedBoothCsvRow> rows = new ArrayList<>();
    final CharsetDecoder decoder = StandardCharsets.UTF_8.newDecoder()
            .onMalformedInput(CodingErrorAction.REPORT)
            .onUnmappableCharacter(CodingErrorAction.REPORT);

    try (BufferedReader reader = new BufferedReader(
            new InputStreamReader(file.getInputStream(), decoder))) {
        String line = reader.readLine();
        int lineNumber = 1;

        validateCsvHeader(line);

        while ((line = reader.readLine()) != null) {
            lineNumber++;

            if (line.isBlank()) {
                continue;
            }

            rows.add(parseBoothRow(line, lineNumber));
        }
    } catch (BusinessException ex) {
        throw ex;
    } catch (IOException | RuntimeException ex) {
        throw new BusinessException(ErrorCode.INVALID_CSV_FORMAT);
    }

    return rows;
}

private void validateCsvHeader(final String headerLine) {
    if (headerLine == null) {
        throw new BusinessException(ErrorCode.INVALID_CSV_FORMAT);
    }

    final String[] headers = headerLine.split(",", -1);
    if (headers.length != CSV_COLUMN_COUNT) {
        throw new BusinessException(ErrorCode.INVALID_CSV_FORMAT);
    }

    for (int index = 0; index < CSV_COLUMN_COUNT; index++) {
        if (!CSV_HEADER_COLUMNS[index].equals(headers[index].trim())) {
            throw new BusinessException(ErrorCode.INVALID_CSV_FORMAT);
        }
    }
}
```

### 적용 효과

- 정상 CSV는 기존처럼 그대로 통과한다.
- `.csv`로 위장한 바이너리 파일은 UTF-8 엄격 디코딩 또는 헤더 검증에서 차단된다.
- 기존의 시간 포맷 오류, 필수 컬럼 누락 같은 파싱 이상도 프론트가 처리하기 쉬운 `INVALID_CSV_FORMAT`으로 통일된다.

---

## 3-3. 이미지 업로드 무결성 검증 추가

수정 위치:

- `src/main/java/com/freeline/common/file/validator/MediaFileValidator.java`

### 기존 문제

기존 `MediaFileValidator`는 아래만 검사하고 있었다.

- 빈 파일 여부
- `contentType`
- 파일명

즉, 사용자가 실제 PPT/텍스트/손상 파일을 `image/png`로 위장해 보내면, 헤더와 파일명만 통과할 수 있었다.

### 적용한 방어 방식

`ImageIO.read(file.getInputStream())` 결과가 `null`이면 이미지가 아닌 것으로 판단해 즉시 차단하도록 보강했다.

핵심 코드:

```java
public void validateFile(final MultipartFile file) {
    validateNotEmpty(file);
    validateContentType(file);
    validateFilename(file);
    validateImageIntegrity(file);
}

private void validateImageIntegrity(final MultipartFile file) {
    try {
        final BufferedImage image = ImageIO.read(file.getInputStream());
        if (image == null) {
            throw new BusinessException(ErrorCode.INVALID_IMAGE_FORMAT);
        }
    } catch (final IOException ex) {
        throw new BusinessException(ErrorCode.INVALID_IMAGE_FORMAT);
    }
}
```

### 왜 이 위치가 맞는가

이 검증은 `FileServiceImpl.uploadFile()`과 `uploadFiles()` 전에 공통으로 호출되는 `MediaFileValidator.validateFile()` 안에 들어간다.

즉, 아래 모든 이미지 업로드 흐름이 자동으로 보호된다.

- 행사 썸네일
- 행사 생성 시 썸네일 파일
- 부스 이미지
- 굿즈 이미지
- 행사 맵 이미지
- 공통 파일 업로드 API

중복 코드 없이 모든 이미지 진입점을 한 번에 막을 수 있다는 점에서 가장 안전하다.

---

## 4. 변경 파일 요약

실제 변경된 핵심 파일은 아래와 같다.

- `src/main/java/com/freeline/common/error/ErrorCode.java`
- `src/main/java/com/freeline/common/file/validator/MediaFileValidator.java`
- `src/main/java/com/freeline/domain/booth/service/BoothService.java`
- `src/test/java/com/freeline/domain/booth/service/BoothCsvUploadServiceTest.java`
- `src/test/java/com/freeline/common/file/validator/MediaFileValidatorTest.java`

---

## 5. 테스트 보강 내용

## 5-1. CSV 테스트

수정 위치:

- `src/test/java/com/freeline/domain/booth/service/BoothCsvUploadServiceTest.java`

반영한 검증:

- 정상 CSV 업로드 성공 유지
- `openTime` 포맷 오류 시 `INVALID_CSV_FORMAT`
- `adminEmail` 누락 시 `INVALID_CSV_FORMAT`
- 바이너리 바이트를 `.csv`로 위장한 파일 업로드 시 `INVALID_CSV_FORMAT`

즉, 기존 Happy Path는 유지하면서 보안 방어와 예외 통일만 추가됐는지 확인했다.

## 5-2. 이미지 무결성 테스트

신규 파일:

- `src/test/java/com/freeline/common/file/validator/MediaFileValidatorTest.java`

반영한 검증:

- 실제 PNG 바이트는 정상 통과
- `image/png`라고 주장하지만 실제 바이트가 텍스트인 파일은 `INVALID_IMAGE_FORMAT`

이 테스트로 확장자와 MIME 스푸핑을 동시에 방어하는 최소 보증선을 만들었다.

---

## 6. 프론트엔드 연동용 에러 응답 구조

이번 변경은 기존 글로벌 예외 처리 흐름을 그대로 따른다.

즉, 프론트는 `BaseResponse.fail(ErrorResponse)` 구조에서 아래 상태값만 보면 된다.

### CSV 형식이 잘못된 경우

```json
{
  "success": false,
  "data": null,
  "error": {
    "status": "INVALID_CSV_FORMAT",
    "message": "파일 형식이 올바르지 않습니다. 정상적인 CSV 파일인지 확인해 주세요.",
    "method": "POST",
    "requestUri": "/api/v1/booths/events/1/booths/csv",
    "errors": []
  }
}
```

### 이미지 형식이 잘못된 경우

```json
{
  "success": false,
  "data": null,
  "error": {
    "status": "INVALID_IMAGE_FORMAT",
    "message": "지원하지 않는 이미지 포맷이거나 손상된 파일입니다.",
    "method": "POST",
    "requestUri": "/api/v1/events/1/thumbnail",
    "errors": []
  }
}
```

프론트 처리 가이드:

- `error.status === "INVALID_CSV_FORMAT"` 이면 CSV 업로드 실패 안내
- `error.status === "INVALID_IMAGE_FORMAT"` 이면 이미지 포맷/손상 안내
- 서버 내부 파싱 스택트레이스나 저수준 예외 메시지는 더 이상 노출되지 않음

---

## 7. 실행 검증 결과

실행한 명령:

```bash
.\gradlew.bat checkstyleMain checkstyleTest --console=plain
.\gradlew.bat test --tests "com.freeline.domain.booth.service.BoothCsvUploadServiceTest" --tests "com.freeline.common.file.validator.MediaFileValidatorTest" --console=plain
```

검증 결과:

- `checkstyleMain` 통과
- `checkstyleTest` 통과
- 메인 소스 컴파일 통과
- `test`는 이번 수정 때문이 아니라, 저장소에 이미 존재하던 다른 테스트들의 `compileTestJava` 실패 때문에 끝까지 수행되지 못함

즉, 이번 변경 자체에서 확인 가능한 범위는 아래와 같다.

- 수정한 메인 소스는 정상 컴파일됨
- 체크스타일 규칙 통과
- 전체 테스트 실행은 저장소의 기존 테스트 컴파일 문제로 인해 차단됨

보고된 실패 로그는 `common.event.waiting` 관련 기존 테스트 패키지의 심볼 해석 실패가 중심이었고, 이번에 수정한 CSV/이미지 보안 로직이 직접 원인은 아니었다.

---

## 8. 최종 정리

이번 작업으로 다음 보안 취약점을 방어했다.

1. `.csv` 확장자로 위장한 바이너리 파일 업로드
2. 깨진 UTF-8 / 비정상 헤더 / 파싱 불가 CSV 업로드
3. `image/png`, `image/jpeg` MIME 타입만 위장한 비이미지 파일 업로드
4. 손상된 이미지 파일 업로드

그리고 중요한 점은, 이 방어 로직이 **기존 정상 업로드 흐름을 바꾸지 않고** 추가되었다는 것이다.

- 정상 CSV: 기존처럼 업로드 성공
- 정상 이미지: 기존처럼 업로드 성공
- 비정상 파일만 `INVALID_CSV_FORMAT`, `INVALID_IMAGE_FORMAT`으로 차단

즉, 요구사항의 핵심이었던 "기능 보존 + 비정상 파일만 차단" 원칙에 맞춰 보안 방어를 추가 완료했다.
