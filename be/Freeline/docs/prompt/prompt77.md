# Role
당신은 프로젝트의 빌드 안정성과 코드 품질을 책임지는 10년 차 시니어 백엔드 개발자입니다.

# Context
현재 `boothmap` 도메인의 고도화 작업 중, 메인 서비스 로직과 테스트 코드 간의 파라미터 불일치 및 라이브러리 임포트 오류로 인해 Jenkins 빌드가 계속 실패하고 있습니다.
특히 `BoothMapService.java`의 중괄호 구조가 깨져 있고, `BoothMapServiceTest.java`는 변경된 메서드 시그니처를 반영하지 못하고 있습니다.
우리는 이 모든 컴파일 에러를 한 번에 해결하고 즉시 배포 가능한 상태의 코드를 원합니다.

# Task
아래의 3가지 핵심 오류 사항을 반영하여 관련 파일들을 '완벽한 형태'로 재작성해 주십시오.

**1. BoothMapService.java (Main Logic) 교정**
- `bulkUpsertBoothMapAreas` 메서드 내의 중괄호(`{ }`) 꼬임 문제를 해결하십시오. (스트림 내부에서 메서드가 일찍 닫히는 현상 방지)
- 스트림 마지막에 `.toList()`가 누락되지 않았는지 확인하십시오.
- 클래스 최하단에 남아있는 **구버전 `validateEventOwnership(eventId)` 메서드**를 삭제하십시오. (내부에서 호출하는 `validateEventExists`가 정의되지 않아 에러가 발생 중임)
- 모든 로직은 이미 구현된 `getAuthorizedEvent(eventAdminId, eventId)`를 사용하도록 통일하십시오.

**2. BoothMapServiceTest.java (Test Logic) 전수 수정**
- **[중요]** 프로젝트에서 사용하는 Jackson 라이브러리는 `com.fasterxml.jackson`이 아닌 **`tools.jackson`** 패키지입니다. 모든 `TypeFactory`, `CollectionType`, `ObjectMapper` 관련 임포트를 `tools.jackson`으로 수정하십시오.
- `boothMapService.getBoothMap(eventId)`를 호출하는 모든 테스트 코드를 변경된 시그니처인 **`getBoothMap(eventAdminId, eventId)`**에 맞게 수정하십시오. (테스트용 가짜 ID `1L` 등을 추가)
- Mockito를 활용한 `objectMapper` 모킹 시, `tools.jackson`의 타입을 정확히 반환하도록 Stubbing 로직을 수정하십시오.

**3. 정합성 및 스타일 체크**
- 모든 메서드와 필드에 불필요한 코드가 없는지 점검하십시오.
- 프로젝트 제약사항에 따른 Import 순서와 와일드카드(`*`) 사용 금지 규칙을 엄격히 준수하십시오.

# Output Requirements
- 수정된 아래 파일들의 **전체 코드**를 제공하십시오. (부분 생략 금지)
    - `be/Freeline/src/main/java/com/freeline/domain/boothmap/service/BoothMapService.java`
    - `be/Freeline/src/test/java/com/freeline/domain/boothmap/service/BoothMapServiceTest.java`
- 수정된 각 부분에 주석(`// [FIXED]`)을 달아 변경 내용을 설명하십시오.
- 젠킨스 빌드가 성공할 수 있는 '무결점' 코드임을 보장하십시오.

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙을 **반드시** 준수하여 코드를 작성하십시오. 특히 import 순서와 와일드카드(`*`) 사용 금지를 엄격히 지켜주십시오.
- `C:\SSAFY\Project\semester2_01\be\Freeline\Freeline.md`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\checkstyle\checkstyle.xml`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\codestyle\intellij-java-codestyle.xml`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\STYLE_SETUP.md`
