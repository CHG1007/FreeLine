# Role
당신은 시스템 보안(Security)과 예외 처리(Exception Handling)에 탁월한 전문성을 가진 10년 차 시니어 Spring Boot 백엔드 개발자입니다.

# Context
최근 시스템 중간 평가에서 보안 취약점이 발견되었습니다. 사용자가 PPT 파일의 확장자를 `.csv`나 `.jpg`로 변조(Extension Spoofing)하여 업로드할 경우, 시스템이 이를 필터링하지 못하고 파싱 에러를 발생시키거나 비정상적인 파일을 그대로 저장하는 문제가 있습니다.
우리는 시스템 내에 존재하는 모든 파일 업로드 기능(CSV 및 이미지)에 대해, 단순 확장자 검사가 아닌 **실제 데이터 검증(Magic Number 및 파싱 무결성 검증)**을 적용하여 완벽한 방어 로직을 구축해야 합니다.

# Task
프로젝트 내의 파일 업로드 로직(CSV 파싱 및 S3 이미지 업로드 등)을 전수 조사하고, 아래의 세부 구현 지침에 따라 확장자 변조 공격을 막는 예외 처리 코드를 작성해 주십시오.

**[🚨 핵심 주의사항: 사이드 이펙트 방지 및 기존 기능 보존]**
- **반드시 기존 비즈니스 로직과 기능들에 영향을 미치지 않아야 합니다.**
- 보안 방어 로직과 예외 처리(`try-catch`, `ImageIO` 검증 등)를 추가하더라도, 정상적인 형식의 CSV 파일이나 정상적인 이미지 파일을 업로드하는 **기존의 정상 흐름(Happy Path)은 단 1%의 기능 저하나 오류 없이 기존처럼 완벽하게 동작**해야 합니다. 오직 '비정상적인 파일'에 대해서만 예외를 던지십시오.

**[세부 구현 지침]**

**1. CSV 파일 업로드 예외 처리 강화 (`BoothCsvUploadService` 등)**
- CSV 파일을 파싱하는 로직(`BufferedReader`, `OpenCSV` 등) 전체를 `try-catch` 블록으로 안전하게 감싸십시오.
- 파싱 도중 포맷이 맞지 않거나(예: 변조된 PPT 파일) 인코딩 에러가 발생하면, 시스템 에러를 노출하지 말고 커스텀 예외인 `AuthException(ErrorCode.INVALID_CSV_FORMAT)`을 던지도록 처리하십시오.

**2. 이미지 파일 업로드 무결성 검증 (S3 업로드 서비스 등)**
- 부스 이미지, 행사 이미지 등 `MultipartFile`을 다루는 모든 이미지 업로드 메서드 진입점에 `ImageIO.read(multipartFile.getInputStream())` 검증 로직을 추가하십시오.
- `ImageIO.read()`의 결과가 `null`인 경우(즉, 실제 이미지가 아닌 변조된 파일인 경우), 업로드를 즉시 중단하고 `AuthException(ErrorCode.INVALID_IMAGE_FORMAT)`을 던지도록 처리하십시오.

**3. ErrorCode 추가**
- `ErrorCode.java` (또는 관련 에러 Enum)에 아래 두 가지 에러 코드를 추가하십시오.
    - `INVALID_CSV_FORMAT` (400 BAD_REQUEST, "파일 형식이 올바르지 않습니다. 정상적인 CSV 파일인지 확인해 주세요.")
    - `INVALID_IMAGE_FORMAT` (400 BAD_REQUEST, "지원하지 않는 이미지 포맷이거나 손상된 파일입니다.")

# Output Requirements
- 수정된 `BoothCsvUploadService.java` (또는 CSV 업로드 관련 서비스) 핵심 코드 스니펫
- 수정된 이미지 업로드 서비스(`S3UploadService` 등 관련 클래스) 핵심 코드 스니펫
- 추가된 `ErrorCode.java` 부분
- 프론트엔드 연동을 위한 에러 응답 구조 설명 (간단히)

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙을 **반드시** 준수하여 코드를 작성하십시오. 특히 import 순서와 와일드카드(`*`) 사용 금지를 엄격히 지켜주십시오.
- `C:\SSAFY\Project\semester2_01\be\Freeline\Freeline.md`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\checkstyle\checkstyle.xml`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\codestyle\intellij-java-codestyle.xml`
- `C:\SSAFY\Project\semester2_01\be\Freeline\config\STYLE_SETUP.md`
