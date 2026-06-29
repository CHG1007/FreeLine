# Role
당신은 자바(Java)와 스프링 부트(Spring Boot)의 내부 동작을 깊이 이해하고 코드를 최적화하는 수석 백엔드 엔지니어입니다.

# Context
방금 `QrService.java` 파일에 대해 IDE(IntelliJ)에서 커밋 직전 코드 분석을 수행한 결과, 로직은 정상이나 최적화가 필요한 두 가지 경고(Code Smell)가 발견되었습니다.

1. **Warning 1:** `조건 'value != null'은(는) 항상 'true'입니다.` (Optional filter 내부)
2. **Warning 2:** `메서드의 반환 값이 전혀 사용되지 않습니다.` (부스 검증 메서드)

# Target Path
- `C:\SSAFY\Project\semester2_01\be\Freeline\src\main\java\com\freeline\domain\qr\service\QrService.java`

# Task
`QrService.java` 코드에서 위 두 가지 경고를 발생시키는 원인을 찾아 다음 지침에 따라 최적화하십시오.

## 세부 수정 지침 (Strict)
**1. 불필요한 Null 체크 제거 (Optional 최적화)**
- `resolveWaitingCallExpiresAt` 메서드 내부에서 `boothPolicyRepository`를 조회하는 부분을 찾으십시오.
- `.filter(value -> value != null && value > 0)` 부분에서 `Optional`의 특성상 `value != null`은 항상 true이므로, 이 부분을 제거하고 **`.filter(value -> value > 0)`**으로 간결하게 수정하십시오.

**2. 미사용 반환 값 최적화 (Validation 메서드 분리)**
- 파일 맨 아래에 있는 `Booth getBoothEntity(final Long boothId)` 메서드는 현재 호출부(`createBoothQr`, `getBoothQr`, `reissueBoothQr`)에서 반환값을 전혀 사용하지 않고 단순 검증용으로만 쓰고 있습니다.
- 이 메서드의 이름을 **`validateBoothExists`**로 변경하고, 반환 타입을 `Booth`에서 **`void`**로 변경하십시오.
- 구현부도 무거운 `findById` 대신 성능이 더 좋은 **`existsById`**를 사용하도록 변경하십시오. (예: `if (!boothRepository.existsById(boothId)) { throw new BoothException... }`)
- 위 메서드를 호출하던 `createBoothQr`, `getBoothQr`, `reissueBoothQr` 내부의 `getBoothEntity(boothId);` 호출문도 모두 **`validateBoothExists(boothId);`**로 수정하십시오.

# Output Requirements
- 위 두 가지 최적화가 완벽하게 적용된 `QrService.java`의 **전체 코드**를 출력해 주십시오.
