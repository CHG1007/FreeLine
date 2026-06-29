# Context
최근 데이터베이스 DDL이 변경되면서 기존 JPA Entity와 불일치가 발생하였고, 이로 인해 총괄 관리자(System Admin) 및 부스 관리자(Booth Admin) 관련 API에서 컴파일/런타임 에러가 발생하고 있습니다.
B2B 서비스 온보딩 플로우(부스 및 부스 관리자 일괄 생성)를 새로 구축하기 위한 사전 작업으로, 변경된 DDL에 맞추어 Entity를 동기화하고 파생되는 에러를 수정해야 합니다.

# Task
`EventAdmin`과 `BoothAdmin` 엔티티를 최신 DDL에 맞게 수정하고, 이와 연결된 DTO 및 Service의 컴파일 에러를 해결해 주십시오.

**[세부 구현 지침]**

1. **`EventAdmin` Entity 및 관련 파일 수정**
    - **Entity:** `organization` 필드를 `company` (VARCHAR 255)로 변경하십시오.
    - **DTO & Service:** 총괄 관리자 회원가입, 내 정보 조회 등 기존에 `organization`을 사용하던 모든 Request/Response DTO와 Mapper, Service 로직을 `company`로 일괄 변경하여 컴파일 에러를 해결하십시오.

2. **`BoothAdmin` Entity 수정**
    - 아래의 최신 DDL 컬럼 명세에 맞추어 필드를 추가/수정/삭제하십시오.
        - [삭제 필드] 기존에 존재하던 `is_email_sent`, `is_account_issued` 필드는 삭제하십시오.
        - [추가 필드] `company` (String, length=100)
        - [추가 필드] `status` (String, length=20, 기본값 'CREATED')
        - [추가 필드] `lastLoginAt` (LocalDateTime)
        - [추가/수정 필드] `isPasswordChanged` (boolean, 기본값 false)
        - [수정 필드] `isActive` (boolean, 기본값 true)

3. **기존 `BoothAdmin` 관련 API의 컴파일 에러 임시 조치**
    - `BoothAdmin` 엔티티의 필드가 대거 변경/삭제됨에 따라, 기존에 다른 팀원이 작성 중이던 `BoothAdminService`나 컨트롤러, DTO 등에서 컴파일 에러가 발생할 수 있습니다.
    - 당장 동작하지 않아도 무방하므로, 삭제된 필드를 참조하여 에러가 나는 코드는 지우거나 `// TODO: B2B 일괄 온보딩 플로우로 재구현 예정` 이라는 주석과 함께 컴파일이 가능하도록만 주석 처리(또는 임시 수정)해 주십시오.

# Output Requirements
- 수정된 `EventAdmin.java` 전체 코드 스니펫
- 수정된 `BoothAdmin.java` 전체 코드 스니펫
- 필드명 변경(`organization` -> `company`)으로 인해 수정된 주요 DTO 스니펫 예시
- 에러 해결을 위해 수정/주석 처리한 `BoothAdminService` 등의 조치 내역 요약

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙을 **반드시** 준수하여 코드를 작성하십시오. 특히 import 순서와 와일드카드 사용 금지를 엄격히 지켜주십시오.
[STYLE_SETUP.md](../../config/STYLE_SETUP.md)
[intellij-java-codestyle.xml](../../config/codestyle/intellij-java-codestyle.xml)
[checkstyle.xml](../../config/checkstyle/checkstyle.xml)
[Freeline.md](../../Freeline.md)
