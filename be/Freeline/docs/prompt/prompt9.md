# Role
당신은 주어진 API 명세서를 바탕으로 Spring Boot 기반의 백엔드 코드를 완벽하게 구현해내는 수석 백엔드 엔지니어입니다.

# Task
`Event` 도메인의 세 번째 API인 **"행사 상세 정보 조회"** 기능을 구현해야 합니다. 아래 제공된 API 명세서를 꼼꼼히 분석하여 필요한 모든 계층(DTO, Exception, Converter, Service, Controller)의 코드를 작성 및 수정해 주십시오.
아래 내용을 읽고 오류가 있거나 수정사항이 필요하다면 이유 근거와 대안을 제시하고, 그렇기 않다면 구현하세요.

추가로 방금 응답 내역([answer8.md](../answer/answer8.md))에 대해서는 다음 내용을 참고하세요

1. 상세 조회 명세 확정 (코덱스 피드백 반영)
조회 권한 정책: ROLE이 **'행사 주최자'**로 되어 있네요. 따라서 이 API는 주최자가 자신이 생성한(또는 관리하는) 행사의 상세 정보를 보기 위한 용도로 설계하겠습니다.
응답 DTO (EventDetailResDto): 목록 조회보다 훨씬 자세한 모든 필드(행사명, 설명, 기간, 시간, 주소, 이미지, 상태 등)를 포함하여 응답하도록 만듭니다.
---

# API 명세서: 행사 상세 정보 조회
- **Endpoint:** `GET /api/v1/events/{eventId}`
- **Headers:** `Authorization: Bearer {access_token}`
- **Path Variables:** `eventId` (Long, 조회할 행사 고유 번호)
- **Request Parameters:** `includeBooths` (Boolean, 필수X, 기본값 false)
- **Response (Success - 200):**
  ```json
  {
    "success": true,
    "message": "행사 상세 정보를 성공적으로 조회했습니다.",
    "data": {
      "eventId": 102,
      "eventAdminId": 5,
      "name": "2026 SSAFY 도서 축제",
      "description": "IT 서적과 굿즈를 만날 수 있는 특별한 전시회입니다.",
      "authCode": "SSAFY_BOOK_2026",
      "startDate": "2026-04-01",
      "endDate": "2026-04-03",
      "openTime": "09:00:00",
      "closeTime": "18:00:00",
      "locationAddress": "서울특별시 강남구 테헤란로 212",
      "thumbnailImageUrl": "[https://cdn.freeline.com/thumb.jpg](https://cdn.freeline.com/thumb.jpg)",
      "mapImageUrl": "[https://cdn.freeline.com/maps/event-102-map.png](https://cdn.freeline.com/maps/event-102-map.png)",
      "status": "OPEN",
      "createdAt": "2026-03-01T10:00:00Z",
      "updatedAt": "2026-03-09T08:54:00Z",
      "booths": [ // includeBooths=true 일 때만 포함 (현재는 빈 리스트로 반환해도 무방)
        {
          "boothId": 1,
          "name": "민음사 부스",
          "locationCode": "A-01",
          "waitingStatus": "SMOOTH"
        }
      ]
    }
  }

Implementation Guide (구현 지침)
1. DTO 설계 (EventDetailResDto)

명세서의 응답 JSON 구조에 맞게 EventDetailResDto를 생성하십시오.

내부 정적 클래스 혹은 별도 파일로 부스 요약 정보를 담을 BoothSummaryDto를 만들고, List<BoothSummaryDto> booths 필드를 추가하십시오.

기존 Event 엔티티의 title 필드는 API 명세서의 name으로 매핑되어야 합니다.

주의: authCode, mapImageUrl, eventAdminId 등 현재 Event 엔티티에 존재하지 않는 필드가 있다면, 우선 DTO에 필드는 만들어두되 null을 반환하도록 처리하거나 엔티티에 해당 필드를 추가하십시오.

2. ErrorCode 및 예외 처리

ErrorCode Enum에 EVENT_NOT_FOUND(HttpStatus.NOT_FOUND, "E-002", "해당 행사를 찾을 수 없습니다.")를 추가하십시오.

DB에서 eventId로 행사를 찾지 못할 경우 EventException(ErrorCode.EVENT_NOT_FOUND)를 발생시키십시오.

3. 로직 구현 (Converter, Service, Controller)

Converter: Event 엔티티를 EventDetailResDto로 변환하는 로직을 작성하십시오.

Service: getEventDetail(Long eventId, Boolean includeBooths) 메서드를 구현하십시오. (현재 부스 도메인이 없다면 includeBooths가 true여도 빈 리스트(Collections.emptyList())를 반환하도록 임시 구현합니다.)

Controller: @GetMapping("/{eventId}")를 추가하고 Swagger @Operation 애노테이션을 적용하십시오. 파라미터로 @RequestParam(required = false, defaultValue = "false") Boolean includeBooths를 받으십시오. 응답은 BaseResponse<EventDetailResDto> 구조를 유지하십시오.

프로젝트 제약사항 및 코드 스타일 (Strict)
구현간 아래의 팀 코드 규칙을 반드시 준수하세요
C:\SSAFY\Project\semester2_01\be\Freeline\Freeline.md
C:\SSAFY\Project\semester2_01\be\Freeline\config\checkstyle\checkstyle.xml
C:\SSAFY\Project\semester2_01\be\Freeline\config\codestyle\intellij-java-codestyle.xml
C:\SSAFY\Project\semester2_01\be\Freeline\config\STYLE_SETUP.md
