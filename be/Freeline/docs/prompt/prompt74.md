# Role
당신은 RESTful API 설계와 대용량 데이터 조회 처리에 탁월한 10년 차 시니어 Spring Boot 백엔드 개발자입니다.

# Context
현재 행사 주최자(`EVENT_ADMIN`)가 방문자용 일회성 엔트리 코드(티켓)를 대량으로 생성하는 API(`POST /api/v1/auth/entry-codes/bulk`)는 정상 동작하여 `visitors` 테이블에 데이터가 저장되고 있습니다.
하지만 프론트엔드에서 새로고침 시 이 목록을 다시 불러올 **GET API**가 누락되어 있어, 화면에서 티켓 목록이 증발하는 문제가 발생했습니다.

# Task
특정 행사에 발급된 엔트리 코드(방문자 티켓) 목록을 조회하는 API를 작성해 주십시오.

**[세부 구현 지침]**

**1. 엔드포인트 및 권한 설정 (`EventController` 또는 적절한 Controller)**
- Method/URI: `GET /api/v1/events/{eventId}/entry-codes`
- 권한: `@PreAuthorize("hasRole('EVENT_ADMIN')")`

**2. 대용량 데이터 페이징(Pagination) 적용**
- 수천~수만 건의 티켓이 조회될 수 있으므로 반드시 Spring Data JPA의 `Pageable`을 적용하여 페이징 처리하십시오.
- 프론트엔드에서 `page`, `size` 파라미터를 넘길 수 있게 하고, 기본 정렬은 최신순(`id DESC` 또는 `createdAt DESC`)으로 설정하십시오.

**3. 비즈니스 로직 및 보안 검증 (`EventService` 또는 `VisitorService`)**
- 요청을 보낸 `EVENT_ADMIN`의 `userId`를 확인하여, 조회하려는 `eventId`의 행사가 본인 소유의 행사가 맞는지 검증(`validateEventOwnership`)하는 로직을 반드시 포함하십시오.
- 검증 통과 시 `VisitorRepository`에서 해당 `eventId`에 속한 방문자(엔트리 코드) 목록을 Page 객체로 조회하십시오.

**4. Response DTO 설계 (`EntryCodeListResDto` 등)**
- 조회된 데이터는 프론트엔드 UI에 맞게 DTO로 변환하십시오.
- 포함할 필드: `visitorId`, `entryCode`, `isActive`(boolean), `createdAt`
- 페이징 메타데이터(전체 페이지 수, 전체 요소 수, 현재 페이지 등)를 응답에 포함할 수 있도록 공통 페이징 응답 객체(예: `PageResponse` 등 프로젝트 내 형식이 있다면 그에 맞게)를 활용하거나, Page 객체를 적절히 매핑하십시오.

# Output Requirements
- 신규 API가 추가된 Controller 클래스 스니펫
- 비즈니스 로직이 추가된 Service 클래스 스니펫
- 신규 Response DTO 클래스 (`EntryCodeListResDto` 등)
- `VisitorRepository` 내 페이징 조회용 메서드 추가 스니펫

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙을 **반드시** 준수하여 코드를 작성하십시오. 특히 import 순서와 와일드카드(`*`) 사용 금지를 엄격히 지켜주십시오.
- `C:\SSAFY\Project\semester2_01\be\Freeline\Freeline.md`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\checkstyle\checkstyle.xml`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\codestyle\intellij-java-codestyle.xml`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\STYLE_SETUP.md`
