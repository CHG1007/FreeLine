# prompt7 실행 결과 보고서

## 1. 작업 목적
`be/Freeline/docs/prompt/prompt7.md`의 지시에 따라 로컬 Spring Boot 실행 시 발생한 PostgreSQL 인증 실패 원인을 실제 설정 파일과 실행 환경 기준으로 분석하고, 즉시 적용 가능한 해결책을 정리했다.

대상 경로는 아래와 같다.

- `be/Freeline/src/main/resources/application.yml`
- `be/Freeline/src/main/resources/application-local.yml`
- `be/Freeline/src/main/resources/application-live.yml`
- `be/Freeline/.local.env`
- `be/Freeline/docker-compose-local.yml`

추가로 `src/main/resources` 하위 yml 파일 존재 여부도 확인했다.

## 2. 확인한 파일과 핵심 내용

### 2.1 `application.yml`
확인 결과:

- `spring.profiles.active: ${SPRING_PROFILES_ACTIVE:local}` 로 되어 있어, 별도 지정이 없으면 `local` 프로필이 활성화된다.
- 따라서 로컬 실행 시 실제 DB 설정은 `application-local.yml`을 따른다.

핵심 라인:

- 8행: `active: ${SPRING_PROFILES_ACTIVE:local}`

### 2.2 `application-local.yml`
확인 결과:

- DB 접속 URL은 `jdbc:postgresql://${DB_HOST:localhost}:${DB_PORT:5432}/${DB_NAME:freeline}` 이다.
- 사용자명은 `DB_USERNAME`을 읽는다.
- 비밀번호는 `DB_PASSWORD`를 읽는다.
- Flyway도 동일한 datasource 값을 그대로 사용한다.

핵심 라인:

- 6행: `url: jdbc:postgresql://${DB_HOST:localhost}:${DB_PORT:5432}/${DB_NAME:freeline}`
- 7행: `username: ${DB_USERNAME:freeline}`
- 8행: `password: ${DB_PASSWORD:freeline}`
- 16~18행: Flyway도 같은 DB 정보 사용

### 2.3 `.local.env`
확인 결과:

- 저장소에 실제 존재하는 파일명은 `.env.local`이 아니라 `.local.env`이다.
- 변수 이름은 `DB_USERNAME`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`, `DB_NAME` 형태로 정의되어 있다.
- 값에는 눈에 띄는 공백, 따옴표, 오타, 이상 문자 없이 정상적인 `KEY=VALUE` 형식을 사용하고 있다.

핵심 라인:

- 4행: `DB_HOST=localhost`
- 5행: `DB_NAME=freeline`
- 6행: `DB_PASSWORD=freeline`
- 7행: `DB_PORT=5432`
- 8행: `DB_USERNAME=freeline`
- 25행: `SPRING_PROFILES_ACTIVE=local`

### 2.4 `docker-compose-local.yml`
확인 결과:

- PostgreSQL 컨테이너는 `postgres:18.3` 이미지 사용
- 호스트 포트 `5432`를 컨테이너 `5432`에 그대로 매핑
- 컨테이너 내부 생성 계정은 `POSTGRES_USER=freeline`, `POSTGRES_PASSWORD=freeline`, `POSTGRES_DB=freeline`

핵심 라인:

- 9행: `"5432:5432"`
- 11행: `POSTGRES_USER: freeline`
- 12행: `POSTGRES_PASSWORD: freeline`
- 13행: `POSTGRES_DB: freeline`

### 2.5 `src/main/resources` 내 yml 파일 확인
확인 결과 `src/main/resources`에는 아래 3개 yml 파일만 존재했다.

- `application.yml`
- `application-local.yml`
- `application-live.yml`

즉, 로컬 실행에 영향을 줄 만한 다른 yml 파일은 추가로 발견되지 않았다.

## 3. 설정 파일 매핑 분석 결과

### 3.1 실제 저장소 기준 매핑 자체는 정상
현재 저장소에 있는 실제 파일 기준으로 보면, `application-local.yml`과 `.local.env`의 변수 매핑은 맞는다.

- `DB_HOST` -> datasource url
- `DB_PORT` -> datasource url
- `DB_NAME` -> datasource url
- `DB_USERNAME` -> datasource username
- `DB_PASSWORD` -> datasource password

즉, 저장소 안의 현재 파일만 놓고 보면 "변수명 오타"나 "값 형식 오류" 때문에 인증이 실패하는 정황은 약하다.

### 3.2 문서와 실제 파일 사이에 불일치 존재
다만 prompt 내용과 실제 저장소는 아래 부분이 다르다.

- prompt는 `.env.local` 파일을 전제로 설명하고 있음
- 실제 저장소에는 `.local.env` 파일이 존재함
- prompt는 `DB_USER`라고 적혀 있음
- 실제 Spring 설정은 `DB_USERNAME`을 읽음

이 불일치는 매우 중요하다. IntelliJ `EnvFile` 플러그인에서 `.env.local`을 바라보거나, `DB_USER`만 세팅된 다른 파일을 읽고 있다면 사용자가 생각하는 환경과 실제 주입 환경이 다를 수 있다.

단, 이번 케이스에서는 실제 `.local.env`에 `DB_USERNAME=freeline`, `DB_PASSWORD=freeline`이 들어 있고, 그 상태로 실행해도 동일 실패가 재현되었으므로, 최종 원인은 변수명 매핑보다는 "접속 대상 DB가 다름" 쪽이 더 강하다.

## 4. 실제 실행 및 재현 결과

### 4.1 Docker 컨테이너 상태 확인
실행 명령:

```powershell
docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Ports}}\t{{.Status}}"
```

확인 결과:

- `freeline-db` 컨테이너 실행 중
- `freeline-redis` 컨테이너 실행 중
- `freeline-db`는 `0.0.0.0:5432->5432/tcp` 로 표시됨

### 4.2 컨테이너 내부 DB 계정 정상 여부 확인
실행 명령:

```powershell
docker exec freeline-db psql -U freeline -d freeline -c "select current_user, current_database();"
docker exec freeline-db psql -U freeline -d freeline -c "select rolname from pg_roles where rolname='freeline';"
```

확인 결과:

- 컨테이너 내부에서는 `freeline` 계정으로 정상 접속됨
- `freeline` role도 실제 존재함
- 즉, Docker 컨테이너 자체의 계정/비밀번호 설정은 정상

### 4.3 애플리케이션 실행 재현
`.local.env` 내용을 프로세스 환경변수로 주입한 뒤 `bootRun` 실행:

```powershell
$envFile='C:\SSAFY\Project\semester2_01\be\Freeline\.local.env'
Get-Content $envFile | Where-Object { $_ -match '^[A-Za-z_][A-Za-z0-9_]*=' } | ForEach-Object {
  $name,$value = $_ -split '=',2
  [System.Environment]::SetEnvironmentVariable($name,$value,'Process')
}
.\gradlew.bat bootRun
```

재현 결과:

- Spring profile은 `local`로 올라감
- HikariPool 시작 후 DB 인증 단계에서 실패
- 오류는 prompt와 동일하게 `password authentication failed for user "freeline"` 발생

즉, 문제는 실제로 현재 저장소와 현재 환경에서 재현된다.

## 5. localhost 5432 포트 충돌 여부 확인

이 항목이 이번 이슈의 핵심이다.

### 5.1 5432 리슨 프로세스 확인
실행 명령:

```powershell
Get-NetTCPConnection -LocalPort 5432 -State Listen | Select-Object LocalAddress,LocalPort,OwningProcess,CreationTime
Get-Process -Id (Get-NetTCPConnection -LocalPort 5432 -State Listen).OwningProcess | Select-Object Id,ProcessName,Path
Get-Service | Where-Object { $_.Name -like '*postgres*' -or $_.DisplayName -like '*Postgre*' }
sc.exe qc postgresql-x64-17
```

확인 결과:

- `localhost:5432`를 듣는 프로세스 이름이 `postgres.exe` 로 확인됨
- Windows 서비스 `postgresql-x64-17 - PostgreSQL Server 17` 이 실행 중
- 서비스 실행 바이너리 경로는 `C:\Program Files\PostgreSQL\17\bin\pg_ctl.exe`

이 결과는 현재 로컬 Windows PostgreSQL 17 인스턴스가 살아 있다는 뜻이다.

### 5.2 실제 `localhost:5432` 접속 대상 검증
실행 명령:

```powershell
$env:PGPASSWORD='freeline'
& 'C:\Program Files\PostgreSQL\17\bin\psql.exe' -h localhost -p 5432 -U freeline -d freeline -c "select version(), current_user, current_database();"
```

실행 결과:

- `localhost:5432` 접속 시도는 성공적으로 서버까지 도달함
- 하지만 인증 단계에서 `사용자 "freeline"의 password 인증을 실패했습니다` 발생

이 결과가 의미하는 바는 명확하다.

1. Spring Boot가 보고 있는 `localhost:5432`는 실제로 응답 중인 PostgreSQL 서버가 있다.
2. 그 서버는 `freeline / freeline` 조합을 받지 않는다.
3. 반면 Docker 컨테이너 내부 DB는 `freeline / freeline` 으로 정상 동작한다.

즉, 애플리케이션이 의도한 Docker PostgreSQL이 아니라 로컬 Windows PostgreSQL 17에 붙고 있을 가능성이 가장 높다.

## 6. 최종 원인 판단

### 6.1 가장 유력한 1차 원인
`application-local.yml`의 DB 주소가 `localhost:5432`로 고정되어 있는데, 현재 해당 주소에는 Docker DB가 아니라 Windows에 설치된 PostgreSQL 17 서비스가 응답하고 있다.

그 결과 Spring Boot는 로컬 PostgreSQL 17에 접속을 시도하고, 그 서버에는 `freeline / freeline` 계정 정보가 맞지 않아 인증 실패가 발생한다.

### 6.2 보조 원인 또는 혼동 포인트
아래 항목들도 실제 장애 분석을 어렵게 만드는 요인이다.

- 문서에는 `.env.local`이라고 되어 있지만 실제 파일은 `.local.env`
- 문서에는 `DB_USER`라고 되어 있지만 실제 설정은 `DB_USERNAME`
- IntelliJ `EnvFile` 설정이 문서 기준으로 되어 있다면, 사용자가 보고 있는 파일과 실제 주입 파일이 다를 수 있음

다만 이번 실행 재현에서는 `.local.env`를 직접 주입했음에도 실패했으므로, 진짜 장애의 본질은 포트/접속 대상 충돌이다.

## 7. 지금 당장 시도해야 할 해결책 3가지

우선순위 순서로 제시한다.

### 1순위. 로컬 Windows PostgreSQL 17 서비스를 중지하고 다시 실행
가장 빠르고 원인 검증력이 높은 방법이다.

권장 절차:

```powershell
Stop-Service postgresql-x64-17
Get-NetTCPConnection -LocalPort 5432 -State Listen
docker ps
```

이후 다시 애플리케이션 실행:

```powershell
.\gradlew.bat bootRun
```

기대 효과:

- `localhost:5432`가 로컬 PostgreSQL 17이 아니라 Docker `freeline-db`로 향하게 됨
- 현재 설정값 `freeline/freeline` 그대로 정상 접속 가능성이 매우 높음

### 2순위. Docker DB 포트를 5433 같은 다른 포트로 변경하고 `.local.env`도 같이 수정
로컬 PostgreSQL 17을 계속 켜 두어야 한다면 이 방법이 가장 안전하다.

예시:

- `docker-compose-local.yml`의 `5432:5432`를 `5433:5432`로 변경
- `.local.env`의 `DB_PORT=5433`로 변경

즉, 애플리케이션이 명시적으로 Docker DB를 보도록 만든다.

장점:

- 로컬 PostgreSQL 서비스와 Docker PostgreSQL을 동시에 유지 가능
- 이후에도 어떤 DB에 붙는지 혼동이 적음

### 3순위. IntelliJ EnvFile 및 변수명을 실제 저장소 기준으로 정리
이 항목은 이번 인증 실패의 직접 원인이라기보다 재발 방지용이다.

반드시 확인할 것:

- EnvFile 플러그인이 `.env.local`이 아니라 실제 존재하는 `.local.env`를 읽는지
- `DB_USER`가 아니라 `DB_USERNAME`을 주입하는지
- Run Configuration의 Working Directory가 `be/Freeline`인지

문서도 함께 정리하는 것이 좋다.

- `.env.local` -> `.local.env`
- `DB_USER` -> `DB_USERNAME`

## 8. 추가 참고: 로컬 PostgreSQL 17을 계속 사용해야 하는 경우
만약 의도적으로 Docker가 아니라 Windows PostgreSQL 17에 붙으려는 상황이라면, 해당 DB 안에 아래 조건이 맞아야 한다.

- 데이터베이스 이름 `freeline` 존재
- 사용자 `freeline` 존재
- 비밀번호가 `freeline` 으로 설정되어 있음
- 해당 사용자에게 DB 접근 권한 부여됨

하지만 현재 prompt 문맥상 목표는 Docker Compose로 띄운 PostgreSQL을 사용하는 것이므로, 이 방향은 우선순위가 낮다.

## 9. 결론
이번 이슈의 핵심 원인은 설정 파일 값 자체보다 `localhost:5432`의 실제 접속 대상이 예상과 다르다는 점이다.

정리하면:

- 저장소 내 `application-local.yml`과 `.local.env`의 매핑은 대체로 정상
- Docker 컨테이너 내부 DB 계정 `freeline/freeline`도 정상
- 그러나 Windows의 `postgresql-x64-17` 서비스가 별도로 실행 중
- 실제 `localhost:5432` 접속 시 `freeline/freeline` 인증이 실패
- Spring Boot 실행도 동일 오류로 재현됨

따라서 가장 먼저 할 일은 `postgresql-x64-17` 서비스를 중지하거나, Docker DB를 다른 호스트 포트로 분리하는 것이다.
