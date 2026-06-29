# prompt53 실행 결과 보고서

## 1. 결론 요약

운영 서버의 `GET /api/v1/events` 실패 원인은 `events.created_at` 컬럼 누락입니다. 현재 백엔드의 `Event` 엔티티는 `BaseEntity`를 상속하고 있고, `BaseEntity`는 `created_at`, `updated_at` 컬럼을 공통으로 요구합니다. 따라서 운영 DB에 이 컬럼이 없으면 Hibernate가 조회 SQL을 생성하는 순간 `column does not exist` 오류가 발생합니다.

이번 점검 결과, 문제는 단순히 `events.created_at` 하나만이 아닙니다.

1. 현재 운영 스키마 생성의 실제 기준은 `infra`가 아니라 백엔드의 `src/main/resources/ddl.sql`입니다.
2. 그런데 이 `ddl.sql`은 대부분 `CREATE TABLE IF NOT EXISTS`만 사용합니다.
3. `infra/backend/docker-compose.yml`은 DB 컨테이너에 별도 init SQL을 마운트하지 않고, 기존 Postgres 볼륨을 재사용합니다.
4. 그 결과 기존 운영 DB가 오래된 스키마 상태로 남아 있어도 새 컬럼이 자동 반영되지 않습니다.

즉, 이번 장애의 본질은 "엔티티 스펙과 운영 DB 스키마가 서로 다른 상태로 오래 유지되었다"는 점입니다.

---

## 2. 확인한 파일

### 백엔드

- `src/main/java/com/freeline/common/entity/BaseEntity.java`
- `src/main/java/com/freeline/domain/**/entity/*.java`
- `src/main/resources/application.yml`
- `src/main/resources/application-live.yml`
- `src/main/resources/ddl.sql`

### 인프라

- `../../infra/backend/docker-compose.yml`

추가 확인 결과, `infra` 디렉터리 안에는 현재 운영 DB 초기화를 담당하는 별도 `init.sql` 또는 `ddl.sql` 파일이 없습니다.

---

## 3. 원인 분석

### 3-1. `events.created_at`가 반드시 필요한 이유

`BaseEntity`는 아래 두 컬럼을 공통으로 선언합니다.

- `created_at`
- `updated_at`

`Event`는 `BaseEntity`를 상속합니다. 그리고 실제 코드에서:

- `EventService.getEvents()`는 `createdAt` 기준 정렬을 사용합니다.
- `EventConverter`는 응답 DTO에 `createdAt`, `updatedAt`를 담습니다.

따라서 운영 DB의 `events` 테이블에 `created_at`이 없으면 `/api/v1/events`는 구조적으로 실패할 수밖에 없습니다.

### 3-2. 운영 DB는 현재 무엇으로 초기화되는가

`src/main/resources/application.yml`에서 다음 설정을 확인했습니다.

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: ${JPA_DDL_AUTO:none}
  sql:
    init:
      mode: always
      schema-locations: classpath:ddl.sql
```

즉 현재 구조는:

- Hibernate 자동 스키마 생성은 기본적으로 꺼져 있고
- 애플리케이션 시작 시 `classpath:ddl.sql`을 실행합니다

반면 `../../infra/backend/docker-compose.yml`의 Postgres 설정은:

- `freeline-db-data:/var/lib/postgresql/data` 볼륨만 사용
- `/docker-entrypoint-initdb.d` 마운트 없음
- 별도 DB init SQL 주입 없음

즉 운영 DB의 실질적인 초기화 기준은 `infra`가 아니라 백엔드 리소스 `ddl.sql`입니다.

### 3-3. 왜 재배포해도 안 고쳐졌는가

현재 `ddl.sql`은 대부분 `CREATE TABLE IF NOT EXISTS`입니다. 이 방식은:

- 테이블이 없으면 생성
- 테이블이 이미 있으면 아무 작업도 하지 않음

을 의미합니다.

즉 운영 DB에 오래전에 만들어진 `events` 테이블이 있고, 그 테이블에 `created_at`이 없으면:

- 백엔드를 다시 배포해도
- `ddl.sql`이 다시 실행돼도
- 기존 테이블 구조는 변경되지 않습니다

이번 장애는 정확히 이 구조적 한계가 터진 사례입니다.

---

## 4. 누락 리포트

### 4-1. 저장소 기준으로 확정된 불일치

| 구분 | 테이블 | 내용 |
|---|---|---|
| 운영 오류로 직접 확인 | `events` | `created_at` 누락이 확정되었습니다. `BaseEntity` 구조상 `updated_at`도 함께 점검해야 합니다. |
| 엔티티 vs 기존 DDL 불일치 | `event_policies` | 엔티티는 `default_stay_sec`, `default_max_waiting`, `default_call_count`, `default_call_ttl`, `default_defer_limit`를 사용하지만, 기존 DDL은 `expected_stay_time`, `max_waiting_count`, `call_count`, `call_valid_time`, `defer_limit`를 사용했습니다. 또한 `created_at`, `updated_at`, `UNIQUE(event_id)`가 빠져 있었습니다. |
| 엔티티 vs 기존 DDL 불일치 | `email_verification` | 엔티티와 리포지토리는 존재하지만 기존 `ddl.sql`에는 테이블 생성 구문이 없었습니다. |
| DDL 고아 테이블 | `booth_images` | 기존 `ddl.sql`에는 있으나 현재 코드에 대응하는 엔티티가 없습니다. 현재 코드 기준 최종 스키마에서는 제외하는 것이 맞습니다. |

### 4-2. 운영 DB에서 추가 누락 가능성이 높은 컬럼

운영 DB에 직접 접속하지는 못했지만, 현재 구조상 아래 테이블들도 `created_at`, `updated_at`가 누락되어 있을 가능성이 있습니다. 그래서 hotfix SQL에는 전부 포함했습니다.

- `event_admins`
- `events`
- `event_policies`
- `event_maps`
- `booths`
- `booth_admins`
- `booth_policies`
- `booth_goods`
- `visitors`
- `booth_waiting`
- `booth_qr`
- `fcm_token`
- `booth_map_areas`

### 4-3. 엔티티 기준 최종 판단

- `BaseEntity`를 상속하는 모든 테이블은 `created_at`, `updated_at`가 반드시 있어야 합니다.
- `event_policies`는 더 이상 과거 컬럼명 기반이 아니라 `default_*` 컬럼 구조를 따라야 합니다.
- `email_verification` 테이블은 반드시 존재해야 합니다.
- `booth_images`는 현재 코드 기준으로는 제거 대상입니다.

---

## 5. 운영 DB Hotfix 쿼리

아래 SQL은 기존 데이터를 유지한 채 운영 DB를 즉시 복구하기 위한 쿼리입니다.

```sql
ALTER TABLE IF EXISTS event_admins
    ADD COLUMN IF NOT EXISTS created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;
ALTER TABLE IF EXISTS event_admins
    ADD COLUMN IF NOT EXISTS updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;

ALTER TABLE IF EXISTS events
    ADD COLUMN IF NOT EXISTS created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;
ALTER TABLE IF EXISTS events
    ADD COLUMN IF NOT EXISTS updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;

ALTER TABLE IF EXISTS event_maps
    ADD COLUMN IF NOT EXISTS created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;
ALTER TABLE IF EXISTS event_maps
    ADD COLUMN IF NOT EXISTS updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;

ALTER TABLE IF EXISTS booths
    ADD COLUMN IF NOT EXISTS created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;
ALTER TABLE IF EXISTS booths
    ADD COLUMN IF NOT EXISTS updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;

ALTER TABLE IF EXISTS booth_admins
    ADD COLUMN IF NOT EXISTS created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;
ALTER TABLE IF EXISTS booth_admins
    ADD COLUMN IF NOT EXISTS updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;

ALTER TABLE IF EXISTS booth_policies
    ADD COLUMN IF NOT EXISTS created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;
ALTER TABLE IF EXISTS booth_policies
    ADD COLUMN IF NOT EXISTS updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;

ALTER TABLE IF EXISTS booth_goods
    ADD COLUMN IF NOT EXISTS created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;
ALTER TABLE IF EXISTS booth_goods
    ADD COLUMN IF NOT EXISTS updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;

ALTER TABLE IF EXISTS visitors
    ADD COLUMN IF NOT EXISTS created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;
ALTER TABLE IF EXISTS visitors
    ADD COLUMN IF NOT EXISTS updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;

ALTER TABLE IF EXISTS booth_waiting
    ADD COLUMN IF NOT EXISTS call_expires_at TIMESTAMP;
ALTER TABLE IF EXISTS booth_waiting
    ADD COLUMN IF NOT EXISTS registered_at TIMESTAMP;
ALTER TABLE IF EXISTS booth_waiting
    ADD COLUMN IF NOT EXISTS created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;
ALTER TABLE IF EXISTS booth_waiting
    ADD COLUMN IF NOT EXISTS updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;

ALTER TABLE IF EXISTS booth_qr
    ADD COLUMN IF NOT EXISTS created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;
ALTER TABLE IF EXISTS booth_qr
    ADD COLUMN IF NOT EXISTS updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;

ALTER TABLE IF EXISTS fcm_token
    ADD COLUMN IF NOT EXISTS created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;
ALTER TABLE IF EXISTS fcm_token
    ADD COLUMN IF NOT EXISTS updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;

ALTER TABLE IF EXISTS booth_map_areas
    ADD COLUMN IF NOT EXISTS created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;
ALTER TABLE IF EXISTS booth_map_areas
    ADD COLUMN IF NOT EXISTS updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;

ALTER TABLE IF EXISTS event_policies
    ADD COLUMN IF NOT EXISTS default_stay_sec INT;
ALTER TABLE IF EXISTS event_policies
    ADD COLUMN IF NOT EXISTS default_max_waiting INT;
ALTER TABLE IF EXISTS event_policies
    ADD COLUMN IF NOT EXISTS default_call_count INT;
ALTER TABLE IF EXISTS event_policies
    ADD COLUMN IF NOT EXISTS default_call_ttl INT;
ALTER TABLE IF EXISTS event_policies
    ADD COLUMN IF NOT EXISTS default_defer_limit INT;
ALTER TABLE IF EXISTS event_policies
    ADD COLUMN IF NOT EXISTS created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;
ALTER TABLE IF EXISTS event_policies
    ADD COLUMN IF NOT EXISTS updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP;

DO $$
BEGIN
    IF EXISTS (
        SELECT 1
        FROM information_schema.columns
        WHERE table_schema = current_schema()
          AND table_name = 'event_policies'
          AND column_name = 'expected_stay_time'
    ) THEN
        UPDATE event_policies
        SET default_stay_sec = COALESCE(default_stay_sec, expected_stay_time, 600)
        WHERE default_stay_sec IS NULL;
    ELSE
        UPDATE event_policies
        SET default_stay_sec = COALESCE(default_stay_sec, 600)
        WHERE default_stay_sec IS NULL;
    END IF;

    IF EXISTS (
        SELECT 1
        FROM information_schema.columns
        WHERE table_schema = current_schema()
          AND table_name = 'event_policies'
          AND column_name = 'max_waiting_count'
    ) THEN
        UPDATE event_policies
        SET default_max_waiting = COALESCE(default_max_waiting, max_waiting_count, 100)
        WHERE default_max_waiting IS NULL;
    ELSE
        UPDATE event_policies
        SET default_max_waiting = COALESCE(default_max_waiting, 100)
        WHERE default_max_waiting IS NULL;
    END IF;

    IF EXISTS (
        SELECT 1
        FROM information_schema.columns
        WHERE table_schema = current_schema()
          AND table_name = 'event_policies'
          AND column_name = 'call_count'
    ) THEN
        UPDATE event_policies
        SET default_call_count = COALESCE(default_call_count, call_count, 5)
        WHERE default_call_count IS NULL;
    ELSE
        UPDATE event_policies
        SET default_call_count = COALESCE(default_call_count, 5)
        WHERE default_call_count IS NULL;
    END IF;

    IF EXISTS (
        SELECT 1
        FROM information_schema.columns
        WHERE table_schema = current_schema()
          AND table_name = 'event_policies'
          AND column_name = 'call_valid_time'
    ) THEN
        UPDATE event_policies
        SET default_call_ttl = COALESCE(default_call_ttl, call_valid_time, 180)
        WHERE default_call_ttl IS NULL;
    ELSE
        UPDATE event_policies
        SET default_call_ttl = COALESCE(default_call_ttl, 180)
        WHERE default_call_ttl IS NULL;
    END IF;

    IF EXISTS (
        SELECT 1
        FROM information_schema.columns
        WHERE table_schema = current_schema()
          AND table_name = 'event_policies'
          AND column_name = 'defer_limit'
    ) THEN
        UPDATE event_policies
        SET default_defer_limit = COALESCE(default_defer_limit, defer_limit, 2)
        WHERE default_defer_limit IS NULL;
    ELSE
        UPDATE event_policies
        SET default_defer_limit = COALESCE(default_defer_limit, 2)
        WHERE default_defer_limit IS NULL;
    END IF;
END $$;

ALTER TABLE IF EXISTS event_policies
    ALTER COLUMN default_stay_sec SET DEFAULT 600;
ALTER TABLE IF EXISTS event_policies
    ALTER COLUMN default_stay_sec SET NOT NULL;
ALTER TABLE IF EXISTS event_policies
    ALTER COLUMN default_max_waiting SET DEFAULT 100;
ALTER TABLE IF EXISTS event_policies
    ALTER COLUMN default_max_waiting SET NOT NULL;
ALTER TABLE IF EXISTS event_policies
    ALTER COLUMN default_call_count SET DEFAULT 5;
ALTER TABLE IF EXISTS event_policies
    ALTER COLUMN default_call_count SET NOT NULL;
ALTER TABLE IF EXISTS event_policies
    ALTER COLUMN default_call_ttl SET DEFAULT 180;
ALTER TABLE IF EXISTS event_policies
    ALTER COLUMN default_call_ttl SET NOT NULL;
ALTER TABLE IF EXISTS event_policies
    ALTER COLUMN default_defer_limit SET DEFAULT 2;
ALTER TABLE IF EXISTS event_policies
    ALTER COLUMN default_defer_limit SET NOT NULL;

DO $$
BEGIN
    IF EXISTS (
        SELECT 1
        FROM information_schema.tables
        WHERE table_schema = current_schema()
          AND table_name = 'event_policies'
    ) AND NOT EXISTS (
        SELECT 1
        FROM pg_constraint
        WHERE conname = 'uq_event_policies_event'
    ) THEN
        ALTER TABLE event_policies
            ADD CONSTRAINT uq_event_policies_event UNIQUE (event_id);
    END IF;
END $$;

CREATE TABLE IF NOT EXISTS email_verification (
    id BIGSERIAL PRIMARY KEY,
    email VARCHAR(255),
    code VARCHAR(255),
    verified BOOLEAN NOT NULL DEFAULT FALSE
);
```

운영 반영 순서는 아래가 맞습니다.

1. 위 Hotfix SQL을 운영 DB에 먼저 실행
2. 수정된 백엔드를 배포
3. 배포 후 `GET /api/v1/events` 재검증

---

## 6. 최종본 DDL

최종 DDL은 실제 파일인 `src/main/resources/ddl.sql`에 반영했습니다. 이 파일에는:

- 신규 DB 생성용 canonical schema
- 기존 운영 DB 보정용 idempotent hotfix SQL

이 함께 들어 있습니다.

핵심 변경 사항은 아래와 같습니다.

1. `email_verification` 테이블 추가
2. `event_policies`를 `default_*` 컬럼 구조로 변경
3. `event_policies.created_at`, `event_policies.updated_at` 추가
4. `event_policies`에 `UNIQUE(event_id)` 보장
5. `booth_images` 제거
6. 모든 `BaseEntity` 상속 테이블에 대한 `created_at`, `updated_at` 보정 구문 추가

---

## 7. 인프라 동기화 가이드

### 7-1. 지금 실제 효력을 갖는 파일

현재 구조상 실제 효력을 갖는 스키마 파일은 `be/Freeline/src/main/resources/ddl.sql`입니다.

이유:

- `infra/backend/docker-compose.yml`은 DB init SQL을 마운트하지 않습니다.
- 애플리케이션이 시작될 때 `spring.sql.init.mode=always`로 `ddl.sql`을 직접 실행합니다.

즉 현재 아키텍처의 실제 기준 스키마는 `infra`가 아니라 백엔드 리소스 파일입니다.

### 7-2. 하지만 이 구조만으로는 운영 정합성이 보장되지 않음

현재 구조는 초기 부트스트랩에는 쓸 수 있지만 운영 스키마 변경 관리에는 부적합합니다.

- `CREATE TABLE IF NOT EXISTS`는 기존 테이블 변경을 반영하지 못합니다.
- 기존 Postgres 볼륨이 남아 있으면 낡은 스키마가 계속 유지됩니다.
- 결국 엔티티와 DB 스키마가 자연스럽게 드리프트합니다.

### 7-3. 권장 아키텍처 방향

단기:

- 지금 수정한 `ddl.sql`과 Hotfix SQL로 장애를 즉시 복구

중기:

- Flyway 또는 Liquibase 도입
- 버전드 migration으로 스키마 진화 관리

보조 선택지:

- 정말 Docker init SQL을 쓰려면 `infra/db/init.sql`을 만들고
- `infra/backend/docker-compose.yml`에서 `/docker-entrypoint-initdb.d`로 마운트

다만 Docker init SQL은 "빈 볼륨 첫 기동"에서만 효과가 있으므로, 이미 운영 중인 DB 변경 수단으로는 충분하지 않습니다.

정리하면:

- 로컬/개발 초기화 기준: `src/main/resources/ddl.sql`
- 운영 스키마 변경 기준: Flyway/Liquibase migration
- Docker init SQL: 초기 부트스트랩 보조 수단

---

## 8. 이번 작업에서 반영한 파일

- `src/main/resources/ddl.sql`
  - 엔티티 기준으로 재정리
  - 운영 DB용 hotfix SQL 포함
- `docs/answer/answer53.md`
  - 본 보고서 재작성

---

## 9. 검증 결과

실행한 검증:

```bash
./gradlew compileJava
```

결과:

- `BUILD SUCCESSFUL`

제한 사항:

- 실제 운영 Postgres에 직접 접속해 `information_schema.columns`를 조회한 것은 아닙니다.
- 따라서 운영 반영 시에는 Hotfix SQL 실행 후 실제로 `events.created_at`, `events.updated_at`가 생성되었는지 확인해야 합니다.

---

## 10. 최종 판단

이번 장애의 직접 원인은 `events.created_at` 누락이고, 구조적 원인은 다음 세 가지의 조합입니다.

1. 엔티티는 계속 진화했는데
2. 운영 DB는 오래된 볼륨을 그대로 유지했고
3. 현재 초기화 방식은 기존 테이블 변경을 반영하지 못했습니다

즉시 조치는 Hotfix SQL 적용이고, 재발 방지 조치는 migration 체계 도입입니다. 이번에 수정한 `src/main/resources/ddl.sql`은 현재 코드 기준의 정합성을 맞춘 최종본이며, 운영 DB가 이미 생성된 상태에서는 반드시 Hotfix SQL을 먼저 적용해야 합니다.
