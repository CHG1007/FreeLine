# prompt67 결과 보고서

## 1. 작업 개요

이번 작업은 `docs/prompt/prompt66.md`와 `docs/answer/answer66.md`의 성공 결과를 기준으로, `GET /api/v1/auth/booth-admins/events/{eventId}` 부스 관리자 목록 조회 API를 현재 깨끗한 새 브랜치에서 다시 재구현한 작업이다.

prompt67의 핵심 요구사항은 단순 덮어쓰기가 아니라, 기존 관련 조회 로직을 초기화한 뒤 Git 변경 이력상 명확한 신규 변경으로 남도록 다시 작성하는 것이었다. 이에 따라 다음 원칙으로 작업했다.

- 기존 2단계 조회 로직 삭제
- 기존 목록 응답 DTO 사용 제거
- `JOIN FETCH` 기반 단일 조회로 재작성
- 신규 응답 DTO `BoothAdminListResDto` 생성
- `AuthConverter`를 통한 DTO 변환 적용
- 미사용 구형 DTO `BoothAdminResDto` 삭제

---

## 2. 변경 파일

### 수정 파일

- `src/main/java/com/freeline/domain/auth/repository/BoothAdminRepository.java`
- `src/main/java/com/freeline/domain/auth/converter/AuthConverter.java`
- `src/main/java/com/freeline/domain/auth/service/AuthService.java`
- `src/main/java/com/freeline/domain/auth/controller/AuthController.java`

### 신규 파일

- `src/main/java/com/freeline/domain/auth/dto/response/BoothAdminListResDto.java`

### 삭제 파일

- `src/main/java/com/freeline/domain/auth/dto/response/BoothAdminResDto.java`

기존 `BoothAdminResDto`는 이번 API에서 더 이상 사용되지 않으며, prompt67의 “기존 관련 코드 완전 삭제 후 재작성” 요구에 맞춰 제거했다.

---

## 3. 핵심 리팩토링 내용

### 3-1. Repository 재작성

기존 목록 조회는 다음 순서였다.

- `BoothRepository`로 행사에 속한 부스 ID 목록 조회
- `BoothAdminRepository.findAllByBoothIdInOrderByBoothIdAsc(...)`로 관리자 목록 재조회

이 구조는 조회가 2단계로 분리되어 있고, 응답에서 `boothName`을 사용하기 위해 연관 엔티티 접근이 발생하므로 성능과 코드 구조 면에서 비효율적이었다.

이번 작업에서는 기존 목록 전용 조회 메서드를 삭제하고, `eventId` 기준으로 `BoothAdmin`과 연관 `Booth`를 한 번에 조회하는 Fetch Join 메서드를 새로 작성했다.

핵심 포인트:

- `@Query` + `JOIN FETCH` 사용
- `where booth.eventId = :eventId` 조건 적용
- `order by booth.id asc, boothAdmin.id asc` 정렬 고정

```java
package com.freeline.domain.auth.repository;

import java.util.List;
import java.util.Optional;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import com.freeline.domain.auth.entity.BoothAdmin;

public interface BoothAdminRepository extends JpaRepository<BoothAdmin, Long> {

    Optional<BoothAdmin> findByLoginId(String loginId);

    List<BoothAdmin> findAllByBoothIdIn(List<Long> boothIds);

    @Query("""
            select boothAdmin
            from BoothAdmin boothAdmin
            join fetch boothAdmin.booth booth
            where booth.eventId = :eventId
            order by booth.id asc, boothAdmin.id asc
            """)
    List<BoothAdmin> findAllWithBoothByEventId(@Param("eventId") final Long eventId);

}
```

### 3-2. 응답 DTO 신규 생성

구형 DTO는 아래 문제가 있었다.

- 필드명이 최신 스펙과 불일치
- `status`를 Enum 타입 그대로 노출
- `isActive` 같은 이번 응답 요구사항 외 필드 포함

이를 해결하기 위해 최신 스펙 전용 DTO `BoothAdminListResDto`를 새로 생성했다.

```java
package com.freeline.domain.auth.dto.response;

import java.time.LocalDateTime;

import lombok.Builder;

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

반영 사항:

- `adminId`로 관리자 PK 의미를 명확히 분리
- `status`는 `Enum` 대신 `String`으로 설계
- `lastLoginAt` 유지
- 최신 요구사항에 없는 `isActive` 제거

### 3-3. Converter 메서드 신규 작성

팀 컨벤션에 맞게 DTO 변환 책임은 엔티티나 서비스가 아니라 `AuthConverter`에 두었다.

이번에 `BoothAdmin -> BoothAdminListResDto` 변환 메서드를 새로 작성했다.

```java
package com.freeline.domain.auth.converter;

import org.springframework.stereotype.Component;

import com.freeline.domain.auth.dto.request.SignupReqDto;
import com.freeline.domain.auth.dto.response.BoothAdminListResDto;
import com.freeline.domain.auth.dto.response.BoothAdminMeResDto;
import com.freeline.domain.auth.dto.response.LoginResDto;
import com.freeline.domain.auth.dto.response.MyInfoResDto;
import com.freeline.domain.auth.dto.response.SignupResDto;
import com.freeline.domain.auth.entity.BoothAdmin;
import com.freeline.domain.auth.entity.EventAdmin;
import com.freeline.domain.auth.entity.Role;

@Component
public class AuthConverter {

    public SignupResDto toSignupResDto(final EventAdmin eventAdmin) {
        return SignupResDto.builder()
                .id(eventAdmin.getId())
                .email(eventAdmin.getEmail())
                .name(eventAdmin.getName())
                .company(eventAdmin.getCompany())
                .build();
    }

    public LoginResDto toLoginResDto(
            final String accessToken,
            final String refreshToken,
            final Role role,
            final Long boothId
    ) {
        return LoginResDto.builder()
                .accessToken(accessToken)
                .refreshToken(refreshToken)
                .role(role)
                .boothId(boothId)
                .build();
    }

    public MyInfoResDto toMyInfoResDto(final EventAdmin eventAdmin) {
        return MyInfoResDto.builder()
                .id(eventAdmin.getId())
                .email(eventAdmin.getEmail())
                .name(eventAdmin.getName())
                .company(eventAdmin.getCompany())
                .build();
    }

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

    public BoothAdminMeResDto toBoothAdminMeResDto(final BoothAdmin boothAdmin) {
        return BoothAdminMeResDto.builder()
                .id(boothAdmin.getId())
                .boothId(boothAdmin.getBoothId())
                .boothName(boothAdmin.getBooth() != null ? boothAdmin.getBooth().getName() : null)
                .loginId(boothAdmin.getLoginId())
                .email(boothAdmin.getEmail())
                .name(boothAdmin.getName())
                .company(boothAdmin.getCompany())
                .status(boothAdmin.getStatus())
                .isActive(boothAdmin.isActive())
                .lastLoginAt(boothAdmin.getLastLoginAt())
                .build();
    }

    public EventAdmin toEventAdmin(final SignupReqDto req, final String encodedPassword) {
        return EventAdmin.builder()
                .email(req.email())
                .password(encodedPassword)
                .name(req.name())
                .company(req.company())
                .build();
    }
}
```

### 3-4. Service 로직 전면 재작성

기존 `getBoothAdminsByEvent(...)` 메서드는 다음 로직을 사용했다.

- `boothRepository.findAllByEventIdOrderByIdAsc(eventId)` 호출
- `Booth::getId`로 부스 ID 리스트 추출
- `boothAdminRepository.findAllByBoothIdInOrderByBoothIdAsc(boothIds)` 호출
- Service 내부에서 직접 `BoothAdminResDto.builder()` 매핑

이 전체 블록을 삭제하고, Fetch Join 결과를 converter로 바로 매핑하는 단일 조회 구조로 다시 작성했다.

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

정리된 효과:

- 2단계 조회 제거
- Service의 DTO 조립 코드 제거
- `Booth` import 제거
- `AuthConverter` 활용으로 역할 분리 강화

### 3-5. Controller 반환 타입 교체

컨트롤러는 기존 `List<BoothAdminResDto>`를 반환하고 있었으므로, 이를 신규 DTO 리스트로 교체했다.

```java
@Operation(summary = "행사별 부스 관리자 현황 조회")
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

## 4. 삭제 및 초기화 관점에서의 정리

prompt67의 요구사항에 맞춰 “덮어쓰기”가 아니라 “기존 관련 코드 제거 후 재작성” 관점에서 실제로 정리한 항목은 아래와 같다.

- `BoothAdminRepository.findAllByBoothIdInOrderByBoothIdAsc(...)` 삭제
- `AuthService.getBoothAdminsByEvent(...)` 내부의 구형 2단계 조회 블록 삭제
- `AuthService` 내부 `BoothAdminResDto.builder()` 직접 매핑 코드 삭제
- `AuthService`의 `Booth` import 삭제
- `AuthController`의 `BoothAdminResDto` 반환 타입 삭제
- `AuthController`의 `BoothAdminResDto` import 삭제
- `AuthConverter`에 신규 변환 메서드 추가
- 미사용 구형 DTO `BoothAdminResDto.java` 파일 삭제

즉, 이번 작업은 단순 치환이 아니라, 이전 목록 조회 API 구현 흔적을 끊고 새 구조로 재작성한 작업이다.

---

## 5. 검증 결과

실행한 검증 명령:

```bash
.\gradlew.bat compileJava
.\gradlew.bat checkstyleMain
```

검증 결과:

- `compileJava` 성공
- `checkstyleMain` 성공
- import 순서 및 와일드카드 import 금지 규칙 위반 없음
- 신규 DTO/Converter/Repository/Service/Controller 간 타입 연결 정상

---

## 6. 최종 결론

`GET /api/v1/auth/booth-admins/events/{eventId}` API는 현재 브랜치에서 `answer66.md` 기준 구조와 동일하게 재구현되었다.

핵심적으로는 다음이 완료되었다.

- 최신 DDL 기준 응답 필드로 전환
- `JOIN FETCH` 기반 N+1 방지 조회 적용
- Converter 활용으로 팀 컨벤션 준수
- 기존 목록 조회 관련 구형 코드 삭제
- 신규 DTO 기반 Controller/Service 연결 완료

즉, prompt67이 요구한 “기존 코드 초기화 후 백지상태에서 다시 작성” 목적에 맞게, 목록 조회 API를 현재 브랜치에 다시 안정적으로 반영했다.
