# prompt55 실행 결과 보고서

## 1. 결론 요약

현재 백엔드 구현 기준으로 행사 상태는 날짜에 따라 자동 변경되지 않습니다. `startDate`, `endDate`는 단지 행사 기간 정보일 뿐이고, 실제 상태는 DB의 `status` 컬럼 값(`DRAFT`, `READY`, `OPEN`, `CLOSED`, `CANCELED`)이 절대 기준입니다.

즉, 현재 날짜가 행사 기간 안에 들어와도 관리자가 `PATCH /api/v1/events/{eventId}`로 상태를 `OPEN`으로 바꾸지 않았다면, 프론트엔드는 그 행사를 "진행 중"으로 표시하면 안 됩니다.

또한 `OPEN` 변경에는 지도 이미지가 선행 등록되어 있어야 한다는 검증이 실제 코드에 구현되어 있습니다.

---

## 2. 확인한 코드 범위

이번 분석에서 확인한 핵심 파일은 아래와 같습니다.

- `src/main/java/com/freeline/domain/event/service/EventService.java`
- `src/main/java/com/freeline/domain/event/entity/Event.java`
- `src/main/java/com/freeline/domain/event/entity/EventStatus.java`
- `src/main/java/com/freeline/domain/event/controller/EventController.java`
- `src/main/java/com/freeline/domain/event/dto/request/EventUpdateReqDto.java`
- `src/main/java/com/freeline/domain/event/dto/response/EventListResDto.java`
- `src/main/java/com/freeline/common/error/ErrorCode.java`

추가로 저장소 전체에서 `@Scheduled`, `Scheduler` 관련 코드를 검색했지만 행사 상태를 자동 변경하는 스케줄러는 발견되지 않았습니다.

---

## 3. 질문별 답변

### 3-1. 상태 자동 변경 여부

결론:

- 자동 변경 로직 없음
- 관리자의 `PATCH /api/v1/events/{eventId}` 호출에 의존하는 수동 로직임

근거:

1. 저장소 전체에서 행사 상태를 날짜 기준으로 자동 변경하는 `@Scheduled` 또는 스케줄러 코드가 없습니다.
2. 행사 생성 시 `EventService.createEvent()`는 상태를 무조건 `EventStatus.DRAFT`로 넣습니다.
3. 행사 수정/상태 변경은 `EventService.updateEvent()`에서만 처리됩니다.
4. `updateEvent()`는 요청 바디의 `status` 값을 읽어 `event.update(..., requestedStatus)`로 직접 저장합니다.

즉 현재 구현은:

- 날짜가 시작일이 되었다고 자동으로 `OPEN` 되지 않음
- 종료일이 지났다고 자동으로 `CLOSED` 되지 않음
- 관리자가 명시적으로 상태를 바꿔야만 상태가 변함

### 3-2. 프론트엔드 표시 기준

결론:

- 프론트는 날짜가 아니라 DB의 `status` 컬럼 값을 절대 기준으로 표시해야 함

이유:

1. `GET /api/v1/events` 응답 DTO인 `EventListResDto`는 `status`를 그대로 내려줍니다.
2. 백엔드 핵심 로직도 날짜가 아니라 `event.getStatus()`를 기준으로 동작합니다.
3. 예를 들어 대시보드 조회는 `event.getStatus() == OPEN`이 아니면 바로 실패합니다.

따라서 프론트가 날짜만 보고 다음처럼 표시하면 잘못된 UI가 됩니다.

- 오늘이 행사 기간이니까 자동으로 "진행 중" 표시

현재 백엔드 구현과 맞는 방식은 아래입니다.

- `DRAFT`, `READY` -> 준비 중
- `OPEN` -> 진행 중
- `CLOSED` -> 종료됨
- `CANCELED` -> 취소됨

만약 UI에서 꼭 3단계만 써야 한다면 최소한 아래처럼 매핑하는 것이 맞습니다.

- 준비 중: `DRAFT`, `READY`
- 진행 중: `OPEN`
- 종료됨: `CLOSED`, `CANCELED`

다만 가능하면 `CANCELED`는 "취소됨"으로 별도 노출하는 편이 더 정확합니다.

### 3-3. 상태값 흐름도(Lifecycle)

현재 코드 기준 상태 흐름은 아래와 같습니다.

#### 1. 행사 생성

- 생성 API: `POST /api/v1/events`
- 초기 상태: 무조건 `DRAFT`

`EventService.createEvent()`에서 `EventStatus.DRAFT`를 직접 넣고 저장합니다.

#### 2. 행사 수정 / 상태 변경

- 수정 API: `PATCH /api/v1/events/{eventId}`
- 상태는 요청 바디의 `status` 문자열을 `EventStatus` enum으로 파싱해서 반영

지원 enum:

- `DRAFT`
- `READY`
- `OPEN`
- `CLOSED`
- `CANCELED`

중요한 점:

- 코드상 `READY`로 자동 승격되는 로직 없음
- 코드상 `CLOSED`로 자동 종료되는 로직 없음
- 코드상 `CANCELED`로 자동 취소되는 로직 없음
- 관리자가 PATCH로 바꿔야 함

#### 3. `OPEN` 전환 조건

`OPEN`으로 바꾸려는 경우에만 아래 검증이 들어갑니다.

- 행사 지도 이미지가 선행 등록되어 있어야 함

구현 방식:

- `EventService.updateEvent()`에서 요청 상태가 `OPEN`이면
- `validateMapImageForOpen(eventId)` 호출
- `event_maps`에서 visible 지도 또는 최신 지도 이미지를 찾음
- 이미지가 없거나 경로가 비어 있으면 `MAP_IMAGE_REQUIRED_FOR_OPEN` 예외 발생

즉 현재 구현상 `OPEN`은 "기간이 되었으니 자동 오픈"이 아니라 "관리자가 PATCH 요청으로 오픈 + 지도 이미지 등록 완료"일 때만 가능합니다.

#### 4. 삭제 제약

행사가 `OPEN` 상태이면 바로 삭제할 수 없습니다.

- `EventService.deleteEvent()`에서 `event.getStatus() == OPEN`이면 삭제 실패

따라서 삭제하려면 먼저 관리자가 상태를 `CLOSED` 또는 `CANCELED` 같은 비-OPEN 상태로 바꿔야 합니다.

#### 5. 현재 코드 기준 실제 라이프사이클

가장 현실적인 현재 흐름은 아래입니다.

1. 생성 -> `DRAFT`
2. 관리자가 필요 시 `READY`로 변경
3. 지도 이미지 등록 완료 후 관리자가 `OPEN`으로 변경
4. 행사 종료 시 관리자가 `CLOSED`로 변경
5. 행사 취소 시 관리자가 `CANCELED`로 변경

하지만 주의할 점이 있습니다.

현재 코드에는 `DRAFT -> READY -> OPEN -> CLOSED` 순서를 강제하는 검증이 없습니다.
즉 이론상 관리자는 아래처럼도 보낼 수 있습니다.

- `DRAFT -> OPEN` (지도 이미지가 있으면 가능)
- `READY -> CANCELED`
- `OPEN -> DRAFT`

즉 현재 구현은 "엄격한 상태 머신"이 아니라 "enum 값 수동 변경 + OPEN일 때만 지도 이미지 검증" 구조입니다.

---

## 4. 프론트엔드 가이드

현재 프론트엔드는 아래 원칙으로 동작해야 합니다.

### 반드시 지켜야 할 기준

1. 사용자에게 보여주는 운영 상태는 `status` 컬럼 값을 기준으로 판단
2. `startDate`, `endDate`는 상태 계산용이 아니라 보조 정보로 사용
3. 행사 기간 안에 있어도 `status != OPEN`이면 "진행 중"으로 표시하지 않음

### 권장 표시 규칙

- `DRAFT`, `READY` -> 준비 중
- `OPEN` -> 진행 중
- `CLOSED` -> 종료됨
- `CANCELED` -> 취소됨

### 왜 날짜 기준 표시가 위험한가

예를 들어:

- 오늘 날짜가 `startDate`와 `endDate` 사이
- 하지만 관리자가 아직 `OPEN`으로 바꾸지 않음
- 또는 지도 이미지가 없어 `OPEN` 전환이 실패함

이 경우 백엔드의 실제 상태는 `DRAFT` 또는 `READY`인데, 프론트가 날짜만 보고 "진행 중"이라고 보여주면 UI와 실제 운영 상태가 어긋납니다.

---

## 5. 시스템 관리자 / 운영자 가이드

현재 운영자는 아래 순서로 행동해야 합니다.

### 행사 오픈 전

1. 행사 생성
2. 필요 시 정보 수정
3. 지도 이미지 등록
4. `PATCH /api/v1/events/{eventId}`로 `status=OPEN` 요청

### 행사 종료 시

1. 관리자가 `PATCH /api/v1/events/{eventId}`로 `status=CLOSED` 요청

### 행사 취소 시

1. 관리자가 `PATCH /api/v1/events/{eventId}`로 `status=CANCELED` 요청

### 주의할 점

- 날짜가 되었다고 자동 오픈되지 않음
- 날짜가 지났다고 자동 종료되지 않음
- 운영자가 상태를 직접 관리해야 함

---

## 6. 최종 판단

현재 백엔드 구현은 날짜 기반 자동 상태 전환 시스템이 아닙니다. 상태는 전적으로 DB의 `status` 값과 관리자의 PATCH 호출에 의해 결정됩니다.

따라서 이번 이슈에 대한 최종 가이드는 아래와 같습니다.

1. 프론트엔드는 행사 상태를 날짜가 아니라 `status` 값 기준으로 표시해야 합니다.
2. 오늘이 행사 기간이어도 `status`가 `OPEN`이 아니면 "진행 중"으로 보이면 안 됩니다.
3. 관리자는 지도 이미지를 먼저 등록한 뒤 `PATCH`로 `OPEN` 전환을 수행해야 합니다.
4. 행사 종료/취소도 자동이 아니라 관리자가 직접 `CLOSED` 또는 `CANCELED`로 바꿔야 합니다.

즉 현재 시스템에서 "진행 중"의 정의는 "오늘 날짜가 행사 기간 안이다"가 아니라, "DB의 `status`가 `OPEN`이다"입니다.
