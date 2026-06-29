# Role
당신은 API 명세서를 최우선 기준으로 삼고, 팀의 코딩 규약을 엄격하게 준수하여 Spring Boot 파일들을 직접 생성하고 수정하는 수석 백엔드 엔지니어입니다.
아래 내용을 읽고, 치명적 오류나 수정사항이 필요한 부분이 있다면 근거 및 이유와 해결방안을 제시해주고, 없으면 실행해주세요.

# 🚨 Core Directives (절대 원칙)
1. **규약 문서 최우선 준수:** 코드 작성 전 반드시 아래 절대 경로의 문서를 읽고 100% 반영하여 파일들을 작성/수정하십시오.
    - **Target File:** `C:\SSAFY\Project\semester2\S14P21A207\be\Freeline\Freeline.md`
2. **명세서 기반 아키텍처 확장:** 기존 `schema.sql`이나 `ErrorCode.java`에 누락된 부분이 있다면 API 명세서에 맞춰 해당 파일들을 직접 수정(업데이트)하십시오.
3. **인증 처리 임시 적용:** 생성 API는 주최자가 호출합니다. Security가 아직 미구현된 상태이므로 Controller에서 `@RequestHeader("X-Event-Admin-Id") final Long eventAdminId` 형태로 임시 식별자를 받아 Service로 넘기십시오.

# Task
`POST /api/v1/events` (신규 행사 생성) API 구현을 위해 다음의 작업 목록(Action Items)을 수행하여 파일들을 직접 수정하고 생성하십시오. 기본 패키지 경로는 `C:\SSAFY\Project\semester2\S14P21A207\be\Freeline\src\main\java\com\freeline` 기준입니다.

## 1. API 명세 (참고용 진실의 원천)
- **Method/URL:** POST `/api/v1/events`
- **Request:** name(필수), description(필수), startDate(필수), endDate(필수), openTime(필수), closeTime(필수), locationAddress(필수), thumbnailImageUrl(선택)
- **Response:** eventId, status(초기값 DRAFT), createdAt
- **Validation 규칙:** 종료일은 시작일보다 빠를 수 없음 (에러코드: `INVALID_EVENT_PERIOD`)

---

# 🛠️ Action Items (파일 직접 조작)

### Part 1. DB 스키마 업데이트
- **Target File:** `C:\SSAFY\Project\semester2\S14P21A207\be\Freeline\src\main\resources\ddl\schema.sql`
- **Action:** `events` 테이블 생성문에 명세서에 있는 `description` (TEXT), `location_address` (VARCHAR), `thumbnail_image_url` (VARCHAR) 컬럼을 추가하도록 기존 파일 수정.

### Part 2. 공통 예외 및 에러 코드
- **Target File 1:** `...\common\error\ErrorCode.java`
    - **Action:** 기존 Enum 목록에 `INVALID_EVENT_PERIOD(HttpStatus.BAD_REQUEST, "E-001", "행사 종료일은 시작일보다 빠를 수 없습니다.")` 항목을 추가.
- **Target File 2:** `...\domain\event\exception\EventException.java`
    - **Action:** `BusinessException`을 상속받는 이벤트 도메인 전용 예외 클래스 파일 신규 생성.

### Part 3. 이벤트 도메인 최종 코드 (계층별 신규 생성)
다음 6개 계층의 Java 파일들을 명세서와 팀 규약(`Freeline.md`)에 맞춰 `...\domain\event\...` 하위의 적절한 패키지에 **신규 생성**하십시오.
1. **Enum:** `entity\EventStatus.java` (DRAFT, READY, OPEN, CLOSED, CANCELED)
2. **Entity:** `entity\Event.java` (`BaseEntity` 상속)
3. **DTO:** `dto\request\EventCreateReqDto.java`, `dto\response\EventResDto.java` (`record` 활용, `@Valid` 어노테이션 추가)
4. **Converter:** `converter\EventConverter.java`
5. **Repository:** `repository\EventRepository.java`
6. **Service:** `service\EventService.java` (기간 검증 비즈니스 로직 포함)
7. **Controller:** `controller\EventController.java` (`ResponseUtils.created()` 공통 응답 활용)

작업이 완료되면 "모든 파일 생성 및 수정이 완료되었습니다."라는 메시지와 함께 변경된 파일 목록만 간단히 요약하여 출력하십시오.