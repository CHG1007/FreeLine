# Role
당신은 프로젝트의 빌드 안정성과 테스트 커버리지를 최종 승인하는 10년 차 시니어 백엔드 개발자입니다.

# Context
방금 전 `boothmap` 도메인의 서비스와 테스트 코드를 메인 브랜치와 병합(Merge)했습니다.
병합 과정에서 메인 로직의 메서드 시그니처가 변경(파라미터 추가 등)되었으나, 테스트 코드가 이를 제대로 따라가지 못해 컴파일 에러가 발생할 가능성이 높습니다.
로컬 워크트리(`be/Freeline`)의 소스가 메인 로직과 테스트 코드 간에 완벽하게 연동되며, 단 하나의 컴파일 에러도 없는 '배포 가능 상태'인지 최종 점검이 필요합니다.

# Task
아래 두 파일의 모든 '연동 지점'을 전수 조사하여 **컴파일 에러가 전혀 없는 무결점 코드**를 도출해 주십시오.

**1. BoothMapService.java (Main Logic 최종 점검)**
- [중괄호/구조] 메서드 중간에 닫는 중괄호(`}`)가 잘못 들어가 클래스가 일찍 종료되거나 메서드가 끊기지 않았는지 전수 조사하십시오.
- [스트림] 모든 스트림(`stream()`) 연산의 끝에 `.toList()`가 올바르게 붙어 실질적인 리스트로 반환되는지 확인하십시오.
- [권한 검증] `getAuthorizedEvent(eventAdminId, eventId)`를 통한 최신 소유권 검증 로직이 모든 API(`get`, `bulk`, `upload`, `snapshot`)에 빠짐없이 적용되었는지 확인하십시오.
- [잔여 코드] 클래스 내에 더 이상 `validateEventExists` 혹은 구버전 `validateEventOwnership(eventId)` 같은 유령 메서드가 남아있지 않아야 합니다.

**2. BoothMapServiceTest.java (Test-Service 연동 무결성 점검)**
- [시그니처 동기화] `boothMapService.getBoothMap(EVENT_ADMIN_ID, EVENT_ID)`와 같이, 서비스에서 변경된 모든 메서드 호출부가 테스트 코드에서도 **정확히 동일한 개수와 타입의 파라미터**를 전달하고 있는지 전수 대조하십시오.
- [라이브러리 경로] 프로젝트 표준인 **`tools.jackson`** 패키지를 사용하십시오. `com.fasterxml.jackson` 임포트는 절대 허용하지 않습니다.
- [모킹 정합성] `objectMapper.getTypeFactory()`나 `readValue()`를 모킹할 때, `tools.jackson`의 타입을 정확히 반환하도록 Stubbing(`when().thenReturn()`)을 수정하여 타입 불일치 에러를 원천 차단하십시오.
- [연동 에러] 테스트 코드 내에서 서비스의 Private 메서드를 잘못 참조하거나, 삭제된 필드를 참조하는 등의 연동 오류가 없는지 확인하십시오.

# Output Requirements
- 점검이 완료된 아래 두 파일의 **전체 코드**를 제공해 주십시오. (부분 수정 금지)
    - `be/Freeline/src/main/java/com/freeline/domain/boothmap/service/BoothMapService.java`
    - `be/Freeline/src/test/java/com/freeline/domain/boothmap/service/BoothMapServiceTest.java`
- 수정/보완된 연동 포인트가 있다면 주석(`// [LINKAGE_FIXED]`)으로 표시해 주십시오.
- 한국어로 작성된 최종 변경 사항 요약(특히 테스트 코드 수정 내역 중심)을 포함해 주십시오.

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙을 **반드시** 준수하여 코드를 작성하십시오. 특히 import 순서와 와일드카드(`*`) 사용 금지를 엄격히 지켜주십시오.
- `C:\SSAFY\Project\semester2_01\be\Freeline\Freeline.md`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\checkstyle\checkstyle.xml`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\codestyle\intellij-java-codestyle.xml`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\STYLE_SETUP.md`
