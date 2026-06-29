# Prompt 80 구현 보고서

## 작업 개요
총괄 관리자 웹의 행사 지도 페이지에서 보기 모드일 때 부스 박스를 클릭하면, 해당 부스의 상세 정보가 지도 위 플로팅 모달로 표시되도록 백엔드와 프론트엔드를 함께 수정했습니다.

이번 반영 내용은 다음 정책을 따릅니다.

- 대기 인원(`waitingCount`)과 예상 대기 시간(`estimatedWaitTime`)의 집계 기준을 모두 `WAITING`, `CALLED` 상태로 통일
- 보기 모드에서는 부스 클릭 시 상위 페이지로 선택 정보를 전달
- 우측 고정 패널 대신 지도 위 플로팅 카드 형태 모달 사용

## 구현 결과 요약

### 백엔드
- `BoothMapAreaResDto`에 `estimatedWaitTime` 필드 추가
- `BoothMapService`에서 `WaitingPolicyResolver`를 사용해 예상 대기 시간을 계산하도록 구현
- `waitingCount` 집계 상태도 `WAITING`, `CALLED`만 포함하도록 수정

### 프론트엔드
- `boothMap.ts`에 `waitingCount`, `estimatedWaitTime`를 포함하는 응답 타입 추가
- `BoothMapEditor`에 보기 모드 클릭 콜백 `onAreaClick` 추가
- `page.tsx`에 `selectedBoothInfo` 상태 추가
- 지도 위에 뜨는 플로팅 모달 UI 구현
- 모달 닫기 버튼으로 상태 초기화 및 모달 종료 구현

## 검증 결과

### 백엔드
- 실행 명령: `.\gradlew compileJava`
- 결과: 성공

### 프론트엔드
- 실행 명령: `npm run build`
- 결과: 성공
- 비고: Next.js가 lockfile 2개를 감지했다는 경고는 있었지만 빌드 자체는 정상 완료

## 수정 파일 목록
- `be/Freeline/src/main/java/com/freeline/domain/boothmap/dto/response/BoothMapAreaResDto.java`
- `be/Freeline/src/main/java/com/freeline/domain/boothmap/service/BoothMapService.java`
- `fe/freeline-super/src/lib/api/boothMap.ts`
- `fe/freeline-super/src/components/map/BoothMapEditor.tsx`
- `fe/freeline-super/src/app/events/[eventId]/page.tsx`

## 전체 코드

### 1. `be/Freeline/src/main/java/com/freeline/domain/boothmap/dto/response/BoothMapAreaResDto.java`

```java
package com.freeline.domain.boothmap.dto.response;

import java.math.BigDecimal;

import lombok.Builder;

import io.swagger.v3.oas.annotations.media.Schema;

@Builder
public record BoothMapAreaResDto(

        @Schema(description = "영역 ID", example = "1")
        Long areaId,

        @Schema(description = "부스 ID", example = "101")
        Long boothId,

        @Schema(description = "부스 이름", example = "A-1 민음사")
        String boothName,

        @Schema(description = "부스 위치 코드", example = "A-03")
        String locationCode,

        @Schema(description = "대기 인원 수", example = "12")
        long waitingCount,

        // [NEW] 보기 모달에 노출할 예상 대기 시간(분) 필드
        @Schema(description = "예상 대기 시간(분)", example = "24")
        Long estimatedWaitTime,

        @Schema(description = "긴급 마감 여부", example = "false")
        boolean isEmergencyClosed,

        @Schema(description = "x 비율", example = "0.1050")
        BigDecimal xRatio,

        @Schema(description = "y 비율", example = "0.2000")
        BigDecimal yRatio,

        @Schema(description = "너비 비율", example = "0.1450")
        BigDecimal widthRatio,

        @Schema(description = "높이 비율", example = "0.1550")
        BigDecimal heightRatio
) {
}
```

### 2. `be/Freeline/src/main/java/com/freeline/domain/boothmap/service/BoothMapService.java`

```java
package com.freeline.domain.boothmap.service;

import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collections;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.Set;
import java.util.function.Function;
import java.util.stream.Collectors;

import org.springframework.security.core.Authentication;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.multipart.MultipartFile;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import com.freeline.common.error.ErrorCode;
import com.freeline.common.file.dto.FileInfo;
import com.freeline.common.file.service.FileService;
import com.freeline.domain.booth.entity.Booth;
import com.freeline.domain.booth.entity.WaitingStatus;
import com.freeline.domain.booth.exception.BoothException;
import com.freeline.domain.booth.repository.BoothRepository;
import com.freeline.domain.booth.repository.BoothWaitingRepository;
import com.freeline.domain.boothmap.client.AiVisionClient;
import com.freeline.domain.boothmap.dto.request.BoothMapAreaBulkUpsertReqDto;
import com.freeline.domain.boothmap.dto.request.MappingSnapshotUpdateReqDto;
import com.freeline.domain.boothmap.dto.response.BoothAreaDraftDto;
import com.freeline.domain.boothmap.dto.response.BoothMapAreaResDto;
import com.freeline.domain.boothmap.dto.response.BoothMapResDto;
import com.freeline.domain.boothmap.dto.response.EventMapUploadResDto;
import com.freeline.domain.boothmap.entity.BoothMapArea;
import com.freeline.domain.boothmap.entity.EventMap;
import com.freeline.domain.boothmap.repository.BoothMapAreaRepository;
import com.freeline.domain.boothmap.repository.EventMapRepository;
import com.freeline.domain.event.entity.Event;
import com.freeline.domain.event.exception.EventException;
import com.freeline.domain.event.repository.EventRepository;
import com.freeline.domain.waiting.service.WaitingPolicyResolver;

import tools.jackson.databind.ObjectMapper;

@Slf4j
@Service
@Transactional
@RequiredArgsConstructor
public class BoothMapService {

    private static final String MAP_DIRECTORY = "map";
    private static final int DEFAULT_STAY_TIME_SECONDS = 0;
    private static final int SECONDS_PER_MINUTE = 60;

    // [MODIFIED] 대기 인원과 예상 대기 시간의 기준을 WAITING, CALLED 상태로 통일한다.
    private static final List<WaitingStatus> MAP_ACTIVE_WAITING_STATUSES = List.of(
            WaitingStatus.WAITING,
            WaitingStatus.CALLED
    );

    private final EventRepository eventRepository;
    private final BoothRepository boothRepository;
    private final BoothWaitingRepository boothWaitingRepository;
    private final EventMapRepository eventMapRepository;
    private final BoothMapAreaRepository boothMapAreaRepository;
    private final FileService fileService;
    private final AiVisionClient aiVisionClient;
    private final ObjectMapper objectMapper;
    private final WaitingPolicyResolver waitingPolicyResolver;

    public void bulkUpsertBoothMapAreas(final Long eventId, final BoothMapAreaBulkUpsertReqDto request) {
        validateEventOwnership(eventId);

        final EventMap eventMap = getValidatedEventMap(eventId, request.eventMapId());
        final Set<Long> validBoothIds = boothRepository.findAllByEventIdOrderByIdAsc(eventId)
                .stream()
                .map(Booth::getId)
                .collect(Collectors.toSet());

        final boolean allValid = request.areas().stream()
                .map(BoothMapAreaBulkUpsertReqDto.AreaItem::boothId)
                .allMatch(validBoothIds::contains);
        if (!allValid) {
            throw new BoothException(ErrorCode.BOOTH_NOT_FOUND);
        }

        final Map<Long, BoothMapArea> existingAreaMap = boothMapAreaRepository.findAllByEventMapIdOrderByIdAsc(eventMap.getId())
                .stream()
                .collect(Collectors.toMap(BoothMapArea::getBoothId, Function.identity()));

        final List<BoothMapArea> areasToSave = new ArrayList<>();
        for (final BoothMapAreaBulkUpsertReqDto.AreaItem item : request.areas()) {
            final BoothMapArea existingArea = existingAreaMap.remove(item.boothId());
            if (existingArea != null) {
                existingArea.updateRect(item.xRatio(), item.yRatio(), item.widthRatio(), item.heightRatio());
                areasToSave.add(existingArea);
                continue;
            }

            areasToSave.add(BoothMapArea.builder()
                    .eventMapId(eventMap.getId())
                    .boothId(item.boothId())
                    .xRatio(item.xRatio())
                    .yRatio(item.yRatio())
                    .widthRatio(item.widthRatio())
                    .heightRatio(item.heightRatio())
                    .build());
        }

        final List<BoothMapArea> areasToDelete = new ArrayList<>(existingAreaMap.values());
        boothMapAreaRepository.deleteAll(areasToDelete);
        boothMapAreaRepository.saveAll(areasToSave);

        promoteVisibleMapIfNeeded(eventId, eventMap);

        log.info("[BoothMap] 일괄 영역 저장 및 대표지도 설정 완료 {eventId: {}, eventMapId: {}, areaCount: {}}",
                eventId, eventMap.getId(), areasToSave.size());
    }

    public void updateMappingSnapshot(final Long eventId, final MappingSnapshotUpdateReqDto request) {
        validateEventOwnership(eventId);

        final EventMap eventMap = getValidatedEventMap(eventId, request.eventMapId());

        try {
            objectMapper.readTree(request.mappingSnapshot());
        } catch (final Exception exception) {
            throw new EventException(ErrorCode.JSON_PARSING_ERROR);
        }

        eventMap.updateMappingSnapshot(request.mappingSnapshot());
        log.info("[BoothMap] 임시 스냅샷 저장 완료 {eventId: {}, eventMapId: {}}", eventId, eventMap.getId());
    }

    @Transactional(readOnly = true)
    public BoothMapResDto getBoothMap(final Long eventId) {
        validateEventOwnership(eventId);

        final EventMap eventMap = eventMapRepository.findFirstByEventIdAndVisibleTrueOrderByIdDesc(eventId)
                .or(() -> eventMapRepository.findFirstByEventIdOrderByIdDesc(eventId))
                .orElseThrow(() -> new EventException(ErrorCode.EVENT_MAP_NOT_FOUND));

        final Map<Long, Booth> boothsById = boothRepository.findAllByEventIdOrderByIdAsc(eventId)
                .stream()
                .collect(Collectors.toMap(Booth::getId, Function.identity()));

        final List<BoothMapAreaResDto> booths = boothMapAreaRepository.findAllByEventMapIdOrderByIdAsc(eventMap.getId())
                .stream()
                .map(area -> toBoothMapAreaResDto(area, boothsById.get(area.getBoothId())))
                .toList();

        return BoothMapResDto.builder()
                .eventId(eventId)
                .eventMapId(eventMap.getId())
                .mapImageUrl(eventMap.getImagePath())
                .booths(booths)
                .drafts(parseDrafts(eventMap))
                .build();
    }

    public EventMapUploadResDto upsertEventMap(final Long eventId, final MultipartFile file, final boolean visible) {
        validateEventOwnership(eventId);

        final FileInfo uploadedFile = fileService.uploadFile(file, MAP_DIRECTORY);
        final Optional<EventMap> previousVisibleMap = visible
                ? eventMapRepository.findFirstByEventIdAndVisibleTrueOrderByIdDesc(eventId)
                : Optional.empty();

        final EventMap eventMap = EventMap.builder()
                .eventId(eventId)
                .imagePath(uploadedFile.fileUrl())
                .visible(visible)
                .build();

        final EventMap saved = eventMapRepository.save(eventMap);

        previousVisibleMap
                .filter(visibleMap -> !visibleMap.getId().equals(saved.getId()))
                .ifPresent(visibleMap -> visibleMap.update(visibleMap.getImagePath(), false));

        List<BoothAreaDraftDto> drafts = Collections.emptyList();
        try {
            final AiVisionClient.AiAnalysisResult aiResult = aiVisionClient.analyzeMapImage(saved.getImagePath());
            drafts = convertToRatioDrafts(aiResult);
            log.info("[BoothMap] AI 분석 성공: {}개의 부스 감지", drafts.size());

            if (!drafts.isEmpty()) {
                final String snapshotJson = objectMapper.writeValueAsString(drafts);
                saved.updateMappingSnapshot(snapshotJson);
                eventMapRepository.save(saved);
            }
        } catch (final Exception exception) {
            log.error("[BoothMap] AI 이미지 분석 실패 (지도는 정상 저장됨) {eventMapId: {}}", saved.getId(), exception);
        }

        log.info("[BoothMap] 행사 지도 저장 완료 {eventMapId: {}, eventId: {}, visible: {}}",
                saved.getId(), saved.getEventId(), saved.isVisible());

        return EventMapUploadResDto.builder()
                .eventMapId(saved.getId())
                .eventId(saved.getEventId())
                .imagePath(saved.getImagePath())
                .isVisible(saved.isVisible())
                .drafts(drafts)
                .build();
    }

    private List<BoothAreaDraftDto> convertToRatioDrafts(final AiVisionClient.AiAnalysisResult aiResult) {
        final BigDecimal imageWidth = BigDecimal.valueOf(aiResult.imageWidth());
        final BigDecimal imageHeight = BigDecimal.valueOf(aiResult.imageHeight());

        if (imageWidth.compareTo(BigDecimal.ZERO) <= 0 || imageHeight.compareTo(BigDecimal.ZERO) <= 0) {
            return Collections.emptyList();
        }

        return aiResult.booths().stream()
                .map(rect -> BoothAreaDraftDto.builder()
                        .xRatio(BigDecimal.valueOf(rect.x()).divide(imageWidth, 4, RoundingMode.HALF_UP))
                        .yRatio(BigDecimal.valueOf(rect.y()).divide(imageHeight, 4, RoundingMode.HALF_UP))
                        .widthRatio(BigDecimal.valueOf(rect.width()).divide(imageWidth, 4, RoundingMode.HALF_UP))
                        .heightRatio(BigDecimal.valueOf(rect.height()).divide(imageHeight, 4, RoundingMode.HALF_UP))
                        .build())
                .toList();
    }

    private BoothMapAreaResDto toBoothMapAreaResDto(final BoothMapArea area, final Booth booth) {
        if (booth == null) {
            throw new BoothException(ErrorCode.BOOTH_NOT_FOUND);
        }

        final long waitingCount = boothWaitingRepository.countByBoothIdAndStatusIn(booth.getId(), MAP_ACTIVE_WAITING_STATUSES);
        // [NEW] 지도 조회 응답에서 바로 사용할 수 있도록 예상 대기 시간을 함께 계산한다.
        final Long estimatedWaitTime = calculateEstimatedWaitTime(booth.getId(), waitingCount);

        return BoothMapAreaResDto.builder()
                .areaId(area.getId())
                .boothId(booth.getId())
                .boothName(booth.getName())
                .locationCode(booth.getLocationCode())
                .waitingCount(waitingCount)
                .estimatedWaitTime(estimatedWaitTime)
                .isEmergencyClosed(booth.isEmergencyClosed())
                .xRatio(area.getXRatio())
                .yRatio(area.getYRatio())
                .widthRatio(area.getWidthRatio())
                .heightRatio(area.getHeightRatio())
                .build();
    }

    // [NEW] WAITING, CALLED 상태 인원 수와 체류 정책을 기준으로 예상 대기 시간을 계산한다.
    private Long calculateEstimatedWaitTime(final Long boothId, final long waitingCount) {
        if (waitingCount <= 0) {
            return 0L;
        }

        final int stayTimeSeconds = waitingPolicyResolver.resolveStayTimeSeconds(boothId, DEFAULT_STAY_TIME_SECONDS);
        if (stayTimeSeconds <= 0) {
            return 0L;
        }

        return Math.ceilDiv(waitingCount * (long) stayTimeSeconds, SECONDS_PER_MINUTE);
    }

    private EventMap getValidatedEventMap(final Long eventId, final Long eventMapId) {
        final EventMap eventMap = eventMapRepository.findById(eventMapId)
                .orElseThrow(() -> new EventException(ErrorCode.EVENT_MAP_NOT_FOUND));

        if (!eventMap.getEventId().equals(eventId)) {
            throw new BoothException(ErrorCode.BOOTH_EVENT_MISMATCH);
        }

        return eventMap;
    }

    private List<BoothAreaDraftDto> parseDrafts(final EventMap eventMap) {
        if (eventMap.getMappingSnapshot() == null || eventMap.getMappingSnapshot().isBlank()) {
            return Collections.emptyList();
        }

        try {
            final BoothAreaDraftDto[] drafts = objectMapper.readValue(
                    eventMap.getMappingSnapshot(),
                    BoothAreaDraftDto[].class
            );
            return Arrays.stream(drafts).toList();
        } catch (final Exception exception) {
            log.warn("[BoothMap] 스냅샷 파싱 실패 {eventMapId: {}}", eventMap.getId(), exception);
            return Collections.emptyList();
        }
    }

    private void promoteVisibleMapIfNeeded(final Long eventId, final EventMap eventMap) {
        if (eventMap.isVisible()) {
            return;
        }

        eventMapRepository.findFirstByEventIdAndVisibleTrueOrderByIdDesc(eventId)
                .ifPresent(visibleMap -> visibleMap.update(visibleMap.getImagePath(), false));
        eventMap.update(eventMap.getImagePath(), true);
    }

    private void validateEventOwnership(final Long eventId) {
        final Event event = eventRepository.findById(eventId)
                .orElseThrow(() -> new EventException(ErrorCode.EVENT_NOT_FOUND));

        final Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
        if (authentication == null || authentication.getName() == null || authentication.getName().equals("anonymousUser")) {
            throw new EventException(ErrorCode.ACCESS_DENIED);
        }

        try {
            final Long currentUserId = Long.parseLong(authentication.getName());
            if (!event.getEventAdminId().equals(currentUserId)) {
                throw new EventException(ErrorCode.ACCESS_DENIED);
            }
        } catch (final NumberFormatException exception) {
            throw new EventException(ErrorCode.ACCESS_DENIED);
        }
    }
}
```

### 3. `fe/freeline-super/src/lib/api/boothMap.ts`

```ts
import {api} from "./axios";
import type {ApiResponse} from "./event";

export interface AreaItem {
    boothId: number;
    xRatio: number;
    yRatio: number;
    widthRatio: number;
    heightRatio: number;
}

export interface EditorAreaItem {
    boothId: number | null;
    boothName?: string;
    locationCode?: string;
    waitingCount?: number;
    estimatedWaitTime?: number;
    xRatio: number;
    yRatio: number;
    widthRatio: number;
    heightRatio: number;
    localId: string;
}

// [NEW] 지도 조회 응답에 맞춘 부스 영역 타입
export interface BoothMapAreaInfo {
    areaId: number;
    boothId: number;
    boothName: string;
    locationCode: string;
    waitingCount: number;
    estimatedWaitTime: number;
    isEmergencyClosed: boolean;
    xRatio: number;
    yRatio: number;
    widthRatio: number;
    heightRatio: number;
}

// [NEW] AI 분석 초안 좌표 타입
export interface BoothAreaDraft {
    xRatio: number;
    yRatio: number;
    widthRatio: number;
    heightRatio: number;
}

// [NEW] 부스 지도 조회 응답 타입
export interface BoothMapResponse {
    eventId: number;
    eventMapId: number;
    mapImageUrl: string;
    booths: BoothMapAreaInfo[];
    drafts: BoothAreaDraft[];
}

export interface BoothMapSnapshot {
    areas: EditorAreaItem[];
}

export const boothMapApi = {
    uploadMapImage: (eventId: number, file: File, isVisible: boolean = true) => {
        const formData = new FormData();
        formData.append("file", file);

        return api.post(`/v1/boothmaps/events/${eventId}/image?isVisible=${isVisible}`, formData, {
            headers: {
                "Content-Type": "multipart/form-data",
            },
        });
    },

    // [MODIFIED] waitingCount, estimatedWaitTime까지 타입 안전하게 수신한다.
    getBoothMap: (eventId: number) => {
        return api.get<ApiResponse<BoothMapResponse>>(`/v1/boothmaps/events/${eventId}`);
    },

    updateBoothMapAreas: (eventId: number, eventMapId: number, areas: AreaItem[]) => {
        return api.put(`/v1/boothmaps/events/${eventId}/areas/bulk`, {
            eventMapId,
            areas,
        });
    },

    updateBoothMapSnapshot: (eventId: number, eventMapId: number, snapshot: BoothMapSnapshot) => {
        return api.put(`/v1/boothmaps/events/${eventId}/snapshot`, {
            eventMapId,
            mappingSnapshot: JSON.stringify(snapshot.areas),
        });
    },
};
```

### 4. `fe/freeline-super/src/components/map/BoothMapEditor.tsx`

```tsx
"use client";

import React, {useState, useEffect, useRef} from "react";
import {Rnd} from "react-rnd";

interface AreaItem {
    boothId: number | null;
    boothName?: string;
    locationCode?: string;
    waitingCount?: number;
    estimatedWaitTime?: number;
    adminName?: string;
    contact?: string;
    color?: string;
    xRatio: number;
    yRatio: number;
    widthRatio: number;
    heightRatio: number;
    localId: string; // for rendering
}

interface BoothMapEditorProps {
    readonly layoutImageUrl: string;
    readonly initialAreas: AreaItem[];
    readonly isEditMode: boolean;
    readonly onOpenSearchModal: (localId: string) => void;
    readonly onAreasChange: (areas: AreaItem[]) => void;
    readonly onAreaClick?: (area: AreaItem) => void;
    readonly selectedLocalId?: string | null;
    readonly containerWidth: number;
    readonly containerHeight: number;
    readonly zoomLevel?: number;
    readonly hideBackground?: boolean;
}

// 비율(Ratio) -> 픽셀(Pixel) 변환
const toPixel = (ratio: number, max: number) => Math.round(ratio * max);

// 픽셀(Pixel) -> 비율(Ratio) 변환
const toRatio = (pixel: number, max: number) => {
    if (max === 0) return 0;
    return Number((pixel / max).toFixed(4));
};

export function BoothMapEditor({
                                   layoutImageUrl,
                                   initialAreas,
                                   isEditMode,
                                   onOpenSearchModal,
                                   onAreasChange,
                                   onAreaClick,
                                   selectedLocalId = null,
                                   containerWidth,
                                   containerHeight,
                                   zoomLevel = 1,
                                   hideBackground = false,
                               }: BoothMapEditorProps) {
    const [areas, setAreas] = useState<AreaItem[]>(initialAreas);
    const [imageSize, setImageSize] = useState({width: 0, height: 0});
    const isDraggingRef = useRef(false);

    // Multi-selection states
    const [selectedLocalIds, setSelectedLocalIds] = useState<string[]>([]);
    const [selectionBox, setSelectionBox] = useState<{
        startX: number;
        startY: number;
        endX: number;
        endY: number
    } | null>(null);
    const containerRef = useRef<HTMLDivElement>(null);

    useEffect(() => {
        if (!isEditMode) {
            setSelectedLocalIds([]);
            setSelectionBox(null);
        }
    }, [isEditMode]);

    useEffect(() => {
        setAreas(initialAreas);
        // Do not clear selection automatically here because it clears when items change due to drag
    }, [initialAreas]);

    useEffect(() => {
        if (!layoutImageUrl) return;
        const img = new globalThis.Image();
        img.onload = () => {
            setImageSize({width: img.naturalWidth, height: img.naturalHeight});
        };
        img.src = layoutImageUrl;
    }, [layoutImageUrl]);

    // Calculate effective dimensions based on object-fit: contain logic
    let effectiveWidth = containerWidth;
    let effectiveHeight = containerHeight;

    if (imageSize.width > 0 && imageSize.height > 0 && containerWidth > 0 && containerHeight > 0) {
        const containerRatio = containerWidth / containerHeight;
        const imageRatio = imageSize.width / imageSize.height;

        if (containerRatio > imageRatio) {
            // Container is wider than image
            effectiveHeight = containerHeight;
            effectiveWidth = effectiveHeight * imageRatio;
        } else {
            // Container is taller than image
            effectiveWidth = containerWidth;
            effectiveHeight = effectiveWidth / imageRatio;
        }
    }

    const dragStartPositions = useRef<{ [key: string]: { xRatio: number, yRatio: number } }>({});

    const handleDragStart = (localId: string) => {
        isDraggingRef.current = true;

        const positions: { [key: string]: { xRatio: number, yRatio: number } } = {};
        areas.forEach(area => {
            if (selectedLocalIds.includes(area.localId) || area.localId === localId) {
                positions[area.localId] = {xRatio: area.xRatio, yRatio: area.yRatio};
            }
        });
        dragStartPositions.current = positions;
    };

    const handleDrag = (localId: string, d: { x: number; y: number }) => {
        if (!isEditMode) return;
        const startPos = dragStartPositions.current[localId];
        if (!startPos) return;

        const newXRatio = toRatio(d.x, effectiveWidth);
        const newYRatio = toRatio(d.y, effectiveHeight);

        const diffX = newXRatio - startPos.xRatio;
        const diffY = newYRatio - startPos.yRatio;

        const isSelected = selectedLocalIds.includes(localId);
        const idsToMove = isSelected ? selectedLocalIds : [localId];

        if (idsToMove.length <= 1) return;

        setAreas(prevAreas => prevAreas.map(area => {
            if (idsToMove.includes(area.localId)) {
                const initial = dragStartPositions.current[area.localId] || area;
                return {
                    ...area,
                    xRatio: Number((initial.xRatio + diffX).toFixed(4)),
                    yRatio: Number((initial.yRatio + diffY).toFixed(4)),
                };
            }
            return area;
        }));
    };

    const handleDragStop = (localId: string, d: { x: number; y: number }) => {
        if (!isEditMode) return;

        const startPos = dragStartPositions.current[localId];
        let calculatedAreas: AreaItem[];

        if (startPos) {
            const newXRatio = toRatio(d.x, effectiveWidth);
            const newYRatio = toRatio(d.y, effectiveHeight);

            const diffX = newXRatio - startPos.xRatio;
            const diffY = newYRatio - startPos.yRatio;

            const isSelected = selectedLocalIds.includes(localId);
            const idsToMove = isSelected ? selectedLocalIds : [localId];

            calculatedAreas = areas.map((area) => {
                if (idsToMove.includes(area.localId)) {
                    const initial = dragStartPositions.current[area.localId] || area;
                    return {
                        ...area,
                        xRatio: Number((initial.xRatio + diffX).toFixed(4)),
                        yRatio: Number((initial.yRatio + diffY).toFixed(4)),
                    };
                }
                return area;
            });
        } else {
            calculatedAreas = areas.map((area) => {
                if (area.localId === localId) {
                    return {
                        ...area,
                        xRatio: toRatio(d.x, effectiveWidth),
                        yRatio: toRatio(d.y, effectiveHeight),
                    };
                }
                return area;
            });
        }

        setAreas(calculatedAreas);
        onAreasChange(calculatedAreas);
        dragStartPositions.current = {};
        setTimeout(() => {
            isDraggingRef.current = false;
        }, 100);
    };

    const handleResizeStart = () => {
        isDraggingRef.current = true;
    };

    const handleResizeStop = (localId: string, ref: HTMLElement, position: { x: number; y: number }) => {
        if (!isEditMode) return;
        const newAreas = areas.map((area) => {
            if (area.localId === localId) {
                return {
                    ...area,
                    widthRatio: toRatio(ref.offsetWidth, effectiveWidth),
                    heightRatio: toRatio(ref.offsetHeight, effectiveHeight),
                    xRatio: toRatio(position.x, effectiveWidth),
                    yRatio: toRatio(position.y, effectiveHeight),
                };
            }
            return area;
        });
        setAreas(newAreas);
        onAreasChange(newAreas);
        setTimeout(() => {
            isDraggingRef.current = false;
        }, 100); // 딜레이를 주어 클릭 이벤트와 충돌 방지
    };

    // --- 마우스 드래그 다중 선택 이벤트 ---
    const handleMouseDown = (e: React.MouseEvent) => {
        if (!isEditMode) return;

        // Rnd(도형) 내부를 클릭한 경우 선택 박스를 그리지 않음
        if ((e.target as HTMLElement).closest('.react-draggable')) {
            return;
        }

        const rect = containerRef.current?.getBoundingClientRect();
        if (!rect) return;

        const x = e.clientX - rect.left;
        const y = e.clientY - rect.top;

        setSelectionBox({startX: x, startY: y, endX: x, endY: y});
        setSelectedLocalIds([]); // 빈 배경 클릭 시 선택 초기화
    };

    const handleMouseMove = (e: React.MouseEvent) => {
        if (!isEditMode || !selectionBox) return;

        const rect = containerRef.current?.getBoundingClientRect();
        if (!rect) return;

        const x = e.clientX - rect.left;
        const y = e.clientY - rect.top;

        setSelectionBox(prev => prev ? {...prev, endX: x, endY: y} : null);
    };

    const handleMouseUp = () => {
        if (!isEditMode || !selectionBox) return;

        const {startX, startY, endX, endY} = selectionBox;

        const minX = Math.min(startX, endX);
        const maxX = Math.max(startX, endX);
        const minY = Math.min(startY, endY);
        const maxY = Math.max(startY, endY);

        const minXRatio = toRatio(minX, effectiveWidth);
        const maxXRatio = toRatio(maxX, effectiveWidth);
        const minYRatio = toRatio(minY, effectiveHeight);
        const maxYRatio = toRatio(maxY, effectiveHeight);

        const selected = areas.filter(area => {
            return (
                area.xRatio < maxXRatio &&
                area.xRatio + area.widthRatio > minXRatio &&
                area.yRatio < maxYRatio &&
                area.yRatio + area.heightRatio > minYRatio
            );
        });

        setSelectedLocalIds(selected.map(a => a.localId));
        setSelectionBox(null);
    };

    const handleDeleteSelected = () => {
        if (!isEditMode || selectedLocalIds.length === 0) return;

        const newAreas = areas.filter(area => !selectedLocalIds.includes(area.localId));
        setAreas(newAreas);
        onAreasChange(newAreas);
        setSelectedLocalIds([]);
    };

    // --- Delete / Backspace 키보드 삭제 ---
    useEffect(() => {
        const handleKeyDown = (e: KeyboardEvent) => {
            if (!isEditMode) return;
            // 입력 폼에서 삭제하는 경우는 무시
            if (e.target instanceof HTMLInputElement || e.target instanceof HTMLTextAreaElement) return;

            if (e.key === 'Delete' || e.key === 'Backspace') {
                if (selectedLocalIds.length > 0) {
                    e.preventDefault(); // 뒤로가기 등 기본 동작 방지
                    handleDeleteSelected();
                }
            }
        };

        globalThis.addEventListener('keydown', handleKeyDown);
        return () => globalThis.removeEventListener('keydown', handleKeyDown);
    }, [isEditMode, selectedLocalIds, areas, onAreasChange]);

    return (
        <div className="relative w-full h-full flex items-center justify-center">
            <div
                ref={containerRef}
                className="relative overflow-hidden"
                onMouseDown={handleMouseDown}
                onMouseMove={handleMouseMove}
                onMouseUp={handleMouseUp}
                onMouseLeave={handleMouseUp}
                role="region"
                aria-label="Booth map editor"
                tabIndex={0}
                style={{
                    width: effectiveWidth,
                    height: effectiveHeight,
                    backgroundImage: hideBackground ? 'none' : `url(${layoutImageUrl})`,
                    backgroundSize: "100% 100%",
                    backgroundRepeat: "no-repeat",
                    backgroundPosition: "center",
                    userSelect: selectionBox ? "none" : "auto", // 드래그 중 텍스트 선택 방지
                }}
            >
                {/* 다중 선택 박스 렌더링 */}
                {selectionBox && (
                    <div
                        style={{
                            position: 'absolute',
                            left: Math.min(selectionBox.startX, selectionBox.endX),
                            top: Math.min(selectionBox.startY, selectionBox.endY),
                            width: Math.abs(selectionBox.startX - selectionBox.endX),
                            height: Math.abs(selectionBox.startY - selectionBox.endY),
                            border: '1px dashed #3b82f6',
                            backgroundColor: 'rgba(59, 130, 246, 0.1)',
                            pointerEvents: 'none',
                            zIndex: 50,
                        }}
                    />
                )}
                {areas.map((area) => (
                    <Rnd
                        key={area.localId}
                        size={{
                            width: toPixel(area.widthRatio, effectiveWidth),
                            height: toPixel(area.heightRatio, effectiveHeight),
                        }}
                        position={{
                            x: toPixel(area.xRatio, effectiveWidth),
                            y: toPixel(area.yRatio, effectiveHeight),
                        }}
                        onDragStart={() => {
                            handleDragStart(area.localId);
                            if (isEditMode && !selectedLocalIds.includes(area.localId)) {
                                setSelectedLocalIds([area.localId]);
                            }
                        }}
                        onDrag={(e, d) => handleDrag(area.localId, d)}
                        onDragStop={(e, d) => handleDragStop(area.localId, d)}
                        onResizeStart={() => {
                            handleResizeStart();
                            if (isEditMode && !selectedLocalIds.includes(area.localId)) {
                                setSelectedLocalIds([area.localId]);
                            }
                        }}
                        onResizeStop={(e, direction, ref, delta, position) =>
                            handleResizeStop(area.localId, ref, position)
                        }
                        disableDragging={!isEditMode}
                        enableResizing={isEditMode}
                        bounds="parent"
                        className={`absolute flex items-center justify-center border-2 transition-colors group cursor-pointer ${
                            !area.color && (area.boothId
                                ? "border-blue-500 bg-blue-500/20"
                                : "border-red-400 bg-red-400/20 border-dashed")
                        } ${selectedLocalIds.includes(area.localId) || selectedLocalId === area.localId ? "ring-2 ring-yellow-400 ring-offset-2 z-10" : ""}`}
                        style={{
                            backgroundColor: area.color ? `${area.color}33` : undefined,
                            borderColor: area.color || undefined,
                        }}
                        onClick={(e: MouseEvent | TouchEvent) => {
                            if (isEditMode) return;
                            e.stopPropagation();
                            // [NEW] 보기 모드에서는 클릭한 부스 정보를 상위로 전달한다.
                            onAreaClick?.(area);
                        }}
                        onMouseDown={(e: MouseEvent | TouchEvent) => {
                            if (!isEditMode) return;
                            if (e instanceof MouseEvent && e.shiftKey) {
                                setSelectedLocalIds(prev =>
                                    prev.includes(area.localId)
                                        ? prev.filter(id => id !== area.localId)
                                        : [...prev, area.localId]
                                );
                            } else {
                                // 단일 클릭 시 드래그 시작 전 임시 선택
                                setSelectedLocalIds([area.localId]);
                            }
                        }}
                        onMouseUp={(e: MouseEvent | TouchEvent) => {
                            if (!isEditMode) return;
                            // 드래그가 발생하지 않았고 Shift 키도 누르지 않았을 때 선택 해제 (단순 클릭 뗐을 때 해제)
                            const isShiftKey = e instanceof MouseEvent && e.shiftKey;
                            if (!isDraggingRef.current && !isShiftKey) {
                                setSelectedLocalIds([]);
                            }
                        }}
                        onDoubleClick={(e: MouseEvent | TouchEvent) => {
                            e.stopPropagation();
                            if (isEditMode) {
                                onOpenSearchModal(area.localId);
                            }
                        }}
                    >
                        {/* Booth Info Display (Centered) */}
                        {area.boothName && (
                            <div
                                className="flex flex-col items-center justify-center bg-white/90 text-gray-800 px-2 py-1 rounded shadow-sm overflow-hidden max-w-full pointer-events-none"
                            >
                                {area.locationCode && (
                                    <span
                                        className="text-[9px] font-semibold text-gray-500 mb-0.5 whitespace-nowrap text-ellipsis overflow-hidden max-w-full">
                                        {area.locationCode}
                                    </span>
                                )}
                                <span
                                    className="text-xs font-bold whitespace-nowrap text-ellipsis overflow-hidden max-w-full">
                                    {area.boothName}
                                </span>
                            </div>
                        )}
                    </Rnd>
                ))}
            </div>
        </div>
    );
}
```

### 5. `fe/freeline-super/src/app/events/[eventId]/page.tsx`

```tsx
"use client";

import React, {useState, useEffect, useRef} from "react";
import { useParams, useRouter } from "next/navigation";
import { Sidebar } from "@/components/Sidebar";
import { EditEventModal } from "@/components/EditEventModal";
import {BoothMapEditor} from "@/components/map/BoothMapEditor";
import {BoothSearchModal} from "@/components/map/BoothSearchModal";
import type {BoothMapAreaInfo} from "@/lib/api/boothMap";
import {eventApi, Event} from "@/lib/api/event";
import { authApi } from "@/lib/api/auth";
import {boothMapApi} from "@/lib/api/boothMap";
import { useModal } from "@/context/ModalContext";
import {useLeaveConfirm} from "@/hooks/useLeaveConfirm";
import {
  Map as MapIcon,
  Upload,
    Calendar,
    MapPin,
    Loader2,
    Save,
    ZoomIn,
    ZoomOut,
    RotateCcw,
    X
} from "lucide-react";

interface AreaItem {
    readonly boothId: number | null;
    readonly boothName?: string;
    readonly locationCode?: string;
    readonly waitingCount?: number;
    readonly estimatedWaitTime?: number;
    readonly adminName?: string;
    readonly contact?: string;
    readonly color?: string;
    readonly xRatio: number;
    readonly yRatio: number;
    readonly widthRatio: number;
    readonly heightRatio: number;
    readonly localId: string;
}

// [NEW] 보기 모드 플로팅 모달에 표시할 선택된 부스 정보 타입
interface SelectedBoothInfo {
    readonly localId: string;
    readonly boothId: number;
    readonly boothName: string;
    readonly locationCode?: string;
    readonly waitingCount: number;
    readonly estimatedWaitTime: number;
}

export default function EventDetailPage() {
  const params = useParams();
    const eventId = Number(params.eventId as string);
  const router = useRouter();
  const { showAlert, showConfirm } = useModal();

  const [event, setEvent] = useState<Event | null>(null);
  const [userName, setUserName] = useState("관리자");
  const [isLoading, setIsLoading] = useState(true);
  const [isEditModalOpen, setIsEditModalOpen] = useState(false);

    // Map state
    const [layoutImageUrl, setLayoutImageUrl] = useState<string | null>(null);
    const [eventMapId, setEventMapId] = useState<number | null>(null);
    const [isEditMode, setIsEditMode] = useState(false);
    const [mapStatus, setMapStatus] = useState<"NONE" | "DRAFT" | "PUBLISHED">("NONE");
    const [areas, setAreas] = useState<AreaItem[]>([]);
    const [originalAreas, setOriginalAreas] = useState<AreaItem[]>([]);
    const [areasHistory, setAreasHistory] = useState<AreaItem[][]>([]);
    const [isSaving, setIsSaving] = useState(false);

    // Container dimensions
    const containerRef = useRef<HTMLDivElement>(null);
    const [containerSize, setContainerSize] = useState({width: 0, height: 0});

    // Zoom & Pan state
    const [zoomLevel, setZoomLevel] = useState(1);
    const [zoomOrigin, setZoomOrigin] = useState({x: '50%', y: '50%'});
    const [panPosition, setPanPosition] = useState({x: 0, y: 0});
    const isPanningRef = useRef(false);
    const lastPanMousePositionRef = useRef({x: 0, y: 0});

    // Search Modal state
    const [isSearchModalOpen, setIsSearchModalOpen] = useState(false);
    const [activeLocalId, setActiveLocalId] = useState<string | null>(null);
    const [selectedBoothInfo, setSelectedBoothInfo] = useState<SelectedBoothInfo | null>(null);

    const [hasUnsavedChanges, setHasUnsavedChanges] = useState(false);

    // Warn before leaving if unsaved changes exist
    useLeaveConfirm(hasUnsavedChanges);

    const fetchUserInfo = async () => {
        const userRes = await authApi.getMe();
        if (userRes.data?.success && userRes.data?.data?.name) {
            setUserName(userRes.data.data.name);
        }
    };

    const fetchEventDetail = async () => {
        const eventRes = await eventApi.getEvent(eventId.toString());
        let detail = null;
        if (eventRes.data?.success && eventRes.data?.data) {
            detail = eventRes.data.data;
        } else if ((eventRes.data as any)?.eventId) {
            detail = eventRes.data;
        }

        if (detail !== null) {
            setEvent(detail as Event);
        }
    };

    const fetchMapData = async () => {
        try {
            const mapRes = await boothMapApi.getBoothMap(eventId);
            if (!mapRes.data?.success || !mapRes.data?.data) return;

            const data = mapRes.data.data;
            setLayoutImageUrl(data.mapImageUrl);
            setEventMapId(data.eventMapId);

            if (data.booths?.length > 0) {
                const mappedAreas = data.booths.map((b: BoothMapAreaInfo) => ({
                    localId: `db-${b.areaId || b.boothId}`,
                    boothId: b.boothId,
                    boothName: b.boothName,
                    locationCode: b.locationCode,
                    waitingCount: b.waitingCount,
                    estimatedWaitTime: b.estimatedWaitTime,
                    xRatio: b.xRatio,
                    yRatio: b.yRatio,
                    widthRatio: b.widthRatio,
                    heightRatio: b.heightRatio,
                }));
                setAreas(mappedAreas);
                setOriginalAreas(mappedAreas);
                setMapStatus("PUBLISHED");
                setSelectedBoothInfo(null);
            } else if (data.drafts?.length > 0) {
                const newDrafts = data.drafts.map((d: any, idx: number) => ({
                    localId: `ai-draft-${idx}-${Date.now()}`,
                    boothId: null,
                    xRatio: d.xRatio,
                    yRatio: d.yRatio,
                    widthRatio: d.widthRatio,
                    heightRatio: d.heightRatio,
                }));
                setAreas(newDrafts);
                setOriginalAreas(newDrafts);
                setMapStatus("DRAFT");
                setSelectedBoothInfo(null);
            } else {
                setAreas([]);
                setOriginalAreas([]);
                setMapStatus("NONE");
                setSelectedBoothInfo(null);
            }
        } catch (mapErr) {
            console.log("No map data found for this event", mapErr);
        }
    };

    useEffect(() => {
        const fetchData = async () => {
            try {
                setIsLoading(true);
                await Promise.all([fetchUserInfo(), fetchEventDetail(), fetchMapData()]);
            } catch (error) {
                console.error("Failed to fetch event detail:", error);
            } finally {
                setIsLoading(false);
            }
        };

        if (eventId) {
            fetchData();
        }
    }, [eventId]);

    useEffect(() => {
        const updateSize = () => {
            if (containerRef.current) {
                setContainerSize({
                    width: containerRef.current.offsetWidth,
                    height: containerRef.current.offsetHeight,
                });
            }
        };

        // Delay initial measure slightly to ensure DOM is fully painted
        setTimeout(updateSize, 100);
        globalThis.addEventListener("resize", updateSize);
        return () => globalThis.removeEventListener("resize", updateSize);
    }, [layoutImageUrl]);

    useEffect(() => {
        return () => {
            if (layoutImageUrl?.startsWith('blob:')) {
                URL.revokeObjectURL(layoutImageUrl);
            }
        };
    }, [layoutImageUrl]);

    useEffect(() => {
        // [NEW] 부스 정보가 새로 로드되거나 편집 반영될 때 모달 데이터도 최신 상태로 유지한다.
        setSelectedBoothInfo((prev) => {
            if (prev === null) {
                return null;
            }

            const matchedArea = areas.find((area) => area.localId === prev.localId);
            if (matchedArea === undefined || matchedArea.boothId === null || matchedArea.boothName === undefined) {
                return null;
            }

            return {
                localId: matchedArea.localId,
                boothId: matchedArea.boothId,
                boothName: matchedArea.boothName,
                locationCode: matchedArea.locationCode,
                waitingCount: matchedArea.waitingCount ?? 0,
                estimatedWaitTime: matchedArea.estimatedWaitTime ?? 0,
            };
        });
    }, [areas]);

    // Prevent default scroll when using Alt+Wheel on map container
    useEffect(() => {
        const handleWheel = (e: WheelEvent) => {
            if (e.altKey) {
                e.preventDefault();
            }
        };
        const el = containerRef.current;
        if (el) {
            el.addEventListener('wheel', handleWheel, {passive: false});
        }
        return () => {
            if (el) {
                el.removeEventListener('wheel', handleWheel);
            }
        };
    }, []);

    const handleToggleEditMode = () => {
        if (isEditMode) {
            if (hasUnsavedChanges) {
                showConfirm("저장되지 않은 변경사항이 있습니다. 보기 모드로 이동하면 변경사항이 취소됩니다. 이동하시겠습니까?", () => {
                    setAreas(originalAreas);
                    setAreasHistory([]);
                    setHasUnsavedChanges(false);
                    setSelectedBoothInfo(null);
                    setIsEditMode(false);
                });
            } else {
                setSelectedBoothInfo(null);
                setIsEditMode(false);
            }
        } else {
            setSelectedBoothInfo(null);
            setIsEditMode(true);
        }
    };

    const handleAreasChange = (newAreas: AreaItem[]) => {
        setAreasHistory(prev => [...prev, areas]);
        setAreas(newAreas);
        setHasUnsavedChanges(true);
    };

    const handleUndo = () => {
        if (areasHistory.length === 0) return;
        const previousAreas = areasHistory.at(-1);
        if (previousAreas) {
            setAreas(previousAreas);
            setAreasHistory(prev => prev.slice(0, -1));
            setHasUnsavedChanges(true);
        }
    };

    const handleLayoutUpload = async (e: React.ChangeEvent<HTMLInputElement>) => {
        const file = e.target.files?.[0];
        if (!file) return;

        try {
            setIsLoading(true);
            const res = await boothMapApi.uploadMapImage(eventId, file, true);

            if (res.data?.success && res.data?.data) {
                const data = res.data.data;
                setLayoutImageUrl(data.imagePath);
                setEventMapId(data.eventMapId);

                // AI Drafts processing
                if (data.drafts?.length > 0) {
                    const newDrafts = data.drafts.map((d: any, idx: number) => ({
                        localId: `ai-draft-${idx}-${Date.now()}`,
                        boothId: null,
                        xRatio: d.xRatio,
                        yRatio: d.yRatio,
                        widthRatio: d.widthRatio,
                        heightRatio: d.heightRatio,
                    }));
                    setAreas(newDrafts);
                    setOriginalAreas(newDrafts);
                    setMapStatus("DRAFT");
                    setHasUnsavedChanges(true);
                    setSelectedBoothInfo(null);
                    setIsEditMode(true); // Automatically enter edit mode
                } else {
                    setAreas([]);
                    setOriginalAreas([]);
                    setMapStatus("NONE");
                    setHasUnsavedChanges(false);
                    setSelectedBoothInfo(null);
                }
            }
        } catch (err: any) {
            const errorStatus = err.response?.data?.status || err.response?.data?.error?.status;
            const message = errorStatus === "INVALID_IMAGE_FORMAT"
                ? "지원하지 않는 이미지 포맷이거나 손상된 파일입니다."
                : "지도 업로드에 실패했습니다.";
            showAlert(message);
        } finally {
            setIsLoading(false);
        }
    };

    const handleSaveMap = async () => {
        if (eventMapId === null) return;

        const hasUnmapped = areas.some(a => a.boothId === null);
        if (hasUnmapped) {
            showConfirm("설정되지 않은 부스가 있습니다. 임시저장하시겠습니까?", async () => {
                await handleTempSave();
            });
            return;
        }

        // Filter out unmapped areas
        const validAreas = areas.filter(a => a.boothId !== null).map(a => ({
            boothId: a.boothId as number,
            xRatio: a.xRatio,
            yRatio: a.yRatio,
            widthRatio: a.widthRatio,
            heightRatio: a.heightRatio
        }));

        try {
            setIsSaving(true);
            await boothMapApi.updateBoothMapAreas(eventId, eventMapId, validAreas);
            setOriginalAreas(areas);
            setMapStatus("PUBLISHED");
            setIsEditMode(false);
            setHasUnsavedChanges(false);
            setSelectedBoothInfo(null);
            showAlert("저장되었습니다.");
        } catch (err) {
            console.error("Failed to save map areas", err);
            showAlert("지도 저장에 실패했습니다.");
        } finally {
            setIsSaving(false);
        }
    };

    const handleTempSave = async () => {
        if (eventMapId === null) return;
        try {
            setIsSaving(true);
            await boothMapApi.updateBoothMapSnapshot(eventId, eventMapId, {areas});
            setOriginalAreas(areas);
            setMapStatus("DRAFT");
            setHasUnsavedChanges(false);
            showAlert("임시저장되었습니다.");
        } catch (err) {
            console.error("Failed to save snapshot", err);
            showAlert("임시저장에 실패했습니다.");
        } finally {
            setIsSaving(false);
        }
    };

    const handleAddArea = () => {
        setAreasHistory(prev => [...prev, areas]);
        const newArea = {
            localId: `new-${Date.now()}`,
            boothId: null,
            xRatio: 0.45,
            yRatio: 0.45,
            widthRatio: 0.1,
            heightRatio: 0.1,
        };
        setAreas(prev => {
            setHasUnsavedChanges(true);
            return [...prev, newArea];
        });
    };

    const handleOpenSearchModal = (localId: string) => {
        setActiveLocalId(localId);
        setIsSearchModalOpen(true);
    };

    const handleSelectBooth = (data: {
        boothId: number | null;
        boothName: string;
        locationCode: string;
        adminName: string;
        contact: string;
        color: string;
    }) => {
        if (activeLocalId === null) return;
        setAreasHistory(prev => [...prev, areas]);

        setAreas(prev => {
            setHasUnsavedChanges(true);
            return prev.map(area => {
                if (area.localId === activeLocalId) {
                    return {
                        ...area,
                        boothId: data.boothId,
                        boothName: data.boothName,
                        locationCode: data.locationCode,
                        adminName: data.adminName,
                        contact: data.contact,
                        color: data.color
                    };
                }
                return area;
            });
        });

        setIsSearchModalOpen(false);
        setActiveLocalId(null);
    };

    const handleAreaClick = (area: AreaItem) => {
        if (isEditMode || area.boothId === null || area.boothName === undefined) {
            return;
        }

        // [NEW] 보기 모드에서 클릭한 부스 정보를 플로팅 모달 상태에 저장한다.
        setSelectedBoothInfo({
            localId: area.localId,
            boothId: area.boothId,
            boothName: area.boothName,
            locationCode: area.locationCode,
            waitingCount: area.waitingCount ?? 0,
            estimatedWaitTime: area.estimatedWaitTime ?? 0,
        });
    };

    const handleDeleteArea = () => {
        if (activeLocalId === null) return;
        setAreasHistory(prev => [...prev, areas]);

        setAreas(prev => {
            const next = prev.filter(area => area.localId !== activeLocalId);
            setHasUnsavedChanges(true);
            return next;
        });
        setIsSearchModalOpen(false);
        setActiveLocalId(null);
    };

    if (isLoading && layoutImageUrl === null) {
    return (
      <div className="flex h-screen items-center justify-center bg-[#F1F3F5]">
        <Loader2 className="w-12 h-12 animate-spin text-[#2D2A4A]" />
      </div>
    );
  }

    if (event === null) {
    return (
      <div className="flex h-screen items-center justify-center bg-[#F1F3F5]">
        <div className="text-center">
          <h2 className="text-2xl font-bold text-gray-800">행사를 찾을 수 없습니다.</h2>
          <button onClick={() => router.push("/")} className="mt-4 text-[#2D2A4A] font-bold hover:underline">
            목록으로 돌아가기
          </button>
        </div>
      </div>
    );
  }

    const mappedBoothIds = areas.filter(a => a.boothId !== null).map(a => a.boothId as number);
    const currentActiveArea = areas.find(a => a.localId === activeLocalId);
    const currentBoothId = currentActiveArea?.boothId ?? null;

  return (
    <div className="flex bg-[#F1F3F5] h-screen overflow-hidden">
        <Sidebar userName={userName} role="총괄 팀장" eventId={eventId.toString()}/>

      <main className="flex-1 flex flex-col p-8 overflow-y-auto">
        {/* Header Section */}
        <div className="flex flex-col items-center justify-center mb-8 text-center pt-4">
          <h1 className="text-[56px] font-black text-[#2D2A4A] leading-tight tracking-tight uppercase">
            {event.name}
          </h1>
          <div className="mt-4 flex flex-col items-center gap-2">
            <div className="flex items-center gap-2.5 text-[22px] font-bold text-gray-400">
              <Calendar className="w-6 h-6" />
                <span>{event.startDate.replaceAll('-', '.')} ~ {event.endDate.replaceAll('-', '.')}</span>
            </div>
            <div className="flex items-center gap-2.5 text-[24px] font-bold text-gray-500 mt-0.5">
              <MapPin className="w-6 h-6" />
              <span>{event.locationAddress || "장소 정보 없음"}</span>
            </div>
          </div>
        </div>

        {/* Content Area */}
          <div
              className="w-full max-w-7xl mx-auto bg-white rounded-[40px] shadow-sm border border-gray-100 p-10 flex flex-col relative overflow-hidden min-h-162.5">

          {/* Status Indicators with Edit Button */}
          <div className="flex items-center gap-6 mb-8">
            <div className="flex items-center gap-2">
              <div className="w-4 h-4 rounded-full bg-[#10B981]" />
                <span className="text-[13px] font-bold text-gray-600">원활</span>
            </div>
            <div className="flex items-center gap-2">
              <div className="w-4 h-4 rounded-full bg-[#F59E0B]" />
                <span className="text-[13px] font-bold text-gray-600">보통</span>
            </div>
            <div className="flex items-center gap-2">
              <div className="w-4 h-4 rounded-full bg-[#EF4444]" />
                <span className="text-[13px] font-bold text-gray-600">혼잡</span>
            </div>
              <div className="ml-auto flex gap-3">
                  {layoutImageUrl && (
                      <>
                          {isEditMode ? (
                              <>
                                  <button
                                      onClick={handleUndo}
                                      disabled={areasHistory.length === 0}
                                      className="flex items-center gap-2 px-5 py-2.5 bg-gray-100 text-gray-700 rounded-xl font-black text-[15px] hover:bg-gray-200 transition-all shadow-sm disabled:opacity-50 disabled:cursor-not-allowed"
                                  >
                                      이전으로
                                  </button>
                                  <button
                                      onClick={handleAddArea}
                                      className="flex items-center gap-2 px-5 py-2.5 bg-blue-100 text-blue-700 rounded-xl font-black text-[15px] hover:bg-blue-200 transition-all shadow-sm"
                                  >
                                      <MapPin className="w-5 h-5"/>
                                      영역 추가
                                  </button>
                              </>
                          ) : (
                              <>
                                  <input
                                      type="file"
                                      id="layout-upload-overlay"
                                      accept="image/*"
                                      className="hidden"
                                      onChange={handleLayoutUpload}
                                  />
                                  <label
                                      htmlFor="layout-upload-overlay"
                                      className="flex items-center gap-2 px-5 py-2.5 bg-gray-100 text-gray-700 rounded-xl font-black text-[15px] hover:bg-gray-200 transition-all shadow-sm cursor-pointer"
                                  >
                                      <Upload className="w-5 h-5"/>
                                      새 지도 업로드
                                  </label>
                              </>
                          )}
                          <button
                              onClick={handleToggleEditMode}
                              className={`flex items-center gap-2 px-5 py-2.5 rounded-xl font-black text-[15px] transition-all shadow-sm ${isEditMode ? "bg-white text-gray-700 border border-gray-200 hover:bg-gray-50" : "bg-[#DBFC53] text-[#2D2A4A] hover:bg-[#c9e846]"}`}
                          >
                              {isEditMode ? "보기 모드" : "편집 모드"}
                          </button>
                      </>
                  )}
            </div>
          </div>

          {/* Map Layout Area */}
              <div
                  ref={containerRef}
                  className="flex-1 bg-[#F1F3F5] rounded-[32px] flex items-center justify-center border-2 border-dashed border-gray-200 overflow-hidden relative group"
                  role="region"
                  aria-label="Map view"
                  tabIndex={0}
                  onWheel={(e) => {
                      if (e.altKey) {
                          e.preventDefault();
                          if (!containerRef.current) return;

                          const rect = containerRef.current.getBoundingClientRect();
                          const x = ((e.clientX - rect.left) / rect.width) * 100;
                          const y = ((e.clientY - rect.top) / rect.height) * 100;

                          // Only set origin if we are actually zooming
                          setZoomOrigin({x: `${x}%`, y: `${y}%`});

                          setZoomLevel(prev => {
                              const newZoom = e.deltaY < 0 ? prev + 0.1 : prev - 0.1;
                              return Math.min(Math.max(0.5, newZoom), 3);
                          });
                      }
                  }}
                  onMouseDown={(e) => {
                      if (e.altKey) {
                          e.preventDefault();
                          isPanningRef.current = true;
                          lastPanMousePositionRef.current = {x: e.clientX, y: e.clientY};
                      }
                  }}
                  onMouseMove={(e) => {
                      if (isPanningRef.current) {
                          const deltaX = e.clientX - lastPanMousePositionRef.current.x;
                          const deltaY = e.clientY - lastPanMousePositionRef.current.y;
                          setPanPosition(prev => ({
                              x: prev.x + deltaX,
                              y: prev.y + deltaY
                          }));
                          lastPanMousePositionRef.current = {x: e.clientX, y: e.clientY};
                      }
                  }}
                  onMouseUp={() => {
                      isPanningRef.current = false;
                  }}
                  onMouseLeave={() => {
                      isPanningRef.current = false;
                  }}
                  style={{
                      cursor: isPanningRef.current ? 'grabbing' : 'default'
                  }}
              >
                  {/* Temporary Save Badge */}
                  {!isEditMode && mapStatus === 'DRAFT' && layoutImageUrl && (
                      <div
                          className="absolute top-4 left-4 z-50 bg-yellow-100 text-yellow-800 px-4 py-2 rounded-full shadow-md font-bold text-sm flex items-center gap-2 border border-yellow-300">
                          <span>⚠️</span>
                          임시 저장된 데이터가 있습니다.
                      </div>
                  )}

                  {/* Floating Zoom Controls */}
                  {layoutImageUrl && (
                      <div
                          className="absolute top-4 right-4 z-50 flex flex-col items-center bg-white/90 backdrop-blur-sm rounded-xl shadow-md border border-gray-200 overflow-hidden transition-opacity opacity-70 hover:opacity-100">
                          <button
                              onClick={() => {
                                  setZoomOrigin({x: '50%', y: '50%'});
                                  setZoomLevel(prev => Math.min(3, prev + 0.1));
                              }}
                              className="p-2 hover:bg-gray-100 transition-colors text-gray-600"
                              title="확대"
                          >
                              <ZoomIn className="w-5 h-5"/>
                          </button>
                          <button
                              onClick={() => {
                                  setZoomOrigin({x: '50%', y: '50%'});
                                  setZoomLevel(prev => Math.max(0.5, prev - 0.1));
                              }}
                              className="p-2 hover:bg-gray-100 transition-colors text-gray-600"
                              title="축소"
                          >
                              <ZoomOut className="w-5 h-5"/>
                          </button>
                          <div className="h-[1px] w-6 bg-gray-200 my-1"></div>
                          <button
                              onClick={() => {
                                  setZoomLevel(1);
                                  setPanPosition({x: 0, y: 0});
                                  setZoomOrigin({x: '50%', y: '50%'});
                              }}
                              className="p-2 hover:bg-gray-100 transition-colors text-gray-600"
                              title="원래 크기"
                          >
                              <RotateCcw className="w-4 h-4"/>
                          </button>
                      </div>
                  )}

            {layoutImageUrl ? (
                <div
                    style={{
                        transform: `translate(${panPosition.x}px, ${panPosition.y}px) scale(${zoomLevel})`,
                        transformOrigin: `${zoomOrigin.x} ${zoomOrigin.y}`,
                        transition: isPanningRef.current ? 'none' : 'transform 0.2s ease-out',
                        width: '100%',
                        height: '100%'
                    }}
                >
                    <BoothMapEditor
                        layoutImageUrl={layoutImageUrl}
                        initialAreas={areas}
                        isEditMode={isEditMode}
                        onAreaClick={handleAreaClick}
                        containerWidth={containerSize.width}
                        containerHeight={containerSize.height}
                        onOpenSearchModal={handleOpenSearchModal}
                        onAreasChange={handleAreasChange}
                        selectedLocalId={selectedBoothInfo?.localId ?? null}
                        zoomLevel={zoomLevel}
                        hideBackground={!isEditMode && mapStatus === 'PUBLISHED'}
                    />
                </div>
            ) : (
                <div className="flex flex-col items-center gap-6 group w-full h-full justify-center">
                    <div
                        className="w-24 h-24 rounded-full bg-white flex items-center justify-center shadow-lg group-hover:scale-110 transition-transform">
                  <MapIcon className="w-10 h-10 text-gray-300" />
                </div>
                <div className="text-center">
                  <p className="text-gray-500 font-bold text-[18px]">등록된 박람회 배치도가 없습니다.</p>
                    <p className="text-gray-400 text-[14px] mt-2">배치도 사진을 업로드하면 AI가 부스 위치를 분석합니다.</p>
                </div>
                    <div className="mt-4">
                        <input
                            type="file"
                            id="layout-upload-empty"
                            accept="image/*"
                            className="hidden"
                            onChange={handleLayoutUpload}
                        />
                        <label
                            htmlFor="layout-upload-empty"
                            className="bg-[#2D2A4A] text-white px-8 py-4 rounded-2xl font-black text-[18px] shadow-lg flex items-center gap-3 cursor-pointer hover:bg-[#1a1836] transition-colors"
                        >
                            <Upload className="w-6 h-6"/>
                            지도 업로드 및 자동 분석
                        </label>
                    </div>
                </div>
            )}

                  {/* [NEW] 보기 모드 전용 부스 정보 플로팅 모달 */}
                  {!isEditMode && selectedBoothInfo !== null && (
                      <div className="absolute left-6 bottom-6 z-50 w-full max-w-sm">
                          <div className="rounded-[28px] border border-white/70 bg-white/92 p-6 shadow-[0_24px_60px_rgba(45,42,74,0.18)] backdrop-blur-md">
                              <div className="flex items-start justify-between gap-4">
                                  <div>
                                      <p className="text-[11px] font-black uppercase tracking-[0.24em] text-[#7C7A92]">
                                          Booth Detail
                                      </p>
                                      <h3 className="mt-2 text-[28px] font-black leading-tight text-[#2D2A4A]">
                                          {selectedBoothInfo.boothName}
                                      </h3>
                                      <p className="mt-2 text-sm font-bold text-gray-500">
                                          {selectedBoothInfo.locationCode || "위치 코드 미등록"}
                                      </p>
                                  </div>
                                  <div className="rounded-full bg-[#F3F1FF] px-3 py-1 text-xs font-black text-[#5A4EB2]">
                                      실시간
                                  </div>
                              </div>

                              <div className="mt-6 grid grid-cols-2 gap-3">
                                  <div className="rounded-2xl bg-[#F6F7FB] px-4 py-4">
                                      <p className="text-xs font-black uppercase tracking-[0.18em] text-gray-400">
                                          Waiting
                                      </p>
                                      <p className="mt-2 text-3xl font-black text-[#2D2A4A]">
                                          {selectedBoothInfo.waitingCount}
                                      </p>
                                      <p className="mt-1 text-xs font-bold text-gray-500">
                                          현재 대기 인원
                                      </p>
                                  </div>
                                  <div className="rounded-2xl bg-[#FFF7E8] px-4 py-4">
                                      <p className="text-xs font-black uppercase tracking-[0.18em] text-[#C4881A]">
                                          ETA
                                      </p>
                                      <p className="mt-2 text-3xl font-black text-[#9A5B00]">
                                          {selectedBoothInfo.estimatedWaitTime}
                                          <span className="ml-1 text-lg">분</span>
                                      </p>
                                      <p className="mt-1 text-xs font-bold text-[#B27619]">
                                          예상 대기 시간
                                      </p>
                                  </div>
                              </div>

                              <div className="mt-5 rounded-2xl border border-[#E7E5F4] bg-[#FBFAFF] px-4 py-3">
                                  <p className="text-xs font-black uppercase tracking-[0.18em] text-[#8A86B0]">
                                      Summary
                                  </p>
                                  <p className="mt-2 text-sm font-bold leading-6 text-[#4D496D]">
                                      현재 이 부스에는 {selectedBoothInfo.waitingCount}명이 대기 중이며,
                                      지금 줄을 설 경우 예상 대기 시간은 약 {selectedBoothInfo.estimatedWaitTime}분입니다.
                                  </p>
                              </div>

                              <div className="mt-5 flex justify-end">
                                  <button
                                      onClick={() => setSelectedBoothInfo(null)}
                                      className="inline-flex items-center gap-2 rounded-full bg-[#2D2A4A] px-4 py-2 text-sm font-black text-white transition-colors hover:bg-[#1D1A38]"
                                  >
                                      <X className="h-4 w-4"/>
                                      닫기
                                  </button>
                              </div>
                          </div>
                      </div>
                  )}
              </div>

              {/* Action Buttons (Save) */}
              <div className="flex justify-end gap-3 mt-6 min-h-[56px]">
                  {layoutImageUrl && isEditMode && (
                      <>
                          <button
                              onClick={handleTempSave}
                              disabled={isSaving}
                              className="flex items-center gap-2 px-6 py-3 bg-green-100 text-green-700 rounded-2xl font-black text-[16px] hover:bg-green-200 transition-all shadow-sm disabled:opacity-50"
                          >
                              {isSaving ? <Loader2 className="w-5 h-5 animate-spin"/> : <Save className="w-5 h-5"/>}
                              임시저장
                          </button>
                          <button
                              onClick={handleSaveMap}
                              disabled={isSaving}
                              className="flex items-center gap-2 px-6 py-3 bg-[#2D2A4A] text-white rounded-2xl font-black text-[16px] hover:scale-105 transition-all shadow-md active:scale-95 disabled:opacity-50"
                          >
                              {isSaving ? <Loader2 className="w-5 h-5 animate-spin"/> : <Save className="w-5 h-5"/>}
                              저장하기
                          </button>
                      </>
                  )}
              </div>
        </div>
      </main>

      <EditEventModal
        isOpen={isEditModalOpen}
        onClose={() => {
          setIsEditModalOpen(false);
            globalThis.location.reload();
        }}
        event={event}
      />

        <BoothSearchModal
            isOpen={isSearchModalOpen}
            onClose={() => setIsSearchModalOpen(false)}
            eventId={eventId}
            alreadyMappedBoothIds={mappedBoothIds}
            currentBoothId={currentBoothId}
            currentData={currentActiveArea}
            onSelect={handleSelectBooth}
            onDeleteArea={handleDeleteArea}
        />
    </div>
  );
}
```
