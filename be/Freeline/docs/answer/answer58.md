# prompt58 결과 보고서

## 1. 결론

이번 작업에서는 이미지 업로드 기능은 유지한 상태에서, Checkstyle 및 정적 분석 경고가 발생하던 스타일/구조 문제를 정리했습니다.

핵심 반영 사항은 아래와 같습니다.

- `EventService.java`의 `static import` 전부 제거
- `EventConverter.toEntity()`, `EventConverter.toEventResDto()`처럼 **클래스명 포함 정적 참조**로 통일
- `EventService.java`, `EventController.java`의 import 순서를 프로젝트 Checkstyle 규칙에 맞게 정렬
- `EventService.getEvents()`에서 미사용 `eventAdminId` 제거
- `TimeUtils.nowDateTime()`을 인스턴스가 아닌 **클래스 정적 호출**로 변경
- 메서드 참조 가능한 부분은 `EventConverter::toEventListResDto`로 정리
- `application.yml`의 `firebase.service-account-path`를 실제 `@ConfigurationProperties` 매핑명인 `firebase.service-account-base64`로 수정
- 매핑 클래스가 없는 `app.database.reset-on-startup` 제거
- `application-live.yml`에도 동일한 Firebase 키명을 맞춰 추가

검증 결과:

- `./gradlew compileJava` 통과
- `./gradlew checkstyleMain` 통과

즉 현재 상태는 **static import 없이**, **Checkstyle 규칙을 통과하는 형태**로 정리된 상태입니다.

---

## 2. 적용한 팀 규칙

이번 수정은 아래 규칙 파일 기준으로 맞췄습니다.

- `config/checkstyle/checkstyle.xml`
- `config/codestyle/intellij-java-codestyle.xml`
- `config/STYLE_SETUP.md`
- `Freeline.md`

특히 실제로 영향이 있었던 규칙은 다음 3가지입니다.

- `AvoidStaticImport`
- `ImportOrder`
- 불필요 경고 제거(미사용 파라미터, TODO, 잘못된 설정 키)

---

## 3. 최종 코드

## 3-1. EventService.java 전체 코드

```java
package com.freeline.domain.event.service;

import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.Collections;
import java.util.List;

import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.util.StringUtils;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import com.freeline.common.error.ErrorCode;
import com.freeline.common.file.dto.FileInfo;
import com.freeline.common.file.service.FileService;
import com.freeline.common.file.util.CloudflareStorageUtil;
import com.freeline.common.util.TimeUtils;
import com.freeline.domain.boothmap.entity.EventMap;
import com.freeline.domain.boothmap.repository.EventMapRepository;
import com.freeline.domain.event.converter.EventConverter;
import com.freeline.domain.event.converter.EventPolicyConverter;
import com.freeline.domain.event.dto.request.EventCreateReqDto;
import com.freeline.domain.event.dto.request.EventPolicyReqDto;
import com.freeline.domain.event.dto.request.EventUpdateReqDto;
import com.freeline.domain.event.dto.response.BoothCongestionDto;
import com.freeline.domain.event.dto.response.DashboardSummaryDto;
import com.freeline.domain.event.dto.response.EventDashboardResDto;
import com.freeline.domain.event.dto.response.EventDeleteResDto;
import com.freeline.domain.event.dto.response.EventDetailResDto;
import com.freeline.domain.event.dto.response.EventListResDto;
import com.freeline.domain.event.dto.response.EventPolicyResDto;
import com.freeline.domain.event.dto.response.EventResDto;
import com.freeline.domain.event.dto.response.EventUpdateResDto;
import com.freeline.domain.event.dto.response.TopWaitingBoothDto;
import com.freeline.domain.event.entity.Event;
import com.freeline.domain.event.entity.EventPolicy;
import com.freeline.domain.event.entity.EventStatus;
import com.freeline.domain.event.exception.EventException;
import com.freeline.domain.event.repository.EventPolicyRepository;
import com.freeline.domain.event.repository.EventRepository;

@Slf4j
@Service
@Transactional
@RequiredArgsConstructor
public class EventService {

    private static final String EVENT_THUMBNAIL_DIRECTORY = "events";

    private final EventRepository eventRepository;
    private final EventMapRepository eventMapRepository;
    private final EventPolicyRepository eventPolicyRepository;
    private final FileService fileService;
    private final CloudflareStorageUtil cloudflareStorageUtil;

    @Transactional(rollbackFor = Exception.class)
    public EventResDto createEvent(final Long eventAdminId, final EventCreateReqDto request) {
        validateEventPeriod(request.startDate(), request.endDate());

        String uploadedThumbnailUrl = null;

        try {
            final String thumbnailImageUrl = resolveThumbnailImageUrl(request);
            uploadedThumbnailUrl = thumbnailImageUrl;

            final Event event = EventConverter.toEntity(eventAdminId, request, thumbnailImageUrl, EventStatus.DRAFT);
            final Event saved = eventRepository.saveAndFlush(event);

            log.info("[Event] create completed {id: {}, adminId: {}, status: {}, hasThumbnail: {}}",
                    saved.getId(),
                    saved.getEventAdminId(),
                    saved.getStatus(),
                    StringUtils.hasText(saved.getThumbnailImageUrl()));

            return EventConverter.toEventResDto(saved);
        } catch (final RuntimeException ex) {
            cleanupUploadedThumbnail(uploadedThumbnailUrl, request);
            throw ex;
        }
    }

    @Transactional(readOnly = true)
    public Page<EventListResDto> getEvents(
            final String status,
            final int page,
            final int size
    ) {
        final Pageable pageable = PageRequest.of(page, size, Sort.by(Sort.Direction.DESC, "createdAt"));
        final Page<Event> eventPage;

        if ("ALL".equalsIgnoreCase(status)) {
            eventPage = eventRepository.findAll(pageable);
        } else {
            final EventStatus eventStatus = parseEventStatus(status);
            eventPage = eventRepository.findAllByStatus(eventStatus, pageable);
        }

        return eventPage.map(EventConverter::toEventListResDto);
    }

    @Transactional(readOnly = true)
    public EventDetailResDto getEventDetail(
            final Long eventAdminId,
            final Long eventId,
            final Boolean includeBooths
    ) {
        final Event event = getAuthorizedEvent(eventAdminId, eventId);

        return EventConverter.toEventDetailResDto(
                event,
                Boolean.TRUE.equals(includeBooths) ? Collections.emptyList() : null
        );
    }

    @Transactional(readOnly = true)
    public EventDashboardResDto getEventDashboard(final Long eventAdminId, final Long eventId) {
        final Event event = getAuthorizedEvent(eventAdminId, eventId);

        if (event.getStatus() != EventStatus.OPEN) {
            throw new EventException(ErrorCode.EVENT_NOT_OPEN_FOR_DASHBOARD);
        }

        // 현재 대시보드는 Booth/Waiting 도메인 집계 연동 전까지 임시 집계값을 반환한다.
        final DashboardSummaryDto summary = DashboardSummaryDto.builder()
                .totalWaitingTeams(156)
                .totalCompletedTeams(430)
                .averageWaitingTime(45)
                .activeBoothsCount(12)
                .build();
        final BoothCongestionDto boothCongestion = BoothCongestionDto.builder()
                .smooth(8)
                .normal(3)
                .congested(1)
                .build();
        final List<TopWaitingBoothDto> topWaitingBooths = List.of(
                TopWaitingBoothDto.builder()
                        .boothId(15L)
                        .name("인기 굿즈존")
                        .waitingTeams(45)
                        .expectedWaitMin(90)
                        .build()
        );

        return EventConverter.toEventDashboardResDto(
                event,
                summary,
                boothCongestion,
                topWaitingBooths,
                TimeUtils.nowDateTime()
        );
    }

    public EventUpdateResDto updateEvent(
            final Long eventAdminId,
            final Long eventId,
            final Boolean validateOnly,
            final EventUpdateReqDto request
    ) {
        final Event event = getAuthorizedEvent(eventAdminId, eventId);
        final EventStatus requestedStatus = parseEventStatus(request.status());
        final LocalDate nextStartDate = request.startDate() != null ? request.startDate() : event.getStartDate();
        final LocalDate nextEndDate = request.endDate() != null ? request.endDate() : event.getEndDate();

        validateEventPeriod(nextStartDate, nextEndDate);

        if (requestedStatus == EventStatus.OPEN) {
            validateMapImageForOpen(eventId);
        }

        if (Boolean.TRUE.equals(validateOnly)) {
            final EventStatus responseStatus = requestedStatus != null ? requestedStatus : event.getStatus();
            return EventConverter.toEventUpdateResDto(event.getId(), responseStatus, event.getUpdatedAt());
        }

        event.update(
                request.name(),
                request.startDate(),
                request.endDate(),
                request.openTime(),
                request.closeTime(),
                request.locationAddress(),
                request.thumbnailImageUrl(),
                requestedStatus
        );

        final Event saved = eventRepository.saveAndFlush(event);

        log.info("[Event] update completed {id: {}, adminId: {}, status: {}, validateOnly: false}",
                saved.getId(),
                saved.getEventAdminId(),
                saved.getStatus());

        return EventConverter.toEventUpdateResDto(saved);
    }

    public EventPolicyResDto upsertEventPolicy(
            final Long eventAdminId,
            final Long eventId,
            final EventPolicyReqDto request
    ) {
        final Event event = getAuthorizedEvent(eventAdminId, eventId);

        final EventPolicy eventPolicy = eventPolicyRepository.findByEvent_Id(eventId)
                .map(existingPolicy -> {
                    existingPolicy.updatePolicy(
                            request.defaultStaySec(),
                            request.defaultMaxWaiting(),
                            request.defaultCallCount(),
                            request.defaultCallTtl(),
                            request.defaultDeferLimit()
                    );
                    return existingPolicy;
                })
                .orElseGet(() -> {
                    final EventPolicy newPolicy = EventPolicyConverter.toEntity(event, request);
                    event.assignPolicy(newPolicy);
                    return newPolicy;
                });

        final EventPolicy saved = eventPolicyRepository.saveAndFlush(eventPolicy);

        log.info("[EventPolicy] upsert completed {policyId: {}, eventId: {}, adminId: {}}",
                saved.getId(),
                eventId,
                eventAdminId);

        return EventPolicyConverter.toEventPolicyResDto(saved);
    }

    public EventDeleteResDto deleteEvent(
            final Long eventAdminId,
            final Long eventId,
            final Boolean cascade
    ) {
        final Event event = getAuthorizedEvent(eventAdminId, eventId);

        if (event.getStatus() == EventStatus.OPEN) {
            throw new EventException(ErrorCode.CANNOT_DELETE_OPEN_EVENT);
        }

        eventRepository.delete(event);

        final LocalDateTime deletedAt = TimeUtils.nowDateTime();

        log.info("[Event] delete completed {id: {}, adminId: {}, cascade: {}}",
                event.getId(),
                event.getEventAdminId(),
                cascade);

        return EventConverter.toEventDeleteResDto(event.getId(), deletedAt);
    }

    private Event getAuthorizedEvent(final Long eventAdminId, final Long eventId) {
        final Event event = eventRepository.findById(eventId)
                .orElseThrow(() -> new EventException(ErrorCode.EVENT_NOT_FOUND));

        validateEventOwnership(eventAdminId, event);
        return event;
    }

    private void validateEventPeriod(final LocalDate startDate, final LocalDate endDate) {
        if (endDate.isBefore(startDate)) {
            throw new EventException(ErrorCode.INVALID_EVENT_PERIOD);
        }
    }

    private void validateEventOwnership(final Long eventAdminId, final Event event) {
        if (!event.getEventAdminId().equals(eventAdminId)) {
            throw new EventException(ErrorCode.ACCESS_DENIED);
        }
    }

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

    private void validateMapImageForOpen(final Long eventId) {
        final EventMap eventMap = eventMapRepository.findFirstByEventIdAndVisibleTrueOrderByIdDesc(eventId)
                .or(() -> eventMapRepository.findFirstByEventIdOrderByIdDesc(eventId))
                .orElseThrow(() -> new EventException(ErrorCode.MAP_IMAGE_REQUIRED_FOR_OPEN));

        if (!StringUtils.hasText(eventMap.getImagePath())) {
            throw new EventException(ErrorCode.MAP_IMAGE_REQUIRED_FOR_OPEN);
        }
    }

    private EventStatus parseEventStatus(final String status) {
        if (status == null) {
            return null;
        }

        try {
            return EventStatus.valueOf(status.toUpperCase());
        } catch (IllegalArgumentException ex) {
            throw new EventException(ErrorCode.INVALID_INPUT);
        }
    }
}
```

---

## 3-2. EventController.java 전체 코드

```java
package com.freeline.domain.event.controller;

import jakarta.validation.Valid;

import org.springframework.data.domain.Page;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.Authentication;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.PatchMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import lombok.RequiredArgsConstructor;

import com.freeline.common.response.BaseResponse;
import com.freeline.common.response.PageResponse;
import com.freeline.common.util.ResponseUtils;
import com.freeline.domain.event.dto.request.EventCreateReqDto;
import com.freeline.domain.event.dto.request.EventPolicyReqDto;
import com.freeline.domain.event.dto.request.EventUpdateReqDto;
import com.freeline.domain.event.dto.response.EventDashboardResDto;
import com.freeline.domain.event.dto.response.EventDeleteResDto;
import com.freeline.domain.event.dto.response.EventDetailResDto;
import com.freeline.domain.event.dto.response.EventListResDto;
import com.freeline.domain.event.dto.response.EventPolicyResDto;
import com.freeline.domain.event.dto.response.EventResDto;
import com.freeline.domain.event.dto.response.EventUpdateResDto;
import com.freeline.domain.event.service.EventService;

import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;

@Tag(name = "Event", description = "행사 관리 API")
@RestController
@RequestMapping("/api/v1/events")
@RequiredArgsConstructor
public class EventController {

    private final EventService eventService;

    @Operation(summary = "행사 생성", description = "주최자가 신규 행사를 생성합니다.")
    @PostMapping(consumes = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<BaseResponse<EventResDto>> createEventJson(
            final Authentication authentication,
            @Valid @RequestBody final EventCreateReqDto request
    ) {
        final Long eventAdminId = extractId(authentication);
        final EventResDto response = eventService.createEvent(eventAdminId, request);
        return ResponseUtils.created(response);
    }

    @Operation(summary = "행사 생성", description = "주최자가 신규 행사를 생성합니다. multipart/form-data 요청 시 썸네일 파일 업로드를 함께 처리합니다.")
    @PostMapping(consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    public ResponseEntity<BaseResponse<EventResDto>> createEventMultipart(
            final Authentication authentication,
            @Valid @ModelAttribute final EventCreateReqDto request
    ) {
        final Long eventAdminId = extractId(authentication);
        final EventResDto response = eventService.createEvent(eventAdminId, request);
        return ResponseUtils.created(response);
    }

    @Operation(summary = "전체 행사 목록 조회", description = "최신 생성일 기준으로 전체 행사 목록을 조회합니다.")
    @GetMapping
    public ResponseEntity<PageResponse<EventListResDto>> getEvents(
            final Authentication authentication,
            @RequestParam(defaultValue = "ALL") final String status,
            @RequestParam(defaultValue = "0") final int page,
            @RequestParam(defaultValue = "10") final int size
    ) {
        final Page<EventListResDto> response = eventService.getEvents(status, page, size);
        return ResponseUtils.page(response);
    }

    @Operation(summary = "행사 상세 조회", description = "주최자가 본인이 관리하는 행사 상세 정보를 조회합니다.")
    @GetMapping("/{eventId}")
    public ResponseEntity<BaseResponse<EventDetailResDto>> getEventDetail(
            final Authentication authentication,
            @PathVariable final Long eventId,
            @RequestParam(required = false, defaultValue = "false") final Boolean includeBooths
    ) {
        final Long eventAdminId = extractId(authentication);
        final EventDetailResDto response = eventService.getEventDetail(eventAdminId, eventId, includeBooths);
        return ResponseUtils.ok(response);
    }

    @Operation(summary = "행사 운영 대시보드 조회", description = "실시간 행사 운영 현황 대시보드를 조회합니다.")
    @GetMapping("/{eventId}/dashboard")
    public ResponseEntity<BaseResponse<EventDashboardResDto>> getEventDashboard(
            final Authentication authentication,
            @PathVariable final Long eventId
    ) {
        final Long eventAdminId = extractId(authentication);
        final EventDashboardResDto response = eventService.getEventDashboard(eventAdminId, eventId);
        return ResponseUtils.ok(response);
    }

    @Operation(summary = "행사 수정", description = "행사 정보와 상태를 부분 수정합니다.")
    @PatchMapping("/{eventId}")
    public ResponseEntity<BaseResponse<EventUpdateResDto>> updateEvent(
            final Authentication authentication,
            @PathVariable final Long eventId,
            @RequestParam(required = false, defaultValue = "false") final Boolean validateOnly,
            @RequestBody final EventUpdateReqDto request
    ) {
        final Long eventAdminId = extractId(authentication);
        final EventUpdateResDto response = eventService.updateEvent(eventAdminId, eventId, validateOnly, request);
        return ResponseUtils.ok(response);
    }

    @Operation(summary = "행사 운영 정책 설정 및 수정", description = "행사의 대기열 운영 기본 정책을 생성하거나 수정합니다.")
    @PutMapping("/{eventId}/policies")
    public ResponseEntity<BaseResponse<EventPolicyResDto>> upsertEventPolicy(
            final Authentication authentication,
            @PathVariable final Long eventId,
            @Valid @RequestBody final EventPolicyReqDto request
    ) {
        final Long eventAdminId = extractId(authentication);
        final EventPolicyResDto response = eventService.upsertEventPolicy(eventAdminId, eventId, request);
        return ResponseUtils.ok(response);
    }

    @Operation(summary = "행사 삭제", description = "행사를 삭제합니다.")
    @DeleteMapping("/{eventId}")
    public ResponseEntity<BaseResponse<EventDeleteResDto>> deleteEvent(
            final Authentication authentication,
            @PathVariable final Long eventId,
            @RequestParam(required = false, defaultValue = "false") final Boolean cascade
    ) {
        final Long eventAdminId = extractId(authentication);
        final EventDeleteResDto response = eventService.deleteEvent(eventAdminId, eventId, cascade);
        return ResponseUtils.ok(response);
    }

    private Long extractId(final Authentication authentication) {
        return Long.valueOf(authentication.getName());
    }
}
```

---

## 3-3. 수정된 application.yml

```yaml
spring:
  jackson:
    time-zone: Asia/Seoul
  data:
    redis:
      repositories:
        enabled: false
  jpa:
    open-in-view: false # OSIV 비활성화
    hibernate:
      ddl-auto: ${JPA_DDL_AUTO:none}
    properties:
      hibernate:
        jdbc:
          time_zone: Asia/Seoul
  profiles:
    active: ${SPRING_PROFILES_ACTIVE:local}
  sql:
    init:
      mode: always
      schema-locations: classpath:ddl.sql
      continue-on-error: false
  servlet:
    multipart:
      max-file-size: 100MB
      max-request-size: 500MB

springdoc:
  api-docs:
    groups:
      enabled: true
  swagger-ui:
    display-request-duration: true
    operations-sorter: alpha
    groups-order: asc
    tags-sorter: alpha
    disable-swagger-default-url: true
    try-it-out-enabled: true

cloudflare:
  endpoint: ${CLOUDFLARE_ENDPOINT:}
  bucket: ${CLOUDFLARE_BUCKET:}
  access-key: ${CLOUDFLARE_ACCESS_KEY:}
  secret-key: ${CLOUDFLARE_SECRET_KEY:}
  outer-prefix: ${CLOUDFLARE_OUTER_PREFIX:https://pub-2cb3d8449bed4f6bba7e7173f1ce3c8c.r2.dev/}

qr:
  booth-active-ttl-days: 30
  reissue-cooldown-seconds: 30
  scan-lock-seconds: 5

firebase:
  project-id: ${FIREBASE_PROJECT_ID:}
  service-account-base64: ${FIREBASE_SERVICE_ACCOUNT_BASE64:}

booth-manager:
  sse:
    timeout-millis: 3600000

# Monitoring (Prometheus + Actuator)
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
  metrics:
    tags:
      application: freeline-backend
```

---

## 3-4. 수정된 application-live.yml

```yaml
spring:
  config:
    activate:
      on-profile: live
  datasource:
    url: jdbc:postgresql://${DB_HOST}:${DB_PORT:5432}/${DB_NAME}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
    driver-class-name: org.postgresql.Driver
    hikari:
      connection-init-sql: "SET TIME ZONE 'Asia/Seoul'"
  data:
    redis:
      host: ${REDIS_HOST}
      port: ${REDIS_PORT:6379}
      password: ${REDIS_PASSWORD:}
  mail:
    host: smtp.gmail.com
    port: 587
    username: ${MAIL_USERNAME}
    password: ${MAIL_PASSWORD}
    properties:
      mail:
        smtp:
          auth: true
          starttls:
            enable: true
  servlet:
    multipart:
      max-file-size: 100MB
      max-request-size: 500MB

firebase:
  project-id: ${FIREBASE_PROJECT_ID:}
  service-account-base64: ${FIREBASE_SERVICE_ACCOUNT_BASE64:}

jwt:
  secret: ${JWT_SECRET}
  access-token-expiration: ${JWT_ACCESS_TOKEN_EXPIRATION}
  refresh-token-expiration: ${JWT_REFRESH_TOKEN_EXPIRATION}

encryption:
  secret-key: ${ENCRYPTION_SECRET_KEY}
```

---

## 4. 수정 포인트 설명

### 4-1. Static Import 제거

`EventService.java` 상단의 `static import`는 전부 제거했습니다.

이전:

- `import static com.freeline.domain.event.converter.EventConverter.toEntity;`
- `import static ...`

현재:

- 일반 import만 사용
- 본문에서는 `EventConverter.toEntity(...)`, `EventConverter.toEventResDto(...)` 형태로 호출

즉 최종 상태는 **static import 미사용**입니다.

---

### 4-2. Import 순서 정렬

Checkstyle 규칙에 따라 아래 순서를 맞췄습니다.

1. `java`
2. `javax`
3. `jakarta`
4. `org`
5. `lombok`
6. `com`

실제 검증 결과 `EventController.java`의 spring import 순서 오류 하나가 있었고, 이를 재정렬한 뒤 `checkstyleMain`이 통과했습니다.

---

### 4-3. 미사용 매개변수 제거

`EventService.getEvents()`의 `eventAdminId`는 실제로 사용되지 않았으므로 제거했습니다.

변경 전:

```java
getEvents(final Long eventAdminId, final String status, final int page, final int size)
```

변경 후:

```java
getEvents(final String status, final int page, final int size)
```

이에 맞춰 `EventController.getEvents()`에서도 더 이상 불필요한 `extractId(authentication)`를 호출하지 않도록 수정했습니다.

---

### 4-4. TimeUtils 정적 호출 정리

`TimeUtils.nowDateTime()`는 static 메서드인데 `timeUtils.nowDateTime()`처럼 인스턴스 필드로 호출하던 부분이 있었습니다.

현재는 아래처럼 모두 정적 호출로 통일했습니다.

```java
TimeUtils.nowDateTime()
```

따라서 `EventService` 내부의 `private final TimeUtils timeUtils;` 필드도 제거했습니다.

---

### 4-5. 메서드 참조 정리

람다 대신 메서드 참조로 바꿀 수 있는 부분은 아래처럼 정리했습니다.

```java
return eventPage.map(EventConverter::toEventListResDto);
```

즉 불필요한 람다를 남기지 않았습니다.

---

### 4-6. 설정 키 경고 수정

`application.yml`에서 아래 항목은 실제 `FirebaseProperties`와 맞지 않았습니다.

변경 전:

```yaml
firebase:
  service-account-path: ...
```

실제 매핑 클래스:

```java
@ConfigurationProperties(prefix = "firebase")
public record FirebaseProperties(
        String projectId,
        String serviceAccountBase64
) {
}
```

따라서 아래처럼 수정했습니다.

```yaml
firebase:
  service-account-base64: ...
```

또한 사용처가 없는 아래 설정은 제거했습니다.

```yaml
app:
  database:
    reset-on-startup: false
```

이 값은 현재 프로젝트 안에서 대응하는 `@ConfigurationProperties`나 실제 사용 코드가 없어서 IDE 경고 원인이 될 수 있습니다.

---

## 5. 검증 결과

실행 명령:

```bash
./gradlew compileJava
./gradlew checkstyleMain
```

결과:

- `BUILD SUCCESSFUL`
- `checkstyleMain` 통과

즉 이번 수정은 **기능 유지 + 스타일 규칙 통과** 기준으로 정리된 상태입니다.

---

## 6. 최종 확인

최종적으로 아래 조건을 만족합니다.

- `EventService.java`에 더 이상 `static import`가 없음
- `EventConverter` 호출은 모두 `EventConverter.` 클래스명 포함 방식
- `EventController.java`, `EventService.java` import 순서가 Checkstyle 기준과 일치
- 미사용 매개변수 제거
- `TimeUtils.nowDateTime()` 정적 호출로 정리
- 설정 파일의 Firebase 키가 실제 `@ConfigurationProperties`와 일치

한 줄로 요약하면:

> 현재 상태는 static import 없이 Checkstyle 규칙을 통과하는 형태로 정리되었고, 설정 키 경고도 실제 매핑 기준으로 수정된 상태입니다.
