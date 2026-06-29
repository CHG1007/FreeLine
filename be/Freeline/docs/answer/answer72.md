# answer72

## 1. 결론

현재 최초 로그인 시 모달이 뜨지 않는 핵심 원인은 매우 단순하다.

- **프론트엔드가 예전에는 `403 Forbidden + PASSWORD_CHANGE_REQUIRED` 에러 흐름을 감지해서 모달을 띄우고 있었는데**
- **백엔드가 이제 `200 OK + data.isPasswordChangeRequired = true` 방식으로 바뀌면서, 프론트의 기존 `catch` 분기가 더 이상 실행되지 않기 때문**이다.

즉, 이번 현상은 "모달 컴포넌트가 깨졌다"거나 "백엔드가 company를 안 내려준다"는 문제가 아니라, **프론트가 여전히 구 응답 계약(에러 기반 계약)에 묶여 있고, 백엔드는 신 응답 계약(성공 기반 계약)으로 바뀌었기 때문에 발생한 계약 불일치**다.

---

## 2. 머지 이전(AS-IS)에 프론트는 무엇을 감지해 모달을 띄웠는가

프론트 코드를 보면, 부스 관리자 로그인 화면은 아래 로직으로 동작하고 있다.

대상 파일:

- `C:\SSAFY\Project\semester2_01\fe\freeline-booth\src\app\login\page.tsx`
- `C:\SSAFY\Project\semester2_01\fe\freeline-booth\src\lib\api.ts`

### 2-1. 로그인 페이지의 실제 분기 구조

로그인 페이지는 `try`에서 로그인 API를 호출하고, **오직 `catch` 안에서만** 최초 로그인 모달을 띄우고 있다.

핵심 흐름:

```tsx
try {
  const response = await authApi.login({ id: loginId, password });
  ...
  router.push("/");
} catch (error) {
  ...
  if (status === "PASSWORD_CHANGE_REQUIRED" || msg.includes("비밀번호 변경")) {
    setShowInitFlow(true);
    return;
  }
}
```

즉, 머지 이전 프론트는 아래 조건을 감지하고 있었다고 보는 것이 합리적이다.

1. 로그인 API가 **HTTP 에러(특히 403)** 로 떨어진다.
2. axios가 해당 응답을 reject하여 `catch`로 들어간다.
3. `error.response.data.error.status === "PASSWORD_CHANGE_REQUIRED"` 또는 메시지에 `"비밀번호 변경"`이 들어 있다.
4. 그때 `setShowInitFlow(true)`를 호출해 모달을 연다.

이 구조는 정확히 과거 백엔드 계약과 맞아떨어진다.

- 백엔드: `403 Forbidden + AuthException(PASSWORD_CHANGE_REQUIRED)`
- 프론트: `catch`에서 `PASSWORD_CHANGE_REQUIRED` 감지 후 모달 오픈

### 2-2. axios interceptor도 같은 전제를 갖고 있다

`freeline-booth/src/lib/api.ts`의 interceptor는 `401/403` 에러만 특별 취급한다.

핵심 로직:

```ts
if (error.response?.status === 401 || error.response?.status === 403) {
  const errorStatus = error.response?.data?.error?.status || error.response?.data?.status;

  if (errorStatus === "PASSWORD_CHANGE_REQUIRED") {
    return Promise.reject(error);
  }

  localStorage.removeItem('accessToken');
  window.location.href = '/booth/login';
}
```

이것도 의미가 분명하다.

- `PASSWORD_CHANGE_REQUIRED`는 인증 만료나 권한 문제와는 다르니 로그인 페이지가 직접 처리하라는 설계
- 즉, 과거 프론트는 전체적으로 **"최초 로그인은 에러 응답으로 온다"** 는 전제를 깔고 있었다

---

## 3. 백엔드 변경이 프론트 동작에 어떤 영향을 줬는가

이번 백엔드 변경 이후 `POST /api/v1/auth/login`의 최초 로그인 응답은 더 이상 에러가 아니다.

이제는 대략 이런 형태다.

```json
{
  "success": true,
  "data": {
    "accessToken": null,
    "refreshToken": null,
    "role": "BOOTH_ADMIN",
    "boothId": 9,
    "isPasswordChangeRequired": true,
    "company": "Freeline",
    "boothName": "Freeline Booth"
  }
}
```

이 변화가 프론트에 미치는 영향은 다음과 같다.

### 3-1. axios는 200 응답을 실패로 보지 않는다

가장 큰 변화는 이것이다.

- 예전: 403라서 axios가 reject
- 지금: 200이라서 axios가 resolve

따라서 로그인 페이지의 `catch`는 아예 실행되지 않는다.

그 결과:

- `status === "PASSWORD_CHANGE_REQUIRED"` 체크도 실행되지 않음
- `setShowInitFlow(true)`도 실행되지 않음
- 최초 로그인 모달은 열리지 않음

### 3-2. 프론트는 새 플래그를 읽지 않는다

로그인 성공 처리부를 보면 프론트는 지금 아래 데이터만 사실상 중요하게 보고 있다.

```tsx
const token = response.data?.data?.accessToken || response.data?.accessToken || response.data?.token;

if (token) {
  localStorage.setItem("accessToken", token);
  ...
  await refreshUser();
}

router.push("/");
```

문제는 다음과 같다.

1. `isPasswordChangeRequired`를 전혀 읽지 않는다.
2. `company`, `boothName`를 토큰 없는 최초 로그인 응답에서 직접 사용하지 않는다.
3. `token`이 없는데도 `router.push("/")`를 무조건 호출한다.

즉, 프론트 관점에서는 현재 최초 로그인 응답이 이렇게 해석된다.

- "에러는 아니네"
- "그런데 토큰은 없네"
- "그래도 일단 메인으로 보내자"

이 해석이 문제의 직접 원인이다.

### 3-3. 토큰이 없으므로 대시보드에서도 모달이 뜰 수 없다

처음에는 "그래도 `/`로 이동한 뒤 대시보드에서 모달이 뜨지 않나?"라고 생각할 수 있다.

하지만 실제 코드는 그렇지 않다.

#### A. `AuthGuard`가 토큰을 요구한다

`freeline-booth/src/components/AuthGuard.tsx`:

```tsx
const token = localStorage.getItem("accessToken");
if (!token) {
  if (pathname !== "/login") {
    router.replace("/login");
  }
}
```

즉, 토큰이 없으면 대시보드 접근 자체를 막고 다시 로그인 페이지로 돌려보낸다.

#### B. 대시보드 모달은 `user.isPasswordChanged === false`일 때만 열린다

`freeline-booth/src/app/(dashboard)/layout.tsx`:

```tsx
{user && user.isPasswordChanged === false && <InitFlow />}
```

그런데 현재 최초 로그인 응답에서는:

- 토큰이 없어서 `localStorage.accessToken`이 저장되지 않음
- `refreshUser()`도 호출되지 않음
- `AuthContext.user`가 만들어지지 않음

즉, `user`가 없으니 이 경로의 `InitFlow`도 뜰 수 없다.

### 3-4. 그래서 사용자는 "그냥 로그인 화면에 그대로 머무는 것처럼" 보게 된다

실제 사용자 체감 흐름은 아마 아래와 같을 가능성이 높다.

1. 로그인 버튼 클릭
2. 백엔드는 200 OK 반환
3. 프론트는 모달을 열지 않음
4. 프론트는 `router.push("/")` 호출
5. 하지만 토큰이 없어서 `AuthGuard`가 다시 `/login`으로 보냄
6. 사용자는 결과적으로 "로그인 화면에 그대로 있는 것처럼" 보게 됨

즉, 화면상 현상은 "아무 일도 안 일어남"처럼 보이지만, 내부적으로는

- 예전의 `catch` 기반 모달 오픈이 사라졌고
- 성공 응답 이후 잘못된 리다이렉트가 발생하고
- 토큰 부재로 다시 로그인 화면으로 튕기는

이 3단계가 겹친 결과다.

---

## 4. 추가로 관찰되는 세부 문제

이번 현상을 더 악화시키는 주변 요인도 있다.

### 4-1. `company` / `boothName`는 내려오지만 로그인 페이지에서 소비하지 않는다

지금 로그인 페이지는 최초 로그인 성공 응답의 `company`, `boothName`를 읽어 모달로 넘기지 않는다.

모달 렌더링은 이렇게 되어 있다.

```tsx
{showInitFlow && (
  <InitFlow
    isStandalone={true}
    initialLoginId={loginId}
    initialOldPassword={password}
    onFinish={() => setShowInitFlow(false)}
  />
)}
```

즉, 설령 `showInitFlow`가 열려도 현재 코드만 보면 `initialBoothName`은 전달되지 않는다.

다만 이건 **1차 원인**은 아니다.

왜냐하면 지금은 애초에 `showInitFlow`가 켜지지 않기 때문이다.

정리하면:

- 1차 원인: `catch`가 실행되지 않아서 모달이 안 뜸
- 2차 문제: 새 응답에 있는 `company` / `boothName`도 아직 활용 안 함

### 4-2. 프론트는 여전히 레거시 필드에 더 익숙하다

성공 처리부를 보면 프론트는 아래 필드를 주로 보고 있다.

```tsx
const pwdChanged = userData.isChanged ?? userData.isPasswordChanged ?? userData.is_password_changed;
```

즉, 프론트의 기존 사고방식은 "로그인 완료 후 사용자 상태를 보고 비밀번호 변경 여부를 판단한다"에 더 가깝다.

반면 새 백엔드 계약은 "로그인 단계에서 `isPasswordChangeRequired`를 명시한다"는 방식이다.

이 둘은 이름만 다른 것이 아니라 **분기 시점 자체가 다르다**.

- 기존: 실패 응답 / 혹은 로그인 후 상태값
- 현재: 성공 응답의 별도 플래그

그래서 단순 필드 추가만으로는 기존 프론트 로직이 자동 적응하지 않는다.

---

## 5. 원인을 한 문장으로 정리하면

**프론트는 아직도 `PASSWORD_CHANGE_REQUIRED`를 "에러"로 받을 것을 기대하고 있는데, 백엔드는 그것을 "성공 응답 안의 상태값"으로 바꿨기 때문에, 모달 오픈 조건문이 완전히 빗나갔다.**

---

## 6. 해결 방향 (개념적 가이드만)

요청사항대로 코드 제안이 아니라 방향만 정리하면, 선택지는 두 가지다.

### 방향 A. 프론트엔드가 새 계약에 맞게 수정한다

이 방향이 현재 백엔드 의도를 살리는 정방향이다.

프론트 개발자는 로그인 성공(`try`) 안에서 아래 순서로 판단해야 한다.

1. `response.data.data.isPasswordChangeRequired === true`인지 먼저 확인
2. `true`이면 토큰 저장/`router.push("/")`를 하지 말고, 바로 최초 로그인 모달(`InitFlow`)을 연다
3. 모달 문구는 `response.data.data.company`, `response.data.data.boothName`를 사용한다
4. 최초 비밀번호 변경 완료 후 다시 로그인하거나, 그 다음 정상 로그인 흐름으로 넘긴다

핵심은 다음 한 줄이다.

- **이제 최초 로그인 모달 오픈 조건은 `catch`가 아니라 `try` 안의 성공 응답 데이터 검사여야 한다**

즉, 프론트는 더 이상 아래 조건을 기준으로 생각하면 안 된다.

- `HTTP 403 인가?`
- `error.status === PASSWORD_CHANGE_REQUIRED 인가?`

앞으로는 아래 조건이 기준이 되어야 한다.

- `HTTP 200 인가?`
- `data.isPasswordChangeRequired === true 인가?`

### 방향 B. 백엔드를 다시 예전 계약으로 롤백한다

이 방향은 프론트를 거의 건드리지 않고 빠르게 복구해야 할 때 가능하다.

즉, 백엔드를 다시:

- `403 Forbidden`
- `error.status = PASSWORD_CHANGE_REQUIRED`

형태로 되돌리면 현재 프론트의 `catch` 로직은 다시 동작할 가능성이 높다.

하지만 이건 이번 리팩토링의 목적과 정면으로 충돌한다.

- `company` / `boothName`를 성공 응답에서 내려 프론트 UX를 개선하려던 목적
- 에러 응답에 데이터 전달을 억지로 싣지 않으려던 구조 개선

따라서 **장기적으로는 프론트가 새 계약에 맞게 수정되는 것이 더 타당**하다.

### 방향 C. 과도기적 호환 레이어를 잠시 두는 방법

실무적으로는 프론트 배포가 늦을 수 있으므로 잠시 과도기 전략도 생각할 수 있다.

예를 들면:

- 프론트 배포 전까지는 백엔드를 임시로 예전 계약으로 되돌림
- 혹은 프론트가 새 계약을 먼저 읽도록 한 뒤 백엔드 구조를 유지

하지만 현재 상태 그대로 두는 것은 좋지 않다.

왜냐하면 지금은

- 백엔드는 새 계약
- 프론트는 옛 계약

상태라서, 최초 로그인 UX가 깨진 채 운영되기 때문이다.

---

## 7. 프론트 개발자에게 전달해야 할 핵심 메시지

프론트 개발자에게는 아래처럼 설명하면 된다.

1. 과거에는 최초 로그인 시 로그인 API가 `403 PASSWORD_CHANGE_REQUIRED`를 반환했기 때문에 `catch`에서 모달을 띄웠다.
2. 지금은 같은 상황이 `200 OK`로 바뀌었고, `data.isPasswordChangeRequired = true`로 내려온다.
3. 따라서 기존 `catch` 기반 로직은 더 이상 실행되지 않는다.
4. 로그인 성공 분기(`try`) 안에서 `isPasswordChangeRequired`를 먼저 검사하도록 조건문을 옮겨야 한다.
5. 토큰이 없으면 `/`로 보내지 말고, 모달을 열어야 한다.

이 설명이 현재 현상의 가장 정확한 원인 분석이다.

---

## 8. 최종 요약

이번 문제의 본질은 백엔드 버그가 아니라 **프론트와 백엔드의 응답 계약이 동시에 업데이트되지 않은 것**이다.

정확히는:

- 예전 프론트는 `403/U-013`을 보고 모달을 띄우도록 작성되어 있었고
- 지금 백엔드는 `200 + isPasswordChangeRequired`를 반환하도록 바뀌었으며
- 프론트는 그 새 플래그를 아직 읽지 않아서
- 모달 대신 무조건 `/`로 이동하려 하고
- 토큰이 없어서 다시 로그인 페이지로 돌아오면서
- 결과적으로 "모달이 뜨지 않고 로그인 화면에 머무는" 현상이 생긴다

따라서 해결의 본질은 단 하나다.

**프론트의 최초 로그인 분기 기준을 `catch(403)`에서 `try(200 + isPasswordChangeRequired)`로 옮겨야 한다.**
