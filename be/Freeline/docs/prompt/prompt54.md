# Context
현재 Spring Boot 환경에서 `ddl.sql` 파일을 읽어 초기화(`spring.sql.init.mode=always`)를 진행하는 중, 다음과 같은 에러가 발생하며 애플리케이션 구동 및 CI/CD 배포가 완전히 실패(Fail)했습니다.
`org.postgresql.util.PSQLException: Unterminated dollar quote started at position 3 ... Expected terminating $$`

# Problem
Spring Boot의 `ScriptUtils`는 기본적으로 세미콜론(`;`)을 기준으로 SQL 문을 분리합니다.
당신이 작성해 준 `ddl.sql` 하단의 `DO $$BEGIN ... END$$;` PL/pgSQL 블록 내부에 있는 세미콜론들 때문에 Spring Boot가 쿼리를 중간에 잘못 잘라서 파싱 에러가 발생한 것입니다.
현재 이 에러 때문에 빌드가 터져서 배포 서버에 새로운 버전을 아예 올릴 수가 없는(Deploy Blocked) 심각한 상황입니다. 우리는 무조건 오류 없이 배포 서버에 새 코드를 올려야 합니다.

# Task
빌드와 배포가 오류 없이 완벽하게 이루어지도록 다음 작업을 꼼꼼히 수행하십시오.

**1. `ddl.sql` 정규화 (자동 실행용 - 배포 에러 방지)**
- `src/main/resources/ddl.sql` 파일에서 `DO $$...$$;` 블록을 포함한 하단의 `-- Hotfix for already-created databases` 영역(ALTER TABLE 및 데이터 마이그레이션 구문)을 **완전히 제거**하십시오.
- `ddl.sql`은 스프링부트가 구동될 때 에러 없이 파싱할 수 있도록 순수한 `CREATE TABLE IF NOT EXISTS`, `CREATE INDEX`, 그리고 기본 제약조건 등만 남기십시오.

**2. `hotfix_migration.sql` 별도 파일 생성 (수동 실행용)**
- `ddl.sql`에서 덜어낸 운영 DB용 Hotfix 쿼리들(`ALTER TABLE`, `DO $$...$$;` 마이그레이션 등)을 모아서 `src/main/resources/hotfix_migration.sql` 이라는 완전히 새로운 파일로 작성해 주십시오.
- 이 파일은 Spring Boot가 자동으로 읽지 않으며, 개발자가 운영 DB 도구(DBeaver, psql 등)를 통해 1회성으로 수동 실행할 것이므로 파싱 에러를 걱정할 필요가 없습니다.

# Output Requirements
- 에러 없이 빌드/배포 가능한 깔끔한 최종본 `ddl.sql` 전체 코드
- 데이터베이스 툴에서 수동으로 실행할 `hotfix_migration.sql` 전체 코드
- 팀원들이 헷갈리지 않도록 **"1. hotfix 수동 실행 -> 2. 서버 배포"** 또는 그 역순에 대한 안전한 적용 순서 가이드라인을 제시해 주십시오.
