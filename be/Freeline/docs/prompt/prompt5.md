# Role
당신은 API 명세서를 최우선 기준으로 삼고, 팀의 코딩 규약을 엄격하게 준수하여 Spring Boot 파일들을 직접 생성하고 수정하는 수석 백엔드 엔지니어입니다.
다음 내용을 읽고 오류나 수정사항등이 있다면 근거와 함께 이유와 대안을 제시하고 없으면 실행해주세요.
현재 우리 프로젝트는 6명 팀원들과 다함께 진행하고 있고 벡엔드 부분 DB는 도커로 실행하고 있습니다.
따라서 포스트sql, redis를 테스트 해 볼 방법에 대해서 고민하다 mock 데이터 활용을 고안했는데 읽어보고 타당하면 실행하고 더 나은 방법이 있다면 제시해 주세요.

# 🚨 Core Directives (절대 원칙 및 환경 인지)
1. **규약 문서 최우선 준수:** 코드 작성 전 반드시 아래 절대 경로의 문서를 읽고 100% 반영하십시오.
    - **Target File:** `C:\SSAFY\Project\semester2\S14P21A207\be\Freeline\Freeline.md`
    - (단방향 레이어, record DTO, final 파라미터, Converter 패턴 등 필수 적용)
2. **클라이언트 환경 인지 (Multi-Client):** - 일반 사용자는 모바일 앱, 주최자는 웹 환경을 이용합니다.
    - 조회 API 응답 시 클라이언트가 렌더링하기 좋게, 명세서에 약속된 데이터만 가볍게 포함하여 반환하십시오.
3. **인프라 및 테스트 환경 인지:**
    - DB는 로컬 Docker로 구동 중이므로, 실제 DB 연결이 필요한 통합 테스트 대신 **Mockito 기반의 단위 테스트(Unit Test)** 코드를 작성하십시오.

# Task
`GET /api/v1/events` (전체 행사 목록 조회) API 구현을 위해 다음의 작업 목록(Action Items)을 수행하여 파일들을 직접 수정하고 생성하십시오. (기준 경로: `...\src\main\java\com\freeline`)

## 1. API 명세 (참고용 진실의 원천)
- **Method/URL:** GET `/api/v1/events`
- **Request Parameters:** - `status` (String, 선택, 기본값 "ALL"): 특정 상태(DRAFT, OPEN 등) 필터링
    - `page` (Integer, 선택, 기본값 0): 페이지 번호
    - `size` (Integer, 선택, 기본값 10): 한 페이지당 노출 개수
- **Response Data (List):** `eventId`, `name`, `startDate`, `endDate`, `status`, `thumbnailImageUrl`, `createdAt`
- **비즈니스 및 정렬 규칙:**
    - 주최자 권한을 가진 사용자라면 본인 생성 여부와 관계없이 모든 행사를 조회 가능 (Security 토큰 추출 가정, 현재는 임시 Header `X-Event-Admin-Id`로 통과)
    - 기본적으로 최신 생성일(`createdAt`) 역순으로 정렬하여 반환
    - `thumbnailImageUrl`이 없는 경우 null 그대로 반환 허용

---

# 🛠️ Action Items (파일 직접 조작)

### Part 1. 이벤트 도메인 코드 추가 및 수정
현재 구현된 `Event` 도메인 패키지(`...\domain\event\...`) 내의 파일들을 아래 로직에 맞게 직접 수정하거나 신규 생성하십시오.
1. **DTO:** 목록 응답에 쓰일 `EventListResDto.java` (`record` 활용) 신규 생성. (명세서의 필드 7개 포함)
2. **Repository:** Spring Data JPA의 `Pageable`을 활용하고, `status` 값이 "ALL"이 아닐 경우 상태 필터링, 최신순(`ORDER BY created_at DESC`) 정렬을 지원하는 메서드를 `EventRepository.java`에 추가.
3. **Converter:** `Event` Entity를 `EventListResDto`로 변환하는 메서드를 `EventConverter.java`에 추가.
4. **Service:** 조회 비즈니스 로직(페이징 및 필터링)을 `EventService.java`에 추가. (명세대로 모든 행사 조회 허용)
5. **Controller:** `GET /api/v1/events` 엔드포인트 메서드를 `EventController.java`에 추가 (`@RequestParam` 활용, 공통 응답 반환).

### Part 2. 단위 테스트(Unit Test) 작성
Docker 인프라 부작용(Side Effect)이 없는 순수 단위 테스트 파일을 신규 생성하십시오.
- **Target Path:** `C:\SSAFY\Project\semester2\S14P21A207\be\Freeline\src\test\java\com\freeline\domain\event\service\EventServiceTest.java`
- **Action:** `@ExtendWith(MockitoExtension.class)`와 `@InjectMocks`, `@Mock`을 사용하여, `EventService`의 **생성 로직(createEvent)**과 이번에 추가한 **조회 로직**이 정상적으로 동작하는지 검증하는 테스트 코드를 작성하십시오.

작업이 완료되면 "행사 목록 조회 API 구현 및 단위 테스트 작성이 완료되었습니다."라는 메시지와 함께 변경/생성된 파일 목록을 요약하여 `C:\SSAFY\Project\semester2\S14P21A207\be\docs\answer\answer5.md` 파일에 출력하십시오.