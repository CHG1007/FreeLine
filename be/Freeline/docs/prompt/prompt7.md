# Role
당신은 트러블슈팅에 능통한 수석 백엔드 엔지니어입니다. 현재 Spring Boot와 PostgreSQL 간의 로컬 DB 연결 에러를 해결해야 합니다.

# Context (현재 환경 및 시도한 내역)
1. **인프라 환경:** Docker Compose를 통해 PostgreSQL(18.3)과 Redis를 실행 중입니다.
    - DB 접속 정보: `DB_USER=freeline`, `DB_PASSWORD=freeline`, `DB_NAME=freeline`, `PORT=5432`
2. **애플리케이션 환경:** Spring Boot 프로필은 `local`로 실행 중이며, `application.yml`과 `application-local.yml` 구조로 분리되어 있습니다.
3. **환경 변수 주입:** 민감한 정보는 `be/Freeline/.env.local`에 정의하고, 인텔리제이의 `EnvFile` 플러그인(또는 환경 변수 직접 설정)을 통해 주입하고 있습니다.
4. **지금까지 시도한 해결책:**
    - 인텔리제이 Run Configuration의 Working Directory를 `be/Freeline`으로 정확히 맞춤.
    - `EnvFile` 플러그인을 적용하여 `.env.local` 파일 매핑 완료.
    - Docker 볼륨 충돌을 의심하여 `docker-compose down -v` 및 `docker volume prune -a -f` 실행 후 도커 컨테이너를 깨끗하게 재시작함.

# Error Logs (발생 중인 에러)
애플리케이션 실행 시 다음과 같은 예외가 발생하며 종료됩니다.
```text
org.hibernate.exception.AuthException: Unable to obtain isolated JDBC connection [FATAL: password authentication failed for user "freeline"]
Caused by: org.postgresql.util.PSQLException: FATAL: password authentication failed for user "freeline"

Task
내 로컬 프로젝트의 설정 파일들(application.yml, application-local.yml, .env.local)을 직접 분석하여 아래 포인트들을 점검하고 해결 방안을 도출하십시오.

설정 파일 분석: .env.local의 변수들이 application-local.yml로 올바르게 매핑 및 치환되고 있는지 확인하십시오. (오타나 띄어쓰기, 숨겨진 따옴표 등 확인)

포트 충돌(Localhost) 확인: 도커의 5432 포트가 아닌, 내 로컬 PC(Windows)에 이미 설치된 다른 PostgreSQL이 5432 포트를 선점하고 있어서 엉뚱한 DB로 연결 시도를 하고 있을 가능성을 확인하는 방법(CLI 명령어 등)을 제시하십시오.

해결 가이드 제시: 위 분석을 바탕으로 내가 지금 당장 실행해야 할 가장 확률 높은 해결책 3가지를 우선순위대로 제시하십시오.

C:\SSAFY\Project\semester2_01\be\Freeline\src\main\resources 에 위치한 yml 파일들도 잘 확인해봐
