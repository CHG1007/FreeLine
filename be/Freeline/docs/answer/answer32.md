# 기능 구현 작업 범위 분석 보고서

## 0. 분석 범위와 결론 요약

- 레퍼런스 `C:\SSAFY\Project\map\drawing-map`은 `HTML + CSS + Vanilla JS + Python(SimpleHTTPServer + OpenCV)` 조합으로 만든 단일 프로토타입이다.
- 현재 메인 백엔드 `Freeline`에는 이미 `com.freeline.domain.boothmap` 도메인이 존재하므로, 지도 조회와 부스 영역 저장의 기초 뼈대는 있다.
- 반면 현재 프론트엔드 `C:\SSAFY\Project\semester2_01\fe`에는 총괄 관리자용 웹 화면이 없고, `sample_app` 기반 Expo 모바일 앱만 존재한다.
- 따라서 실제 이식 작업은 "기존 boothmap 백엔드 확장 + 관리자용 프론트 신규 화면 구축"이 핵심이며, 난이도는 프론트가 더 크다.
- 특히 레퍼런스의 핵심 UX는 "배경 이미지 업로드 -> 자동 분석 또는 수동 배치 -> 드래그/리사이즈 -> 부스 정보 편집 -> 일괄 저장"인데, 현재 백엔드는 "개별 부스 영역 비율 저장"까지만 구현되어 있어 저장 단위가 맞지 않는다.

---

## 1. 레퍼런스 코드 분석 요약

### 1-1. 프론트엔드 핵심 동작

레퍼런스 프론트엔드는 `index.html`, `style.css`, `script.js`로 구성되어 있으며, 동작 흐름은 아래와 같다.

1. 사용자가 이미지를 드래그 앤 드롭 또는 파일 선택으로 업로드한다.
2. 업로드 이미지를 `data:image/...;base64,...` 형태로 읽어 `/api/analyze`로 전송한다.
3. Python 서버가 분석 결과를 반환하면, `hall` 정보와 `booths` 목록으로 편집 화면을 렌더링한다.
4. 각 부스는 `position: absolute` 기반 `div`로 배치되며, `left/top/width/height = x/y/width/height * UNIT_PX` 방식으로 계산된다.
5. `view` 모드에서는 클릭 시 정보 모달만 열리고, `edit` 모드에서는 드래그와 리사이즈가 가능하다.
6. 드래그/리사이즈 종료 시 좌표와 크기를 격자 단위로 스냅한 뒤 `localStorage`에 저장한다.
7. 부스명, 설명, 색상은 모달에서 수정하고, JSON 다운로드로 전체 상태를 내보낸다.

### 1-2. 드래그/리사이즈 로직

- 드래그는 `mousedown` -> `mousemove` -> `mouseup` 이벤트 체인으로 처리한다.
- 컨테이너 바깥으로 나가지 않도록 `0 ~ (containerSize - boothSize)` 범위로 clamp 한다.
- 오른쪽 핸들은 우하단 방향 리사이즈, 왼쪽 핸들은 좌측 폭 조절과 함께 높이도 아래로 늘어나는 형태다.
- 스냅 단위는 최종적으로 `1/8 unit`이다.
  - 예: `Math.round(rawX * 8) / 8`
  - 즉 정수 격자뿐 아니라 `0.125` 단위 미세 조정이 가능하다.
- 최소 크기도 `0.125 unit`까지 허용한다.

### 1-3. 레퍼런스 JSON 스키마

레퍼런스의 저장 구조는 아래와 같다.

```json
{
  "hall": {
    "cols": 20,
    "rows": 17,
    "unitSizePixels": 45,
    "unitSizeMeters": 3
  },
  "booths": [
    {
      "id": "booth_0",
      "x": 0,
      "y": 0,
      "width": 4,
      "height": 8,
      "color": "#ebc5a6",
      "name": "",
      "description": ""
    }
  ],
  "bgImage": "data:image/png;base64,... 또는 업로드 이미지 URL"
}
```

핵심은 아래 3개다.

- 지도 레벨 메타데이터: `cols`, `rows`, `unitSizePixels`, `unitSizeMeters`
- 부스별 사각형 정보: `x`, `y`, `width`, `height`
- 배경 이미지: `bgImage`

### 1-4. Python 분석 서버 로직

`server.py`의 `/api/analyze`는 아래 흐름으로 동작한다.

1. base64 이미지를 디코딩해 OpenCV 이미지로 변환
2. HSV 색공간에서 회색 외곽선을 찾아 전시장 bounding box 추정
3. `hw / 20` 기준으로 unit size를 추정
4. 각 grid 셀 중심의 평균 색을 샘플링
5. 채도/명도 기준으로 유효 셀만 남김
6. 색상 거리와 인접성을 기준으로 셀들을 클러스터링
7. 클러스터의 최소/최대 좌표를 이용해 booth rectangle 생성
8. `hall + booths` JSON 반환

즉 레퍼런스의 자동 생성 기능은 "정확한 CAD 수준 인식"이 아니라 "색 블록 기반의 초안 생성"에 가깝다. 메인 프로젝트에 그대로 넣더라도 100% 자동화보다는 초안 생성 도구로 보는 것이 맞다.

---

## 2. 프론트엔드 환경 및 작업 범위 진단

### 2-1. 작업 타겟 폴더 진단

현재 프론트엔드 저장소 `C:\SSAFY\Project\semester2_01\fe`에는 관리자 웹 폴더가 없다.

- 존재하는 앱: `C:\SSAFY\Project\semester2_01\fe\sample_app`
- 프레임워크: `expo-router`, `react-native`, `react-native-web`
- 현재 지도 관련 화면: `C:\SSAFY\Project\semester2_01\fe\sample_app\app\(tabs)\map.tsx`
- 현재 `map.tsx` 상태: 단순 `"MAP"` 텍스트만 렌더링하는 placeholder

따라서 "총괄 관리자(Admin/Organizer) 화면이 위치한 폴더"는 현재 기준으로 **존재하지 않는다**고 판단하는 것이 정확하다. 가장 가까운 관련 폴더는 `sample_app/app/(tabs)`이지만, 이것은 방문자용 탭 구조이지 관리자용 에디터 구조가 아니다.

### 2-2. 프론트엔드 이식 전략

현 구조에서 가능한 선택지는 2개다.

#### 선택지 A. 현재 Expo 앱 내부에 관리자 에디터를 신규 구축

장점:

- 기존 프론트 저장소를 그대로 활용 가능
- API 클라이언트와 타입 공유가 쉬움

단점:

- 레퍼런스가 `DOM div + mouse event` 기반인데 현재 앱은 React Native 계열이라 그대로 옮길 수 없음
- 데스크톱 관리자용 정밀 드래그/리사이즈 UX를 React Native Web로 구현하면 공수가 커짐
- 업로드, 마우스 hover, absolute overlay, 미세 리사이즈는 일반 모바일 화면보다 웹 전용 처리 비중이 높음

#### 선택지 B. 관리자 웹을 별도 React 웹 프로젝트로 분리

장점:

- 레퍼런스 UX를 가장 자연스럽게 이식 가능
- `div`, `pointer events`, `drag-resize`, `HTML input[type=file]`를 그대로 활용 가능
- 관리자 페이지가 데스크톱 중심이라는 요구와 잘 맞음

단점:

- 저장소/배포 단위가 하나 더 늘어날 수 있음

현재 코드베이스만 놓고 보면 **선택지 B가 더 현실적**이다. 다만 이번 보고서는 현재 저장소 범위 기준으로 작성해야 하므로, 이하 목록은 "Expo 앱 내부에 관리자 화면을 추가한다면"을 기준으로 제안한다.

### 2-3. 신규 생성 및 수정 대상 파일 제안

#### 신규 생성 권장

- `C:\SSAFY\Project\semester2_01\fe\sample_app\app\(organizer)\events\[eventId]\map-editor.tsx`
  - 관리자 에디터 진입 화면
- `C:\SSAFY\Project\semester2_01\fe\sample_app\components\map-editor\MapEditorCanvas.tsx`
  - 배경 이미지 + 부스 박스 렌더링
- `C:\SSAFY\Project\semester2_01\fe\sample_app\components\map-editor\BoothBox.tsx`
  - 단일 부스 드래그/리사이즈
- `C:\SSAFY\Project\semester2_01\fe\sample_app\components\map-editor\MapUploadPanel.tsx`
  - 배경 이미지 업로드, 분석 요청, 미리보기
- `C:\SSAFY\Project\semester2_01\fe\sample_app\components\map-editor\BoothInfoModal.tsx`
  - 부스명/설명/색상/크기 정보 편집
- `C:\SSAFY\Project\semester2_01\fe\sample_app\hooks\useMapEditor.ts`
  - editor state, 선택 부스, 저장 payload 생성
- `C:\SSAFY\Project\semester2_01\fe\sample_app\services\booth-map.ts`
  - booth map API 호출
- `C:\SSAFY\Project\semester2_01\fe\sample_app\types\booth-map.ts`
  - 서버 DTO와 프론트 편집 모델 정의

#### 수정 필요

- `C:\SSAFY\Project\semester2_01\fe\sample_app\app\_layout.tsx`
  - organizer route group 추가 여부 반영
- `C:\SSAFY\Project\semester2_01\fe\sample_app\package.json`
  - 웹 편집용 라이브러리 추가 검토
- 기존 API 클라이언트 레이어가 있으면 해당 공통 fetch 유틸

### 2-4. 프론트 구현 시 주의사항

1. 레퍼런스의 `x, y, width, height`는 grid unit 기준이다.
2. 현재 백엔드는 ratio 기반이므로 프론트에서 아래 변환이 필요하다.

```text
xRatio = x / cols
yRatio = y / rows
widthRatio = width / cols
heightRatio = height / rows
```

3. 반대로 조회 시에는 ratio를 다시 grid 좌표로 환산해야 한다.
4. 현재 Expo 앱은 모바일 중심이므로, 실제 관리자 UX는 web 전용 스타일과 pointer handling 분기가 필요할 가능성이 높다.
5. 레퍼런스의 `localStorage` 임시 저장은 관리자 에디터에서도 유용하지만, 최종 저장 기준은 반드시 서버 DB여야 한다.

---

## 3. 백엔드 작업 범위 진단

### 3-1. 작업 타겟 패키지

현재 구조상 핵심 작업 패키지는 아래가 맞다.

- `com.freeline.domain.boothmap`
  - 지도 이미지와 부스 영역 저장의 중심 패키지
- `com.freeline.domain.event`
  - 행사 소유권 검증, 행사 상세 응답에 지도 정보 포함
- `com.freeline.domain.booth`
  - 부스 기본 정보와 연결
- `com.freeline.common.file`
  - 지도 이미지 업로드 재사용

즉 새 기능의 중심은 `event`가 아니라 **`boothmap` 도메인 확장**이다.

### 3-2. 현재 엔티티 적합성 분석

#### `EventMap`

현재 필드:

- `eventId`
- `imagePath`
- `visible`

판단:

- 배경 이미지 URL 저장 용도로는 적합하다.
- 하지만 레퍼런스의 `hall.cols`, `hall.rows`, `unitSizeMeters`, `snap granularity`를 저장할 필드가 없다.
- 따라서 "업로드된 지도 위에 비율 좌표만 덧씌우는 뷰어" 수준이면 충분하지만, "격자 기반 편집기"를 서버와 일관되게 유지하려면 메타데이터가 부족하다.

권장 추가 필드:

- `gridCols`
- `gridRows`
- `unitSizeMeters`
- `snapDivisor`

`unitSizePixels`는 화면 렌더링 값이므로 서버 저장 필수는 아니다. 반면 `gridCols`, `gridRows`, `unitSizeMeters`는 비즈니스 의미가 있어 저장 가치가 높다.

#### `BoothMapArea`

현재 필드:

- `eventMapId`
- `boothId`
- `xRatio`
- `yRatio`
- `widthRatio`
- `heightRatio`

판단:

- 레퍼런스의 `x, y, width, height`를 직접 저장하지는 않지만, **정규화 비율 저장 방식**으로는 충분히 적합하다.
- 오히려 ratio 방식은 이미지 실제 픽셀 크기가 달라져도 반응형 렌더링에 유리하다.
- 따라서 이 엔티티는 굳이 `x`, `y`, `width`, `height` 컬럼을 추가하지 않아도 된다.
- 단, 프론트와 API 문서에서 "grid unit <-> ratio 변환 규칙"을 명확히 고정해야 한다.

#### `Booth`

현재 필드:

- `name`
- `locationCode`
- `openTime`
- `closeTime`
- `isClosed`

판단:

- 레퍼런스 모달이 다루는 `name`은 이미 담을 수 있다.
- 하지만 `description`, `color`는 현재 `Booth`에 없다.
- 만약 관리자 에디터에서 단순 위치 편집만 하고, 부스 상세 설명은 다른 화면에서 관리한다면 현재 스키마로 충분하다.
- 반대로 레퍼런스처럼 에디터 모달 안에서 설명/색상까지 저장하려면 추가 설계가 필요하다.

권장 판단:

- 1차 범위에서는 `color`, `description`을 DB에 넣지 않고 프론트 편집 보조값으로만 사용
- 2차 범위에서 필요하면 `Booth` 또는 별도 `BoothProfile/BoothMapStyle` 성격의 구조로 확장

### 3-3. 현재 백엔드 구현 상태에서 확인된 갭

1. `BoothMapController`는 조회와 "부스 1개 영역 upsert"만 제공한다.
2. 관리자 에디터가 저장하기에는 API 단위가 너무 잘게 쪼개져 있다.
3. `EventMap` 생성/교체/노출 전환 API가 없다.
4. 행사 상세 DTO `EventDetailResDto`에는 `mapImageUrl` 필드가 있으나, `EventConverter`에서 현재 `null`로 고정하고 있어 응답에 실제 지도 URL이 내려가지 않는다.
5. 현재 `boothmap` 저장 로직은 event와 booth의 소속 일치만 검증하고, "이 요청을 보낸 사용자가 해당 행사 총괄 관리자냐"는 권한 검증은 없다.

즉 지금 상태는 "방문자 지도 조회용 API의 초석"은 있지만, "관리자 편집기 저장 파이프라인"은 완성되지 않은 상태다.

### 3-4. 신규 생성 또는 확장 필요 클래스

#### Controller

- 신규 권장: `BoothMapAdminController`
  - 관리자 편집기 조회
  - 지도 메타데이터 + 전체 부스 영역 일괄 저장
  - 필요 시 분석 요청

기존 `BoothMapController`는 방문자/일반 조회용으로 두고, 관리자 저장 API는 분리하는 편이 역할이 명확하다.

#### Service

- 신규 권장: `BoothMapAdminService`
  - 행사 소유권 검증
  - event map 생성/갱신
  - 기존 영역 삭제/추가/수정의 일괄 처리
- 선택 사항: `MapAnalysisService`
  - 레퍼런스의 Python 분석 기능을 서버에서 대체하려는 경우

#### DTO

- 신규 request DTO
  - `BoothMapEditorSaveReqDto`
  - `BoothMapEditorAreaReqDto`
  - `EventMapCreateReqDto` 또는 `EventMapUpsertReqDto`
  - 선택 사항: `MapAnalyzeReqDto`
- 신규 response DTO
  - `BoothMapEditorResDto`
  - `BoothMapEditorSaveResDto`
  - 선택 사항: `MapAnalyzeResDto`

#### Repository

새 Repository 클래스를 반드시 만들 필요는 없다. 대신 기존 Repository에 아래 메서드 추가는 필요할 수 있다.

- `EventMapRepository`
  - `findFirstByEventIdOrderByIdDesc`
  - 이미 존재
- `BoothMapAreaRepository`
  - `deleteAllByEventMapId(...)`
  - 또는 `deleteAllByEventMapIdAndBoothIdNotIn(...)`

즉 Repository는 신규 생성보다 **기존 확장**이 적절하다.

---

## 4. 통신 파이프라인(API 명세 초안)

### 4-1. 권장 저장 흐름

1. 프론트가 지도 이미지 파일을 업로드
2. 업로드 결과 URL을 받음
3. 편집기에서 부스 위치를 수정
4. 저장 시 지도 메타데이터 + 부스 배열을 한 번에 전송
5. 백엔드는 `EventMap`과 `BoothMapArea`를 트랜잭션으로 일괄 반영

### 4-2. 이미지 업로드 API

기존 공통 파일 업로드 API 재사용 가능:

- `POST /api/v1/files/event-maps`
- Content-Type: `multipart/form-data`

응답 예시:

```json
{
  "success": true,
  "data": {
    "originalFilename": "festival-map.png",
    "fileUrl": "https://cdn.freeline.com/event-maps/uuid.png"
  },
  "error": null,
  "timestamp": "2026-03-19 10:00:00"
}
```

### 4-3. 관리자 편집기 조회 API

- `GET /api/v1/admin/events/{eventId}/booth-map`

목적:

- 관리자 편집 화면 최초 진입 시 사용
- 행사 지도 URL, grid 설정, 부스 목록을 한 번에 내려줌

응답 초안:

```json
{
  "success": true,
  "data": {
    "eventId": 5,
    "eventMapId": 10,
    "mapImageUrl": "https://cdn.freeline.com/event-maps/map_v1.png",
    "grid": {
      "cols": 20,
      "rows": 17,
      "unitSizeMeters": 3,
      "snapDivisor": 8
    },
    "booths": [
      {
        "boothId": 101,
        "boothName": "A-1 미술관",
        "locationCode": "A-03",
        "xRatio": 0.1050,
        "yRatio": 0.2000,
        "widthRatio": 0.1450,
        "heightRatio": 0.1550
      }
    ]
  },
  "error": null,
  "timestamp": "2026-03-19 10:00:00"
}
```

### 4-4. 관리자 편집기 저장 API

- `PUT /api/v1/admin/events/{eventId}/booth-map`

요청 초안:

```json
{
  "eventMapId": 10,
  "mapImageUrl": "https://cdn.freeline.com/event-maps/map_v2.png",
  "visible": true,
  "grid": {
    "cols": 20,
    "rows": 17,
    "unitSizeMeters": 3,
    "snapDivisor": 8
  },
  "booths": [
    {
      "boothId": 101,
      "x": 2.0,
      "y": 4.0,
      "width": 3.0,
      "height": 2.0
    },
    {
      "boothId": 102,
      "x": 5.125,
      "y": 8.0,
      "width": 2.0,
      "height": 1.5
    }
  ]
}
```

서버 내부 저장 방식:

- `xRatio = x / cols`
- `yRatio = y / rows`
- `widthRatio = width / cols`
- `heightRatio = height / rows`

응답 초안:

```json
{
  "success": true,
  "data": {
    "eventId": 5,
    "eventMapId": 10,
    "savedBoothCount": 24,
    "updatedAt": "2026-03-19 10:00:00"
  },
  "error": null,
  "timestamp": "2026-03-19 10:00:00"
}
```

### 4-5. 선택 사항: 자동 분석 API

레퍼런스의 Python 기능을 유지하려면 아래 API를 별도 두는 것이 좋다.

- `POST /api/v1/admin/events/{eventId}/booth-map/analyze`

요청:

```json
{
  "imageUrl": "https://cdn.freeline.com/event-maps/raw-sketch.png"
}
```

응답:

```json
{
  "success": true,
  "data": {
    "grid": {
      "cols": 20,
      "rows": 17,
      "unitSizeMeters": 3,
      "snapDivisor": 8
    },
    "suggestedBooths": [
      {
        "x": 0,
        "y": 0,
        "width": 4,
        "height": 8
      }
    ]
  },
  "error": null,
  "timestamp": "2026-03-19 10:00:00"
}
```

다만 이 기능은 OpenCV 포팅 또는 Python 서브서비스 운영 이슈가 생기므로, 1차 구현 범위에서는 제외하고 "수동 편집기"부터 완성하는 것이 더 안전하다.

---

## 5. 권장 구현 순서

1. 백엔드에 관리자 편집기 조회/일괄 저장 API 추가
2. `EventDetailResDto.mapImageUrl` 누락 수정
3. 프론트에 관리자용 에디터 화면 신설
4. 수동 드래그/리사이즈 저장 기능 완성
5. 이후 필요 시 자동 분석 API를 2차로 추가

이 순서가 좋은 이유는 자동 분석이 없어도 핵심 기능인 "배경 지도 위 부스 위치 편집"은 먼저 완성할 수 있기 때문이다.

---

## 6. 최종 진단

현재 메인 프로젝트는 이 기능을 완전히 새로 시작해야 하는 상태는 아니다. 백엔드에는 `boothmap` 도메인, `event_maps`, `booth_map_areas` 테이블, 조회/개별 upsert API가 이미 있어 기반은 마련되어 있다. 그러나 실제 관리자용 인터랙티브 편집기를 붙이기에는 다음 3가지가 부족하다.

- 관리자 프론트 화면 자체가 없음
- 지도 메타데이터와 전체 부스를 한 번에 저장하는 API가 없음
- 권한 검증과 이벤트 소유권 기준의 관리자 저장 플로우가 없음

따라서 예상 작업 범위는 아래처럼 정리된다.

- 프론트엔드: 신규 관리자 에디터 화면/컴포넌트 대량 추가
- 백엔드: `boothmap` 관리자 저장 API 확장, DTO 추가, 권한 검증 보강
- DB: 최소 변경으로도 가능하나, 레퍼런스의 격자 편집 UX를 안정적으로 재현하려면 `EventMap`에 grid 메타데이터 컬럼 추가를 권장

결론적으로, **가장 적절한 이식 전략은 `boothmap` 도메인을 중심으로 백엔드를 확장하고, 프론트는 관리자 웹 화면을 사실상 신규 구축하는 방식**이다.
