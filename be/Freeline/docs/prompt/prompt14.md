# Role
당신은 제공된 API 명세와 비즈니스 규칙을 바탕으로 Spring Boot 기능을 구현하는 수석 백엔드 엔지니어입니다.

# Context
우리는 `Event` 도메인의 CRUD를 완성해 나가고 있습니다. 현재 JWT 연동 전이므로 인증은 `X-Event-Admin-Id` 헤더를 사용 중이며, 공통 응답 구조로는 `BaseResponse`를 사용하고 있습니다. 이 일관성을 유지하면서 아래 두 가지 API를 구현해 주십시오.

# Task
`Event` 도메인의 **"행사 정보 및 상태 수정(PATCH)"** API와 **"행사 삭제(DELETE)"** API를 동시에 구현하십시오.

---

# 1. API 명세서: 행사 정보 및 상태 수정
- **Endpoint:** `PATCH /api/v1/events/{eventId}`
- **Headers:** `X-Event-Admin-Id: {admin_id}` (임시 인증)
- **Path Variables:** `eventId` (Long)
- **Request Parameters:** `validateOnly` (Boolean, 기본값 false) - true일 경우 DB 반영 없이 유효성 검사만 수행
- **Request Body (EventUpdateReqDto):** `name`, `status`, `startDate`, `endDate`, `openTime`, `closeTime`, `locationAddress`, `thumbnailImageUrl` (선택적 업데이트)
- **Response (Success - 200):** `eventId`, `status`, `updatedAt` 반환

# 2. API 명세서: 행사 삭제
- **Endpoint:** `DELETE /api/v1/events/{eventId}`
- **Headers:** `X-Event-Admin-Id: {admin_id}` (임시 인증)
- **Path Variables:** `eventId` (Long)
- **Request Parameters:** `cascade` (Boolean, 기본값 false) - 연결된 부스 데이터 삭제 여부
- **Response (Success - 200):** `eventId`, `deletedAt` 반환 (물리적 삭제 수행)

---

# Implementation Guide (핵심 구현 지침)

**1. 공통 비즈니스 로직 (권한 및 조회)**
- 두 API 모두 `eventId`로 행사를 조회하고 없으면 `EVENT_NOT_FOUND` 예외를 발생시킵니다.
- 조회된 행사의 `eventAdminId`와 요청 헤더의 `eventAdminId`가 일치하는지 확인하고, 불일치 시 `ACCESS_DENIED` 예외를 발생시킵니다.

**2. 행사 수정 로직의 특이사항**
- **상태 변경 제약:** Request Body로 들어온 `status`가 `OPEN`일 경우, 해당 행사의 `mapImageUrl`이 존재하는지(등록되어 있는지) 반드시 확인하십시오. 없을 경우 새로 추가할 ErrorCode(`MAP_IMAGE_REQUIRED_FOR_OPEN`)를 사용하여 예외를 던지십시오.
- **선택적 업데이트(Dirty Checking):** DTO로 들어온 값 중 `null`이 아닌 값들만 엔티티에 반영되도록 엔티티 내부에 `update` 메서드를 작성하십시오.

**3. 행사 삭제 로직의 특이사항**
- **상태 제약:** 현재 행사의 상태가 `OPEN`(진행 중)인 경우, 삭제를 거부하고 예외(`CANNOT_DELETE_OPEN_EVENT`)를 발생시키십시오. (FINISHED나 CLOSED 상태일 때만 삭제 가능하도록 유도)
- **Cascade 파라미터:** 아직 Booth 도메인이 완벽히 구현되지 않았으므로, 파라미터는 받되 현재는 `eventRepository.delete(event)`만 수행하도록 작성하십시오.
- 응답에는 현재 시각을 `deletedAt`으로 담아 반환하십시오. (`EventDeleteResDto` 활용)

**4. ErrorCode 추가**
- `MAP_IMAGE_REQUIRED_FOR_OPEN` (HttpStatus.BAD_REQUEST, "지도 이미지 등록 전에는 OPEN 상태로 변경할 수 없습니다.")
- `CANNOT_DELETE_OPEN_EVENT` (HttpStatus.CONFLICT, "진행 중(OPEN)인 행사는 바로 삭제할 수 없습니다. 종료 처리 후 삭제해 주세요.")

**5. 테스트 코드 보강**
- `EventServiceTest`에 권한 없음, 오픈 시 지도 이미지 누락, 진행 중 행사 삭제 시도 등 주요 실패 케이스와 정상 수정/삭제 성공 케이스를 추가하십시오.

---

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙을 **반드시** 준수하여 코드를 작성하십시오. 특히 import 순서와 와일드카드 사용 금지를 엄격히 지켜주십시오.
해당 파일들을 참고해서 규칙을 확인하세요
[checkstyle.xml](../../config/checkstyle/checkstyle.xml)
[intellij-java-codestyle.xml](../../config/codestyle/intellij-java-codestyle.xml)
[STYLE_SETUP.md](../../config/STYLE_SETUP.md)
