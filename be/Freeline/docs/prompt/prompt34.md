# Role
당신은 기존 시스템의 안정성과 프로젝트 내 **코드 컨벤션(일관성)**을 최우선으로 고려하며, 특정 컨트롤러만 안전하게 보안 리팩토링하는 수석 백엔드 엔지니어입니다.

# Context
현재 프로젝트의 `EventController`는 스프링 시큐리티의 JWT 필터를 거치고 있음에도 불구하고, 여전히 임시 방편인 `@RequestHeader("X-Event-Admin-Id")`를 파라미터로 받고 있습니다.
우리는 이전에 `WaitingController`를 리팩토링할 때, 임시 헤더를 제거하고 `Authentication authentication` 파라미터를 받아 `authentication.getName()`으로 ID를 추출하는 패턴을 프로젝트 표준으로 확립했습니다.

# Task
`EventController`의 모든 API 엔드포인트에서 `@RequestHeader("X-Event-Admin-Id")`를 완전히 제거하고, 프로젝트 표준 JWT 추출 패턴에 맞춰 리팩토링해 주십시오.

# Implementation Guide (엄격한 지침)

**1. 파라미터 수정 및 패턴 통일 (`EventController`)**
- 기존 코드: `public ResponseEntity<?> doSomething(@RequestHeader("X-Event-Admin-Id") Long eventAdminId, ...)`
- 변경 코드: `public ResponseEntity<?> doSomething(Authentication authentication, ...)`
- 컨트롤러 내부에 `private Long extractId(Authentication authentication) { return Long.valueOf(authentication.getName()); }` 헬퍼 메서드를 추가하여 중복을 제거하십시오.

**2. 서비스 계층 (`EventService`) 원형 보존**
- `EventService`의 기존 메서드 시그니처(파라미터 타입과 순서)는 완벽하게 작동하고 있으므로 **최대한 원형을 보존**하십시오.
- 컨트롤러에서 `extractId`로 뽑아낸 `Long` 타입의 ID를 기존 `EventService`의 메서드에 `eventAdminId` 인자로 그대로 전달하기만 하면 됩니다.

**3. 전체 행사 목록 조회 API (`GET /api/v1/events`) 특별 확인**
- 현재 전체 조회 API가 `X-Event-Admin-Id` 헤더를 받고 있었으나 서비스에서 필터링에 사용하지 않는 버그(권한 미분리)가 의심됩니다.
- 이번 컨트롤러 리팩토링에서는 일단 `extractId`로 추출한 ID를 서비스로 넘겨주는 구조까지만 맞추고, 서비스의 비즈니스 로직(조회 쿼리 등)을 무리하게 바꾸지는 마십시오. (비즈니스 로직 수정은 별도 작업으로 진행 예정)

# Output Requirements
- 리팩토링이 완료된 `EventController.java`의 전체 코드를 출력해 주십시오.
- 만약 `EventService.java`에 불가피하게 파라미터를 추가/수정해야 할 부분이 있다면 해당 부분의 코드 스니펫만 제공하고 이유를 설명해 주십시오.
- **`auth`, `config` 패키지의 파일이나 타 도메인은 절대 건드리지 마십시오.**

---
# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙을 **반드시** 준수하여 코드를 작성하십시오.
[checkstyle.xml](../../config/checkstyle/checkstyle.xml)
[intellij-java-codestyle.xml](../../config/codestyle/intellij-java-codestyle.xml)
[STYLE_SETUP.md](../../config/STYLE_SETUP.md)
[Freeline.md](../../Freeline.md)
