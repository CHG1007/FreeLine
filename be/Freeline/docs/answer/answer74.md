# answer74

## 1. 작업 개요

`docs/prompt/prompt74.md`의 요구사항에 따라 행사 주최자(`EVENT_ADMIN`)가 특정 행사에 발급된 엔트리 코드 목록을 조회할 수 있는 GET API를 추가했다.

이번 작업의 목표는 아래 4가지였다.

1. `GET /api/v1/events/{eventId}/entry-codes` 엔드포인트 추가
2. `page`, `size` 기반 페이지네이션 적용
3. 요청한 주최자가 해당 행사의 소유자인지 검증
4. 프론트가 바로 사용할 수 있는 엔트리 코드 목록 DTO와 `PageResponse` 응답 구조 제공

---

## 2. 구현 결과

추가된 API 스펙은 아래와 같다.

- Method: `GET`
- URI: `/api/v1/events/{eventId}/entry-codes`
- 권한: `@PreAuthorize("hasRole('EVENT_ADMIN')")`
- Query Parameter:
  - `page` : 기본값 `0`
  - `size` : 기본값 `20`
- 정렬: `createdAt DESC`

이 API는 행사 주최자가 자신이 소유한 행사에 대해서만 발급된 방문자 엔트리 코드 목록을 최신순으로 조회할 수 있다.

---

## 3. 반영 내용

### 3-1. Controller 엔드포인트 추가

수정 위치:

- `src/main/java/com/freeline/domain/event/controller/EventController.java`

반영 내용:

- `GET /{eventId}/entry-codes` 엔드포인트 추가
- `EVENT_ADMIN` 권한 적용
- `page`, `size` 요청 파라미터 수신
- 서비스 반환값을 `ResponseUtils.page(...)`로 감싸 `PageResponse<EntryCodeListResDto>` 형태로 응답

적용 코드:

```java
@Operation(summary = "행사 엔트리 코드 목록 조회", description = "주최자가 행사에 발급된 엔트리 코드 목록을 페이지 단위로 조회합니다.")
@PreAuthorize("hasRole('EVENT_ADMIN')")
@GetMapping("/{eventId}/entry-codes")
public ResponseEntity<PageResponse<EntryCodeListResDto>> getEntryCodes(
        final Authentication authentication,
        @PathVariable final Long eventId,
        @RequestParam(defaultValue = "0") final int page,
        @RequestParam(defaultValue = "20") final int size
) {
    final Page<EntryCodeListResDto> response = eventService.getEntryCodes(
            extractId(authentication),
            eventId,
            page,
            size
    );
    return ResponseUtils.page(response);
}
```

핵심 위치:

- `EventController.java:127`

---

### 3-2. Service 비즈니스 로직 추가

수정 위치:

- `src/main/java/com/freeline/domain/event/service/EventService.java`

반영 내용:

- `getEntryCodes(...)` 메서드 추가
- 기존에 이미 존재하던 `getAuthorizedEvent(...)`를 재사용해 행사 존재 여부와 소유권을 함께 검증
- `PageRequest.of(page, size, Sort.by(Sort.Direction.DESC, "createdAt"))`로 최신순 페이지 조회
- `VisitorRepository.findAllByEventId(...)` 결과를 DTO로 변환

적용 코드:

```java
@Transactional(readOnly = true)
public Page<EntryCodeListResDto> getEntryCodes(
        final Long eventAdminId,
        final Long eventId,
        final int page,
        final int size
) {
    getAuthorizedEvent(eventAdminId, eventId);

    final Pageable pageable = PageRequest.of(page, size, Sort.by(Sort.Direction.DESC, "createdAt"));
    return visitorRepository.findAllByEventId(eventId, pageable)
            .map(EventConverter::toEntryCodeListResDto);
}
```

핵심 포인트:

- 소유권 검증 실패 시 `ACCESS_DENIED`
- 행사 자체가 없으면 `EVENT_NOT_FOUND`
- 검증 통과 후에만 `visitors` 테이블 조회 수행

핵심 위치:

- `EventService.java:162`
- 소유권 검증 재사용 위치: `EventService.java:335`

---

### 3-3. Repository 페이지 조회 메서드 추가

수정 위치:

- `src/main/java/com/freeline/domain/booth/repository/VisitorRepository.java`

반영 내용:

- 특정 행사 ID 기준으로 방문자 목록을 페이지 조회하는 메서드 추가

적용 코드:

```java
Page<Visitor> findAllByEventId(Long eventId, Pageable pageable);
```

이 메서드는 Spring Data JPA 파생 쿼리로 동작하며, 서비스에서 전달한 `Pageable`의 정렬 조건(`createdAt DESC`)을 그대로 반영한다.

핵심 위치:

- `VisitorRepository.java:21`

---

### 3-4. Response DTO 추가

추가 위치:

- `src/main/java/com/freeline/domain/event/dto/response/EntryCodeListResDto.java`

프롬프트 요구 필드를 그대로 반영했다.

```java
@Builder
public record EntryCodeListResDto(
        Long visitorId,
        String entryCode,
        boolean isActive,
        LocalDateTime createdAt
) {
}
```

필드 의미:

- `visitorId`: 방문자 식별자
- `entryCode`: 발급된 엔트리 코드 문자열
- `isActive`: 현재 사용 가능 여부
- `createdAt`: 엔트리 코드 생성 시각

핵심 위치:

- `EntryCodeListResDto.java:7`

---

### 3-5. Entity -> DTO 변환 로직 추가

수정 위치:

- `src/main/java/com/freeline/domain/event/converter/EventConverter.java`

반영 내용:

- `Visitor` 엔티티를 `EntryCodeListResDto`로 바꾸는 변환 메서드 추가

적용 코드:

```java
public EntryCodeListResDto toEntryCodeListResDto(final Visitor visitor) {
    return EntryCodeListResDto.builder()
            .visitorId(visitor.getId())
            .entryCode(visitor.getEntryCode())
            .isActive(visitor.isActive())
            .createdAt(visitor.getCreatedAt())
            .build();
}
```

핵심 위치:

- `EventConverter.java:135`

---

## 4. 응답 구조

이 API는 프로젝트의 기존 페이지 응답 규약을 그대로 따라 `PageResponse<EntryCodeListResDto>`를 반환한다.

즉, 응답 본문에는 아래 성격의 데이터가 포함된다.

- 현재 페이지의 엔트리 코드 목록
- 전체 페이지 수
- 전체 요소 수
- 현재 페이지 번호
- 현재 페이지 크기

예상 응답 데이터 예시는 아래와 같다.

```json
{
  "success": true,
  "data": {
    "content": [
      {
        "visitorId": 21,
        "entryCode": "E301-000001",
        "isActive": true,
        "createdAt": "2026-03-26T10:00:00"
      }
    ],
    "page": 0,
    "size": 20,
    "totalElements": 1,
    "totalPages": 1
  },
  "error": null
}
```

---

## 5. 테스트 보강

수정 위치:

- `src/test/java/com/freeline/domain/event/service/EventServiceTest.java`

추가한 테스트는 2가지다.

1. `getEntryCodes_success`
   - 행사 소유자가 요청했을 때 정상적으로 페이지 결과가 반환되는지 검증
   - `visitorId`, `entryCode`, `isActive`, `createdAt` 매핑이 정확한지 확인

2. `getEntryCodes_failWhenAccessDenied`
   - 다른 주최자의 행사에 접근할 경우 `ACCESS_DENIED`가 발생하는지 검증
   - 권한 검증 실패 시 `visitorRepository.findAllByEventId(...)`가 호출되지 않는지도 함께 확인

핵심 위치:

- `EventServiceTest.java:172`
- `EventServiceTest.java:199`

---

## 6. 검증 결과

실행한 명령은 아래와 같다.

```bash
.\gradlew.bat checkstyleMain checkstyleTest --console=plain
.\gradlew.bat test --tests "com.freeline.domain.event.service.EventServiceTest" --console=plain
```

검증 결과:

- `checkstyleMain` 통과
- `checkstyleTest` 통과
- `EventServiceTest` 대상 테스트 실행 성공

이번 작업 범위 안에서는 import 순서, 코드 스타일, 서비스 단위 테스트까지 모두 정상 통과했다.

---

## 7. 최종 정리

이번 작업으로 행사 주최자는 자신이 소유한 행사에 대해 발급된 엔트리 코드 목록을 최신순 페이지 형태로 조회할 수 있게 되었다.

정리하면 아래 요구사항을 모두 충족했다.

1. `GET /api/v1/events/{eventId}/entry-codes` API 추가
2. `EVENT_ADMIN` 권한 적용
3. `page`, `size`, 최신순 정렬 적용
4. 행사 소유권 검증 적용
5. `VisitorRepository` 페이지 조회 메서드 추가
6. `EntryCodeListResDto` 추가
7. `PageResponse` 기반 페이지 응답 유지
8. 성공/권한 실패 케이스 테스트 보강 및 검증 완료
