# prompt57 결과 보고서

## 1. 결론 요약

이번 이슈는 단순히 `thumbnail_image_url` 컬럼이 Entity/DTO에 빠져서 생긴 문제가 아니었습니다. 실제 코드를 확인한 결과, `thumbnail_image_url` 매핑 자체는 이미 존재하고 있었습니다.

문제의 핵심은 아래 3가지였습니다.

1. `POST /api/v1/events`가 기존에는 `application/json`만 받았고, 행사 생성 요청 안에서 **썸네일 파일 업로드를 직접 처리하지 않았음**
2. 프론트가 이미지를 직접 첨부하면 서버 입장에서 `multipart/form-data` 경로가 없어서 정상 생성 흐름에 들어가지 못했음
3. 업로드 실패와 DB 저장 사이의 정리가 명시적으로 없어서, 실패 시 재시도 과정에서 `409 Conflict`류 문제가 발생할 여지가 있었음

이번 작업에서는 위 3가지를 모두 보완했습니다.

- 행사 생성 API가 이제 `application/json`과 `multipart/form-data`를 모두 지원
- `thumbnailImageFile` 업로드 시 Cloudflare R2에 파일을 저장하고, 반환된 URL을 `Event.thumbnailImageUrl`에 저장
- 업로드 또는 저장 실패 시 트랜잭션 롤백과 업로드 파일 정리를 함께 수행
- Spring의 multipart 제한을 기존 운영 기준인 `100MB / 500MB`로 유지
- Spring 계층에서 파일 용량 초과 시 `413 Payload Too Large`를 명시적으로 응답하도록 예외 처리 추가

---

## 2. 실제 원인 분석

### 2-1. DB 컬럼과 Entity 매핑은 이미 존재했음

`Event` 엔티티에는 이미 `thumbnail_image_url` 컬럼 매핑이 들어 있었습니다.

```java
// src/main/java/com/freeline/domain/event/entity/Event.java
@Column(name = "thumbnail_image_url", length = 500)
private String thumbnailImageUrl;
```

즉 DB 컬럼 누락이나 JPA 매핑 누락이 1차 원인은 아니었습니다.

---

### 2-2. DTO에도 URL 필드는 있었지만, 파일 필드는 없었음

기존 `EventCreateReqDto`에는 `thumbnailImageUrl` 문자열만 있었고, 파일 자체를 받을 수 있는 `MultipartFile` 필드는 없었습니다.

즉 기존 구조는 아래 둘 중 하나만 가능했습니다.

- 프론트가 먼저 별도 업로드 API로 파일을 올리고 URL만 받아와서 `POST /events`에 전달
- 또는 아예 이미지를 빼고 행사만 생성

반대로 프론트가 행사 생성 요청에 파일을 직접 붙이는 방식은 기존 API 계약과 맞지 않았습니다.

---

### 2-3. Controller가 `@RequestBody` JSON만 받도록 고정돼 있었음

기존 행사 생성 컨트롤러는 아래처럼 `@RequestBody` 기반 JSON 요청만 처리했습니다.

```java
@PostMapping
public ResponseEntity<BaseResponse<EventResDto>> createEvent(
        final Authentication authentication,
        @Valid @RequestBody final EventCreateReqDto request
) {
    ...
}
```

이 구조에서는 `multipart/form-data`로 전송된 파일 요청이 정상적인 행사 생성 로직으로 들어갈 수 없습니다.

즉 “이미지 첨부 시 실패, 이미지 없이 생성 시 성공”이라는 현상은 매우 자연스럽습니다.

---

### 2-4. 실제 저장소는 로컬이 아니라 Cloudflare R2(S3 호환)임

현재 백엔드의 파일 저장 경로는 로컬 디스크가 아닙니다.

아래 코드에서 `S3Client`를 사용해 Cloudflare 설정값(`bucket`, `outerPrefix`) 기준으로 업로드하고 있으므로, 실제 저장소는 **Cloudflare R2 같은 S3 호환 오브젝트 스토리지**입니다.

```java
// src/main/java/com/freeline/common/file/util/CloudflareStorageUtil.java
private final S3Client s3Client;
private final CloudflareProperties cloudflareProperties;

public String uploadFile(final MultipartFile file, final String directory) {
    final PutObjectRequest request = PutObjectRequest.builder()
            .bucket(cloudflareProperties.bucket())
            .key(key)
            .contentType(resolveContentType(file.getContentType()))
            .contentLength(file.getSize())
            .build();

    s3Client.putObject(request, RequestBody.fromBytes(file.getBytes()));
    final String fileUrl = buildPublicFileUrl(key);
    return fileUrl;
}
```

따라서 이번 행사 썸네일도 로컬 저장이 아니라 **Cloudflare R2 업로드 후 공개 URL 저장** 구조로 맞추는 것이 현재 프로젝트 아키텍처와 일치합니다.

---

## 3. 수정 내용

## 3-1. Entity / DTO / 매핑 점검 및 보완

### 확인 결과

- `Event` 엔티티의 `thumbnailImageUrl` 필드: 이미 존재
- `EventCreateReqDto.thumbnailImageUrl`: 이미 존재
- `EventConverter`의 `thumbnailImageUrl` 매핑: 이미 존재

즉 “없어서 추가한 것”보다는, **URL 기반 설계만 존재했고 파일 기반 생성 흐름이 비어 있었기 때문에 실제 업로드 요청을 수용하도록 확장한 것**이 정확합니다.

### 이번에 보완한 DTO

`EventCreateReqDto`에 `thumbnailImageFile`을 추가했습니다.

```java
// src/main/java/com/freeline/domain/event/dto/request/EventCreateReqDto.java
public record EventCreateReqDto(
        String name,
        String description,
        LocalDate startDate,
        LocalDate endDate,
        LocalTime openTime,
        LocalTime closeTime,
        String locationAddress,
        String thumbnailImageUrl,
        MultipartFile thumbnailImageFile
) {
}
```

의미:

- `thumbnailImageUrl`: 이미 외부 업로드가 끝난 URL을 직접 저장할 때 사용
- `thumbnailImageFile`: 행사 생성 요청 자체에 파일을 함께 보낼 때 사용

---

### Converter 보완

`EventConverter`는 더 이상 DTO의 URL 필드를 그대로 복사하지 않고, 서비스에서 최종 결정한 URL을 받도록 바꿨습니다.

```java
// src/main/java/com/freeline/domain/event/converter/EventConverter.java
public Event toEntity(
        final Long eventAdminId,
        final EventCreateReqDto dto,
        final String thumbnailImageUrl,
        final EventStatus status
) {
    return Event.builder()
            .eventAdminId(eventAdminId)
            .name(dto.name())
            .description(dto.description())
            .startDate(dto.startDate())
            .endDate(dto.endDate())
            .openTime(dto.openTime())
            .closeTime(dto.closeTime())
            .locationAddress(dto.locationAddress())
            .thumbnailImageUrl(thumbnailImageUrl)
            .status(status)
            .build();
}
```

이렇게 해야 서비스에서

- 파일 업로드 결과 URL
- 또는 사용자가 보낸 기존 URL

중 어느 값을 최종 저장할지 확정한 뒤 Entity에 넣을 수 있습니다.

---

## 3-2. EventService의 이미지 업로드 및 트랜잭션 구조 개선

가장 중요한 수정은 `EventService.createEvent()`입니다.

### 핵심 변경사항

1. `@Transactional(rollbackFor = Exception.class)`를 메서드에 명시
2. 썸네일 파일이 있으면 먼저 Cloudflare R2에 업로드
3. 업로드된 URL을 `Event.thumbnailImageUrl`에 주입
4. `saveAndFlush()`로 DB 반영 시점을 메서드 내부로 당김
5. 예외 발생 시 업로드된 파일을 삭제하고 예외를 다시 던져 DB 롤백 유도

수정 코드:

```java
// src/main/java/com/freeline/domain/event/service/EventService.java
@Transactional(rollbackFor = Exception.class)
public EventResDto createEvent(final Long eventAdminId, final EventCreateReqDto request) {
    validateEventPeriod(request.startDate(), request.endDate());

    String uploadedThumbnailUrl = null;

    try {
        final String thumbnailImageUrl = resolveThumbnailImageUrl(request);
        uploadedThumbnailUrl = thumbnailImageUrl;

        final Event event = EventConverter.toEntity(eventAdminId, request, thumbnailImageUrl, EventStatus.DRAFT);
        final Event saved = eventRepository.saveAndFlush(event);

        return EventConverter.toEventResDto(saved);
    } catch (final RuntimeException ex) {
        cleanupUploadedThumbnail(uploadedThumbnailUrl, request);
        throw ex;
    }
}
```

파일 업로드/URL 결정 로직:

```java
private String resolveThumbnailImageUrl(final EventCreateReqDto request) {
    if (request.thumbnailImageFile() != null && !request.thumbnailImageFile().isEmpty()) {
        final FileInfo uploadedFile = fileService.uploadFile(request.thumbnailImageFile(), EVENT_THUMBNAIL_DIRECTORY);
        return uploadedFile.fileUrl();
    }

    if (!StringUtils.hasText(request.thumbnailImageUrl())) {
        return null;
    }

    return request.thumbnailImageUrl().trim();
}
```

실패 시 업로드 정리 로직:

```java
private void cleanupUploadedThumbnail(final String uploadedThumbnailUrl, final EventCreateReqDto request) {
    if (!StringUtils.hasText(uploadedThumbnailUrl)) {
        return;
    }

    if (request.thumbnailImageFile() == null || request.thumbnailImageFile().isEmpty()) {
        return;
    }

    try {
        cloudflareStorageUtil.deleteFile(uploadedThumbnailUrl);
    } catch (final RuntimeException cleanupEx) {
        log.warn("[Event] thumbnail cleanup failed after create rollback {url: {}}", uploadedThumbnailUrl, cleanupEx);
    }
}
```

### 왜 이 구조가 409 재시도 문제를 줄이는가

이전에는 행사 생성 흐름 안에서 파일 업로드를 직접 처리하지 않았기 때문에, 프론트 재시도와 업로드 실패가 섞일 때 부분 성공/부분 실패를 추적하기 어려운 구조였습니다.

이번 구조에서는:

- 파일 업로드 실패 시 DB 저장까지 가지 않음
- DB 저장 실패 시 업로드 파일을 즉시 삭제 시도
- 런타임 예외를 다시 던져 트랜잭션 롤백

즉 최소한 백엔드 행사 생성 메서드 내부에서는 **“파일 실패했는데 행사 row만 남는 상황”을 최대한 방지**하도록 개선했습니다.

---

## 3-3. EventController를 JSON + multipart 동시 지원으로 변경

기존에는 JSON만 지원했지만, 지금은 동일한 `POST /api/v1/events` 경로에서 Content-Type에 따라 두 가지를 모두 받습니다.

```java
// src/main/java/com/freeline/domain/event/controller/EventController.java
@PostMapping(consumes = MediaType.APPLICATION_JSON_VALUE)
public ResponseEntity<BaseResponse<EventResDto>> createEventJson(
        final Authentication authentication,
        @Valid @RequestBody final EventCreateReqDto request
) {
    ...
}

@PostMapping(consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
public ResponseEntity<BaseResponse<EventResDto>> createEventMultipart(
        final Authentication authentication,
        @Valid @ModelAttribute final EventCreateReqDto request
) {
    ...
}
```

이 변경으로 다음 둘 다 가능합니다.

### JSON 방식

- 기존처럼 `thumbnailImageUrl`만 보내는 방식 유지

### multipart 방식

- `name`
- `description`
- `startDate`
- `endDate`
- `openTime`
- `closeTime`
- `locationAddress`
- `thumbnailImageFile`

를 한 번에 보내서 행사 생성과 썸네일 업로드를 동시에 처리 가능

---

## 3-4. Spring Boot 파일 업로드 제한 정리

### 수정 파일

- `src/main/resources/application.yml`
- `src/main/resources/application-live.yml`

수정 내용:

```yaml
spring:
  servlet:
    multipart:
      max-file-size: 100MB
      max-request-size: 500MB
```

반영 이유:

- 기존 `application.yml`이 이미 `100MB / 500MB`로 충분히 큰 값을 사용하고 있었음
- `live` 프로파일에도 동일 값을 명시해 운영 환경에서 기준이 달라지지 않도록 맞춤
- 요청하신 대로 기존 운영 기준인 `max-file-size: 100MB`, `max-request-size: 500MB`를 유지

중요한 해석:

- 현재 Spring 설정만 놓고 보면 10MB 이미지 업로드 때문에 막힐 수준은 아닙니다.
- 따라서 413은 시점에 따라 다른 프록시 홉, 과거 설정, 또는 요청 방식 자체 문제와 함께 봐야 하고, 최소한 지금 반영한 Spring 값(`100MB / 500MB`)은 병목이 아닙니다.

---

## 3-5. Spring 계층의 413 응답 처리 추가

파일이 Spring multipart 제한을 초과하면 `MaxUploadSizeExceededException`이 발생할 수 있으므로, 이를 명시적으로 `413 Payload Too Large`로 내려주도록 처리했습니다.

추가 에러 코드:

```java
// src/main/java/com/freeline/common/error/ErrorCode.java
FILE_SIZE_EXCEEDED(HttpStatus.PAYLOAD_TOO_LARGE, "F-004", "업로드 가능한 파일 용량을 초과했습니다.")
```

예외 처리:

```java
// src/main/java/com/freeline/common/error/exception/handler/GlobalExceptionHandler.java
@ExceptionHandler(MaxUploadSizeExceededException.class)
public ResponseEntity<BaseResponse<ErrorResponse>> handleMaxUploadSizeExceeded(
        final MaxUploadSizeExceededException ex,
        final HttpServletRequest request
) {
    final ErrorResponse response = ErrorResponse.of(ErrorCode.FILE_SIZE_EXCEEDED, request);
    return ResponseEntity.status(HttpStatus.PAYLOAD_TOO_LARGE)
            .body(BaseResponse.fail(response, HttpStatus.PAYLOAD_TOO_LARGE));
}
```

이 처리는 “Nginx를 통과해서 Spring까지 요청이 들어온 경우”에만 의미가 있습니다.

---

## 4. Nginx 설정 분석 및 제시 코드

저장소 내부에는 실제 배포에 사용 중인 `default.conf` 또는 `nginx.conf` 파일이 없어서 이번 저장소에서 직접 수정하지는 못했습니다. 다만 추가로 확인한 운영 정보 기준으로는 **`default.conf`의 `client_max_body_size`가 `0`으로 설정되어 있어 Nginx 레벨 용량 제한은 없는 상태**로 보는 것이 맞습니다.

참고용 설정 예시는 아래와 같습니다.

```nginx
server {
    listen 80;
    server_name _;

    client_max_body_size 0;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

핵심:

- `client_max_body_size 0;`이면 Nginx 자체 용량 제한은 사실상 없는 상태입니다.
- 따라서 현재 공유해주신 `default.conf` 기준으로 보면, 이번 413의 직접 원인을 Nginx 본체로 단정하기는 어렵습니다.
- 다만 실제 요청이 다른 프록시/CDN/LB를 한 번 더 거친다면 그 중간 계층 제한은 별도로 확인해야 합니다.

따라서 현재 해석은 아래가 맞습니다.

1. Spring은 `100MB / 500MB`로 충분히 크게 유지
2. Nginx `default.conf`가 `client_max_body_size 0;`라면 별도 추가 조정은 불필요
3. 그래도 413이 난다면 Nginx 외 다른 프록시 홉 또는 요청 포맷 자체를 의심해야 함

---

## 5. 현재 백엔드의 이미지 저장 위치 분석 결과

현재 백엔드는 이미지를 **로컬 파일 시스템에 저장하지 않습니다.**

분석 근거:

- `CloudflareStorageUtil`이 `S3Client`를 사용
- `bucket`, `endpoint`, `outerPrefix` 등 Cloudflare 계열 설정을 사용
- 업로드 후 공개 URL을 반환

즉 현재 저장 구조는 아래와 같습니다.

1. `MultipartFile` 수신
2. `CloudflareStorageUtil.uploadFile()` 호출
3. Cloudflare R2(S3 호환) 버킷에 업로드
4. 공개 URL 문자열 반환
5. 그 URL을 DB 컬럼 `events.thumbnail_image_url`에 저장

정리하면 저장 위치는 **S3 호환 Cloudflare R2**, DB에는 **파일 자체가 아니라 URL 문자열**이 저장됩니다.

---

## 6. 이번 작업으로 기대되는 동작

### 이미지 없이 행사 생성

- 기존과 동일하게 정상 동작

### 이미지 URL만 전달하는 행사 생성

- 기존 JSON 방식 그대로 정상 동작

### 이미지 파일을 직접 첨부하는 행사 생성

- 이제 `multipart/form-data`로 정상 수신 가능
- 파일 업로드 후 URL이 `thumbnail_image_url`에 저장됨

### 파일 업로드 실패

- DB 저장 이전 실패면 행사 row 생성 안 됨
- DB 저장 중 실패면 예외 전파 + 업로드 파일 삭제 시도 + 트랜잭션 롤백

---

## 7. 검증 결과

실제 코드 반영 후 아래 명령으로 컴파일 검증했습니다.

```bash
./gradlew compileJava
```

결과:

- `BUILD SUCCESSFUL`

즉 현재 변경은 최소한 컴파일 레벨에서는 정상입니다.

---

## 8. 최종 판단

이번 이슈의 진짜 원인은 “`thumbnail_image_url` 컬럼이 백엔드에 전혀 없어서”가 아니라, **행사 생성 API가 파일 업로드를 받지 않는 JSON 전용 설계였던 점**입니다.

수정 후에는 다음이 충족됩니다.

- `thumbnailImageUrl` 매핑 유지
- `thumbnailImageFile` 직접 업로드 지원
- 업로드 결과 URL을 `Event.thumbnailImageUrl`에 저장
- 업로드 실패 시 롤백/정리 강화
- Spring 및 Nginx 기준 파일 용량 정책 정리

남은 운영 작업은 하나입니다.

> 현재 공유된 `default.conf`가 `client_max_body_size 0;`라면, 이번 건에서 우선 수정해야 할 부분은 Nginx 용량 제한이 아니라 행사 생성 API의 multipart 처리와 백엔드 저장 흐름입니다.

즉 지금 우선순위는 Nginx 상향이 아니라, 이미 반영한 백엔드 multipart 지원 및 URL 저장 로직 쪽이 맞습니다.
