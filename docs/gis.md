# 통합 지도 엔진(`xdworld.js` v2.0.0) 기반 소방차량 제약 검증 및 경사도 분석 시스템 설계서

본 문서는 4개 지도 엔진(EGIS 3D, OpenLayers, Kakao, Naver)을 추상화한 기존 통합 엔진 `XDworld` 위에 **차량 제원 기반 제약 검증, DEM 기반 경로 경사도 분석, 고가사다리차 부서 위치 스캔, 진입 불가 시 정차 거점 및 호스 연장 거리 안내** 기능을 구현하기 위한 기술 설계 명세입니다.

**표시 규칙** (엔진 현황 근거: `engine-api.md`, 저장소 구조: `../DEVELOPMENT.md`)

| 표시 | 의미 |
| :--- | :--- |
| `[기존]` | 현재 엔진에 있어 그대로 사용 |
| `[보완]` | 엔진에 일부만 있거나 수정이 필요 |
| `[신규]` | 새로 구현 |
| `[미정]` | 결정이 필요 (5절에 모음) |

데이터 결측·신뢰도에 관한 안전 규칙(2.1, 2.2, 3.1, 3.3, 3.4), GeoJSON 좌표 예외, 높이·하중 조사 상태의 구분과 확인 근거(2.3), 정차 거점 안내 순서(3.4), 이를 구현하는 세부 규칙(2.1, 2.3, 3.1, 3.3, 3.4, 4.2)은 2026-12-01에 확정했습니다.

## 0. 공통 규약

### 0.1 좌표
*   `FireMapEngine`의 입력·출력·이벤트, 서비스 내부 객체, 통합 상호작용 API, `map.on` 이벤트 좌표는 **`[위도, 경도, 고도?]`** (EPSG:4326, 고도 m) 순서입니다. 타입명은 `LatLngAlt`입니다.
*   엔진 고유 순서(`[경도, 위도]`)로의 변환은 **통합 API/Adapter 경계**에서만 수행합니다.
*   **예외:** GeoJSON 파일, 서버 교환 데이터, Turf 연산, OpenLayers 표준 `View`(`XDworld.View`의 `center`)는 `[경도, 위도, 고도?]`를 유지합니다. GeoJSON 변환은 `src/utils/geoCodec.js` 한 곳에서만 합니다. `[신규]`
*   **전환 예정** `[보완]`: `addLine` 등 일부 도형 API는 현재 `[경도, 위도]`를 받아 두 순서가 공존합니다. 대상과 전환 목표는 `engine-api.md` 4-3을 따릅니다.

### 0.2 배포 프로필
`[신규]` 설정값 `networkProfile`로 사용 가능한 엔진과 서버 주소를 정합니다.

| 항목 | `online` | `closed` |
| :--- | :--- | :--- |
| 사용 엔진 | EGIS 3D, OpenLayers, Kakao, Naver | EGIS 3D, OpenLayers |
| 2D 타일 | 외부 서비스 | 내부망 타일 서버 (`XDworld.registerProvider`로 등록) |
| 3D 지형·타일 | 엔진 기본값 | 내부망 `demUrl`, `tileUrl`, `engineBase` |
| Kakao·Naver 요청 시 | 정상 로딩 | SDK를 요청하지 않고 `ERR_PROVIDER_UNAVAILABLE` 발행 후 OpenLayers로 대체 |
| 데이터 | 내부 게이트웨이 | 내부 게이트웨이 (외부 API 호출 금지) |

*   `closed` 프로필은 내부망 타일·DEM 서버와 EGIS 3D 엔진 파일(`XDWorldEM.js`, `XDWorldWorker.js`)이 준비되어야 동작합니다.
*   프로필은 자동 감지하지 않고 배포 설정으로 지정합니다.
*   허용 목록 방식의 폐쇄망도 `closed`로 운영합니다.

---

## 1. 시스템 아키텍처 및 모듈 구성

서비스 계층(`FireMapEngine`)은 기존 `XDworld.Map` 인스턴스를 감싸서 사용합니다. 지도 SDK를 직접 호출하지 않습니다.

```
관제 시스템 → FireMapEngine [신규] → XDworld.Map [기존] → MapUnifiedAPI [기존] → 엔진별 Adapter [기존/보완] → 지도 SDK
```

### 1.1 계층별 모듈 구조

| 계층 | 모듈명 | 상태 | 위치 | 주요 역할 |
| :--- | :--- | :--- | :--- | :--- |
| Adapter | `EGIS3DMapAdapter`, `OpenLayersMapAdapter`, `KakaoMapAdapter`, `NaverMapAdapter` | `[보완]` | `src/adapters/` | 좌표 순서·줌 변환, 벡터 렌더링, 도형 삭제 핸들 |
| Unified API | `XDworld.Map`, `MapUnifiedAPI` | `[보완]` | `src/core/` | 엔진 공통 호출과 좌표 변환 경계 |
| Core | `FireMapEngine` | `[신규]` | `src/fire/` | 출동 세션, 이벤트, 서비스 API |
| Core | `ConstraintAnalyzer` | `[신규]` | `src/fire/` | 차량 제원과 도로·시설물 속성 비교, 위험 등급 판정 |
| Core | `TacticalScanner` | `[신규]` | `src/fire/` | 사다리차 전개 후보 스캔, 정차 거점·호스 연장 거리 산출 |
| Spatial | `XDworld.gis`, `XDworld.default.utils.turfBuffer` | `[기존]` | `src/utils/` | 거리·길이·면적·포함 판정·버퍼 |
| Data | `ElevationProvider` | `[신규]` | `src/fire/` | 고도 공급원 교체(사전 병합 Z / 내부 API / EGIS 3D 서버 고도) |
| Data | `CorridorCacheManager` | `[신규]` | `src/fire/` | 경로 200m + 현장 500m 선제 로딩, 격자 LRU 캐시 |
| Data | `geoCodec` | `[신규]` | `src/utils/geoCodec.js` | `[위도, 경도]` ↔ GeoJSON `[경도, 위도]` 변환 |
| UI | `ElevationProfileWidget` | `[신규]` | `src/ui/` | 경량 SVG 종단면도 |

### 1.2 공간 연산 함수 대응

현재 번들에는 OpenLayers, proj4, Turf 버퍼가 이미 포함되어 있으므로 Turf 모듈 추가를 최소화합니다.

| 용도 | 사용 함수 | 상태 | 좌표 순서 |
| :--- | :--- | :--- | :--- |
| 두 점 거리, 호스 거리 | `XDworld.gis.getDistance` | `[기존]` | `[위도, 경도]` |
| 경로 누적 거리 | `XDworld.gis.getLength` | `[기존]` | `[위도, 경도]` |
| 폴리곤 포함 판정 (단일 외곽선) | `XDworld.gis.isPointInPolygon` | `[기존]` | `[위도, 경도]` |
| 경계 상자 | `XDworld.gis.getBounds` | `[기존]` | `[위도, 경도]` |
| 원형 버퍼 (현장 500m) | `XDworld.gis.createBuffer` | `[기존]` | `[위도, 경도]` |
| 선·면 버퍼 (경로 200m) | `XDworld.default.utils.turfBuffer` | `[기존]` | GeoJSON `[경도, 위도]` |
| 점–선 거리, 외벽 간 폭 | `@turf/point-to-line-distance` 추가 | `[신규]` | GeoJSON `[경도, 위도]` |
| 구멍·MultiPolygon 포함 판정 | `@turf/boolean-point-in-polygon` 추가 | `[신규]` | GeoJSON `[경도, 위도]` |

### 1.3 출동 경로 버퍼(Corridor) 선제 로딩 및 격자 차분 캐시 `[신규]`

출동 지령 시 화면 범위와 무관하게 **경로 좌우 200m + 현장 반경 500m**의 정밀 벡터(도로 링크, 건물 폴리곤, 소화전, 높이·하중 제한 시설물)를 먼저 적재합니다.

1.  **격자 인덱싱:** EPSG:5186 평면좌표 기준 $250\text{m} \times 250\text{m}$ 고정 격자에 `gridKey`를 부여합니다. (Z16 타일은 국내에서 한 변이 약 485m이므로 혼용하지 않습니다.)
2.  **출동 세션(`dispatchId`) 캐싱:** `Map<gridKey, GridVectorBundle>`에 보관하고, 상한(150MB 또는 400개 격자) 초과 시 LRU로 비활성 격자를 해제합니다.
3.  **차분 로딩:** 경로가 바뀌면 신규 버퍼의 `gridKey` 중 캐시에 없는 `diffKeys`만 게이트웨이에 요청하고 차분만 병합합니다.
4.  **세션 정리:** `endDispatch(dispatchId)`가 해당 세션의 캐시와 렌더링 객체를 해제합니다. 모든 엔진에서 도형 삭제 핸들이 있어야 합니다. `[보완]`

---

## 2. 데이터 모델 및 사전 연산 파이프라인

**DEM 고도 병합**과 **유효 폭 계산**은 업로드 파이프라인(서버/배치)에서 사전 처리합니다. 데이터 출처와 한계는 `data-sources.md`를 따릅니다.

### 2.1 업로드 시점 사전 연산 파이프라인 `[신규]`

0.  **좌표계 통일:** 원천 데이터(EPSG:5179, 5186 등)는 서버에서 EPSG:4326으로 변환합니다. 브라우저 엔진은 5179를 정의하지 않습니다.
1.  **도로 정점 고도 병합:** 중심선 정점에 DEM 고도를 추출해 저장하고, `elevationSource`와 `demResolutionM`을 함께 기록합니다.
    *   *예외 보정:* 교량·고가·터널·지하차도(`structureType`)는 구조물 양단 정점의 선형 보간 고도를 사용합니다.
2.  **유효 폭 사전 계산:** 링크 법선 방향 좌우 최인접 건물 외벽까지의 거리를 계산해 `effectiveWidthM`으로 저장합니다.
    *   평소에는 이 값으로 1차 필터링하고, 병목 지점 클릭 시에만 건물 폴리곤으로 실시간 계산합니다.
    *   담장·주차 차량·적치물은 반영되지 않으므로 화면에 `(건물 기준)`을 표시합니다.
3.  **정밀도 표시:** `demResolutionM > 10`이면 해당 링크의 경사도에 `estimated: true`를 부여합니다.
4.  **높이·하중 조사 상태 병합:** 2.3의 규칙으로 링크마다 `limitHeightStatus`, `limitWeightStatus`, `restrictionSurvey`를 기록합니다.
    *   공개 시설 목록에서 얻은 제한 값은 `LIMITED`로 병합합니다.
    *   목록에 없다는 이유만으로 `CONFIRMED_NONE`을 넣지 않고 `UNKNOWN`으로 둡니다.
    *   단위나 빈 값·0의 의미가 확인되지 않은 속성은 `UNKNOWN`으로 둡니다.

**EGIS 3D 서버 고도 (보조 공급원)** `[신규]`: `Module.getTerrain().getServerAltitude({level, positions}, callback)`를 사용합니다(`engine-api.md` 6절, 실행 미확인).

*   비동기 호출이므로 제한 시간을 두고, 실패하거나 `altitude`가 `null`이면 고도 결측으로 처리합니다.
*   `positions`는 `JSVector2D(경도, 위도)`이므로 `ElevationProvider` 안에서 순서를 바꿉니다.
*   DEM 해상도가 확인되기 전에는 결과를 `estimated: true`로 둡니다.

### 2.2 핵심 데이터 스키마

아래는 **브라우저 내부 객체** 형식입니다(`[위도, 경도, 고도]`). 서버가 GeoJSON을 보내면 `geoCodec`이 변환합니다.

#### `VehicleSpec`

```json
{
  "vehicleId": "LADDER_53M",
  "name": "53m 고가사다리차",
  "widthM": 2.5,
  "heightM": 3.85,
  "lengthM": 12.1,
  "weightTon": 28.5,
  "maxSlopePct": 12.0,
  "outriggerWidthM": 6.0,
  "maxDeploySlopePct": 5.0,
  "safetyMarginWidthM": 0.6,
  "safetyMarginHeightM": 0.3,
  "minClearanceWidthM": 0.2,
  "minClearanceHeightM": 0.1
}
```

*   제원 값은 예시입니다. 실제 보유 차량의 제작사 제원으로 교체해야 합니다.

#### `RoadLink`

```json
{
  "linkId": "LINK_11010_0492",
  "path": [
    [37.5665, 126.9780, 34.2],
    [37.5668, 126.9784, 38.9]
  ],
  "roadWidthAttrM": 6.0,
  "effectiveWidthM": 4.2,
  "limitHeightStatus": "LIMITED",
  "limitWeightStatus": "LIMITED",
  "limitWeightTon": 30.0,
  "restrictionSurvey": {
    "method": "FIELD_SURVEY",
    "source": "예시: 관할 소방서 조사표",
    "date": "2026-11-20",
    "items": ["HEIGHT", "WEIGHT"]
  },
  "longitudinalSlopePct": 9.7,
  "elevationSource": "SAMPLE",
  "demResolutionM": 5,
  "structureType": "NORMAL",
  "clearanceHazards": [
    {
      "hazardId": "HZ_01",
      "type": "OVERPASS",
      "limitHeightM": 4.0,
      "distanceFromStartM": 28.5,
      "coord": [37.5666, 126.9782, 36.1]
    }
  ]
}
```

*   `longitudinalSlopePct`는 링크 내 구간 경사도의 최댓값입니다(예: 수평 약 48.5m, 고도차 4.7m → 9.7%).
*   조사 정보는 형식을 보여 주는 예시 값입니다. 이 링크를 `LADDER_53M`으로 판정하면 `CAUTION`(높이, 경사도)이고, `restrictionSurvey`가 `null`이면 `UNKNOWN`입니다.

#### `Hydrant`

```json
{ "hydrantId": "H-001", "coord": [37.5667, 126.9781], "status": "UNKNOWN", "dataDate": "2024-02-07" }
```

*   `status`: `NORMAL` | `FAULT` | `UNKNOWN`. 전국 표준데이터에는 상태 항목이 없어 기본값이 `UNKNOWN`입니다.

### 2.3 높이·하중 제한 조사 상태 `[신규]`

"제한 없음을 확인한 구간"과 "정보가 없는 구간"을 항목별로 구분합니다.

| 필드 | 값 | 의미 |
| :--- | :--- | :--- |
| `limitHeightStatus`, `limitWeightStatus` | `LIMITED` | 제한이 있음. 높이는 `clearanceHazards[].limitHeightM`(여러 개면 최솟값), 하중은 `limitWeightTon` |
| | `CONFIRMED_NONE` | 제한이 없음을 확인함. 값 없음 |
| | `UNKNOWN` | 정보 없음 (기본값) |
| `restrictionSurvey` | 객체 또는 `null` | `method`, `source`(출처), `date`(조사·확인일), `items`(확인한 항목: `HEIGHT`, `WEIGHT`) |

**확인 근거:** "제한 없음 확인"은 **현장 조사 또는 관할 기관이 확인한 자료**만 인정합니다. 공개 시설 목록에 없다는 것은 근거가 아닙니다.

**항목별 확인 완료 조건:** 아래를 모두 만족해야 그 항목을 확인 완료로 봅니다.

1.  상태가 `CONFIRMED_NONE`이고 제한 값이 없거나, `LIMITED`이고 제한 값이 있음
2.  `restrictionSurvey.method`가 `FIELD_SURVEY`(현장 조사) 또는 `AGENCY_CONFIRMED`(관할 기관 확인)
3.  `source`와 `date`가 있고 `items`에 그 항목이 포함됨

공개 목록에서 값만 얻은 `LIMITED` 항목은 같은 링크에 다른 제한이 없는지 알 수 없으므로, 진입 불가 비교에는 쓰되 확인 완료로 보지 않습니다.

**불일치 처리**

| 데이터 상태 | 처리 |
| :--- | :--- |
| 상태 필드가 없거나 정해진 값이 아님 | `UNKNOWN`으로 처리 |
| `LIMITED`인데 값이 없음 | 확인 필요 |
| `CONFIRMED_NONE` 또는 `UNKNOWN`인데 값이 있음 | 값은 제약 비교에 사용하고 항목은 확인 필요 |

---

## 3. 핵심 기능 상세 설계

### 3.1 차량 제원 기반 제약 구간 필터링 및 차등 렌더링 `[신규]`

선택된 차량 제원(`VehicleSpec`)과 도로 링크의 사전 연산 속성을 비교해 구간별 등급을 판정합니다.

| 판정 등급 | 색상 코드 | 판정 조건 |
| :--- | :--- | :--- |
| **진입 불가 (BLOCKED)** | `#D92D20` (적색) | 하나라도 충족: `effectiveWidthM < widthM + minClearanceWidthM` OR `limitHeightM < heightM + minClearanceHeightM` OR `limitWeightTon < weightTon` OR `longitudinalSlopePct > vehicle.maxSlopePct` |
| **확인 필요 (UNKNOWN)** | `#98A2B3` (회색) | `BLOCKED`가 아니고 하나라도 해당: 폭·경사도의 값이 없거나 추정치, 높이·하중 중 확인 완료(2.3)가 아닌 항목이 있음 |
| **주의 진입 (CAUTION)** | `#F79009` (주황) | 위 두 등급이 아니고 하나라도 충족: `effectiveWidthM < widthM + safetyMarginWidthM` OR `limitHeightM < heightM + safetyMarginHeightM` OR `longitudinalSlopePct > vehicle.maxSlopePct * 0.8` |
| **정상 진입 (PASSABLE)** | `#12B76A` (녹색) | 모든 값이 확인되었고 모든 제약 조건 통과 |

**판정 우선순위:** BLOCKED > UNKNOWN > CAUTION > PASSABLE. 값이 없거나 추정치인 구간은 `PASSABLE`로 판정하지 않습니다.

*   높이·하중 비교는 값이 있는 항목에만 적용합니다. 확인 완료인 `CONFIRMED_NONE` 항목은 비교 없이 통과합니다.
*   판정 결과에는 등급과 함께 주의 조건에 걸린 항목(`cautionItems`)과 확인할 항목(`unknownItems`)을 담습니다. `UNKNOWN` 구간에 주의 조건이 있으면 둘 다 표시합니다.

**기상 모드** `[미정]`: `weatherMode`(`RAIN`/`ICE`)의 보정 계수가 정해지지 않았습니다. 확정 전에는 `NORMAL`만 허용합니다.

**엔진별 렌더링 정책:**

| 요소 | EGIS 3D | OpenLayers | Kakao | Naver |
| :--- | :--- | :--- | :--- | :--- |
| 등급별 선 | `addLine` `[보완: 삭제 핸들, layer.removeAtKey]` | `[신규: addLine]` | `addLine` `[보완: 색·두께·점선]` | `addLine` `[보완: 색·두께·점선]` |
| 높이 제한 | 3D 경고 게이트 `[신규]` | 아이콘 + 수치 배지 (`addDomOverlay` `[기존]`) | 좌동 | 좌동 |
| 급경사 | 지형 밀착 선 (`addLine`의 지형 고도 보정 `[기존]`), 리본 형태는 `[신규]` | 등급 색 선 `[신규]` | 등급 색 선 `[보완]` | 등급 색 선 `[보완]` |
| Z축 위험 보완 | 종단면도 | 종단면도 | 종단면도 | 종단면도 |

---

### 3.2 DEM 기반 경사도 분석 및 종단면도 위젯 `[신규]`

도로 노드의 사전 병합된 Z값을 이용해 인접 정점 $P_i(x_i, y_i, z_i)$와 $P_{i+1}(x_{i+1}, y_{i+1}, z_{i+1})$ 사이의 수평 거리($\Delta d$) 대비 고도 변화($\Delta z$)로 구간 경사도를 산출합니다.

$$\text{Slope}(\%) = \frac{|z_{i+1} - z_i|}{\Delta d} \times 100$$

**경량 SVG 종단면도 위젯(`ElevationProfileWidget`) 설계:**
*   **렌더러 선정 (SVG 우선):** 경로 종단면도는 출동 경로당 수백 개 수준의 정점과 소수의 장애물 마커로 구성되며, 호버·클릭 상호작용과 다양한 관제 모니터 해상도 대응이 중요합니다. 데이터 밀도가 수천 개 미만이고 개별 요소 상호작용과 선명한 스케일링이 필요한 차트에는 Canvas보다 SVG가 유리합니다. (단, 경로 정점이 2,000개를 초과할 경우 Douglas-Peucker 알고리즘으로 자동 단순화 후 렌더링합니다.)
*   **시각화 요소:**
    1.  **X축:** 출동 출발지 기준 누적 거리(m) / **Y축:** 해발 고도(m)
    2.  **지형 프로파일 면적(`<path>`):** 경사도 등급에 따라 구간별 선 색상을 녹색/주황/적색으로 분할 채색
    3.  **천장선(Clearance Ceiling):** 육교·고가도로·전선 위치에 `노면 고도(z) + 제한 높이(limitHeightM)` 좌표로 수평 바(Bar) 렌더링
    4.  **차량 높이 기준선:** 노면 고도 프로파일 위로 `차량 전고(heightM) + 안전 여유치`만큼 평행 이동한 점선 오버레이. 천장선이 차량 높이 기준선 아래로 침범하는 구간을 적색 해칭으로 즉시 강조
*   **지도–차트 연동:** 종단면도의 특정 거리 지점을 클릭하거나 호버하면 `FireMapEngine`이 `profile:hover`(마커 강조) 또는 `profile:click`(지도 중심 이동 + 마커 강조)을 발행합니다. 지도 이동은 `map.setCenter`, 마커는 `addDomOverlay`를 사용합니다. 경로 전체 보기는 `fitBounds`를 사용하며, EGIS 3D는 `Module.getViewCamera().moveLonLatBoundary`로 보완합니다. `[보완]`

---

### 3.3 고가사다리차 '전개 후보 구역(부서 위치)' 자동 스캔 `[신규]`

화재 지점 반경 500m 내 선제 로딩된 도로 링크·건물 폴리곤·DEM 고도 데이터를 결합해 사다리차 아웃트리거 전개가 가능한 구간을 자동 추출합니다.

1.  **1차 후보 추출:** 현장 반경 150m(기본값, 조정 가능) 이내 도로 링크 중 `effectiveWidthM >= vehicle.outriggerWidthM` (예: 6.0m 이상)이고, 차량 진입 경로가 `BLOCKED`로 단절되지 않은 링크를 필터링합니다.
2.  **평탄도(경사도) 검증:** 후보 링크를 10m 단위 세그먼트로 분할하고, 각 세그먼트의 종방향 경사도가 `vehicle.maxDeploySlopePct`(예: 5.0%) 미만인지 검사합니다.
3.  **최소 전개 길이 확인:** 연속으로 조건을 만족하는 세그먼트의 합산 길이가 차량 전장(`lengthM`) + 작업 여유(3m) 이상인 구간만 최종 선정합니다.
4.  **신뢰도 구분:** 경사도가 `estimated`이거나 실측 확인이 없는 구간은 `CANDIDATE`(점선 외곽), 현장 조사로 확인된 구간만 `VERIFIED`로 표시합니다. 해당 링크나 접근 구간이 `UNKNOWN`이면 `CANDIDATE`로만 표시하고 확인할 항목을 함께 보여줍니다. 90m 격자 DEM으로는 10m 세그먼트의 5% 기준을 판정할 수 없습니다.
5.  **시각화 및 우선순위 표출:** 조건을 충족하는 구간을 도로 폭만큼의 녹색 반투명 폴리곤(`#12B76A`, `fillOpacity` 0.35, `addPolygon` `[보완: 삭제 핸들]`)으로 표출하고, 화재 지점과의 직선 거리(`XDworld.gis.getDistance`)가 가장 가까운 순으로 1~3순위 배지를 부여합니다.

---

### 3.4 진입 불가 시 '정차 거점 및 호스 연장 거리' 자동 안내 `[신규]`

출동 경로상에 `BLOCKED` 구간이 감지되어 화재 현장 직전 진입이 불가능할 때 자동으로 발동하는 폴백(Fallback) 분석 로직입니다.

1.  **정차 거점 후보 탐색:**
    *   **도달 가능 범위:** 출동 경로를 출발지부터 순방향으로 탐색해 `BLOCKED` 링크를 지나지 않고 갈 수 있는 도로로 한정합니다.
    *   **후보:** 화재 지점 반경 200m(기본값) 안에 있는 도달 가능한 링크 위의 지점입니다.
    *   **안내 순서:** 정상(`PASSABLE`) → 주의(`CAUTION`) → 확인 필요(`UNKNOWN`). 같은 등급에서는 화재 지점에 가까운 순입니다. 첫 번째를 **1차 정차 거점($P_{\text{stop}}$)**, 다음 최대 2곳을 대체 후보로 제시합니다.
    *   **표시:** 후보마다 등급, `cautionItems`, `unknownItems`를 보여주고 `UNKNOWN` 후보에는 "확인 필요"를 병기합니다.
    *   **접근 구간:** 안내 순서는 후보 링크의 등급으로 정하되, 출동 경로에서 후보까지 지나는 구간의 가장 낮은 등급(`approachGrade`)을 함께 표시합니다. 표시 색은 두 등급 중 낮은 쪽을 사용해, 확인 필요 구간을 지나는 후보가 녹색으로 보이지 않게 합니다.
    *   **범위에 후보가 없을 때:** 최초 `BLOCKED` 직전의 도달 가능한 지점을 등급과 함께 제시합니다. 그런 지점도 없으면 "후보 없음"을 알립니다.
2.  **소방호스 연장 거리 및 소요 본수 계산:**
    *   정차 거점($P_{\text{stop}}$)에서 화재 지점($P_{\text{fire}}$)까지 도로 중심선(진입 불가 골목 포함)을 따라 이동하는 도보 경로 거리를 산출합니다. 도보 경로 탐색에는 도로 연결 그래프(`fromNodeId`, `toNodeId`)가 필요하며 게이트웨이가 제공합니다. `[미정]` (중심선이 끊긴 경우 `XDworld.gis.getDistance` 직선 거리에 우회 보정 계수 1.25를 적용해 추정치 명시)
    *   산출된 거리($D_{\text{hose}}$)를 소방호스 표준 1본 길이(15m)로 나누어 필요 호스 본수($\lceil D_{\text{hose}} / 15 \rceil$)를 함께 계산합니다.
3.  **최인접 소방용수(소화전) 매칭:**
    *   500m 버퍼의 소화전 중 `status !== 'FAULT'`인 것을 대상으로 `NORMAL`을 우선하고, `UNKNOWN`은 `(상태 미확인)`을 병기합니다. 정차 거점($P_{\text{stop}}$)과의 거리를 `XDworld.gis.getDistance`로 계산해 최단 거리 소화전과 급수 연장 거리를 연결선(파란색 점선)으로 시각화합니다.

---

## 4. 서비스 API 명세

### 4.1 생성 방식

`[기존]` 지도는 현재 엔진 방식으로 만들고, `[신규]` `FireMapEngine`이 이를 감쌉니다.

```javascript
const map = new XDworld.Map({
  target: "map",            // EGIS 3D는 "map3d" 컨테이너 예시
  provider: "openlayers",   // "openlayers" | "kakao" | "naver" | "egis3d"
  view: new XDworld.View({ center: [126.9780, 37.5665], zoom: 13 }) // OpenLayers 표준 View: [경도, 위도]
});
await map.whenReady?.();
const engine = new FireMapEngine(map, { networkProfile: "online", dataGatewayUrl: "/gateway" });
```

### 4.2 메소드 시그니처 `[신규]`

```typescript
type LatLngAlt = [lat: number, lng: number, alt?: number];

type RoadGrade = 'PASSABLE' | 'CAUTION' | 'UNKNOWN' | 'BLOCKED';
type CheckItem = 'WIDTH' | 'HEIGHT' | 'WEIGHT' | 'SLOPE';

interface LinkJudgement {
  linkId: string;
  grade: RoadGrade;
  cautionItems: CheckItem[];
  unknownItems: CheckItem[];
}

interface FireMapEngine {
  startDispatch(params: {
    dispatchId: string;
    route: LatLngAlt[];
    incidentCoord: LatLngAlt;
    vehicle: VehicleSpec;
  }): Promise<DispatchInitResult>;

  updateDispatchRoute(dispatchId: string, newRoute: LatLngAlt[]): Promise<ConstraintAnalysisResult>;

  analyzeRouteConstraints(
    vehicle: VehicleSpec,
    options?: { weatherMode?: 'NORMAL' }
  ): ConstraintAnalysisResult;

  mountElevationProfile(
    containerElement: HTMLElement,
    options?: { heightPx?: number; syncWithMap?: boolean }
  ): ElevationProfileController;

  scanLadderDeployZones(options?: {
    searchRadiusM?: number; // 기본 150
    minWidthM?: number;     // 기본 vehicle.outriggerWidthM
    maxSlopePct?: number;   // 기본 vehicle.maxDeploySlopePct
  }): DeployZoneResult[];

  calculateStagingAndHose(blockedLinkId?: string): StagingGuideResult;

  measureExactEffectiveWidth(
    clickCoord: LatLngAlt
  ): { widthM: number; nearestWallCoords: [LatLngAlt, LatLngAlt] };

  endDispatch(dispatchId: string): void;

  on(eventName: string, callback: (payload: unknown) => void): void;
}
```

*   `[미정]` `DispatchInitResult`, `ConstraintAnalysisResult`, `ElevationProfileController`, `DeployZoneResult`, `StagingGuideResult`의 필드와 게이트웨이 API 규격은 구현 전에 정의합니다.

### 4.3 이벤트 및 예외 처리

*   **이벤트 발행:** `XDworld.default.utils.EventEmitter` `[기존]`를 사용합니다.
    *   `constraint:blocked`: 경로에 진입 불가 구간 발견 (`calculateStagingAndHose` 호출 가능)
    *   `profile:hover` / `profile:click`: 종단면도 지점 선택 (좌표 `LatLngAlt`와 제약 정보)
    *   `cache:diffLoaded`: 신규 로딩 격자 수와 캐시 적중률
*   **지도 클릭:** `map.on('click')`은 네 엔진 모두에서 `[위도, 경도, 고도?]` 순서의 `coordinate`를 전달합니다. `XDMap.on`은 EGIS 3D 클릭도 지원하며 엔진별 원본 좌표를 공통 순서로 변환합니다. `[기존]` EGIS 3D는 `click`만 지원합니다. 이전 번들(v2.0.0)에는 반영되어 있지 않으므로 `src/`를 빌드한 번들을 사용합니다.
*   **예외 처리:**
    *   `ERR_Z_VALUE_MISSING`: 인접 유효 정점으로 보간해 종단면도를 유지하고 회색 점선(`고도 추정 구간`)으로 표시합니다. 판정은 UNKNOWN 규칙을 따릅니다.
    *   `ERR_BUILDING_POLY_EMPTY`: `roadWidthAttrM`을 대체 사용하고 `(속성 기준)`을 표시합니다.
    *   `ERR_PROVIDER_UNAVAILABLE`: 현재 배포 프로필에서 쓸 수 없는 엔진이 요청된 경우입니다.

---

## 5. 미정 사항

| 항목 | 관련 절 |
| :--- | :--- |
| `weatherMode`(`RAIN`/`ICE`) 보정 계수 | 3.1 |
| 조사 정보의 유효 기간(오래된 조사를 확인 필요로 되돌릴지) | 2.3 |
| 높이와 하중의 조사일·출처가 서로 다를 때의 기록 방식 | 2.3 |
| 속성 도로폭으로 대체한 값(`(속성 기준)`)을 추정치로 볼지 | 3.1, 4.3 |
| 도로 연결 그래프(`fromNodeId`, `toNodeId`) 규격. 도달 가능 범위와 도보 경로에 필요 | 3.4 |
| 서비스 API 반환 타입 5개의 필드와 게이트웨이 API 규격 | 4.2 |
