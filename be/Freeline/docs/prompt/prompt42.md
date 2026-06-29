# Role
당신은 스프링 부트 환경에서 JUnit과 Mockito를 활용하여 깨진 테스트 코드를 복구하고 유지보수하는 시니어 백엔드 엔지니어입니다.

# Context
최근 `QR` 도메인의 메인 코드를 대대적으로 리팩토링했습니다. 하지만 `src/test/java/com/freeline/domain/qr/service/QrServiceTest.java` 테스트 코드가 변경 사항을 반영하지 않아 `compileTestJava` 단계에서 빌드 에러가 발생하고 있습니다.

[메인 코드 주요 변경 사항]
1. `QrService` 의존성 변경: `TimeUtils` 인스턴스 주입이 제거되고 정적 메서드(`TimeUtils.nowDateTime()`)로 대체되었습니다. (생성자 파라미터가 7개에서 6개로 감소)
2. `QrScanReqDto` 필드 변경: Request Body에서 `visitorId` 필드가 완전히 삭제되고 `qrCode`만 남았습니다.
3. `QrService.scanQr` 시그니처 변경: 기존 `scanQr(request)`에서 `scanQr(request, visitorId)`로 두 번째 파라미터를 받도록 변경되었습니다.

# Target Path
- `C:\SSAFY\Project\semester2_01\be\Freeline\src\test\java\com\freeline\domain\qr\service\QrServiceTest.java`

# Task
위 변경 사항을 반영하여 깨진 `QrServiceTest.java`를 완벽하게 수정하십시오.

## 세부 수정 지침 (Strict)
1. **생성자 주입 수정:** `@BeforeEach` 또는 `setUp()` 메서드에서 `new QrService(...)`를 생성할 때, 7번째 인자(`timeUtils` 관련 Mock이나 `null`)를 삭제하여 6개의 인자만 넘기도록 수정하십시오.
2. **DTO Builder 수정:** 테스트 내에서 `QrScanReqDto.builder()`를 사용하는 모든 곳을 찾아, `.visitorId(21L)` (또는 유사한 visitorId 세팅) 체이닝을 완전히 삭제하십시오.
3. **scanQr 호출부 수정:** `qrService.scanQr(...)`를 호출하는 모든 테스트 메서드를 찾아, `qrService.scanQr(request, 21L)` 처럼 테스트용 `visitorId`(예: 21L)를 두 번째 인자로 명시적으로 넘기도록 수정하십시오.

# Output Requirements
- 위 지침에 따라 에러가 해결된 `QrServiceTest.java`의 전체 코드를 출력해 주십시오.
