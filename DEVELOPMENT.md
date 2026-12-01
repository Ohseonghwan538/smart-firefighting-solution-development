# XDworld 개발 및 유지보수 가이드

이 문서는 저장소의 현재 코드와 npm 명령을 기준으로 개발 환경을 구성하고, 지도 어댑터와 공통 API를 유지보수하기 위한 안내입니다.

## 1. 프로젝트 개요

XDworld는 OpenLayers를 기본 렌더러로 사용하고, 어댑터를 통해 Kakao, Naver, EGIS 3D 지도를 연결하는 JavaScript WebGIS SDK입니다. 네 엔진에서 공통으로 제공하는 상호작용 API는 `src/core/MapUnifiedAPI.js`에서 조정하고, 엔진별 구현은 `src/adapters/`에 둡니다.

현재 공통 API의 지원 범위와 엔진별 차이는 [통합 API 레퍼런스](docs/integrated-api.md)를 기준으로 확인하세요. `ngii` 어댑터 파일은 저장소에 있지만 `src/core/Map.js`의 초기화 경로에서는 비활성화되어 있어, 현재 네 엔진 공통 지원 범위에 포함되지 않습니다.

### 주요 기술

- JavaScript ES modules, Rollup 4 번들링
- OpenLayers 10 기본 지도 및 레이어 구조
- Kakao Maps JavaScript SDK, Naver 지도, EGIS XDWorld 3D 어댑터
- WMS/WFS 및 지도 객체·측정·오버레이 API
- HTML, CSS, JavaScript 기반 예제와 API 문서

## 2. 저장소 구조

```text
.
├── api-docs/                 # API 레퍼런스 웹 페이지와 가이드
├── assets/                   # 스타일, 이미지, EGIS 3D 엔진 파일
├── dist/                     # Rollup 빌드 출력물
├── docs/                     # Markdown 기술 문서 및 API 매핑 자료
├── examples/                 # 독립 예제와 샌드박스
├── scripts/                  # 패키징 스크립트
└── src/
    ├── adapters/             # egis3d, kakao, naver, openlayers, ngii
    ├── core/
    │   ├── Map.js            # 지도 생성, provider 선택, 공개 Map API
    │   ├── MapUnifiedAPI.js  # 공통 마커·측정·DOM 오버레이 API
    │   ├── View.js           # 지도 뷰 래퍼
    │   └── loaders/          # 외부 엔진 로더
    ├── fire/                 # (추가 예정) 소방차량 제약 검증 서비스 로직
    ├── layers/               # 레이어 클래스
    ├── objects/              # 피처, 도형, 스타일, 오버레이 객체
    ├── source/               # 타일 및 데이터 소스
    ├── ui/                   # UI 헬퍼 (종단면도 위젯 추가 예정)
    └── utils/                # GIS, 좌표, 이벤트 유틸리티 (geoCodec.js 추가 예정)
```

수정 시 `src/`를 원본으로 삼고, `dist/`의 번들 파일을 직접 편집하지 마세요. 공통 동작은 코어 API에서 정의하고 엔진 차이는 해당 어댑터에 한정합니다.

## 3. 좌표와 엔진 차이

- 통합 상호작용 API(`addMarker`, `measureDistance`, `measureArea`, `addDomOverlay`)의 입력·반환 좌표는 EPSG:4326 `[위도, 경도]` 순서입니다. 고도를 받는 위치 좌표는 `[위도, 경도, 고도]`를 사용합니다.
- OpenLayers 표준 `View`와 GeoJSON 좌표는 `[경도, 위도]` 순서입니다. 반면 `map.on(...)` 공개 이벤트의 `coordinate`는 좌표가 제공될 때 모든 엔진에서 `[위도, 경도, 고도?]` 순서로 정규화됩니다. EGIS 3D의 `map.on`은 `click`만 지원합니다. API마다 좌표 순서가 다를 수 있으므로 호출하려는 메서드의 계약을 확인하세요.
- **전환 예정:** `addLine`, `addPolygon`, `addPolygonBuffer`, `addPoint`, `addPoiMessage`, `addPoiMarker`는 현재 `[경도, 위도]`를 받으며 `[위도, 경도]`로 전환할 예정입니다. GeoJSON과 OpenLayers 표준 `View`는 전환 대상이 아닙니다. 상세는 [엔진 현황](docs/engine-api.md) 4-3을 확인하세요.
- 공통 API는 좌표 순서를 엔진 어댑터에 맞게 변환합니다. 변환을 사용하는 기능 안에서 중복으로 뒤집지 마세요.
- 거리 측정 완료는 Kakao/Naver/OpenLayers에서 우클릭, EGIS 3D에서 더블클릭입니다. EGIS 3D의 줌은 다른 엔진의 줌과 동등하다고 보장되지 않습니다.
- EGIS 타일 그리드 및 엔진 SDK 세부 동작은 관련 소스와 어댑터를 기준으로 확인하세요. 추정한 타일 좌표 변환식이나 엔진 고유 값을 공통 계약으로 문서화하지 마세요.

## 4. 개발 환경 구성

### 요구 사항

- Node.js 18 이상 권장
- npm
- 브라우저 기반 예제를 확인할 Chrome, Edge 또는 Firefox

### 설치 및 빌드

```bash
npm install
npm run build
```

`npm run build`는 `rollup.config.mjs`를 실행해 개발 번들을 `dist/xdworld.js`와 소스맵으로 생성합니다. 저장소에는 별도의 `test` 또는 `lint` npm 스크립트가 정의되어 있지 않습니다.

### npm 명령

| 명령 | 동작 |
|---|---|
| `npm run build` | 개발용 번들 `dist/xdworld.js` 생성 |
| `npm run build:min` | 압축 번들 `dist/xdworld.min.js` 생성 |
| `npm run build:sandbox` | 샌드박스용 `dist/xdworld-sandbox.js` 생성 |
| `npm run build:obfuscate` | 개발 번들 생성, 난독화 번들 및 ZIP 패키지 생성 |

`npm run package`는 정의되어 있지 않습니다. ZIP 패키징이 필요하면 `package.json`의 스크립트와 `scripts/package.js`를 확인하세요.

## 5. 로컬 실행 및 확인

프로젝트 루트에서 정적 웹 서버를 실행합니다. 예를 들어 Python이 설치되어 있다면:

```bash
python -m http.server 5500
```

브라우저에서 다음 경로를 확인합니다.

- 예제 모음: `http://localhost:5500/examples/index.html`
- 샌드박스: `http://localhost:5500/examples/sandbox.html`
- API 레퍼런스: `http://localhost:5500/api-docs/index.html`

외부 지도 SDK 및 EGIS 3D 런타임을 사용하는 예제는 해당 엔진의 인증·허용 도메인 설정과 네트워크 연결이 필요할 수 있습니다. 키, 토큰 등 비밀 설정은 소스에 넣거나 저장소에 커밋하지 마세요.

코어 API를 수정한 경우 우선 `npm run build`로 번들 생성이 되는지 확인하고, 영향받는 엔진별 예제를 브라우저에서 확인합니다. 네이티브 SDK의 실제 동작은 빌드 성공만으로 검증되지 않으므로 각 SDK가 준비된 환경에서 별도로 확인해야 합니다.

## 6. 공통 API 변경 절차

1. `src/core/Map.js`에서 공개 메서드와 provider 초기화 경로를 확인합니다.
2. `src/core/MapUnifiedAPI.js`에서 입력 검증, 좌표 변환, 반환 세션과 자원 정리 계약을 확인합니다.
3. 네 엔진 어댑터의 구현과 이벤트 완료 동작을 비교합니다. 기능이 모든 어댑터에서 지원되지 않으면 공통으로 노출된다는 이유만으로 지원을 가정하지 않습니다.
4. 구현이 바뀌면 [통합 API 레퍼런스](docs/integrated-api.md)도 함께 갱신하고, 필요한 엔진 조합에서 빌드와 브라우저 동작을 확인합니다.

## 7. 배포 참고

배포 번들은 `dist/`에서 가져오며, 페이지 구성에 필요한 `assets/`, `examples/`, `api-docs/` 등 정적 파일도 실제 URL 경로에 맞춰 함께 배포해야 합니다. EGIS 3D 엔진 파일 경로와 지도 사업자 SDK의 키·허용 도메인은 배포 환경에 맞게 설정하세요. 빌드 산출물이나 외부 엔진 파일의 배포 여부는 저장소의 라이선스와 배포 정책을 별도로 확인합니다.

## 8. 관련 문서

같은 주제의 내용이 다르면 아래 원본 문서를 기준으로 맞춥니다.

| 문서 | 원본인 주제 |
|---|---|
| 이 문서 | 저장소 구조, 명령, 좌표 규칙, 변경 절차 |
| [통합 API 레퍼런스](docs/integrated-api.md) | 통합 API 계약 |
| [엔진 현황](docs/engine-api.md) | 엔진별 지원 현황, 좌표 전환 대상, 원본 API |
| [소방차량 제약 검증 설계서](docs/gis.md) | 서비스 설계, 데이터 모델, 판정 규칙, 미정 사항 |
| [엔진 보완 항목](docs/engine-setup.md) | 작업 순서와 진행 상태 |
| [데이터 출처](docs/data-sources.md) | 공개 데이터와 한계 |
| [클로드 프로젝트 구성안](docs/claude-project.md) | 프로젝트 지침, 에이전트 지시문 양식 |
| [미첨부 문서 갱신 목록](docs/pending-doc-updates.md) | 아직 확인하지 못한 문서의 갱신 항목 |

그 밖의 문서:

- [엔진 마커 예제 구조](docs/engine-marker-example-architecture.md)
- [API 생명주기 문서](docs/api-lifecycle.md)
- [API 매핑 자료](docs/api-mapping-long.csv)
