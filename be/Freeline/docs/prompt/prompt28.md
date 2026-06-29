# Role
당신은 백엔드 시스템의 성능 최적화(N+1 문제 해결)와 대시보드 API 설계에 탁월한 능력을 가진 수석 백엔드 엔지니어입니다.

# Context
우리는 `Queue(Waiting)` 도메인의 대장정을 마무리하는 **[그룹 4: 실시간 부스 대기열 현황 조회] API**를 개발하려고 합니다.
이 API는 부스 관리자가 현재 부스의 전체 대기열 상태를 실시간으로 모니터링하는 대시보드 용도로 사용됩니다.
*(참고: 인증은 기존 관리자 API와 동일하게 `X-Booth-Id: {booth_id}` 헤더를 사용합니다.)*

# Task
아래 명세된 대기열 현황 조회 API를 성능(N+1 문제 방지)을 고려하여 구현해 주십시오.

---

# API 명세서

**1. 실시간 부스 대기열 현황 조회 (GET)**
- **Endpoint:** `GET /api/v1/booths/me/queue`
- **Headers:** `X-Booth-Id: {booth_id}`
- **Response (Success - 200):**
    - `booth_id`, `total_waiting_count`, `queue_list` 반환
    - `queue_list` 내부 항목: `waiting_id`, `waiting_number`, `visitor_name` (Visitor 엔티티 조인 필요), `status`, `defer_count`, `called_at`
- **비즈니스 규칙:**
    - `queue_list`는 대기 신청 순서(`waitingNumber`) 오름차순으로 정렬되어야 합니다.
    - 대시보드에 노출할 상태는 **활성 상태(`WAITING`, `CALLED`, `REGISTERED`, `ENTERED`)**로 한정합니다. (취소, 종료, 만료된 대기는 목록에서 제외)
    - `total_waiting_count`는 조회된 `queue_list`의 총 크기와 동일합니다.

---

# Implementation Guide (핵심 구현 지침)

**1. Repository 최적화 (`BoothWaitingRepository`) - 🚨 N+1 방지 필수**
- 응답에 `visitorName`이 포함되므로, 단순 조회를 하면 N+1 쿼리 문제가 발생합니다.
- 반드시 `@Query`와 `JOIN FETCH w.visitor` (또는 `@EntityGraph`)를 사용하여, 해당 부스의 특정 상태값을 가진 `BoothWaiting` 목록과 연관된 `Visitor` 정보를 **단 한 번의 쿼리(한 방 쿼리)**로 가져오는 메서드를 작성하십시오.
  *(예: `findWithVisitorByBoothIdAndStatusInOrderByWaitingNumberAsc`)*

**2. DTO 및 매핑 (`WaitingDashboardResDto`)**
- 응답 구조를 맞추기 위해 상위 DTO(`WaitingDashboardResDto`)와 내부 리스트 아이템 DTO(`WaitingQueueItemDto`)를 분리하여 생성하십시오.
- 기존처럼 Jackson `@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)`를 적용하여 스네이크 케이스 포맷을 유지하십시오.
- `deferCount`, `calledAt` 등은 상태에 따라 null일 수 있으므로 적절히 매핑하십시오.

**3. Service 계층 (`WaitingService`)**
- `getBoothQueueDashboard(Long boothId)` 메서드를 추가하고, 새로 만든 Fetch Join Repository 쿼리를 호출하십시오.
- 반환된 리스트를 바탕으로 DTO를 조립하여 반환하십시오.

**4. 테스트 코드 보강 (`WaitingServiceTest`)**
- 대시보드 조회 시 활성 대기자만 정상적으로 조회되는지, 그리고 정렬 순서가 맞는지 확인하는 단위 테스트를 추가하십시오.

---

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙을 **반드시** 준수하여 코드를 작성하십시오. 특히 import 순서와 와일드카드 사용 금지를 엄격히 지켜주십시오.

[여기에 홍권님이 준비하신 코드 스타일 및 체크스타일 규칙 내용을 붙여넣어 주세요]
