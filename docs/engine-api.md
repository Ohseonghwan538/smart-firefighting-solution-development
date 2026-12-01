# XDworld 통합 엔진 현황 (v2.0.0)

대상: 빌드 결과물 `xdworld.js`(2.7MB, Rollup 번들). 확인 방법을 `[실행]`(headless 브라우저, OpenLayers만)과 `[코드]`(정적 확인)로 구분합니다. Kakao·Naver·EGIS 3D는 SDK·엔진 파일이 필요해 실행하지 않았습니다.

2026-11-30에 엔진 원본 API를 대조해 추가한 내용은 아래 표시로 구분합니다. 래퍼(`xdworld.js`) 동작을 다시 확인한 것은 아닙니다.

| 표시 | 근거 |
|---|---|
| `[문서]` | 공식 API 문서 |
| `[MCP]` | EGIS `xdworld-template` 샘플 (응답에 엔진 버전 정보 없음) |
| `[보조]` | 데브톡 답변, Ncloud 가이드 (지식 파일 미등록 출처) |
| `[추론]` | 확인한 내용에서 판단, 실행 미확인 |
| `[사용자 확인]` | 원본 `src/` 구현을 사용자가 실제 지도에서 확인 (2026-12-01) |

버전: OpenLayers `^10.10.0`(`package.json`, 문서는 latest v10.11.0 확인, 설치 버전은 lock 파일 확인 필요) / Kakao Web JS, Naver JS v3 최신 문서 / EGIS 미확인

## 1. 구성

- 진입점: `XDworld.Map` → `MapUnifiedAPI` → `{OpenLayers|Kakao|Naver|EGIS3D}MapAdapter`
- `provider`: `openlayers`(기본), `kakao`, `naver`, `egis3d`. `ngii`는 주석 처리됨
- 번들 포함: OpenLayers, proj4(4326·3857·5186 확인, 5179 정의 없음), Turf 버퍼
- 네임스페이스: `XDworld.gis`, `XDworld.default.utils.{CoordUtil, EventEmitter, GISUtil, FileUpload, turfBuffer}` `[실행]`
- `XDworld.utils`, `XDworld.getDistance`는 없음 `[실행]`
- 원본 소스 아님: 원본은 저장소의 `src/`이며 `npm run build`가 번들과 소스맵을 생성합니다(`../DEVELOPMENT.md`). 확인에 사용한 번들에는 소스맵이 함께 제공되지 않았습니다.

## 2. 엔진별 지원 현황

○ 지원 / △ 제한 / × 미지원

| 기능 | OpenLayers | Kakao | Naver | EGIS 3D | 비고 |
|---|---|---|---|---|---|
| `addLine` | × `[실행]` | △ | △ | △ | Kakao·Naver는 색·두께 고정, 3D는 반환 핸들 없음(삭제 불가). 원본 API로 개선 가능(7-1, 7-2) |
| `addPolyline` | × `[실행]` | ○ | × | × | |
| `addPolygonPath` | × `[실행]` | ○ | × | × | |
| `addPolygon` | △ | ○ | ○ | △ | OL은 Feature 반환, 3D는 `remove` 없음(`removeAtKey`로 구현 가능, 7-2) |
| `addPolygonBuffer` | × `[실행]` | ○ | × | × | |
| `addPoint` | △ 위치 오류 `[실행]` | ○ | ○ | ○ | 3절 1번. 옵션은 `id`, `coordinates`만 |
| `addPoiMessage` | × | ○ | ○ | × | |
| `addPoiMarker` | × `[실행]` | ○ | × | × | |
| `addMarker` | ○ | ○ | ○ | ○ | 마커 CRUD 세션 |
| `addDomOverlay` | ○ | ○ | ○ | ○ | |
| `measureDistance` / `measureArea` | ○ | ○ | ○ | ○ | 3D 면적 완료는 더블클릭 |
| `map.on` | ○ | ○ | ○ | ○ | EGIS 3D는 `click`만 지원 `[사용자 확인]`. 좌표가 있는 공개 이벤트는 `[위도, 경도, 고도?]` 순서. 이전 번들 v2.0.0에서는 3D 구독이 오류 |
| `getCenter` 반환 | `{lat,lng}` | `{lat,lng}` | `[경도,위도]` | `[경도,위도]` | 형식 불일치 |
| `setZoom` / `getZoom` | ○ | ○ | ○ | × | 3D는 카메라 고도 사용. Kakao 원본은 `setLevel`/`getLevel`이므로 변환 확인 필요 |
| `fitBounds` | ○ | ○ | ○ | × | 3D View에 `fit` 없음. 엔진 API로 구현 가능(7-2) |
| `WMSLayer` | ○ | ○ | ○ | ○ | 어댑터 존재 기준 |
| `WFSLayer` | ○ | ○ | × 추정 | × 추정 | Kakao 외에는 OL 어댑터 사용 |
| 3D 건물 레이어 | × | × | × | ○ | `addEGISBuildingLayer` |

OpenLayers 외 열은 별도 표시가 없으면 `[코드]` 기준입니다. 지원 표시는 현재 래퍼 기준이며, 원본 API 지원 여부는 7절에 있습니다.

## 3. 확인된 문제

1. **OpenLayers `addPoint` 위치 오류** `[실행]`: `[126.978, 37.5665]`를 넣으면 좌표가 `[14135126, 4518366]`(EPSG:3857)로 저장되는데 기본 View는 EPSG:4326입니다. `fromLonLat`을 View 투영 변환으로 바꾼 사본에서 정상 좌표를 확인했습니다.
   - `[문서]` `fromLonLat(coordinate, projection?)`의 기본값은 EPSG:3857이므로 `view.getProjection()`을 전달합니다. `ol/View` 자체 기본값도 EPSG:3857이므로 4326은 래퍼 설정으로 보입니다 `[추론]`.
2. **좌표 순서 혼재** (4절)
3. **타일 `url` 옵션 무시** `[실행]`: `new XDworld.source.EGIS({layer, url})`의 `url`은 적용되지 않습니다. `XDworld.registerProvider`로 등록해야 적용됩니다.
4. **Kakao·Naver `addLine`이 스타일 옵션 무시** `[코드]`: `strokeColor`, `strokeWeight`를 넘겨도 Kakao는 `#db4040`·3, Naver는 `#5347AA`·4로 그립니다. Kakao `addPolyline`은 스타일을 받습니다.
   - `[문서]` 두 SDK 모두 색·두께·불투명도·점선을 지원합니다(7-1). 어댑터에서 옵션을 전달하면 해결됩니다 `[추론]`.
5. **키 하드코딩**: 번들에 타일·SDK용 키 값이 들어 있습니다. Kakao용 EGIS 타일 주소와 키는 함수 안에 고정되어 있습니다.

## 4. 좌표 순서

### 4-1. `[위도, 경도, 고도?]`

| 대상 | 확인 |
|---|---|
| `addMarker`, `measureDistance`/`measureArea` 결과, `addDomOverlay` | `../DEVELOPMENT.md` 3절, `[코드]` |
| `map.on` 이벤트 `coordinate` | OpenLayers `[실행]`(클릭), Kakao·Naver `[코드]`, EGIS 3D `click` `[사용자 확인]` |
| `addPolyline`, `addPolygonPath`, `fitBounds`, `gis.createBuffer` 결과 | `[코드]` |

### 4-2. `[경도, 위도]` 유지 (예외)

- OpenLayers 표준 `View`(뷰 `center`)와 OpenLayers 네이티브 좌표
- GeoJSON, `turfBuffer`

### 4-3. 현재 `[경도, 위도]`, 전환 예정

| 대상 | 전환 목표 |
|---|---|
| `addLine`, `addPolygon`, `addPolygonBuffer` | `[위도, 경도]` |
| `addPoint`, `addPoiMessage`, `addPoiMarker` | `[위도, 경도]` |
| `getCenter` (Naver, EGIS 3D는 배열 반환) | OpenLayers·Kakao와 같은 `{lat,lng}` |

- 4-1의 변환은 `src/core/MapUnifiedAPI.js`(`toEngineCoordinate`, `normalizeEventCoordinates`는 번들 기준 이름)에서 담당합니다.
- `gis.*` 입력과 일부 `setCenter`는 `normalizeCoord`가 값 범위로 순서를 추정합니다. 국내 좌표는 두 순서 모두 동작해 오류가 드러나지 않을 수 있습니다.

## 5. 외부 접속 의존성

| 대상 | 용도 | 폐쇄망 대책 |
|---|---|---|
| `dapi.kakao.com`, `oapi.map.naver.com` | 지도 SDK | 완전 차단망은 사용 제외, 허용 목록 방식은 5-1 |
| `egisdt.kr`, `www.egisdt.kr` | EGIS 타일 | 내부 타일 서버 등록 |
| `xdworld.vworld.kr` | 3D DEM·타일 기본값 | `demUrl`, `tileUrl` 지정 |
| `api.vworld.kr`, `tile.openstreetmap.org` | 선택 배경지도 | 사용 제외 |
| `assets/engine/XDWorldEM.js`, `XDWorldWorker.js` | 3D 엔진 파일(미제공) | 배포에 포함, `engineBase` 지정 (5-2) |

3D 옵션 `engineBase`, `workerPath`, `demUrl`, `demName`, `demServername`, `tileUrl`, `tileName`, `tileServername`, `defaultKey`, `timeout`은 `XDworld.Map` 옵션으로 전달됩니다 `[코드]`.

### 5-1. Kakao·Naver 접속 조건 `[보조]`

- Kakao: `*.kakao.com`, `*.daum.net`, `*.kakaocdn.net`, `*.daumcdn.net`에 상시 접속이 필요합니다. 내부 리소스 경로는 예고 없이 바뀔 수 있습니다.
- Kakao 내부망: 터널링 서비스가 선택지로 안내되며 사용 조건이 있습니다(조건 미확인).
- Naver: 호스트 도메인 기반으로 허용하는 폐쇄망은 Maps 호스트를 방화벽에 등록하도록 안내합니다(검색 발췌만 확인, 본문 열람 실패).
- 외부 접속이 완전히 차단된 환경에서의 사용 방법은 확인되지 않았습니다.

### 5-2. EGIS 3D 엔진 로딩·지형 `[MCP]`

샘플의 로딩 방식은 두 가지입니다.

- `window.Module = {locateFile, postRun}` 설정 → `XDWorldEM.js` 삽입 → `postRun`에서 `Module.initialize`
- `XDWorldEM.asm.js` → `XDWorldEM.html.mem` → `XDWorldEM.js`

```js
Module.initialize({
  container: document.getElementById('map'),
  terrain: {
    dem:   { url: '<내부 서버>', name: 'dem',  servername: 'XDServer3d', encoding: true },
    image: { url: '<내부 서버>', name: 'tile', servername: 'XDServer3d' }
  },
  defaultKey: '<발급 키>'
});
```

- `dem`만, `image`만, `terrain` 없이 초기화하는 샘플이 있습니다. DEM이 없으면 지형 기복이 표시되지 않습니다.
- 샘플은 `cdn.xdworld.kr`에서 엔진을 받습니다. 폐쇄망은 파일을 내부에 두고 로딩 경로를 바꿔야 할 것으로 보입니다 `[추론]`.
- 3D 옵션 목록에 DEM `encoding`이 없습니다. 원본 `src`에서 전달 여부를 확인해야 합니다.

## 6. 고도 조회

- 공개 API 없음
- EGIS 3D 내부에서 `module.getMap().getTerrHeight(경도, 위도)` 사용. `map.getNativeMap()`이 `module`을 반환하므로 `await map.whenReady()` 후 호출할 수 있을 것으로 보임 `[코드, 실행 미확인]`
  - `[MCP]` `getTerrHeight`는 **검증 불가**입니다. 조회된 샘플에 없었고, 반환된 API 목록이 일부여서 존재하지 않는다고 단정할 수 없습니다.

### 권장: 서버 고도 조회 `[MCP]`

`Module.getTerrain().getServerAltitude({level, positions}, callback)`

```js
// module: await map.whenReady() 후 map.getNativeMap() [추론]
// positions: [[위도, 경도], ...]
const getAltitudes = (module, positions, level) => new Promise((resolve) => {
  module.getTerrain().getServerAltitude({
    level,
    positions: positions.map(([lat, lng]) => new module.JSVector2D(lng, lat))
  }, resolve);
});
```

- 비동기이며 결과 항목은 `longitude`, `latitude`, `altitude`입니다. `altitude`는 `null`일 수 있습니다.
- 샘플의 DEM 레벨 범위는 1~13입니다.
- 위 코드는 실행하지 않았습니다. 실패 시 콜백 동작을 확인하지 못했으므로 제한 시간 처리가 필요합니다.

## 7. 엔진 원본 API

### 7-1. Kakao·Naver 선 `[문서]`

- Kakao: `new kakao.maps.Polyline(options)`, `setOptions(options)`, `setMap(map | null)`
- Naver: `new naver.maps.Polyline(options)`, `setOptions(options)` 또는 `setOptions(key, value)`, `setMap(map | null)`

| 옵션 | Kakao 기본값 | Naver 기본값 |
|---|---|---|
| `strokeColor` | `#F10000` (`#xxxxxx` 형식) | `#007EEA` (CSS 색상) |
| `strokeWeight` | 3 | 1 |
| `strokeOpacity` | 0.6 | 1 |
| `strokeStyle` | `solid` | `solid` |

`strokeStyle` 값(공통): `solid`, `shortdash`, `shortdot`, `shortdashdot`, `shortdashdotdot`, `dot`, `dash`, `dashdot`, `longdash`, `longdashdot`, `longdashdotdot`

색상은 `#RRGGBB`로 통일하는 것을 권장합니다 `[추론]`.

### 7-2. EGIS 3D 삭제·범위 맞춤·선 스타일 `[MCP]`

| 기능 | 시그니처 |
|---|---|
| 객체 1개 삭제 | `layer.removeAtKey(key)` |
| 레이어 비우기 | `layer.removeAll()` |
| 레이어 삭제 | `new Module.JSLayerList(true).delLayerAtName(name)` |
| 범위 맞춤 | `Module.getViewCamera().moveLonLatBoundary(min: JSVector2D, max: JSVector2D)` |
| 범위 맞춤(콜백) | `Module.getViewCamera().moveLonLatBoundarybyJson({boundary: {min, max}, animation, complete})` |

```js
// 삭제 핸들: 객체 생성 때 쓴 key를 보관
layer.addObject(line, 0);
const handle = { remove: () => layer.removeAtKey(key) };

// 범위 맞춤: sw, ne = [위도, 경도]
Module.getViewCamera().moveLonLatBoundary(
  new Module.JSVector2D(sw[1], sw[0]),
  new Module.JSVector2D(ne[1], ne[0])
);

// 선 스타일: color는 JSColor(a, r, g, b)
line.createbyJson({
  coordinates: { coordinate: [[lng1, lat1, alt1], [lng2, lat2, alt2]], style: 'XYZ' },
  color: new Module.JSColor(255, 255, 0, 0),
  width: 2,
  type: 4,   // 점선
  dash: 5.0  // 점선 간격
});
```

### 7-3. 그 밖의 대응 API

| 기능 | API | 근거 |
|---|---|---|
| OL 범위 맞춤 | `view.fit(geometryOrExtent, options)` | `[문서]` |
| Kakao 범위 맞춤 | `map.setBounds(bounds, ...)` | `[문서]` |
| Naver 범위 맞춤 | `map.fitBounds(bounds, FitBoundsOptions)` | `[문서]` |
| 3D 줌 대체 | `camera.getAltitude()` / `camera.setAltitude(value)` | `[MCP]` |
| 3D 이벤트 | `Module.canvas.addEventListener('Fire_...', fn)`: 객체 선택, 마우스 이동·휠 확인. 원본 이벤트의 일반 지도 클릭은 `[MCP]`로 확인하지 못함(래퍼 `map.on('click')`은 2절) | `[MCP]` |
| 3D WMS | `JSLayerList.createWMSLayer(name)` → `setWMSProvider(option)` | `[MCP]` |
| 3D 건물 | `Module.getTileLayerList().createXDServerLayer({..., type: 9})` | `[MCP]` |

## 8. 미확인 항목

| 항목 | 필요한 자료 |
|---|---|
| 래퍼 동작(`[코드]` 항목), 4절 좌표 순서 | 원본 `src` |
| `getTerrHeight` 명세 | 소속 클래스·모듈명 |
| EGIS 엔진 버전 | 배포 버전 |
| 엔진 배포 파일 전체 목록(`XDWorldWorker.js`, wasm 포함) | 배포 패키지 |
| 키 인증의 외부 접속 여부, 타일·DEM 서버 설치·데이터 형식·CORS | 공급사 설치 문서 |
| Kakao·Naver 완전 차단망 이용 | 공급사 확인 |
| OL 선 스타일, WFS, 마커·DOM 오버레이·측정, 타일 `url`·키 하드코딩 | 추가 검증 |

## 9. 출처

- EGIS MCP `search_xdworld_rag`: Measure Altitude, View Rectangle, Altitude(from Server), Terrain Graph, Edit Polygon, Line Path Analysis, Select Object, Camera Limit, Set Camera, WMS, Image Only, DEM Only, No Terrain, Create Polygon, Line, Line 3D(GeoJson)
- [Kakao Maps Web API](https://apis.map.kakao.com/web/documentation/)
- [Naver Polyline](https://navermaps.github.io/maps.js.en/docs/naver.maps.Polyline.html), [Naver Map](https://navermaps.github.io/maps.js.en/docs/naver.maps.Map.html) (지식 파일의 `ncp` 대신 `en` 경로)
- [OpenLayers View](https://openlayers.org/en/latest/apidoc/module-ol_View-View.html), [ol/proj](https://openlayers.org/en/latest/apidoc/module-ol_proj.html)
- [Kakao 데브톡: 접속 도메인](https://devtalk.kakao.com/t/staticmap-spi-maps-daum-net-spi-map-kakao-com/149898), [Kakao 데브톡: 내부망](https://devtalk.kakao.com/t/api-ip-port/108992)
- [Ncloud Maps 개요](https://guide.ncloud-docs.com/docs/maps-overview)
