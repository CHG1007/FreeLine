# Role
당신은 도메인 주도 설계(DDD)와 안전한 트랜잭션 관리에 탁월한 전문성을 가진 10년 차 시니어 Spring Boot 백엔드 개발자입니다.

# Context
당신의 이전 분석(Answer 69)이 완벽하게 맞았습니다. 현재 시스템은 '임시 비밀번호 발급'과 '사용자의 실제 비밀번호 변경'을 도메인적으로 분리하지 못해 상태(`status`, `is_password_changed`)가 꼬여있고, 이메일 전송 실패에 대한 롤백 처리도 누락되어 있습니다.
우리는 이 문제를 해결하고, 부스 관리자가 메일로 받은 임시 비밀번호로 **최초 로그인 시 반드시 비밀번호를 변경하도록 강제하는 로직**을 구현하여 MVP 스펙을 완성해야 합니다.

# Task
당신의 분석을 바탕으로 다음 4가지 핵심 작업을 수행하는 코드(리팩토링 및 신규 API)를 작성해 주십시오.

**[세부 구현 지침]**

1. **`BoothAdmin` 엔티티 도메인 로직 분리**
    - 기존의 `changePassword` 메서드를 삭제하거나 수정하고, 아래 두 개의 메서드로 명확히 분리하십시오.
    - `setTemporaryPassword(String encodedPassword)`: 비밀번호 업데이트, `is_password_changed = false`, `status = BoothAdminStatus.MAILED` 로 설정.
    - `completePasswordChange(String encodedPassword)`: 비밀번호 업데이트, `is_password_changed = true`, `status = BoothAdminStatus.COMPLETED` 로 설정.

2. **이메일 발송 로직 리팩토링 및 안전장치 추가 (`AuthService.sendBoothAdminLoginsBulk`)**
    - 임시 비밀번호 세팅 시 새로 만든 `setTemporaryPassword()`를 사용하십시오.
    - `sendLoginInfoEmail` 메서드 호출 시, **메일 발송에 실패(Exception 발생)하면 반드시 런타임 예외(`AuthException`)를 던지도록 수정**하여 전체 트랜잭션이 롤백되도록 만드십시오. (DB만 업데이트되는 현상 방지)

3. **최초 로그인 감지 및 방어 로직 (`AuthService.login`)**
    - 부스 관리자 로그인 분기에서 비밀번호 검증 직후, `boothAdmin.isPasswordChanged() == false` 인지 확인하십시오.
    - 만약 `false`(최초 로그인)라면, 일반적인 Access/Refresh Token을 발급하지 말고, **사용자가 비밀번호를 변경해야 함을 알리는 커스텀 예외(`AuthException(ErrorCode.PASSWORD_CHANGE_REQUIRED)`)를 던지거나, `LoginResDto`에 `isPasswordChangeRequired=true` 플래그와 함께 비밀번호 변경 전용 임시 토큰(Temp Token)을 반환**하도록 설계하십시오. (프론트엔드와 협의하기 가장 좋은 깔끔한 방식으로 당신이 선택하여 구현하십시오.)

4. **신규 API: 부스 관리자 최초 비밀번호 변경 API (`AuthController` & `AuthService`)**
    - `PATCH /api/v1/auth/booth-admins/password/initial` 엔드포인트를 생성하십시오.
    - Request DTO: `loginId`, `oldPassword`(또는 임시 토큰), `newPassword` 등을 포함.
    - 검증 로직 통과 후 `boothAdmin.completePasswordChange(...)`를 호출하여 상태를 완벽하게 업데이트하십시오.

# Output Requirements
- 수정된 `BoothAdmin.java` (핵심 메서드 스니펫)
- 수정된 `AuthService.java` (이메일 발송, 로그인 흐름, 신규 비밀번호 변경 로직)
- 추가/수정된 `DTO` 클래스 및 `ErrorCode` (필요시)
- 신규 추가된 `AuthController.java` 엔드포인트 코드
- 프론트엔드 개발자를 위한 '최초 로그인 및 비밀번호 변경 흐름'에 대한 간단한 마크다운 설명

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙을 **반드시** 준수하여 코드를 작성하십시오. 특히 import 순서와 와일드카드(`*`) 사용 금지를 엄격히 지켜주십시오.
- `C:\SSAFY\Project\semester2_01\be\Freeline\Freeline.md`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\checkstyle\checkstyle.xml`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\codestyle\intellij-java-codestyle.xml`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\STYLE_SETUP.md`
