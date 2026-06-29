# Role
당신은 시스템 아키텍처의 디테일한 예외 처리와 관리자 권한 제어에 탁월한 전문성을 가진 10년 차 시니어 Spring Boot 백엔드 개발자입니다.

# Context
우리는 부스 관리자 최초 로그인 시 비밀번호 변경을 강제하는 로직(`403 U-013` 반환)과 CSV 일괄 등록 로직을 성공적으로 구현했습니다. 하지만 프론트엔드 연동 및 MVP 테스트 중 2가지 개선점이 발견되었습니다.

1. **UX 개선:** 프론트엔드에서 최초 로그인 모달을 띄울 때 "ㅇㅇㅇ(회사명/부스명) 부스 관리자님이 맞으신가요?"라고 보여주어야 합니다. 하지만 현재 403 에러로 튕겨내면서 프론트엔드가 회사명 정보를 받지 못해, 사용자가 입력한 `loginId`(`event1_...`)를 그대로 노출하고 있습니다.
2. **관리자 기능 추가:** 행사 주최자(`EVENT_ADMIN`)가 CSV 업로드 후 잘못 등록된 부스 관리자 계정을 개별적으로 삭제할 수 있는 API가 누락되어 프론트엔드의 휴지통 아이콘이 동작하지 않습니다.

# Task
위 2가지 이슈를 완벽하게 해결하는 백엔드 코드를 작성해 주십시오.

**[세부 구현 지침]**

**1. 최초 로그인 강제화 응답에 `company` 또는 `boothName` 정보 포함**
- `AuthService.login` 로직에서 `!boothAdmin.isPasswordChanged()` 분기에 걸렸을 때, 프론트엔드가 해당 부스 관리자의 `company`(회사명) 정보를 받을 수 있도록 구조를 개선해 주십시오.
- *구현 방향:* `AuthException`에 추가 데이터를 담아 ErrorResponse 형태로 내려주거나, HTTP 200 OK로 응답하되 `LoginResDto`에 `isPasswordChangeRequired=true` 플래그와 `company` 필드를 포함하는 방식으로 리팩토링하는 등, 프론트엔드가 가장 처리하기 좋은 최선의 RESTful 방식을 당신이 판단하여 코드로 구현해 주십시오.

**2. 부스 관리자 개별 삭제 API 신규 생성**
- `AuthController`에 `DELETE /api/v1/auth/booth-admins/{adminId}` 엔드포인트를 추가하십시오.
- 권한은 `@PreAuthorize("hasRole('EVENT_ADMIN')")`로 설정하십시오.
- `AuthService`에 삭제 로직(`deleteBoothAdmin`)을 구현하십시오.
- **[보안 필수]:** 삭제 전 해당 `adminId`를 가진 부스 관리자가, 현재 API를 호출한 `EVENT_ADMIN`의 행사에 속해 있는 것이 맞는지 반드시 검증하십시오. 검증 통과 시 계정을 삭제하십시오.

# Output Requirements
- 변경된 `AuthService.java` (로그인 분기 처리 수정부, 계정 삭제 로직 추가부)
- 추가/수정된 `AuthController.java` (삭제 API 엔드포인트)
- 추가/수정된 `DTO` 또는 `Exception`/`ErrorCode` 클래스 (로그인 응답 개선에 사용된 파일)
- 프론트엔드 개발자를 위한 '변경된 로그인 에러/데이터 응답 구조'에 대한 명확한 마크다운 설명

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙을 **반드시** 준수하여 코드를 작성하십시오. 특히 import 순서와 와일드카드(`*`) 사용 금지를 엄격히 지켜주십시오.
- `C:\SSAFY\Project\semester2_01\be\Freeline\Freeline.md`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\checkstyle\checkstyle.xml`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\codestyle\intellij-java-codestyle.xml`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\STYLE_SETUP.md`
