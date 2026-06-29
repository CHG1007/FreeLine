# Prompt 81 구현 보고서

## 1. 작업 개요

이번 작업에서는 `be/Freeline/docs/prompt/prompt81.md`의 지시에 따라 아래 두 가지 프론트엔드 이슈를 수정했다.

1. 방문자 웹에서 `locationCode.localeCompare(...)` 호출 시 `locationCode`가 `null`인 데이터가 들어오면 런타임 에러가 발생하던 문제
2. 관리자 웹 이벤트 상세 페이지의 보기 모드 플로팅 모달이 `overflow-hidden`이 걸린 지도 컨테이너 내부에 렌더링되어 화면 하단이 잘리던 문제

## 2. 원인 분석 및 해결 내용

### 2-1. 방문자 웹 `localeCompare` 에러

`rg -n "localeCompare" fe/freeline-user fe/freeline-booth fe/freeline-super` 로 전수 검색한 결과, 방문자 웹에서는 아래 한 곳에서만 `localeCompare`를 사용하고 있었다.

- `fe/freeline-user/src/features/app-data/context.tsx`

문제 구간은 `loadBooths()` 내부의 정렬 로직이었다.

기존 코드:

```ts
return booths.sort((left, right) => left.locationCode.localeCompare(right.locationCode));
```

`boothmap` 응답 고도화 이후 일부 부스의 `locationCode`가 `null`로 들어올 수 있게 되었고, 이 상태에서 `localeCompare`를 직접 호출하면 `Cannot read properties of null (reading 'localeCompare')` 예외가 발생한다.

이를 해결하기 위해 아래와 같이 null-safe 정렬 로직으로 변경했다.

- `left.locationCode ?? ''`
- `right.locationCode ?? ''`

즉, `null` 또는 `undefined`이면 빈 문자열로 치환한 뒤 `localeCompare`를 호출하도록 수정했다.

### 2-2. 관리자 웹 플로팅 모달 잘림

`fe/freeline-super/src/app/events/[eventId]/page.tsx`를 확인한 결과, 보기 모드 플로팅 모달이 아래 구조처럼 지도 컨테이너 내부에 위치하고 있었다.

- 지도 컨테이너: `overflow-hidden`
- 모달 위치: 지도 컨테이너 내부 `absolute left-6 bottom-6`

이 구조에서는 컨테이너 경계를 벗어나는 모달 하단 영역이 잘릴 수밖에 없다.

해결 방법은 다음과 같다.

1. 모달 JSX를 지도 컨테이너 바깥, `<main>` 내부로 이동
2. 위치 기준을 `absolute`에서 `fixed`로 변경
3. `pointer-events-none` / `pointer-events-auto`를 적용해 모달 바깥은 클릭을 막지 않고 모달 내부 버튼은 정상 동작하도록 구성
4. 사이드바(`w-64`)를 고려해 데스크톱에서는 `md:left-[calc(16rem+2rem)]`로 배치

추가로 요구사항에 맞게 수정 위치에는 `// [FIXED]` 또는 JSX 주석을 남겨 어떤 문제를 해결한 코드인지 바로 식별할 수 있도록 처리했다.

## 3. 검증 결과

### 3-1. 방문자 웹

처음에는 `npm run build`를 시도했지만 `fe/freeline-user`에는 `build` 스크립트가 없어서 사용할 수 없었다.  
그 대신 의존성 설치 후 lint 검증을 수행했다.

실행 내역:

```bash
cd fe/freeline-user
npm install
npm run lint
```

결과:

- `npm install` 성공
- `npm run lint` 성공

참고:

- 검증 과정에서 `fe/freeline-user/package-lock.json`이 npm 재해석으로 변경되었다.

### 3-2. 관리자 웹

실행 내역:

```bash
cd fe/freeline-super
npm run build
```

결과:

- `next build` 성공
- 타입 검사 및 정적 페이지 생성까지 완료
- 다중 lockfile 경고만 있었고 빌드는 정상 완료

## 4. 수정 파일 목록

- `fe/freeline-user/src/features/app-data/context.tsx`
- `fe/freeline-super/src/app/events/[eventId]/page.tsx`

## 5. 수정된 전체 코드

### 5-1. `fe/freeline-user/src/features/app-data/context.tsx`

```tsx
import { createContext, useContext, useEffect, useState, type ReactNode } from 'react';
import {
  fetchBoothDetail,
  fetchBooths,
  fetchExpectedTime,
  type BoothDetail,
  type BoothSummary,
} from '@/features/api/booths';
import {
  cancelWaiting as cancelWaitingApi,
  createWaiting as createWaitingApi,
  exitWaiting as exitWaitingApi,
  fetchMyWaitings,
  postponeWaiting as postponeWaitingApi,
  type QueueStatus,
  type WaitingStatus,
} from '@/features/api/waitings';
import { scanQr as scanQrApi } from '@/features/api/qr';
import { useSession } from '@/features/session/context';
import { useTracking } from '@/features/tracking/tracking.context';
import { toUserErrorMessage } from '@/utils/error';
import type { AppDataState, DecoratedWaiting, WaitingHistoryItem } from './types';

type AppDataContextValue = AppDataState & {
  currentExperience: DecoratedWaiting | null;
  queueWaitings: DecoratedWaiting[];
  selectedBooth: BoothSummary | null;
  selectBooth: (boothId: number | null) => void;
  findWaitingByBoothId: (boothId: number) => DecoratedWaiting | null;
  refreshAll: () => Promise<void>;
  getBoothDetail: (boothId: number) => Promise<BoothDetail>;
  createWaiting: (boothId: number) => Promise<void>;
  cancelWaiting: (waiting: DecoratedWaiting) => Promise<void>;
  postponeWaiting: (waiting: DecoratedWaiting) => Promise<void>;
  exitWaiting: (waiting: DecoratedWaiting) => Promise<void>;
  scanQr: (qrCode: string) => Promise<void>;
};

const AppDataContext = createContext<AppDataContextValue | null>(null);

const initialState: AppDataState = {
  isLoading: true,
  isRefreshing: false,
  lastError: null,
  booths: [],
  boothDetails: {},
  waitings: [],
  queueStatus: 'FREE',
  history: [],
  selectedBoothId: null,
};

function historyEntry(waiting: DecoratedWaiting, status: WaitingStatus): WaitingHistoryItem {
  return {
    waitingId: waiting.waiting_id,
    boothName: waiting.booth_name,
    boothId: waiting.boothId,
    status,
    timestamp: new Date().toISOString(),
  };
}

export function AppDataProvider({ children }: { children: ReactNode }) {
  const { accessToken, eventId } = useSession();
  const { trackEvent } = useTracking();
  const [state, setState] = useState<AppDataState>(initialState);

  // Initial load is keyed only by auth/session changes; manual refresh uses the public action.
  useEffect(() => {
    if (!accessToken || !eventId) {
      setState(initialState);
      return;
    }

    async function run() {
      await refreshAll(true);
    }

    void run();
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [accessToken, eventId]);

  async function loadBooths(token: string, targetEventId: number) {
    const booths = await fetchBooths(targetEventId, token);
    return booths.sort((left, right) => {
      // [FIXED] boothmap API 고도화 이후 locationCode가 null일 수 있어 빈 문자열로 치환한 뒤 정렬한다.
      const leftLocationCode = left.locationCode ?? '';
      const rightLocationCode = right.locationCode ?? '';

      return leftLocationCode.localeCompare(rightLocationCode);
    });
  }

  async function decorateWaitings(
    token: string,
    booths: BoothSummary[],
    boothDetails: Record<number, BoothDetail>,
  ) {
    const waitingPayload = await fetchMyWaitings(token);

    const waitings = await Promise.all(
      waitingPayload.waitings.map(async (waiting) => {
        const matchedBooth =
          booths.find((booth) => booth.name === waiting.booth_name) ?? null;

        let estimatedMinutes: number | null = null;
        let boothDetail = matchedBooth ? boothDetails[matchedBooth.boothId] : undefined;

        if (matchedBooth) {
          try {
            const expected = await fetchExpectedTime(matchedBooth.boothId, token);
            estimatedMinutes = expected.estimated_minutes;
          } catch (error) {
            console.warn('예상 대기시간 조회 실패', error);
          }

          if (!boothDetail) {
            try {
              boothDetail = await fetchBoothDetail(matchedBooth.boothId, token);
            } catch (error) {
              console.warn('부스 상세 조회 실패', error);
            }
          }
        }

        const next: DecoratedWaiting = {
          ...waiting,
          boothId: matchedBooth?.boothId ?? null,
          locationCode: matchedBooth?.locationCode ?? null,
          estimatedMinutes,
          boothDetail,
        };

        return next;
      }),
    );

    return {
      queueStatus: waitingPayload.visitor_queue_status as QueueStatus,
      waitings,
    };
  }

  async function refreshAll(isInitial = false) {
    if (!accessToken || !eventId) {
      return;
    }

    setState((current) => ({
      ...current,
        isLoading: isInitial,
        isRefreshing: !isInitial,
        lastError: null,
      }));

    try {
      const booths = await loadBooths(accessToken, eventId);
      const decorated = await decorateWaitings(accessToken, booths, state.boothDetails);
      const selectedExists = booths.some((booth) => booth.boothId === state.selectedBoothId);

      setState((current) => ({
        ...current,
        booths,
        waitings: decorated.waitings,
        queueStatus: decorated.queueStatus,
        selectedBoothId: selectedExists
          ? current.selectedBoothId
          : booths[0]?.boothId ?? null,
        isLoading: false,
        isRefreshing: false,
        lastError: null,
      }));
    } catch (error) {
      const message = toUserErrorMessage(error, '앱 데이터를 불러오지 못했습니다.');
      console.warn('앱 데이터 새로고침 실패', error);
      setState((current) => ({
        ...current,
        isLoading: false,
        isRefreshing: false,
        lastError: message,
      }));
    }
  }

  async function syncBoothDetail(boothId: number) {
    if (!accessToken) {
      return null;
    }

    const detail = await fetchBoothDetail(boothId, accessToken);

    setState((current) => ({
      ...current,
      boothDetails: {
        ...current.boothDetails,
        [boothId]: detail,
      },
      waitings: current.waitings.map((waiting) =>
        waiting.boothId === boothId ? { ...waiting, boothDetail: detail } : waiting,
      ),
    }));

    return detail;
  }

  async function getBoothDetailById(boothId: number) {
    if (!accessToken) {
      throw new Error('로그인이 필요합니다.');
    }

    const cached = state.boothDetails[boothId];
    if (cached) {
      return cached;
    }

    const detail = await fetchBoothDetail(boothId, accessToken);

    trackEvent({
      action: 'BOOTH_VIEW',
      targetType: 'BOOTH',
      targetId: String(boothId),
      metadata: {
        booth_name: detail.name,
        location_code: detail.locationCode,
      },
    });

    setState((current) => ({
      ...current,
      boothDetails: {
        ...current.boothDetails,
        [boothId]: detail,
      },
      waitings: current.waitings.map((waiting) =>
        waiting.boothId === boothId ? { ...waiting, boothDetail: detail } : waiting,
      ),
    }));

    return detail;
  }

  async function createWaiting(boothId: number) {
    if (!accessToken) {
      throw new Error('로그인이 필요합니다.');
    }

    const existingWaiting = state.waitings.find((waiting) => waiting.boothId === boothId);

    if (existingWaiting) {
      throw new Error('이미 이 부스를 예약했어요. 예약 관리에서 상태를 확인해주세요.');
    }

    await createWaitingApi(accessToken, boothId);
    const booth = state.booths.find((item) => item.boothId === boothId) ?? null;
    trackEvent({
      action: 'WAITING_REGISTER',
      targetType: 'BOOTH',
      targetId: String(boothId),
      metadata: booth
        ? {
            booth_name: booth.name,
            location_code: booth.locationCode,
          }
        : undefined,
    });
    await refreshAll();
    await syncBoothDetail(boothId);
  }

  async function cancelWaiting(waiting: DecoratedWaiting) {
    if (!accessToken) {
      throw new Error('로그인이 필요합니다.');
    }

    await cancelWaitingApi(accessToken, waiting.waiting_id);
    trackEvent({
      action: 'WAITING_CANCEL',
      targetType: 'BOOTH',
      targetId: waiting.boothId ? String(waiting.boothId) : undefined,
      metadata: {
        waiting_id: waiting.waiting_id,
        booth_name: waiting.booth_name,
      },
    });
    setState((current) => ({
      ...current,
      history: [historyEntry(waiting, 'CANCELED'), ...current.history].slice(0, 30),
    }));
    await refreshAll();
    if (waiting.boothId) {
      await syncBoothDetail(waiting.boothId);
    }
  }

  async function postponeWaiting(waiting: DecoratedWaiting) {
    if (!accessToken) {
      throw new Error('로그인이 필요합니다.');
    }

    await postponeWaitingApi(accessToken, waiting.waiting_id);
    trackEvent({
      action: 'MAP_INTERACTION',
      targetType: 'BOOTH',
      targetId: waiting.boothId ? String(waiting.boothId) : undefined,
      metadata: {
        interaction: 'postpone_waiting',
        waiting_id: waiting.waiting_id,
        booth_name: waiting.booth_name,
      },
    });
    await refreshAll();
    if (waiting.boothId) {
      await syncBoothDetail(waiting.boothId);
    }
  }

  async function exitWaiting(waiting: DecoratedWaiting) {
    if (!accessToken) {
      throw new Error('로그인이 필요합니다.');
    }

    await exitWaitingApi(accessToken, waiting.waiting_id);
    trackEvent({
      action: 'WAITING_COMPLETE',
      targetType: 'BOOTH',
      targetId: waiting.boothId ? String(waiting.boothId) : undefined,
      metadata: {
        waiting_id: waiting.waiting_id,
        booth_name: waiting.booth_name,
      },
    });
    setState((current) => ({
      ...current,
      history: [historyEntry(waiting, 'EXITED'), ...current.history].slice(0, 30),
    }));
    await refreshAll();
    if (waiting.boothId) {
      await syncBoothDetail(waiting.boothId);
    }
  }

  async function scanQr(qrCode: string) {
    if (!accessToken) {
      throw new Error('로그인이 필요합니다.');
    }

    const result = await scanQrApi(accessToken, qrCode);
    trackEvent({
      action: 'MAP_INTERACTION',
      targetType: 'MAP',
      targetId: 'qr-scan',
      metadata: {
        qr_scan: true,
      },
    });
    await refreshAll();
    await syncBoothDetail(result.boothId);
  }

  const currentExperience =
    state.waitings.find((waiting) => waiting.status === 'ENTERED') ?? null;

  const queueWaitings = state.waitings.filter((waiting) => waiting.status !== 'ENTERED');

  const selectedBooth =
    state.booths.find((booth) => booth.boothId === state.selectedBoothId) ?? null;

  const value: AppDataContextValue = {
    ...state,
    currentExperience,
    queueWaitings,
    selectedBooth,
    selectBooth: (boothId: number | null) => {
      setState((current) => ({
        ...current,
        selectedBoothId: boothId,
      }));
    },
    findWaitingByBoothId: (boothId: number) =>
      state.waitings.find((waiting) => waiting.boothId === boothId) ?? null,
    refreshAll: async () => {
      await refreshAll();
    },
    getBoothDetail: getBoothDetailById,
    createWaiting,
    cancelWaiting,
    postponeWaiting,
    exitWaiting,
    scanQr,
  };

  return <AppDataContext.Provider value={value}>{children}</AppDataContext.Provider>;
}

export function useAppData() {
  const context = useContext(AppDataContext);

  if (!context) {
    throw new Error('useAppData must be used within AppDataProvider');
  }

  return context;
}
```

### 5-2. `fe/freeline-super/src/app/events/[eventId]/page.tsx`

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

        {/* [FIXED] 플로팅 모달을 overflow-hidden 지도 컨테이너 밖으로 이동해 clipping을 방지하고 화면 좌하단에 고정한다. */}
        {!isEditMode && selectedBoothInfo !== null && (
          <div className="pointer-events-none fixed bottom-8 left-8 z-[70] w-[min(24rem,calc(100vw-3rem))] md:left-[calc(16rem+2rem)]">
            <div className="pointer-events-auto rounded-[28px] border border-white/70 bg-white/92 p-6 shadow-[0_24px_60px_rgba(45,42,74,0.18)] backdrop-blur-md">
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
                  <X className="h-4 w-4" />
                  닫기
                </button>
              </div>
            </div>
          </div>
        )}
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
