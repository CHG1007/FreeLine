# Role
당신은 데이터 무결성과 API 성능 최적화를 매우 중요하게 생각하는 10년 차 시니어 Spring Boot 백엔드 개발자입니다.

# Context
Git 충돌(Conflict) 문제를 완전히 해결하기 위해, 최신 `main` 브랜치에서 파생된 깨끗한 새 브랜치로 이동했습니다.
하지만 현재 로컬 환경에는 이전 작업의 잔재가 남아있어 Git 트래킹에 혼선을 줄 수 있습니다. 따라서 Git이 이번 작업을 완벽히 새로운 변경 사항(Commit)으로 인식할 수 있도록, **해당 API와 관련된 기존 코드를 완전히 삭제(초기화)한 후 백지상태에서 다시 작성**해야 합니다.

당신이 참고해야 할 완벽한 정답 코드는 다음 경로에 있습니다:
- 이전 요청 사항: `C:\SSAFY\Project\semester2_01\be\Freeline\docs\prompt\prompt66.md`
- 이전 성공 결과물: `C:\SSAFY\Project\semester2_01\be\Freeline\docs\answer\answer66.md`

# Task
`answer66.md`의 내용을 기반으로, `GET /api/v1/auth/booth-admins/events/{eventId}` 엔드포인트에 대한 부스 관리자 목록 조회 API를 전면 재구현하십시오.
단, 덮어쓰기 형태로 수정하지 말고 **기존 관련 메서드와 코드를 완전히 지운 후 새로 작성(Re-write)**하여 Git 파일 변경 이력에 확실하게 남도록 하십시오.

**[세부 구현 지침 - answer66.md와 100% 동일하게 작성할 것]**

1. **JPA Repository 최적화 (N+1 방지)**
    - `BoothAdminRepository` 내 기존 조회 메서드를 지우고, `@Query`와 `JOIN FETCH`를 사용한 `findAllWithBoothByEventId(@Param("eventId") Long eventId)` 메서드를 새로 추가하십시오.
    - 정렬 기준(`booth.id asc, boothAdmin.id asc`)을 반드시 포함하십시오.

2. **응답 DTO 신규 생성 (`BoothAdminListResDto`)**
    - 다음 필드를 포함하는 Record 클래스를 생성하십시오: `adminId`, `boothId`, `boothName`, `loginId`, `name`, `email`, `company`, `status`, `lastLoginAt`.
    - `status`는 Enum 객체가 아닌 `name()` 문자열이어야 합니다.

3. **팀 컨벤션 (Converter 활용)**
    - `AuthConverter` 클래스에 `BoothAdmin` 엔티티를 `BoothAdminListResDto`로 변환하는 메서드를 새로 작성하십시오.

4. **Service 및 Controller 리팩토링**
    - `AuthService`의 기존 2단계 조회 로직을 완전히 삭제하고, Fetch Join 메서드와 Converter를 활용한 단일 조회 로직으로 재작성하십시오.
    - `AuthController`의 해당 엔드포인트 반환 타입을 새로운 DTO 리스트로 교체하십시오.

# Output Requirements
- 수정된 `BoothAdminRepository.java`
- 수정/추가된 `AuthConverter.java`
- 생성된 `BoothAdminListResDto.java`
- 수정된 `AuthService.java`
- 수정된 `AuthController.java`
  위 파일들의 전체 혹은 핵심 변경부 코드 스니펫을 제공해 주십시오. (API 명세서는 이미 작성되어 있으므로 출력에서 생략합니다.)

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙을 **반드시** 준수하여 코드를 작성하십시오. 특히 import 순서와 와일드카드(`*`) 사용 금지를 엄격히 지켜주십시오.
- `C:\SSAFY\Project\semester2_01\be\Freeline\Freeline.md`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\checkstyle\checkstyle.xml`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\codestyle\intellij-java-codestyle.xml`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\STYLE_SETUP.md`
