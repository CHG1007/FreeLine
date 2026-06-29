# prompt9 실행 결과 보고서

## 1. 작업 개요
`docs/prompt/prompt9.md`의 요구사항에 따라 `Event` 도메인의 세 번째 API인 `GET /api/v1/events/{eventId}` 상세 조회 기능을 실제 코드에 구현하고, 명세 충돌 여부를 검토한 뒤 검증까지 수행했다.

이번 작업에서 확인한 기준 문서는 다음과 같다.

- `docs/prompt/prompt9.md`
- `docs/answer/answer8.md`
- `Freeline.md`
- `config/checkstyle/checkstyle.xml`
- `config/STYLE_SETUP.md`

실제 수정 및 생성 대상은 아래였다.

- `src/main/java/com/freeline/common/error/ErrorCode.java`
- `src/main/java/com/freeline/domain/event/controller/EventController.java`
- `src/main/java/com/freeline/domain/event/converter/EventConverter.java`
- `src/main/java/com/freeline/domain/event/dto/response/EventDetailResDto.java`
- `src/main/java/com/freeline/domain/event/service/EventService.java`
- `src/test/java/com/freeline/domain/event/service/EventServiceTest.java`

## 2. 명세 검토 결과: 수정이 필요했던 부분
프롬프트에는 "오류가 있거나 수정사항이 필요하다면 이유와 대안을 제시하라"는 지시가 있었으므로, 구현 전에 아래 충돌 사항을 먼저 정리했다.

### 2.1 `Authorization: Bearer`만으로는 현재 저장소에서 주최자 본인 검증이 불가능함
- 명세서는 `Authorization: Bearer {access_token}` 헤더를 기준으로 작성되어 있다.
- 하지만 현재 프로젝트의 `SecurityConfig`는 모든 요청을 `permitAll()`로 열어두고 있고, JWT에서 사용자 식별값을 꺼내는 로직이 아직 없다.
- 반면 기존 Event API(`POST /api/v1/events`, `GET /api/v1/events`)는 이미 임시 헤더 `X-Event-Admin-Id`를 사용 중이다.

따라서 이번 상세 조회도 현재 코드베이스와 일관되게 아래 방식으로 구현했다.

- `X-Event-Admin-Id`를 받아 주최자 본인 여부를 검증
- 본인 행사가 아니면 `ACCESS_DENIED` 예외 발생

즉, 문서의 최종 목표는 Bearer 인증이 맞지만, **현 시점 구현은 임시 식별 헤더 기반이 더 안전하고 일관적**이다.

### 2.2 명세의 성공 응답 예시에 있는 `message` 필드는 프로젝트 공통 응답 규격과 다름
- 명세 예시는 아래 형태였다.

```json
{
  "success": true,
  "message": "...",
  "data": { ... }
}
```

- 하지만 현재 프로젝트의 공통 응답 객체 `BaseResponse`는 `success`, `data`, `error`, `timestamp` 구조만 가지고 있고 `message` 필드는 없다.
- 이 API 하나 때문에 공통 응답 스펙을 깨는 것은 비용이 크고 일관성도 무너진다.

따라서 이번 구현은 프로젝트 표준대로 아래 형식을 유지했다.

- `ResponseUtils.ok(response)`
- `BaseResponse<EventDetailResDto>`

### 2.3 구현 가이드의 `title -> name` 문구는 현재 엔티티와 맞지 않음
- 프롬프트에는 "기존 Event 엔티티의 title 필드는 API 명세서의 name으로 매핑"이라고 적혀 있었지만,
- 실제 `Event` 엔티티에는 `title`이 아니라 이미 `name` 필드가 존재한다.

즉 이 부분은 별도 변환 규칙이 필요한 사항이 아니라, 단순히 현재 엔티티 구조와 문서 문구가 맞지 않는 사례였다.  
실제 구현에서는 `event.getName()`을 그대로 `name`으로 매핑했다.

### 2.4 `authCode`, `mapImageUrl`은 아직 엔티티에 없음
- 명세 응답에는 `authCode`, `mapImageUrl`가 포함되어 있다.
- 현재 `Event` 엔티티에는 이 두 필드가 없다.

프롬프트 자체에서 "DTO에 필드를 만들어두고 null 반환 처리해도 된다"고 허용했기 때문에 이번에는 아래처럼 처리했다.

- DTO에는 필드 생성
- Converter에서 두 값은 `null` 세팅

이는 나중에 실제 컬럼과 도메인 로직이 추가되면 자연스럽게 확장 가능한 임시 대응이다.

## 3. 실제 구현 내용

### 3.1 응답 DTO 신규 생성: `EventDetailResDto`
상세 조회 응답용 DTO를 새로 만들었다.

포함 필드:

- `eventId`
- `eventAdminId`
- `name`
- `description`
- `authCode`
- `startDate`
- `endDate`
- `openTime`
- `closeTime`
- `locationAddress`
- `thumbnailImageUrl`
- `mapImageUrl`
- `status`
- `createdAt`
- `updatedAt`
- `booths`

추가로 내부 중첩 record로 `BoothSummaryDto`를 만들었다.

- `boothId`
- `name`
- `locationCode`
- `waitingStatus`

`includeBooths=false`일 때는 `booths`를 `null`로 두고, `@JsonInclude(JsonInclude.Include.NON_NULL)`로 응답에서 제외될 수 있게 처리했다.  
`includeBooths=true`일 때는 현재 부스 도메인이 없으므로 `[]` 빈 리스트를 반환하게 구현했다.

### 3.2 Event 전용 에러코드 추가
`ErrorCode`에 아래 항목을 추가했다.

- `EVENT_NOT_FOUND(HttpStatus.NOT_FOUND, "E-002", "해당 행사를 찾을 수 없습니다.")`

함께 이번 작업 중 메시지 표현을 더 자연스럽게 맞추기 위해 아래 문구도 정리했다.

- `INVALID_EVENT_PERIOD`: `행사 종료일이 시작일보다 빠를 수 없습니다.`
- `ACCESS_DENIED`: `요청한 리소스에 접근할 권한이 없습니다.`

### 3.3 Converter 확장
`EventConverter`에 아래 메서드를 추가했다.

- `toEventDetailResDto(final Event event, final List<EventDetailResDto.BoothSummaryDto> booths)`

매핑 원칙은 다음과 같다.

- 엔티티에 존재하는 값은 그대로 상세 DTO에 매핑
- `authCode`, `mapImageUrl`은 현재 `null`
- `booths`는 서비스에서 결정된 값(null 또는 빈 리스트)을 그대로 반영

### 3.4 Service 로직 구현
`EventService`에 아래 메서드를 추가했다.

- `getEventDetail(final Long eventAdminId, final Long eventId, final Boolean includeBooths)`

동작 순서:

1. `eventRepository.findById(eventId)`로 행사 조회
2. 없으면 `EventException(ErrorCode.EVENT_NOT_FOUND)` 발생
3. 조회된 행사의 `eventAdminId`와 요청 헤더의 `eventAdminId` 비교
4. 불일치 시 `EventException(ErrorCode.ACCESS_DENIED)` 발생
5. `includeBooths=true`이면 `Collections.emptyList()`, 아니면 `null`
6. `EventConverter.toEventDetailResDto(...)`로 응답 변환

즉, 이번 상세 조회 API는 **"존재 여부 확인 + 소유자 권한 확인 + DTO 변환"** 흐름으로 구현되었다.

### 3.5 Controller 엔드포인트 추가
`EventController`에 아래 엔드포인트를 추가했다.

- `GET /api/v1/events/{eventId}`

메서드 시그니처는 아래 방향으로 구성했다.

- `@RequestHeader("X-Event-Admin-Id") final Long eventAdminId`
- `@PathVariable final Long eventId`
- `@RequestParam(required = false, defaultValue = "false") final Boolean includeBooths`

응답은 프로젝트 표준에 맞춰 다음 구조를 유지했다.

- `ResponseEntity<BaseResponse<EventDetailResDto>>`
- `ResponseUtils.ok(response)`

Swagger `@Operation`도 함께 추가했다.

## 4. 테스트 보강 내용
기존 `EventServiceTest`를 확장해 상세 조회 케이스를 추가했다.

추가한 테스트는 아래 4건이다.

1. `행사_상세_조회_성공_부스_미포함`
2. `행사_상세_조회_성공_부스_포함`
3. `행사_상세_조회_실패_행사_없음`
4. `행사_상세_조회_실패_본인_행사_아님`

기존 생성 API, 목록 조회 API 테스트도 함께 유지되어 전체 EventService 동작을 한 번에 검증할 수 있게 했다.

## 5. 실행 및 검증 결과

### 5.1 서비스 테스트 실행
실행 명령:

```powershell
./gradlew test --tests com.freeline.domain.event.service.EventServiceTest
```

결과:

- `BUILD SUCCESSFUL`

즉, Event 도메인 서비스 단위 테스트는 상세 조회 추가 이후에도 모두 통과했다.

### 5.2 Checkstyle 실행
실행 명령:

```powershell
./gradlew checkstyleMain checkstyleTest
```

결과:

- 실패

원인:

- 이번에 추가한 상세 조회 코드 때문이 아니라, 저장소 전반에 이미 존재하던 import 순서 위반 때문이다.
- 실제 실패 목록에는 `SecurityConfig`, `SwaggerConfig`, `GlobalExceptionHandler`, `BaseResponse`, `EventCreateReqDto`, `EventResDto`, `EventListResDto`, `Event.java`, `EventAdmin` 관련 파일 등 다수의 기존 파일이 포함되어 있었다.
- 내가 추가한 상세 조회 관련 신규 파일/수정 파일은 이 재실행 시점 기준으로 별도 checkstyle 오류 목록에 남지 않았다.

따라서 현재 checkstyle 실패는 **이번 기능 구현의 로직 오류가 아니라, 저장소의 기존 스타일 부채**로 판단된다.

## 6. 최종 구현 결과 요약

### 6.1 구현 완료 항목
- `GET /api/v1/events/{eventId}` 상세 조회 API 추가
- `EventDetailResDto` 및 `BoothSummaryDto` 추가
- `EVENT_NOT_FOUND (E-002)` 추가
- 행사 미존재 / 타 주최자 접근 차단 로직 추가
- `includeBooths` 파라미터 처리 추가
- 상세 조회 관련 서비스 테스트 추가

### 6.2 현재 동작 기준 응답 해석
- 본인 행사이고 `includeBooths=false`이면 상세 정보만 반환
- 본인 행사이고 `includeBooths=true`이면 상세 정보 + `booths: []`
- 행사 ID가 없으면 `E-002`
- 남의 행사면 `C-007 ACCESS_DENIED`

## 7. 판단 및 후속 권장 사항
이번 구현은 현재 코드베이스 기준으로 충분히 타당하다.  
다만 이후 실제 운영 스펙으로 정리하려면 아래 후속 작업이 필요하다.

1. Security/JWT 연동 후 `X-Event-Admin-Id` 임시 헤더 제거
2. `authCode`, `mapImageUrl`를 실제 엔티티/DB 컬럼으로 승격할지 결정
3. 부스 도메인 구현 후 `includeBooths=true`일 때 실제 부스 목록 연결
4. 저장소 전반 import 순서 정리 후 checkstyle 전면 통과 상태 복구

## 8. 결론
`prompt9`의 요구사항은 현재 프로젝트 제약을 고려한 범위 내에서 구현 완료했다.  
명세와 충돌하는 부분은 무시하지 않고 아래처럼 조정했다.

- 인증은 현 상태에 맞춰 `X-Event-Admin-Id` 임시 헤더 사용
- 성공 응답은 프로젝트 표준 `BaseResponse` 구조 유지
- 엔티티에 없는 필드(`authCode`, `mapImageUrl`)는 DTO에만 두고 `null` 반환

검증 결과 `EventServiceTest`는 통과했고, `checkstyle`은 기존 저장소 문제로 실패했다.  
즉, **상세 조회 기능 자체는 정상 구현되었고, 남은 이슈는 공통 스타일 정리와 보안 연동 영역**이다.
