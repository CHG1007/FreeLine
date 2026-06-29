# Context
현재 행사 생성(`POST /api/v1/events`) API를 호출할 때, 이미지를 Base64 문자열로 변환하여 JSON 페이로드의 `thumbnailImageUrl` 필드에 담아 `application/json` 형식으로 전송하고 있습니다.
하지만 백엔드 DB의 해당 컬럼은 500자 제한이 있어 Base64 데이터를 받으면 409 Conflict(DataIntegrityViolation) 에러가 발생합니다.
백엔드는 이미 사진 파일을 직접 받을 수 있도록 `multipart/form-data` 처리를 완료한 상태입니다.

# Task
행사 생성 API 호출 로직을 JSON 전송 방식에서 `FormData`를 활용한 `multipart/form-data` 전송 방식으로 리팩토링해 주십시오.

**[수정 세부 지침]**
1. **FormData 객체 생성:** 전송할 데이터를 `FormData` 객체에 `append` 하는 방식으로 변경하십시오.
2. **텍스트 데이터 맵핑:** `name`, `description`, `startDate`, `endDate`, `openTime`, `closeTime`, `locationAddress` 등의 텍스트 정보는 기존처럼 매핑하여 `append` 하십시오.
3. **이미지 파일 맵핑 (핵심):**
    - 이미지를 Base64로 변환하는 로직을 제거하십시오.
    - `<input type="file">`에서 선택된 순수 `File` 객체 원본을 `FormData`의 **`thumbnailImageFile`** 이라는 key로 `append` 하십시오.
    - `thumbnailImageUrl` key는 빈 문자열로 보내거나 생략하십시오.
4. **Content-Type 설정:** Axios(또는 Fetch) 요청 시 헤더를 수정하여 브라우저가 자동으로 `multipart/form-data`와 boundary를 설정하도록 처리하십시오. (일반적으로 Axios에서 `FormData`를 넘기면 자동으로 처리됩니다.)

# Output Requirements
- `FormData`를 구성하고 API를 호출하는 프론트엔드 함수(예: `createEvent` API api 함수)의 수정된 전체 코드 스니펫
- 컴포넌트 단에서 File 객체를 API 함수로 넘겨주는 부분의 예시 코드

관련 코드 살펴보려면 해당 경로에서 살펴보면 될거야 프론트엔드 폴더의 관리자 부분이거든

C:\SSAFY\Project\semester2_01\fe\freeline-super
C:\SSAFY\Project\semester2_01\fe\freeline-super\src\components\AddEventModal.tsx
