# Google 地圖導航的 FOSS 替代方案調查

## 摘要

本報告調查可用來取代 Google 地圖（Google Maps）導航功能的自由暨開放原始碼軟體（Free and Open Source Software, FOSS）替代方案。調查涵蓋三個層次：行動裝置導航 App、後端路徑規劃引擎（routing engine），以及網頁地圖顯示與自架地圖圖磚（tile）堆疊。核心發現是，導航 FOSS 生態系幾乎完全建立在 OpenStreetMap（OSM）開放資料之上，並已足以覆蓋日常導航需求；主要取捨在於即時路況、大眾運輸路線規劃，以及資料新鮮度等 Google 專有優勢難以完全複製的部分。

## 背景知識

Google 地圖是 Google 提供的網頁與行動地圖服務，整合衛星影像、街景、路徑規劃、即時路況、大眾運輸導航與地點搜尋等功能。其為專有（proprietary）服務：程式碼不公開、圖資不開放、使用者無法自架或修改，且條款限制大量下載與再利用。

相對地，FOSS 導航方案通常建立於 OpenStreetMap 之上。OpenStreetMap 是一份由社群協作編輯、以開放資料授權釋出的全球地圖資料庫，允許任何人自由使用、修改與再散布[^osm]。這使得 FOSS 導航 App 能離線運作、保障隱私，並可被任何組織自行託管。以下分層介紹各類替代方案。

## 一、行動裝置導航 App

這類 App 是使用者最直接感受到的 Google 地圖替代品，提供地圖瀏覽、路徑規劃與語音turn-by-turn 導航。

### 1. Organic Maps

| 項目 | 內容 |
|---|---|
| 授權 | Apache License 2.0（程式碼）；`.mwm` 圖資二進位檔為專有授權 |
| 平台 | Android、iOS、Linux（Flatpak）、macOS |
| 使用 OSM | 是 |
| Turn-by-turn 導航 | 是（步行、單車、開車語音導航） |
| 離線地圖 | 是（可依國家/地區下載） |
| GitHub 星數 | 約 16.3k |

Organic Maps 強調隱私（無廣告、無追蹤），由原 MapsWithMe 創始團隊打造，支援登山與單車路線、等高線與高程剖面、地鐵圖與大眾運輸圖層、Wikipedia 景點，並支援 Android Auto 與 CarPlay[^orgmaps][^orgmapsrepo]。限制是不提供即時路況，亦無完整的大眾運輸路線規劃（僅有地鐵圖層）。

### 2. OsmAnd

| 項目 | 內容 |
|---|---|
| 授權 | GPLv3（附例外條款） |
| 平台 | Android、iOS |
| 使用 OSM | 是 |
| Turn-by-turn 導航 | 是（含車道指引、速限顯示、自動重新規劃） |
| 離線地圖 | 是 |
| GitHub 星數 | 約 6.2k |

OsmAnd（OSM Automated Navigation Directions）是功能最豐富的 OSM 導航 App，提供汽車/單車/行人等多模式路徑規劃、GPX 行程記錄、等高線與山體陰影外掛、於 App 內回報 OSM 錯誤與編輯 POI[^osmand][^osmandrepo]。限制是免費版僅允許下載 16 份地圖，部分功能需付費外掛或訂閱（OsmAnd+ / OsmAnd Pro），介面較複雜，且無原生 Linux 桌面版。

### 3. CoMaps

| 項目 | 內容 |
|---|---|
| 授權 | Apache License 2.0 |
| 平台 | Android、iOS、Linux（Flathub）、macOS |
| 使用 OSM | 是 |
| Turn-by-turn 導航 | 是 |
| 離線地圖 | 是 |
| 主要倉庫 | Codeberg（GitHub 為鏡像，約 671 星） |

CoMaps 是 Organic Maps 的社群分支（fork）。2025 年 3 月起，Organic Maps 社群對其治理透明度與營利化問題提出公開信，最終在 2025 年 5 月宣布分支，並於同年 7 月登上 Play Store 與 App Store[^comaps][^comapsfork]。CoMaps 強調非營利、財務公開、治理透明，屬於「完全 FOSS」。限制是專案較新、社群與貢獻者規模仍小於 Organic Maps。

### 4. Navit

| 項目 | 內容 |
|---|---|
| 授權 | GPL v2 |
| 平台 | Android、Linux、Windows |
| 使用 OSM | 是（亦支援 Garmin 等格式） |
| Turn-by-turn 導航 | 是（自帶 LPA* 路徑規劃引擎，支援 70+ 語言） |
| 離線地圖 | 是 |
| GitHub 星數 | 約 677 |

Navit 的特色是內建自有路徑規劃引擎，不依賴外部服務，並採用模組化設計（GTK 與 SDL 介面）。限制是介面非常老舊、POI 搜尋能力有限，且缺乏 iOS 支援[^navit][^navitrepo]。

### 5. Pure Maps

| 項目 | 內容 |
|---|---|
| 授權 | GPL v3 |
| 平台 | Sailfish OS、Ubuntu Touch、Linux（Flatpak） |
| 使用 OSM | 是 |
| Turn-by-turn 導航 | 是 |
| 離線地圖 | 部分（需搭配 OSM Scout Server） |
| GitHub 星數 | 約 330 |

Pure Maps 專為行動 Linux 平台（Sailfish OS、Ubuntu Touch）設計，提供彈性的資料/服務供應商選擇與 DBus API。限制是不支援 Android/iOS，部分供應商需 API 金鑰[^puremaps][^puremapsrepo]。

### 6. GNOME Maps

| 項目 | 內容 |
|---|---|
| 授權 | GPL v2+ / LGPL v2.1+ |
| 平台 | Linux（GNOME 桌面，Flatpak） |
| 使用 OSM | 是 |
| Turn-by-turn 導航 | 有路徑規劃（藉由 GraphHopper），但無語音導航 |
| 離線地圖 | 否（串流線上圖磚） |
| GitHub 星數 | 約 81（主要託管於 GitLab） |

GNOME Maps 是原生 GNOME 桌面地圖 App，整合 GNOME 生態，透過 Photon 地理編碼搜尋、Transitous 進行大眾運輸規劃。定位偏向地圖檢視與路徑規劃，而非 GPS 語音導航[^gnomemaps][^gnomemapsrepo]。

### 7. Maps.me（歷史案例，非 FOSS）

Maps.me 曾於 2015 年開源，但於 2020 年 11 月被 Mail.Ru 賣給 Daegu Limited（一家支付處理公司），並於 2021 年 1 月起改為專有軟體，最後一個開源版本為 2021-01-15 的 12.0.1[^mapsme]。它不應被視為 FOSS 替代方案，但其閉源事件正是 Organic Maps 與後續 CoMaps 誕生的背景。

### 行動 App 快速比較

| 專案 | 授權 | Android | iOS | Linux | OSM | Turn-by-turn | 離線地圖 | 星數 |
|---|---|---|---|---|---|---|---|---|
| Organic Maps | Apache 2.0 | 是 | 是 | 是 | 是 | 是 | 是 | 16.3k |
| OsmAnd | GPLv3 | 是 | 是 | 否 | 是 | 是 | 是 | 6.2k |
| CoMaps | Apache 2.0 | 是 | 是 | 是 | 是 | 是 | 是 | 671（鏡像） |
| Navit | GPLv2 | 是 | 否 | 是 | 是 | 是 | 是 | 677 |
| Pure Maps | GPLv3 | 否 | 否 | 是 | 是 | 是 | 部分 | 330 |
| GNOME Maps | GPLv2+ | 否 | 否 | 是 | 是 | 路徑規劃 | 否 | 81 |

```mermaid
graph TD
    A[FOSS 導航需求] --> B[手機導航 App]
    A --> C[自架路徑規劃引擎]
    A --> D[網頁地圖顯示與圖磚]
    B --> B1[Organic Maps / CoMaps]
    B --> B2[OsmAnd]
    B --> B3[Navit / Pure Maps / GNOME Maps]
    C --> C1[Valhalla]
    C --> C2[OSRM]
    C --> C3[GraphHopper]
    C --> C4[OpenRouteService]
    C --> C5[BRouter]
    D --> D1[Leaflet / OpenLayers]
    D --> D2[MapLibre GL JS]
    D --> D3[Martin / TileServer GL]
```

## 二、後端路徑規劃引擎

若需要自架導航服務（例如為自家 App 或物流系統提供路徑規劃 API），以下引擎是 Google Directions API 的 FOSS 對應。

### 1. Valhalla

| 項目 | 內容 |
|---|---|
| 授權 | MIT License |
| 語言 | C++（另有 Python、Node.js、Rust 綁定） |
| GitHub 星數 | 約 6.5k |

支援多模式路徑規劃（汽車、行人、單車、大眾運輸）、時間與距離矩陣、等時圈（isochrones）、地圖匹配（map matching）、高程取樣與旅行推銷員最佳化。其分層圖磚式資料結構支援離線運作[^valhalla][^valhallarepo]。

### 2. OSRM（Open Source Routing Machine）

| 項目 | 內容 |
|---|---|
| 授權 | BSD-2-Clause |
| 語言 | C++（另有 Node.js、Python 綁定） |
| GitHub 星數 | 約 8.3k |

以高速汽車/道路路徑規劃著稱，採用 Contraction Hierarchies（CH）與 Multi-Level Dijkstra（MLD）。服務端點包含 Route、Nearest、Table（矩陣）、Match、Trip（TSP）、Tile[^osrm][^osrmrepo]。

### 3. GraphHopper

| 項目 | 內容 |
|---|---|
| 授權 | Apache License 2.0 |
| 語言 | Java |
| GitHub 星數 | 約 6.8k |

支援汽車、單車、步行、登山、卡車等多設定檔，具等時圈、地圖匹配、大眾運輸（GTFS）、高程資料與 45+ 語言的 turn-by-turn 指示。核心引擎開源，另有商業 API 版本[^graphhopper][^graphhopperrepo]。

### 4. OpenRouteService (ORS)

| 項目 | 內容 |
|---|---|
| 授權 | GPL-3.0（部分 LGPL-3.0） |
| 語言 | Java（基於 GraphHopper 4.0 分支） |
| GitHub 星數 | 約 2.0k |

由 HeiGIT 營運，提供免費公開 API 金鑰。服務涵蓋 Directions、Isochrones、Matrix、Snapping、Export，並有 openpoiservice、openelevationservice 與 VROOM（車輛路由最佳化）等配套[^ors][^orsrepo]。

### 5. pgRouting

| 項目 | 內容 |
|---|---|
| 授權 | GPL-2.0-or-later |
| 語言 | C/C++（PostgreSQL/PostGIS 擴充） |
| GitHub 星數 | 約 1.4k |

適合已使用 PostGIS/PostgreSQL 的使用者，以 SQL 函式提供 Dijkstra、A*、雙向搜尋、Yen's K-shortest path、TSP、行車距離等網路分析，偏向 GIS 分析而非即時消費級導航[^pgrouting][^pgroutingrepo]。

### 6. BRouter

| 項目 | 內容 |
|---|---|
| 授權 | MIT License |
| 語言 | Java（含 Android App 與網頁前端） |
| GitHub 星數 | 約 761（後端）|

專精於單車與登山路徑規劃，考慮高程並支援可自訂的表達式設定檔，常作為 OsmAnd、Locus Map 的離線路徑引擎[^brouter][^brouterrepo]。

### 路徑引擎快速比較

| 引擎 | 授權 | 語言 | 星數 | 適用情境 |
|---|---|---|---|---|
| OSRM | BSD-2-Clause | C++ | 8.3k | 高效能汽車/道路路徑 |
| GraphHopper | Apache 2.0 | Java | 6.8k | 多模式、可自訂路徑 |
| Valhalla | MIT | C++ | 6.5k | 多模式、等時圈、矩陣 |
| OpenRouteService | GPL-3.0 | Java | 2.0k | Directions + 等時圈 + 矩陣 |
| pgRouting | GPL-2.0+ | C/C++ | 1.4k | 資料庫內 GIS 網路分析 |
| BRouter | MIT | Java | 761 | 單車/登山、離線路徑 |

## 三、網頁地圖顯示與自架圖磚堆疊

若要在網頁或自家服務中嵌入地圖，可用以下函式庫與圖磚伺服器取代 Google Maps JavaScript API。

### 網頁地圖函式庫

| 函式庫 | 授權 | 用途 | 星數 |
|---|---|---|---|
| Leaflet | BSD-2-Clause | 輕量、行動友善的互動地圖（OpenStreetMap.org 本身即採用） | 46.0k |
| OpenLayers | BSD-2-Clause | 功能完整，適合複雜 GIS 應用 | 12.7k |
| MapLibre GL JS | BSD-3-Clause | GPU 加速向量圖磚渲染（Mapbox GL JS v1.x 分支） | 12.3k |

Leaflet 為最廣泛使用的開源網頁地圖函式庫；MapLibre GL JS 是 Mapbox 於改採專有授權後，社群分支出的向量地圖渲染器，已成為現代向量地圖的首選[^leaflet][^openlayers][^maplibre]。

### 圖磚伺服器（tile server）

| 伺服器 | 授權 | 用途 | 星數 |
|---|---|---|---|
| Martin | Apache 2.0 / MIT | Rust 撰寫的輕量向量圖磚伺服器，可從 PostGIS、PMTiles、MBTiles 產生圖磚 | 4.1k |
| TileServer GL | BSD-3-Clause | 以 MapLibre GL Native 伺服端渲染向量與點陣圖磚 | 2.9k |

自架完整圖磚流程的典型堆疊為：以 osm2pgsql 或 imposm 將 OSM 資料匯入 PostgreSQL/PostGIS，使用 Martin 或 TileServer GL 產生/提供圖磚，再以 MapLibre Style Specification 定義樣式（可用 Maputnik 編輯器），最後由 Leaflet、MapLibre GL JS 或 OpenLayers 呈現[^martin][^tileservergl]。

### OpenStreetMap 基礎服務

| 項目 | 授權 | 說明 | 星數 |
|---|---|---|---|
| openstreetmap-website | GPL-2.0 | 驅動 OpenStreetMap.org 的 Ruby on Rails 應用與 API | 2.9k |

OpenStreetMap 基金會提供公開點陣圖磚 `https://tile.openstreetmap.org/{z}/{x}/{y}.png`，但依使用政策僅供合理使用、需標註來源、禁止大量下載與爬取，且無服務等級保證[^osmtiles]。

## 四、綜合評估與推薦

### 依使用情境

- **手機上最全面的隱私導航**：Organic Maps（成熟、使用者最多）；若重視治理透明與非營利，選 CoMaps。
- **功能最強的行動導航**：OsmAnd（外掛最豐富，唯免費版有限制）。
- **Sailfish OS / Ubuntu Touch**：Pure Maps。
- **Linux 桌面地圖**：GNOME Maps。
- **自架路徑規劃 API**：Valhalla 或 GraphHopper（多模式彈性）、OSRM（純速度）。
- **網頁嵌入地圖**：Leaflet（輕量）或 MapLibre GL JS（向量、高效能）。

### FOSS 方案相對 Google 地圖的能力落差

1. **即時路況**：上述開源 App 普遍不提供都市即時車流路況，這是 Google 以大量 Android 裝置回報資料建立的專有優勢，FOSS 生態難以複製。
2. **完整大眾運輸路線規劃**：部分 App 僅提供站點/路線圖層，完整轉乘規劃仍仰賴如 Transitous、OpenTripPlanner 等額外服務。
3. **地址與 POI 覆蓋率**：OSM 在部分地區（尤其非西方、新開發區）的門牌與商家資料密度可能低於 Google。
4. **圖資新鮮度**：OSM 仰賴社群貢獻，更新速度視地區而異。

### 來源批判性反思

- **時效性**：GitHub 星數與軟體功能隨時間變動，本報告數據為擷取當日（2026-12-05）所見，使用前應重新核對。
- **立場偏誤**：CoMaps 與 Organic Maps 之間的治理爭議，雙方敘述帶有明顯立場；本報告採納的是社群公開信與專案官方公告，並以維基百科與 OSM Wiki 交叉佐證，但讀者仍應意識到此為單一事件的多方說法。
- **權威性**：GitHub 官方倉庫、專案官方網站與 OpenStreetMap 基金會政策頁屬一手來源，可信度高；星數較低的專案（如 CoMaps、Navit）資訊多來自其自身倉庫，需注意其成熟度差異。
- **可驗證性**：所有引用網址皆可直接查證；若某項事實無法找到可靠來源，本報告不予收錄。

## 參考文獻

[^osm]: OpenStreetMap contributors. (n.d.). OpenStreetMap. Retrieved 2026-12-05, from https://www.openstreetmap.org

[^orgmaps]: Organic Maps. (n.d.). Organic Maps — Free, fast, and privacy-focused offline maps. Retrieved 2026-12-05, from https://organicmaps.app

[^orgmapsrepo]: Organic Maps. (n.d.). organicmaps/organicmaps [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/organicmaps/organicmaps

[^osmand]: OsmAnd. (n.d.). OsmAnd — Offline Maps and Navigation. Retrieved 2026-12-05, from https://osmand.net

[^osmandrepo]: OsmAnd. (n.d.). osmandapp/OsmAnd [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/osmandapp/OsmAnd

[^comaps]: CoMaps. (n.d.). CoMaps — Community Maps. Retrieved 2026-12-05, from https://www.comaps.app

[^comapsfork]: CoMaps. (2025, May 12). Announcing CoMaps. Retrieved 2026-12-05, from https://www.comaps.app/news/2025-05-12/3/

[^navit]: Navit. (n.d.). Navit — The Open Source Car Navigation System. Retrieved 2026-12-05, from https://www.navit-project.org

[^navitrepo]: Navit. (n.d.). navit-gps/navit [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/navit-gps/navit

[^puremaps]: Rinigus. (n.d.). Pure Maps. Retrieved 2026-12-05, from https://rinigus.github.io/pure-maps/

[^puremapsrepo]: Rinigus. (n.d.). rinigus/pure-maps [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/rinigus/pure-maps

[^gnomemaps]: GNOME. (n.d.). Maps — GNOME Apps. Retrieved 2026-12-05, from https://apps.gnome.org/Maps/

[^gnomemapsrepo]: GNOME. (n.d.). GNOME/gnome-maps [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/GNOME/gnome-maps

[^mapsme]: Wikipedia. (2026). Maps.me. Retrieved 2026-12-05, from https://en.wikipedia.org/wiki/Maps.me

[^valhalla]: Valhalla. (n.d.). Valhalla Routing Service. Retrieved 2026-12-05, from https://valhalla.github.io/valhalla/

[^valhallarepo]: Valhalla. (n.d.). valhalla/valhalla [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/valhalla/valhalla

[^osrm]: Project OSRM. (n.d.). Open Source Routing Machine. Retrieved 2026-12-05, from http://project-osrm.org/

[^osrmrepo]: Project OSRM. (n.d.). Project-OSRM/osrm-backend [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/Project-OSRM/osrm-backend

[^graphhopper]: GraphHopper. (n.d.). GraphHopper — Open Source Routing. Retrieved 2026-12-05, from https://www.graphhopper.com/open-source/

[^graphhopperrepo]: GraphHopper. (n.d.). graphhopper/graphhopper [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/graphhopper/graphhopper

[^ors]: HeiGIT. (n.d.). OpenRouteService. Retrieved 2026-12-05, from https://openrouteservice.org

[^orsrepo]: HeiGIT. (n.d.). GIScience/openrouteservice [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/GIScience/openrouteservice

[^pgrouting]: pgRouting. (n.d.). pgRouting — Routing Functions for PostgreSQL/PostGIS. Retrieved 2026-12-05, from https://pgrouting.org

[^pgroutingrepo]: pgRouting. (n.d.). pgRouting/pgrouting [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/pgRouting/pgrouting

[^brouter]: BRouter. (n.d.). BRouter — An offline routing engine. Retrieved 2026-12-05, from https://brouter.de

[^brouterrepo]: Abrensch. (n.d.). abrensch/brouter [Source code]. GitHub. Retrieved 2026-12-05, from https://github.com/abrensch/brouter

[^leaflet]: Leaflet. (n.d.). Leaflet — A JavaScript library for interactive maps. Retrieved 2026-12-05, from https://leafletjs.com/

[^openlayers]: OpenLayers. (n.d.). OpenLayers — High-performance, feature-packed library. Retrieved 2026-12-05, from https://openlayers.org/

[^maplibre]: MapLibre. (n.d.). MapLibre GL JS. Retrieved 2026-12-05, from https://maplibre.org/

[^martin]: MapLibre. (n.d.). Martin — Tile server. Retrieved 2026-12-05, from https://maplibre.org/martin/

[^tileservergl]: MapTiler. (n.d.). TileServer GL. Retrieved 2026-12-05, from https://tileserver.readthedocs.io/en/latest/

[^osmtiles]: OpenStreetMap Foundation. (n.d.). Tile usage policy. Retrieved 2026-12-05, from https://operations.osmfoundation.org/policies/tiles/
