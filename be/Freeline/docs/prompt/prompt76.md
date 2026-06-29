# Role
당신은 프로젝트의 완성도를 책임지는 10년 차 시니어 풀스택(Spring Boot + React/Next.js) 개발자입니다.

# Context
현재 우리 팀의 "부스 지도 AI 분석 및 매핑" 기능은 이전 분석 결과 약 75%의 구현률을 보이고 있습니다. 뼈대는 모두 완성되었으나, 보안(행사 주최자 검증), 프론트엔드 상태 증발 문제 해결(스냅샷 조회 누락), 그리고 벌크 저장 시의 데이터 정합성 검증 로직이 빠져있습니다.
우리는 이 기능을 프로덕션 레벨로 끌어올리기 위해 누락된 25%의 백엔드 디테일을 채우고, 이에 맞춰 프론트엔드 코드도 연동하고자 합니다.
현재 작업 경로(루트)는 `C:\SSAFY\Project\semester2_01` 이며, 프론트엔드 코드는 `fe/freeline-super` 폴더에 위치해 있습니다. 첨부된 프로젝트 구조 이미지를 참고하여 프론트엔드 수정 경로를 특정해 주십시오.

**[수정 대상 백엔드 API]**
1. `GET /api/v1/boothmaps/events/{eventId}` : 부스 지도 조회
2. `PUT /api/v1/boothmaps/events/{eventId}/areas/bulk` : 부스 영역 일괄 저장
3. `POST /api/v1/boothmaps/events/{eventId}/image` : 행사 지도 이미지 업로드
4. `PUT /api/v1/boothmaps/events/{eventId}/snapshot` : 부스 매핑 임시 저장

# Task
**1. 보안 및 소유권 검증 추가 (Security - Backend)**
- `BoothMapController`의 위 4개 API에 `@PreAuthorize("hasRole('EVENT_ADMIN')")`를 추가하십시오. (`GET` 조회는 일반 유저도 봐야 한다면 권한 체크에서 제외하되, 목적에 맞게 판단해 주십시오.)
- `BoothMapService`의 모든 수정/업로드 메서드 도입부에 **"현재 요청을 보낸 사용자가 해당 eventId의 실제 소유자(주최자)인지"** 검증하는 로직(`validateEventOwnership` 등)을 추가하십시오.

**2. 새로고침 증발 현상 해결 (Read API Contract Update - Backend)**
- 현재 `GET` API는 확정된 `booth_map_areas`만 반환하고 있어, AI가 분석한 임시 박스(`mapping_snapshot`)가 프론트 화면에서 증발하는 문제가 있습니다.
- `BoothMapResDto`에 `String mappingSnapshot` 필드를 추가하고, `BoothMapService.getBoothMap()`에서 `eventMap` 엔티티가 가진 스냅샷 데이터를 DTO에 포함하여 반환하도록 수정하십시오.

**3. 벌크 저장 시 정합성 검증 로직 추가 (Validation - Backend)**
- `PUT /areas/bulk` 처리 시, 요청으로 들어온 `boothId`들이 **실제로 해당 `eventId`에 속한 부스가 맞는지** DB를 통해 검증하는 로직을 추가하십시오. (남의 행사 부스를 매핑하는 것 방지)
- `xRatio`, `yRatio`, `widthRatio`, `heightRatio` 값이 0.0 ~ 1.0 사이인지 검증하는 로직(또는 DTO 어노테이션)을 추가하십시오.

**4. 프론트엔드 연동 파일 탐색 및 수정 가이드 (Frontend Integration)**
- 백엔드 DTO에 추가된 `mappingSnapshot`을 화면에 복원하기 위해, `fe/freeline-super` 디렉토리 내에서 `GET /api/v1/boothmaps/events/{eventId}` API를 호출하고 지도 바운딩 박스 상태(State)를 관리하는 파일(컴포넌트 또는 훅)의 **정확한 상대 경로**를 찾아내십시오.
- 해당 프론트엔드 파일에서 DTO의 `mappingSnapshot` JSON 문자열을 파싱하여, 기존 임시 박스 상태 변수에 초기화/복원시키는 핵심 코드 스니펫(React/Next.js)을 작성해 주십시오.

# Output Requirements
- 수정이 필요한 백엔드 파일(`BoothMapController.java`, `BoothMapService.java`, `BoothMapResDto.java` 등)의 **완성된 전체 코드**를 제공해 주십시오. 기존에 잘 구현된 로직(AI 호출, 파일 업로드 등)은 절대 삭제하지 마십시오.
- 백엔드 코드를 제공할 때, 어느 부분이 수정/추가되었는지 주석(`// [NEW]`, `// [MODIFIED]`)으로 명확히 표시해 주십시오.
- [Task 4]에 대한 응답으로, 수정해야 할 **프론트엔드의 정확한 파일 경로**와 **적용해야 할 핵심 코드 스니펫**을 가이드 형태로 제공해 주십시오.
- 한국어로 작성된 간략한 변경점 요약 설명을 포함해 주십시오.

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙을 **반드시** 준수하여 코드를 작성하십시오. 특히 import 순서와 와일드카드(`*`) 사용 금지를 엄격히 지켜주십시오.
- `C:\SSAFY\Project\semester2_01\be\Freeline\Freeline.md`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\checkstyle\checkstyle.xml`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\codestyle\intellij-java-codestyle.xml`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\STYLE_SETUP.md`
