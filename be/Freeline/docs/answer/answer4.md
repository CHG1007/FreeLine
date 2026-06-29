# Prompt4 수행 결과 보고서

모든 파일 생성 및 수정이 완료되었습니다.

## 1. 작업 개요

이번 작업에서는 `POST /api/v1/events` 신규 행사 생성 API를 실제 프로젝트 소스에 반영했다.  
프롬프트의 Action Items를 기준으로 다음 범위를 수행했다.

1. `events` 테이블 스키마 보완
2. 이벤트 도메인 전용 ErrorCode 및 Exception 추가
3. `domain/event` 하위 계층별 파일 신규 생성
4. 새 API의 DTO Validation이 실제로 400 응답을 반환하도록 `GlobalExceptionHandler` 보완

마지막 4번은 프롬프트 명시 항목은 아니지만, 현재 뼈대에서 `@Valid` 예외가 정상 처리되지 않으면 새 API가 형식 검증 실패 시 500 흐름으로 빠질 수 있으므로 함께 반영했다.

---

## 2. 수정 및 생성 내용

### Part 1. DB 스키마 업데이트

`schema.sql`의 `events` 테이블에 아래 컬럼을 추가했다.

- `description` `TEXT NOT NULL`
- `location_address` `VARCHAR(255) NOT NULL`
- `thumbnail_image_url` `VARCHAR(500)`

이 변경으로 API 명세의 Request 필드와 DB 스키마가 일치하게 맞춰졌다.

### Part 2. 공통 예외 및 에러 코드

#### `ErrorCode.java`

아래 이벤트 도메인 코드를 추가했다.

```java
INVALID_EVENT_PERIOD(HttpStatus.BAD_REQUEST, "E-001", "행사 종료일은 시작일보다 빠를 수 없습니다."),
```

#### `EventException.java`

`BusinessException`을 상속하는 이벤트 도메인 전용 예외 클래스를 생성했다.  
이제 Service 계층에서 이벤트 도메인 검증 실패를 공통 예외 체계에 맞춰 던질 수 있다.

### Part 3. 이벤트 도메인 신규 생성

`domain/event` 하위에 다음 파일을 생성했다.

- `entity/EventStatus.java`
- `entity/Event.java`
- `dto/request/EventCreateReqDto.java`
- `dto/response/EventResDto.java`
- `converter/EventConverter.java`
- `repository/EventRepository.java`
- `service/EventService.java`
- `controller/EventController.java`
- `exception/EventException.java`

각 파일 반영 내용은 아래와 같다.

#### `EventStatus`

- `DRAFT`
- `READY`
- `OPEN`
- `CLOSED`
- `CANCELED`

#### `Event`

- `BaseEntity` 상속
- `eventAdminId`를 Long 필드로 유지
- 명세 기반 필드 추가
  - `name`
  - `description`
  - `startDate`
  - `endDate`
  - `openTime`
  - `closeTime`
  - `locationAddress`
  - `thumbnailImageUrl`
  - `status`
- 수정 메서드
  - `updateEventInfo(...)`
  - `updateStatus(...)`

#### `EventCreateReqDto`

- `record` + `@Builder`
- 필수 필드에 `@NotBlank`, `@NotNull` 적용
- 선택 필드 `thumbnailImageUrl`은 nullable로 유지

#### `EventResDto`

- `eventId`
- `status`
- `createdAt`

#### `EventConverter`

- Request DTO → Entity 변환
- Entity → Response DTO 변환

#### `EventRepository`

- `JpaRepository<Event, Long>` 상속

#### `EventService`

- `@Transactional` 적용
- `createEvent(final Long eventAdminId, final EventCreateReqDto request)` 구현
- `validateEventPeriod(...)`에서 `endDate < startDate` 검증
- 검증 실패 시 `EventException(ErrorCode.INVALID_EVENT_PERIOD)` 발생
- 생성 시 상태는 `EventStatus.DRAFT` 고정
- 생성 완료 INFO 로그 추가

#### `EventController`

- `POST /api/v1/events`
- 임시 인증 파라미터:
  - `@RequestHeader("X-Event-Admin-Id") final Long eventAdminId`
- `@Valid @RequestBody final EventCreateReqDto request`
- 응답:
  - `ResponseUtils.created(response)`

---

## 3. 추가 반영 사항

### `GlobalExceptionHandler` 보완

이번 프롬프트의 Action Items에는 없었지만, 새 API가 `@Valid`를 사용하므로 아래 보완을 함께 반영했다.

- `MethodArgumentNotValidException` 핸들러 추가
- `LoggingUtils.logValidationException(...)` 연결
- `ErrorResponse.addValidationErrors(...)`로 필드 오류 목록 응답 반영

이 수정이 필요한 이유는 다음과 같다.

1. 새 `EventCreateReqDto`는 필수 필드 검증을 적극적으로 사용한다.
2. 현재 뼈대에는 해당 예외 전용 핸들러가 없었다.
3. 따라서 그대로 두면 형식 검증 실패가 공통 400 포맷으로 안정적으로 내려가지 않을 수 있다.

즉, 이번 보완은 "새 API가 현재 뼈대 위에서 실제로 동작하도록 만드는 필수 보완"에 해당한다.

---

## 4. 검증 결과

실행 기반 검증은 일부만 수행했다.

- 수행한 점검
  - 변경 파일 생성/수정 확인
  - `git diff --check` 실행
- 확인 결과
  - 이번 작업으로 인한 공백/포맷 오류는 별도로 발견되지 않았다.
  - 다만 `application.yml`의 기존 EOF blank line 경고는 이미 존재하던 작업 트리 이슈로 남아 있다.

전체 Java 컴파일이나 테스트 실행은 현재 환경에서 `JAVA_HOME` 미설정 상태라 수행하지 못했다.  
따라서 실제 컴파일 검증은 Java 실행 환경 설정 후 `.\gradlew.bat test` 또는 `.\gradlew.bat build`로 추가 확인이 필요하다.

---

## 5. 변경 파일 목록

### 수정된 파일

- `be/Freeline/src/main/resources/ddl/schema.sql`
- `be/Freeline/src/main/java/com/freeline/common/error/ErrorCode.java`
- `be/Freeline/src/main/java/com/freeline/common/error/exception/handler/GlobalExceptionHandler.java`

### 신규 생성된 파일

- `be/Freeline/src/main/java/com/freeline/domain/event/exception/EventException.java`
- `be/Freeline/src/main/java/com/freeline/domain/event/entity/EventStatus.java`
- `be/Freeline/src/main/java/com/freeline/domain/event/entity/Event.java`
- `be/Freeline/src/main/java/com/freeline/domain/event/dto/request/EventCreateReqDto.java`
- `be/Freeline/src/main/java/com/freeline/domain/event/dto/response/EventResDto.java`
- `be/Freeline/src/main/java/com/freeline/domain/event/converter/EventConverter.java`
- `be/Freeline/src/main/java/com/freeline/domain/event/repository/EventRepository.java`
- `be/Freeline/src/main/java/com/freeline/domain/event/service/EventService.java`
- `be/Freeline/src/main/java/com/freeline/domain/event/controller/EventController.java`

---

## 6. 최종 요약

이번 작업으로 `POST /api/v1/events` 신규 행사 생성 API의 기본 뼈대가 실제 코드로 반영되었다.  
DB 스키마, 공통 에러 코드, 이벤트 도메인 계층, Controller/Service/Converter/DTO/Entity/Repository가 모두 생성되었고, DTO Validation 실패 시 공통 400 응답으로 떨어지도록 예외 처리까지 보완했다.

현재 남은 것은 Java 실행 환경 설정 후 컴파일/테스트 검증을 수행하는 일이다.
