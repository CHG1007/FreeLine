# Role
당신은 UI/UX 디테일에 집착하며 픽셀 퍼펙트(Pixel-perfect)를 지향하는 10년 차 시니어 프론트엔드 개발자입니다.

# Context
현재 총괄 관리자 웹(`fe/freeline-super`)의 행사 지도 페이지(`BoothMapEditor.tsx`)에서 렌더링되는 부스 박스(Box) UI를 개선하려고 합니다.
현재 렌더링된 화면을 보면, 파란색 부스 영역 안에서 '위치 코드(locationCode)'와 '부스명(boothName)'이 적힌 하얀색 정보 컨테이너가 박스의 상단(Top) 쪽에 치우쳐서 렌더링되고 있습니다.
이를 부스 박스의 **정중앙(수직/수평 모두 중앙)**에 위치하도록 수정하여 UI 가독성과 완성도를 높이고자 합니다.

# Task
`BoothMapEditor.tsx` 파일 내의 `<Rnd>` 컴포넌트 렌더링 부분을 수정하여 텍스트 컨테이너를 완벽하게 중앙 정렬해 주십시오.

**1. 텍스트 컨테이너 중앙 정렬 (Center Alignment)**
- `fe/freeline-super/src/components/map/BoothMapEditor.tsx` 파일에서 `areas.map((area) => <Rnd ...>)` 내부의 부스 정보 표시 마크업을 찾으십시오.
- 하얀색 배경(`bg-white/90`)을 가진 텍스트 컨테이너가 `<Rnd>` 박스의 정중앙에 위치하도록 Tailwind CSS 클래스를 조정하십시오. (예: 부모 요소에 `flex items-center justify-center`가 제대로 적용되어 있는지 확인하고, 자식 요소의 마진이나 절대 위치(absolute/top 등)가 레이아웃을 해치고 있다면 수정하십시오.)

**2. 텍스트 넘침 방지 (Overflow Handling)**
- 부스 박스 크기가 작을 경우 텍스트 컨테이너가 박스 바깥으로 튀어나가지 않도록, 최대 너비와 높이(`max-w-full`, `max-h-full`, `p-1` 등) 및 텍스트 줄임표(`truncate` 또는 `line-clamp`) 처리가 깔끔하게 유지되도록 다듬어 주십시오.

# Output Requirements
- 수정된 `fe/freeline-super/src/components/map/BoothMapEditor.tsx` 파일의 **전체 코드**를 제공해 주십시오. (부분 수정 금지)
- 코드가 변경된 UI 렌더링 부분에 `// [MODIFIED] 부스 정보 정중앙 배치 및 스타일 개선` 주석을 추가해 주십시오.

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙을 **반드시** 준수하여 코드를 작성하십시오. 특히 import 순서와 와일드카드(`*`) 사용 금지를 엄격히 지켜주십시오.
- `C:\SSAFY\Project\semester2_01\be\Freeline\Freeline.md`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\checkstyle\checkstyle.xml`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\codestyle\intellij-java-codestyle.xml`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\STYLE_SETUP.md`
-
