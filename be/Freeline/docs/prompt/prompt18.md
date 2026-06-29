# Role
당신은 제공된 API 명세와 비즈니스 규칙을 바탕으로 Spring Boot 기능을 구현하는 수석 백엔드 엔지니어입니다.

# Context
우리는 `Event` 도메인의 마지막 단계인 **"실시간 행사 운영 대시보드 현황 조회"** API를 구현하려고 합니다.
**[중요 주의사항]** 현재 프로젝트에는 아직 `Booth`와 `Waiting(대기열)` 도메인 엔티티가 존재하지 않습니다. 따라서 이번 구현에서는 컨트롤러, DTO, 권한 및 상태 검증까지만 완벽하게 구현하고, 실제 반환되는 통계 수치(Summary, Congestion 등)는 **더미(Mock) 데이터**를 하드코딩하여 반환해 주십시오. (추후 Booth 도메인 완성 시 쿼리로 교체할 예정입니다.)

# Task
`Event` 도메인의 대시보드 조회 API를 구현해 주십시오.

---

# API 명세서: 실시간 행사 운영 대시보드 현황 조회
- **Endpoint:** `GET /api/v1/events/{eventId}/dashboard`
- **Headers:** `X-Event-Admin-Id: {admin_id}` (임시 인증)
- **Path Variables:** `eventId` (Long)
- **Response (Success - 200):**
    - 명세서의 JSON Key들이 `snake_case`로 되어 있습니다. Jackson `@JsonNaming`을 활용하여 완벽하게 매핑되는 4개의 DTO(`EventDashboardResDto`, `DashboardSummaryDto`, `BoothCongestionDto`, `TopWaitingBoothDto`)를 생성하십시오.
  ```json
  {
    "event_id": 102,
    "event_status": "OPEN",
    "summary": { "total_waiting_teams": 156, "total_completed_teams": 430, "average_waiting_time": 45, "active_booths_count": 12 },
    "booth_congestion": { "smooth": 8, "normal": 3, "congested": 1 },
    "top_waiting_booths": [
      { "booth_id": 15, "name": "인기 굿즈존", "waiting_teams": 45, "expected_wait_min": 90 }
    ],
    "last_updated": "2026-03-09T14:55:00Z"
  }

Implementation Guide (핵심 구현 지침)
1. 권한 및 상태 검증 (Service Layer)

EventService.getAuthorizedEvent(eventAdminId, eventId)를 사용하여 주최자 권한을 확인하십시오.

상태 검증: 대시보드는 실시간 운영을 위한 것이므로, 행사의 상태(status)가 OPEN인지 확인하십시오. OPEN이 아니라면 새로 추가할 예외(EVENT_NOT_OPEN_FOR_DASHBOARD, HTTP 400)를 발생시키십시오.

2. DTO 설계 및 더미 데이터 반환

응답 구조에 맞게 내부 DTO 클래스들을 설계하고, snake_case 매핑을 적용하십시오.

lastUpdated는 LocalDateTime.now()를 반환하십시오.

EventService 내부에 // TODO: Booth 및 Waiting 도메인 구현 후 실제 DB 조회 로직으로 대체 라는 주석을 남기고, 명세서에 있는 예시 데이터(156, 430, 8, 3, 1 등)를 하드코딩하여 EventDashboardResDto를 조립해 반환하십시오.

3. ErrorCode 추가

EVENT_NOT_OPEN_FOR_DASHBOARD (HttpStatus.BAD_REQUEST, "진행 중(OPEN)인 행사만 대시보드를 조회할 수 있습니다.")

4. 테스트 코드 보강

EventServiceTest에 대시보드 조회 성공(더미 데이터 반환 확인), 권한 없음 실패, 행사가 OPEN 상태가 아닐 때의 실패 케이스를 추가하십시오.

프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙을 반드시 준수하여 코드를 작성하십시오. 특히 import 순서와 와일드카드 사용 금지를 엄격히 지켜주십시오.
[checkstyle.xml](../../config/checkstyle/checkstyle.xml)
[intellij-java-codestyle.xml](../../config/codestyle/intellij-java-codestyle.xml)
[STYLE_SETUP.md](../../config/STYLE_SETUP.md)

