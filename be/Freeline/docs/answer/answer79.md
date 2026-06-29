# Prompt 79 Gap Analysis Report

## 한 줄 결론
현재 목표 기능의 종합 준비도는 **45%**입니다. 백엔드는 `boothName`, `waitingCount`까지는 제공 가능하지만 `estimatedWaitTime`이 `GET /api/v1/boothmaps/events/{eventId}` 응답에 없고, 프론트는 보기 모드의 박스-only 표현은 일부 구현되어 있으나 **박스 클릭, 선택 상태, 우측 상세 패널 UI**가 아직 연결되어 있지 않습니다.

## 조사 범위
- 백엔드
  - `be/Freeline/src/main/java/com/freeline/domain/boothmap/dto/response/BoothMapResDto.java`
  - `be/Freeline/src/main/java/com/freeline/domain/boothmap/dto/response/BoothMapAreaResDto.java`
  - `be/Freeline/src/main/java/com/freeline/domain/boothmap/service/BoothMapService.java`
  - `be/Freeline/src/main/java/com/freeline/domain/waiting/service/WaitingService.java`
  - `be/Freeline/src/main/java/com/freeline/domain/waiting/service/WaitingPolicyResolver.java`
- 프론트엔드
  - `fe/freeline-super/src/app/events/[eventId]/page.tsx`
  - `fe/freeline-super/src/components/map/BoothMapEditor.tsx`
  - `fe/freeline-super/src/components/map/BoothSearchModal.tsx`
  - `fe/freeline-super/src/lib/api/boothMap.ts`

## Backend As-Is

| 점검 항목 | 현재 상태 | 근거 | 판단 |
| --- | --- | --- | --- |
| `GET /api/v1/boothmaps/events/{eventId}` 기본 응답 구조 | 구현됨 | `BoothMapResDto`는 `eventId`, `eventMapId`, `mapImageUrl`, `booths`, `drafts`만 제공함. `be/Freeline/src/main/java/com/freeline/domain/boothmap/dto/response/BoothMapResDto.java:10-25` | 지도 + 부스 영역 조회 API 자체는 준비됨 |
| `boothName` 제공 여부 | 구현됨 | `BoothMapAreaResDto`에 `boothName` 필드가 있고 `BoothMapService.toBoothMapAreaResDto()`에서 `booth.getName()`을 매핑함. `BoothMapAreaResDto.java:18-19`, `BoothMapService.java:234-245` | 목표 기능 요구사항 충족 |
| `waitingCount` 제공 여부 | 구현됨 | `BoothMapAreaResDto`에 `waitingCount` 필드가 있고, 서비스에서 `countByBoothIdAndStatusIn(...)`로 계산 후 응답에 담음. `BoothMapAreaResDto.java:24-25`, `BoothMapService.java:232-245` | 목표 기능 요구사항 충족 |
| `estimatedWaitTime` 필드 존재 여부 | 미구현 | `BoothMapAreaResDto`에는 `estimatedWaitTime` 계열 필드가 전혀 없음. `BoothMapAreaResDto.java:10-40` | 핵심 갭 |
| `estimatedWaitTime` 계산 기반 존재 여부 | 부분 구현 | `WaitingService.getExpectedWaitingTime()`에서 예상 대기 시간 계산 로직이 이미 존재하고, `WaitingPolicyResolver.resolveStayTimeSeconds()`로 정책값도 해석 가능함. `WaitingService.java:324-345`, `WaitingPolicyResolver.java:44-51` | 로직 재사용 가능성은 높음 |
| `boothmap` API와 예상 대기 시간 로직의 연결 여부 | 미구현 | `BoothMapService.getBoothMap()`과 `toBoothMapAreaResDto()` 어디에서도 `WaitingService` 또는 `WaitingPolicyResolver`를 사용하지 않음. `BoothMapService.java:137-159`, `BoothMapService.java:227-245` | 현재 API만으로는 패널 요구사항 완성 불가 |

### 백엔드 세부 진단

1. `boothName`, `waitingCount`는 이미 응답 DTO에 포함되어 있습니다.
   - `BoothMapAreaResDto`에 `boothName`, `waitingCount`가 명시되어 있습니다.
   - `BoothMapService`는 부스 엔티티와 대기열 저장소를 이용해 실제 값을 채워 줍니다.

2. `estimatedWaitTime`은 현재 `boothmap` 응답 계약에 없습니다.
   - `BoothMapResDto`와 `BoothMapAreaResDto` 어디에도 관련 필드가 없습니다.
   - 따라서 프론트가 지도 조회 한 번으로 우측 패널의 3개 필수 정보 전체를 받을 수 없습니다.

3. 다만 완전한 "불가능 상태"는 아닙니다.
   - `WaitingService.getExpectedWaitingTime()`는 이미 `currentRank`, `estimatedMinutes`, `avgStayTime`를 계산합니다.
   - `WaitingPolicyResolver`는 부스 정책/행사 정책에서 `stayTime`을 해석할 수 있으므로, 백엔드 내부 계산 기반은 준비되어 있습니다.

4. 중요한 정합성 이슈가 있습니다.
   - `BoothMapService`의 `waitingCount`는 `WAITING`, `CALLED`, `REGISTERED`만 집계합니다. `BoothMapService.java:57-61`
   - 반면 `WaitingService.getExpectedWaitingTime()`의 `currentRank`는 `WAITING`, `CALLED`, `REGISTERED`, `ENTERED`를 집계합니다. `WaitingService.java:44-49`, `WaitingService.java:327-330`
   - 즉, 지금 로직을 그대로 조합하면 패널에 표시될 `현재 대기 인원`과 `예상 대기 시간`의 기준이 서로 다를 수 있습니다.
   - 이 부분은 구현 전에 반드시 정의를 맞춰야 합니다.

### 백엔드 결론
- **준비된 것**
  - 지도 조회 API
  - 부스명 제공
  - 현재 대기 인원 제공
  - 예상 대기 시간 계산에 쓸 정책/대기열 기반 로직
- **비어 있는 것**
  - `boothmap` 응답 DTO의 `estimatedWaitTime`
  - `boothmap` 서비스에서 예상 대기 시간 계산/주입
  - `waitingCount`와 `estimatedWaitTime`의 집계 기준 통일

## Frontend As-Is

| 점검 항목 | 현재 상태 | 근거 | 판단 |
| --- | --- | --- | --- |
| 보기/편집 모드 토글 | 구현됨 | `isEditMode` 상태와 `handleToggleEditMode()`가 존재함. `fe/freeline-super/src/app/events/[eventId]/page.tsx:54-55`, `page.tsx:205-220` | 기본 모드 전환은 가능 |
| 보기 모드에서 배경 지도 숨김 | 부분 구현 | `page.tsx`에서 `hideBackground={!isEditMode && mapStatus === 'PUBLISHED'}`를 넘기고, `BoothMapEditor`는 이 값이 true일 때 `backgroundImage: none` 처리함. `page.tsx:629-639`, `BoothMapEditor.tsx:321-329` | 발행 완료(`PUBLISHED`) 상태에서만 박스-only 뷰가 동작 |
| 보기 모드에서 박스 클릭 이벤트 | 미구현 | `BoothMapEditor`의 상호작용 로직은 대부분 `if (!isEditMode) return;`로 막혀 있고, 박스 선택/클릭 콜백 prop도 없음. `BoothMapEditor.tsx:121`, `150`, `202`, `224`, `242`, `254`, `282`, `388-412` | 핵심 갭 |
| 클릭된 부스 정보 저장 state | 미구현 | 페이지에는 `activeLocalId`만 있고, 이는 `BoothSearchModal`을 열기 위한 편집용 상태다. `selectedBooth`, `selectedArea`, `selectedBoothId` 같은 보기 모드 상태는 없음. `page.tsx:72-74`, `353-356`, `706-714` | 핵심 갭 |
| 우측 부스 상세 패널 UI | 미구현 | `page.tsx` 렌더 구조는 헤더 + 지도 + 저장 버튼 + 검색 모달뿐이며, 우측 패널 컴포넌트가 전혀 없음. `page.tsx:429-717` | 새 퍼블리싱 필요 |
| 백엔드의 대기 인원/위치 코드 데이터 사용 여부 | 미구현 | `fetchMapData()`는 `data.booths`에서 `boothId`, `boothName`, 좌표만 상태에 넣고 `locationCode`, `waitingCount`는 버림. `page.tsx:111-120` | 데이터가 와도 현재 화면은 활용 못함 |
| 지도 API 타입 정의 | 미흡 | `boothMapApi.getBoothMap()`은 응답 타입 없이 `api.get(...)`만 호출하고, 편집용 `EditorAreaItem`에도 `waitingCount`, `estimatedWaitTime`이 없음. `fe/freeline-super/src/lib/api/boothMap.ts:11-23`, `37-39` | 확장 포인트 필요 |

### 프론트엔드 세부 진단

1. 보기 모드의 "박스만 보이기"는 절반만 구현됐습니다.
   - `PUBLISHED` 상태에서는 배경 이미지를 숨길 수 있습니다.
   - 하지만 `DRAFT` 상태에서는 보기 모드여도 배경이 그대로 보입니다.
   - 요구사항이 "보기 모드 = 항상 박스-only"라면 현재 구현은 부분 충족입니다.

2. 박스 클릭 기반 UX는 사실상 아직 없습니다.
   - `BoothMapEditor`의 박스는 `cursor-pointer` 스타일이 있어 클릭 가능해 보이지만, 보기 모드에서는 실질적인 동작이 없습니다.
   - 편집 모드에서만 `onDoubleClick`으로 `onOpenSearchModal(area.localId)`가 호출됩니다. `BoothMapEditor.tsx:408-412`
   - 즉, 현재 클릭 UX는 "부스 상세 패널"이 아니라 "매핑 검색 모달"을 위한 것입니다.

3. 선택 상태(state)가 기능 목적과 다릅니다.
   - `activeLocalId`는 현재 박스를 선택해서 상세 정보를 보여주기 위한 상태가 아니라, 편집 대상 영역을 식별하기 위한 상태입니다.
   - `currentActiveArea`도 `BoothSearchModal`에 넘기기 위해 존재합니다. `page.tsx:425-427`, `706-714`

4. 우측 사이드 패널은 전혀 없습니다.
   - 레이아웃이 단일 컬럼 구조입니다.
   - 부스 상세 정보를 표시하는 마크업/컴포넌트/빈 상태 UI가 코드베이스 내에 없습니다.

5. 데이터 계약도 아직 UX 목적에 맞게 정리되지 않았습니다.
   - 백엔드는 `waitingCount`를 보낼 수 있지만, 프론트가 이를 상태로 저장하지 않습니다.
   - `estimatedWaitTime`가 추가되더라도 현재 구조에서는 함께 버려질 가능성이 높습니다.

### 프론트엔드 결론
- **준비된 것**
  - 행사 지도 페이지 뼈대
  - 보기/편집 모드 전환
  - 발행된 지도에 대한 박스-only 시각 표현
  - 지도 영역 렌더링 엔진(`BoothMapEditor`)
- **비어 있는 것**
  - 보기 모드 클릭 액션
  - 선택된 부스 상태
  - 우측 상세 패널 UI
  - `waitingCount`, `estimatedWaitTime`를 담는 타입/상태/렌더링 연결

## Gap Summary

| 요구사항 | 현재 상태 | Gap |
| --- | --- | --- |
| 보기 모드에서 특정 부스 박스 클릭 | 미구현 | 클릭 이벤트와 선택 상태가 없음 |
| 우측 상세 패널 노출 | 미구현 | 전용 컴포넌트와 레이아웃 자체가 없음 |
| 패널에 부스 이름 표시 | 부분 가능 | 백엔드는 제공, 프론트는 선택 UX가 없음 |
| 패널에 현재 대기 인원 표시 | 부분 가능 | 백엔드는 제공, 프론트는 상태 저장/렌더링이 없음 |
| 패널에 예상 대기 시간 표시 | 미구현 | 백엔드 응답 계약에 필드가 없음 |

## Next Action Items

### 백엔드 작업 목록

1. `be/Freeline/src/main/java/com/freeline/domain/boothmap/dto/response/BoothMapAreaResDto.java`
   - `estimatedWaitTime` 또는 `estimatedWaitTimeMinutes` 필드를 추가합니다.
   - Swagger `@Schema` 설명도 함께 추가합니다.

2. `be/Freeline/src/main/java/com/freeline/domain/boothmap/service/BoothMapService.java`
   - `toBoothMapAreaResDto()`에서 `waitingCount`와 함께 예상 대기 시간도 계산해 응답에 포함시키도록 확장합니다.
   - 단, 현재 `waitingCount` 집계 기준과 `WaitingService`의 `currentRank` 기준이 다르므로, 먼저 어떤 상태를 "대기 인원"으로 볼지 정의를 확정해야 합니다.

3. `be/Freeline/src/main/java/com/freeline/domain/waiting/service/WaitingService.java`
   - `getExpectedWaitingTime()`의 계산식을 `BoothMapService`가 재사용할 수 있도록 공통 메서드/헬퍼로 분리하는 것이 안전합니다.
   - 같은 계산 로직을 두 군데에 복붙하면 이후 정책 변경 시 불일치가 생길 가능성이 높습니다.

4. `be/Freeline/src/main/java/com/freeline/domain/waiting/service/WaitingPolicyResolver.java`
   - 현재 정책 해석 로직은 충분하므로 대규모 수정은 불필요합니다.
   - 다만 공통 계산기로 분리할 경우 이 클래스를 그대로 활용하도록 의존 경로만 정리하면 됩니다.

5. `be/Freeline/src/main/java/com/freeline/domain/boothmap/controller/BoothMapController.java`
   - API 경로 자체는 유지 가능하므로 컨트롤러 시그니처 변경은 크지 않습니다.
   - 응답 스키마가 바뀌는 만큼 API 문서 설명만 보강하면 됩니다.

### 프론트엔드 작업 목록

1. `fe/freeline-super/src/lib/api/boothMap.ts`
   - `getBoothMap()` 응답 타입을 명시적으로 정의합니다.
   - `booths` 항목에 `locationCode`, `waitingCount`, `estimatedWaitTime` 필드를 포함시킵니다.
   - 현재처럼 `any` 기반으로 처리하면 새 필드를 추가해도 누락되기 쉽습니다.

2. `fe/freeline-super/src/app/events/[eventId]/page.tsx`
   - `AreaItem` 타입에 `waitingCount`, `estimatedWaitTime`를 추가합니다.
   - `fetchMapData()`에서 백엔드 응답의 `locationCode`, `waitingCount`, `estimatedWaitTime`를 상태로 저장하도록 수정합니다.
   - 보기 모드 전용 `selectedBoothLocalId` 또는 `selectedBooth` 상태를 추가합니다.
   - 현재 단일 컬럼 레이아웃을 `지도 영역 + 우측 상세 패널` 2단 구조로 재배치합니다.

3. `fe/freeline-super/src/components/map/BoothMapEditor.tsx`
   - 보기 모드에서 박스를 클릭했을 때 부모로 선택 이벤트를 올리는 `onAreaClick` prop을 추가합니다.
   - 편집 모드의 더블클릭-검색모달 UX와 충돌하지 않도록 분기합니다.
   - 선택된 박스를 시각적으로 강조할 수 있도록 `selectedLocalId` 또는 `selectedBoothId` prop을 추가합니다.

4. 신규 파일 생성 권장
   - `fe/freeline-super/src/components/map/BoothDetailSidePanel.tsx`
   - 우측 패널 UI를 별도 컴포넌트로 분리합니다.
   - 표시 항목은 최소 `부스 이름`, `현재 대기 인원`, `예상 대기 시간`이며, 미선택 상태의 empty view도 포함합니다.

5. `fe/freeline-super/src/app/events/[eventId]/page.tsx`와 신규 패널 컴포넌트 연결
   - 보기 모드에서 박스 클릭 시 선택 state 업데이트
   - 선택 state를 패널 컴포넌트로 전달
   - 편집 모드에서는 패널 대신 기존 편집 액션 버튼을 유지하거나, 패널을 숨기도록 정책을 결정

## 구현 우선순위 제안

1. 백엔드에서 `estimatedWaitTime`를 `boothmap` 응답에 포함
2. 프론트 API 타입과 페이지 상태 구조 확장
3. `BoothMapEditor`에 보기 모드 클릭 선택 기능 추가
4. 우측 상세 패널 퍼블리싱 및 페이지 레이아웃 연결
5. `waitingCount`와 `estimatedWaitTime`의 기준 상태 통일 검증

## 최종 판단
- **백엔드 준비도:** 70%
- **프론트엔드 준비도:** 25%
- **종합 준비도:** 45%

백엔드는 "데이터를 만들 수 있는 재료"가 꽤 갖춰져 있지만, 이번 UX가 요구하는 응답 계약으로 아직 마감되지 않았습니다. 프론트는 지도 편집 기능 중심으로 구축되어 있어서, 보기 모드 클릭 기반 상세 패널 UX는 사실상 새 기능으로 봐야 합니다.

## 실행 메모
- 본 작업은 정적 코드 조사 기반 Gap Analysis로 수행했습니다.
- 빌드, 테스트, 서버 실행은 하지 않았습니다.
