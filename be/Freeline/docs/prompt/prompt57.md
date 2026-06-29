# Context
프론트엔드에서 행사 등록(`POST /api/v1/events`) 시, 이미지를 첨부하지 않으면 정상적으로 생성됩니다.
하지만 이미지를 첨부하여 요청하면 다음과 같은 에러가 연달아 발생하며 생성이 실패합니다.
1. `413 Request Entity Too Large` (업로드 용량 제한)
2. `409 Conflict` (재요청 시 발생하는 중복/무결성 에러)

현재 최신 `ddl.sql`의 `events` 테이블에는 `thumbnail_image_url VARCHAR(500)` 컬럼이 존재합니다. 하지만 백엔드 자바 코드(Entity, DTO)에서 이 컬럼을 누락했거나 매핑 처리가 잘못되어 파일 업로드 로직이 꼬였을 가능성이 매우 높습니다.

# Task
백엔드 및 인프라 코드를 전수 분석하여 다음 3가지를 완벽하게 해결해 주십시오.

**1. DB 컬럼과 Entity/DTO 매핑 점검 (핵심)**
- `Event` 엔티티와 행사 생성 DTO(`EventCreateReqDto` 등)에 `thumbnailImageUrl` 필드가 정상적으로 존재하고 매핑되어 있는지 확인하십시오.
- 이미지를 S3 또는 로컬에 업로드한 뒤, 반환된 URL 문자열이 `Event` 객체의 `thumbnailImageUrl` 필드에 정확히 `save` 되도록 비즈니스 로직(`EventService`)을 수정해 주십시오.

**2. 파일 업로드 용량 제한 상향 (413 에러 해결)**
- 프론트엔드 정책(최대 10MB)에 맞추어 서버가 큰 파일을 받을 수 있도록 설정하십시오.
- **Spring Boot:** `application.yml` (및 live 프로파일)에서 `spring.servlet.multipart.max-file-size` 및 `max-request-size`를 `15MB` 이상으로 상향하는 코드를 제시하십시오.
- **Nginx (인프라):** `nginx.conf` 등 프록시 설정에서 `client_max_body_size`를 `15M` 이상으로 상향하는 코드를 제시하십시오.

**3. 트랜잭션 롤백 보장 (409 에러 해결)**
- 413 에러나 파일 업로드 실패 예외가 터졌을 때, 이미 DB에 행사 텍스트 정보가 부분적으로 `INSERT` 된 상태(Dirty State)로 남아있어 409 충돌이 발생하고 있습니다.
- `EventService`의 생성 메서드에 `@Transactional`이 올바르게 걸려있어, **파일 업로드가 실패하면 DB 삽입도 완벽하게 롤백(Rollback)** 되도록 구조를 개선해 주십시오.

# Output Requirements
- Entity 및 DTO에 추가/수정되어야 할 코드 스니펫
- `EventService`의 이미지 업로드 및 트랜잭션 적용 메서드 코드 스니펫
- `application.yml`과 `nginx.conf`의 수정 사항
- 현재 백엔드가 이미지를 어디에(S3 or 로컬) 저장하도록 짜여 있는지 분석 결과 요약

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙과 첨부된 참조 파일의 스타일을 **반드시** 준수하여 코드를 작성하십시오. 특히 기존 프로젝트의 Error 응답 규격과 일관성을 유지하십시오.
[checkstyle.xml](../../config/checkstyle/checkstyle.xml)
[intellij-java-codestyle.xml](../../config/codestyle/intellij-java-codestyle.xml)
[STYLE_SETUP.md](../../config/STYLE_SETUP.md)
[Freeline.md](../../Freeline.md)


