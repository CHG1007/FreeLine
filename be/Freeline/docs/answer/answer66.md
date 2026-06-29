# prompt66 결과 보고서

## 1. 작업 개요

`GET /api/v1/auth/booth-admins/events/{eventId}` 조회 API를 최신 DDL 기준으로 리팩토링했습니다.

기존 구현은 다음 문제가 있었습니다.

- `Booth` 목록을 먼저 조회한 뒤 `BoothAdmin`을 다시 조회하는 2단계 구조
- 응답 DTO가 구형 필드(`id`, `isActive`, `BoothAdminStatus` 그대로 노출 등)를 사용
- 화면에 필요한 `boothName`을 LAZY 연관으로 접근하고 있어 N+1 위험 존재

이번 수정에서는 `BoothAdmin -> Booth`를 `JOIN FETCH`로 한 번에 조회하고, 최신 스펙용 응답 DTO `BoothAdminListResDto`를 신설해 컨트롤러/서비스 반환 타입까지 교체했습니다.

---

## 2. 수정 파일

- `src/main/java/com/freeline/domain/auth/repository/BoothAdminRepository.java`
- `src/main/java/com/freeline/domain/auth/service/AuthService.java`
- `src/main/java/com/freeline/domain/auth/controller/AuthController.java`
- `src/main/java/com/freeline/domain/auth/converter/AuthConverter.java`
- `src/main/java/com/freeline/domain/auth/dto/response/BoothAdminListResDto.java`

---

## 3. 핵심 변경 사항

### 3-1. Repository 최적화

`eventId` 기준으로 `BoothAdmin`과 연관 `Booth`를 한 번에 조회하는 fetch join 메서드를 추가했습니다.

```java
@Query("""
        select boothAdmin
        from BoothAdmin boothAdmin
        join fetch boothAdmin.booth booth
        where booth.eventId = :eventId
        order by booth.id asc, boothAdmin.id asc
        """)
List<BoothAdmin> findAllWithBoothByEventId(@Param("eventId") final Long eventId);
```

효과:

- `Booth` ID 목록을 별도 조회하는 선행 쿼리 제거
- `boothAdmin.getBooth().getName()` 접근 시 추가 쿼리 방지
- 화면 정렬 안정성을 위해 `booth.id`, `boothAdmin.id` 순으로 정렬

### 3-2. 신규 응답 DTO 추가

최신 스펙 필드만 담는 리스트 응답 DTO를 새로 만들었습니다.

```java
@Builder
public record BoothAdminListResDto(
        Long adminId,
        Long boothId,
        String boothName,
        String loginId,
        String name,
        String email,
        String company,
        String status,
        LocalDateTime lastLoginAt
) {
}
```

반영 포인트:

- `adminId`로 명확하게 PK 의미를 분리
- `status`는 `Enum` 그대로 노출하지 않고 문자열(`name()`)로 변환
- 구형 응답에 있던 `isActive`는 최신 요구사항에서 제외

### 3-3. Converter 추가

팀 규칙에 맞게 DTO 변환은 엔티티 내부가 아니라 `AuthConverter`에서 처리하도록 구현했습니다.

```java
public BoothAdminListResDto toBoothAdminListResDto(final BoothAdmin boothAdmin) {
    return BoothAdminListResDto.builder()
            .adminId(boothAdmin.getId())
            .boothId(boothAdmin.getBoothId())
            .boothName(boothAdmin.getBooth().getName())
            .loginId(boothAdmin.getLoginId())
            .name(boothAdmin.getName())
            .email(boothAdmin.getEmail())
            .company(boothAdmin.getCompany())
            .status(boothAdmin.getStatus().name())
            .lastLoginAt(boothAdmin.getLastLoginAt())
            .build();
}
```

### 3-4. Service 리팩토링

기존의 `boothRepository.findAllByEventIdOrderByIdAsc(...)` + `boothAdminRepository.findAllByBoothIdInOrderByBoothIdAsc(...)` 구조를 제거하고, fetch join 결과를 converter로 매핑하도록 단순화했습니다.

```java
@Transactional(readOnly = true)
public List<BoothAdminListResDto> getBoothAdminsByEvent(final Long userId, final Long eventId) {
    if (!eventAdminRepository.existsById(userId)) {
        throw new AuthException(ErrorCode.USER_NOT_FOUND);
    }
    return boothAdminRepository.findAllWithBoothByEventId(eventId)
            .stream()
            .map(authConverter::toBoothAdminListResDto)
            .toList();
}
```

효과:

- 서비스 로직이 조회 목적에 맞게 단순해짐
- DTO 생성 책임이 service에서 converter로 이동
- `Booth` import 및 ID 추출 로직 제거

### 3-5. Controller 반환 타입 변경

컨트롤러가 새 DTO를 반환하도록 제네릭 타입을 교체했습니다.

```java
@GetMapping("/booth-admins/events/{eventId}")
@PreAuthorize("hasRole('EVENT_ADMIN')")
public ResponseEntity<BaseResponse<List<BoothAdminListResDto>>> getBoothAdminsByEvent(
        final Authentication authentication,
        @PathVariable final Long eventId
) {
    Long userId = Long.parseLong(authentication.getName());
    return ResponseUtils.ok(authService.getBoothAdminsByEvent(userId, eventId));
}
```

---

## 4. API 명세

### 4-1. Endpoint

- Method: `GET`
- URL: `/api/v1/auth/booth-admins/events/{eventId}`
- Authorization: `Bearer <EVENT_ADMIN accessToken>`

### 4-2. Path Parameter

| 이름 | 타입 | 설명 |
| --- | --- | --- |
| `eventId` | `Long` | 조회 대상 행사 ID |

### 4-3. Request Example

```http
GET /api/v1/auth/booth-admins/events/1 HTTP/1.1
Host: localhost:8080
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

### 4-4. Response Example

```json
{
  "success": true,
  "message": "성공적으로 처리했습니다.",
  "data": [
    {
      "adminId": 101,
      "boothId": 11,
      "boothName": "삼성전자",
      "loginId": "evt1_bth11",
      "name": "김담당",
      "email": "booth11@company.com",
      "company": "삼성전자",
      "status": "MAILED",
      "lastLoginAt": "2026-03-25T13:20:45"
    },
    {
      "adminId": 102,
      "boothId": 12,
      "boothName": "LG CNS",
      "loginId": "evt1_bth12",
      "name": "이관리",
      "email": "booth12@company.com",
      "company": "LG CNS",
      "status": "LOGGED_IN",
      "lastLoginAt": "2026-03-25T14:05:10"
    }
  ],
  "error": null,
  "timestamp": "2026-03-25 14:30:00"
}
```

### 4-5. 응답 필드 설명

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `adminId` | `Long` | 부스 관리자 PK |
| `boothId` | `Long` | 매핑된 부스 PK |
| `boothName` | `String` | 부스명 |
| `loginId` | `String` | 부스 관리자 로그인 ID |
| `name` | `String` | 부스 관리자 이름 |
| `email` | `String` | 부스 관리자 이메일 |
| `company` | `String` | 소속 회사명 |
| `status` | `String` | 계정 상태 (`CREATED`, `MAILED`, `LOGGED_IN`, `COMPLETED`) |
| `lastLoginAt` | `LocalDateTime` | 마지막 로그인 시각 |

---

## 5. 검증 결과

실행 명령:

```bash
.\gradlew.bat compileJava
```

결과:

- 컴파일 성공
- 변경된 repository/service/controller/converter/dto 간 타입 연결 정상 확인

미수행 항목:

- 별도 단위 테스트/통합 테스트 추가는 이번 작업 범위에서 제외
- 실제 DB 데이터 기반 수동 API 호출 검증은 수행하지 않음

---

## 6. 결론

이번 리팩토링으로 부스 관리자 목록 조회 API는 최신 DDL 스펙에 맞는 응답을 제공하게 되었고, `JOIN FETCH` 기반으로 `Booth` 연관 데이터를 함께 조회해 N+1 위험도 제거했습니다. 또한 DTO 변환 책임을 converter로 정리해 팀 코드 규칙에도 부합하도록 맞췄습니다.
