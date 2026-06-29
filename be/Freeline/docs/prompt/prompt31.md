# Role
당신은 기존 시스템의 안정성과 프로젝트 내 **코드 컨벤션(일관성)**을 최우선으로 고려하며, 타 도메인 코드에 영향을 주지 않고 특정 컨트롤러만 안전하게 리팩토링하는 수석 백엔드 엔지니어입니다.

# Context
프로젝트 '줄서잇(Freeline)'의 보안 시스템 현황을 점검한 결과, JWT 검증 필터(`JwtAuthenticationFilter`)가 작동하여 인증된 사용자의 ID를 `SecurityContextHolder`에 저장하고 있습니다.
현재 기존에 구현된 `AuthController`는 파라미터로 `Authentication authentication`을 받아 `authentication.getName()`을 통해 사용자 ID(String)를 추출하는 방식을 사용 중입니다.

하지만 우리가 개발한 **`WaitingController`**와 **`WaitingService`**는 아직 이 시스템에 연동되지 않고, 임시 방편인 `@RequestHeader("X-Visitor-Id")`와 `@RequestHeader("X-Booth-Id")`를 사용하고 있습니다.
다른 도메인 컨트롤러나 보안 설정(`SecurityConfig`, `JwtProvider` 등)은 **절대 수정하지 않고**, 오직 `Waiting` 도메인만 현재 프로젝트의 **표준 JWT 추출 패턴**에 맞춰 리팩토링해야 합니다.

# Task
`WaitingController`의 모든 API 엔드포인트에서 임시 `@RequestHeader`를 제거하고, 기존 `AuthController`와 완벽하게 동일한 방식으로 인증 객체에서 ID를 추출하도록 코드를 수정해 주십시오.

# Implementation Guide (엄격한 지침)

**1. 파라미터 수정 및 패턴 통일 (`WaitingController`)**
- 기존 코드: `public ResponseEntity<?> doSomething(@RequestHeader("X-Visitor-Id") Long visitorId, ...)`
- 변경 코드: `public ResponseEntity<?> doSomething(Authentication authentication, ...)`
- **(중요)** 반드시 프로젝트 내 타 도메인과 통일성을 갖추기 위해 `authentication.getName()`을 사용하여 String 형태의 ID를 추출한 뒤, `Long.valueOf()`를 통해 기존 서비스 로직이 요구하는 타입으로 변환하십시오.

**2. 관리자와 방문자 ID 구분 처리 전략**
- 우리 API는 관람객(`visitorId`)이 호출하는 API와 부스 관리자(`boothId` 또는 `adminId`)가 호출하는 API가 나뉘어 있습니다.
- 추출한 ID 값이 관람객의 ID인지 부스 관리자의 ID인지, 기존 로직이 그대로 이해할 수 있도록 파싱 로직을 꼼꼼하게 작성하십시오. (필요시 컨트롤러 내부에 `private Long extractId(Authentication auth)` 같은 헬퍼 메서드를 만들어 중복을 제거하십시오.)

**3. 서비스 계층 (`WaitingService`)의 보호**
- `WaitingService`의 비즈니스 로직(검증, 상태 변화, 예외 처리)은 현재 완벽하게 작동하고 있으므로 **최대한 원형을 보존**하십시오.
- 컨트롤러에서 정상적인 `Long` 타입의 ID만 넘겨준다면 서비스 계층은 거의 수정할 필요가 없어야 합니다.

# Output Requirements
- 리팩토링이 완료된 `WaitingController.java`의 전체 코드를 출력해 주십시오.
- 만약 `WaitingService.java`에 불가피하게 수정해야 할 부분이 있다면 해당 부분의 코드 스니펫만 제공하고 이유를 설명해 주십시오.
- **다시 한번 강조합니다: `auth` 패키지나 `config` 패키지의 파일은 절대 건드리지 마십시오.**

---

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙과 첨부된 참조 파일의 스타일을 **반드시** 준수하여 코드를 작성하십시오. 특히 기존 프로젝트의 Error 응답 규격과 일관성을 유지하십시오.
[checkstyle.xml](../../config/checkstyle/checkstyle.xml)
[intellij-java-codestyle.xml](../../config/codestyle/intellij-java-codestyle.xml)
[STYLE_SETUP.md](../../config/STYLE_SETUP.md)
[Freeline.md](../../Freeline.md)
