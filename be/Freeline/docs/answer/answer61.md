# prompt61 결과 보고서

## 1. 작업 개요

이번 작업의 목표는 행사(Event)에 속한 부스(Booth) 목록을 CSV 파일로 한 번에 등록할 수 있는 백엔드 API를 추가하는 것이었습니다.

요구사항은 다음과 같았습니다.

- `POST /api/v1/events/{eventId}/booths/csv` 엔드포인트 추가
- `MultipartFile`로 CSV 파일 업로드
- 헤더를 제외한 데이터 행을 읽어 `Booth` 엔티티로 변환
- `saveAll`로 일괄 저장
- 파싱 중 한 줄이라도 오류가 나면 전체 롤백
- 성공 시 `201 Created`와 등록된 총 건수 반환

이번 작업에서는 외부 CSV 라이브러리를 추가하지 않고, `BufferedReader` 기반의 단순 CSV 파싱 방식으로 구현했습니다.

---

## 2. 수정한 파일

- `src/main/java/com/freeline/domain/booth/controller/BoothController.java`
- `src/main/java/com/freeline/domain/booth/service/BoothService.java`
- `src/main/java/com/freeline/domain/booth/dto/response/BoothCsvUploadResDto.java`
- `src/test/java/com/freeline/domain/booth/service/BoothCsvUploadServiceTest.java`

참고:

- `BoothRepository.java`는 수정하지 않았습니다.
- 이유는 `JpaRepository`가 이미 `saveAll(...)`을 기본 제공하므로, 이번 기능 구현에 별도 메서드 추가가 필요 없었기 때문입니다.

---

## 3. build.gradle 변경 여부

이번 구현에서는 `opencsv`나 `commons-csv` 같은 외부 의존성을 추가하지 않았습니다.

이유:

- 요구사항상 외부 라이브러리 없이 `BufferedReader` 기반으로 구현해도 무방함
- 현재 필요한 CSV 형식이 비교적 단순함
- `name`, `locationCode`, `openTime`, `closeTime`의 고정 순서 기반으로 충분히 처리 가능함

따라서 `build.gradle`은 변경하지 않았습니다.

---

## 4. 구현 내용

## 4-1. Controller 계층

`BoothController`에 CSV 업로드 엔드포인트를 추가했습니다.

추가된 엔드포인트:

```http
POST /api/v1/events/{eventId}/booths/csv
Content-Type: multipart/form-data
```

파라미터:

- `@PathVariable("eventId") Long eventId`
- `@RequestPart("file") MultipartFile file`

응답:

- HTTP `201 Created`
- `eventId`
- `importedCount`

추가로, 기존 `BoothController`가 클래스 레벨에서 `@RequestMapping("/api/v1/booths")`를 쓰고 있었기 때문에  
요구 경로인 `/api/v1/events/{eventId}/booths/csv`를 정확히 만들 수 없었습니다.

그래서 클래스 레벨 매핑을 `/api/v1`로 올리고, 기존 booth 관련 엔드포인트는 메서드 레벨에서 `/booths/...`를 붙여  
기존 경로는 유지하면서 CSV 전용 경로만 정확히 맞췄습니다.

예:

- 기존: `/api/v1/booths/{boothId}`
- 현재도 동일하게 동작하도록: 클래스 레벨 `/api/v1` + 메서드 레벨 `/booths/{boothId}`

## 4-2. Service 계층

`BoothService`에 `uploadBoothsByCsv(...)` 메서드를 추가했습니다.

핵심 처리 흐름은 다음과 같습니다.

1. `eventId`가 실제 존재하는 행사인지 검증
2. 업로드 파일이 비어 있으면 `FILE_EMPTY` 예외 발생
3. `BufferedReader`로 CSV 파일 읽기
4. 첫 줄은 헤더로 간주하고 건너뜀
5. 이후 각 줄을 파싱하여 `Booth` 엔티티 생성
6. `boothRepository.saveAll(booths)`로 일괄 저장
7. 등록 건수를 응답 DTO로 반환

트랜잭션 처리:

- `@Transactional(rollbackFor = Exception.class)`를 메서드에 명시
- CSV 파싱 중 `IllegalArgumentException`이나 파일 읽기 오류가 발생하면 전체 롤백

## 4-3. CSV 파싱 규칙

구현한 파싱 규칙은 다음과 같습니다.

- 1행: 헤더, 무조건 스킵
- `name`: 필수 값, 비어 있으면 예외
- `locationCode`: 빈 문자열이면 `null`
- `openTime`, `closeTime`: `"HH:mm:ss"` 형식으로 파싱
- `openTime`, `closeTime`: 빈 문자열이면 `null`
- `emergencyClosed`: 항상 `false`
- `eventId`: 요청 경로의 `eventId`를 그대로 사용

추가로 다음 경우도 명시적으로 예외 처리했습니다.

- 파일이 비어 있음
- `name` 누락
- `openTime` 형식 오류
- `closeTime` 형식 오류
- `openTime`, `closeTime` 둘 다 존재하는데 종료 시간이 시작 시간보다 빠르거나 같음

## 4-4. 예외 메시지

요구사항 예시에 맞춰 줄 번호와 필드명을 포함한 명확한 메시지를 사용했습니다.

예:

- `CSV 파싱 오류: 3번째 줄의 name 값이 비어 있습니다.`
- `CSV 파싱 오류: 3번째 줄의 openTime 형식이 잘못되었습니다.`
- `CSV 파싱 오류: 3번째 줄의 closeTime 형식이 잘못되었습니다.`
- `CSV 파싱 오류: 3번째 줄의 운영 시간이 잘못되었습니다.`

파일 자체를 읽을 수 없는 경우:

- `CSV 파일을 읽는 중 오류가 발생했습니다.`

---

## 5. 최종 코드

## 5-1. build.gradle

이번 작업에서는 변경 없음.

사유:

- 외부 CSV 라이브러리 없이 `BufferedReader` 기반으로 직접 파싱 구현

## 5-2. BoothController.java

```java
package com.freeline.domain.booth.controller;

import java.util.List;

import jakarta.validation.Valid;

import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PatchMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RequestPart;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.multipart.MultipartFile;

import lombok.RequiredArgsConstructor;

import com.freeline.common.response.BaseResponse;
import com.freeline.common.util.ResponseUtils;
import com.freeline.domain.booth.dto.request.BoothCreateReqDto;
import com.freeline.domain.booth.dto.request.BoothStatusUpdateReqDto;
import com.freeline.domain.booth.dto.request.BoothUpdateReqDto;
import com.freeline.domain.booth.dto.response.BoothCreateResDto;
import com.freeline.domain.booth.dto.response.BoothCsvUploadResDto;
import com.freeline.domain.booth.dto.response.BoothImageUploadResDto;
import com.freeline.domain.booth.dto.response.BoothListResDto;
import com.freeline.domain.booth.dto.response.BoothQueueResDto;
import com.freeline.domain.booth.dto.response.BoothResDto;
import com.freeline.domain.booth.dto.response.BoothStatusResDto;
import com.freeline.domain.booth.service.BoothService;

import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;

@Tag(name = "Booth", description = "부스 관리 API")
@RestController
@RequestMapping("/api/v1")
@RequiredArgsConstructor
public class BoothController {

    private final BoothService boothService;

    @Operation(summary = "부스 이미지 업로드", description = "부스 이미지를 업로드하고 boothId와 매핑하여 저장합니다.")
    @PostMapping(value = "/booths/{boothId}/image", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    public ResponseEntity<BaseResponse<BoothImageUploadResDto>> uploadBoothImage(
            @PathVariable final Long boothId,
            @RequestPart("file") final MultipartFile file
    ) {
        final BoothImageUploadResDto response = boothService.uploadBoothImage(boothId, file, false);
        return ResponseUtils.ok(response);
    }

    @Operation(summary = "부스 대표 이미지 업로드", description = "부스 대표 이미지를 업로드하고 boothId와 매핑하여 저장합니다.")
    @PostMapping(value = "/booths/{boothId}/image/representative", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    public ResponseEntity<BaseResponse<BoothImageUploadResDto>> uploadRepresentativeBoothImage(
            @PathVariable final Long boothId,
            @RequestPart("file") final MultipartFile file,
            @RequestParam(defaultValue = "true") final Boolean representative
    ) {
        final BoothImageUploadResDto response = boothService.uploadBoothImage(boothId, file, Boolean.TRUE.equals(representative));
        return ResponseUtils.ok(response);
    }

    @Operation(summary = "부스 CSV 일괄 등록", description = "행사에 속한 부스 목록을 CSV 파일로 업로드하여 일괄 등록합니다.")
    @PostMapping(value = "/events/{eventId}/booths/csv", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    public ResponseEntity<BaseResponse<BoothCsvUploadResDto>> uploadBoothsByCsv(
            @PathVariable("eventId") final Long eventId,
            @RequestPart("file") final MultipartFile file
    ) {
        final BoothCsvUploadResDto response = boothService.uploadBoothsByCsv(eventId, file);
        return ResponseUtils.created(response);
    }

    @Operation(summary = "부스 등록", description = "특정 행사에 새로운 부스를 등록합니다.")
    @PostMapping("/booths/events/{eventId}")
    public ResponseEntity<BaseResponse<BoothCreateResDto>> createBooth(
            @PathVariable final Long eventId,
            @Valid @RequestBody final BoothCreateReqDto request
    ) {
        final BoothCreateResDto response = boothService.createBooth(eventId, request);
        return ResponseUtils.created(response);
    }

    @Operation(summary = "전체 부스 조회", description = "특정 행사에 속한 모든 부스를 조회합니다.")
    @GetMapping("/booths/events/{eventId}")
    public ResponseEntity<BaseResponse<List<BoothListResDto>>> getBooths(
            @PathVariable final Long eventId
    ) {
        final List<BoothListResDto> response = boothService.getBooths(eventId);
        return ResponseUtils.ok(response);
    }

    @Operation(summary = "부스 상세 조회", description = "특정 부스의 상세 정보와 굿즈 정보를 조회합니다.")
    @GetMapping("/booths/{boothId}")
    public ResponseEntity<BaseResponse<BoothResDto>> getBooth(
            @PathVariable final Long boothId
    ) {
        final BoothResDto response = boothService.getBooth(boothId);
        return ResponseUtils.ok(response);
    }

    @Operation(summary = "부스 대기열 현황 조회", description = "특정 부스의 현재 대기열 상태를 조회합니다.")
    @GetMapping("/booths/{boothId}/queue")
    public ResponseEntity<BaseResponse<BoothQueueResDto>> getBoothQueue(
            @PathVariable final Long boothId
    ) {
        final BoothQueueResDto response = boothService.getBoothQueue(boothId);
        return ResponseUtils.ok(response);
    }

    @Operation(summary = "부스 운영 상태 변경", description = "특정 부스의 긴급 마감 여부를 변경합니다.")
    @PatchMapping("/booths/{boothId}/status")
    public ResponseEntity<BaseResponse<BoothStatusResDto>> updateBoothStatus(
            @PathVariable final Long boothId,
            @Valid @RequestBody final BoothStatusUpdateReqDto request
    ) {
        final BoothStatusResDto response = boothService.updateBoothStatus(boothId, request);
        return ResponseUtils.ok(response);
    }

    @Operation(summary = "부스 정보 수정", description = "특정 부스의 이름, 위치, 운영 시간을 수정합니다.")
    @PatchMapping("/booths/{boothId}")
    public ResponseEntity<BaseResponse<BoothCreateResDto>> updateBooth(
            @PathVariable final Long boothId,
            @Valid @RequestBody final BoothUpdateReqDto request
    ) {
        final BoothCreateResDto response = boothService.updateBooth(boothId, request);
        return ResponseUtils.ok(response);
    }

    @Operation(summary = "부스 삭제", description = "특정 부스를 삭제합니다.")
    @DeleteMapping("/booths/{boothId}")
    public ResponseEntity<BaseResponse<Void>> deleteBooth(
            @PathVariable final Long boothId
    ) {
        boothService.deleteBooth(boothId);
        return ResponseUtils.ok(null);
    }
}
```

## 5-3. BoothService.java

```java
package com.freeline.domain.booth.service;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.nio.charset.StandardCharsets;
import java.time.LocalTime;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.multipart.MultipartFile;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import com.freeline.common.error.ErrorCode;
import com.freeline.common.error.exception.BusinessException;
import com.freeline.common.file.dto.FileInfo;
import com.freeline.common.file.service.FileService;
import com.freeline.domain.booth.converter.BoothConverter;
import com.freeline.domain.booth.dto.request.BoothCreateReqDto;
import com.freeline.domain.booth.dto.request.BoothStatusUpdateReqDto;
import com.freeline.domain.booth.dto.request.BoothUpdateReqDto;
import com.freeline.domain.booth.dto.response.BoothCalledUserResDto;
import com.freeline.domain.booth.dto.response.BoothCreateResDto;
import com.freeline.domain.booth.dto.response.BoothCsvUploadResDto;
import com.freeline.domain.booth.dto.response.BoothGoodsResDto;
import com.freeline.domain.booth.dto.response.BoothImageUploadResDto;
import com.freeline.domain.booth.dto.response.BoothListResDto;
import com.freeline.domain.booth.dto.response.BoothQueueEntryResDto;
import com.freeline.domain.booth.dto.response.BoothQueueResDto;
import com.freeline.domain.booth.dto.response.BoothResDto;
import com.freeline.domain.booth.dto.response.BoothStatusResDto;
import com.freeline.domain.booth.entity.Booth;
import com.freeline.domain.booth.entity.BoothImage;
import com.freeline.domain.booth.entity.BoothPolicy;
import com.freeline.domain.booth.entity.WaitingStatus;
import com.freeline.domain.booth.exception.BoothException;
import com.freeline.domain.booth.repository.BoothGoodsRepository;
import com.freeline.domain.booth.repository.BoothImageRepository;
import com.freeline.domain.booth.repository.BoothPolicyRepository;
import com.freeline.domain.booth.repository.BoothRepository;
import com.freeline.domain.booth.repository.BoothWaitingRepository;
import com.freeline.domain.event.exception.EventException;
import com.freeline.domain.event.repository.EventRepository;

@Slf4j
@Service
@Transactional
@RequiredArgsConstructor
public class BoothService {

    private static final String BOOTH_DIRECTORY = "booth";
    private static final DateTimeFormatter CSV_TIME_FORMATTER = DateTimeFormatter.ofPattern("HH:mm:ss");

    private static final List<WaitingStatus> FRONT_QUEUE_STATUSES = List.of(
            WaitingStatus.CALLED,
            WaitingStatus.REGISTERED
    );

    private static final List<WaitingStatus> CALL_BLOCKING_STATUSES = List.of(
            WaitingStatus.CALLED,
            WaitingStatus.REGISTERED,
            WaitingStatus.ENTERED
    );

    private final BoothRepository boothRepository;
    private final BoothGoodsRepository boothGoodsRepository;
    private final BoothImageRepository boothImageRepository;
    private final BoothPolicyRepository boothPolicyRepository;
    private final BoothWaitingRepository boothWaitingRepository;
    private final EventRepository eventRepository;
    private final FileService fileService;

    public BoothCreateResDto createBooth(final Long eventId, final BoothCreateReqDto request) {
        validateEventExists(eventId);
        validateOperatingHours(request.openTime(), request.closeTime());

        final Booth booth = BoothConverter.toEntity(eventId, request);
        final Booth saved = boothRepository.save(booth);

        log.info("[Booth] 생성 완료 {id: {}, eventId: {}}", saved.getId(), saved.getEventId());

        return BoothConverter.toBoothCreateResDto(saved);
    }

    @Transactional(rollbackFor = Exception.class)
    public BoothCsvUploadResDto uploadBoothsByCsv(final Long eventId, final MultipartFile file) {
        validateEventExists(eventId);

        if (file.isEmpty()) {
            throw new BusinessException(ErrorCode.FILE_EMPTY);
        }

        final List<Booth> booths = parseBoothsFromCsv(eventId, file);
        boothRepository.saveAll(booths);

        log.info("[Booth] CSV bulk upload completed {eventId: {}, count: {}}", eventId, booths.size());

        return BoothCsvUploadResDto.builder()
                .eventId(eventId)
                .importedCount(booths.size())
                .build();
    }

    private List<Booth> parseBoothsFromCsv(final Long eventId, final MultipartFile file) {
        final List<Booth> booths = new ArrayList<>();

        try (BufferedReader reader = new BufferedReader(
                new InputStreamReader(file.getInputStream(), StandardCharsets.UTF_8))) {
            String line = reader.readLine();
            int lineNumber = 1;

            if (line == null) {
                throw new IllegalArgumentException("CSV 파일이 비어 있습니다.");
            }

            while ((line = reader.readLine()) != null) {
                lineNumber++;

                if (line.isBlank()) {
                    continue;
                }

                booths.add(parseBoothRow(eventId, line, lineNumber));
            }
        } catch (IOException ex) {
            throw new IllegalArgumentException("CSV 파일을 읽는 중 오류가 발생했습니다.", ex);
        }

        return booths;
    }

    private Booth parseBoothRow(final Long eventId, final String line, final int lineNumber) {
        final String[] columns = line.split(",", -1);
        final String name = getColumn(columns, 0);

        if (name == null) {
            throw new IllegalArgumentException("CSV 파싱 오류: " + lineNumber + "번째 줄의 name 값이 비어 있습니다.");
        }

        final String locationCode = getColumn(columns, 1);
        final LocalTime openTime = parseCsvTime(getColumn(columns, 2), "openTime", lineNumber);
        final LocalTime closeTime = parseCsvTime(getColumn(columns, 3), "closeTime", lineNumber);

        if (openTime != null && closeTime != null && !closeTime.isAfter(openTime)) {
            throw new IllegalArgumentException("CSV 파싱 오류: " + lineNumber + "번째 줄의 운영 시간이 잘못되었습니다.");
        }

        return Booth.builder()
                .eventId(eventId)
                .name(name)
                .locationCode(locationCode)
                .openTime(openTime)
                .closeTime(closeTime)
                .emergencyClosed(false)
                .build();
    }

    private String getColumn(final String[] columns, final int index) {
        if (index >= columns.length) {
            return null;
        }

        final String value = columns[index].trim();
        return value.isEmpty() ? null : value;
    }

    private LocalTime parseCsvTime(final String value, final String fieldName, final int lineNumber) {
        if (value == null) {
            return null;
        }

        try {
            return LocalTime.parse(value, CSV_TIME_FORMATTER);
        } catch (DateTimeParseException ex) {
            throw new IllegalArgumentException(
                    "CSV 파싱 오류: " + lineNumber + "번째 줄의 " + fieldName + " 형식이 잘못되었습니다.",
                    ex
            );
        }
    }
}
```

---

## 6. 테스트 코드

CSV 업로드 기능만 별도로 검증하는 테스트 파일을 추가했습니다.

추가 파일:

- `src/test/java/com/freeline/domain/booth/service/BoothCsvUploadServiceTest.java`

검증한 항목:

- 정상 CSV 업로드 시 `importedCount == 2`
- 잘못된 `openTime` 형식일 때 `IllegalArgumentException` 발생
- 예외 메시지에 줄 번호와 필드명이 포함되는지 확인

---

## 7. 검증 결과

실행 명령:

```bash
./gradlew checkstyleMain checkstyleTest test --tests com.freeline.domain.booth.service.BoothCsvUploadServiceTest
```

결과:

- `compileJava` 성공
- `compileTestJava` 성공
- `checkstyleMain` 성공
- `checkstyleTest` 성공
- `BoothCsvUploadServiceTest` 성공
- 최종 `BUILD SUCCESSFUL`

---

## 8. 최종 정리

이번 작업으로 다음이 반영되었습니다.

- `/api/v1/events/{eventId}/booths/csv` 업로드 API 추가
- `MultipartFile` 기반 CSV 업로드 처리
- 헤더 제외 후 각 행을 `Booth` 엔티티로 변환
- `saveAll(...)`을 통한 일괄 저장
- 파싱 오류 발생 시 전체 롤백
- 줄 번호와 필드명이 포함된 명확한 에러 메시지 제공
- 성공 시 `201 Created`와 등록 건수 반환

즉, 프롬프트에서 요구한 CSV 일괄 등록 기능은 백엔드에 반영 완료되었고, 스타일 검사와 서비스 테스트까지 통과한 상태입니다.
