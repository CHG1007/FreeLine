# prompt64 결과 보고서

## 1. 작업 개요

`docs/prompt/prompt64.md`의 요구사항에 따라 프론트엔드에서 행사 관리자 내 정보 수정 API 호출 시 잘못 전송되던 `organization` 키를 백엔드 최신 스펙인 `company`로 맞추는 최소 수정만 적용했습니다.

이번 작업에서는 다음 원칙을 지켰습니다.

- UI 구조 변경 없음
- 상태 변수명(`organization`) 유지
- 화면 문구 변경 없음
- 요청 Payload 키와 관련 Type 정의만 수정

---

## 2. 수정 파일과 정확한 위치

### 2-1. `fe/freeline-super/src/lib/api/auth.ts`

- 수정 위치: `21~24행`
- 변경 내용: `UpdateProfileRequest` 타입의 `organization?: string`을 `company?: string`으로 변경

수정 후 코드:

```ts
export interface UpdateProfileRequest {
  name?: string;
  company?: string;
}
```

설명:

- `authApi.updateMe(...)`가 받는 요청 타입 자체가 아직 `organization` 기준이라, 프론트에서 올바른 키를 보내더라도 타입 정의와 실제 요청 구조가 어긋나 있었습니다.
- 백엔드의 `UpdateMyInfoReqDto`가 `company`를 받도록 정의되어 있으므로 프론트 타입도 동일하게 맞춰야 합니다.

### 2-2. `fe/freeline-super/src/app/settings/page.tsx`

- 수정 위치: `59~61행`
- 변경 내용:
  - payload 타입을 최소 범위로 명시
  - `payload.organization = organization`을 `payload.company = organization`으로 변경

수정 후 코드:

```ts
const payload: { name?: string; company?: string } = {};
if (name.trim()) payload.name = name;
if (organization.trim()) payload.company = organization;
```

설명:

- 현재 설정 페이지는 입력 상태값을 `organization`이라는 로컬 state로 관리하고 있었지만, 문제는 state 이름이 아니라 실제 API 요청 바디의 키 이름이었습니다.
- 따라서 상태명과 UI는 그대로 두고, 서버로 보내는 JSON Body만 `company` 키를 사용하도록 수정했습니다.

---

## 3. 수정 근거

백엔드의 [`UpdateMyInfoReqDto`](/C:/SSAFY/Project/semester2_01/be/Freeline/src/main/java/com/freeline/domain/auth/dto/request/UpdateMyInfoReqDto.java)는 아래처럼 `company` 필드를 요구합니다.

```java
public record UpdateMyInfoReqDto(
        @NotBlank
        String name,

        @NotBlank
        String company
) {
}
```

즉, 프론트가 `PATCH /v1/auth/me` 요청 시 Request Body에 `organization`을 보내면 백엔드 DTO와 필드명이 맞지 않아 400 Bad Request가 발생할 수 있습니다.  
이번 수정으로 요청 바디가 `company` 기준으로 맞춰져 백엔드 `UpdateMyInfoReqDto`와 동일한 스펙으로 통신하게 됩니다.

---

## 4. 실제 변경 diff 요약

### `auth.ts`

```diff
 export interface UpdateProfileRequest {
   name?: string;
-  organization?: string;
+  company?: string;
 }
```

### `settings/page.tsx`

```diff
-const payload: any = {};
+const payload: { name?: string; company?: string } = {};
 if (name.trim()) payload.name = name;
-if (organization.trim()) payload.organization = organization;
+if (organization.trim()) payload.company = organization;
```

---

## 5. 검증 결과

실행한 명령:

```bash
npm run lint -- src/app/settings/page.tsx src/lib/api/auth.ts
```

검증 결과:

- 이번 수정으로 인해 새로 생긴 문법 오류는 없었습니다.
- 다만 린트는 실패했습니다.
- 실패 원인은 이번 작업과 직접 관련 없는 기존 `no-explicit-any` 경고들입니다.

남아 있는 린트 오류 위치:

- `src/app/settings/page.tsx:71`
- `src/app/settings/page.tsx:93`
- `src/app/settings/page.tsx:109`
- `src/lib/api/auth.ts:37`
- `src/lib/api/auth.ts:60`
- `src/lib/api/auth.ts:61`
- `src/lib/api/auth.ts:63`

즉, 이번 작업 범위인 `organization -> company` 수정은 반영되었고, 린트 실패는 기존 코드베이스에 남아 있던 `any` 사용 때문에 발생한 것입니다.

---

## 6. 최종 정리

이번 작업에서 실제로 수정한 부분은 2곳뿐입니다.

- 프로필 수정 요청 타입: `organization` -> `company`
- 설정 페이지 요청 payload 키: `organization` -> `company`

최소 수정 원칙을 지켜 UI, 상태 구조, 화면 컴포넌트는 건드리지 않았습니다.  
이제 설정 페이지에서 관리자 정보 수정 시 백엔드가 요구하는 `company` 필드명으로 요청이 전송되므로, 기존의 400 Bad Request 원인을 해소하는 방향으로 정렬되었습니다.
