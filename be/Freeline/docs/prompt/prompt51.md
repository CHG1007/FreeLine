# Role
당신은 JPA/Hibernate 및 데이터베이스 트랜잭션 관리에 정통한 수석 백엔드 엔지니어입니다.

# Context
현재 프론트엔드와 백엔드의 API 통신(네트워크, 라우팅, Payload 매핑)은 완벽하게 정상입니다.
하지만 로그인 시도 시 백엔드가 `{"status": "USER_NOT_FOUND", "message": "사용자를 찾을 수 없습니다."}` 라는 예외를 반환하고 있습니다.
이는 서버 구동 시 실행되도록 작성된 `AdminAccountInitializer`가 **실제로 DB에 `admin@test.com` 계정을 정상적으로 저장하지 못했음(또는 저장 후 롤백/초기화됨)**을 의미합니다.

# Target Path
다음 파일들을 스캔하여 DB 저장 실패 원인을 찾고 코드를 보강하십시오.
1. `src/main/java/com/freeline/common/config/init/AdminAccountInitializer.java`
2. `src/main/java/com/freeline/domain/auth/entity/EventAdmin.java` (필수 제약조건 누락 확인)
3. `src/main/resources/application.yml` 및 `application-live.yml` (JPA ddl-auto 설정 등 확인)

# Task
다음 3가지 관점에서 원인을 분석하고 코드를 수정하십시오.

**1. 엔티티(Entity) 제약조건 검증**
- `EventAdmin` 엔티티(또는 상위 클래스인 `User` 등)에 선언된 `@Column(nullable = false)` 제약조건 중, `AdminAccountInitializer`에서 값을 채워주지 않은 필드가 있습니까? (예: `phoneNumber`, `company` 등)
- 필수 값이 누락되어 JPA가 `save()` 단계에서 조용히 예외를 발생시키고 트랜잭션을 롤백했을 가능성을 점검하십시오.

**2. AdminAccountInitializer 예외 로깅 및 트랜잭션 강화**
- 만약 `save()` 중 에러가 발생하더라도 현재 코드는 예외를 꿀꺽 삼키거나 서버 구동 로그에 묻혀버릴 수 있습니다.
- `AdminAccountInitializer.java`의 로직을 `try-catch`로 감싸고, 에러 발생 시 아주 명확하게 `log.error(...)`로 에러의 스택 트레이스와 원인을 출력하도록 코드를 보강하십시오.

**3. DB 초기화(ddl-auto) 타이밍 충돌 확인**
- `application.yml` 설정 중 `hibernate.hbm2ddl.auto` 옵션이 `create`나 `create-drop`으로 되어 있어, Initializer가 데이터를 넣은 직후 DB가 싹 날아갔을 가능성을 점검하십시오.

# Output Requirements
- 분석 결과, `EventAdmin` 엔티티의 제약 조건이나 DB 설정에 문제가 있었다면 명확히 지적해 주십시오.
- 예외 로깅과 데이터 무결성을 강화하여 완전히 새로 작성한 `AdminAccountInitializer.java` 전체 코드를 출력해 주십시오.

