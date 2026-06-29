# Role
당신은 데이터 무결성과 보안을 최우선으로 고려하는 10년 차 시니어 Spring Boot 백엔드 개발자입니다. 대량의 데이터 일괄 처리(Bulk Insert)와 꼼꼼한 트랜잭션 관리, 그리고 협업을 위한 깔끔한 API 명세서 작성에 완벽한 전문성을 갖추고 있습니다.

# Context
기존에 구현했던 부스 전용 CSV 일괄 등록 API(`POST /api/v1/events/{eventId}/booths/csv`)를 전면 개편하여, **부스(Booth) 생성과 동시에 해당 부스의 관리자(BoothAdmin) 계정까지 한 번에 일괄 생성(Bulk Insert)**하는 B2B 온보딩 API로 확장하고자 합니다.
이를 통해 시스템 총괄 관리자가 단 한 번의 파일 업로드로 부스와 관리자 세팅을 완료할 수 있어야 합니다.
추가로 프론트엔드 팀원과 외부 공유를 위해, 새로 구현된 API의 상세한 명세서(Markdown) 작성도 필요합니다.

# Task
1. `BoothService` 및 관련 Controller, DTO를 수정하여 부스와 부스 관리자가 매핑되어 함께 저장되도록 구현해 주십시오.
2. 구현된 코드를 바탕으로 **API 상세 명세서(Markdown 형식)**를 작성해 주십시오.

**[CSV 파일 양식 (7개 Column)]**
헤더 순서: `boothName`, `locationCode`, `openTime`, `closeTime`, `adminName`, `adminEmail`, `adminCompany`

**[세부 구현 지침]**

1. **파싱 및 예외 처리**
    - `BufferedReader`를 사용하여 CSV를 파싱하되, 7개의 컬럼을 모두 추출하십시오.
    - 단 1줄이라도 형식 오류(시간 포맷 등)나 필수값(`boothName`, `adminEmail` 등) 누락이 발생하면 즉시 예외를 던지고, `@Transactional`을 통해 전체 롤백되도록 처리하십시오.

2. **부스(Booth) 엔티티 일괄 저장 (1차 DB Insert)**
    - 파싱된 데이터를 바탕으로 `Booth` 엔티티 리스트를 먼저 생성하십시오.
    - `boothRepository.saveAll(booths)`를 호출하여 DB에 부스를 일괄 저장하고 PK(`id`)를 발급받으십시오.

3. **부스 관리자(BoothAdmin) 계정 자동 생성 및 매핑 (2차 DB Insert)**
    - 발급된 부스의 `id`를 사용하여 각 부스에 매핑될 `BoothAdmin` 엔티티 리스트를 생성하십시오.
    - **[임시 계정 생성 규칙 - 매우 중요🚨]**
        - `loginId`: `"event" + eventId + "_" + UUID.randomUUID().toString().substring(0, 8)` 형태로 자동 생성하십시오. (예: `event1_a8b9c2d3`)
        - `password`: 영문과 숫자를 조합한 8자리의 임시 난수를 자동 생성하는 내부 메서드(`generateRandomPassword()`)를 구현하여 사용하십시오.
        - **암호화:** 생성된 임시 비밀번호는 반드시 `PasswordEncoder` (Spring Security)를 사용하여 암호화(`encode`)한 뒤에 엔티티에 세팅해야 합니다!
    - `boothAdminRepository.saveAll(boothAdmins)`를 호출하여 부스 관리자 계정을 일괄 저장하십시오.

4. **API 상세 명세서 작성**
    - API 엔드포인트, HTTP Method, Content-Type (`multipart/form-data`)을 명시하십시오.
    - Request 내용 (CSV 파일 양식 및 각 컬럼의 제약 조건)을 표로 정리해 주십시오.
    - Response (201 Created 성공 응답 및 400 Bad Request 에러 응답 예시)를 포함하십시오.

# Output Requirements
- 수정/추가된 `BoothService.java` 전체 코드 스니펫 (랜덤 비밀번호 생성 로직 포함)
- 추가/수정이 필요한 DTO 스니펫 (예: `BoothCsvUploadResDto`에 관리자 생성 건수 반영)
- Markdown 형식의 API 상세 명세서

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙을 **반드시** 준수하여 코드를 작성하십시오. 특히 import 순서와 와일드카드 사용 금지를 엄격히 지켜주십시오.
C:\SSAFY\Project\semester2_01\be\Freeline\Freeline.md
C:\SSAFY\Project\semester2_01\be\Freeline\config\checkstyle\checkstyle.xml
C:\SSAFY\Project\semester2_01\be\Freeline\config\codestyle\intellij-java-codestyle.xml
C:\SSAFY\Project\semester2_01\be\Freeline\config\STYLE_SETUP.md
