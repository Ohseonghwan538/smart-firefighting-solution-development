# 통합 엔진 초기 설정 보완 항목

`gis.md`를 개발하기 전에 통합 `.js`에 추가·수정할 내용입니다. 근거는 `engine-api.md`, 폴더 구조와 명령은 `../DEVELOPMENT.md`를 따릅니다. 원본 `src/`는 확인하지 못했으므로 함수명은 번들 기준입니다.

- 원본은 `src/`입니다. `dist/`는 직접 편집하지 않습니다.
- 공통 동작은 `src/core/`, 엔진 차이는 `src/adapters/`에 둡니다.

## 0. 먼저 확보할 것

| 항목 | 이유 |
|---|---|
| `src/` 원본 접근 | 함수 위치와 번들·원본 차이 확인 |
| `package.json`, `rollup.config.mjs` | 빌드 재현, 모듈 추가 |
| `assets/`(스타일, EGIS 3D 엔진), `examples/` | 샌드박스·3D 실행 확인 |

## P0. 기능 개발 전 필수

| # | 작업 | 위치 | 대상 | 완료 기준 | 상태 |
|---|---|---|---|---|---|
| 1 | OpenLayers `addPoint` 투영 수정 | `src/adapters/` | `OpenLayersMapAdapter.prototype.addPoint` | 입력 좌표 위치에 점 표시 | 대기 |
| 2 | 좌표 순서 `[위도, 경도]` 전환 | `src/core/Map.js`, `MapUnifiedAPI.js` | `engine-api.md` 4-3의 메서드와 `getCenter` 형식. `View` center는 제외 | 4개 엔진에 같은 입력으로 같은 위치 | 대기 |
| 3 | 공통 도형 계약: `{ setPath, setStyle, remove, getNativeHandle }` | `src/adapters/` | 선·면·점. 3D 삭제는 `layer.removeAtKey(key)` | `endDispatch` 후 잔존 객체 0 | 대기 |
| 4 | OpenLayers `addLine` 추가, 3D 선·면 삭제 연결 | `src/adapters/` | OpenLayers, EGIS 3D | 등급 색 선 생성·삭제 | 대기 |
| 5 | 선·면 스타일 통일: `strokeColor`, `strokeWeight`, `strokeOpacity`, `strokeStyle`, `fillColor`, `fillOpacity` | `src/adapters/` | Kakao·Naver `addLine`에 옵션 전달, OL·3D `addPolygon`의 `strokeWidth` 정리, 3D는 `JSColor`·`type`·`dash` 변환 | 4개 엔진에서 등급 색 적용(확인 필요 회색 포함) | 대기 |
| 6 | 설정 객체와 배포 프로필 | `src/core/` | 새 설정 모듈 | 키·서버 주소가 코드에 없음 | 대기 |
| 7 | EGIS 3D `map.on('click')` 좌표 정규화 | `XDMap.on`/`EGIS3DMapAdapter` | EGIS 3D `click` | `[위도, 경도, 고도]` 클릭 좌표 수신 | **완료** (2026-12-01 사용자 확인) |

7번은 원본 `src/`에 반영되었습니다. 이전 번들(v2.0.0)에는 없으므로 다시 빌드해 사용합니다. `click` 외 이벤트는 EGIS 3D에서 지원하지 않습니다.

**확인 방법:** `npm run build` 후 프로젝트 루트에서 `python -m http.server 5500`을 실행하고 `examples/sandbox.html`에서 영향받는 엔진을 확인합니다. `test`·`lint` 스크립트는 없습니다. 공통 API가 바뀌면 `docs/integrated-api.md`를 함께 갱신합니다.

**호환성 주의:** 2번은 기존 호출을 깨뜨립니다. 버전을 3.0.0으로 올리고 `examples/`의 예제를 함께 수정하세요. `normalizeCoord`가 국내 좌표의 순서를 자동 보정하므로, 새 경계에서는 추정 없이 검증(`validateCoordinatePath`)을 사용합니다.

### 수정 예시

1번 (현재 입력 순서 기준, 사본에서 실행 확인):

```javascript
var coordinate = transform$1(
  [options.coordinates[0], options.coordinates[1]],
  "EPSG:4326",
  this._nativeView.getProjection()
);
```

원본 소스에서는 `transform$1` 대신 `ol/proj`의 `transform`일 것으로 보입니다.

2번 (`addPolygon`, 사본에서 OpenLayers 실행 확인):

```javascript
XDMap.prototype.addPolygon = function (options) {
  options.coordinates.forEach(function (ring) {
    validateCoordinatePath(ring, "addPolygon");
  });
  return this._adapter.addPolygon(Object.assign({}, options, {
    coordinates: options.coordinates.map(toEngineCoordinatePath)
  }));
};
```

6번 설정 형태 `[신규]`:

```javascript
const config = {
  networkProfile: "closed",                 // "online" | "closed"
  keys: { egis: "", kakao: "", naver: "" }, // 배포 환경에서 주입
  egis2d: { providerName: "egis-internal", url: "", layerName: "" },
  egis3d: { engineBase: "", demUrl: "", tileUrl: "", defaultKey: "" },
  dataGatewayUrl: "/gateway"
};
```

내부 타일 서버 등록 `[기존 API, 실행 확인]`:

```javascript
XDworld.registerProvider("egis-internal", {
  type: "xdserver",
  url: "http://<내부서버>/XDServer?Layer={Layer}&Level={Level}&IDX={IDX}&IDY={IDY}&APIKey={APIKey}",
  options: { layerName: "<레이어명>" }
});
new XDworld.source.EGIS({ layer: "egis-internal" });
```

`DEVELOPMENT.md`는 키를 소스에 넣거나 커밋하지 않도록 정합니다. 브라우저에 주입한 키는 사용자에게 보입니다. 도메인 제한이나 서버 중계를 함께 적용하세요. 이미 코드에 노출된 키는 재발급을 검토하세요.

## P1. 해당 기능 개발 시점

| # | 작업 | 위치 | 비고 |
|---|---|---|---|
| 8 | EGIS 3D `fitBounds` | `src/adapters/` | `Module.getViewCamera().moveLonLatBoundary(min, max)` |
| 9 | Kakao·Naver 점선 | `src/adapters/` | `strokeStyle` 전달(`engine-api.md` 7-1) |
| 10 | OL·3D·Naver `addPolygonBuffer` 또는 `turfBuffer` + `addPolygon` 공통 함수 | `src/core/` | Corridor 표시 |
| 11 | `@turf/point-to-line-distance`, `@turf/boolean-point-in-polygon` 추가 | `package.json`, `src/utils/` | 유효 폭, 구멍 있는 폴리곤 |
| 12 | EPSG:5186 격자 변환 노출 | `src/utils/` | 250m 격자 |
| 13 | Naver·3D `WFSLayer` 동작 확인 | `src/layers/` | WFS를 쓰는 경우 |

## P2. 서비스 모듈 구현 순서

| 순서 | 모듈 | 위치 |
|---|---|---|
| 1 | `geoCodec` | `src/utils/geoCodec.js` |
| 2 | `FireMapEngine`(세션·이벤트) | `src/fire/` |
| 3 | `ElevationProvider` (3D는 `getServerAltitude`, 제한 시간·`null` 처리) | `src/fire/` |
| 4 | `ConstraintAnalyzer` | `src/fire/` |
| 5 | `CorridorCacheManager` | `src/fire/` |
| 6 | 정차 거점·호스 | `src/fire/` |
| 7 | `ElevationProfileWidget` | `src/ui/` |
| 8 | `TacticalScanner` (전개 스캔은 정밀 고도 확보 후) | `src/fire/` |

`src/fire/`를 만들 때 `DEVELOPMENT.md` 2절의 "추가 예정" 표시를 지웁니다.

높이·하중 조사 상태(`gis.md` 2.3)는 도로 데이터의 서버 파이프라인과 `ConstraintAnalyzer`에서 처리합니다. 통합 엔진에는 조사 상태 로직을 넣지 않습니다. `ConstraintAnalyzer`는 상태별 판정 예시(`LIMITED`, `CONFIRMED_NONE`, `UNKNOWN`, 불일치 데이터)를 샘플 JSON으로 확인합니다.
