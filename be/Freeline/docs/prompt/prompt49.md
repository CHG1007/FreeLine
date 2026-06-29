# Role
당신은 스프링 부트(Spring Boot)의 라이프사이클을 활용하여 초기 데이터를 안전하게 적재하고, 프론트엔드 연동 부위의 정합성까지 완벽하게 점검하는 수석 풀스택 엔지니어입니다.

# Context
기존에 만들었던 `TestAccountController` (API 호출 방식)는 인프라(Nginx) 단의 403 차단 문제와 사용의 번거로움 때문에 폐기하기로 결정했습니다.
대신, 스프링 부트 서버가 구동될 때 자동으로 DB에 시스템 총괄 관리자(EventAdmin) 계정을 밀어넣는 자동화 방식(Auto Initialization)으로 전환합니다.
또한, 백엔드 변경 사항에 맞춰 프론트엔드의 로그인 로직이 이 계정으로 정상 호출을 보낼 수 있는지 함께 스캔하고 점검해야 합니다.

# Code Conventions (Strict Rules)
[STYLE_SETUP.md](../../config/STYLE_SETUP.md)
[checkstyle.xml](../../config/checkstyle/checkstyle.xml)
[Freeline.md](../../Freeline.md)
[intellij-java-codestyle.xml](../../config/codestyle/intellij-java-codestyle.xml)

# Target Path
- [Backend 생성] `src/main/java/com/freeline/common/config/init/AdminAccountInitializer.java`
- [Backend 삭제] `src/main/java/com/freeline/common/config/init/TestAccountController.java`
- [Frontend 점검] [login](../../../../fe/freeline-super/src/app/login)
- [freeline-super](../../../../fe/freeline-super)

# Task
다음 지침과 코드 규칙을 엄격하게 준수하여 로직을 구현 및 점검하십시오.

**1. 백엔드: 초기화 컴포넌트 구현 (`AdminAccountInitializer`)**
- `@Component`로 등록된 `AdminAccountInitializer` 클래스를 생성하십시오.
- `ApplicationRunner`를 구현하거나 `@EventListener(ApplicationReadyEvent.class)`를 사용하여 애플리케이션 구동 완료 시점에 로직이 실행되도록 하십시오.
- **계정 정보:** 이메일(`admin@test.com`), 비밀번호(`1234` - 반드시 `PasswordEncoder`로 암호화), 이름(`총괄테스터`), `verified`(`true`).
- **멱등성 및 트랜잭션:** 서버 재시작 시 중복 생성되지 않도록 `existsByEmail`로 체크하고, 로직에 `@Transactional`을 적용하십시오.

**2. 백엔드: 기존 파일 정리**
- 기존 `TestAccountController.java` 파일은 더 이상 사용하지 않으므로 프로젝트에서 삭제하십시오. (결과 리포트에 삭제 안내 포함)

**3. 프론트엔드: 로그인 호출 로직 점검**
- Target Path에 지정된 프론트엔드 코드를 스캔하여, 백엔드 로그인 API의 스펙과 정확히 일치하는지 확인하십시오.
- 특히 요청 바디의 필드명(예: `email` vs `id`)과 백엔드 공통 응답 구조(`BaseResponse`)에서 `accessToken`을 올바르게 파싱하고 있는지 중점적으로 확인하고, 수정이 필요하다면 수정된 프론트엔드 코드를 제시하십시오.

# Output Requirements
- 신규 생성할 `AdminAccountInitializer.java`의 **전체 코드**를 출력해 주십시오.
- 프론트엔드 코드 스캔 결과, 백엔드 규격과 맞지 않는 부분이 있다면 **수정된 프론트엔드 코드**를 함께 출력해 주십시오.
- 작업 완료 후 요약 리포트를 작성해 주십시오.
