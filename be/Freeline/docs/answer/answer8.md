# prompt8 실행 결과 보고서

## 1. 작업 개요
`docs/prompt/prompt8.md`의 지시에 따라 아래 범위를 실제로 확인했다.

- `docs/prompt/prompt2.md`, `docs/prompt/prompt6.md`, `docs/prompt/prompt8.md`
- `src/main/java/com/freeline/domain/event/**`
- `src/main/java/com/freeline/common/error/**`
- `src/test/java/com/freeline/domain/event/service/EventServiceTest.java`

추가로 구현 상태 검증을 위해 아래 테스트를 실행했다.

```powershell
./gradlew test --tests com.freeline.domain.event.service.EventServiceTest
```

실행 결과는 `BUILD SUCCESSFUL`이었다.

## 2. 구현된 Event API 2개와 역할 요약

### 2.1 `POST /api/v1/events`
- 역할: 신규 행사를 생성하는 API다.
- 진입점: `EventController#createEvent`
- 요청 헤더: 임시 인증 방식으로 `X-Event-Admin-Id`를 받는다.
- 요청 DTO: `EventCreateReqDto`
- 서비스 동작:
  - 행사 기간(`endDate >= startDate`)을 검증한다.
  - 생성 시 상태를 항상 `DRAFT`로 지정한다.
  - 저장 후 `eventId`, `status`, `createdAt`을 반환한다.
- 응답 DTO: `EventResDto`

### 2.2 `GET /api/v1/events`
- 역할: 전체 행사 목록을 페이지 단위로 조회하는 API다.
- 진입점: `EventController#getEvents`
- 요청 파라미터:
  - `status` 기본값 `ALL`
  - `page` 기본값 `0`
  - `size` 기본값 `10`
- 서비스 동작:
  - `createdAt DESC` 기준으로 정렬한다.
  - `status=ALL`이면 전체 조회한다.
  - 그 외에는 `EventStatus`로 파싱 후 상태별 필터 조회한다.
  - 결과는 `PageResponse<EventListResDto>` 형태로 반환한다.
- 응답 DTO: `EventListResDto`

## 3. Event 도메인에 생성된 주요 클래스 목록

### 3.1 Controller
- `EventController.java`

### 3.2 Service
- `EventService.java`

### 3.3 Repository
- `EventRepository.java`

### 3.4 Entity / Enum
- `Event.java`
- `EventStatus.java`

### 3.5 DTO
- `EventCreateReqDto.java`
- `EventResDto.java`
- `EventListResDto.java`

### 3.6 Converter
- `EventConverter.java`

### 3.7 Exception
- `EventException.java`

### 3.8 Test
- `EventServiceTest.java`

## 4. 글로벌 예외 처리 내역 요약

### 4.1 Event 전용 예외 클래스
- `EventException`은 `BusinessException`을 상속하는 도메인 전용 예외 클래스다.

### 4.2 Event 관련 ErrorCode
- `ErrorCode.INVALID_EVENT_PERIOD (E-001)`: 행사 종료일이 시작일보다 빠른 잘못된 기간 입력일 때 발생한다.

### 4.3 공통 ErrorCode를 함께 사용한 부분
- `ErrorCode.INVALID_INPUT (C-003)`: `GET /api/v1/events`에서 잘못된 상태값을 전달해 `EventStatus` 파싱이 실패하면 사용한다.

### 4.4 글로벌 핸들러 연결 방식
- `GlobalExceptionHandler`가 `BusinessException`을 일괄 처리한다.
- 따라서 `EventException`이 발생하면 `ErrorCode`에 담긴 HTTP 상태값과 코드, 메시지가 공통 `BaseResponse<ErrorResponse>` 형식으로 내려간다.

## 5. 행사 상세 조회 API 준비도 판단
결론부터 말하면, `GET /api/v1/events/{eventId}`를 **바로 구현할 수 있을 정도의 기반은 충분히 갖춰져 있지만, “완벽히 준비되었다”고 보기는 어렵다.**

그 이유는 다음과 같다.

### 5.1 이미 준비된 기반
- `Event` 엔티티와 `EventRepository`가 이미 존재하므로 기본 조회는 `JpaRepository#findById`로 바로 시작할 수 있다.
- `EventController`, `EventService`, `EventConverter` 구조가 이미 잡혀 있어 같은 패턴으로 확장하기 쉽다.
- 공통 응답 구조(`BaseResponse`, `PageResponse`, `ResponseUtils`)와 공통 예외 처리(`BusinessException`, `GlobalExceptionHandler`)가 이미 준비되어 있다.
- 생성 API와 목록 API 테스트 패턴이 있어 상세 조회 테스트도 동일한 방식으로 빠르게 추가 가능하다.

### 5.2 아직 비어 있는 핵심 요소
- 상세 조회 응답 DTO가 아직 없다.
  - 목록 응답(`EventListResDto`)보다 더 많은 필드를 내려줄지 명세가 필요하다.
- `eventId`가 없을 때 사용할 Event 전용 에러코드가 아직 없다.
  - 현재 Event 전용 코드는 `INVALID_EVENT_PERIOD`만 존재한다.
  - 상세 조회를 만들면 보통 `EVENT_NOT_FOUND` 같은 코드가 추가되어야 자연스럽다.
- 상세 조회 권한 정책이 문서상 아직 확정되어 있지 않다.
  - 전체 행사 공개 조회인지
  - 주최자만 조회 가능한지
  - 본인 행사만 가능한지에 따라 서비스 로직이 달라진다.
- 응답 필드 명세가 아직 없다.
  - 예: `description`, `openTime`, `closeTime`, `locationAddress`, `thumbnailImageUrl`, `status`, `createdAt`, `updatedAt` 중 어디까지 포함할지 결정이 필요하다.

### 5.3 실무 관점 최종 판단
- 코드 베이스 관점: 준비되어 있다.
- 명세 완결성 관점: 아직 완벽하지 않다.

즉, 지금 상태는 "구현 착수는 가능"하지만, "추가 확인 없이 바로 머지 가능한 수준으로 완벽히 준비된 상태"는 아니다.  
상세 조회 API를 안전하게 개발하려면 최소한 아래 3가지는 먼저 확정하는 것이 좋다.

- 상세 조회 응답 DTO 필드 정의
- `eventId` 미존재 시 사용할 ErrorCode와 예외 메시지
- 조회 권한 정책

## 6. 최종 요약
- 현재 구현 완료된 Event API는 `POST /api/v1/events`, `GET /api/v1/events` 두 개다.
- Event 도메인 기본 골격(Entity, DTO, Converter, Repository, Service, Controller, Exception, Test)은 이미 갖춰져 있다.
- Event 예외는 `EventException`으로 도메인화되어 있고, 글로벌 핸들러에서 공통 에러 응답으로 변환된다.
- 다만 상세 조회 API를 위해서는 `상세 응답 DTO`, `EVENT_NOT_FOUND 성격의 에러코드`, `조회 권한/응답 명세`가 추가로 필요하다.
- 따라서 내 판단은 **"개발을 시작할 준비는 되어 있으나, 완벽히 준비된 상태는 아니다"** 이다.
