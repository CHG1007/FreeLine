# prompt14 수행 결과 보고서

## 1. 작업 개요

`docs/prompt/prompt14.md`의 요구사항에 따라 `Event` 도메인에 다음 두 API를 구현했다.

- 행사 정보 및 상태 수정 `PATCH /api/v1/events/{eventId}`
- 행사 삭제 `DELETE /api/v1/events/{eventId}`

기존 프로젝트의 `BaseResponse`, `ResponseUtils`, `X-Event-Admin-Id` 기반 임시 인증 방식과 동일한 패턴을 유지했고, 서비스 계층에서 권한 검증과 비즈니스 규칙 검증을 수행하도록 반영했다.

---

## 2. 구현 내용

### 2.1 PATCH /api/v1/events/{eventId}

다음 요구사항을 반영했다.

- `eventId`로 행사 조회
- 조회 실패 시 `EVENT_NOT_FOUND` 예외 발생
- 요청 헤더의 `X-Event-Admin-Id`와 행사 소유자(`eventAdminId`) 비교
- 불일치 시 `ACCESS_DENIED` 예외 발생
- `validateOnly=true`이면 실제 DB 반영 없이 검증만 수행
- 요청 바디에서 `null`이 아닌 필드만 엔티티에 반영되도록 Dirty Checking 방식 적용
- `status=OPEN` 요청 시 행사 지도 이미지 존재 여부 검증

구현 세부 사항은 다음과 같다.

- `EventUpdateReqDto` 추가
  - 선택 수정용 DTO로 `name`, `status`, `startDate`, `endDate`, `openTime`, `closeTime`, `locationAddress`, `thumbnailImageUrl` 필드를 정의했다.
- `Event.update(...)` 메서드 추가
  - 전달된 값 중 `null`이 아닌 값만 반영하도록 변경했다.
- 기간 검증 보강
  - 부분 수정이므로 현재 행사 값과 요청 값을 합성한 뒤 `startDate <= endDate`를 검증하도록 구현했다.
- OPEN 전환 검증 추가
  - `EventMapRepository`를 주입받아 `findFirstByEventIdAndVisibleTrueOrderByIdDesc`
  - 없으면 `findFirstByEventIdOrderByIdDesc`
  - 둘 다 없거나 `imagePath`가 비어 있으면 `MAP_IMAGE_REQUIRED_FOR_OPEN` 예외 발생
- 응답 DTO 추가
  - `EventUpdateResDto(eventId, status, updatedAt)` 생성
- 저장 방식
  - 실제 수정 시 `eventRepository.saveAndFlush(event)`를 호출하여 수정 내용을 즉시 반영하고 응답 DTO로 변환

### 2.2 DELETE /api/v1/events/{eventId}

다음 요구사항을 반영했다.

- `eventId`로 행사 조회
- 조회 실패 시 `EVENT_NOT_FOUND`
- 소유자 불일치 시 `ACCESS_DENIED`
- 현재 상태가 `OPEN`이면 삭제 거부
- `cascade` 파라미터는 받되 현재는 실제 cascade 처리 없이 `eventRepository.delete(event)`만 수행
- 응답에 `deletedAt` 현재 시각 반환

구현 세부 사항은 다음과 같다.

- `EventDeleteResDto(eventId, deletedAt)` 추가
- 삭제 가능 상태 제한
  - `event.getStatus() == EventStatus.OPEN`이면 `CANNOT_DELETE_OPEN_EVENT` 예외 발생
- 실제 삭제
  - `eventRepository.delete(event)` 수행
- 응답 시간
  - `LocalDateTime.now()`로 삭제 시각을 생성해 응답에 포함

---

## 3. 공통 서비스 로직 정리

중복 제거를 위해 `EventService`에 공통 메서드를 추가했다.

- `getAuthorizedEvent(eventAdminId, eventId)`
  - 행사 조회
  - 존재 여부 검증
  - 소유자 검증
  - 성공 시 `Event` 반환

이 메서드를 `getEventDetail`, `updateEvent`, `deleteEvent`에서 공통 사용하도록 정리했다.

---

## 4. ErrorCode 추가

요구사항에 맞춰 아래 코드를 추가했다.

- `MAP_IMAGE_REQUIRED_FOR_OPEN`
  - HTTP 400 BAD_REQUEST
  - 메시지: `지도 이미지 등록 전에는 OPEN 상태로 변경할 수 없습니다.`
- `CANNOT_DELETE_OPEN_EVENT`
  - HTTP 409 CONFLICT
  - 메시지: `진행 중(OPEN)인 행사는 바로 삭제할 수 없습니다. 종료 처리 후 삭제해 주세요.`

---

## 5. 컨트롤러 반영 사항

`EventController`에 아래 엔드포인트를 추가했다.

- `@PatchMapping("/{eventId}")`
  - `validateOnly` 요청 파라미터 지원
  - 응답: `BaseResponse<EventUpdateResDto>`
- `@DeleteMapping("/{eventId}")`
  - `cascade` 요청 파라미터 지원
  - 응답: `BaseResponse<EventDeleteResDto>`

둘 다 기존 프로젝트 패턴에 맞게 `ResponseUtils.ok(...)`를 사용해 HTTP 200 응답을 반환하도록 구현했다.

---

## 6. 테스트 보강 내용

`EventServiceTest`를 확장해 아래 케이스를 추가했다.

### 수정 성공/검증 케이스

- 정상 수정 성공
  - 상태를 `DRAFT -> OPEN`으로 변경
  - 일부 필드만 수정
  - 나머지 값 유지 확인
- `validateOnly=true` 성공
  - 지도 이미지 검증 수행
  - 실제 저장(`saveAndFlush`)이 호출되지 않음을 확인
  - 엔티티 상태가 변경되지 않음을 확인

### 수정 실패 케이스

- 권한 없음
  - 다른 `eventAdminId`로 수정 요청 시 `ACCESS_DENIED`
- OPEN 전환 시 지도 이미지 누락
  - `MAP_IMAGE_REQUIRED_FOR_OPEN` 발생

### 삭제 성공/실패 케이스

- 삭제 성공
  - `CLOSED` 상태 행사 삭제
  - `eventRepository.delete(event)` 호출 확인
- 진행 중 행사 삭제 실패
  - `OPEN` 상태 행사 삭제 시 `CANNOT_DELETE_OPEN_EVENT`
  - 삭제 메서드가 호출되지 않음을 확인

기존 생성/목록/상세 조회 테스트도 유지했다.

---

## 7. 실제 반영 파일

- `src/main/java/com/freeline/domain/event/controller/EventController.java`
- `src/main/java/com/freeline/domain/event/service/EventService.java`
- `src/main/java/com/freeline/domain/event/entity/Event.java`
- `src/main/java/com/freeline/domain/event/converter/EventConverter.java`
- `src/main/java/com/freeline/domain/event/dto/request/EventUpdateReqDto.java`
- `src/main/java/com/freeline/domain/event/dto/response/EventUpdateResDto.java`
- `src/main/java/com/freeline/domain/event/dto/response/EventDeleteResDto.java`
- `src/main/java/com/freeline/common/error/ErrorCode.java`
- `src/test/java/com/freeline/domain/event/service/EventServiceTest.java`

---

## 8. 검증 결과

아래 명령으로 검증을 수행했고 모두 성공했다.

```bash
./gradlew.bat test --tests com.freeline.domain.event.service.EventServiceTest
./gradlew.bat checkstyleMain checkstyleTest
```

검증 결과:

- `EventServiceTest` 통과
- `checkstyleMain` 통과
- `checkstyleTest` 통과

즉, 이번 작업 범위에 대해 컴파일/테스트/체크스타일 기준으로 문제 없이 반영되었다.

---

## 9. 구현 시 판단한 사항

이번 요구사항에서 명세가 완전히 고정되지 않은 부분은 아래처럼 해석해 구현했다.

- `validateOnly=true`인 경우
  - DB에는 반영하지 않음
  - 응답의 `status`는 요청 상태가 있으면 그 값을 기준으로 반환
  - `updatedAt`은 실제 저장이 일어나지 않으므로 현재 엔티티의 `updatedAt` 값을 유지
- OPEN 전환용 지도 이미지 존재 여부
  - 행사 엔티티 자체에는 `mapImageUrl` 필드가 없어서 `EventMap.imagePath`를 사실상 지도 이미지로 해석
  - 공개 지도 우선 조회 후, 없으면 최신 지도 fallback 방식 적용
- 삭제 API의 `cascade`
  - 현재 요구사항대로 파라미터만 받고 실제 cascade 로직은 넣지 않음

---

## 10. 최종 결론

요구된 PATCH/DELETE API, 신규 에러 코드, Dirty Checking 기반 부분 수정, OPEN 전환 지도 이미지 검증, OPEN 상태 삭제 제한, 테스트 보강까지 모두 반영했다.  
또한 단위 테스트와 체크스타일 검증까지 통과했으므로 현재 브랜치 기준으로 요구사항을 충족하는 구현이 완료된 상태다.
