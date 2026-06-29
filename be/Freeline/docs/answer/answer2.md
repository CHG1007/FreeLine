# Prompt2 수행 결과 보고서

## 개요

이번 작업은 실제 소스 코드를 바로 변경하는 것이 아니라, 다음 두 가지를 정확하게 산출하는 것이 목표다.

1. `@Valid` 실패 시 `GlobalExceptionHandler`가 400 포맷으로 응답하도록 만드는 최소 수정안 제시
2. `POST /api/v1/events` API 구현을 시작하기 위해 사용자에게 반드시 받아야 하는 명세 데이터를 누락 없이 요청하는 양식 작성

이 문서는 `be/Freeline/Freeline.md`의 규약, 현재 공통 응답 구조(`BaseResponse`, `ErrorResponse`), 현재 예외 처리기(`GlobalExceptionHandler`)를 기준으로 작성했다.

---

## Step 1 (Action Item)

### 1. 문제 요약

현재 `EventAdminController`는 `@Valid`를 사용하고 있지만, `GlobalExceptionHandler`에는 `MethodArgumentNotValidException` 처리 메서드가 없다.  
이 때문에 요청 DTO 검증 실패 시 다음 문제가 발생할 수 있다.

- 검증 오류가 400이 아니라 일반 예외 처리 흐름으로 빠질 수 있음
- `BaseResponse.fail(ErrorResponse)` 구조를 유지한 채 필드별 에러를 내려주지 못함
- 이미 준비되어 있는 `LoggingUtils.logValidationException(...)`가 실제로 사용되지 않음

즉, 이전 리뷰 보고서에서 지적한 "1단계 DTO Validation은 선언되어 있으나, 공통 에러 응답 계약이 완성되지 않았다"는 문제가 그대로 남아 있다.

### 2. 수정 원칙

이번 수정은 공통 코드를 임의로 뒤엎는 방식이 아니라, 현재 구조를 유지하면서 가장 작은 범위로 보완해야 한다.  
따라서 아래 원칙을 따른다.

- `BaseResponse` 구조는 변경하지 않음
- `ErrorResponse` 구조도 변경하지 않음
- 기존 `LoggingUtils`를 재사용함
- `GlobalExceptionHandler`에 예외 핸들러만 추가함
- 검증 실패 시 HTTP 400 + `BaseResponse.fail(...)` 형식을 유지함

### 3. 추가해야 할 코드 스니펫

아래 코드를 `GlobalExceptionHandler`에 추가하면 된다.

```java
import org.springframework.web.bind.MethodArgumentNotValidException;
```

```java
@ExceptionHandler(MethodArgumentNotValidException.class)
public ResponseEntity<BaseResponse<ErrorResponse>> handleMethodArgumentNotValid(
    final MethodArgumentNotValidException ex,
    final HttpServletRequest request
) {
    LoggingUtils.logValidationException(ex, request);

    ErrorResponse response = ErrorResponse.of(ErrorCode.INVALID_INPUT, request);
    response.addValidationErrors(ex.getBindingResult());

    return ResponseEntity.status(HttpStatus.BAD_REQUEST)
        .body(BaseResponse.fail(response));
}
```

### 4. 적용 위치

- 파일: `be/Freeline/src/main/java/com/freeline/common/error/exception/handler/GlobalExceptionHandler.java`
- import 추가 대상:
  - `org.springframework.web.bind.MethodArgumentNotValidException`
- 메서드 추가 위치:
  - `@ExceptionHandler(Exception.class)` 일반 핸들러보다 위쪽에 두는 것을 권장

### 5. 이 수정이 타당한 이유

#### 5-1. 기존 공통 응답 포맷을 해치지 않음

현재 성공/실패 응답은 모두 `BaseResponse`를 기준으로 표준화되어 있다.  
이번 수정은 단지 Validation 실패를 `BaseResponse.fail(...)` 흐름으로 정확히 연결하는 것이므로, 팀이 이미 합의한 응답 계약을 깨지 않는다.

#### 5-2. 기존 `ErrorResponse`의 확장 포인트를 그대로 활용함

`ErrorResponse`에는 이미 `errors` 리스트와 `addValidationErrors(...)` 메서드가 존재한다.  
즉, 구조를 새로 설계할 필요 없이 원래 의도된 방식으로 필드 오류를 담아 내려보내면 된다.

#### 5-3. `LoggingUtils`의 미사용 기능을 정상 연결함

현재 `LoggingUtils`에는 `logValidationException(...)`가 이미 정의되어 있다.  
하지만 실제 핸들러가 없어 호출되지 않는다. 이번 수정은 새로운 유틸을 만들지 않고 기존 준비물을 정상적으로 연결하는 수준의 보수적 수정이다.

#### 5-4. `Freeline.md`의 2단계 Validation 전략과 일치함

문서에서는 다음 흐름을 요구한다.

1. Controller 진입 시 `@Valid`로 형식 검증
2. Service 내부에서 Repository 조회 기반 비즈니스 검증

현재 1단계 형식 검증은 어노테이션만 있고, 에러 응답이 완성되지 않았다.  
이번 수정은 그 누락을 메우는 최소 보완이다.

### 6. 기대되는 응답 형태

예를 들어 아래 요청이 들어왔다고 가정하자.

```json
{
  "email": "not-an-email",
  "password": "123",
  "name": ""
}
```

그러면 응답은 아래와 같은 구조를 유지하게 된다.

```json
{
  "success": false,
  "data": null,
  "error": {
    "status": "BAD_REQUEST",
    "message": "유효하지 않은 입력값입니다.",
    "method": "POST",
    "requestUri": "/api/event-admins",
    "errors": [
      {
        "field": "email",
        "message": "이메일 형식이 올바르지 않습니다."
      },
      {
        "field": "password",
        "message": "비밀번호는 8자 이상이어야 합니다."
      }
    ]
  },
  "timestamp": "2026-03-10 13:00:00"
}
```

위 JSON은 구조 예시이며, 실제 필드 오류는 DTO 정의에 따라 달라진다.

### 7. 후속 확인 항목

코드 반영 후에는 최소한 아래 테스트가 필요하다.

1. 잘못된 요청 DTO 전송 시 HTTP 400 반환 여부
2. `BaseResponse.fail(...)` 형식 유지 여부
3. `error.errors`에 필드별 메시지가 담기는지 여부
4. 정상 요청은 기존처럼 201 Created가 유지되는지 여부

---

## Step 2 (Request for Details)

이제 `POST /api/v1/events` API를 구현하려면, 임의 추측 없이 아래 명세를 사용자에게 반드시 받아야 한다.  
현재 `schema.sql`에 `events`, `event_policies` 테이블 힌트는 있지만, 그것만으로 DTO/비즈니스 정책/응답 포맷을 확정하면 안 된다.  
따라서 아래 양식대로 구체 명세를 제공받아야 한다.

### 1. 반드시 필요한 명세 요청 목록

#### 1-1. API 기본 계약

아래 정보를 먼저 확정해 달라.

```md
[API 기본 정보]
- API 이름:
- HTTP Method: POST
- URL: /api/v1/events
- 인증 필요 여부:
- 호출 주체: 행사 관리자 / 시스템 관리자 / 기타
- Content-Type: application/json 여부
- 멱등성 요구 여부:
```

확인이 필요한 이유:

- 생성 API의 호출 권한이 누구인지에 따라 Security, Service 검증 로직, ErrorCode가 달라진다.
- `application/json`인지 `multipart/form-data`인지에 따라 Controller 시그니처가 완전히 달라진다.

#### 1-2. Request JSON 명세

가장 중요한 항목이다. 아래 형식으로 "실제 요청 바디"를 보내 달라.

```json
{
  "필드명": "예시값"
}
```

그리고 각 필드마다 아래 정보를 함께 제공해 달라.

```md
[Request 필드 명세]
- 필드명:
- 타입: string / number / boolean / array / object / enum / date / time 등
- 필수 여부:
- nullable 여부:
- 기본값 존재 여부:
- 허용 범위 또는 길이 제한:
- 포맷 규칙:
- 설명:
- 예시값:
```

특히 아래 항목은 빠지면 구현할 수 없다.

- 행사명 존재 여부
- 행사 시작일 / 종료일 존재 여부
- 운영 시작 시각 / 종료 시각 존재 여부
- 행사 상태를 생성 시 함께 받는지 여부
- 행사 생성 시 정책(`expectedStayTime`, `maxWaitingCount`, `callCount`, `callValidTime`, `deferLimit`)까지 동시에 받는지 여부
- 지도 정보나 이미지 URL을 생성 시 함께 받는지 여부
- 주최자(`eventAdminId`)를 토큰에서 추출하는지, 요청 바디에서 받는지 여부

#### 1-3. Request Validation 규칙

DTO를 만들려면 단순 필드 목록만으로는 부족하고, 각 필드의 검증 규칙이 필요하다.

```md
[Validation 규칙]
- 행사명 최소/최대 길이:
- 날짜 형식: yyyy-MM-dd 여부
- 시간 형식: HH:mm:ss 여부
- 시작일 <= 종료일 검증 필요 여부:
- 운영 시작 시각 < 종료 시각 검증 필요 여부:
- 생성 가능한 상태 값 목록:
- 빈 문자열 허용 여부:
- 중복 행사명 허용 여부:
```

이 정보가 없으면 `@NotBlank`, `@Size`, `@Pattern`, Service 비즈니스 검증을 정확히 작성할 수 없다.

#### 1-4. 성공 Response JSON 명세

응답 DTO는 절대 추측하면 안 되므로, 성공 응답 예시를 실제 JSON으로 보내 달라.

```json
{
  "success": true,
  "data": {
    "필드명": "예시값"
  },
  "error": null,
  "timestamp": "2026-03-10 13:00:00"
}
```

그리고 `data` 내부 필드마다 아래를 함께 제공해 달라.

```md
[Response 필드 명세]
- 필드명:
- 타입:
- 설명:
- 예시값:
```

반드시 확인이 필요한 항목:

- 생성 후 반환할 식별자 필드명: `eventId`인지 `id`인지
- 생성 시각을 반환할지 여부
- 행사 정책 정보를 함께 반환할지 여부
- 주최자 정보 일부를 포함할지 여부
- 상태 값을 문자열로 반환할지, 한글 설명까지 포함할지 여부

#### 1-5. 예외(Error Code) 명세

도메인 예외는 반드시 명세 기반이어야 하므로, 아래 형식으로 제공해 달라.

```md
[Error Code 명세]
- 에러 코드:
- HTTP Status:
- 발생 조건:
- 메시지:
```

`POST /api/v1/events` 구현을 위해 최소한 아래 유형의 예외 정의 여부가 필요하다.

- 행사 관리자 없음
- 생성 권한 없음
- 잘못된 날짜 범위
- 잘못된 운영 시간 범위
- 중복 행사명
- 허용되지 않은 상태값
- 정책 값 범위 초과

여기서 중요한 점은, 위 항목은 "예외 유형 예시"일 뿐이며 실제 코드는 사용자가 확정한 명세를 받아야만 작성해야 한다는 것이다.

#### 1-6. 상태(Enum) 명세

`events.status`는 스키마상 존재하지만, 가능한 값 집합이 없다. 반드시 아래 형식으로 제공해 달라.

```md
[Event 상태 명세]
- enum 이름:
- 허용 값 목록:
  - 예: DRAFT
  - 예: OPEN
  - 예: CLOSED
- 각 상태 설명:
- 생성 시 기본값:
- PATCH에서만 변경 가능한 값인지 여부:
```

이 정보가 없으면 Enum, Entity 필드 타입, Converter, 수정 로직을 설계할 수 없다.

#### 1-7. 비즈니스 규칙 명세

Service 레이어를 작성하려면 다음 비즈니스 규칙이 필요하다.

```md
[비즈니스 규칙]
- 한 행사 관리자가 생성 가능한 행사 수 제한이 있는가?
- 같은 날짜 범위에 중복 행사 생성이 가능한가?
- 행사 생성 직후 기본 정책을 자동 생성해야 하는가?
- 행사 생성 직후 기본 지도 상태를 함께 생성해야 하는가?
- 삭제 가능 상태 제한이 있는가?
- 행사 생성 시 부스/정책/지도 중 어떤 하위 리소스를 같이 생성해야 하는가?
```

#### 1-8. 저장 모델 확인

현재 스키마와 실제 API 설계가 일치하는지 확인이 필요하다.

```md
[DB/모델 확인]
- `events` 테이블을 그대로 사용할 것인지:
- `event_admin_id`는 FK로 유지하는지:
- `status`는 문자열 컬럼으로 유지하는지:
- `event_policies`를 별도 테이블로 둘지, 생성 API에서 함께 저장할지:
- 생성 시점에 `event_maps` 레코드를 만들지 여부:
```

### 2. 사용자에게 바로 요청할 수 있는 최종 양식

아래 양식을 그대로 채워서 주시면 `POST /api/v1/events` 구현을 시작할 수 있다.

~~~md
# POST /api/v1/events 명세 제공 양식

## 1. API 기본 정보
- 인증 필요 여부:
- 호출 주체:
- Content-Type:

## 2. Request JSON 예시
```json
{
}
```

## 3. Request 필드 명세
- 필드명 / 타입 / 필수 여부 / nullable / 기본값 / 제한조건 / 설명 / 예시값

## 4. Validation 규칙
- 각 필드별 형식 및 범위 제약
- 날짜/시간 비교 규칙
- 중복 허용 여부

## 5. 성공 Response JSON 예시
```json
{
  "success": true,
  "data": {
  },
  "error": null,
  "timestamp": "2026-03-10 13:00:00"
}
```

## 6. Response 필드 명세
- 필드명 / 타입 / 설명 / 예시값

## 7. Error Code 명세
- 에러 코드 / HTTP Status / 발생 조건 / 메시지

## 8. 상태(Enum) 명세
- 허용 상태값 목록
- 기본 상태값
- 상태 전이 규칙

## 9. 비즈니스 규칙
- 행사 생성 제한
- 기본 정책 자동 생성 여부
- 하위 리소스 자동 생성 여부
~~~

### 3. 왜 이 정도 명세가 필요한가

이번 프로젝트는 `Freeline.md` 기준으로 엄격한 규약 개발을 요구하고 있고, 프롬프트에도 "상상 코딩 금지"가 명시되어 있다.  
따라서 다음 항목을 임의 추측하면 안 된다.

- DTO 필드
- Enum 값
- 성공 응답 구조
- 도메인 예외 코드
- 생성 시 같이 저장할 연관 리소스

즉, `POST /api/v1/events`를 제대로 구현하려면 단순히 "행사 생성 API가 필요하다" 수준이 아니라, 요청/응답/예외/비즈니스 규칙을 명세 수준으로 받아야 한다.

---

## 결론

이번 프롬프트에 대한 실행 결과는 다음과 같다.

1. `GlobalExceptionHandler`에 추가해야 할 최소 수정 코드를 제안했다.
2. 그 수정이 왜 구조적으로 타당한지 설명했다.
3. `POST /api/v1/events` 구현을 시작하기 전에 반드시 받아야 할 명세 데이터를 누락 없이 요청하는 양식을 작성했다.

다음 실제 구현 단계로 넘어가려면, 사용자는 위 Step 2 양식에 맞춰 `POST /api/v1/events`의 명세를 먼저 제공해야 한다.
