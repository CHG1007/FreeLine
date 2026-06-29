# Role
당신은 백엔드(Spring Boot/JPA) 아키텍처와 인프라(Docker/DB) 설정 간의 정합성을 완벽하게 맞추는 수석 데브옵스(DevOps) 및 DBA입니다.

# Context
현재 프로젝트는 `be`, `fe`, `infra` 폴더가 한 저장소에 있는 모노레포(Monorepo) 구조입니다.
운영 서버에서 `GET /api/v1/events` API 호출 시 `ERROR: column ep1_0.created_at does not exist` (ErrorCode: 42703) 에러가 발생했습니다.
이는 백엔드 JPA Entity(특히 `BaseEntity`를 상속받는 엔티티들)와 **실제 배포 서버의 DB 스키마 간에 심각한 불일치(Mismatch)**가 존재한다는 뜻입니다.
우리는 단순히 백엔드 코드만 보는 것이 아니라, `infra` 폴더의 배포 설정까지 확인하여 "실제 운영 DB가 어떤 DDL로 뼈대를 세우고 있는지" 근본 원인을 찾고 고쳐야 합니다.

# Target Path
다음 경로의 파일들을 교차 검증하십시오.
**1. [Backend (`be` 폴더)] - JPA Entity 스펙 확인**
- `be/Freeline/src/main/java/com/freeline/common/entity/BaseEntity.java` (공통 생성/수정일자 필드 확인)
- `be/Freeline/src/main/java/com/freeline/domain/**/entity/*.java` (모든 엔티티 전수 조사)
- `be/Freeline/src/main/resources/ddl.sql` (백엔드 측 초기화 스크립트)

**2. [Infra (`infra` 폴더)] - 실제 운영 DB 초기화 스펙 확인**
- `infra/backend/docker-compose.yml` 또는 DB 관련 설정 파일 (DB 컨테이너가 뜰 때 어떤 init.sql을 참조하는지)
- `infra/db` 또는 `infra/scripts` 폴더 내의 DB 초기화 DDL 스크립트

# Task
다음 3단계로 작업을 수행하십시오.

**1. 엔티티(Entity) vs 운영 DDL 전수 스캔**
- 모든 `@Entity` 클래스를 분석하여 실제 DB에 생성되어야 할 모든 컬럼(이름, 타입, 제약조건)을 도출하십시오.
- `be/resources/ddl.sql` 혹은 `infra` 폴더 내의 배포용 DB 초기화 스크립트와 비교하여, `created_at`, `updated_at` 등 **현재 누락되어 있는 모든 컬럼과 테이블을 100% 식별**하십시오.

**2. 운영 DB 즉시 복구용 `ALTER TABLE` 쿼리 생성**
- 현재 데이터가 들어있는 운영 DB를 날리지 않고, 에러를 즉시 해결할 수 있도록 누락된 컬럼들을 추가하는 `ALTER TABLE` SQL 문들을 빠짐없이 작성하십시오.

**3. 통합 `ddl.sql` (최종본) 재작성 및 인프라 동기화 가이드**
- 모든 누락된 컬럼이 반영된 완벽한 `ddl.sql` (또는 `init.sql`) 전체 코드를 제공하십시오.
- 이 파일이 백엔드 폴더에만 있어야 하는지, 아니면 `infra` 폴더의 도커 볼륨(Volume) 마운트를 통해 DB 컨테이너에 직접 주입되어야 하는지 올바른 아키텍처 방향을 제시하십시오.

# Output Requirements
- **[누락 리포트]**: 어느 테이블에 어떤 컬럼이 빠져있었는지 목록화.
- **[운영 DB Hotfix 쿼리]**: 복붙해서 바로 실행할 수 있는 `ALTER TABLE` 모음.
- **[최종본 DDL]**: 완벽하게 동기화된 전체 DB 생성 스크립트 코드 블록.
