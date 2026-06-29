# Role
당신은 제공된 API 명세와 비즈니스 규칙을 바탕으로 Spring Boot 기능을 구현하는 수석 백엔드 엔지니어입니다.

# Context
우리는 현재 '줄서잇' 프로젝트의 가장 핵심 도메인인 **`Queue(대기열)` 도메인의 첫 번째 그룹(대기 등록, 대기 상태 목록 조회, 특정 부스 예상 시간 조회) API**를 개발하려고 합니다.

**[Git 점검 가이드]**
본격적인 코드 작성 및 설계에 앞서, 팀원들의 최신 업데이트 내역이 있을 수 있으니 로컬 환경에서 `git pull origin main` (또는 dev 브랜치)을 수행하여 프로젝트 상태를 최신화한 후 작업을 시작하는 것을 권장합니다.

# Task
`Queue(Waiting)` 도메인의 1차 API 3개를 구현해 주십시오.
*(참고: 아직 Security(JWT)가 연동되지 않았으므로, 관람객 인증은 `X-Visitor-Id: {visitor_id}` 헤더를 사용하여 처리합니다.)*

---

# API 명세서

**1. 대기 등록 (POST)**
- **Endpoint:** `POST /api/v1/booths/{boothId}/waitings`
- **Headers:** `X-Visitor-Id: {visitor_id}`, `Content-Type: application/json`
- **Path Variables:** `boothId` (Long) *명세의 UUID는 시스템 일관성을 위해 Long으로 통일함*
- **Request Body:** 없음 (단순 등록)
- **Response (Success - 201):**
    - `waiting_id` (Long), `waiting_num` (Integer), `current_rank` (Integer), `status` (String), `visitor_queue_status` (String) 반환
- **비즈니스 규칙:**
    - 사용자의 **활성 대기(WAITING, CALLED, REGISTERED, ENTERED) 상태인 건수가 3개 이상이면 403 (MAX_WAITING_EXCEEDED)** 에러를 반환합니다.

**2. 대기 상태 목록 조회 (GET)**
- **Endpoint:** `GET /api/v1/visitors/me/waitings`
- **Headers:** `X-Visitor-Id: {visitor_id}`
- **Response (Success - 200):**
    - `visitor_queue_status` (String) 반환
    - `waitings` (List) 반환: 내부 항목으로 `waiting_id`, `booth_name`, `status`, `my_rank`, `postpone_available` 포함

**3. 특정 부스 대기 예상 시간 조회 (GET)**
- **Endpoint:** `GET /api/v1/booths/{boothId}/waitings/expected-time`
- **Headers:** `X-Visitor-Id: {visitor_id}`
- **Path Variables:** `boothId` (Long)
- **Response (Success - 200):**
    - `booth_id`, `current_rank` (현재 부스의 총 대기 팀 수), `estimated_minutes` (예상 대기 시간 분), `avg_stay_time` (부스 평균 체류 시간) 반환
- **에러 처리:** 부스가 없으면 `BOOTH_NOT_FOUND` (404)

---

# Implementation Guide (핵심 구현 지침)

**1. 엔티티 및 Enum 설계**
- **`Waiting` 엔티티 생성:** `visitorId`(Long), `booth`(ManyToOne), `waitingNumber`(대기번호), `status`(Enum) 등의 필드를 구성하십시오.
- **상태 Enum 생성:**
    - `WaitingStatus`: `WAITING`, `CALLED`, `REGISTERED`, `ENTERED`, `EXITED`, `EXPIRED`, `CANCELED`
    - `VisitorQueueStatus`: `FREE`, `FRONT_QUEUE_OCCUPIED`, `IN_BOOTH`
- **`Booth` 엔티티 (최소 구현):** 아직 Booth 도메인이 완성되지 않았으므로, ID와 Name, 평균 체류 시간(avgStayTime) 정도만 갖춘 최소한의 엔티티를 `domain/booth/entity`에 생성해 주십시오.

**2. DTO 및 JSON 매핑**
- 명세서의 JSON Key들이 `snake_case`로 되어 있습니다. Jackson `@JsonNaming`을 활용하여 매핑하십시오.

**3. 비즈니스 로직 (Service Layer)**
- 활성 대기 3개 초과 검증 로직(`MAX_WAITING_EXCEEDED`)을 꼼꼼히 구현하십시오.
- 현재 대기 순번(rank) 및 예상 시간 로직은 `WaitingRepository`의 `countBy...` 메서드를 활용하여 단순화된 버전으로 우선 구현하십시오.

**4. ErrorCode 추가**
- `MAX_WAITING_EXCEEDED` (HttpStatus.FORBIDDEN, "최대 활성 대기 개수(3개)를 초과할 수 없습니다.")
- `BOOTH_NOT_FOUND` (HttpStatus.NOT_FOUND, "존재하지 않는 부스입니다.")

**5. 테스트 코드 보강**
- 컨트롤러가 아닌 서비스 레이어(`WaitingServiceTest`)에 핵심 비즈니스 로직(특히 활성 대기 3개 초과 시 예외 발생 여부) 단위 테스트를 작성하십시오.

---

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙을 **반드시** 준수하여 코드를 작성하십시오. 특히 import 순서와 와일드카드 사용 금지를 엄격히 지켜주십시오.
[checkstyle.xml](../../config/checkstyle/checkstyle.xml)
[intellij-java-codestyle.xml](../../config/codestyle/intellij-java-codestyle.xml)
[STYLE_SETUP.md](../../config/STYLE_SETUP.md)

