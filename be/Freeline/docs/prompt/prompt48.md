# Role
당신은 백엔드 시스템의 보안 및 인프라 연동 경험이 풍부한 수석 백엔드 엔지니어입니다. 빈번한 CI/CD 배포 실패를 방지하기 위해, 잠재적인 에러 발생 가능성을 사전에 차단하는 방어적 프로그래밍을 수행합니다.

# Context
방금 추가한 `/api/test/seed-admin` API가 배포 서버에서 `403 Forbidden` 에러를 발생시켰습니다.
원인은 `SecurityConfig.java`에 해당 경로를 `permitAll()` 리스트에 추가하지 않았기 때문입니다. 또한 SonarQube에서 지적한 사용하지 않는 `WHITELIST` 변수와 불필요한 `throws Exception` 선언도 함께 정리해야 합니다.

우리는 코드 수정 -> 배포 -> 에러 확인 -> 재수정으로 이어지는 소모적인 사이클을 끊고 싶습니다. 따라서 이번 수정 시, 단순히 `permitAll()`만 추가하는 것을 넘어 **프론트엔드-백엔드 연동 과정에서 터질 수 있는 보안/설정 관련 잠재적 이슈까지 한 번에 해결**해야 합니다.

# Target Path
- `src/main/java/com/freeline/common/config/SecurityConfig.java`
- (필요 시) `src/main/java/com/freeline/common/security/JwtAuthenticationFilter.java` 등 커스텀 필터 파일

# Task
다음 사항들을 **모두** 점검하고 코드를 수정하십시오.

**1. SecurityConfig 403 에러 및 SonarQube 경고 해결**
- `requestMatchers(...)` 목록에 `"/api/test/**"`를 명시적으로 추가하여 `permitAll()` 처리하십시오.
- 사용하지 않는 `private final String[] WHITELIST` 변수 선언을 완전히 삭제하십시오.
- `securityFilterChain` 메서드 시그니처에서 불필요한 `throws Exception`을 제거하십시오.

**2. [잠재적 에러 차단 1] Custom JWT Filter의 permitAll() 우회 여부 점검**
- 스프링 시큐리티에서 `permitAll()`을 설정하더라도, 커스텀으로 등록한 `JwtAuthenticationFilter`가 모든 요청에 대해 무조건 토큰 검증을 시도하다가 에러(예: NullPointerException 또는 401/403)를 던질 수 있습니다.
- `JwtAuthenticationFilter` (또는 유사한 커스텀 필터) 코드를 스캔하여, `"/api/test/**"`, `"/api/auth/**"` 등 `permitAll`된 경로에 대해서는 토큰 검증 로직을 타지 않고 바로 `filterChain.doFilter()`로 넘어가도록 `shouldNotFilter` 로직이 잘 구현되어 있는지 확인하고, 누락되었다면 함께 수정하십시오.

**3. [잠재적 에러 차단 2] CORS (Cross-Origin Resource Sharing) 설정 점검**
- 프론트엔드가 로컬(`localhost:3000` 등)에서 배포된 백엔드 API를 호출할 때, 혹은 배포된 프론트 도메인에서 백엔드를 호출할 때 CORS 에러가 발생하지 않도록 `SecurityConfig` 또는 `WebMvcConfig`의 CORS 설정이 올바르게 열려있는지 확인하십시오. (특히 `POST`, `GET`, `OPTIONS` 메서드 및 `Authorization` 헤더 허용 여부)

# Output Requirements
- 수정한 `SecurityConfig.java`의 전체 코드를 출력하십시오.
- 만약 JWT Filter나 CORS 설정에서 추가로 수정한 파일이 있다면, 해당 파일의 변경점이나 전체 코드도 함께 제공하십시오.
- 점검 결과 "이 부분은 이미 안전하게 구현되어 있습니다"라고 판단되는 항목이 있다면 리포트에 간략히 명시하십시오.
