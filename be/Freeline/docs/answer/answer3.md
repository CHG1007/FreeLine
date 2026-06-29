# Prompt3 수행 결과 보고서

## 사전 검토 결과

프롬프트의 방향 자체는 타당하며, `POST /api/v1/events` 계층별 코드를 작성할 수 있다.  
다만 현재 프로젝트 상태와 비교했을 때 아래 3가지 선행 수정 또는 명시적 합의가 필요하다.

### 1. 현재 `schema.sql`과 API 명세가 충돌함

현재 `events` 테이블에는 아래 컬럼만 있다.

- `event_admin_id`
- `name`
- `start_date`
- `end_date`
- `open_time`
- `close_time`
- `status`

하지만 이번 API 명세에는 아래 필드가 추가로 필요하다.

- `description`
- `locationAddress`
- `thumbnailImageUrl`

즉, 이번 명세대로 실제 구현을 진행하려면 `schema.sql`과 DB 스키마를 함께 수정해야 한다.

### 2. 현재 `ErrorCode`에 이벤트 도메인 코드가 없음

현재 `ErrorCode`에는 Common, Admin 코드만 있고, 프롬프트가 요구한 `INVALID_EVENT_PERIOD`에 대응하는 이벤트 도메인 코드가 없다.  
`Freeline.md` 규약을 지키려면 이벤트 도메인 전용 ErrorCode와 EventException이 추가되어야 한다.

### 3. `MISSING_REQUIRED_FIELD` 로직은 현재 공통 코드에 없음

프롬프트에는 "필수 필드 누락은 `GlobalExceptionHandler`가 `MISSING_REQUIRED_FIELD` 로직으로 처리"라고 적혀 있지만, 현재 공통 코드에는 해당 ErrorCode나 핸들러가 없다.  
현재 뼈대 기준으로는 `INVALID_INPUT` + 필드 오류 리스트로 처리하는 해석이 가장 보수적이다.

위 3가지 이슈는 보고서에 명시하고, 아래 코드는 "API 명세를 우선 적용하되 현재 규약을 최대한 보수적으로 준수한 버전"으로 작성한다.

---

## 1. Enum & Entity

### `EventStatus.java`

```java
package com.freeline.domain.event.entity;

public enum EventStatus {
	DRAFT,
	READY,
	OPEN,
	CLOSED,
	CANCELED
}
```

### `Event.java`

```java
package com.freeline.domain.event.entity;

import java.time.LocalDate;
import java.time.LocalTime;

import com.freeline.common.entity.BaseEntity;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import lombok.AccessLevel;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Getter;
import lombok.NoArgsConstructor;

@Entity
@Table(name = "events")
@Getter
@Builder
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@AllArgsConstructor(access = AccessLevel.PROTECTED)
public class Event extends BaseEntity {

	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	@Column(name = "id")
	private Long id;

	@Column(name = "event_admin_id", nullable = false)
	private Long eventAdminId;

	@Column(name = "name", nullable = false, length = 100)
	private String name;

	@Column(name = "description", nullable = false, columnDefinition = "TEXT")
	private String description;

	@Column(name = "start_date", nullable = false)
	private LocalDate startDate;

	@Column(name = "end_date", nullable = false)
	private LocalDate endDate;

	@Column(name = "open_time", nullable = false)
	private LocalTime openTime;

	@Column(name = "close_time", nullable = false)
	private LocalTime closeTime;

	@Column(name = "location_address", nullable = false, length = 255)
	private String locationAddress;

	@Column(name = "thumbnail_image_url", length = 500)
	private String thumbnailImageUrl;

	@Enumerated(EnumType.STRING)
	@Column(name = "status", nullable = false, length = 20)
	private EventStatus status;

	public void updateEventInfo(
		final String name,
		final String description,
		final LocalDate startDate,
		final LocalDate endDate,
		final LocalTime openTime,
		final LocalTime closeTime,
		final String locationAddress,
		final String thumbnailImageUrl
	) {
		this.name = name;
		this.description = description;
		this.startDate = startDate;
		this.endDate = endDate;
		this.openTime = openTime;
		this.closeTime = closeTime;
		this.locationAddress = locationAddress;
		this.thumbnailImageUrl = thumbnailImageUrl;
	}

	public void updateStatus(final EventStatus status) {
		this.status = status;
	}
}
```

### 해설

- `BaseEntity`를 상속했다.
- `eventAdminId`는 프롬프트 요구대로 FK 객체 대신 ID 필드로 유지했다.
- `status`는 `EnumType.STRING`으로 저장하도록 했다.
- `description`, `locationAddress`, `thumbnailImageUrl`은 API 명세에는 필요하지만 현재 `schema.sql`에는 없으므로, 실제 반영 시 DB 스키마 수정이 필요하다.

---

## 2. DTO

### `EventCreateReqDto.java`

```java
package com.freeline.domain.event.dto.request;

import java.time.LocalDate;
import java.time.LocalTime;

import io.swagger.v3.oas.annotations.media.Schema;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import lombok.Builder;

@Builder
public record EventCreateReqDto(

	@Schema(description = "행사명", example = "2026 SSAFY 도서 축제")
	@NotBlank(message = "행사명은 필수입니다.")
	String name,

	@Schema(description = "행사 설명", example = "다양한 IT 서적과 세미나를 즐길 수 있는 행사입니다.")
	@NotBlank(message = "행사 설명은 필수입니다.")
	String description,

	@Schema(description = "행사 시작일", example = "2026-04-01")
	@NotNull(message = "행사 시작일은 필수입니다.")
	LocalDate startDate,

	@Schema(description = "행사 종료일", example = "2026-04-03")
	@NotNull(message = "행사 종료일은 필수입니다.")
	LocalDate endDate,

	@Schema(description = "운영 시작 시간", example = "10:00")
	@NotNull(message = "운영 시작 시간은 필수입니다.")
	LocalTime openTime,

	@Schema(description = "운영 종료 시간", example = "18:00")
	@NotNull(message = "운영 종료 시간은 필수입니다.")
	LocalTime closeTime,

	@Schema(description = "행사장 주소", example = "서울특별시 강남구 테헤란로 123")
	@NotBlank(message = "행사장 주소는 필수입니다.")
	String locationAddress,

	@Schema(description = "썸네일 이미지 URL", example = "https://example.com/images/event-thumbnail.png")
	String thumbnailImageUrl
) {
}
```

### `EventResDto.java`

```java
package com.freeline.domain.event.dto.response;

import java.time.LocalDateTime;

import com.fasterxml.jackson.annotation.JsonFormat;

import io.swagger.v3.oas.annotations.media.Schema;
import lombok.Builder;

@Builder
public record EventResDto(

	@Schema(description = "행사 ID", example = "1")
	Long eventId,

	@Schema(description = "행사 상태", example = "DRAFT")
	String status,

	@Schema(description = "생성 일시")
	@JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "yyyy-MM-dd HH:mm:ss", timezone = "Asia/Seoul")
	LocalDateTime createdAt
) {
}
```

### 해설

- DTO는 모두 `record` + `@Builder` 규칙을 따랐다.
- 명세에 없는 길이 제한, 패턴, URL 검증은 임의로 추가하지 않았다.
- 날짜/시간 형식 비교 검증은 Service 2단계 검증 대상으로 남겼다.

---

## 3. Converter

### `EventConverter.java`

```java
package com.freeline.domain.event.converter;

import com.freeline.domain.event.dto.request.EventCreateReqDto;
import com.freeline.domain.event.dto.response.EventResDto;
import com.freeline.domain.event.entity.Event;
import com.freeline.domain.event.entity.EventStatus;

import lombok.experimental.UtilityClass;

@UtilityClass
public class EventConverter {

	public Event toEntity(
		final Long eventAdminId,
		final EventCreateReqDto dto,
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
			.thumbnailImageUrl(dto.thumbnailImageUrl())
			.status(status)
			.build();
	}

	public EventResDto toEventResDto(final Event event) {
		return EventResDto.builder()
			.eventId(event.getId())
			.status(event.getStatus().name())
			.createdAt(event.getCreatedAt())
			.build();
	}
}
```

### 해설

- DTO ↔ Entity 변환은 Converter로 분리했다.
- 생성 시 상태는 Service에서 `DRAFT`를 결정하고 Converter에 넘기는 구조로 두었다.
- 이렇게 해야 "기본 상태 지정"이라는 비즈니스 결정이 Service에 남는다.

---

## 4. Repository

### `EventRepository.java`

```java
package com.freeline.domain.event.repository;

import org.springframework.data.jpa.repository.JpaRepository;

import com.freeline.domain.event.entity.Event;

public interface EventRepository extends JpaRepository<Event, Long> {
}
```

### 해설

- 현재 명세에는 중복 검사나 복잡한 조회 조건이 없으므로 `JpaRepository`만 두는 최소 형태가 맞다.
- 명세에 없는 `existsByName(...)` 같은 메서드는 임의로 추가하지 않았다.

---

## 5. Service

### `EventService.java`

```java
package com.freeline.domain.event.service;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import com.freeline.common.error.ErrorCode;
import com.freeline.domain.event.converter.EventConverter;
import com.freeline.domain.event.dto.request.EventCreateReqDto;
import com.freeline.domain.event.dto.response.EventResDto;
import com.freeline.domain.event.entity.Event;
import com.freeline.domain.event.entity.EventStatus;
import com.freeline.domain.event.exception.EventException;
import com.freeline.domain.event.repository.EventRepository;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

@Slf4j
@Service
@Transactional
@RequiredArgsConstructor
public class EventService {

	private final EventRepository eventRepository;

	public EventResDto createEvent(final Long eventAdminId, final EventCreateReqDto request) {
		validateEventPeriod(request);

		final Event event = EventConverter.toEntity(eventAdminId, request, EventStatus.DRAFT);
		final Event saved = eventRepository.save(event);

		log.info("[Event] 생성 완료 {id: {}, adminId: {}, status: {}}",
			saved.getId(),
			saved.getEventAdminId(),
			saved.getStatus());

		return EventConverter.toEventResDto(saved);
	}

	private void validateEventPeriod(final EventCreateReqDto request) {
		if (request.endDate().isBefore(request.startDate())) {
			throw new EventException(ErrorCode.INVALID_EVENT_PERIOD);
		}
	}
}
```

### 해설

- `@Transactional`은 Service에만 적용했다.
- 2단계 Validation으로 기간 검증을 수행한다.
- 생성 시 상태는 명세대로 `DRAFT`를 강제 지정한다.
- `Freeline.md`의 로그 형식에 맞춰 INFO 로그를 남긴다.

### 이 코드가 전제하는 추가 파일

위 Service 코드는 `Freeline.md`의 도메인별 예외 규칙을 지키려면 아래 파일이 함께 필요하다.

#### `EventException.java`

```java
package com.freeline.domain.event.exception;

import com.freeline.common.error.ErrorCode;
import com.freeline.common.error.exception.BusinessException;

public class EventException extends BusinessException {

	public EventException(final ErrorCode errorCode) {
		super(errorCode);
	}
}
```

#### `ErrorCode` 추가 예시

```java
/**
 * Event Error (E-xxx)
 */
INVALID_EVENT_PERIOD(HttpStatus.BAD_REQUEST, "E-001", "행사 종료일은 시작일보다 빠를 수 없습니다."),
```

---

## 6. Controller

### `EventController.java`

```java
package com.freeline.domain.event.controller;

import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestHeader;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import com.freeline.common.response.BaseResponse;
import com.freeline.common.util.ResponseUtils;
import com.freeline.domain.event.dto.request.EventCreateReqDto;
import com.freeline.domain.event.dto.response.EventResDto;
import com.freeline.domain.event.service.EventService;

import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;

@Tag(name = "Event", description = "행사 관리 API")
@RestController
@RequestMapping("/api/v1/events")
@RequiredArgsConstructor
public class EventController {

	private final EventService eventService;

	@Operation(summary = "행사 생성", description = "주최자가 신규 행사를 생성합니다.")
	@PostMapping
	public ResponseEntity<BaseResponse<EventResDto>> createEvent(
		@RequestHeader("X-Event-Admin-Id") final Long eventAdminId,
		@Valid @RequestBody final EventCreateReqDto request
	) {
		final EventResDto response = eventService.createEvent(eventAdminId, request);
		return ResponseUtils.created(response);
	}
}
```

### 해설

- `ResponseUtils.created()`를 사용했다.
- `@Valid`를 적용했다.
- 인증 미구현 상태라는 프롬프트 전제를 반영해 임시 Long 파라미터를 받도록 했다.
- 실제 Security가 붙으면 `@AuthenticationPrincipal` 또는 인증 객체 기반으로 `eventAdminId`를 교체하면 된다.

---

## 보완 필요 사항 정리

이번 프롬프트를 실제 프로젝트에 반영하려면, 요청된 6개 파일 외에도 아래가 함께 필요하다.

1. `EventException.java` 추가
2. `ErrorCode`에 `INVALID_EVENT_PERIOD` 추가
3. `schema.sql`의 `events` 테이블에 아래 컬럼 추가
   - `description`
   - `location_address`
   - `thumbnail_image_url`
4. `answer2.md`에서 제안한 `MethodArgumentNotValidException` 핸들러 보완 반영

---

## 결론

프롬프트 자체는 실행 가능하지만, 그대로 실제 코드에 반영하려면 현재 뼈대와의 충돌 지점을 먼저 인지해야 한다.  
이번 답변에서는 그 충돌을 명확히 짚고, 그 위에서 `Freeline.md` 규약을 최대한 지킨 `POST /api/v1/events` 계층별 코드 초안을 작성했다.

가장 중요한 해석 포인트는 다음 두 가지다.

1. `Event` 명세는 현재 `schema.sql`보다 넓기 때문에 DB 스키마 보완이 필요하다.
2. `Service`에서 `EventException(ErrorCode.INVALID_EVENT_PERIOD)`를 사용하려면 공통 에러 코드 확장이 반드시 필요하다.
