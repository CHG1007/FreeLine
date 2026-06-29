# Role
당신은 백엔드 시스템의 엣지 케이스를 방어하고 사용자 경험(UX)을 고려한 정교한 비즈니스 로직을 설계하는 수석 백엔드 엔지니어입니다.

# Context
우리는 `Queue(Waiting)` 도메인의 **2차 그룹 API (대기 취소, 미루기, 이용 종료)**를 개발하려고 합니다.
이 API들은 관람객이 자신의 대기 상태를 직접 제어하는 기능입니다.
*(참고: 인증은 1차 그룹과 동일하게 `X-Visitor-Id: {visitor_id}` 헤더를 사용하여 본인의 대기건인지 검증합니다.)*

# Task
아래 명세된 3개의 대기열 제어 API를 구현해 주십시오.

---

# API 명세서

**1. 대기 예약 스스로 취소 (DELETE)**
- **Endpoint:** `DELETE /api/v1/waitings/{waitingId}`
- **Headers:** `X-Visitor-Id: {visitor_id}`
- **Response (Success - 200):** 별도 응답 데이터 없이 성공 메시지만 반환 (`ResponseUtils.ok(...)`)
- **비즈니스 규칙:**
    - 본인의 대기건인지 확인(`visitorId` 일치 여부).
    - 현재 상태가 이미 종료된 상태(`EXITED`, `EXPIRED`, `CANCELED`)라면 `INVALID_WAITING_STATUS_FOR_CANCEL` (400) 에러 반환.
    - 성공 시 상태를 `CANCELED`로 변경 (기존 `updateExitedAt` 등 시간 갱신 활용 가능).

**2. 대기 순번 미루기 (PATCH)**
- **Endpoint:** `PATCH /api/v1/waitings/{waitingId}/postpone`
- **Headers:** `X-Visitor-Id: {visitor_id}`
- **Response (Success - 200):**
    - `waiting_id`, `new_rank` (계산된 새로운 순번), `remaining_postpone_count` (남은 미루기 횟수) 반환
- **비즈니스 규칙 (중요):**
    - 본인 대기건 검증 및 현재 상태가 **오직 `WAITING`일 때만** 가능 (아니면 400 에러).
    - `BoothPolicy`의 `deferLimit`과 현재 `deferCount`를 비교하여 미루기 횟수 초과 시 `POSTPONE_LIMIT_EXCEEDED` (403) 에러.
    - **1칸 뒤로 미루기 로직:** 해당 부스의 `WAITING` 상태인 사람 중, **나보다 대기번호(`waitingNumber`)가 큰 사람 중 가장 번호가 작은 1명(바로 뒷사람)**을 조회하여 서로의 `waitingNumber`를 **Swap(교환)** 하십시오.
    - 만약 뒤에 아무도 없다면 `CANNOT_POSTPONE_LAST_IN_LINE` (400) 에러.
    - 성공 시 `deferCount` 1 증가.

**3. 체험 완료 및 퇴장 처리 (PATCH)**
- **Endpoint:** `PATCH /api/v1/waitings/{waitingId}/exit`
- **Headers:** `X-Visitor-Id: {visitor_id}`
- **Response (Success - 200):**
    - `waiting_id`, `status` ("EXITED"), `exited_at` 반환
- **비즈니스 규칙:**
    - 본인 대기건 검증 및 현재 상태가 `ENTERED` 등 활성 입장 상태가 아니면 `INVALID_WAITING_STATUS_FOR_EXIT` (400) 에러 반환.
    - 상태를 `EXITED`로 변경하고, 미리 정의된 `updateExitedAt(LocalDateTime.now())`를 호출.

---

# Implementation Guide (핵심 구현 지침)

**1. Exception 및 ErrorCode 정의**
- `WAITING_ACCESS_DENIED` (403, "본인의 대기 내역만 제어할 수 있습니다.")
- `INVALID_WAITING_STATUS_FOR_CANCEL` (400, "이미 종료되거나 취소된 대기는 취소할 수 없습니다.")
- `INVALID_WAITING_STATUS_FOR_EXIT` (400, "입장(ENTERED) 상태인 경우에만 퇴장 처리할 수 있습니다.")
- `INVALID_WAITING_STATUS_FOR_POSTPONE` (400, "대기 중(WAITING) 상태에서만 순번을 미룰 수 있습니다.")
- `POSTPONE_LIMIT_EXCEEDED` (403, "순번 미루기 허용 횟수를 초과했습니다.")
- `CANNOT_POSTPONE_LAST_IN_LINE` (400, "대기열의 마지막 순서이므로 더 이상 미룰 수 없습니다.")

**2. Repository 계층 (`BoothWaitingRepository`) 확장**
- 미루기 Swap을 위해 내 바로 뒷사람을 찾는 쿼리 메서드를 추가하십시오.
  `findFirstByBoothIdAndStatusAndWaitingNumberGreaterThanOrderByWaitingNumberAsc(...)`

**3. Service 계층 (`WaitingService`)**
- 모든 메서드의 첫 줄에서 `Waiting` 엔티티를 조회하고, `X-Visitor-Id`와 주인이 맞는지 권한을 검증하십시오.
- `postpone` 로직 작성 시, DB 트랜잭션 내에서 영속성 컨텍스트(Dirty Checking)를 활용해 두 엔티티의 `waitingNumber`를 교환하십시오. 응답 시 `new_rank`는 이전 작업에서 만든 `resolveMyRank` 로직을 재사용하면 됩니다.

**4. 테스트 코드 작성 (`WaitingServiceTest` 보강)**
- 대기 취소(성공, 권한 실패, 잘못된 상태 실패) 테스트
- 미루기(성공 시 Swap 확인, 맨 뒤일 때 실패, 횟수 초과 실패) 테스트
- 이용 종료(성공, 상태 실패) 테스트

---

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙을 **반드시** 준수하여 코드를 작성하십시오. 특히 import 순서와 와일드카드 사용 금지를 엄격히 지켜주십시오.
[STYLE_SETUP.md](../../config/STYLE_SETUP.md)
[intellij-java-codestyle.xml](../../config/codestyle/intellij-java-codestyle.xml)
[checkstyle.xml](../../config/checkstyle/checkstyle.xml)
