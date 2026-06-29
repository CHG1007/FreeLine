# [보안 구현 현황 보고서]

## 1. 종합 완성도 점수

**58%**

현재 프로젝트는 Spring Security + JWT의 기본 골격은 이미 들어와 있습니다. 하지만 "토큰 발급이 된다"는 수준과 "도메인 전체가 일관된 인증/인가 체계로 통합되었다"는 수준 사이에는 아직 큰 간극이 있습니다. 특히 `UserDetails` 기반 표준 인증 모델 부재, 역할 기반 인가 정책 부재, 다수 도메인 API의 수동 헤더 인증 의존 때문에 100%에 가까운 통합 보안 상태로 보기는 어렵습니다.

## 2. 부문별 상세 현황

### 2-1. 인프라 및 환경 설정

**판정: 일부 구현됨**

- `build.gradle`에는 `spring-boot-starter-security`와 `jjwt` 관련 의존성이 포함되어 있습니다.  
  근거: `be/Freeline/build.gradle` 33, 40, 42, 44, 45행
- 다만 `spring-boot-starter-security`와 `spring-boot-starter-validation`이 중복 선언되어 있어 설정 정리가 덜 된 상태입니다. 동작을 즉시 깨는 문제는 아니지만, 유지보수성 측면에서는 불완전합니다.  
  근거: `be/Freeline/build.gradle` 30, 33, 40, 48행
- `SecurityConfig`에서 `SecurityFilterChain`이 정의되어 있고, 세션 정책도 `SessionCreationPolicy.STATELESS`로 설정되어 있어 JWT 기반 무상태 인증 구조는 맞게 잡혀 있습니다.  
  근거: `be/Freeline/src/main/java/com/freeline/common/config/SecurityConfig.java` 37~75행
- 로그인, 회원가입, 이메일 인증, 토큰 재발급, 부스 로그인, PIN 입장, Swagger 경로는 `permitAll()`로 열어두고 나머지는 `authenticated()`로 막고 있어 최소한의 진입 정책은 구성되어 있습니다.  
  근거: `SecurityConfig.java` 51~66행
- 그러나 인가 정책은 "인증만 되면 통과" 수준입니다. `hasRole`, `@PreAuthorize`, `@Secured` 같은 역할 기반 제어 흔적이 코드베이스에 없어서, 역할별 접근 제한이 정교하게 설계되었다고 보기 어렵습니다.
- `WHITELIST` 상수가 선언되어 있지만 실제 체인 구성에는 사용되지 않고 있습니다. 즉, 설정 의도와 실제 적용이 분리되어 있습니다.  
  근거: `SecurityConfig.java` 25~33행

### 2-2. JWT 핵심 로직

**판정: 일부 구현됨**

- `JwtProvider`는 액세스 토큰 생성, 리프레시 토큰 생성, 토큰 검증, 클레임 파싱 기능을 모두 제공합니다.  
  근거: `be/Freeline/src/main/java/com/freeline/common/security/JwtProvider.java` 24~86행
- 액세스 토큰에는 `subject=id`, `claim(role)`이 들어가며, 리프레시 토큰은 `subject=id` 기반으로 생성됩니다.  
  근거: `JwtProvider.java` 33~48행, 66~77행
- `JwtAuthenticationFilter`는 모든 요청에서 `Authorization: Bearer ...` 헤더를 읽고, 토큰 검증 후 `SecurityContextHolder`에 `UsernamePasswordAuthenticationToken`을 저장합니다.  
  근거: `be/Freeline/src/main/java/com/freeline/common/security/JwtAuthenticationFilter.java` 33~80행
- 로그아웃 블랙리스트를 Redis로 확인하는 로직까지 들어가 있어, 최소 수준의 토큰 폐기 처리도 구현돼 있습니다.  
  근거: `JwtAuthenticationFilter.java` 42~50행, `be/Freeline/src/main/java/com/freeline/domain/auth/service/AuthService.java` 288~303행
- 하지만 만료/위조 토큰 처리 방식은 미흡합니다. `validateToken()`은 예외를 삼키고 `false`만 반환하므로 필터 단계에서 구체적인 실패 응답을 만들지 않습니다. 그 결과, 실패 원인이 클라이언트에 명확히 전달되지 않습니다.  
  근거: `JwtProvider.java` 51~63행
- 더 큰 문제는 `refresh()`와 `logout()`에서 `jwtProvider.getClaims()`를 직접 호출한다는 점입니다. 만료된 토큰이면 `JwtException` 계열이 발생할 수 있는데, 이를 `AuthException(ErrorCode.INVALID_TOKEN)`으로 변환하지 않기 때문에 전역 핸들러의 일반 `Exception` 분기로 빠져 500 오류가 날 가능성이 있습니다.  
  근거: `AuthService.java` 201~224행, 288~303행, `be/Freeline/src/main/java/com/freeline/common/error/exception/handler/GlobalExceptionHandler.java` 33~50행
- `AuthController.logout()`은 `Authorization` 헤더 존재 여부나 `Bearer ` 접두사 유효성을 확인하지 않고 바로 `substring(7)`을 호출합니다. 헤더가 비정상이면 런타임 예외가 발생할 수 있습니다.  
  근거: `be/Freeline/src/main/java/com/freeline/domain/auth/controller/AuthController.java` 167~176행
- 기본 인증 진입 실패(`401`)와 권한 거부(`403`)를 JSON 응답으로 일관되게 내려줄 `AuthenticationEntryPoint`, `AccessDeniedHandler` 커스텀 설정은 보이지 않습니다.

### 2-3. 인증 데이터 매핑

**판정: 일부 구현됨**

- 토큰 내부에는 사용자 식별값과 역할 정보가 포함됩니다. 역할 종류도 `EVENT_ORGANIZER`, `BOOTH_MANAGER`, `PERSONAL_USER`로 분리돼 있습니다.  
  근거: `JwtProvider.java` 38~47행, `be/Freeline/src/main/java/com/freeline/domain/auth/entity/Role.java`
- 실제 로그인 서비스도 Organizer, BoothManager, PinUser 각각에 대해 다른 역할을 넣어 토큰을 발급합니다.  
  근거: `AuthService.java` 178~181행, 330~333행, 350~353행
- 그러나 Spring Security 표준 사용자 모델인 `UserDetails`, `UserDetailsService` 구현체는 코드베이스에서 확인되지 않았습니다. 즉, DB 사용자 엔티티와 시큐리티 컨텍스트가 정식 어댑터 계층으로 연결된 구조는 아닙니다.
- 현재 인증 객체의 principal은 사용자 도메인 객체가 아니라 단순 문자열 ID입니다. `Authentication.getName()`으로 ID를 꺼내 쓰는 형태이므로, 사용자 상태값, 계정 잠금, 권한 변경 반영, 사용자 유형별 상세 정보 제공에 취약합니다.  
  근거: `JwtAuthenticationFilter.java` 60~66행, `AuthController.java` 111~157행
- 역할 정보는 토큰에 들어가지만, 그 역할을 실제 인가 정책으로 적극 활용하는 코드가 없습니다. 즉 "클레임 저장"은 되어 있으나 "권한 집행"은 거의 되지 않습니다.

### 2-4. 도메인 API 연동 상태

**판정: 일부 구현됨**

- `AuthController`의 내 정보 조회/수정/비밀번호 변경/회원 탈퇴 API는 `Authentication`을 직접 받아 인증 객체를 활용하고 있습니다. 이 부분은 시큐리티 컨텍스트 연동이 되어 있습니다.  
  근거: `AuthController.java` 109~157행
- 반면 `WaitingController`는 거의 모든 API에서 `X-Visitor-Id`, `X-Booth-Id`를 직접 `@RequestHeader`로 받고 있습니다. 이는 JWT 통합 인증 관점에서는 임시 방편에 가깝고, 클라이언트가 임의 헤더를 조작할 여지가 있습니다.  
  근거: `be/Freeline/src/main/java/com/freeline/domain/waiting/controller/WaitingController.java` 39~130행
- `EventController` 역시 `X-Event-Admin-Id` 헤더로 사용자 식별값을 받고 있어, JWT principal 기반의 일관된 접근제어 체계가 아닙니다.  
  근거: `be/Freeline/src/main/java/com/freeline/domain/event/controller/EventController.java` 48~120행
- `BoothController`는 인증 객체를 아예 받지 않고, 경로 변수만으로 주요 작업을 수행합니다. 최소한 현재 컨트롤러 레벨에서는 "누가 이 부스를 조작하는가"가 드러나지 않습니다.  
  근거: `be/Freeline/src/main/java/com/freeline/domain/booth/controller/BoothController.java` 45~108행
- 정리하면, 인증 레이어는 존재하지만 도메인 레이어 전체에 균일하게 흡수되지는 않았습니다. 현재 상태는 `AuthController`만 비교적 시큐리티 표준 방식에 가깝고, 나머지 핵심 도메인은 여전히 수동 식별 방식에 많이 의존합니다.

## 3. 탐지된 코드 위치

- 의존성 및 보안 라이브러리 선언  
  `be/Freeline/build.gradle`
- 시큐리티 필터 체인, `STATELESS`, 공개 경로 설정  
  `be/Freeline/src/main/java/com/freeline/common/config/SecurityConfig.java`
- 비밀번호 인코더 설정  
  `be/Freeline/src/main/java/com/freeline/common/config/PasswordEncoderConfig.java`
- JWT 발급/검증/클레임 파싱  
  `be/Freeline/src/main/java/com/freeline/common/security/JwtProvider.java`
- Bearer 토큰 파싱 및 `SecurityContextHolder` 주입  
  `be/Freeline/src/main/java/com/freeline/common/security/JwtAuthenticationFilter.java`
- 로그인, 리프레시, 로그아웃, 역할별 토큰 발급  
  `be/Freeline/src/main/java/com/freeline/domain/auth/service/AuthService.java`
- 인증 객체 활용 API  
  `be/Freeline/src/main/java/com/freeline/domain/auth/controller/AuthController.java`
- 수동 헤더 인증 사용 API  
  `be/Freeline/src/main/java/com/freeline/domain/waiting/controller/WaitingController.java`
- 수동 헤더 인증 사용 API  
  `be/Freeline/src/main/java/com/freeline/domain/event/controller/EventController.java`
- 인증 객체 미활용 상태의 부스 API  
  `be/Freeline/src/main/java/com/freeline/domain/booth/controller/BoothController.java`
- 역할 정의  
  `be/Freeline/src/main/java/com/freeline/domain/auth/entity/Role.java`
- 예외 공통 처리  
  `be/Freeline/src/main/java/com/freeline/common/error/exception/handler/GlobalExceptionHandler.java`
- 메일 설정 및 환경 변수 의존  
  `be/Freeline/src/main/java/com/freeline/common/config/MailConfig.java`
- 로컬 프로필의 JWT/메일 설정  
  `be/Freeline/src/main/resources/application-local.yml`

## 4. 실행 결과

감사 과정에서 실제 실행 검증을 위해 아래 명령을 수행했습니다.

```bash
./gradlew test
```

실행 결과:

- 총 68개 테스트 중 1개 실패
- 실패 테스트: `FreelineApplicationTests.contextLoads()`
- 직접 원인: `MailConfig` 빈 생성 시 `MAIL_USERNAME` 플레이스홀더를 해석하지 못해 애플리케이션 컨텍스트 로딩 실패
- 관련 근거:
  `be/Freeline/build/test-results/test/TEST-com.freeline.FreelineApplicationTests.xml`
  `be/Freeline/src/main/java/com/freeline/common/config/MailConfig.java` 14~24행
  `be/Freeline/src/main/resources/application-local.yml`의 `spring.mail.username: ${MAIL_USERNAME}`

이 실패는 JWT 보안 로직 자체의 결함이라기보다 테스트 환경 구성 누락에 가깝습니다. 다만, 보안 감사를 수행하는 입장에서는 "현재 저장소 상태만으로 전체 테스트를 안정적으로 재현할 수 없다"는 뜻이므로 운영 신뢰도 점수에는 소폭 감점 요소입니다.

## 5. 잔여 과제 리스트

1. `UserDetails` / `UserDetailsService` / 커스텀 principal을 도입해 DB 사용자와 시큐리티 컨텍스트를 표준 방식으로 연결해야 합니다.
2. `WaitingController`, `EventController`, `BoothController`의 수동 `@RequestHeader` 식별값을 제거하고, `Authentication` 또는 `@AuthenticationPrincipal` 기반으로 전환해야 합니다.
3. 역할별 인가 정책을 실제로 집행해야 합니다. `hasRole`, `@PreAuthorize`, 또는 서비스 계층 권한 검증을 추가해야 합니다.
4. `refresh()`와 `logout()`에서 발생하는 JWT 예외를 `AuthException(ErrorCode.INVALID_TOKEN)` 등으로 변환해 401 계열 응답으로 통일해야 합니다.
5. `JwtAuthenticationFilter`에 만료/위조/블랙리스트 토큰에 대한 일관된 JSON 에러 응답 전략을 추가해야 합니다.
6. `AuthenticationEntryPoint`와 `AccessDeniedHandler`를 커스텀해 인증 실패와 권한 부족 응답을 현재 공통 응답 포맷과 맞춰야 합니다.
7. `AuthController.logout()`의 헤더 파싱을 방어적으로 수정해야 합니다.
8. 리프레시 토큰에도 사용자 유형/토큰 타입 등의 최소 클레임을 부여하거나, 별도 토큰 타입 검증을 넣어 오용 가능성을 줄여야 합니다.
9. 보안 통합 테스트를 추가해야 합니다. 예: 인증 없이 접근 시 401, 잘못된 역할 접근 시 403, 만료 토큰 처리, 블랙리스트 토큰 거부, 도메인별 principal 매핑 검증.
10. 테스트 프로필에서 `MAIL_USERNAME`, `MAIL_PASSWORD` 같은 필수 환경 변수를 기본값 또는 목 설정으로 제공해 `contextLoads()`가 항상 통과하도록 정리해야 합니다.
11. `build.gradle`의 중복 의존성 선언을 제거해 설정 명확성을 높여야 합니다.
12. 사용하지 않는 `WHITELIST` 상수는 실제 매처에 연결하거나 제거해야 합니다.

## 6. 아키텍트 총평

현재 보안 구조는 "JWT 기반 인증의 뼈대는 이미 갖췄지만, 도메인 전체가 그 체계 위에서 일관되게 움직이도록 마감되지는 않은 상태"로 평가됩니다.

좋은 점은 분명합니다. 무상태 세션 정책, JWT 필터, Redis 기반 블랙리스트, 역할 클레임, 비밀번호 인코더, 인증 관련 전용 서비스까지 이미 존재하므로 보안 레이어를 처음부터 다시 만들 필요는 없습니다. 즉, 기반 공사는 되어 있습니다.

문제는 통합도와 엄밀성입니다. 현재 구조는 인증 객체를 활용하는 컨트롤러와 수동 헤더 인증을 쓰는 컨트롤러가 혼재하고, 역할 정보는 토큰에만 있고 실제 권한 통제에는 거의 반영되지 않습니다. 이 상태에서는 인증 체계가 존재하더라도, 도메인별 접근제어가 사람의 실수와 클라이언트 헤더 신뢰에 의존하게 됩니다. 이는 확장 시 가장 먼저 사고가 나는 유형입니다.

결론적으로, 현재 보안 로직의 안정성은 "기초 수준 이상, 운영 완성도는 미달"입니다. 다만 구조적 부채가 치명적으로 꼬인 상태는 아니므로, 표준 principal 도입, 수동 헤더 제거, 역할 기반 인가 정책 추가, 예외 응답 일원화 이 네 축만 제대로 정비하면 80% 후반까지는 비교적 빠르게 끌어올릴 수 있습니다. 이후 보안 통합 테스트를 추가하면 100%에 가까운 통합 보안 상태로 수렴할 수 있습니다.
