# 서울 미분양 아파트 입지 분석

시공간데이터분석 캡스톤디자인 (고려대학교 세종캠퍼스)

- 팀: 조용진, 이채현 (2인)
- 기간: 2023.05.04 ~ 2023.06.15
- 도구: Python (pandas, scikit-learn, folium, geopandas, seaborn), R (R-INLA, spdep, 수업 발표용)

> **English summary.** Where in Seoul do unsold apartments keep appearing? Unsold-housing counts
> for the 25 districts (2013 to 2022), apartment subscription competition rates (2018 onward, with
> coordinates) and district population, area and GRDP were merged by year and district (127 rows).
> The notebook ranks districts by unsold units per year, draws choropleth and marker maps with
> folium, checks correlations and groups the merged records into four K-Means clusters chosen
> with the elbow method. In class the same data were also fitted with Bayesian spatio-temporal
> models in R-INLA; that R code is not part of this repository.

## 1. 목적

경쟁률, 인구, 지역 경제 지표와 지리 정보를 결합해 미분양 아파트가 자주 생기는 지역을 파악하고,
앞으로 미분양이 우려되는 지역을 찾는 데 참고할 군집을 만든다.

## 2. 데이터

| 파일 | 내용 |
|---|---|
| `data/미분양.csv` | 서울 자치구별 미분양 주택 수, 2013~2022 (매년 1월 시점) |
| `data/경쟁률.csv` | 아파트 청약 단지별 연도, 월, 자치구, 공급 세대 수, 접수 건수, 경쟁률, 위도, 경도 (2018.08~) |
| `data/인구수총생산.csv` | 자치구별 인구, 면적, 인구밀도, 지역내총생산 |
| `data/인구데이터.csv` | 자치구별 인구 |
| `data/hangjeongdong_서울특별시.geojson`, `data/행정구역/` | 서울 행정동 경계, 시군구 경계 shapefile |

출처: 서울 열린데이터광장(미분양주택 현황, 주민등록인구), 국토교통 통계누리, 국토교통부 공간빅데이터 분석플랫폼

- 서울시 미분양주택 현황: https://data.seoul.go.kr/dataList/10741/S/2/datasetView.do
- 서울시 주민등록인구 (구별): https://data.seoul.go.kr/dataList/419/S/2/datasetView.do
- 국토교통 통계누리: https://stat.molit.go.kr/portal/main/portalMain.do
- 국토교통부 공간빅데이터 분석플랫폼: http://geobigdata.go.kr/portal/case/standardList.do

## 3. 방법

1. 연도별로 자치구 미분양 수 순위를 매긴다.
2. 경쟁률 자료와 미분양 자료를 `연도 + 자치구` 키로 병합하고 인구, 면적, 지역내총생산을 붙인다 (127행, 결측 없음).
3. folium으로 연도별 미분양 순위 단계구분도와 청약 단지 위치를 지도에 그린다.
4. 경쟁률, 미분양 수, 인구, 면적, 인구밀도, 지역내총생산의 상관 히트맵을 그린다.
5. 표준화 후 Elbow Method(k = 1~10)로 군집 수를 정하고 K-Means(k = 4)로 군집을 나눠 지도에 표시한다.

## 4. 결과

- 2013년 미분양 상위 자치구는 마포구(666), 구로구(477), 강동구(321), 성북구(292), 성동구(265) 순이었다 (노트북 출력).
- 병합한 127건을 4개 군집으로 나눠 folium 지도에 색으로 표시했다.
- 수업 발표에서는 같은 데이터로 Moran's I 순열검정과 R-INLA 시공간 모형(AR(1), RW2, 지역별 차등 추세)을 적합했다.

## 5. 실행 방법

```bash
pip install pandas numpy scikit-learn folium geopandas seaborn matplotlib branca
jupyter notebook Unsold_Apartments_Geo_Analysis.ipynb
```

- Colab에서 작성했다. Drive 마운트 셀을 건너뛰고 CSV 경로를 `data/...`로 바꾸면 로컬에서 실행된다.
- 한글 그래프는 `NanumBarunGothic` 글꼴을 쓴다.

## 6. 폴더 구조

```
.
├── Unsold_Apartments_Geo_Analysis.ipynb   # 전처리, 병합, folium 지도, 상관, K-Means
└── data/
    ├── 미분양.csv
    ├── 경쟁률.csv
    ├── 인구데이터.csv
    ├── 인구수총생산.csv
    ├── hangjeongdong_서울특별시.geojson
    └── 행정구역/                            # LARD_ADM_SECT_SGG_11 (shp, shx, dbf, prj)
```
