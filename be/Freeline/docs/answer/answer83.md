# Prompt 83 구현 보고서

## 1. 작업 개요

이번 작업의 목적은 총괄 관리자 웹 `fe/freeline-super`의 지도 편집기에서 렌더링되는 부스 박스 내부 텍스트 UI를 정중앙으로 재배치하는 것이었다.

기존에는 파란색 부스 박스 안의 흰색 정보 컨테이너(`bg-white/90`)가 시각적으로 상단에 치우쳐 보였고, 박스가 작아질 때 텍스트 컨테이너가 답답하게 보일 여지도 있었다.

이에 따라 `fe/freeline-super/src/components/map/BoothMapEditor.tsx`의 `<Rnd>` 내부 렌더링 마크업을 조정하여 다음을 반영했다.

- 부스 정보 컨테이너를 박스의 수평/수직 정중앙에 확실히 배치
- 작은 박스에서도 텍스트가 바깥으로 튀어나가지 않도록 `overflow-hidden`, `max-w-full`, `max-h-full`, `truncate`, `p-1` 강화
- 수정된 UI 블록에 `// [MODIFIED] 부스 정보 정중앙 배치 및 스타일 개선` 주석 추가

## 2. 수정 내용

### 2-1. 중앙 정렬 방식 변경

기존에는 텍스트 컨테이너 자체에 `flex flex-col items-center justify-center`가 적용되어 있었지만, 실제로는 텍스트 컨테이너가 `<Rnd>` 전체 높이를 채우지 않아 박스 중앙 정렬이 완전히 보장되지 않았다.

그래서 다음 구조로 변경했다.

1. `<Rnd>` 내부 최상위에 `h-full w-full`을 가지는 래퍼 추가
2. 해당 래퍼에 `flex items-center justify-center` 적용
3. 흰색 텍스트 컨테이너는 그 내부에서 중앙 배치되도록 유지

이렇게 하면 부스 박스 자체의 전체 영역을 기준으로 항상 정중앙 정렬이 이루어진다.

### 2-2. 텍스트 넘침 방지 개선

작은 박스에서도 레이아웃이 깨지지 않도록 아래 조정을 함께 적용했다.

- 바깥 래퍼: `overflow-hidden p-1`
- 흰색 컨테이너: `max-h-full w-full max-w-full overflow-hidden`
- 텍스트: `max-w-full truncate`
- 줄 간격: `leading-tight`
- 텍스트 정렬: `text-center`

이 조합으로 위치 코드와 부스명이 박스 안쪽에 최대한 안정적으로 머물도록 만들었다.

## 3. 검증 결과

실행 명령:

```bash
cd fe/freeline-super
npm run build
```

결과:

- `next build` 성공
- 타입 검사 통과
- 정적 페이지 생성 완료
- 다중 lockfile 경고만 있었고 빌드는 정상 완료

## 4. 수정 파일

- `fe/freeline-super/src/components/map/BoothMapEditor.tsx`

## 5. 수정된 전체 코드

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
                        {/* [MODIFIED] 부스 정보 정중앙 배치 및 스타일 개선 */}
                        {area.boothName && (
                            <div className="pointer-events-none flex h-full w-full items-center justify-center overflow-hidden p-1">
                                <div
                                    className="flex max-h-full w-full max-w-full flex-col items-center justify-center overflow-hidden rounded bg-white/90 px-2 py-1 text-center text-gray-800 shadow-sm"
                                >
                                    {area.locationCode && (
                                        <span
                                            className="max-w-full truncate text-[9px] font-semibold leading-tight text-gray-500">
                                            {area.locationCode}
                                        </span>
                                    )}
                                    <span
                                        className="max-w-full truncate text-xs font-bold leading-tight">
                                        {area.boothName}
                                    </span>
                                </div>
                            </div>
                        )}
                    </Rnd>
                ))}
            </div>
        </div>
    );
}
```
```
