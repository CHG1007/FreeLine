# Role
당신은 프로젝트의 보안 표준을 통합하고 레거시 코드를 현대화하는 수석 백엔드 엔지니어입니다.

# Context
현재 프로젝트의 `QR` 도메인에 있는 `POST /api/v1/qr/scan` (QR 도착 확인) API는 최근 도입된 JWT 인증 체계를 아직 반영하지 못했습니다.
따라서 방문자 식별을 위해 `QrScanReqDto`의 Request Body로 `visitorId`를 직접 입력받고 있는 보안 취약점(Tech Debt)이 존재합니다.
(참고로 `QrService` 내부에도 `visitor 인증이 붙으면...` 이라는 TODO 주석이 남아있습니다.)

# Target Path
- 백엔드 코드 위치: `C:\SSAFY\Project\semester2_01\be\Freeline\src\main\java\com\freeline\domain\qr`
- 위 경로 하위의 Controller, Service, DTO 클래스를 수정해야 합니다.

# Task
`QR` 도메인의 도착 확인 로직을 JWT `Authentication` 기반으로 전면 리팩토링하십시오.

## 세부 구현 지침 (Strict)
1. **`QrScanReqDto.java` 수정:**
    - DTO 내부에 있는 `visitorId` 필드를 완전히 삭제하십시오. (오직 `qrCode` 필드만 남아야 합니다.)

2. **`QrController.java` 수정:**
    - `scanQr` 메서드의 파라미터에 `Authentication authentication`을 추가하십시오.
    - `Long visitorId = Long.valueOf(authentication.getName());` 을 통해 토큰에서 사용자 ID를 추출하십시오.
    - 추출한 `visitorId`와 수정된 `requestDto`를 서비스로 넘겨주십시오.

3. **`QrService.java` 수정:**
    - 기존에 남아있던 `TODO: visitor 인증이 붙으면...` 주석을 삭제하십시오.
    - 메서드 시그니처나 로직을 수정하여, DTO에서 `visitorId`를 꺼내는 대신 컨트롤러에서 넘겨받은 `visitorId` 파라미터를 사용하도록 변경하십시오.
    - 기존의 핵심 비즈니스 로직(QR 검증, Redis Lock, 상태 전이 등)은 **절대 훼손하지 마십시오.**

# Output Requirements
- 리팩토링이 완료된 `QrScanReqDto.java`, `QrController.java`, `QrService.java` (수정된 메서드 부분만) 코드를 출력해 주십시오.

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙과 첨부된 참조 파일의 스타일을 **반드시** 준수하여 코드를 작성하십시오. 특히 기존 프로젝트의 Error 응답 규격과 일관성을 유지하십시오.
[checkstyle.xml](../../config/checkstyle/checkstyle.xml)
[intellij-java-codestyle.xml](../../config/codestyle/intellij-java-codestyle.xml)
[STYLE_SETUP.md](../../config/STYLE_SETUP.md)
[Freeline.md](../../Freeline.md)
