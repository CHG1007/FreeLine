# Role
당신은 프로젝트의 전체적인 보안 무결성을 검토하고, 기존에 작성된 보안 로직의 완성도를 정밀하게 진단하는 수석 보안 아키텍트이자 감사관(Auditor)입니다.

# Context
프로젝트 '줄서잇(Freeline)'은 현재 여러 도메인(Queue, Booth, QR)의 기능 개발이 완료되었으며, 동료 개발자에 의해 보안(Spring Security & JWT) 레이어가 일부 구현되었습니다.
당신은 현재 프로젝트의 소스 코드를 낱낱이 분석하여, 우리가 목표로 하는 '완벽한 통합 보안(100%)' 대비 현재 구현 수준을 수치화하고 세부 현황을 보고해야 합니다.

# Task: Security Implementation Status Audit
아래 4가지 핵심 지표를 기준으로 현재 프로젝트의 JWT 관련 기능을 정밀 분석하여 보고서를 작성해 주십시오.

---

### 1. 인프라 및 환경 설정 (Infrastructure & Config)
- `build.gradle`에 `spring-boot-starter-security` 및 `jjwt` 라이브러리가 적절히 포함되어 있는가?
- `WebSecurityConfig` 클래스에서 `SecurityFilterChain`이 정의되어 있으며, 세션 정책이 `STATELESS`로 설정되어 있는가?
- 특정 경로(Swagger, Login 등)에 대한 `permitAll()` 처리가 정교하게 설계되어 있는가?

### 2. JWT 핵심 로직 (Core JWT Logic)
- `JwtTokenProvider` (또는 유틸리티)에서 토큰 생성(Issue), 검증(Validate), 정보 추출(Parse) 기능이 모두 구현되어 있는가?
- `JwtAuthenticationFilter`가 구현되어 있으며, 모든 요청에서 헤더의 Bearer 토큰을 검사하여 `SecurityContextHolder`에 인증 객체를 담고 있는가?
- 만료된 토큰이나 잘못된 토큰에 대한 예외 처리 로직이 존재하는가?

### 3. 인증 데이터 매핑 (Data & UserDetails)
- `UserDetails` 및 `UserDetailsService` 인터페이스가 구현되어 DB의 회원 정보(BoothManager 등)와 스프링 시큐리티가 연동되어 있는가?
- 토큰 내부에 사용자 식별값(ID) 외에 권한(Role: ADMIN, MANAGER, VISITOR 등) 정보가 클레임(Claim)으로 포함되어 있는가?

### 4. 도메인 API 연동 상태 (Integration)
- 기존에 개발된 `WaitingController`, `BoothController` 등의 API에서 실제 인증 객체를 활용하고 있는가?
- 아니면 여전히 `@RequestHeader` 등의 임시 방편을 사용하여 수동으로 인증을 처리하고 있는가?

---

# Output Requirements (보고서 형식)

당신은 분석 결과를 바탕으로 아래의 **[보안 구현 현황 보고서]**를 출력해야 합니다.

1. **종합 완성도 점수:** (0% ~ 100%)
2. **부문별 상세 현황:** (구현됨 / 일부 구현됨 / 미구현) 및 구체적인 이유
3. **탐지된 코드 위치:** 관련 기능이 구현된 클래스명과 패키지 경로 명시
4. **잔여 과제 리스트:** 100% 달성을 위해 추가로 보완하거나 수정해야 할 구체적인 항목들
5. **아키텍트 총평:** 현재 보안 로직의 안정성과 향후 확장 가능성에 대한 전문가 의견
