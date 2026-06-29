# Context
Spring Boot 기반의 백엔드 애플리케이션에서 관리자가 행사(Event)에 속할 부스(Booth) 목록을 CSV 파일로 일괄 등록하는 기능을 구현해야 합니다.
`Booth` 엔티티는 이미 구현되어 있으며, 전달받은 `.csv` 파일을 파싱하여 한 번에 여러 개의 부스를 DB에 저장(`saveAll`)하는 API가 필요합니다.

# Task
`BoothController`, `BoothService`, `BoothRepository`를 수정/생성하여 CSV 일괄 업로드 및 파싱, DB 저장 로직을 완벽하게 구현해 주십시오.

**[세부 구현 지침]**

1. **의존성 (build.gradle)**
    - CSV 파싱을 위해 `opencsv` 또는 `commons-csv` 라이브러리가 필요하다면 `build.gradle`에 추가할 의존성 코드를 제시해 주십시오. (또는 외부 라이브러리 없이 `BufferedReader`를 통한 견고한 파싱도 무방합니다.)

2. **Controller 계층 (`BoothController.java`)**
    - `@PostMapping("/api/v1/events/{eventId}/booths/csv")` 엔드포인트를 생성하십시오.
    - `@PathVariable("eventId") Long eventId` 와 `@RequestPart("file") MultipartFile file`을 파라미터로 받으십시오.
    - 성공 시 201 Created 상태 코드와 함께 저장된 부스의 총 개수를 응답 객체에 담아 반환하십시오.

3. **Service 계층 (`BoothService.java`)**
    - `@Transactional`을 반드시 선언하여, 파싱이나 저장 중 단 하나의 로우(row)라도 에러가 나면 전체가 롤백되도록 처리하십시오.
    - `MultipartFile`의 InputStream을 읽어 CSV의 첫 줄(헤더)은 건너뛰고, 2번째 줄부터 데이터를 읽으십시오.
    - 읽어들인 데이터를 `Booth` 엔티티로 변환하십시오.
        - `eventId`: Path Variable로 받은 값 맵핑
        - `name`: 필수값 (없으면 예외 발생 처리)
        - `locationCode`: 빈 문자열이면 null 처리
        - `openTime`, `closeTime`: "HH:mm:ss" 포맷 파싱 (빈 문자열이면 null 처리)
        - `emergencyClosed`: `false`로 기본값 셋팅
    - `boothRepository.saveAll(booths)`를 통해 일괄 저장하십시오.
    - 파싱 중 시간 포맷 오류나 필수값 누락 시 명확한 에러 메시지(예: "CSV 파싱 오류: 3번째 줄의 openTime 포맷이 잘못되었습니다.")를 담아 커스텀 예외 또는 `IllegalArgumentException`을 던지십시오.

4. **Repository 계층 (`BoothRepository.java`)**
    - JpaRepository를 상속받고 있다면 기본 제공되는 `saveAll`을 사용하면 되므로, 별도로 추가할 메서드가 없다면 생략해도 좋습니다.

# Output Requirements
- `build.gradle`에 추가할 내용 (필요 시)
- `BoothController.java` 신규/추가 코드 스니펫
- `BoothService.java` 신규/추가 코드 스니펫 (CSV 파싱 로직 포함)

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙을 **반드시** 준수하여 코드를 작성하십시오. 특히 import 순서와 와일드카드 사용 금지를 엄격히 지켜주십시오.
[STYLE_SETUP.md](../../config/STYLE_SETUP.md)
[intellij-java-codestyle.xml](../../config/codestyle/intellij-java-codestyle.xml)
[checkstyle.xml](../../config/checkstyle/checkstyle.xml)
[Freeline.md](../../Freeline.md)
