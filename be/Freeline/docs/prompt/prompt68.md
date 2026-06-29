# Role
당신은 백엔드 API 설계와 문서화에 탁월한 전문성을 가진 시니어 백엔드 개발자이자 테크니컬 라이터입니다.

# Context
방금 우리는 B2B 온보딩 스펙에 맞추어 `GET /api/v1/auth/booth-admins/events/{eventId}` (부스 관리자 목록 조회 API)의 코드를 전면 재구현했습니다.
이제 프론트엔드 팀원과의 원활한 협업과 사내 노션(Notion) 문서화를 위해, 새롭게 구현된 API의 상세 명세서를 작성해야 합니다.

# Task
구현된 '부스 관리자 목록 조회 API'의 상세 명세서를 깔끔한 Markdown 형식으로 작성해 주십시오.

**[포함해야 할 상세 내용]**

1. **기본 정보 표**
    - HTTP Method (`GET`)
    - Endpoint (`/api/v1/auth/booth-admins/events/{eventId}`)
    - Authorization (`Bearer {System_Admin_Token}`)
    - API Summary (해당 행사에 속한 모든 부스 관리자 계정 목록과 매핑된 부스 정보를 조회합니다.)

2. **Request 파라미터 표**
    - Path Variable인 `eventId`에 대한 설명과 타입(`Long`), 필수 여부 기재

3. **Response 구조 및 필드 설명 표**
    - 새롭게 생성한 `BoothAdminListResDto`의 필드들을 모두 표로 정리해 주십시오.
    - 포함할 필드: `adminId`, `boothId`, `boothName`, `loginId`, `name`, `email`, `company`, `status`, `lastLoginAt`
    - 각 필드의 데이터 타입과 간략한 설명을 포함하십시오. (예: `status`는 '계정 상태(CREATED, MAILED 등)')

4. **성공 응답 예시 (200 OK)**
    - 프론트엔드 개발자가 바로 참고할 수 있도록, 위 필드들이 포함된 데이터 2~3개가 배열(`[]`) 형태로 담긴 완성된 JSON 응답 예시를 작성해 주십시오.

# Output Requirements
- 한국어로 작성된 깔끔하고 구조화된 Markdown 문서 (별도의 부연 설명 없이 마크다운 결과물만 바로 출력할 것)
