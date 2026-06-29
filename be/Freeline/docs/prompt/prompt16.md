# Role
당신은 제공된 API 명세와 비즈니스 규칙을 바탕으로 Spring Boot 기능을 구현하는 수석 백엔드 엔지니어입니다.

# Context
우리는 `Event` 도메인의 API를 개발 중이며, 이번에는 행사의 대기열 운영에 필요한 세부 정책을 설정하는 기능을 구현합니다. 아직 Security(JWT)가 연동되지 않아 이전과 동일하게 `X-Event-Admin-Id` 헤더로 주최자 권한을 인가합니다.

# Task
`Event` 도메인의 **"행사 운영 정책 설정 및 수정 (PUT)"** API를 구현해 주십시오.

---

# API 명세서: 행사 운영 정책 설정 및 수정
- **Endpoint:** `PUT /api/v1/events/{eventId}/policies`
- **Headers:** - `X-Event-Admin-Id: {admin_id}` (임시 인증)
    - `Content-Type: application/json`
- **Path Variables:** `eventId` (Long)
- **Request Body (EventPolicyReqDto):**
    - `default_stay_sec` (Integer): 예상 체류 시간 (초) -> **0보다 커야 함**
    - `default_max_waiting` (Integer): 최대 대기 인원
    - `default_call_count` (Integer): 앞큐 호출 인원 수
    - `default_call_ttl` (Integer): 기본 호출 유효시간 (초)
    - `default_defer_limit` (Integer): 기본 미루기 제한 횟수
- **Response (Success - 200):**
    - `policy_id`, `event_id`, `updated_at` 반환 (`EventPolicyResDto`)

---

# Implementation Guide (핵심 구현 지침)

**1. 엔티티 설계 (`EventPolicy`)**
- `Event` 엔티티와 1:1 매핑(`@OneToOne`)되는 `EventPolicy` 엔티티를 생성하십시오.
- 양방향 또는 단방향 연관관계를 적절히 설정하고, 필드들은 Integer 타입으로 구성하십시오.
- JPA Auditing(`@CreatedDate`, `@LastModifiedDate` 등)을 적용하여 생성/수정 시간을 관리하십시오.

**2. DTO 및 JSON 매핑**
- API 명세서의 JSON Key가 `snake_case`(`default_stay_sec` 등)로 되어 있습니다. Java 객체는 `camelCase`(`defaultStaySec`)를 사용하되, Jackson의 `@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)` 또는 `@JsonProperty`를 활용하여 JSON 직렬화/역직렬화가 명세서와 정확히 일치하도록 구성하십시오.
- `EventPolicyReqDto`에 `@Positive`, `@Min(0)` 등 `jakarta.validation.constraints`를 활용해 유효성 검사를 추가하십시오. (특히 `defaultStaySec`는 0보다 커야 합니다.)

**3. 비즈니스 로직 (Service Layer)**
- 기존에 만들어둔 `EventService.getAuthorizedEvent(eventAdminId, eventId)`를 재사용하여 권한을 검증하십시오.
- `PUT` 메서드의 특성(Upsert)에 맞게 로직을 작성하십시오:
    - 해당 행사의 정책(`EventPolicy`)이 이미 존재하면 **Update (수정)**
    - 존재하지 않으면 **Insert (신규 생성 및 저장)**

**4. ErrorCode 추가 (필요시)**
- 정책 관련 비즈니스 예외가 필요하다면 `ErrorCode`에 추가하십시오. (단, 단순 입력값 Validation 오류는 기존의 `@Valid`와 `GlobalExceptionHandler`를 통해 처리되도록 하십시오.)

**5. 테스트 코드 보강**
- `EventPolicy` 생성 성공(최초 등록), 수정 성공(이미 존재할 때), Validation 실패 케이스, 권한 없음 케이스 등을 `EventServiceTest`에 추가하십시오.

---

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙을 **반드시** 준수하여 코드를 작성하십시오. 특히 import 순서와 와일드카드 사용 금지를 엄격히 지켜주십시오.
해당 파일들을 참고해서 규칙을 확인하세요
[checkstyle.xml](../../config/checkstyle/checkstyle.xml)
[intellij-java-codestyle.xml](../../config/codestyle/intellij-java-codestyle.xml)
[STYLE_SETUP.md](../../config/STYLE_SETUP.md)
