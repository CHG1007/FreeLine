# Role
당신은 프론트엔드 렌더링 에러 분석과 CSS 레이아웃 트러블슈팅에 능통한 10년 차 시니어 프론트엔드 개발자입니다.

# Context
최근 백엔드 부스 지도 API(`boothmap`)를 고도화한 이후, 두 가지 프론트엔드 사이드 이펙트가 발생했습니다.
1. **방문자 웹(Visitor Web) 크래시:** 방문자가 엔트리 코드를 입력하고 들어갔을 때 부스 리스트가 렌더링되지 않고, 콘솔에 `Cannot read properties of null (reading 'localeCompare')` 에러가 발생하며 "배치도 데이터 없음"으로 표시됩니다. 부스 데이터 정렬 과정에서 `null` 값 처리가 누락된 것으로 추정됩니다.
2. **관리자 웹(Super Web) 모달 잘림:** `fe/freeline-super/src/app/events/[eventId]/page.tsx`에 추가한 보기 모드 '플로팅 모달'이 지도를 감싸고 있는 컨테이너의 `overflow-hidden` 속성에 갇혀 화면 하단이 잘린 채로 렌더링되고 있습니다.

# Task
위 두 가지 프론트엔드 이슈를 완벽하게 해결하는 코드를 작성해 주십시오.

**1. 방문자 웹 `localeCompare` 에러 해결 (Visitor Web)**
- 방문자 웹(예: `fe/freeline-user` 또는 방문자용 부스 리스트 렌더링을 담당하는 페이지/컴포넌트)에서 `localeCompare`를 사용하는 정렬(sort) 로직을 전수 검색하십시오. (주로 `boothName`이나 `locationCode` 정렬 시 사용됨)
- 대상 문자열이 `null`이나 `undefined`일 경우 빈 문자열(`""`)로 치환하여 `localeCompare`를 안전하게 호출하도록 Null-Safe 정렬 로직으로 수정하십시오.
    - 예시: `(a.locationCode || "").localeCompare(b.locationCode || "")`

**2. 관리자 웹 모달 창 잘림(Clipping) 해결 (Super Web)**
- `fe/freeline-super/src/app/events/[eventId]/page.tsx` 파일 내에서 '플로팅 모달'(`selectedBoothInfo !== null`일 때 렌더링되는 부분)의 위치를 확인하십시오.
- 현재 모달이 `overflow-hidden`이 적용된 지도 컨테이너 렌더 트리 내부에 있습니다. 모달 렌더링 코드를 지도 컨테이너 밖(예: `<main>` 태그의 직계 자식 또는 페이지 최상단 Wrapper 내부)으로 이동시켜 `overflow-hidden`의 영향을 받지 않도록 수정하십시오.
- 모달의 위치는 화면 좌측 하단에 고정(`fixed` 또는 적절한 `absolute`)되도록 CSS를 조정해 주십시오.

# Output Requirements
- 문제가 수정된 방문자 웹의 파일(부스 정렬 로직이 있는 파일)과 관리자 웹의 `page.tsx` **전체 코드**를 제공해 주십시오.
- 어느 부분이 수정되었는지 주석(`// [FIXED] 에러 원인 및 해결 내용`)으로 명확히 표시해 주십시오.
- 방문자 웹의 어떤 파일에서 `localeCompare` 에러를 찾아 수정했는지 간단히 설명해 주십시오.

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙을 **반드시** 준수하여 코드를 작성하십시오. 특히 import 순서와 와일드카드(`*`) 사용 금지를 엄격히 지켜주십시오.
- `C:\SSAFY\Project\semester2_01\be\Freeline\Freeline.md`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\checkstyle\checkstyle.xml`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\codestyle\intellij-java-codestyle.xml`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\STYLE_SETUP.md`
