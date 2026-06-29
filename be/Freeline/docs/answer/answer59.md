# prompt59 결과 보고서

## 1. 작업 개요

이번 작업의 목적은 관리자 프론트엔드에서 행사 생성 API 호출 방식을 기존 `application/json` 기반 전송에서 `multipart/form-data` 기반 전송으로 변경하는 것입니다.

기존 구현은 행사 썸네일 이미지를 `FileReader.readAsDataURL()`로 Base64 문자열로 변환한 뒤, 이를 `thumbnailImageUrl` 필드에 담아 `/api/v1/events`로 전송하고 있었습니다.  
하지만 백엔드는 이미 `multipart/form-data`와 `thumbnailImageFile` 업로드를 지원하도록 바뀐 상태였고, DB 컬럼 길이 제한 때문에 Base64 문자열 전송 시 `409 Conflict` 또는 `DataIntegrityViolation` 문제가 발생할 수 있는 구조였습니다.

따라서 이번 작업에서는 아래 두 가지를 중심으로 수정했습니다.

- 프론트 API 레이어에서 `FormData`를 구성하여 `multipart/form-data`로 행사 생성 요청 전송
- 컴포넌트에서 Base64 변환 로직을 제거하고, 실제 `File` 객체를 그대로 API 함수에 전달하도록 변경

---

## 2. 수정한 파일

- `C:\SSAFY\Project\semester2_01\fe\freeline-super\src\lib\api\event.ts`
- `C:\SSAFY\Project\semester2_01\fe\freeline-super\src\components\AddEventModal.tsx`

---

## 3. 변경 상세

### 3-1. `eventApi.createEvent` 추가

기존 `eventApi`에는 행사 목록 조회, 상세 조회, 삭제만 있었고 생성 API helper가 없었습니다.  
이번에 `createEvent`를 추가하면서 다음 원칙을 반영했습니다.

- `FormData` 객체를 생성하고 텍스트 필드를 `append`
- 썸네일 파일이 있을 때만 `thumbnailImageFile`로 `append`
- `thumbnailImageUrl`은 더 이상 행사 생성 요청에 포함하지 않음
- `Content-Type`은 직접 `multipart/form-data`로 고정하지 않고, 브라우저/axios가 boundary를 자동 설정하도록 둠
- 인증 토큰은 기존과 동일하게 `localStorage`의 `accessToken`을 읽어 `Authorization` 헤더로 전달

### 3-2. `AddEventModal`에서 Base64 변환 제거

기존에는 파일 선택 시 아래 흐름이었습니다.

1. `<input type="file">`에서 파일 선택
2. `FileReader`로 Base64 문자열 생성
3. `formData.thumbnailImageUrl`에 저장
4. 그대로 JSON payload에 포함하여 전송

이 구조를 다음과 같이 변경했습니다.

1. 선택한 `File` 객체를 `formData.thumbnailImageFile`에 저장
2. 미리보기는 Base64 대신 `URL.createObjectURL(file)`로 생성
3. 행사 생성 시 `eventApi.createEvent(eventPayload)` 호출
4. API helper 내부에서 `FormData`로 전송

즉, 화면 표시용 미리보기 URL과 서버 전송용 파일 객체를 분리했습니다.

### 3-3. `thumbnailImageUrl` 전송 제거

프롬프트 요구사항에 맞춰 생성 API 호출 시 `thumbnailImageUrl` key는 완전히 제거했습니다.  
빈 문자열을 보내는 방식도 가능하지만, 현재 구현은 더 단순하게 해당 key 자체를 보내지 않는 방식입니다.

---

## 4. 최종 코드

## 4-1. `src/lib/api/event.ts`의 행사 생성 API 함수

아래는 `FormData`를 구성하고 행사 생성 API를 호출하는 최종 코드입니다.

```ts
import axios from "axios";

import { api } from "../api";

export interface ApiResponse<T> {
  success: boolean;
  message: string;
  data: T;
}

export interface Event {
  eventId: number;
  name: string;
  description?: string;
  startDate: string;
  endDate: string;
  openTime: string;
  closeTime: string;
  locationAddress: string;
  status: "OPEN" | "CLOSED" | "PREPARING" | "ENDED" | "DRAFT" | "UPCOMING";
  thumbnailImageUrl?: string;
  createdAt?: string;
}

export interface CreateEventPayload {
  name: string;
  description: string;
  startDate: string;
  endDate: string;
  openTime: string;
  closeTime: string;
  locationAddress: string;
  thumbnailImageFile?: File | null;
}

export interface CreateEventResponse {
  eventId: number;
  status?: string;
}

export interface PaginatedResponse<T> {
  content: T[];
  hasNext: boolean;
  totalPages: number;
  totalElements: number;
  page: number;
  size: number;
  isFirst: boolean;
  isLast: boolean;
}

const appendIfPresent = (formData: FormData, key: string, value?: string | File | null) => {
  if (value === undefined || value === null || value === "") {
    return;
  }

  formData.append(key, value);
};

export const eventApi = {
  getEvents: (page = 0, size = 10) =>
    api.get<ApiResponse<PaginatedResponse<Event>>>(`/v1/events?page=${page}&size=${size}`),

  getEvent: (id: number | string) => api.get<ApiResponse<Event>>(`/v1/events/${id}`),

  createEvent: (payload: CreateEventPayload) => {
    const formData = new FormData();

    appendIfPresent(formData, "name", payload.name);
    appendIfPresent(formData, "description", payload.description);
    appendIfPresent(formData, "startDate", payload.startDate);
    appendIfPresent(formData, "endDate", payload.endDate);
    appendIfPresent(formData, "openTime", payload.openTime);
    appendIfPresent(formData, "closeTime", payload.closeTime);
    appendIfPresent(formData, "locationAddress", payload.locationAddress);
    appendIfPresent(formData, "thumbnailImageFile", payload.thumbnailImageFile ?? null);

    const token = typeof window !== "undefined" ? localStorage.getItem("accessToken") : null;
    const url = `${api.defaults.baseURL ?? ""}/v1/events`;

    return axios.post<ApiResponse<CreateEventResponse>>(url, formData, {
      headers: token ? { Authorization: `Bearer ${token}` } : undefined,
    });
  },

  deleteEvent: (id: number | string) => api.delete<ApiResponse<unknown>>(`/v1/events/${id}`),
};
```

---

## 4-2. 컴포넌트에서 `File` 객체를 API 함수로 넘겨주는 예시 코드

아래는 `AddEventModal.tsx`에서 실제 파일 객체를 상태에 저장하고, 행사 생성 시 API helper로 넘겨주는 핵심 예시 코드입니다.

```tsx
import React, { useEffect, useState } from "react";
import DaumPostcode from "react-daum-postcode";

import { api } from "@/lib/api";
import { eventApi } from "@/lib/api/event";

export function AddEventModal({ isOpen, onClose }: AddEventModalProps) {
  const [formData, setFormData] = useState({
    name: "",
    description: "",
    startDate: "",
    endDate: "",
    openTime: "",
    closeTime: "",
    locationAddress: "",
    thumbnailImageFile: null as File | null,
    default_stay_sec: 600,
    default_max_waiting: 30,
    default_call_count: 5,
    default_call_ttl: 300,
    default_defer_limit: 2,
  });
  const [thumbnailPreviewUrl, setThumbnailPreviewUrl] = useState("");

  useEffect(() => {
    return () => {
      if (thumbnailPreviewUrl.startsWith("blob:")) {
        URL.revokeObjectURL(thumbnailPreviewUrl);
      }
    };
  }, [thumbnailPreviewUrl]);

  const handleThumbnailChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0];

    if (thumbnailPreviewUrl.startsWith("blob:")) {
      URL.revokeObjectURL(thumbnailPreviewUrl);
    }

    if (!file) {
      setFormData((prev) => ({ ...prev, thumbnailImageFile: null }));
      setThumbnailPreviewUrl("");
      return;
    }

    setFormData((prev) => ({ ...prev, thumbnailImageFile: file }));
    setThumbnailPreviewUrl(URL.createObjectURL(file));
  };

  const handleSubmit = async () => {
    const eventPayload = {
      name: formData.name,
      description: formData.description,
      startDate: formData.startDate,
      endDate: formData.endDate,
      openTime: formData.openTime.length === 5 ? `${formData.openTime}:00` : formData.openTime,
      closeTime: formData.closeTime.length === 5 ? `${formData.closeTime}:00` : formData.closeTime,
      locationAddress: formData.locationAddress,
      thumbnailImageFile: formData.thumbnailImageFile,
    };

    const eventResponse = await eventApi.createEvent(eventPayload);
    const eventId = eventResponse.data?.data?.eventId;

    if (eventId) {
      await api.put(`/v1/events/${eventId}/policies`, {
        default_stay_sec: formData.default_stay_sec,
        default_max_waiting: formData.default_max_waiting,
        default_call_count: formData.default_call_count,
        default_call_ttl: formData.default_call_ttl,
        default_defer_limit: formData.default_defer_limit,
      });
    }
  };

  return (
    <div>
      <input type="file" accept="image/*" onChange={handleThumbnailChange} />
      {thumbnailPreviewUrl ? <img src={thumbnailPreviewUrl} alt="Poster preview" /> : null}
    </div>
  );
}
```

---

## 5. 핵심 차이 요약

기존 방식:

- `FileReader.readAsDataURL(file)`
- `thumbnailImageUrl`에 Base64 문자열 저장
- JSON body로 `/v1/events` 호출

변경 후 방식:

- 선택한 `File` 객체를 그대로 상태에 저장
- 미리보기는 `URL.createObjectURL(file)` 사용
- `FormData.append("thumbnailImageFile", file)`
- `multipart/form-data`로 `/v1/events` 호출

즉, 이제는 이미지 본문을 Base64 문자열로 부풀려 보내지 않고, 브라우저가 처리하는 파일 업로드 표준 방식으로 전송합니다.

---

## 6. 검증 결과

### 6-1. 빌드 검증

실행 명령:

```bash
npm run build
```

결과:

- `next build` 성공
- TypeScript 단계 통과
- 정적 페이지 생성 완료

따라서 이번 수정으로 인해 프론트 빌드가 깨지지는 않았습니다.

### 6-2. 린트 검증

실행 명령:

```bash
npm run lint
```

결과:

- 실패

실패 사유는 이번 작업으로 인한 신규 문법 오류가 아니라, 프로젝트 전반에 이미 존재하던 ESLint 이슈들 때문입니다.  
대표적으로 아래 유형이 다수 존재했습니다.

- `@typescript-eslint/no-explicit-any`
- `@next/next/no-img-element`
- `@typescript-eslint/no-unused-vars`
- `react/no-unescaped-entities`

이번 수정 파일인 `AddEventModal.tsx`에도 기존부터 있던 `any` 타입 사용이 포함되어 있어 전체 lint는 통과하지 않았습니다.  
다만 `build`는 성공했으므로 이번 작업 범위의 기능 반영 자체는 정상이라고 판단할 수 있습니다.

---

## 7. 결론

이번 작업으로 관리자 프론트의 행사 생성 로직은 백엔드 변경 사항에 맞게 다음과 같이 정렬되었습니다.

- 행사 생성 요청을 `multipart/form-data`로 전송
- 텍스트 필드는 `FormData.append()`로 매핑
- 이미지 파일은 `thumbnailImageFile` key로 원본 `File` 객체 전달
- Base64 변환 로직 제거
- `thumbnailImageUrl` 전송 제거

즉, 프롬프트에서 요구한 리팩토링은 반영 완료되었고, 실제 빌드까지 통과한 상태입니다.

추가로 범위를 넓힌다면, `EditEventModal.tsx`에도 유사한 Base64 처리 흔적이 있으므로 수정 일관성을 위해 별도 정리가 필요할 수 있습니다.
