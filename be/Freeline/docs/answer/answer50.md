# prompt50 분석 보고서

## 1. 문제 상황

프론트엔드 운영 환경에서 로그인 시 다음 오류가 발생했다고 보고되었다.

- `POST https://j14a207.p.ssafy.io/api/v1/auth/login 404 (Not Found)`

이번 점검의 목적은 다음 3가지를 교차 확인하는 것이다.

1. `infra` 레벨에서 `/api` 요청이 백엔드로 정상 프록시되는지
2. 백엔드가 실제로 `/api/v1/auth/login` 경로를 노출하는지
3. 프론트 `freeline-super`가 운영 환경에서 올바른 URL로 호출하는지

---

## 2. 인프라 점검 결과

### 2-1. Nginx 라우팅

확인 파일:

- `C:\SSAFY\Project\semester2_01\infra\nginx\conf.d\default.conf`
- `C:\SSAFY\Project\semester2_01\infra\nginx\conf.d\default.conf.template`

핵심 설정은 다음과 같다.

- `location /super { proxy_pass http://freeline-super:3000; }`
- `location /api/ { proxy_pass http://freeline-backend:8080; }`

이 설정의 의미는 다음과 같다.

- `/super` 이하 요청은 프론트 `freeline-super` 컨테이너로 전달된다.
- `/api/` 이하 요청은 백엔드 `freeline-backend:8080` 으로 전달된다.
- `proxy_pass` 뒤에 슬래시(`/`)가 붙지 않았기 때문에 `/api/v1/auth/login` 요청은 경로가 잘리지 않고 그대로 백엔드에 전달된다.

즉, Nginx 설정만 놓고 보면 `/api/v1/auth/login` 이 `/v1/auth/login` 으로 잘못 바뀌거나, `/api/api/...` 형태로 중복되는 문제는 없다.

### 2-2. Docker 네트워크 및 서비스 연결

확인 파일:

- `C:\SSAFY\Project\semester2_01\infra\nginx\upstream.env`
- `C:\SSAFY\Project\semester2_01\infra\frontend\docker-compose.yml`
- `C:\SSAFY\Project\semester2_01\infra\backend\docker-compose.yml`

확인 결과:

- `SERVER_NAME=j14a207.p.ssafy.io`
- `BACKEND_HOST=freeline-backend`
- `BACKEND_PORT=8080`
- `SUPER_HOST=freeline-super`
- `SUPER_PORT=3000`

프론트, 백엔드, Nginx 모두 `infra-public` 네트워크를 통해 연결되도록 구성되어 있다. 인프라 관점에서 `/api` 요청이 백엔드에 가지 못할 구조적 이유는 발견되지 않았다.

---

## 3. 백엔드 점검 결과

### 3-1. 컨텍스트 패스 여부

확인 파일:

- `C:\SSAFY\Project\semester2_01\be\Freeline\src\main\resources\application.yml`
- `C:\SSAFY\Project\semester2_01\be\Freeline\src\main\resources\application-live.yml`
- `C:\SSAFY\Project\semester2_01\be\Freeline\src\main\resources\application-local.yml`

확인 결과:

- `server.servlet.context-path` 설정이 없다.
- `spring.mvc.servlet.path` 같은 추가 prefix 설정도 없다.

즉, 백엔드는 별도 컨텍스트 패스 없이 루트(`/`) 기준으로 동작한다.

### 3-2. 로그인 엔드포인트 존재 여부

확인 파일:

- `C:\SSAFY\Project\semester2_01\be\Freeline\src\main\java\com\freeline\domain\auth\controller\AuthController.java`

실제 매핑:

- 클래스 레벨: `@RequestMapping("/api/v1/auth")`
- 메서드 레벨: `@PostMapping("/login")`

최종 엔드포인트는 정확히 아래와 같다.

- `POST /api/v1/auth/login`

### 3-3. Spring Security 허용 여부

확인 파일:

- `C:\SSAFY\Project\semester2_01\be\Freeline\src\main\java\com\freeline\common\config\SecurityConfig.java`

확인 결과:

- `"/api/v1/auth/login"` 은 `permitAll()` 대상이다.

즉, 보안 필터 때문에 404가 나는 구조도 아니다. 보안 문제라면 일반적으로 401/403이 나와야 한다.

---

## 4. 프론트엔드 소스 점검 결과

### 4-1. API base URL

확인 파일:

- `C:\SSAFY\Project\semester2_01\fe\freeline-super\src\lib\api.ts`

현재 소스는 다음 구조다.

- `baseURL: process.env.NEXT_PUBLIC_API_URL || 'http://j14a207.p.ssafy.io/api'`

여기서 중요한 점은:

- 기본 경로가 `/api` 까지 포함되어 있다.
- auth API 모듈에서 `/v1/auth/login` 을 붙이므로 최종 호출 URL은 `/api/v1/auth/login` 이 된다.

즉 소스 기준 URL 조합 자체는 맞다.

### 4-2. 로그인 요청 경로 및 바디

확인 파일:

- `C:\SSAFY\Project\semester2_01\fe\freeline-super\src\lib\api\auth.ts`
- `C:\SSAFY\Project\semester2_01\fe\freeline-super\src\app\login\page.tsx`

현재 확인된 내용:

- 로그인 호출: `api.post('/v1/auth/login', data)`
- 요청 바디: `{ id, password }`
- 토큰 추출: `response.data?.data?.accessToken` 우선

이 부분도 백엔드와 현재 스펙이 맞다.

---

## 5. 배포 파이프라인 점검 결과

### 5-1. 프론트 Jenkins / Dockerfile

확인 파일:

- `C:\SSAFY\Project\semester2_01\fe\Jenkinsfile`
- `C:\SSAFY\Project\semester2_01\fe\freeline-super\Dockerfile`

확인 결과:

- Jenkins는 `withInfisical(path: '/fe')` 로 시크릿을 읽는다.
- 하지만 `docker build` 시 `--build-arg NEXT_PUBLIC_API_URL=...` 같은 전달이 없다.
- `Dockerfile` 에도 `ARG NEXT_PUBLIC_API_URL` / `ENV NEXT_PUBLIC_API_URL` 선언이 없다.

이 말은 곧:

- `NEXT_PUBLIC_API_URL` 이 빌드 시점에 Next.js 번들에 안정적으로 주입된다고 보장할 수 없다.
- 현재는 코드 안 하드코딩 fallback 이 있어서 동작할 수 있지만, 환경변수 주입 구조 자체는 다소 불명확하다.

이 부분은 **현재 404의 직접 원인으로 단정되지는 않지만**, 향후 환경별 URL 변경이나 운영/스테이징 분기 시 문제가 될 수 있는 잠재 리스크다.

---

## 6. 실서버 직접 검증 결과

이번 분석에서는 실제 운영 주소에 직접 요청해 현재 상태를 확인했다.

### 6-1. 로그인 경로 GET 요청

실행:

- `GET https://j14a207.p.ssafy.io/api/v1/auth/login`

응답:

- `405 Method Not Allowed`

의미:

- 경로는 존재한다.
- 단지 `GET` 메서드가 허용되지 않을 뿐이다.
- 만약 해당 경로 자체가 없었다면 404가 나와야 한다.

### 6-2. 로그인 경로 POST 요청

실행:

- `POST https://j14a207.p.ssafy.io/api/v1/auth/login`
- 임의 JSON 바디 전송

응답:

- `400 Bad Request`

의미:

- 이 역시 경로 자체가 살아 있다는 뜻이다.
- 요청 바디가 유효하지 않아 400이 난 것이므로, 적어도 현재 운영 서버는 `POST /api/v1/auth/login` 을 정상적으로 받고 있다.

### 6-3. CORS preflight

실행:

- `OPTIONS https://j14a207.p.ssafy.io/api/v1/auth/login`

응답:

- `200 OK`
- `Access-Control-Allow-Origin`, `Access-Control-Allow-Methods` 포함

의미:

- 브라우저의 사전 요청도 현재는 정상 처리된다.

### 6-4. Swagger 문서 확인

실행:

- `GET https://j14a207.p.ssafy.io/v3/api-docs`

응답:

- `200 OK`

문서 안에서도 다음 엔드포인트가 실제로 노출된다.

- `/api/v1/auth/login`

즉 운영 백엔드는 현재 로그인 API를 실제로 서빙 중이다.

---

## 7. 배포된 프론트 번들 직접 확인 결과

운영 `/super/login` 페이지와 실제 JS chunk를 직접 조회해서 현재 배포된 프론트가 어떤 경로를 호출하는지도 확인했다.

확인 결과:

- 배포 번들 안의 axios `baseURL` 은 `https://j14a207.p.ssafy.io/api`
- auth API 는 `api.post("/v1/auth/login", e)`
- 로그인 페이지는 `authApi.login({ id: m, password: p })`
- 토큰도 `response.data?.data?.accessToken` 기준으로 파싱

즉 **현재 실제 운영에 배포된 프론트 정적 자산도** `/api/v1/auth/login` 조합을 사용하고 있다.

이 점이 중요하다.

- 저장소 코드만 맞는 것이 아니라
- 지금 운영 서버에서 내려주는 JS 번들 자체도 로그인 URL을 올바르게 만들고 있다

---

## 8. 최종 결론

### 결론 1. 현재 시점 기준으로는 404 문제가 재현되지 않았다.

실서버 검증 결과:

- `/api/v1/auth/login` 은 현재 존재한다.
- `GET` 은 `405`
- `POST` 는 `400`
- `OPTIONS` 는 `200`

따라서 **지금 운영 서버 상태만 놓고 보면 로그인 API 404는 아니다.**

### 결론 2. 인프라, 백엔드, 프론트 현재 배포본 사이의 경로 불일치는 발견되지 않았다.

검증 결과를 종합하면:

- Nginx는 `/api/` 를 백엔드로 정상 프록시한다.
- 백엔드는 `/api/v1/auth/login` 을 실제로 가진다.
- 프론트 소스와 현재 배포 번들 모두 `/api/v1/auth/login` 을 호출한다.

즉 **현재 구조상 경로 mismatch는 없다.**

### 결론 3. 보고된 404는 과거 시점의 일시적 상태였을 가능성이 높다.

가장 가능성 높은 시나리오는 다음과 같다.

1. 프론트/백엔드/Nginx 중 하나가 아직 최신 배포 전이던 시점에 확인한 로그였다.
2. 브라우저가 이전 JS 번들을 캐시한 상태에서 요청했다.
3. 사용자가 본 에러가 실제 404가 아니라 다른 상태코드였는데 콘솔 메시지만 요약 전달되었다.

현재 실서버와 배포 번들 확인 결과만 보면, 적어도 **지금은 동일 증상을 재현할 수 없다.**

---

## 9. 추가로 남는 리스크

### 9-1. Next.js 환경변수 주입 방식은 불안정하다

현재 `fe/freeline-super` 는 `NEXT_PUBLIC_API_URL` 을 참조하지만:

- Jenkins에서 `docker build` 로 build arg 전달이 없고
- Dockerfile에도 `ARG/ENV` 연결이 없다

그래서 운영 환경에서 환경변수 기반 URL 전환을 확실히 보장하지 못한다. 다만 현재는 하드코딩 fallback 이 `https://j14a207.p.ssafy.io/api` 와 사실상 동일 역할을 해서 운 좋게 맞아떨어지는 상태다.

### 9-2. 지금 당장 수정이 꼭 필요한 장애는 확인되지 않았다

현재 운영 서버와 번들 기준으로는 로그인 경로가 정상이다. 따라서 이번 이슈의 핵심은 “코드 수정”보다는 “당시 404가 발생했던 정확한 시점의 배포 상태/브라우저 캐시/네트워크 로그”를 다시 확보하는 것이다.

---

## 10. 권장 후속 조치

1. 브라우저 Network 탭에서 실제 실패 요청의 응답 본문과 응답 헤더를 다시 캡처한다.
2. 실패 시점의 JS chunk hash 와 현재 배포 중인 chunk hash 가 같은지 비교한다.
3. 프론트 Jenkinsfile + Dockerfile 에 `NEXT_PUBLIC_API_URL` build arg 주입을 명시해 환경변수 주입 경로를 확정한다.
4. 동일 증상이 다시 발생하면 그 시점에 `curl -i https://j14a207.p.ssafy.io/api/v1/auth/login` 결과를 함께 기록해 서버 상태를 고정 증거로 남긴다.

---

## 11. 한 줄 요약

이번 점검 결과, **현재 운영 환경의 `/api/v1/auth/login` 은 실제로 살아 있으며 Nginx, 백엔드, 프론트 배포 번들 모두 경로가 정상**이다. 따라서 보고된 `404` 는 현재 시점에서는 재현되지 않았고, 과거 배포 상태나 캐시된 프론트 자산에 의해 일시적으로 관측된 가능성이 가장 높다.
