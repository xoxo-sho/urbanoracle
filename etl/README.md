# etl/ — builders for the committed data snapshots

Precedent set by real-data plan PR 3 (RECON 2026-10-uo-real-data §6, §9 row 3):

- the builder script is committed here; raw downloads go to `etl/_downloads/`,
  which is git-ignored, and `etl/` is excluded from the container image
  (`.dockerignore`);
- the derived snapshot and its source block (URL, stat_infid / statsDataId,
  公開日, sha256 of each raw file, licence and credit wording) are committed
  under `backend/data/` and served by a gated route;
- the committed source files the test suite builds its expected values from
  live under `backend/tests/fixtures/`, and a drift test asserts the snapshot
  equals a fresh build from them.

Run from the repo root with `-I`, so nothing in the download directory can be
imported by accident:

```
python -I etl/population_trends.py extract   # raw xlsx → committed excerpt (needs etl/requirements.txt)
python -I etl/population_trends.py build     # committed sources → backend/data/population_trends.json
python -I etl/stations.py extract            # raw 国土数値情報 zips (S12-25, N03-20260101 東京都) → committed excerpts (stdlib only)
python -I etl/stations.py extract-toei       # raw 公共交通オープンデータセンター responses (東京都交通局 乗降者数情報) → committed excerpts (stdlib only)
python -I etl/stations.py build              # committed excerpts → backend/data/stations.json
python -I etl/land_prices.py extract         # raw 国土数値情報 zip (L01-26 東京都) → committed CSV excerpt (stdlib only)
python -I etl/land_prices.py build           # committed excerpt → backend/data/land_prices.json
python -I etl/zoning.py extract              # raw 国土数値情報 A55-24 zip + datalist xlsx → committed excerpts (pyshp, shapely, openpyxl)
python -I etl/zoning.py build                # committed excerpts → backend/data/zoning.json (stdlib only)
python -I etl/zoning.py verify               # the two-ward GeoJSON re-derives the CSV (stdlib only)
python -I etl/disaster.py extract            # raw 地域危険度 CSV + KSJ A31a / A33 / A40 zips + 東京都 高潮 shape(depth).zip → committed excerpts (shapely)
python -I etl/disaster.py build              # committed excerpts → backend/data/disaster_risks.json (stdlib only)
python -I etl/disaster.py hero               # land_prices.json + disaster_risks.json → src/data/hero-spread.json (stdlib only)
python -I etl/disaster.py verify             # the guard GeoJSON re-derives its ward's 洪水 rows, the guard cells their ward's 高潮 rows (stdlib only)
python -I etl/green.py extract               # raw tochi_r3_01.csv → committed copy + meta.json (stdlib only)
python -I etl/green.py build                 # committed CSV → backend/data/green_land_use.json (stdlib only)
```

`etl/stations.py` (real-data plan PR 4) expects the raw zips unzipped under
`etl/_downloads/ksj_S12-25/` and `etl/_downloads/ksj_N03-20260101_13/`; the
fixture README under `backend/tests/fixtures/stations/` records their URLs,
sizes and sha256. The ward of a station is decided by a standard-library
point-in-polygon over the N03 ward polygons, so `build` (and the drift test
that re-runs it in CI) needs no geospatial dependency. Since PR 4b `build`
also reads `ridership_panel.json` beside the excerpts — the committed record
of which units 乗降客数推移 sums (panel B2: 2018 and 2020–2024, 2019 a gap)
and the reason class of every excluded one — and writes the trend, each
figure row's 備考, the 「他の行に計上」 records and S12's own notice into the
snapshot. The panel is an input, not an output: the checks behind it compare
S12 with the operators' own figures, which are not committed.

`etl/land_prices.py` (real-data plan PR 5) expects the raw zip unzipped under
`etl/_downloads/ksj_L01-26_13/`; the fixture README under
`backend/tests/fixtures/land_prices/` records its URL, size and sha256. Per ward
and use the snapshot carries the simple mean price over every point and the
simple mean 対前年変動率 over the 継続 points, with their counts.

`etl/zoning.py` (real-data plan PR 6) expects `A55-24_13000_SHP.zip` and
`A55_R6_datalist.xlsx` under `etl/_downloads/ksj_A55-24_13/`; the fixture README
under `backend/tests/fixtures/zoning/` records their URLs, sizes and sha256.
`extract` reads the 23 ward youto layers with pyshp, clips each polygon to its
N03 ward polygon (PR 4's committed excerpt) with shapely and writes one CSV row
per polygon with its area and clipped area on 平面直角座標系第IX系 — projected by
the script's own standard-library formula, checked against pyproj — plus the
千代田区 / 江戸川区 geometry as GeoJSON and the per-ward 時点 table from the
xlsx. `build` and the drift test need only the standard library.

`etl/disaster.py` (real-data plan PR 7) expects the raw files under
`etl/_downloads/`: `tokyo_kikendo9/all2.csv` (東京都 地域危険度 第9回),
`ksj_A31a-25/` (the 東京都 `_13_10` and `_13_20` zips and the 関東地方整備局
`_83_10` zip — 532 MB, the 国管理河川), `ksj_A33-25_13/`, `ksj_A40-23_13/` and
`tokyo_takashio_r6/shape(depth).zip` (東京都港湾局・建設局「高潮浸水想定区域図」
令和6年12月改定, follow-up 3 — it replaced 国土数値情報 A49-20); the fixture README
under `backend/tests/fixtures/disaster/` records every URL, size and sha256.
`extract` resolves overlapping 洪水 polygons to the deepest class (shapely, on
JGD2011 lon/lat), clips them to the N03 ward polygons of PR 4 and writes one row
per (ward, class) with its area on 第IX系 by `etl/zoning.py`'s standard-library
projection — about 25 minutes for the full set. For 高潮 it reads the 1,856,039
10 m cells from the 90 DBFs (already on 第IX系), puts each into one of the seven
classes A49-20 labelled by those classes' own boundaries, intersects the cells on
a ward's edge with the ward polygon projected by the same formula, and writes
the per-ward class areas plus every cell of the guard ward (目黒区, 391 cells) —
about 3 seconds. `extract <part>` reruns one of kikendo, flood, hightide,
landslide, tsunami. `build`, `hero`, `verify` and the drift tests need only the
standard library.

`etl/stations.py extract-toei` (follow-up 3, Architect decision A) expects the
three responses of the センター's public endpoint — no key, no account — under
`etl/_downloads/odpt_toei/` with the download's UTC time in `retrieved_at.txt`:

```bash
mkdir -p etl/_downloads/odpt_toei && cd etl/_downloads/odpt_toei
date -u +%Y-%m-%dT%H:%M:%SZ > retrieved_at.txt
for t in PassengerSurvey Station Railway; do
  curl -sS -o "odpt_${t}_Toei.json" "https://api-public.odpt.org/api/v4/odpt:${t}?odpt:operator=odpt.Operator:Toei"
done
```

The 乗降者数情報 response is committed whole (its sha256 pinned in
`odpt.meta.json`), the names and coordinates are cut from the other two, and
`build` matches every object to S12's 東京都 row of the same line and station
name — refusing an object inside the 23 wards that matches none — and attaches
the figure of the 年度 pinned for its line (`TOEI_YEARS`: 都営地下鉄 2025,
日暮里・舎人ライナー 2023 since 2026-12-01) to the station beside S12's own, in
no sum. `build` refuses a file in which a pinned 年度 is missing or is not the
latest of its line — the notice says it is — so a newer 年度 is taken in only by
changing `TOEI_YEARS`, its tests and the notice together.

`etl/green.py` (real-data plan PR 8, Architect decision 6) expects
`tochi_r3_01.csv` under `etl/_downloads/tokyo_tochi_r3/` — 東京都都市整備局
「東京の土地利用 令和３年東京都区部」（表－１）令和３年土地面積（区部・区別）,
CC BY on the 東京都オープンデータAPIカタログ. `extract` copies it to
`backend/tests/fixtures/green/` after checking its sha256 and writes
`meta.json` (URL, served-at URL, catalog page, licence evidence). `build` takes
per ward 公園等 + 農用地 + 森林 + 原野 over the survey's own 合計（ha）, and the
23区 figure over the 23 ward rows summed (the CSV's 区部 row also counts
中央防波堤, 287.7 ha). Both, and the drift test, need only the standard library.
