# Context
현재 Spring Boot 백엔드 환경에서 DB를 순수 DDL(`ddl.sql`)만 사용하여 완전히 빈 깡통 상태로 초기화 후 재배포했습니다. 해당 `ddl.sql` 파일에는 데이터 `INSERT` 구문이 전혀 없습니다.
그런데 프론트엔드 및 스웨거에서 임시 관리자 계정인 `admin@test.com` (비밀번호: `1234` 등)으로 여전히 정상 로그인이 되고 있습니다.

# Task
DB가 비어있음에도 해당 계정으로 로그인이 성공하는 원인을 찾기 위해, 백엔드 전체 코드를 스캔하여 임시 계정이 자동으로 주입되거나 인증을 통과하는 정확한 출처를 찾아내십시오.

**[집중 스캔 대상]**
1. **SQL 데이터 스크립트:** `src/main/resources/data.sql` 또는 `import.sql` 파일에 해당 계정을 `INSERT` 하는 쿼리가 있는지 확인.
2. **Java 초기화 로직 (Dummy Data Loader):** `@PostConstruct`, `CommandLineRunner`, `ApplicationRunner` 등을 사용하여 서버 구동 시 `EventAdmin` 엔티티를 강제로 `save()` 하는 초기화 클래스(예: `InitDb.java`, `DummyDataLoader.java` 등)가 있는지 확인.
3. **인증(Auth/Security) 하드코딩:** `AuthService`, `CustomUserDetailsService` 또는 `SecurityConfig` 등에서 DB 조회 로직을 타기 전에 `email == "admin@test.com"` 이면 무조건 인증을 통과시키거나 임시 토큰을 발급하는 하드코딩 백도어 로직이 있는지 확인.

# Output Requirements
1. **원인 파일 및 위치:** 해당 로직이 포함된 정확한 파일 경로와 클래스/메서드 명을 알려주십시오.
2. **코드 스니펫:** 범인이 되는 해당 부분의 실제 코드를 발췌하여 보여주십시오.
3. **운영 배포 가이드:** 정식 운영 서버 오픈 전에 이 로직을 어떻게 처리해야 하는지(예: 삭제, 프로파일 분리 등) 기술 부채(Tech Debt) 관점에서의 가이드를 제시해 주십시오.

확인하려는거니까 코드 변경같은건 하지말고 내용만 알려줘
