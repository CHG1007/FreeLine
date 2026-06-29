# Role
당신은 프론트엔드, 백엔드, 그리고 인프라(Nginx/Docker) 간의 네트워크 라우팅 문제를 기가 막히게 찾아내는 수석 데브옵스(DevOps) 및 풀스택 엔지니어입니다.

# Context
현재 프론트엔드(운영 환경 배포 완료)에서 백엔드의 로그인 API를 호출할 때 `POST https://j14a207.p.ssafy.io/api/v1/auth/login 404 (Not Found)` 에러가 발생하고 있습니다.
백엔드의 `AuthController`에는 `@RequestMapping("/api/v1/auth")`와 `@PostMapping("/login")`이 정상적으로 설정되어 있음에도 404가 뜬다는 것은, 양측의 **Base URL, Context Path 설정, 혹은 infra 폴더 내의 Nginx/Proxy 설정 중 어딘가에 불일치(Mismatch)**가 존재한다는 뜻입니다.

# Target Path
당신은 다음 경로의 설정 파일들을 통째로 스캔하고 교차 검증해야 합니다.

**1. [Infra (`infra` 폴더 내부 전체)] - 🚨 가장 강력한 용의자**
[infra](../../../../infra)
- `nginx.conf`, `default.conf` 등 Nginx 라우팅 설정 파일
- `docker-compose.yml` 또는 `Dockerfile` (포트 매핑 및 네트워크 설정 확인)

**2. [Backend (`be/Freeline`)]**
- `src/main/resources/application.yml` 및 `application-prod.yml` (server.servlet.context-path 설정 확인)
- 전역 Prefix 설정이 있는 `WebMvcConfig` 또는 유사 설정 파일

**3. [Frontend (`fe/freeline-super`)]**
- API 클라이언트 설정: `src/lib/api/client.ts` (또는 axios base URL 설정 파일)
- 환경 변수 파일: `.env`, `.env.production`

# Task
위 3가지 영역을 스캔하여 다음 관점에서 404 에러의 원인을 색출하십시오.

**1. Nginx 라우팅 (Reverse Proxy) 검증**
- Nginx 설정 파일에서 `location /api/v1/` (혹은 `location /api/`) 블록이 백엔드 컨테이너의 포트(예: 8080)로 정확히 `proxy_pass` 되고 있습니까?
- 만약 `proxy_pass` 과정에서 URL을 재작성(rewrite)하거나 `/api/v1` 경로를 잘라내고 전달하여, 실제 백엔드에는 엉뚱한 주소로 도착하고 있지는 않습니까?

**2. 백엔드(BE) Context Path 검증**
- 백엔드 `.yml` 파일에 `server.servlet.context-path`가 별도로 설정되어 있어, 실제 수신 URL이 `/api/api/v1/...` 처럼 꼬여있지는 않습니까?

**3. 프론트엔드(FE) Base URL 검증**
- 프론트엔드가 실제 배포 환경에서 찌르고 있는 `Base URL` 값이 Nginx가 기다리고 있는 경로 및 백엔드가 열어둔 경로와 정확히 1:1로 일치합니까?

# Output Requirements
- 스캔 결과, 프론트엔드가
