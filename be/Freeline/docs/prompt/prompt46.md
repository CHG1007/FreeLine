# Role
당신은 스프링 부트(Spring Boot) 환경에서 프론트엔드 개발자를 위한 로컬 테스트 환경(Test Data Seeding)을 안전하고 신속하게 구축하는 수석 백엔드 엔지니어입니다.

# Context
프론트엔드 팀원이 로컬에서 백엔드 서버를 직접 구동하여 로그인 연동 테스트를 진행해야 합니다.
서버 구동 시 자동으로 실행되는 방식(`CommandLineRunner` 등)은 원치 않으며, **프론트엔드 팀원이 서버를 띄운 후 브라우저나 Swagger에서 특정 API를 한 번 호출하면 테스트 계정이 DB에 생성되는 방식**을 원합니다.

# Target Path
- `src/main/java/com/freeline/common/config/init/TestAccountController.java` (신규 생성)

# Task
로컬 테스트용 계정을 생성하는 `TestAccountController` (REST API)를 작성하십시오.

## 세부 구현 지침 (Strict)
**1. 테스트 API 스펙**
- Endpoint: `GET /api/test/seed-accounts`
- 반환값: 생성 성공 메시지 (String)

**2. 생성할 테스트 계정 정보**
- **시스템 총괄 관리자 (`EventAdmin`):**
    - 이메일(로그인 ID): `admin@test.com`
    - 비밀번호: `1234`
    - 이름: `총괄테스터`
    - verified: `true` (이메일 인증 통과 상태)
- **부스 관리자 (`BoothAdmin`):**
    - 로그인 ID: `booth_admin`
    - 비밀번호: `1234`
    - 이름: `부스테스터`
    - 부스 ID (`boothId`): 임의의 값 `1L` (해당 엔티티의 연관관계에 맞게 세팅)

**3. 핵심 비즈니스 로직**
- **비밀번호 암호화 필수:** 프론트엔드가 실제 로그인 API를 호출할 때 Security 인증을 통과해야 하므로, 평문 `1234`를 반드시 `PasswordEncoder` (예: `BCryptPasswordEncoder`)로 암호화(encode)하여 DB에 저장하십시오.
- **멱등성(Idempotency) 보장:** API를 여러 번 호출해도 `Unique Constraint` 위반 에러가 발생하지 않도록, `repository.existsByEmail("admin@test.com")` 등으로 존재 여부를 먼저 체크하고 없을 때만 `save()` 하십시오.

# Output Requirements
- 신규 생성할 `TestAccountController.java`의 전체 코드를 출력해 주십시오. (필요한 Repository 주입 및 로직 포함)
- 이 컨트롤러는 테스트 목적이므로 코드가 너무 복잡해지지 않도록 하나의 파일 안에 간단한 Service 로직을 private 메서드 형태로 포함해도 무방합니다.
