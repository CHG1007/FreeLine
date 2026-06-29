## 🔍 크로스 도메인 코드 컨벤션 점검 보고서

이번 점검은 현재 저장소의 `Queue(Waiting)` 관련 소스 코드를 기준으로 수행했다. 현재 워크트리에는 `Waiting` 도메인 소스의 미커밋 변경은 없고 `docs/`, `.gitignore`만 변경되어 있으므로, 리뷰 대상은 현재 반영되어 있는 `WaitingController`, `WaitingService`, `BoothWaiting`, `WaitingException`, 응답 DTO와 공통 예외 처리기/타 도메인 컨트롤러 비교 결과다.

### 1. 응답 포맷 일관성
- `WaitingController`의 반환 방식은 공통 응답 래퍼 패턴과 잘 맞는다. 생성은 `ResponseUtils.created(...)`, 조회/제어는 `ResponseUtils.ok(...)`, 삭제성 동작은 `ResponseUtils.ok(null)`로 반환하고 있어 `BoothController`, `EventController`, `QrController`와 동일한 패턴을 따른다.
- 특히 `DELETE /waitings/{waitingId}`가 `ResponseUtils.ok(null)`을 쓰는 방식은 `BoothController.deleteBooth()`와 같은 형태라서 응답 envelope 측면의 이질감은 없다.
- `Waiting` 응답 DTO들은 모두 `@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)`를 적용하고 있어 도메인 내부에서는 매우 일관적이다. `waiting_id`, `current_rank`, `visitor_queue_status`, `remaining_postpone_count`처럼 프론트가 예상 가능한 snake_case로 통일되어 있다.
- 다만 프로젝트 전체 기준으로 보면 이 부분은 “완벽히 동일”하지는 않다. `BoothCreateResDto`, `BoothQueueEntryResDto`, `EventResDto`, `EventDeleteResDto`, `QrScanResDto` 등 다수의 기존 응답 DTO는 `@JsonNaming` 없이 camelCase 필드명을 그대로 노출한다. 반면 `EventDashboardResDto`, `EventPolicyResDto`, 그리고 `Waiting` 응답 DTO는 snake_case다.
- 즉, `Waiting` 도메인만 따로 이상한 것은 아니지만, “프로젝트 전체가 snake_case 표준으로 정리되어 있다”라고 말할 수는 없다. `Waiting`은 내부 일관성은 높지만, 타 도메인 다수와는 키 스타일이 다르다.
- 시간 필드 형식도 완전한 단일 표준은 아니다. `EventResDto`처럼 `@JsonFormat("yyyy-MM-dd HH:mm:ss")`를 명시한 DTO가 있는 반면, `WaitingExitResDto`, `QrScanResDto`, `BoothQrResDto`처럼 `LocalDateTime`을 별도 포맷 없이 노출하는 DTO도 있다. 따라서 `WaitingExitResDto.exitedAt`은 “기존 프로젝트와 충돌한다”기보다는, 기존 프로젝트 자체의 시간 포맷 컨벤션이 혼재된 상태를 그대로 답습하고 있다고 보는 편이 맞다.

### 2. Entity 연관관계 및 DB 안정성
- `BoothWaiting`은 `boothId`, `visitorId`를 스칼라 FK 컬럼으로 직접 들고 있고, 동시에 `Booth`, `Visitor`에 대해 `@ManyToOne(fetch = FetchType.LAZY)` + `insertable = false, updatable = false` 읽기 전용 연관을 둔다. 이 방식은 현재 프로젝트 구조와 잘 맞는다.
- 이 설계의 장점은 명확하다. 쓰기 로직은 FK 숫자 컬럼만 직접 다루고, 조회가 필요할 때만 연관 엔티티를 LAZY 로딩한다. 따라서 연관 엔티티를 저장/수정 경로에 억지로 끌어들이지 않아도 되고, FK 쓰기 충돌도 피할 수 있다.
- `cascade`, `orphanRemoval` 같은 공격적인 설정이 없고, `BoothWaiting` 쪽에서 `Booth`나 `Visitor` 생명주기를 건드리지 않으므로 안정성은 높다.
- 다만 `WaitingService.getMyWaitings()`는 `findAllByVisitorIdAndStatusInOrderByRequestedAtAsc(...)`로 `BoothWaiting` 목록을 가져온 뒤, `WaitingConverter.toVisitorWaitingResDto(...)`에서 `waiting.getBooth().getName()`을 접근한다. 이 경로는 fetch join이 없기 때문에 잠재적으로 N+1 쿼리를 만들 수 있다.
- 현재는 활성 대기 개수가 최대 3개로 제한되어 있어 실제 성능 영향은 작다. 그래서 현 시점에서는 치명적 문제는 아니지만, 정책이 바뀌어 활성 대기 수 제한이 늘어나거나 관리자 화면에서 대량 조회를 재사용하게 되면 위험이 커진다.
- `Visitor` 연관관계는 현재 `Waiting` 도메인 로직에서 직접 활용하지 않으므로 즉시 문제를 일으키지는 않는다. 오히려 지금은 `booth` 연관만 실질적으로 조회용으로 쓰이고 있다.

### 3. 예외 처리 패턴
- `WaitingException`은 `BusinessException`을 상속하고, `GlobalExceptionHandler`는 `BusinessException`을 단일 진입점으로 처리한다. 이 구조는 `BoothException`, `EventException`과 완전히 동일하다.
- 따라서 `WaitingException`을 새로 추가한 방식 자체는 글로벌 예외 처리 컨벤션과 정확히 일치한다. 별도 핸들러 추가 없이도 `ErrorCode`의 HTTP status와 메시지가 공통 포맷으로 래핑된다.
- `ErrorCode`에 추가한 제어 관련 코드들도 기존 `B-xxx` 구간을 이어받아 배치되어 있어 enum 구조상 이질감은 없다. 현재 프로젝트에서 `BoothWaiting`, `WaitingStatus`, `VisitorQueueStatus`가 모두 `booth` 도메인 패키지 아래에 있기 때문에, `B-xxx`를 재사용한 것도 현재 구조에서는 이해 가능한 선택이다.
- 다만 한 가지는 기존 도메인 패턴과 완전히 같지는 않다. `Booth`는 `BOOTH_NOT_FOUND`, `Event`는 `EVENT_NOT_FOUND`처럼 리소스별 not-found 코드를 갖고 있는데, `WaitingService.getWaitingEntity()`는 대기 건 조회 실패 시 `ErrorCode.NOT_FOUND` 공통 코드를 사용한다.
- 이 선택은 예외 처리기와는 호환되지만, 도메인 메시지 체계 관점에서는 타 도메인보다 구체성이 낮다. 프론트엔드가 에러 코드를 기준으로 분기하거나, 운영 로그에서 어떤 리소스가 없었는지 즉시 구분하려 할 때는 아쉬움이 남는다.

### 4. 아키텍처 및 네이밍 구조
- `waiting/controller`, `waiting/service`, `waiting/converter`, `waiting/dto/response`, `waiting/exception` 구조는 다른 도메인과 매우 유사하다. `Event`, `Booth`, `Qr`도 같은 식으로 컨트롤러-서비스-DTO-컨버터-예외를 분리하고 있어서 사용감은 자연스럽다.
- `WaitingController`, `WaitingService`, `WaitingConverter`, `WaitingException` 같은 이름도 타 도메인 네이밍과 잘 맞는다. 이 부분은 이질감이 거의 없다.
- `WaitingController`의 클래스 레벨 경로가 `/api/v1`이고, 메서드별로 `/booths/{boothId}/waitings`, `/visitors/me/waitings`, `/waitings/{waitingId}`를 섞어 쓰는 것도 명세상 자연스럽다. `Waiting` 기능은 단일 리소스 경로로 묶기보다 부스/방문자/대기 리소스를 가로지르기 때문에, 이 자체를 구조 위반이라고 보기는 어렵다.
- 다만 도메인 소유권 관점에서는 경계가 완전히 깔끔하지는 않다. `Waiting` 유스케이스는 `waiting` 패키지 아래에 있는데, 핵심 엔티티(`BoothWaiting`)와 repository(`BoothWaitingRepository`)는 `booth` 패키지에 있다.
- 이 패턴은 현재 프로젝트 전반에서 어느 정도 허용되고 있다. 예를 들어 `QrService`도 `BoothWaitingRepository`와 `BoothPolicyRepository`를 직접 사용한다. 그래서 “현재 코드베이스와 호환되지 않는다”는 수준은 아니다.
- 그러나 장기적으로 보면 `Waiting` 도메인이 독립 기능으로 더 커질수록 `waiting` 패키지의 서비스가 `booth` 패키지의 엔티티/리포지토리에 의존하는 구조는 결합도를 높인다. 지금은 작동하지만, 향후 유지보수 시에는 경계가 흐려질 수 있다.

### 🚨 주의 요망 (Warnings / Action Items)
- `Waiting` 응답 DTO는 전부 snake_case인데, `Booth`/`Goods`/다수 `Event`/`QR` 응답 DTO는 camelCase를 그대로 쓰고 있다. 현재 프로젝트의 API 응답 키 컨벤션이 전역적으로 통일되어 있지 않으므로, 프론트엔드에서 “도메인마다 키 스타일이 다를 수 있다”는 점을 명시적으로 알고 있어야 한다. 가능하면 전 프로젝트 기준으로 snake_case 또는 camelCase 한쪽으로 통일하는 것이 안전하다.
- `WaitingService.getMyWaitings()`는 `BoothWaiting` 목록 조회 후 `waiting.getBooth().getName()`을 접근하므로 잠재적 N+1 위험이 있다. 현재는 활성 대기 최대 3건 제한 덕분에 영향이 작지만, 정책이 바뀌면 바로 표면화될 수 있다. 필요 시 fetch join, `@EntityGraph`, projection DTO 방식으로 정리하는 것이 좋다.
- 대기 건 미존재 시 `ErrorCode.NOT_FOUND` 공통 코드를 쓰는 점은 글로벌 예외 처리와는 호환되지만, `BOOTH_NOT_FOUND`, `EVENT_NOT_FOUND`처럼 리소스별 에러 코드를 쓰는 기존 패턴과는 완전히 같지 않다. 프론트나 운영 로그에서 리소스 식별이 중요하다면 `WAITING_NOT_FOUND` 성격의 구체 코드 분리를 고려할 만하다.
- 아키텍처 상 큰 충돌은 없지만, `Waiting` 유스케이스가 `booth` 패키지의 엔티티/리포지토리에 기대고 있는 구조는 중장기적으로 결합도를 높인다. 현재는 프로젝트 전체가 이런 구조를 일부 공유하고 있어 허용 가능하나, `Waiting` 기능이 더 커진다면 도메인 경계 재정의가 필요할 수 있다.

종합하면, `Queue(Waiting)` 코드는 현재 프로젝트에 “대체로 잘 들어맞는 구현”이다. 공통 응답 래퍼, 예외 처리기, 서비스/컨버터 분리 방식은 타 도메인과 호환된다. 다만 “완벽하게 동일한 컨벤션”이라고 말하려면 아직 부족한 부분이 있고, 가장 눈에 띄는 포인트는 응답 키 naming 혼재, `BoothWaiting` 조회 시 잠재적 N+1, 그리고 `NOT_FOUND`의 도메인 구체성 부족이다.
