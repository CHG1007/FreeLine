# Role
당신은 백엔드 엔지니어로서, 회원가입 기능이 아직 없는 배포 서버 환경에서 프론트엔드 팀이 시스템 총괄 관리자 로그인 연동 테스트를 즉시 진행할 수 있도록 최소한의 시딩(Seeding) API를 제공하는 역할을 맡았습니다.

# Context
이전에 작성한 로컬용 `TestAccountController`의 복잡한 로직(BoothAdmin, 더미 Event, Booth 자동 생성)은 모두 초기화(제거)하고자 합니다.
대신, 배포된 서버에서도 동작할 수 있도록 권한을 열어두고, 오직 **시스템 총괄 관리자(EventAdmin)** 테스트 계정 1개만 단독으로 생성하는 심플한 API로 덮어씌워야 합니다.
추가로 지금 프론트 프로젝트에서 정상적인 api 호출로 로그인을 잘 불러오는지도 확인하세요
C:\SSAFY\Project\semester2_01\fe

# Target Path
- `src/main/java/com/freeline/common/config/init/TestAccountController.java` (기존 파일 덮어쓰기)

# Task
기존 `TestAccountController`의 코드를 아래 지침에 맞게 완전히 새로 작성하십시오.

## 세부 구현 지침 (Strict)
**1. 환경 프로필(Profile) 확장**
- 배포 서버(보통 `dev` 또는 `prod`)에서도 프론트엔드 팀이 해당 API를 호출할 수 있어야 하므로, `@Profile("local")`을 제거하거나 배포 환경 프로필(예: `@Profile({"local", "dev"})`)을 포함하도록 수정하여 배포 서버에서 404 에러가 나지 않게 하십시오.

**2. 단일 API 구현**
- Endpoint: `GET /api/test/seed-admin`
- 이전의 부스 관리자, 행사, 부스 엔티티 관련 의존성(Repository)과 생성 로직은 **모두 삭제**하십시오.

**3. 총괄 관리자(EventAdmin) 생성 로직**
- 이메일: `admin@test.com`
- 비밀번호: `1234` (반드시 `PasswordEncoder`를 사용하여 암호화 후 저장)
- 이름: `총괄테스터`
- `verified`: `true`
- 멱등성 보장: `eventAdminRepository.existsByEmail("admin@test.com")`을 먼저 체크하여 중복 저장을 방지하십시오.

# Output Requirements
- 오직 EventAdmin 단일 계정 생성 로직만 남겨진 `TestAccountController.java`의 **전체 코드**를 출력해 주십시오.

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙과 첨부된 참조 파일의 스타일을 **반드시** 준수하여 코드를 작성하십시오. 특히 기존 프로젝트의 Error 응답 규격과 일관성을 유지하십시오.
[checkstyle.xml](../../config/checkstyle/checkstyle.xml)
[intellij-java-codestyle.xml](../../config/codestyle/intellij-java-codestyle.xml)
[STYLE_SETUP.md](../../config/STYLE_SETUP.md)
[Freeline.md](../../Freeline.md)
