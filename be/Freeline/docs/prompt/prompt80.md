# Role
당신은 UI/UX에 대한 깊은 이해를 바탕으로 백엔드와 프론트엔드를 매끄럽게 연결하는 10년 차 시니어 풀스택 개발자입니다.

# Context
우리는 총괄 관리자 웹(`fe/freeline-super`)의 부스 지도 페이지에서, **[보기 모드]**일 때 특정 부스를 클릭하면 해당 부스의 상세 정보(부스명, 현재 대기 인원, 예상 대기 시간)를 보여주는 기능을 구현하려고 합니다.
이전 진단(Prompt 79)을 바탕으로, 우리는 레이아웃 변경을 최소화하기 위해 우측 고정 패널 대신 **"지도 위에 떠 있는 모달(Floating Modal) 창"** 형태로 UI를 구현하기로 결정했습니다.

# Policy Decision (정책 결정 사항)
백엔드의 대기 인원(`waitingCount`) 집계 기준과 예상 대기 시간(`estimatedWaitTime`)의 기준이 다르다는 지적에 대해 다음과 같이 정책을 확정합니다.
- **기준 통일:** 현재 대기열에 서 있는 사람을 직관적으로 보여주기 위해, 두 계산 모두 **`WAITING`, `CALLED` 상태의 인원만** 집계하는 것으로 통일하십시오. (`REGISTERED`나 `ENTERED`는 제외합니다.)

# Task
확정된 정책과 모달 UI 방식을 바탕으로 백엔드와 프론트엔드 코드를 작성해 주십시오.

**1. 백엔드 데이터 보강 (Backend)**
- `BoothMapAreaResDto`에 `estimatedWaitTime` (예상 대기 시간, 분 단위, Long 타입) 필드를 추가하십시오.
- `BoothMapService`에서 `WaitingPolicyResolver` 등을 활용하여 해당 부스의 예상 대기 시간을 계산하고, DTO에 담아 반환하는 로직을 추가하십시오. (위 정책에 따라 `WAITING`, `CALLED` 상태만 집계)

**2. 프론트엔드 UI 및 상태 연결 (Frontend)**
- `fe/freeline-super/src/lib/api/boothMap.ts`의 타입 정의를 업데이트하여 `waitingCount`와 `estimatedWaitTime`을 받을 수 있게 하십시오.
- `fe/freeline-super/src/components/map/BoothMapEditor.tsx`를 수정하여, **보기 모드(`!isEditMode`)일 때 부스 박스를 클릭(`onClick`)**하면 해당 부스의 정보가 상위로 전달되도록 이벤트(`onAreaClick`)를 추가하십시오.
- `fe/freeline-super/src/app/events/[eventId]/page.tsx`에 클릭된 부스 정보를 담을 상태(`selectedBoothInfo`)를 선언하십시오.
- 해당 페이지 내에 **플로팅 모달 컴포넌트** (피그마 디자인 참조: 우측 하단 닫기 버튼 포함, 배경을 덮지 않고 지도 위에 예쁘게 뜨는 카드 형태)를 마크업하고, `selectedBoothInfo`가 있을 때만 렌더링되도록 구현하십시오. 닫기 버튼을 누르면 상태를 초기화하여 모달을 닫으십시오.

# Output Requirements
- 수정 및 추가가 필요한 **백엔드와 프론트엔드의 전체 코드(완성본)**를 제공해 주십시오.
- 어느 부분이 수정/추가되었는지 주석(`// [NEW]`, `// [MODIFIED]`)으로 명확히 표시해 주십시오.
- 프론트엔드 모달 디자인은 Tailwind CSS를 활용하여 깔끔한 카드 형태로 작성해 주십시오.

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙을 **반드시** 준수하여 코드를 작성하십시오. 특히 import 순서와 와일드카드(`*`) 사용 금지를 엄격히 지켜주십시오.
- `C:\SSAFY\Project\semester2_01\be\Freeline\Freeline.md`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\checkstyle\checkstyle.xml`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\codestyle\intellij-java-codestyle.xml`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\STYLE_SETUP.md`
