# Role
당신은 프로젝트의 아키텍처와 프론트엔드/백엔드 연동 상태를 꿰뚫어 보는 10년 차 시니어 풀스택 개발자입니다.

# Context
최근 우리는 `boothmap` 도메인의 백엔드 안정화 작업을 마쳤습니다. 이제 총괄 관리자 웹(`fe/freeline-super`)의 부스 지도 페이지에 새로운 사용자 경험(UX)을 추가하려 합니다.
목표 기능은 다음과 같습니다.
- 지도의 **[보기 모드]** 상태에서 특정 부스 영역(Box)을 클릭하면, 화면 우측에 해당 부스의 상세 정보 패널이 나타나야 합니다.
- 패널에 노출되어야 할 필수 정보는 **부스 이름, 현재 대기 인원 수, 예상 대기 시간** 3가지입니다.

본격적인 코드 작성에 앞서, 현재 백엔드 API와 프론트엔드 컴포넌트가 이 기능을 구현하기 위해 어느 정도 준비되어 있는지(As-Is) 파악하고자 합니다.

# Task
프로젝트 코드를 전수 조사하여, 현재 구현 상태를 진단하고 Gap Analysis 리포트를 작성해 주십시오.

**1. 백엔드 데이터 제공 상태 점검 (Backend)**
- `GET /api/v1/boothmaps/events/{eventId}` API의 응답 DTO(`BoothMapResDto`, `BoothMapAreaResDto` 등)를 확인하십시오.
- 현재 응답 데이터에 **'부스 이름(boothName)', '현재 대기 인원(waitingCount)'**이 올바르게 포함되어 있는지 확인하십시오.
- **'예상 대기 시간(estimatedWaitTime)'** 관련 필드가 응답 DTO에 존재하는지, 혹은 `BoothMapService`에서 이를 계산하여 내려줄 수 있는 로직이나 기반 데이터가 있는지 진단하십시오.

**2. 프론트엔드 UI 및 상태 관리 점검 (Frontend)**
- `fe/freeline-super/src/app/events/[eventId]/page.tsx` 및 관련 지도 컴포넌트 코드를 분석하십시오.
- 사용자가 '보기 모드'로 전환했을 때 지도를 숨기고 박스만 보여주는 로직이 구현되어 있는지 확인하십시오.
- 부스 영역(Box)에 `onClick` 이벤트 핸들러가 연결되어 있는지, 그리고 클릭된 부스 정보를 저장하는 상태(State, 예: `selectedBooth`)가 존재하는지 파악하십시오.
- 우측에 나타나야 할 **'부스 상세 정보 사이드 패널' UI 컴포넌트**가 이미 마크업되어 있는지, 아니면 아예 새로 퍼블리싱을 해야 하는 상태인지 확인하십시오.

# Output Requirements
- 진단 결과를 명확한 마크다운 문서 형태로 제공해 주십시오.
- **한 줄 결론:** 현재 목표 기능의 프론트/백엔드 종합 준비도(%)를 수치로 제시해 주십시오.
- **Backend As-Is:** 구현된 부분과 누락된 부분(특히 예상 대기 시간)을 명시하십시오.
- **Frontend As-Is:** 상태 관리(State)와 UI 컴포넌트 구현 여부를 명시하십시오.
- **Next Action Items:** 이 기능을 완성하기 위해 프론트엔드와 백엔드에서 각각 구체적으로 어떤 파일에 어떤 코드를 추가해야 하는지 '작업 목록'을 도출해 주십시오. (코드를 직접 짜지 말고 작업 지시서 형태로 작성할 것)

# 작업 경로
- 백엔드: `be/Freeline/src/main/java/com/freeline/domain/boothmap/...`
  C:\SSAFY\Project\semester2_01\be

- 프론트엔드: `fe/freeline-super/src/app/events/[eventId]/...` 및 관련 컴포넌트 폴더
  C:\SSAFY\Project\semester2_01\fe

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙을 **반드시** 준수하여 코드를 작성하십시오. 특히 import 순서와 와일드카드(`*`) 사용 금지를 엄격히 지켜주십시오.
- `C:\SSAFY\Project\semester2_01\be\Freeline\Freeline.md`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\checkstyle\checkstyle.xml`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\codestyle\intellij-java-codestyle.xml`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\STYLE_SETUP.md`
