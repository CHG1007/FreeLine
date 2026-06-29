# Context
백엔드의 데이터베이스 DDL 및 API DTO 규격이 전면 수정되었습니다. 이에 따라 프론트엔드 애플리케이션에서 백엔드와 통신하는 API 페이로드, 타입 정의(Interface/Type), 그리고 UI 컴포넌트(폼 바인딩 등)에서 불일치가 발생할 것으로 예상됩니다.
API 통신 에러(400 Bad Request 등)를 사전에 방지하기 위해 프론트엔드 코드를 백엔드 최신 규격에 맞게 동기화해야 합니다.

# Task
프론트엔드 프로젝트 소스 코드를 검색하여, 아래의 백엔드 변경 사항이 반영되도록 관련된 모든 파일(Types, API Calls, Components)을 수정해 주십시오.
[fe](../../../../fe)
**[세부 구현 지침]**

1. **총괄 관리자(System/Event Admin) 관련 `organization` -> `company` 일괄 변경**
    - **타입 정의 (Types/Interfaces):** 총괄 관리자 회원가입 Request, 내 정보 조회 Response, 정보 수정 Request 등과 관련된 타입 정의에서 `organization`을 `company`로 모두 변경하십시오.
    - **API 호출부 (API Functions):** Axios 또는 Fetch 래퍼 함수에서 백엔드로 전송하는 JSON 페이로드의 키값을 `company`로 변경하십시오.
    - **UI 컴포넌트 (Components):** 회원가입 페이지, 마이페이지(내 정보 수정) 등의 폼(Form) 상태 관리(state)와 `<input>` 태그의 `name` 및 바인딩 변수를 `organization`에서 `company`로 수정하십시오. 화면에 표시되는 라벨(Label)이 "소속" 또는 "기관"이라면 그대로 두어도 무방합니다.

2. **부스 관리자(Booth Admin) 타입(Interface) 최신화**
    - 부스 관리자 관련 타입 정의(`BoothAdmin` 관련 인터페이스)가 존재한다면 다음 규격에 맞게 갱신하십시오.
        - [삭제] `isEmailSent`, `isAccountIssued`
        - [추가] `company` (string)
        - [추가] `status` (string)
        - [추가] `lastLoginAt` (string | null)
        - [추가] `passwordChanged` (boolean)
        - [추가/수정] `active` (boolean)

3. **에러 방지용 임시 주석 처리**
    - 부스 관리자(Booth Admin)와 관련하여 기존에 다른 팀원이 작성 중이던 페이지나 API 로직 중, 삭제된 필드를 참조하여 타입 에러가 나는 곳이 있다면 `// TODO: B2B 일괄 온보딩 플로우로 재구현 예정` 이라는 주석과 함께 컴파일(빌드)이 가능하도록 코드를 임시로 막아 주십시오.

# Output Requirements
- 수정된 주요 Type/Interface 코드 스니펫
- 수정된 API 호출부(axios 등) 스니펫
- 수정된 폼(Form) 상태 관리 로직(Vue/React 등) 스니펫
- 변경 사항이 적용된 파일 목록 및 요약
