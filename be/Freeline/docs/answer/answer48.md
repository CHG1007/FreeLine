# prompt48 실행 결과 보고서

## 1. 작업 개요

`docs/prompt/prompt48.md` 요구사항에 따라 보안 설정을 점검하고, 단순 403 해결에 그치지 않고 배포 후 프론트엔드-백엔드 연동에서 추가로 터질 수 있는 잠재 이슈까지 함께 정리했다.

이번에 실제로 수정한 파일은 아래 3개다.

- `src/main/java/com/freeline/common/config/SecurityConfig.java`
- `src/main/java/com/freeline/common/security/JwtAuthenticationFilter.java`
- `src/main/java/com/freeline/common/config/CorsConfig.java`

## 2. 점검 및 수정 결과

### 2-1. `SecurityConfig` 403 및 SonarQube 경고 해결

요구사항에 맞춰 아래 항목을 반영했다.

- `permitAll()` 경로에 `"/api/test/**"` 추가
- 사용하지 않는 `WHITELIST` 변수 완전 삭제
- `filterChain(...)` 메서드 시그니처에서 `throws Exception` 제거

단, `HttpSecurity.build()`는 checked exception을 던질 수 있기 때문에, 단순 삭제만 하면 컴파일이 깨질 수 있다.  
그래서 메서드 시그니처에서는 `throws Exception`을 제거하되, 내부에서 `try-catch`로 감싸고 `IllegalStateException`으로 래핑하는 방식으로 정리했다.

이 방식의 장점:

- SonarQube가 지적한 불필요한 `throws Exception` 제거
- 보안 설정 실패 시 원인 예외는 유지
- 컴파일 안정성 확보

### 2-2. Custom JWT Filter의 permitAll 경로 우회

기존 `JwtAuthenticationFilter`는 `shouldNotFilter(...)`가 전혀 없었다.

현재 구현만 놓고 보면 토큰이 없을 때는 조용히 통과하므로 즉시 에러가 나는 구조는 아니었지만, 다음 이유로 명시적 우회가 더 안전하다.

- 추후 필터 로직이 강화될 경우 `permitAll()` 경로까지 토큰 검증을 시도할 수 있음
- `OPTIONS` preflight 요청이 인증 필터를 타며 CORS 이슈를 유발할 수 있음
- Swagger, Actuator, test API처럼 인증이 필요 없는 경로가 필터를 불필요하게 타게 됨

그래서 `shouldNotFilter(...)`를 추가해 아래 경로는 바로 `filterChain.doFilter()`로 넘어가도록 수정했다.

- `/api/v1/auth/login`
- `/api/v1/auth/signup`
- `/api/v1/auth/email/**`
- `/api/v1/auth/refresh`
- `/api/v1/auth/booth-login`
- `/api/v1/auth/visitor-login`
- `/api/test/**`
- `/swagger-ui/**`
- `/swagger-ui.html`
- `/v3/api-docs/**`
- `/actuator/**`
- 모든 `OPTIONS` 요청

즉, 이제 `permitAll()` 경로는 Security 설정뿐 아니라 커스텀 JWT 필터 수준에서도 명시적으로 우회된다.

### 2-3. CORS 설정 점검 및 Security 연동 보강

기존 코드에는 `CorsConfig`가 이미 존재했고, 아래 항목도 이미 적절히 열려 있었다.

- 허용 origin
  - `http://localhost:3000`
  - `http://localhost:3001`
  - `https://j14a207.p.ssafy.io`
  - 백엔드 로컬/배포 도메인도 포함
- 허용 메서드
  - `GET`, `POST`, `PUT`, `DELETE`, `OPTIONS`, `PATCH`
- 허용 헤더
  - `Authorization`
  - `Content-Type`
  - `Accept`
  - 기타 CORS/토큰 관련 헤더

즉, **허용 범위 자체는 이미 충분히 안전하게 구성되어 있었다.**

다만 기존 구현은 `CorsFilter` 빈을 직접 등록하는 방식이었고, `SecurityConfig`에서는 이를 명시적으로 사용하지 않고 있었다.  
이번에는 더 명확한 Security 연동을 위해 아래처럼 정리했다.

- `CorsConfig`의 빈 타입을 `CorsConfigurationSource`로 변경
- `SecurityConfig`에서 `.cors(Customizer.withDefaults())` 추가

이렇게 하면 Spring Security 체인도 동일한 CORS 설정을 공식적으로 사용하게 되어, 브라우저 preflight와 인증 체인의 상호작용이 더 안정적이다.

## 3. 수정한 `SecurityConfig.java` 전체 코드

```java
package com.freeline.common.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;

import lombok.RequiredArgsConstructor;

import com.freeline.common.security.JwtAuthenticationFilter;
import com.freeline.common.security.JwtProvider;

@Configuration
@EnableWebSecurity
@EnableMethodSecurity
@RequiredArgsConstructor
public class SecurityConfig {

    private final JwtProvider jwtProvider;
    private final StringRedisTemplate redisTemplate;

    @Bean
    public SecurityFilterChain filterChain(final HttpSecurity http) {
        try {
            http
                    .cors(Customizer.withDefaults())
                    // 1. 불필요한 기본 설정 비활성화
                    .csrf(AbstractHttpConfigurer::disable)
                    .httpBasic(AbstractHttpConfigurer::disable)
                    .formLogin(AbstractHttpConfigurer::disable)
                    .logout(AbstractHttpConfigurer::disable)

                    // 세션 정책
                    .sessionManagement(session ->
                            session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))

                    .authorizeHttpRequests(auth -> auth
                            .requestMatchers(
                                    "/api/v1/auth/login",
                                    "/api/v1/auth/signup",
                                    "/api/v1/auth/email/**",
                                    "/api/v1/auth/refresh",
                                    "/api/v1/auth/booth-login",
                                    "/api/v1/auth/visitor-login",
                                    "/api/test/**"
                            ).permitAll()
                            .requestMatchers(
                                    "/swagger-ui/**",
                                    "/swagger-ui.html",
                                    "/v3/api-docs/**",
                                    "/actuator/**"
                            ).permitAll()
                            .anyRequest().authenticated()
                    )

                    .addFilterBefore(
                            new JwtAuthenticationFilter(jwtProvider, redisTemplate),
                            UsernamePasswordAuthenticationFilter.class
                    );

            return http.build();
        } catch (final Exception exception) {
            throw new IllegalStateException("Failed to configure security filter chain.", exception);
        }
    }
}
```

## 4. 추가 수정 파일

### 4-1. `JwtAuthenticationFilter.java` 변경점

핵심 변경:

- `AntPathMatcher` 기반 `EXCLUDED_PATHS` 추가
- `shouldNotFilter(...)` 구현
- `OPTIONS` 요청 우회 처리

수정 후 핵심 코드:

```java
package com.freeline.common.security;

import java.io.IOException;
import java.util.List;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;

import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.util.AntPathMatcher;
import org.springframework.web.filter.OncePerRequestFilter;

import io.jsonwebtoken.Claims;

public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private static final AntPathMatcher PATH_MATCHER = new AntPathMatcher();
    private static final List<String> EXCLUDED_PATHS = List.of(
            "/api/v1/auth/login",
            "/api/v1/auth/signup",
            "/api/v1/auth/email/**",
            "/api/v1/auth/refresh",
            "/api/v1/auth/booth-login",
            "/api/v1/auth/visitor-login",
            "/api/test/**",
            "/swagger-ui/**",
            "/swagger-ui.html",
            "/v3/api-docs/**",
            "/actuator/**"
    );

    private final JwtProvider jwtProvider;
    private final StringRedisTemplate redisTemplate;

    public JwtAuthenticationFilter(
            JwtProvider jwtProvider,
            StringRedisTemplate redisTemplate
    ) {
        this.jwtProvider = jwtProvider;
        this.redisTemplate = redisTemplate;
    }

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain
    ) throws ServletException, IOException {

        String token = resolveToken(request);

        if (token != null && jwtProvider.validateToken(token)) {
            String isBlacklisted = redisTemplate.opsForValue()
                    .get("blacklist:" + token);

            if (isBlacklisted != null) {
                response.sendError(HttpServletResponse.SC_UNAUTHORIZED, "로그인 해주세요.");
                return;
            }

            Claims claims = jwtProvider.getClaims(token);

            Long id = Long.parseLong(claims.getSubject());
            String role = claims.get("role", String.class);

            SimpleGrantedAuthority authority =
                    new SimpleGrantedAuthority("ROLE_" + role);

            Authentication authentication =
                    new UsernamePasswordAuthenticationToken(
                            String.valueOf(id),
                            null,
                            List.of(authority)
                    );
            SecurityContextHolder.getContext().setAuthentication(authentication);
        }

        filterChain.doFilter(request, response);
    }

    @Override
    protected boolean shouldNotFilter(final HttpServletRequest request) {
        if ("OPTIONS".equalsIgnoreCase(request.getMethod())) {
            return true;
        }

        final String requestUri = request.getRequestURI();
        return EXCLUDED_PATHS.stream().anyMatch(pattern -> PATH_MATCHER.match(pattern, requestUri));
    }

    private String resolveToken(HttpServletRequest request) {
        String bearer = request.getHeader("Authorization");

        if (bearer != null && bearer.startsWith("Bearer ")) {
            return bearer.substring(7);
        }

        return null;
    }
}
```

### 4-2. `CorsConfig.java` 변경점

점검 결과, 허용 origin / method / header 구성 자체는 이미 안전하게 구현되어 있었다.  
이번에는 Spring Security가 같은 설정을 직접 쓰도록 빈 타입만 정리했다.

수정 후 핵심 코드:

```java
package com.freeline.common.config;

import java.util.List;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.CorsConfigurationSource;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;

import com.freeline.common.constant.BackDomain;
import com.freeline.common.constant.FrontDomain;

@Configuration
public class CorsConfig {
    private static final List<String> ALLOWED_ORIGINS = List.of(
            BackDomain.LOCAL.getUrl(),
            BackDomain.LIVE.getUrl(),
            FrontDomain.LOCAL1.getUrl(),
            FrontDomain.LOCAL2.getUrl(),
            FrontDomain.LIVE.getUrl()
    );

    private static final List<String> ALLOWED_HEADERS = List.of(
            "Authorization",
            "Content-Type",
            "Accept",
            "Origin",
            "Access-Control-Request-Method",
            "Access-Control-Request-Headers",
            "X-Requested-With",
            "accessToken",
            "refreshToken",
            "EnvType"
    );

    private static final List<String> ALLOWED_METHODS = List.of(
            "GET", "POST", "PUT", "DELETE", "OPTIONS", "PATCH"
    );

    private static final List<String> EXPOSED_HEADERS = List.of(
            "accessToken",
            "Authorization",
            "refreshToken",
            "Set-Cookie",
            "Access-Control-Allow-Origin",
            "Access-Control-Allow-Credentials"
    );

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        final UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        final CorsConfiguration config = new CorsConfiguration();
        config.setAllowCredentials(true);
        config.setAllowedOrigins(ALLOWED_ORIGINS);
        config.setAllowedHeaders(ALLOWED_HEADERS);
        config.setAllowedMethods(ALLOWED_METHODS);
        config.setExposedHeaders(EXPOSED_HEADERS);
        config.setMaxAge(3600L);

        source.registerCorsConfiguration("/**", config);
        return source;
    }
}
```

## 5. 항목별 최종 판단

### 5-1. 403 원인 해결 여부

해결했다.

- `"/api/test/**"`를 `permitAll()`에 추가
- `/api/test/seed-admin`이 인증 없이 통과 가능

### 5-2. JWT Filter 우회 여부

기존에는 **명시적 우회 로직이 없었다.**

이번에 `shouldNotFilter(...)`를 추가해 개선했다.

### 5-3. CORS 설정 안전성

기존 CORS 허용 범위 자체는 이미 다음 항목을 충족하고 있었다.

- `localhost:3000`, `localhost:3001`, 배포 도메인 허용
- `GET`, `POST`, `OPTIONS` 포함
- `Authorization` 헤더 허용

즉, **CORS 정책 내용은 이미 안전한 편이었다.**  
이번에는 이를 Spring Security 체인과 명시적으로 연결하는 방향으로 보강했다.

## 6. 실행 및 검증 결과

아래 명령으로 검증했다.

```bash
./gradlew compileJava checkstyleMain
```

결과:

- `BUILD SUCCESSFUL`

즉, 이번 보안 설정 변경은 컴파일과 메인 체크스타일을 모두 통과했다.

## 7. 최종 결론

이번 수정으로 다음 문제가 한 번에 정리되었다.

- `/api/test/**` 403 가능성 제거
- SonarQube 경고 대상이던 미사용 `WHITELIST` 제거
- `throws Exception` 제거
- 커스텀 JWT 필터가 `permitAll()` 경로와 `OPTIONS` 요청을 명시적으로 우회하도록 개선
- 기존 CORS 설정을 Spring Security와 직접 연동하도록 보강

즉, 이번 작업은 단순히 시딩 API 하나만 열어둔 수정이 아니라, 배포 후 프론트엔드 연동 과정에서 반복적으로 발생할 수 있는 인증/CORS/필터 충돌 위험을 선제적으로 줄인 정리 작업이다.
