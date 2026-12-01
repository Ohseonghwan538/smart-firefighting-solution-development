# 고도·도로 폭·소화전 데이터 출처

확인일 2026-11-30. 웹 페이지 설명을 확인한 것이며 **파일을 내려받아 내용을 검사하지는 않았습니다.** 사용 전 파일의 좌표계, 컬럼 값, 이용 조건을 확인하세요.

## 1. 고도 (DEM)

| 출처 | 확인한 내용 | 한계 |
|---|---|---|
| [국토지리정보원 DEM](https://www.data.go.kr/data/15059920/fileData.do) | IMG 파일, 무료, 이용허락 제한 없음, 수정 2025-06-17 | 페이지에 격자 간격·좌표계 없음 |
| [90m DEM 공개 보도(2015)](https://m.etnews.com/20150104000013) | 공개 격자 간격 90m | 이후 변경 여부 미확인 |
| [보안관리 세부분류기준](https://www.law.go.kr/LSW/flDownload.do?flSeq=144914683&flNm=%5B%EB%B3%84%ED%91%9C+1%5D+%EA%B5%AD%EA%B0%80%EA%B3%B5%EA%B0%84%EC%A0%95%EB%B3%B4+%EC%84%B8%EB%B6%80+%EB%B6%84%EB%A5%98%EA%B8%B0%EC%A4%80&bylClsCd=200201) | 좌표 포함 90m보다 정밀한 3차원 공간정보는 공개제한(기타공간정보 항목) | DEM 전용 항목은 확인하지 못함 |
| [Open-Meteo Elevation API](https://open-meteo.com/en/docs/elevation-api) | Copernicus 90m, 요청당 100좌표, 상업 이용은 API 키 필요, 출처표시 | 외부망 전용. Copernicus DEM은 건물·수목이 포함되는 표면모델 |
| EGIS 3D 서버 고도 (`Module.getTerrain().getServerAltitude`) | 비동기, 결과 `altitude`는 `null` 가능, 샘플의 DEM 레벨 1~13 (`engine-api.md` 6절) | 실행 미확인. 해상도·저장·재사용 조건 미확인 |

**설계 영향:** 90m 격자로는 10m 구간의 5% 경사(고도차 0.5m)를 판정할 수 없습니다. 개발·화면 검증에는 쓸 수 있지만, 전개 구역 확정에는 소방·지자체를 통해 정밀 고도 자료를 확보하거나 현장 실측이 필요합니다.

## 2. 도로·건물 (유효 폭)

| 출처 | 확인한 내용 | 한계 |
|---|---|---|
| [도로명주소 전자지도](https://www.data.go.kr/data/15050413/fileData.do) | 건물·도로구간·실폭도로 등 11종, ITRF2000/GRS80, 공공누리 1유형 | juso.go.kr 신청과 기관 승인 필요 |
| [GIS건물통합정보](https://www.data.go.kr/catalog/15123970/openapi.json) | WMS/WFS, 이용허락 제한 없음 | 좌표계 미확인 |
| [표준노드링크](https://www.data.go.kr/data/15025526/fileData.do) / [링크 속성](http://nodelink.its.go.kr/intro/intro06_03.aspx) | SHP 무료, `LANES`, `REST_W`(통과제한하중), `REST_H`(통과제한높이) | 단위 미표기. 도로폭 항목은 속성 설명에 없음(포털 요약과 다름). 골목길 포함 여부 확인 필요 |

`effectiveWidthM`은 기성 데이터를 찾지 못했습니다. 건물 폴리곤과 도로 중심선으로 **직접 계산**해야 합니다.

## 3. 높이·하중 제한

| 출처 | 확인한 내용 | 한계 |
|---|---|---|
| [김포시 통과높이제한시설](https://www.data.go.kr/data/15038773/fileData.do) | CSV, 통과높이(m)·위도·경도, 2026-11-18 | 김포시만. 전국 단위 자료는 검색에서 찾지 못함 |
| [전국교량표준데이터](https://www.data.go.kr/data/15028196/standard.do) | `alowPass`(ton), `passHgt`(m), 시·종점 좌표, 수정 2025-06-12 | 좌표·하중은 선택 항목이라 결측 가능 |
| [대전 진입곤란(불가) 지역](https://www.data.go.kr/data/15080770/fileData.do) | CSV/API, 37행, 2022년 기준 | 좌표 없음. 검증 참고용 |

**조사 상태 처리:** 위 자료는 제한이 있는 시설의 목록이나 속성입니다. 목록에 없거나 값이 비어 있다는 것만으로 제한이 없다고 보지 않습니다.

| 원천 | `limit*Status` | `restrictionSurvey` |
|---|---|---|
| 공개 목록·속성에 단위가 확인된 제한 값이 있음 | `LIMITED` | `null` (판정은 확인 필요, 진입 불가 비교에는 사용) |
| 공개 목록에 없음, 빈 값, 단위·의미 미확인 | `UNKNOWN` | `null` |
| 현장 조사·관할 기관 확인 | `LIMITED` 또는 `CONFIRMED_NONE` | `method`, `source`, `date`, `items` 기록 |

공개 자료의 "확인일"이나 "수정일"은 현장 조사일이 아니므로 `restrictionSurvey.date`에 넣지 않습니다. 세부 규칙은 `gis.md` 2.3을 따릅니다.

## 4. 소화전

| 출처 | 확인한 내용 | 한계 |
|---|---|---|
| [전국소방용수시설 표준데이터](https://www.data.go.kr/data/15034538/standard.do) | 17개 항목, 위도·경도, CSV/JSON/XML, 수정 2024-02-13 | **사용 가능 상태 항목 없음.** 대량 조회는 API 사용 |
| [경상북도 소화전 통합관리](https://www.data.go.kr/data/15133820/fileData.do) | 고유코드·상태·위도·경도 | 지역 한정, 상태 값 종류 미확인 |

## 5. `gis.md` 필드 대응

| 필드 | 원천 | 확보 방법 |
|---|---|---|
| `path`의 고도 | DEM | 서버에서 정점별 추출 |
| `effectiveWidthM` | 도로 + 건물 | 직접 계산 |
| `roadWidthAttrM` | 도로명주소 전자지도 등 | 컬럼 확인 필요 |
| `limitWeightTon`, `limitHeightM` | 노드링크, 교량, 지자체 자료 | 병합 후 단위 검증 |
| `limitHeightStatus`, `limitWeightStatus` | 위 자료의 값 유무 + 조사 결과 | 파이프라인에서 부여, 기본 `UNKNOWN` |
| `restrictionSurvey` | 현장 조사, 관할 소방서·도로 관리 기관 | 확보 자료를 확인하지 못함. 별도 협의 필요 |
| `Hydrant.coord` / `status` | 소방용수 표준데이터 / 관할 소방서 | 상태는 별도 협의 |

## 6. 개발 시작 권장안

1. 시범 지역 1곳을 정합니다.
2. 소화전·교량·높이 제한은 공개 파일로 적재합니다. 이 상태만으로는 대부분의 도로가 `확인 필요`이므로, 시범 지역의 주요 진입로는 현장 조사나 기관 확인을 함께 요청합니다.
3. 도로·건물은 전자지도를 신청하고, 승인 전에는 `elevationSource: "SAMPLE"` 샘플 JSON으로 개발합니다. 샘플에는 세 가지 조사 상태를 모두 넣습니다.
4. 폐쇄망용 데이터는 외부에서 가공해 반입하며, 반입 절차와 보안 등급을 기관에 확인합니다.
