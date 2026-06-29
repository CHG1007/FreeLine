# prompt65 결과 보고서

## 1. 작업 개요

이번 작업은 기존 CSV 기반 부스 일괄 등록 API를 B2B 온보딩 API로 확장하는 작업이다.

기존:

- `POST /api/v1/events/{eventId}/booths/csv`
- CSV를 읽어 `Booth`만 일괄 생성

변경 후:

- 동일한 엔드포인트를 유지
- CSV 7개 컬럼을 파싱하여 `Booth`와 `BoothAdmin`을 한 트랜잭션 안에서 함께 일괄 생성
- CSV 형식 오류가 발생하면 `IllegalArgumentException`을 통해 즉시 실패시키고 전체 롤백
- 성공 응답에 부스 생성 건수와 부스 관리자 계정 생성 건수를 함께 반환
- API 명세를 Markdown 형식으로 정리

핵심 요구사항 반영 내용:

1. `BufferedReader` 기반 CSV 파싱
2. 1차 `boothRepository.saveAll(booths)` 수행
3. 저장된 부스 ID를 사용해 `BoothAdmin` 리스트 생성
4. `PasswordEncoder`로 초기 비밀번호 암호화 후 저장
5. CSV 파싱 오류를 400 Bad Request로 응답
6. `@Transactional(rollbackFor = Exception.class)`로 전체 롤백 보장

---

## 2. 수정 파일 목록

### 2-1. 백엔드 구현 파일

- `src/main/java/com/freeline/domain/booth/service/BoothService.java`
- `src/main/java/com/freeline/domain/booth/dto/response/BoothCsvUploadResDto.java`
- `src/main/java/com/freeline/common/error/exception/handler/GlobalExceptionHandler.java`

### 2-2. 테스트 파일

- `src/test/java/com/freeline/domain/booth/service/BoothCsvUploadServiceTest.java`

### 2-3. 기존 Controller 매핑 확인

- `src/main/java/com/freeline/domain/booth/controller/BoothController.java:71-78`

기존 컨트롤러 메서드는 그대로 `BoothService.uploadBoothsByCsv(...)`를 호출하고 있으므로, 서비스 확장만으로 API 동작이 B2B 온보딩 형태로 바뀌도록 유지했다.

---

## 3. 정확한 변경 위치

### 3-1. `BoothService.java`

- 의존성 추가: `91~95행`
  - `BoothAdminRepository`
  - `PasswordEncoder`
- CSV 업로드 메서드 확장: `109~140행`
- CSV 파싱 / 검증 로직: `308~370행`
- 부스 관리자 생성 로직: `373~415행`
- 로그인 ID 생성 / 임시 비밀번호 생성 로직: `407~448행`

### 3-2. `BoothCsvUploadResDto.java`

- 응답 필드 확장: `8~17행`
  - `adminCreatedCount` 추가

### 3-3. `GlobalExceptionHandler.java`

- `IllegalArgumentException -> 400` 매핑 추가: `58~66행`

### 3-4. `BoothCsvUploadServiceTest.java`

- 성공/실패 시나리오 테스트 보강: `64~152행`

---

## 4. 구현 상세

## 4-1. CSV 입력 형식

이번 구현에서 기대하는 CSV 헤더는 아래 순서다.

```text
boothName,locationCode,openTime,closeTime,adminName,adminEmail,adminCompany
```

각 행은 정확히 7개 컬럼이어야 하며, 구현상 아래 규칙을 적용했다.

- `boothName`: 필수
- `adminEmail`: 필수
- `locationCode`: 선택
- `adminName`: 선택
- `adminCompany`: 선택
- `openTime`, `closeTime`: 비어 있으면 `null` 허용
- `openTime`, `closeTime`가 존재할 경우 `"HH:mm:ss"` 형식 강제
- 두 시간이 모두 있을 때 `closeTime > openTime` 이어야 함

즉, 다음과 같은 경우 즉시 예외가 발생한다.

- 컬럼 수가 7개가 아님
- `boothName` 누락
- `adminEmail` 누락
- 시간 형식 불일치
- 운영 종료 시간이 시작 시간보다 빠르거나 같음

---

## 4-2. 부스 일괄 생성 흐름

`BoothService.uploadBoothsByCsv(...)`는 아래 순서로 동작한다.

1. 행사 존재 여부 확인
2. 빈 파일 여부 확인
3. CSV를 읽어 `ParsedBoothCsvRow` 리스트 생성
4. 파싱된 행을 `Booth` 엔티티 리스트로 변환
5. `boothRepository.saveAll(booths)` 수행
6. 저장된 `Booth.id`를 사용해 `BoothAdmin` 리스트 생성
7. `boothAdminRepository.saveAll(boothAdmins)` 수행
8. 부스 수 / 관리자 계정 수를 응답 DTO로 반환

여기서 중요한 점은 `BoothAdmin` 생성 시 CSV의 각 행과 `saveAll()` 결과 리스트를 같은 index로 매칭했다는 점이다.  
즉, 첫 번째 CSV 행으로 생성된 부스의 ID를 첫 번째 관리자 계정의 `boothId`로 연결한다.

---

## 4-3. 부스 관리자 계정 생성 규칙

프롬프트의 규칙에 맞춰 아래 로직을 구현했다.

### `loginId`

```java
"event" + eventId + "_" + UUID.randomUUID().toString().substring(0, 8)
```

예시:

```text
event5_a8b9c2d3
```

구현 시 중복 충돌 가능성을 제거하기 위해 `boothAdminRepository.findByLoginId(loginId)`가 비어 있을 때까지 반복 생성하도록 만들었다.

### `password`

- 영문 + 숫자 조합
- 길이 8자리
- 최소 1개의 영문, 최소 1개의 숫자 보장

생성 후 반드시 아래처럼 저장했다.

```java
passwordEncoder.encode(rawPassword)
```

즉, DB에는 평문이 아니라 암호화된 값만 저장된다.

---

## 4-4. 예외 처리와 롤백

이번 구현에서 CSV 파싱/검증 오류는 `IllegalArgumentException`으로 발생시켰다.

이 예외가 발생하면:

- `@Transactional(rollbackFor = Exception.class)`에 의해 부스 insert와 관리자 insert가 모두 롤백된다.
- `GlobalExceptionHandler`가 이를 받아 `400 Bad Request`로 응답한다.
- 응답 메시지에는 실제 CSV 오류 위치와 원인이 포함된다.

예:

- `CSV 파싱 오류: 2번째 줄의 openTime 형식이 올바르지 않습니다.`
- `CSV 파싱 오류: 2번째 줄의 adminEmail 값이 비어 있습니다.`

---

## 5. 수정된 `BoothService.java` 전체 코드

```java
package com.freeline.domain.booth.service;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.nio.charset.StandardCharsets;
import java.security.SecureRandom;
import java.time.LocalTime;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;
import java.util.UUID;

import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.multipart.MultipartFile;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import com.freeline.common.error.ErrorCode;
import com.freeline.common.error.exception.BusinessException;
import com.freeline.common.file.dto.FileInfo;
import com.freeline.common.file.service.FileService;
import com.freeline.domain.auth.entity.BoothAdmin;
import com.freeline.domain.auth.repository.BoothAdminRepository;
import com.freeline.domain.booth.converter.BoothConverter;
import com.freeline.domain.booth.dto.request.BoothCreateReqDto;
import com.freeline.domain.booth.dto.request.BoothPolicyUpdateReqDto;
import com.freeline.domain.booth.dto.request.BoothStatusUpdateReqDto;
import com.freeline.domain.booth.dto.request.BoothUpdateReqDto;
import com.freeline.domain.booth.dto.response.BoothCalledUserResDto;
import com.freeline.domain.booth.dto.response.BoothCreateResDto;
import com.freeline.domain.booth.dto.response.BoothCsvUploadResDto;
import com.freeline.domain.booth.dto.response.BoothGoodsResDto;
import com.freeline.domain.booth.dto.response.BoothImageUploadResDto;
import com.freeline.domain.booth.dto.response.BoothListResDto;
import com.freeline.domain.booth.dto.response.BoothPolicyResDto;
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
import com.freeline.domain.event.repository.EventPolicyRepository;
import com.freeline.domain.event.repository.EventRepository;

@Slf4j
@Service
@Transactional
@RequiredArgsConstructor
public class BoothService {

    private static final String BOOTH_DIRECTORY = "booth";
    private static final DateTimeFormatter CSV_TIME_FORMATTER = DateTimeFormatter.ofPattern("HH:mm:ss");
    private static final int CSV_COLUMN_COUNT = 7;
    private static final int RANDOM_PASSWORD_LENGTH = 8;
    private static final String PASSWORD_ALPHABET = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ";
    private static final String PASSWORD_DIGITS = "0123456789";
    private static final String PASSWORD_ALLOW_BASE = PASSWORD_ALPHABET + PASSWORD_DIGITS;
    private static final SecureRandom RANDOM = new SecureRandom();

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
    private final BoothAdminRepository boothAdminRepository;
    private final EventRepository eventRepository;
    private final EventPolicyRepository eventPolicyRepository;
    private final FileService fileService;
    private final PasswordEncoder passwordEncoder;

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

        final List<ParsedBoothCsvRow> parsedRows = parseBoothsFromCsv(file);
        final List<Booth> booths = parsedRows.stream()
                .map(row -> Booth.builder()
                        .eventId(eventId)
                        .name(row.boothName())
                        .locationCode(row.locationCode())
                        .openTime(row.openTime())
                        .closeTime(row.closeTime())
                        .emergencyClosed(false)
                        .build())
                .toList();
        final List<Booth> savedBooths = boothRepository.saveAll(booths);
        final List<BoothAdmin> boothAdmins = createBoothAdmins(eventId, parsedRows, savedBooths);
        boothAdminRepository.saveAll(boothAdmins);

        log.info("[Booth] CSV bulk upload completed {eventId: {}, boothCount: {}, boothAdminCount: {}}",
                eventId, savedBooths.size(), boothAdmins.size());

        return BoothCsvUploadResDto.builder()
                .eventId(eventId)
                .importedCount(savedBooths.size())
                .adminCreatedCount(boothAdmins.size())
                .build();
    }

    @Transactional(readOnly = true)
    public List<BoothListResDto> getBooths(final Long eventId) {
        validateEventExists(eventId);

        return boothRepository.findAllByEventIdOrderByIdAsc(eventId)
                .stream()
                .map(BoothConverter::toBoothListResDto)
                .toList();
    }

    @Transactional(readOnly = true)
    public BoothResDto getBooth(final Long boothId) {
        final Booth booth = getBoothEntity(boothId);
        final long waitingCount = boothWaitingRepository.countByBoothIdAndStatus(boothId, WaitingStatus.WAITING);
        final Optional<BoothPolicy> boothPolicy = boothPolicyRepository.findByBoothId(boothId);
        final List<BoothGoodsResDto> goods = boothGoodsRepository.findAllByBoothIdOrderByIdAsc(boothId)
                .stream()
                .map(BoothConverter::toBoothGoodsResDto)
                .toList();

        return BoothConverter.toBoothResDto(
                booth,
                waitingCount,
                boothPolicy.map(BoothPolicy::getCallCount).orElse(0),
                boothPolicy.map(BoothPolicy::getCallValidTime).orElse(0),
                goods
        );
    }

    @Transactional(readOnly = true)
    public BoothQueueResDto getBoothQueue(final Long boothId) {
        getBoothEntity(boothId);

        final long backQueueCount = boothWaitingRepository.countByBoothIdAndStatus(boothId, WaitingStatus.WAITING);
        final long frontQueueCount = boothWaitingRepository.countByBoothIdAndStatusIn(boothId, FRONT_QUEUE_STATUSES);
        final int frontQueueLimit = boothPolicyRepository.findByBoothId(boothId)
                .map(BoothPolicy::getCallCount)
                .filter(count -> count > 0)
                .orElse(5);

        final List<BoothQueueEntryResDto> frontQueue = boothWaitingRepository
                .findAllByBoothIdAndStatusInOrderByWaitingNumberAsc(boothId, FRONT_QUEUE_STATUSES)
                .stream()
                .limit(frontQueueLimit)
                .map(BoothConverter::toBoothQueueEntryResDto)
                .toList();

        final BoothCalledUserResDto currentCalledUser = boothWaitingRepository
                .findFirstByBoothIdAndStatusOrderByCalledAtDesc(boothId, WaitingStatus.CALLED)
                .map(BoothConverter::toBoothCalledUserResDto)
                .orElse(null);

        return BoothQueueResDto.builder()
                .boothId(boothId)
                .backQueueCount(backQueueCount)
                .frontQueueCount(frontQueueCount)
                .frontQueue(frontQueue)
                .currentCalledUser(currentCalledUser)
                .build();
    }

    @Transactional(readOnly = true)
    public BoothPolicyResDto getBoothPolicy(final Long boothId) {
        final Booth booth = getBoothEntity(boothId);

        return boothPolicyRepository.findByBoothId(boothId)
                .map(boothPolicy -> BoothConverter.toBoothPolicyResDto(boothId, boothPolicy))
                .orElseGet(() -> eventPolicyRepository.findByEvent_Id(booth.getEventId())
                        .map(eventPolicy -> BoothConverter.toBoothPolicyResDto(boothId, eventPolicy))
                        .orElseThrow(() -> new BoothException(ErrorCode.NOT_FOUND)));
    }

    public BoothPolicyResDto upsertBoothPolicy(final Long boothId, final BoothPolicyUpdateReqDto request) {
        getBoothEntity(boothId);

        final BoothPolicy saved = boothPolicyRepository.findByBoothId(boothId)
                .map(existingPolicy -> {
                    existingPolicy.updatePolicy(
                            request.staySeconds(),
                            request.maxWaitingCount(),
                            request.callCount(),
                            request.callValidSeconds(),
                            request.deferLimit()
                    );
                    return existingPolicy;
                })
                .orElseGet(() -> boothPolicyRepository.save(
                        BoothConverter.toBoothPolicyEntity(boothId, request)
                ));

        log.info("[Booth] policy upsert completed {boothId: {}}", boothId);

        return BoothConverter.toBoothPolicyResDto(boothId, saved);
    }

    public BoothStatusResDto updateBoothStatus(final Long boothId, final BoothStatusUpdateReqDto request) {
        final Booth booth = getBoothEntity(boothId);
        booth.updateEmergencyClosed(request.isEmergencyClosed());

        log.info("[Booth] 운영 상태 변경 완료 {id: {}, emergencyClosed: {}}", booth.getId(), booth.isEmergencyClosed());

        return BoothConverter.toBoothStatusResDto(booth);
    }

    public BoothImageUploadResDto uploadBoothImage(
            final Long boothId,
            final MultipartFile file,
            final boolean representative
    ) {
        getBoothEntity(boothId);

        final FileInfo uploadedFile = fileService.uploadFile(file, BOOTH_DIRECTORY);
        final BoothImage boothImage = BoothImage.builder()
                .boothId(boothId)
                .imagePath(uploadedFile.fileUrl())
                .representative(representative)
                .build();
        final BoothImage saved = boothImageRepository.save(boothImage);

        if (representative) {
            boothImageRepository.findAllByBoothIdOrderByIdAsc(boothId).stream()
                    .filter(image -> !image.getId().equals(saved.getId()) && image.isRepresentative())
                    .forEach(image -> image.updateRepresentative(false));
        }

        log.info("[Booth] image upload completed {boothImageId: {}, boothId: {}, representative: {}}",
                saved.getId(), boothId, saved.isRepresentative());

        return BoothConverter.toBoothImageUploadResDto(saved);
    }

    public BoothCreateResDto updateBooth(final Long boothId, final BoothUpdateReqDto request) {
        final Booth booth = getBoothEntity(boothId);
        validateOperatingHours(request.openTime(), request.closeTime());

        booth.updateInfo(request.name(), request.locationCode(), request.openTime(), request.closeTime());

        log.info("[Booth] 정보 수정 완료 {id: {}, locationCode: {}}", booth.getId(), booth.getLocationCode());

        return BoothConverter.toBoothCreateResDto(booth);
    }

    public void deleteBooth(final Long boothId) {
        final Booth booth = getBoothEntity(boothId);
        boothRepository.delete(booth);

        log.info("[Booth] 삭제 완료 {id: {}, eventId: {}}", booth.getId(), booth.getEventId());
    }

    private Booth getBoothEntity(final Long boothId) {
        return boothRepository.findById(boothId)
                .orElseThrow(() -> new BoothException(ErrorCode.BOOTH_NOT_FOUND));
    }

    private void validateEventExists(final Long eventId) {
        if (!eventRepository.existsById(eventId)) {
            throw new EventException(ErrorCode.EVENT_NOT_FOUND);
        }
    }

    private void validateOperatingHours(final LocalTime openTime, final LocalTime closeTime) {
        if (!closeTime.isAfter(openTime)) {
            throw new BoothException(ErrorCode.INVALID_BOOTH_OPERATING_HOURS);
        }
    }

    private List<ParsedBoothCsvRow> parseBoothsFromCsv(final MultipartFile file) {
        final List<ParsedBoothCsvRow> rows = new ArrayList<>();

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

                rows.add(parseBoothRow(line, lineNumber));
            }
        } catch (IOException ex) {
            throw new IllegalArgumentException("CSV 파일을 읽는 중 오류가 발생했습니다.", ex);
        }

        return rows;
    }

    private ParsedBoothCsvRow parseBoothRow(final String line, final int lineNumber) {
        final String[] columns = line.split(",", -1);
        if (columns.length != CSV_COLUMN_COUNT) {
            throw new IllegalArgumentException("CSV 파싱 오류: " + lineNumber + "번째 줄은 7개 컬럼이어야 합니다.");
        }

        final String boothName = getColumn(columns, 0);
        final String locationCode = getColumn(columns, 1);
        final LocalTime openTime = parseCsvTime(getColumn(columns, 2), "openTime", lineNumber);
        final LocalTime closeTime = parseCsvTime(getColumn(columns, 3), "closeTime", lineNumber);
        final String adminName = getColumn(columns, 4);
        final String adminEmail = getColumn(columns, 5);
        final String adminCompany = getColumn(columns, 6);

        if (boothName == null) {
            throw new IllegalArgumentException("CSV 파싱 오류: " + lineNumber + "번째 줄의 boothName 값이 비어 있습니다.");
        }

        if (adminEmail == null) {
            throw new IllegalArgumentException("CSV 파싱 오류: " + lineNumber + "번째 줄의 adminEmail 값이 비어 있습니다.");
        }

        if (openTime != null && closeTime != null && !closeTime.isAfter(openTime)) {
            throw new IllegalArgumentException("CSV 파싱 오류: " + lineNumber + "번째 줄의 운영 시간이 올바르지 않습니다.");
        }

        return new ParsedBoothCsvRow(
                boothName,
                locationCode,
                openTime,
                closeTime,
                adminName,
                adminEmail,
                adminCompany
        );
    }

    private List<BoothAdmin> createBoothAdmins(
            final Long eventId,
            final List<ParsedBoothCsvRow> parsedRows,
            final List<Booth> savedBooths
    ) {
        final List<BoothAdmin> boothAdmins = new ArrayList<>();

        for (int i = 0; i < parsedRows.size(); i++) {
            final ParsedBoothCsvRow row = parsedRows.get(i);
            final Booth booth = savedBooths.get(i);
            final String rawPassword = generateRandomPassword();

            boothAdmins.add(BoothAdmin.builder()
                    .boothId(booth.getId())
                    .loginId(generateLoginId(eventId))
                    .password(passwordEncoder.encode(rawPassword))
                    .name(row.adminName())
                    .email(row.adminEmail())
                    .company(row.adminCompany())
                    .build());
        }

        return boothAdmins;
    }

    private String getColumn(final String[] columns, final int index) {
        if (index >= columns.length) {
            return null;
        }

        final String value = columns[index].trim();
        return value.isEmpty() ? null : value;
    }

    private String generateLoginId(final Long eventId) {
        String loginId;

        do {
            loginId = "event" + eventId + "_" + UUID.randomUUID().toString().substring(0, 8);
        } while (boothAdminRepository.findByLoginId(loginId).isPresent());

        return loginId;
    }

    private String generateRandomPassword() {
        final List<Character> passwordCharacters = new ArrayList<>();
        passwordCharacters.add(PASSWORD_ALPHABET.charAt(RANDOM.nextInt(PASSWORD_ALPHABET.length())));
        passwordCharacters.add(PASSWORD_DIGITS.charAt(RANDOM.nextInt(PASSWORD_DIGITS.length())));

        while (passwordCharacters.size() < RANDOM_PASSWORD_LENGTH) {
            passwordCharacters.add(PASSWORD_ALLOW_BASE.charAt(RANDOM.nextInt(PASSWORD_ALLOW_BASE.length())));
        }

        for (int i = passwordCharacters.size() - 1; i > 0; i--) {
            final int swapIndex = RANDOM.nextInt(i + 1);
            final char current = passwordCharacters.get(i);
            passwordCharacters.set(i, passwordCharacters.get(swapIndex));
            passwordCharacters.set(swapIndex, current);
        }

        final StringBuilder password = new StringBuilder(RANDOM_PASSWORD_LENGTH);
        for (char character : passwordCharacters) {
            password.append(character);
        }

        return password.toString();
    }

    private LocalTime parseCsvTime(final String value, final String fieldName, final int lineNumber) {
        if (value == null) {
            return null;
        }

        try {
            return LocalTime.parse(value, CSV_TIME_FORMATTER);
        } catch (DateTimeParseException ex) {
            throw new IllegalArgumentException(
                    "CSV 파싱 오류: " + lineNumber + "번째 줄의 " + fieldName + " 형식이 올바르지 않습니다.",
                    ex
            );
        }
    }

    private record ParsedBoothCsvRow(
            String boothName,
            String locationCode,
            LocalTime openTime,
            LocalTime closeTime,
            String adminName,
            String adminEmail,
            String adminCompany
    ) {
    }
}
```

---

## 6. 수정/추가된 DTO 및 보조 코드 스니펫

## 6-1. `BoothCsvUploadResDto.java`

```java
package com.freeline.domain.booth.dto.response;

import lombok.Builder;

import io.swagger.v3.oas.annotations.media.Schema;

@Builder
public record BoothCsvUploadResDto(

        @Schema(description = "행사 ID", example = "5")
        Long eventId,

        @Schema(description = "등록된 부스 수", example = "12")
        int importedCount,

        @Schema(description = "생성된 부스 관리자 계정 수", example = "12")
        int adminCreatedCount
) {
}
```

## 6-2. `GlobalExceptionHandler.java` 추가 부분

```java
@ExceptionHandler(IllegalArgumentException.class)
public ResponseEntity<BaseResponse<ErrorResponse>> handleIllegalArgumentException(
        final IllegalArgumentException ex,
        final HttpServletRequest request
) {
    LoggingUtils.logException("IllegalArgumentException 발생", ex, request);
    final ErrorResponse response = ErrorResponse.of(request, ErrorCode.INVALID_INPUT, ex.getMessage());
    return ResponseEntity.status(HttpStatus.BAD_REQUEST)
            .body(BaseResponse.fail(response, HttpStatus.BAD_REQUEST));
}
```

설명:

- 기존에는 CSV 파싱 오류가 `IllegalArgumentException`으로 발생하면 공통 `Exception` 핸들러에 걸려 500으로 처리될 수 있었다.
- 이번 변경으로 CSV 형식 오류는 400 Bad Request로 명확히 내려간다.

---

## 7. API 상세 명세서

## 7-1. Endpoint

```http
POST /api/v1/events/{eventId}/booths/csv
```

### HTTP Method

- `POST`

### Content-Type

- `multipart/form-data`

### Path Variable

- `eventId` : 생성 대상 행사 ID

### Multipart Part

- `file` : CSV 파일

---

## 7-2. CSV 파일 형식

### 헤더 순서

```csv
boothName,locationCode,openTime,closeTime,adminName,adminEmail,adminCompany
```

### 컬럼 설명

| 컬럼명 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `boothName` | string | Y | 부스명 |
| `locationCode` | string | N | 부스 위치 코드 |
| `openTime` | string | N | 운영 시작 시간, `HH:mm:ss` |
| `closeTime` | string | N | 운영 종료 시간, `HH:mm:ss` |
| `adminName` | string | N | 부스 관리자 이름 |
| `adminEmail` | string | Y | 부스 관리자 이메일 |
| `adminCompany` | string | N | 부스 관리자 소속 |

### 검증 규칙

- 각 데이터 행은 정확히 7개 컬럼이어야 한다.
- `boothName`, `adminEmail`은 비어 있을 수 없다.
- `openTime`, `closeTime`이 존재하면 `HH:mm:ss` 형식이어야 한다.
- `openTime`, `closeTime`이 모두 존재하면 `closeTime > openTime` 이어야 한다.
- 하나의 행이라도 검증에 실패하면 전체 작업이 롤백된다.

### 계정 생성 규칙

- `loginId`: `event{eventId}_{UUID앞8자리}`
- `password`: 영문+숫자 8자리 랜덤 생성
- DB 저장 시 비밀번호는 `PasswordEncoder.encode(...)`로 암호화
- 응답에는 평문 비밀번호를 노출하지 않음

---

## 7-3. 성공 응답 예시

### HTTP Status

```http
201 Created
```

### Response Body Example

```json
{
  "success": true,
  "data": {
    "eventId": 5,
    "importedCount": 2,
    "adminCreatedCount": 2
  },
  "error": null,
  "timestamp": "2026-03-24 21:00:00"
}
```

설명:

- `importedCount`: 생성된 부스 수
- `adminCreatedCount`: 생성된 부스 관리자 계정 수

---

## 7-4. 실패 응답 예시

### 케이스 1: `adminEmail` 누락

```http
400 Bad Request
```

```json
{
  "success": false,
  "data": null,
  "error": {
    "status": "INVALID_INPUT",
    "message": "CSV 파싱 오류: 2번째 줄의 adminEmail 값이 비어 있습니다.",
    "method": "POST",
    "requestUri": "/api/v1/events/5/booths/csv",
    "errors": []
  },
  "timestamp": "2026-03-24 21:00:00"
}
```

### 케이스 2: 시간 형식 불일치

```http
400 Bad Request
```

```json
{
  "success": false,
  "data": null,
  "error": {
    "status": "INVALID_INPUT",
    "message": "CSV 파싱 오류: 2번째 줄의 openTime 형식이 올바르지 않습니다.",
    "method": "POST",
    "requestUri": "/api/v1/events/5/booths/csv",
    "errors": []
  },
  "timestamp": "2026-03-24 21:00:00"
}
```

### 케이스 3: 빈 파일 업로드

```http
400 Bad Request
```

```json
{
  "success": false,
  "data": null,
  "error": {
    "status": "FILE_EMPTY",
    "message": "빈 파일은 업로드할 수 없습니다.",
    "method": "POST",
    "requestUri": "/api/v1/events/5/booths/csv",
    "errors": []
  },
  "timestamp": "2026-03-24 21:00:00"
}
```

---

## 8. 테스트 코드 요약

`BoothCsvUploadServiceTest.java`에서 아래 3가지를 검증했다.

1. 정상 CSV 업로드 시
   - 부스 2건 생성
   - 관리자 계정 2건 생성
   - 응답의 `importedCount`, `adminCreatedCount`가 모두 2인지 검증

2. `openTime` 형식 오류 시
   - `IllegalArgumentException` 발생
   - `boothRepository.saveAll(...)` 미호출
   - `boothAdminRepository.saveAll(...)` 미호출

3. `adminEmail` 누락 시
   - `IllegalArgumentException` 발생
   - 부스 저장 / 관리자 저장 모두 미호출

즉, 파싱 단계에서 실패하면 실제 DB 저장 단계로 내려가지 않음을 테스트로 확인했다.

---

## 9. 검증 명령과 결과

실행한 명령:

```bash
.\gradlew.bat checkstyleMain checkstyleTest test --tests com.freeline.domain.booth.service.BoothCsvUploadServiceTest
```

결과:

- `compileJava` 성공
- `checkstyleMain` 성공
- `compileTestJava` 성공
- `checkstyleTest` 성공
- `BoothCsvUploadServiceTest` 성공
- 최종 `BUILD SUCCESSFUL`

---

## 10. 최종 정리

이번 작업으로 기존 CSV 부스 등록 API는 아래 성격으로 확장되었다.

- 부스와 부스 관리자 계정을 한 번에 생성하는 B2B 온보딩 API
- CSV 7컬럼 기반 파싱 및 검증
- 부스 1차 저장 후 PK 기반 관리자 계정 매핑
- UUID 기반 로그인 ID 생성
- 영문+숫자 8자리 초기 비밀번호 생성
- `PasswordEncoder`를 통한 암호화 저장
- 형식 오류 발생 시 전체 롤백
- 400 응답으로 상세한 CSV 오류 사유 반환

즉, 운영자는 CSV 파일 1회 업로드만으로 부스 생성과 관리자 계정 생성까지 완료할 수 있고, 입력 오류가 있으면 부분 저장 없이 전체가 안전하게 실패하도록 정리되었다.
