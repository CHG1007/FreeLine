# Context
현재 전체 행사 목록 조회 API(`GET /api/v1/events`)가 시스템에 등록된 '모든' 행사를 반환하고 있습니다.
비즈니스 요구사항이 변경되어, JWT 인증 토큰을 기반으로 **'해당 관리자(eventAdminId)가 직접 생성한 행사 목록'**만 조회되도록 로직을 수정해야 합니다. (프론트엔드는 기존 스펙을 유지합니다.)

# Task
`EventController`, `EventService`, `EventRepository` 3개의 파일을 수정하여 관리자별 조회 필터를 적용해 주십시오.

**[세부 지침]**
1. **EventController.java:**
    - `getEvents` 메서드에서 `Authentication authentication` 매개변수를 다시 복구하십시오. (이전에 미사용으로 삭제했던 부분 복구)
    - `extractId(authentication)`를 통해 `eventAdminId`를 추출하고, 이를 `eventService.getEvents(...)`의 첫 번째 인자로 전달하십시오.

2. **EventRepository.java:**
    - Spring Data JPA 규칙에 맞춰 다음 두 메서드를 추가하십시오.
    - `Page<Event> findAllByEventAdminId(Long eventAdminId, Pageable pageable);`
    - `Page<Event> findAllByEventAdminIdAndStatus(Long eventAdminId, EventStatus status, Pageable pageable);`

3. **EventService.java:**
    - `getEvents` 메서드 시그니처에 `Long eventAdminId`를 추가하십시오.
    - `status`가 "ALL"일 경우 `eventRepository.findAllByEventAdminId(...)`를 호출하도록 변경하십시오.
    - 특정 `status`가 주어졌을 경우 `eventRepository.findAllByEventAdminIdAndStatus(...)`를 호출하도록 변경하십시오.

# Output Requirements
- 수정된 `EventRepository.java`, `EventService.java`, `EventController.java` 의 관련 메서드 및 선언부 코드 스니펫

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙을 **반드시** 준수하여 코드를 작성하십시오. 특히 import 순서와 와일드카드 사용 금지를 엄격히 지켜주십시오.
[STYLE_SETUP.md](../../config/STYLE_SETUP.md)
[intellij-java-codestyle.xml](../../config/codestyle/intellij-java-codestyle.xml)
[checkstyle.xml](../../config/checkstyle/checkstyle.xml)
[Freeline.md](../../Freeline.md)
