# 4개 지도 엔진 통합 API

이 문서는 EGIS 3D, OpenLayers, Kakao, Naver 어댑터에 공통으로 제공되는 상호작용 API의 사용 계약을 설명합니다. 범위는 `src/core/MapUnifiedAPI.js`와 이를 공개하는 `src/core/Map.js`의 실제 구현을 기준으로 합니다. NGII 어댑터는 현재 지도 초기화 경로에서 비활성화되어 있어 이 문서의 대상이 아닙니다.

## 설계와 지원 범위

```text
XDworld.Map
    └── MapUnifiedAPI
          ├── 공통 입력 검증 및 세션 생명주기
          ├── 공통 좌표 계약 [위도, 경도]
          └── 엔진 Adapter
                ├── egis3d
                ├── openlayers
                ├── kakao
                └── naver
```

| API | EGIS 3D | OpenLayers | Kakao | Naver |
|---|:---:|:---:|:---:|:---:|
| `map.addMarker(...)` | O | O | O | O |
| `map.measureDistance(...)` | O | O | O | O |
| `map.measureArea(...)` | O | O | O | O |
| `map.addDomOverlay(...)` | O | O | O | O |
| `map.runComponentInteraction(...)` | O | O | O | O |
| `map.addPolyline(...)` | - | - | O | - |
| `map.addPolygonPath(...)` | - | - | O | - |

`addPolyline`과 `addPolygonPath`는 공개 `Map` 메서드와 공통 검증 래퍼를 갖지만 현재 어댑터 구현은 Kakao에만 있습니다. 나머지 엔진에서 호출하면 지원 오류가 발생하므로 네 엔진 공통 기능으로 취급하지 마세요. `getNativeHandle()`도 메서드는 공통으로 노출되지만 실제 반환 핸들은 어댑터별 지원 계약에 따릅니다.

## 지도 생성

```js
const map = new XDworld.Map({
  target: "map",
  provider: "openlayers" // "egis3d", "openlayers", "kakao", "naver"
});

map.whenReady().then(function () {
  // 공통 API 사용
});
```

Kakao, Naver, EGIS 3D 초기화는 비동기일 수 있으므로 엔진 준비 후 동작을 시작하려면 `whenReady()`를 사용합니다. OpenLayers에서는 준비된 지도를 반환하는 Promise입니다. 지도 인스턴스를 종료할 때 `map.destroy()`를 호출하면 통합 API가 소유한 활성 세션도 정리됩니다.

## 좌표, 단위 및 옵션 규칙

- 이 문서의 통합 마커·측정·DOM 오버레이 API 좌표는 EPSG:4326 `[위도, 경도]` 순서입니다. 고도가 허용되는 위치는 `[위도, 경도, 고도]`를 사용할 수 있습니다.
- 위도는 `-90..90`, 경도는 `-180..180` 범위의 유한한 숫자여야 합니다. 고도도 제공할 때는 유한한 숫자여야 합니다.
- 공통 API가 엔진에 전달할 때 필요한 좌표 순서를 변환합니다. 호출하는 쪽에서 임의로 `[경도, 위도]`로 바꾸지 마세요.
- 거리는 미터(m), 면적은 제곱미터(㎡)입니다.
- `addMarker`, `measureDistance`, `measureArea`는 지원하지 않는 옵션 키를 거부합니다. 잘못된 이벤트 유형, 좌표, 스타일 또는 콜백도 예외로 알립니다.
- `map.on(...)` 공개 이벤트에 `coordinate`가 있으면 모든 엔진에서 `[위도, 경도, 고도?]` 순서입니다. OpenLayers 표준 `View`와 GeoJSON 좌표는 `[경도, 위도]` 순서이므로 혼동하지 마세요. 필요하면 `map.on(type, listener, { logInteraction: false })`로 해당 리스너의 공통 클릭·완료 요약 로그를 끌 수 있습니다.
- EGIS 3D의 `map.on`은 `click`만 지원합니다. 이전 번들(v2.0.0)에는 반영되어 있지 않으므로 `src/`를 빌드한 번들을 사용하세요.

### 이 문서 밖의 도형 API (전환 예정)

`addLine`, `addPolygon`, `addPolygonBuffer`, `addPoint`, `addPoiMessage`, `addPoiMarker`는 현재 `[경도, 위도]`를 받으며 `[위도, 경도]`로 전환할 예정입니다. 엔진별 지원 범위가 서로 다르므로 [엔진 현황](./engine-api.md)의 2절과 4절을 확인하세요.

## 마커 세션: `map.addMarker`

지도 클릭으로 추가하는 모드가 기본값입니다.

```js
const markers = map.addMarker({
  eventType: "click",
  isInputEnabled: function () {
    return true; // 클릭으로 새 마커를 추가할 수 있는지 결정
  },
  onCreate: function (marker) {
    console.log("추가", marker.id, marker.coordinate);
  },
  onSelect: function (markerOrNull) {
    console.log("선택", markerOrNull);
  },
  onUpdate: function (marker) {},
  onRemove: function (marker) {}
});
```

기존 호출 형태도 지원합니다: `map.addMarker("click", options)` 또는 `map.addMarker("manual", options)`. 옵션 객체의 `eventType`을 생략하면 `"click"`을 사용합니다. `"manual"` 세션은 지도 클릭을 구독하지 않으며 `session.add(...)` 등으로만 마커를 조작합니다.

콜백의 마커 객체는 `{ id, name, coordinate }`이며, `coordinate`는 복사된 `[위도, 경도]` 배열입니다.

| 세션 메서드 | 동작 |
|---|---|
| `add([lat, lng])` | 마커를 추가하고 공개 마커 객체를 반환합니다. |
| `get(id)` | 해당 마커를 반환하거나 없으면 `null`을 반환합니다. |
| `getAll()` | 현재 지도 인스턴스의 마커를 배열로 반환합니다. |
| `update(id, [lat, lng])` | 위치를 바꾸고 마커를 반환합니다. ID가 없으면 `null`입니다. |
| `remove(id)` | 삭제 여부를 반환합니다. |
| `clear()` | 현재 지도 인스턴스의 마커를 모두 삭제하고 `onRemove`를 호출합니다. 세션은 계속 사용할 수 있습니다. |
| `destroy()` | 이 세션의 입력 리스너와 마커 표시를 제거합니다. 지도 인스턴스의 마커 데이터는 유지됩니다. |

생성된 마커는 바로 선택됩니다. 클릭 선택 시 `onSelect(marker)`, 선택 해제 시 `onSelect(null)`이 호출됩니다. 같은 지도 인스턴스 안의 세션은 마커 데이터를 공유하지만 다른 지도 인스턴스나 다른 엔진의 데이터와는 공유하지 않습니다. EGIS 3D는 카메라 입력 준비 상태에 따라 지도 클릭 입력이 지연될 수 있습니다.

## 거리 측정: `map.measureDistance`

```js
const distance = map.measureDistance({
  eventType: "click",
  onMeasure: function (result) {
    console.log(result.coordinate, result.segmentDistance, result.totalDistance);
  },
  onComplete: function (result) {
    console.log("총거리(m)", result.totalDistance);
  }
});
```

`map.measureDistance("click", options)` 형태도 지원합니다. 이벤트 유형은 `"click"`이어야 합니다. `onMeasure`는 좌클릭 입력마다, `onComplete`는 측정 완료 시 호출됩니다. 측정 결과 좌표가 포함될 경우 `[위도, 경도]`이며, `segmentDistance`는 직전 점부터의 거리, `totalDistance`는 누적 거리입니다.

| 세션 메서드 | 동작 |
|---|---|
| `clear()` | 현재 측정 결과를 지우고 입력을 유지합니다. |
| `getCoordinates()` | 현재 측정 좌표의 복사본을 반환합니다. |
| `destroy()` | 측정 입력과 엔진 자원을 해제합니다. |

Kakao, Naver, OpenLayers에서는 우클릭, EGIS 3D에서는 더블클릭으로 완료합니다. `measureArea`와 동시에 실행할 수 없습니다.

## 면적 측정: `map.measureArea`

```js
const area = map.measureArea({
  eventType: "click",
  style: {
    strokeColor: "#e53935",
    strokeWeight: 2,
    strokeOpacity: 1,
    fillColor: "#e53935",
    fillOpacity: 0.2
  },
  onMeasure: function (result) {
    console.log("현재 면적(㎡)", result.area);
  },
  onComplete: function (result) {
    console.log("완료 면적(㎡)", result.area);
  }
});
```

`map.measureArea("click", options)` 형태도 지원합니다. 좌클릭으로 정점을 입력하고, 세 개 이상의 정점이 있어야 완료할 수 있습니다. 결과는 `{ area, coordinate? }`이며 좌표는 선택 항목입니다. 완료 전 면적은 0일 수 있습니다. `style`은 `strokeColor`, `strokeWeight`, `strokeOpacity`, `fillColor`, `fillOpacity`를 받습니다. 색상은 문자열, 선 두께는 양수, 투명도는 `0..1`이어야 합니다.

| 세션 메서드 | 동작 |
|---|---|
| `clear()` | 입력 및 렌더링 결과를 지우고 세션을 유지합니다. |
| `getArea()` | 현재 세션의 면적을 제곱미터로 반환합니다. |
| `destroy()` | 입력과 엔진 자원을 해제합니다. |

완료 제스처는 거리 측정과 동일합니다. 지도 인스턴스당 활성 면적 측정 세션은 하나만 허용되며, 거리 측정과 동시에 실행할 수 없습니다.

## DOM 오버레이: `map.addDomOverlay`

```js
const element = document.createElement("div");
element.textContent = "위치";

const overlay = map.addDomOverlay({
  position: [37.5665, 126.978],
  element: element,
  anchor: [0.5, 1],
  zIndex: 10
});

overlay.setPosition([37.57, 126.98]);
overlay.remove();
```

`position`은 `[위도, 경도]` 또는 `[위도, 경도, 고도]`, `element`는 HTML 요소여야 합니다. 선택적 `anchor`는 각 축이 `0..1` 범위인 `[x, y]`, `zIndex`는 유한한 숫자입니다. 반환 핸들은 `setPosition(position)`과 `remove()`를 제공합니다. 제거 후 `setPosition`을 호출해도 아무 동작을 하지 않습니다.

## 컴포넌트 조작 로그 묶기

`runComponentInteraction(label, callback)`은 여러 컴포넌트 변경을 하나의 공통 로그 항목으로 묶고 callback의 반환값을 그대로 돌려줍니다.

```js
map.runComponentInteraction("초기 오브젝트 생성", function () {
  // 공통 API를 통한 컴포넌트 조작
});
```

## 공통으로 간주하면 안 되는 메서드

- `addPolyline`과 `addPolygonPath`: 현재 Kakao 어댑터에서만 구현됩니다. 다른 세 엔진에서는 호출 시 명시적인 지원 오류가 발생합니다.
- `getNativeHandle`: 공개 메서드지만 반환 가능 여부와 핸들 내용은 엔진별 계약입니다. 엔진 간에 핸들을 교환하거나 동일하다고 가정하지 마세요.
- 카메라, 줌, 네이티브 지도 객체, 타일 제공자 설정: API 이름이 같더라도 엔진별 제한이나 단위가 있을 수 있으므로 `src/core/Map.js`와 해당 어댑터의 구현을 확인하세요.

## 구현 참고

- 엔진별 지원 현황과 원본 API: [`engine-api.md`](./engine-api.md)
- 공개 진입점과 provider 선택: [`src/core/Map.js`](../src/core/Map.js)
- 공통 세션, 검증, 좌표 변환: [`src/core/MapUnifiedAPI.js`](../src/core/MapUnifiedAPI.js)
- 엔진별 렌더링 및 이벤트 처리: [`src/adapters/`](../src/adapters/)
- 마커 상세 계약: [`docs/per-feature-API/api-marker.md`](./per-feature-API/api-marker.md)
- 거리 측정 상세 계약: [`docs/per-feature-API/api-measure-distance.md`](./per-feature-API/api-measure-distance.md)
- 면적 측정 상세 계약: [`docs/per-feature-API/api-measure-area.md`](./per-feature-API/api-measure-area.md)
