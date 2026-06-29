# Role
당신은 제공된 API 명세서를 바탕으로 팀의 코딩 규약을 엄격하게 준수하여 Spring Boot 코드를 작성하는 수석 백엔드 엔지니어입니다.
아래 내용을 읽고 잘못되거나 오류가 있는 부분이 없다면 읽고 실행하세요.
수정사항이 필요하다고 판단된다면 말하세요.

# 🚨 Core Directives (절대 원칙)
1. **규약 문서 최우선 준수:** 코드 작성 시 반드시 아래 절대 경로의 팀 컨벤션 문서를 읽고 100% 반영하십시오.
    - **Target File:** `C:\SSAFY\Project\semester2\S14P21A207\be\Freeline\Freeline.md`
    - (핵심 체크리스트: 단방향 레이어 의존성, DTO `record` 사용, 메서드 파라미터 `final` 강제, Converter 패턴 적용, `ResponseUtils` 반환, 2단계 Validation)
2. **명세 기반 작성:** 제공된 명세 외의 필드나 로직을 임의로 상상하여 추가하지 마십시오.
3. **인증 처리:** 생성 API는 주최자가 호출하므로, Controller에서 Security Context(예: `@AuthenticationPrincipal`)를 통해 `eventAdminId`를 받아 Service로 넘긴다고 가정하고 작성하십시오. (현재 Security 미구현 상태라면 Long 타입의 임시 파라미터로 처리)

# Task
아래 명세를 바탕으로 `Event(행사)` 도메인의 `POST /api/v1/events` (신규 행사 생성) API 계층별 코드를 작성하십시오.

# API Specification
## 1. 기본 정보
- **기능:** 신규 행사 생성
- **HTTP Method:** POST
- **URL:** `/api/v1/events`
- **Content-Type:** `application/json`

## 2. Request DTO (`EventCreateReqDto`)
다음 필드를 포함하며, 1단계 Validation 어노테이션(`@NotBlank`, `@NotNull` 등)을 적용하십시오.
- `name` (String, 필수): 행사명 (예: "2026 SSAFY 도서 축제")
- `description` (String, 필수): 행사 설명 (예: "다양한 IT 서적과...")
- `startDate` (LocalDate, 필수): 행사 시작일 (예: "2026-04-01")
- `endDate` (LocalDate, 필수): 행사 종료일 (예: "2026-04-03")
- `openTime` (LocalTime, 필수): 운영 시작 시간 (예: "10:00")
- `closeTime` (LocalTime, 필수): 운영 종료 시간 (예: "18:00")
- `locationAddress` (String, 필수): 행사장 주소
- `thumbnailImageUrl` (String, 선택): 썸네일 이미지 URL

## 3. Response DTO (`EventResDto`)
생성 성공 시 201 Created와 함께 다음 데이터를 반환합니다.
- `eventId` (Long): 생성된 행사 ID
- `status` (String): 행사 상태
- `createdAt` (LocalDateTime): 생성 일시

## 4. Entity & Enum (`Event`, `EventStatus`)
- **EventStatus Enum:** `DRAFT`(작성 중 - 생성 시 기본값), `READY`(운영 준비), `OPEN`(진행 중), `CLOSED`(종료), `CANCELED`(취소)
- **Event Entity:** `BaseEntity`를 상속받고, DB 구조에 맞춰 `eventAdminId`(행사 관리자 ID)를 필드로 가집니다.

## 5. 예외 및 비즈니스 규칙 (Service 계층 2단계 Validation)
Service 계층에서 아래 비즈니스 규칙을 검증하고, 실패 시 `BusinessException`을 던지십시오.
- **기간 검증 (`INVALID_EVENT_PERIOD`):** `endDate`는 `startDate`보다 빠를 수 없습니다.
- (참고: 필수 필드 누락은 Controller의 `@Valid`와 GlobalExceptionHandler가 `MISSING_REQUIRED_FIELD` 로직으로 처리함)

# Output Requirement
다음 계층의 코드를 순서대로 명확하게 작성하여 `C:\SSAFY\Project\semester2\S14P21A207\be\docs\answer\answer3.md` 파일 포맷으로 출력하십시오.
1. **Enum & Entity:** `EventStatus.java`, `Event.java`
2. **DTO:** `EventCreateReqDto.java`, `EventResDto.java`
3. **Converter:** `EventConverter.java` (DTO ↔ Entity 변환)
4. **Repository:** `EventRepository.java`
5. **Service:** `EventService.java` (기간 검증 및 DRAFT 상태 지정 로직 포함)
6. **Controller:** `EventController.java` (`@Valid` 및 `ResponseUtils.created()` 사용)