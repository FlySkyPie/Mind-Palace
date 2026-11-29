# Grafana 面板元件的趣味與特殊客製化：從外掛生態到自寫面板

> 本報告是一份獨立文件，所有背景知識、名詞定義與引用來源皆收錄於本文之內，讀者無須具備任何先備脈絡即可完整理解。

---

## 摘要

Grafana 是一套開源的視覺化與可觀測性平台，其核心概念是「資料來源（Data Source）→ 查詢（Query）→ 面板（Panel）→ 儀表板（Dashboard）」的組合[^grafana-about]。其中「面板」是實際把資料畫成圖表或元件的容器，而面板的視覺行為由「面板外掛（Panel Plugin）」決定。Grafana 官方內建二十餘種面板（Time series、Stat、Table、Gauge、Canvas、Geomap……），但真正「有趣、特殊、出人意料」的視覺效果，多半來自社群外掛與各種非正規客製手法。

本報告聚焦**面板／元件層級**的客製化，涵蓋七個主題：

1. 趣味與特殊視覺面板外掛（翻牌顯示器、指針鐘、里程表、旋轉指示器等）
2. 圖表類外掛（Apache ECharts、Plotly 家族）
3. 圖解／流程圖類面板（Canvas、Flow Panel、Mermaid、Graphviz）
4. 內建面板的隱藏玩法（Canvas 按鈕與閃爍、Geomap 日夜圖層、XY 氣泡圖等）
5. 完全不寫外掛的視覺小技巧（Field Overrides、Value Mappings 表情符號、自訂單位）
6. CSS／主題／品牌層級的客製（原生主題、白標、CSS 注入、theme.park）
7. 自己動手寫面板外掛（`@grafana/create-plugin`、`PanelPlugin`、`PanelProps`、Grafana Scenes、簽章與上架）

最後提供風險評估與建議的實驗路徑。

---

## 1. 背景：Grafana 的面板與外掛架構

### 1.1 面板外掛是什麼

在 Grafana 中，一個「面板外掛」就是一段前端程式碼，它接收查詢結果（DataFrame）與使用者設定，然後決定要畫出什麼。外掛的進入點是 `src/module.ts`，裡面匯出一個 `PanelPlugin` 實例，並指向一個 React 元件[^panel-plugin-tutorial]。

```mermaid
flowchart LR
    A[Data Source 資料來源] --> B[Query 查詢]
    B --> C[DataFrame 資料框]
    C --> D[Panel Plugin 面板外掛]
    E[Panel Options 使用者設定] --> D
    D --> F[React 元件渲染]
    F --> G[Dashboard 上的視覺結果]
```

### 1.2 外掛的取得途徑

- **官方內建**：隨 Grafana 發行，例如 Canvas、Geomap、State timeline[^grafana-viz-index]。
- **Grafana 官方外掛目錄（Catalog）**：數百個社群與官方外掛，可用 `grafana-cli plugins install <id>` 或 `GF_INSTALL_PLUGINS` 環境變數安裝[^grafana-catalog-panels]。
- **GitHub 直接安裝**：未上架的外掛（多為實驗性）需手動放到 plugins 目錄並調整 `allow_loading_unsigned_plugins`[^grafana-plugin-install]。

---

## 2. 趣味與特殊視覺面板外掛

這一類外掛的共同特色是：它們不是為了「精準分析」，而是為了**氛圍、敘事、一眼看懂狀態**。以下依「趣味程度」排列。

### 2.1 Split Flap Display（復古翻牌顯示器）

`dzaczek-splitflap-panel`，作者 dzaczek，Apache 2.0。模仿機場航班資訊的 Solari 翻牌看板，文字會像真實機械葉片一樣逐格翻轉，並提供時鐘模式、帶物理感的智慧動畫，以及 20 多種主題（Cyberpunk、Matrix、E-Ink、Wood、Glass 等），其中 Matrix 主題帶有數位雨背景動畫。截至 2026-11-27，目錄顯示版本 v2.4.3（2026-10-30），約 482 個啟用實例，GitHub 星數為 0（屬於極新、極小眾但極具特色的外掛）[^splitflap]。

> 這是「把監控儀表板變成機場大廳」最直接的做法。適合放在 NOC 大螢幕上顯示告警訊息、當前值班人員、或倒數計時。

### 2.2 Alpine Clock（指針式鐘錶）

`dzaczek-alpineclock-panel`，作者 dzaczek，Apache 2.0。自稱「史上最宅的 Grafana 時鐘面板」，可從指針幾何、數字、錶圈刻度、子錶盤、分段儀表一路調到透明的機械機芯，共 **274 個可設定選項**、14 種指針輪廓、8 種錶盤形狀，並附 13 套預設儀表板（大笨鐘、中央車站等）。v1.5.4（2026-06-03），約 1,374 個實例[^alpineclock]。

### 2.3 Clock（數位時鐘／倒數）

`grafana-clock-panel`，Grafana Labs 官方，v3.2.5（2026-11-02），約 **284,772** 個啟用實例，GitHub 111 星。顯示目前時間、倒數或正數，支援時區、語系、日期格式與自訂背景[^clock]。

### 2.4 Odometer（機械里程表）

`sameeraswal-odometer-panel`，作者 sameeraswal。把數字以「機械式滾動數字」呈現，像汽車里程表；另有現代數位計數器模式。v1.0.0（2023-11-02），約 1,562 個實例。最後更新較舊，屬於「能用但已停滯」的狀態[^odometer]。

### 2.5 TAVS Spinner（轉速驅動的旋轉指示器）

`tavs-spinner-panel`，由 Team Advanced Visualization Solutions 開發。旋轉速度由指標數值驅動（可視為 RPM），支援 1 至 8 條扇形線段、依閾值變色、反向旋轉、平滑化與 60 FPS 動畫，中央可顯示數值與單位。v1.1.0（2026-11-24），相對活躍但實例數仍少[^tavs-spinner]。

### 2.6 Compass（羅盤）

`oceandatatools-compass-panel`，作者 oceandatatools。把 0 至 360 度的航向資料畫成動畫羅盤，指針可選 Default、Arrow、Ship、Airplane、Helicopter、Underwater Drone、Quadcopter、ROV，或自訂 SVG／PNG，支援真風向／視風向與方位標籤。v2.2.0（2026-09-16），約 1,212 個實例[^compass]。

### 2.7 Radio（黑膠唱片機）

`teuwsenservices-radio-panel`，作者 teuwsen。可點擊的黑膠唱片介面，點下去會播放設定好的電台串流；支援以「星期幾」排定電台、定時覆寫、正在播放的 metadata，以及連續播放。v1.4.0（2026-11-05），約 114 個實例[^radio]。

### 2.8 Traffic Light（紅綠燈）

`heywesty-trafficlight-panel`，作者 heywesty。用 Grafana 閾值把數值對應成綠／黃／紅燈號，支援格狀或單列排版、排序、趨勢色、可反轉燈號與多種燈型。v1.1.0（2026-05-12），約 11,142 個實例[^trafficlight]。

### 2.9 Status Panel（翻卡式狀態卡）

`benjaminfourmaux-status-panel`，作者 Benjamin Fourmaux。每張狀態卡可顯示標題、副標、帶單位的數值，能把多個查詢聚合成一張卡，並具備**翻卡動畫**（像卡牌翻面），可點擊開啟 URL、支援 `{{query_value}}`、`{{time}}`、`{{label:label_name}}` 等變數。v1.1.1（2025-05-29），約 4,522 個實例[^status-panel]。

### 2.10 Polystat（蜂巢狀多指標）

`grafana-polystat-panel`，Grafana Labs 官方，以 D3 繪製六角形（或方、圓）蜂巢格，每格代表一個指標，支援複合指標（取群組中最差狀態）、自動縮放、tooltip、點擊跳轉與閾值。v2.1.16（2026-01-06），約 **186,483** 個啟用實例，是這一類外掛中最普及者[^polystat]。

### 2.11 Word Cloud（文字雲）

`magnesium-wordcloud-panel`，作者 raulsperoni。以詞頻決定字級，繪製文字雲，適合日誌分析或文字型資料。v1.2.11（2023-12-14），約 11,028 個實例，**已停止維護並公開徵求接手者**[^wordcloud]。

### 2.12 QR Code（動態二維條碼）

`betatech-qrcode-panel`，作者 betatech，MIT。把任意字串畫成 QR code，支援變數內插，因此可以動態產生指向當前時間範圍或當前告警內容的連結。v1.0.0（2024-09-20），約 1,128 個實例[^qrcode]。

### 2.13 Astro Theme（太空任務控制台主題）

`rocketcom-astrotheme-panel`，作者 rocketcom。套用 Astro UXDS 設計系統（符合 MIL-STD 1472 軍規人因標準），包含機密等級橫幅（Top Secret／Secret 等）、明暗切換與選用時鐘，讓儀表板看起來像太空任務控制台。v1.1.1（2025-03-26），約 5,760 個實例[^astrotheme]。

### 2.14 影像／影片／疊圖類

| 外掛 ID | 用途 | 版本（日期） | 實例數 |
|---|---|---|---|
| `dalvany-image-panel` | 依資料動態組合圖片 URL，支援輪播、暫停、疊加指示燈 | v5.0.0（2026-03-04） | 約 14,390[^dalvany] |
| `innius-video-panel` | 以 URL／YouTube ID／iFrame 嵌入影片，支援自動播放與循環 | v1.0.7（2023-04-14） | 約 10,874[^video] |
| `larona-epict-panel` | 在圖片上任意座標疊加即時指標框，支援閾值變色、閃爍、球體與符號庫 | v2.0.6（2023-04-21） | 約 31,143[^epict] |
| `flaminggoat-maptrack3d-panel` | 在 3D 地球上追蹤 GPS 點，可與其他面板同步時間 | v0.1.9（2021-08-03） | 約 3,832[^maptrack3d] |

### 2.15 已棄用但仍具啟發性者

- `citilogics-geoloop-panel`：把 GeoJSON 與時間序列結合，**在時間軸上循環播放地理特徵的變化**（例如城市降雨分布隨時間演進）。v1.1.2（2024-01-19），已棄用[^geoloop]。
- `grafana-toolbox/grafanimate`：並非面板外掛，而是一支 Python CLI，會**操縱儀表板時間範圍並連續截圖**，產出動畫 GIF 或影片，可用來製作「資料的時間流逝影片」。約 61 星[^grafanimate]。

---

## 3. 圖表類外掛：把整套繪圖函式庫搬進面板

### 3.1 Business Charts（Apache ECharts）

外掛 ID 為 `volkovlabs-echarts-panel`，在官方目錄中的名稱為 **Business Charts**。它把 Apache ECharts 5.5.1 整包嵌進 Grafana，因此理論上「ECharts 能畫的都能畫」[^echarts-catalog]。

核心能力：

- **Monaco 程式碼編輯器**：直接寫 JavaScript／JSON，對參數與變數提供自動完成。
- **視覺化編輯器（Beta）**：免寫程式，把 DataFrame 對應到 ECharts 選項，支援 Line、Bar、Radar、Sunburst、Boxplot、Scatter。
- **渲染器可選**：SVG（清晰）或 Canvas（大資料量較快）。
- **地圖**：內建美國與世界 GeoJSON，並可整合百度、高德、Google Maps（需 API key）。
- **擴充模組**：ECharts-GL（3D、WebGL、地球儀）、ecStat（統計與資料探勘）、Liquid Fill Chart（液體填充儀表）、Wordcloud（文字雲）。
- **即時更新**：支援串流資料來源與 Grafana Live。
- 官方提供超過 100 個現成範例[^echarts-examples]。

在自訂程式碼中可用的 `context` 物件包含 `context.echarts`（ECharts 本體）、`context.ecStat`、`context.panel.data`（Grafana 面板資料）、`context.panel.chart`（ECharts 實例）、`context.grafana.theme`、`context.grafana.locationService`、`context.grafana.eventBus`、`context.grafana.replaceVariables()`、`context.grafana.notifySuccess/notifyError()`、`context.grafana.refresh()` 等[^echarts-charts-function]。

```javascript
// Business Charts 的典型寫法：回傳一個 ECharts option 物件
return {
  dataset: context.editor.dataset,
  series: context.editor.series,
  xAxis: { type: "category" },
  yAxis: { type: "value" },
};
```

**版本與維護狀態的重要變化**：原開發者 Volkov Labs 已於 2025-09-26 停止營運，`VolkovLabs/business-charts`（約 178 星）已封存為唯讀；維護權移交 Grafana Labs，新倉庫 `grafana/business-charts` 約 15 星，最新版本 7.3.0（2026-11-03），需要 Grafana ≥ 12.3.0[^echarts-github][^volkovlabs-ceased]。

### 3.2 Plotly 家族

Plotly.js 支援 3D 散點、等高線、地毯圖、桑基圖、平行座標等進階圖型，因此「Plotly 面板」是另一條自由度極高的路線。

| 外掛 ID | 作者 | 特點 | 版本（日期） | 實例數 |
|---|---|---|---|---|
| `ae3e-plotly-panel` | ae3e | 以 JSON 提供 data／layout／config，並可用 JavaScript 前處理資料 | v0.5.0（2021-09-16） | 約 32,544[^ae3e-plotly] |
| `nline-plotlyjs-panel` | nLine | 拆成 allData／data／layout／config／frames 五個可分別設定的元件，支援 YAML、明暗主題、事件處理與高解析度匯出 | v1.8.1（2024-10-01） | 約 12,240[^nline-plotly] |
| `NatelEnergy/grafana-plotly-panel` | NatelEnergy | 最早的 Plotly 面板，支援 3D 散點與依資料決定標記大小 | v0.0.6 | 約 146 星[^natel-plotly] |

### 3.3 bilibala ECharts

`Billiballa/bilibala-echarts-panel`，約 145 星，支援 echarts-wordcloud、echarts-liquidfill 與 echarts-GL（3D／WebGL），可在面板內以程式碼編輯器設定 ECharts 選項，並支援以 JSON 檔註冊自訂地圖。相容 Grafana ≥ 6.3.0，屬舊世代方案[^bilibala]。

---

## 4. 圖解與流程圖類面板

### 4.1 Canvas（內建，最強的自訂畫布）

Canvas 是 Grafana 內建面板中最自由的一種：它同時是「繪圖工具」與「資料綁定引擎」。可用元素包括基本圖形（矩形、橢圓、三角形、雲、平行四邊形）、指標數值、文字、圖示、**Server 元素**（伺服器／資料庫／終端機）與**按鈕**[^canvas-docs]。

值得注意的特殊玩法：

- **Server 元素的「燈泡閃爍頻率」可由資料驅動**：狀態越糟，指示燈閃得越快。
- **自訂 SVG 圖示**：圖示元素可填入 SVG 的 URL，因此公司 logo、網路設備形狀都能直接用。
- **連線可做動畫**：連線的顏色、粗細、圓角可綁定資料，箭頭方向（正向／反向／雙向／無）也能由數值正負決定；線型可為實線、虛線、點線。這讓 Canvas 能畫出「有流向感的系統架構圖」。
- **按鈕可發 HTTP 請求**：支援 GET／POST／PUT，可設定 payload、Content-Type、headers、query params 與成功訊息，並可在 URL、參數、header、payload 中內插樣板變數。這讓 Grafana 從「唯讀儀表板」變成「可雙向操作的控制台」[^canvas-docs]。
- **幾乎所有元素都支援 data link**，並可開啟「One click」模式，單擊即跳轉或觸發動作[^canvas-links]。
- **實驗性元素**：風力發電機、無人機（上視／前視／側視）。
- **實驗性功能開關 `canvasPanelPanZoom`**：提供無限畫布平移與縮放，適合超大型基礎設施圖。

### 4.2 FlowCharting（draw.io 整合，已棄用）

`agenty-flowcharting-panel`，作者 Arnaud Genty，約 1,000 星、152 個 fork、1,218 次提交。它把 **draw.io（diagrams.net）** 編輯器嵌進 Grafana，因此可以直接使用 draw.io 全部圖庫（Kubernetes、AWS、Azure、GCP、Terraform、BPMN、樓層平面、UML）。支援以「when／what／how」規則引擎把查詢結果綁到圖形上，並可做形狀變換、尺寸、透明度、旋轉、翻轉、隱藏、閃爍，以及箭頭上的流動動畫（實驗性）；tooltip 內可嵌迷你折線圖或直方圖[^flowcharting]。

**但它已於官方目錄標記為 deprecated**，原因是未維護且依賴 AngularJS，而 Grafana 自 10 版起移除 AngularJS 支援。目錄頁明確建議改用 Canvas[^flowcharting-deprecated]。最後的正式 GitHub release 為 0.9.0（2020-05-31），目錄上最新為 0.9.1。

### 4.3 Flow Panel（現代化的 SVG 流程圖）

`andrewbmchugh-flow-panel`，作者 Andrew McHugh，需要 Grafana ≥ 10.0.0。以 SVG 疊加指標資料於 draw.io 製作的圖上，支援連接線流動動畫、填充水位、標籤顏色／填色／描邊由資料驅動、螺紋高亮、可點擊連結、以 mathjs 公式驅動任意 SVG 屬性（旋轉、縮放），以及可拖動的時間滑桿來回看歷史狀態。v1.20.1（2025-12-15），約 15,999 個啟用實例，是 FlowCharting 的實質接班人[^flow-panel]。

### 4.4 Diagram Panel（Mermaid.js）

`jdbranham-diagram-panel`，作者 Jeremy Branham。以 **Mermaid 語法**直接寫流程圖、循序圖、甘特圖，指標會對應到節點並以顏色表示狀態，支援複合指標、欄位覆寫、自訂 CSS 主題與值／範圍對文字對應。v1.10.4（2024-04-22），需要 Grafana ≥ 9.0.9[^diagram-panel]。

### 4.5 Graphviz Panel（Grafana 官方，Private Preview）

`grafana-graphviz-panel`，Grafana Labs 出品，約 13 星，使用 Graphviz DOT 語言描述圖，支援 Builder（免寫程式）／Code（DOT 語法）／Query（由資料來源回傳 DOT）三種輸入模式，可對節點與邊做覆寫（依欄位著色、標籤樣板、閾值），並支援 tooltip、data link 與多種佈局引擎（dot、neato、fdp、circo）。版本 0.0.7（2026-08），需 Grafana ≥ 12.3.0，**目前為 Private Preview，不建議用於生產環境**[^graphviz]。

### 4.6 圖解類面板選擇建議

```mermaid
flowchart TD
    Q1{圖要手繪還是用程式描述?}
    Q1 -->|手繪、拖放| A1[Canvas 內建]
    Q1 -->|程式描述| Q2{偏好哪種語法?}
    Q2 -->|Mermaid| A2[jdbranham-diagram-panel]
    Q2 -->|Graphviz DOT| A3[grafana-graphviz-panel<br/>Private Preview]
    Q2 -->|draw.io XML| A4[andrewbmchugh-flow-panel]
    A1 --> Q3{需要點擊觸發 HTTP 請求?}
    Q3 -->|是| A5[Canvas 按鈕元素]
    Q3 -->|否| A6[Canvas 圖形與連線動畫]
```

---

## 5. 內建面板的隱藏玩法

即使不安裝任何外掛，內建面板也有大量「有趣但少人用」的設定。

### 5.1 Canvas

見 4.1 節。最值得一提的三件事：**燈泡閃爍頻率可綁資料**、**連線可做流動動畫**、**按鈕可發 HTTP 請求**[^canvas-docs]。

### 5.2 Geomap

Geomap 的圖層分為資料圖層（Markers、Heatmap、GeoJSON、Night/Day、Route、Photos、Network、Icon at last point（Alpha）、Dynamic GeoJSON（Alpha））與底圖圖層（OpenStreetMap、CARTO、ArcGIS MapServer、XYZ Tile、MapLibre／Mapbox Style）[^geomap-docs]。

特殊玩法：

- **Night / Day 圖層**：依當前時間範圍在圖上疊出晝夜分界，可設定由 From 或 To 時間端點驅動、夜區顏色、太陽圖示開關與不透明度。很適合顯示「此刻哪些機房正在夜間時段」。
- **Photos 圖層**：在資料點上直接渲染圖片（URL 或 Base64），可設定方形／圓形／錨定／對開等框型與裁切、陰影、邊框、圓角。想像地圖上直接顯示監視器縮圖。
- **Route 圖層**：把資料點連成路徑並加上前向／反向箭頭，適合車隊追蹤。
- **實驗性圖層**：設定環境變數 `GF_PANELS_ENABLE_ALPHA=true` 後可使用「Icon at last point」（只在最新資料點畫圖示）與「Dynamic GeoJSON」（依查詢結果動態調整 GeoJSON 區域的顏色與不透明度）。
- **跨地圖同步視圖**：可讓同一儀表板上的多張 Geomap 一起平移縮放。
- **把視圖範圍存進儀表板變數**：用可見範圍動態查詢資料。

### 5.3 State Timeline 與 Status History

State Timeline 會**合併連續相同值**，Status History 則**不合併**，每個資料點都有獨立方格。兩者都支援「顯示數值（Auto／Always／Never）」、「列高」、「分頁」、「連線 null 值」與「依閾值斷開」等設定[^state-timeline][^status-history]。

有趣之處在於 Status History 同時具備**列高**與**欄寬**兩個維度（0 至 1），把兩者都調到極端會得到像素畫般的疏密質感；State Timeline 則適合把時間序列資料加上閾值後轉成「彩色色帶」，用顏色而非線條講狀態故事。

### 5.4 XY Chart（氣泡圖）

XY Chart 的點形狀可為圓或方，點大小可 1 至 100 像素或**由 Size 欄位驅動**（即氣泡圖），顏色可由 Color 欄位驅動。因此「X 軸 + Y 軸 + 大小 + 顏色」可以在一張圖裡塞進四個維度[^xy-chart]。

### 5.5 Trend 與 Histogram

- **Trend**：本質是給非時間序列 X 軸用的 Time series。把 **Gradient mode 設為 Scheme**、Color scheme 設為「From thresholds (by value)」，折線會隨穿越閾值而漸層變色[^trend-docs]。
- **Histogram**：支援 **Bucket offset**，可把分箱窗口平移（例如 bucket size 5、offset 2 會讓分箱從 0-5、5-10 變成 2-7、7-12），用來對齊領域中的自然邊界；也可「Combine series」把所有序列合併成單一直方圖再搭配堆疊[^histogram-docs]。

---

## 6. 不寫外掛的視覺小技巧

### 6.1 Field Overrides（欄位覆寫）

覆寫（Override）讓你針對特定欄位或序列改寫視覺設定，匹配器有五種：Fields with name、Fields with name matching regex、Fields with type、Fields returned by query、Fields with values[^overrides-docs]。

實用招數：

- **每個欄位各自一組閾值**：新增覆寫屬性 → Thresholds，即可讓 CPU 在 80 變紅、記憶體在 90 才變紅。
- **用變數動態命名**：Display name 填 `${__field.name}`、`${__field.labels}` 或 `${__field.labels.X}`，讓欄位名稱隨標籤變動。

### 6.2 Value Mappings 加表情符號

值對應（Value mapping）有四種：Value（單一值）、Range（範圍）、Regex（正則）、Special（null／NaN／true／false）[^value-mappings-docs]。

**最受歡迎的招數是把 Unicode 表情符號貼進 Display text 欄位**：例如把 `1` 對應成 `"UP ✅"`（綠）、`0` 對應成 `"DOWN ❌"`（紅），或把範圍 `0-50` 對應成 `"❄️ Cold"`、`51-100` 對應成 `"🔥 Hot"`。Grafana 本身沒有表情符號選擇器，必須從 Unicode 官方表情符號表複製貼上[^emoji-reddit]。注意：值對應會**繞過單位格式化**，且在單位之後才套用。

此外，**Canvas 是唯一可以在值對應中指定「圖示」的面板**，因此可以把某個數值直接對應成某個內建圖示[^canvas-docs]。

### 6.3 自訂單位（含把表情符號當單位）

標準選項中的 Unit 欄位支援特殊語法[^standard-options-docs]：

| 語法 | 說明 | 範例 |
|---|---|---|
| `suffix:<文字>` | 值之後附加單位 | `suffix:🐢` → `42 🐢` |
| `prefix:<文字>` | 值之前加上單位 | `prefix:$` → `$42` |
| `si:<base scale><unit>` | 自訂 SI 單位並自動縮放 | `si: mF` → 毫法拉 |
| `count:<unit>` | 自訂計數單位 | `count:bottles` |
| `currency:<unit>` | 自訂貨幣 | `currency:Gems` |
| `currency:financial:<unit>` | 完整格式（不做 K／M 縮寫） | `currency:financial:$` → `500,555` |
| `currency:financial:<unit>:suffix` | 貨幣放在值之後 | `currency:financial:€:suffix` → `500,555€` |
| `time:<format>` | 自訂日期時間格式 | `time:YYYY-MM-DD` |

**關鍵招數**：直接在 Unit 下拉選單中貼上原生表情符號，會出現 `Custom: <emoji>` 選項，於是每個數值後面都會跟著該表情符號。常見創意用法包括 `suffix:🐢`（慢速指標）、`suffix:🚀`、`suffix:🔥`、`suffix:❤️`（生命值）、`prefix:💰`。另一個實務重點：若使用內建的 `seconds` 或 `bytes`，Grafana 會自動加上 kB／MB／GB 前綴；若用 `suffix:` 自訂單位則**不會自動縮放**，這正是某些場合想要的行為[^stackoverflow-unit]。

### 6.4 閾值（Thresholds）

預設為 Absolute 模式（Base 綠、80 紅），可切換為 Percentage，並可設定顯示方式為 Off、Lines、Lines (dashed)、Filled regions、Filled regions and lines[^thresholds-docs]。閾值影響的層面依面板而異：Stat 影響背景或文字色（Color mode 選 Background 時整格變色，視覺衝擊最強）、Time series 影響格線與區域填色、Gauge 影響指針與刻度標記、Table 影響儲存格文字或底色、State timeline 影響色帶。

### 6.5 Text 面板的 HTML／SVG 玩法

Text 面板有三種模式：Markdown、HTML、Code[^text-panel-docs]。

- **HTML 模式**預設會消毒（sanitize），但 `<style>` 區塊可以生效，`<script>` 會被移除，除非在 `grafana.ini` 設定 `[panels] disable_sanitize_html = true`（或環境變數 `GF_PANELS_DISABLE_SANITIZE_HTML=true`）。
- **可直接貼上 `<svg>`**：畫自訂圖示、地圖、儀表，並以 CSS 上色；變數 `${variable_name}` 在 HTML 模式會被內插，所以圖可以隨變數改變。
- 若需要「隨指標變化的 HTML／SVG 圖形」，可考慮 `gapit-htmlgraphics-panel` 外掛，它允許在 HTML／SVG 中嵌入 `${query_id}` 等變數並以 JavaScript 反應資料[^gapit]。

**安全警告**：`disable_sanitize_html = true` 會關閉全部 HTML 消毒，任何能編輯儀表板的人都能執行任意 JavaScript。Azure Managed Grafana 基於安全理由不支援此設定[^text-panel-docs]。

---

## 7. CSS、主題與品牌層級的客製

### 7.1 Grafana 原生主題（12 版起）

Grafana 12 於 2025 年 4 月推出實驗性主題：**Sapphire Dusk、Tron、Gilded Grove、Gloom、Desert Bloom**，可從使用者選單的 Change theme 抽屜切換。啟用方式為在 `grafana.ini` 設定 `[feature_toggles] enable = grafanaThemes`，或環境變數 `GF_FEATURE_TOGGLES_ENABLE=grafanaThemes`[^themes-blog]。

這些主題是**純 CSS 覆寫**，改變的是顏色變數，不會動到版面或元件結構。

伺服器層級的預設主題則由 `[users] default_theme = dark`（或 `light`）決定，且可在組織、團隊、個人層級覆蓋，層級越低優先序越高[^org-preferences]。

另外，嵌入面板或儀表板時可用 URL 參數強制主題：`?theme=light`，但只接受 `dark` 與 `light`，不支援自訂主題名稱[^panel-options-docs]。

### 7.2 白標（White labeling，Enterprise）

Grafana Enterprise 提供 `[white_labeling]` 設定區段，可替換 logo、標題、連結與背景圖，例如 `app_title`、`login_logo`、`login_background`、`fav_icon`、`footer_links` 等，不需要任何 CSS 手法[^custom-branding]。公開／共享儀表板另有 `[white_labeling.public_dashboards]` 子區段。

### 7.3 用 Text 面板注入 CSS

最常見的「非正規」做法，是在儀表板頂端放一個 Text 面板、設為 HTML 模式，寫入 `<style>` 區塊[^custom-themes-community]。因為 CSS 存在儀表板本身，**升級 Grafana 後仍會保留**，除非未來版本改了 class 名稱。

```html
<style>
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600&display=swap');

  .panel-container {
    border: 1px solid #0f3460;
    border-radius: 8px;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.3);
  }
  .panel-title { color: #e94560; font-weight: 600; }
  body, .panel-container { font-family: 'Inter', sans-serif; }
</style>
```

要讓這個面板「隱形」，可設為透明背景、清空標題、把高度縮到最小並移到儀表板底部。

常見可用的選擇器（依 DOM 結構與社群文件）：`.dashboard-container`、`.panel-container`、`.panel-title`、`.panel-content`、`.react-grid-layout`，以及以屬性定位的 `.panel-container[data-panelid="5"]`[^custom-themes-community]。

### 7.4 Boom Theme（已棄用）

`yesoreyeram-boomtheme-panel` 曾是提供「儀表板層級主題切換器 + 自訂 CSS」的熱門外掛，支援外部樣式表 URL 與行內 CSS 覆寫，且不需重啟 Grafana。作者已於 2026 年 5 月封存倉庫，README 說明理由是「Grafana 現在已有原生主題，是時候棄用了」[^boom-theme]。

### 7.5 theme.park

`theme.park` 提供現成的 Grafana CSS 主題（Aquamarine、Hotline、Dark、Space-gray、Plex 等），可透過反向代理注入、Stylus 瀏覽器擴充套件，或（歷史上）Boom Theme 的外部樣式表 URL 載入[^theme-park]。

### 7.6 高風險手法

- **直接編輯 `/usr/share/grafana/public/build/grafana.dark.*.css`**：每次 Grafana 升級都會被覆寫，不可持續[^custom-themes-community]。
- **修改 `index.html` 注入樣式表**：例如 `Tom-Hirschberger/grafana-custom-css` 專案會改寫 `index.html` 並以 systemd 服務在每次重開機後重新套用，作者自稱「這是個醜陋的 hack，未來版本可能可用也可能不可用」[^custom-css-repo]。
- **用 CSS `@layer` 包住 Grafana 的建置後 CSS**：把整個 Grafana CSS 包進 `@layer grafana { ... }` 以降低其優先序。Grafana 官方對此的回應是：外掛平台從不支援把其他 UI 函式庫的程式碼優先於 Grafana 核心，建議使用 `@grafana/ui` 元件與 `@emotion/css`，若必須用其他函式庫則應把樣式隔離在一個根 class 之下[^layer-issue]。

### 7.7 面板外框（Panel Chrome）

- **移除內距**：在自訂外掛中以 `new PanelPlugin(MyPanel).setNoPadding()` 移除預設 8px 內距；UI 上沒有對應選項，只能用程式或 CSS 達成[^panel-plugin-source]。
- **隱藏標題**：CSS `.panel-title { display: none; }`，或在外掛中自行提供 `showTitle` 選項[^hide-title-discussion]。
- **隱藏整個面板標頭**（含檢視／編輯／分享選單）：可用 JavaScript 把 `.panel-header` 設為 `display: none`，但需開啟 `disable_sanitize_html`[^hide-header-tutorial]。Grafana 開發者本身也會用 CSS 手法隱藏 PanelChrome 元素，例如 `[data-testid="panel-header-hover-widget"] { display: none; }`[^chrome-issue]。

### 7.8 手法風險對照

| 手法 | 作用範圍 | 升級後保留 | 安全風險 | 複雜度 |
|---|---|---|---|---|
| Text 面板 `<style>` | 單一儀表板 | 是 | 低 | 低 |
| Text 面板 JS（`disable_sanitize_html`） | 單一儀表板 | 是 | **高** | 低 |
| Boom Theme（已棄用） | 單一儀表板 | 是 | 低 | 中 |
| `[white_labeling]`（Enterprise） | 全域 | 是 | 無 | 低 |
| 修改 `index.html` | 全域 | 是（需 systemd） | 中 | 高 |
| 直接改 Grafana 建置 CSS | 全域 | **否** | 低 | 低 |
| `@layer` 包裝 | 全域 | **否** | 低 | 中 |
| theme.park（反向代理） | 工作階段／全域 | 是（由代理） | 低 | 中 |
| `?theme=light/dark` | 單次嵌入 | 是（存在 URL） | 無 | 低 |

---

## 8. 自己寫一個面板外掛

### 8.1 起手式：`@grafana/create-plugin`

官方建議以 `npx @grafana/create-plugin@latest` 產生專案骨架（2026-11 時最新版 v7.8.0），在提示中選擇 **panel** 類型。骨架內容包含：以 Vite／ESBuild 為基礎的建置流程（已不再使用 webpack）、Docker Compose 開發環境（Grafana + 外掛熱重載）、預先配置好的 ESLint／Prettier／Jest／Cypress 或 Playwright、可選的 Go 後端骨架，以及 `plugin.json`、`src/module.ts`、`src/components/SimplePanel.tsx` 等檔案[^create-plugin]。

前置需求：Grafana ≥ 10.0、Node.js LTS、Docker，若要做 Go 後端則需 Mage。工具鏈官方支援 npm ≥ 10、pnpm ≥ 10、yarn ≥ 4[^plugin-tools]。

```bash
npx @grafana/create-plugin@latest
cd <org>-<plugin>-panel
npm install
npm run dev         # 監看模式
docker compose up   # 在 localhost:3000 啟動 Grafana
```

### 8.2 `PanelPlugin`：註冊外掛

```ts
import { PanelPlugin } from '@grafana/data';
import { SimplePanel } from './components/SimplePanel';
import { SimpleOptions } from './types';

export const plugin = new PanelPlugin<SimpleOptions>(SimplePanel)
  .setPanelOptions((builder) => {
    builder.addRadio({
      path: 'color',
      name: 'Circle color',
      defaultValue: 'red',
      settings: {
        options: [
          { value: 'red', label: 'Red' },
          { value: 'green', label: 'Green' },
        ],
      },
    });
  })
  .useFieldConfig()
  .setDataSupport({ annotations: true })
  .setMigrationHandler((panel) => { /* 選項結構變更時的遷移 */ })
  .setFitContentSupport()
  .setScreenshotImage(async ({ element, format }) => { /* 自訂截圖（alpha） */ });
```

常用的鏈式方法包括[^panel-plugin-source]：

| 方法 | 用途 |
|---|---|
| `setPanelOptions(builder)` | 註冊面板編輯器側邊欄的設定項目 |
| `useFieldConfig(config)` | 啟用標準欄位設定（min／max／unit 等）與自訂欄位編輯器 |
| `setMigrationHandler(handler)` | 選項結構變更時遷移已儲存設定 |
| `setPanelChangeHandler(handler)` | 處理視覺化型別切換（例如 Angular 轉 React） |
| `setSuggestionsSupplier(supplier)` | 註冊建議，讓面板出現在 Grafana 的挑選器中 |
| `setDataSupport(support)` | 訂閱標註（annotation）與告警狀態資料 |
| `setFitContentSupport()` | 宣告面板支援內容自適應高度 |
| `setScreenshotImage(handler)` | 自訂截圖擷取（alpha，適合 canvas／WebGL） |
| `setSystemTransformations(supplier)` | 註冊唯讀的前置／後置轉換（alpha） |
| `setQuickEdits(supplier)` | 在檢視模式的側邊面板提供常用選項快速開關（alpha） |
| `setNoPadding()` | 移除面板預設內距 |

### 8.3 `PanelProps`：面板元件介面

面板本體是一個 React 函式元件，接收 `PanelProps`[^panel-props-source]：

```ts
import { PanelProps } from '@grafana/data';

interface Props extends PanelProps<SimpleOptions> {}

export const SimplePanel: React.FC<Props> = ({
  options, data, width, height, fieldConfig,
  replaceVariables, timeRange, onChangeTimeRange, eventBus,
}) => { /* ... */ };
```

| 屬性 | 說明 |
|---|---|
| `data: PanelData` | 查詢結果、時間範圍、載入狀態 |
| `options: TOptions` | 你的自訂選項 |
| `width` / `height` | 面板像素尺寸 |
| `fieldConfig: FieldConfigSource` | 欄位層級的預設值與覆寫 |
| `replaceVariables(str)` | 內插儀表板樣板變數 |
| `timeRange` / `onChangeTimeRange` | 讀取與修改儀表板時間範圍 |
| `eventBus: EventBus` | 訂閱 Grafana 事件 |
| `renderCounter` | 每次重繪遞增 |
| `id` | 面板 ID |

### 8.4 讀取資料：DataFrame

所有查詢結果透過 `data.series`（`DataFrame[]`）抵達[^read-data]：

```ts
const timeField = frame.fields.find((f) => f.type === FieldType.time);
const valueField = frame.fields.find((f) => f.type === FieldType.number);
const lastValue = valueField?.values[valueField.values.length - 1];

// 逐列存取
const view = new DataFrameView(frame);
view.forEach((row) => console.log(row[options.xField]));

// 套用欄位顯示設定（顏色、後綴等）
const displayValue = valueField.display!(value);
```

關鍵型別：`DataFrame` 為 `{ name, fields: Field[], length }`；`Field` 為 `{ name, type: FieldType, values, config, display? }`；`FieldType` 包含 `time`、`number`、`string`、`boolean`、`geo`、`frame` 等；`PanelData` 為 `{ series, state, timeRange, annotations?, ... }`[^data-frames]。

### 8.5 自訂選項編輯器

除了內建的 `.addRadio()`、`.addSelect()`、`.addTextInput()` 等，還能用 `.addCustomEditor()` 掛上完全自製的 React 編輯器[^custom-editors]：

```tsx
import { StandardEditorProps } from '@grafana/data';
import { Button } from '@grafana/ui';

export const SimpleEditor = ({ value, onChange }: StandardEditorProps<boolean>) => (
  <Button onClick={() => onChange(!value)}>{value ? 'Disable' : 'Enable'}</Button>
);
```

```ts
builder.addCustomEditor({
  id: 'label',
  path: 'label',
  name: 'Label',
  editor: SimpleEditor,
  settings: { from: 1, to: 10 }, // 在編輯器中以 item.settings 取得
});
```

編輯器也能取得 `context.data`（查詢結果），因此可以依實際回傳的欄位動態產生下拉選單。

### 8.6 Grafana Scenes

`@grafana/scenes` 是另一套 SDK，用於在 **App 外掛**內建立互動式、動態的儀表板，而非單一面板外掛；但若你要做的是「一個 App 內含多個自訂面板」，它就很相關。最新版本 8.16.1（2026-11），GitHub 約 206 星[^scenes]。

```ts
import { EmbeddedScene, SceneFlexLayout, SceneFlexItem, PanelBuilders } from '@grafana/scenes';

export function getScene() {
  return new EmbeddedScene({
    body: new SceneFlexLayout({
      children: [
        new SceneFlexItem({
          body: PanelBuilders.text().setTitle('Hello').setOption('content', 'Hello world!').build(),
        }),
      ],
    }),
  });
}
```

### 8.7 主題：`GrafanaTheme2` 與 `useStyles2`

寫外掛時務必使用主題 token 而非硬編碼數值，這樣才能自動支援 Grafana 的視覺設計更新[^visual-design-refresh]：

```tsx
import { css } from '@emotion/css';
import { GrafanaTheme2 } from '@grafana/data';
import { useStyles2 } from '@grafana/ui';

const getStyles = (theme: GrafanaTheme2) => ({
  container: css({
    background: theme.colors.background.primary,
    borderRadius: theme.shape.radius.lg,
    padding: theme.spacing(2),
    border: `1px solid ${theme.colors.border.medium}`,
  }),
  value: css({
    color: theme.colors.text.primary,
    fontSize: theme.typography.h4.fontSize,
    fontWeight: theme.typography.h4.fontWeight,
  }),
});

export function MyPanel() {
  const styles = useStyles2(getStyles);
  return <div className={styles.container}>...</div>;
}
```

常用 token 分區包括：背景（`theme.colors.background.primary/.secondary/.page`）、文字（`theme.colors.text.primary/.secondary/.disabled`）、邊框（`theme.colors.border.weak/.medium/.strong`）、圓角（`theme.shape.radius.sm/.md/.lg`）、主色與強調色（`theme.colors.primary.main`、`theme.colors.accent.main`）、間距（`theme.spacing(n)`）、字體（`theme.typography.body/.h1~.h4`）、視覺化色（`theme.visualization.getColorByName('green')`）與旗標（`theme.flags.visualDesignRefresh`）[^themes-style-guide]。

**視覺設計更新（2026 年 10 月）**：以功能開關 `grafana.visualDesignRefresh = true` 啟用，包含單一頁面背景、更圓潤的 UI、收斂的橘色強調色與調整過的按鈕／表單尺寸。使用 `@grafana/ui` 元件與主題 token 的外掛會自動跟上[^visual-design-refresh]。

### 8.8 簽章與上架

Grafana 要求外掛必須簽章後才能載入（開發模式除外）。簽章工具為 `@grafana/sign-plugin`（v4 起需 Node.js 24.15.0 以上）[^sign-plugin]：

```bash
export GRAFANA_ACCESS_POLICY_TOKEN=<token>   # 於 Grafana Cloud > My Account > Security > Access Policies 建立
npm run sign                                  # 公開外掛（需先通過審查）
npm run sign -- --rootUrls https://example.com/grafana   # 私有外掛
```

簽章會產生 `MANIFEST.txt`，內含所有 dist 檔案的 SHA256 校驗值與 PGP 簽章。簽章層級分為 Community（免費公開）、Commercial（公司免費／付費）、**Marketplace（2026 年 10 月新增，可透過 Grafana 市集販售付費外掛，採分潤模式）** 與 Private（組織內部使用）[^signature-levels][^marketplace-ga]。

上架流程為：打包成 ZIP → 在 Grafana Cloud 的 My Plugins 選擇 Submit New Plugin → 上傳 ZIP（或提供 URL）、原始碼與測試說明 → Grafana 外掛團隊進行自動驗證、人工程式碼審查（安全性與品質）與功能測試[^publish-plugin]。

---

## 9. 批判性反思與風險

在閱讀上述資料時，必須留意幾件事：

1. **官方目錄的「已棄用」標記可信度高，但社群外掛的活躍度數字會誤導。** 例如 FlowCharting 有約 1,000 星，卻已因 AngularJS 依賴而被官方標記棄用[^flowcharting-deprecated]；反之 Split Flap 星數為 0，但目錄顯示 2026-10 才剛更新[^splitflap]。**星數不是維護狀態的好指標，最後更新日期與官方棄用標記才是。**

2. **2025-09-26 是一個關鍵分水嶺。** Volkov Labs 停止營運後，其整個 Business Suite（含最受歡迎的 Business Charts、Business Text、Business Forms 等）轉由 Grafana Labs 接手，倉庫搬遷且星數重新累積（例如 business-charts 從 178 星變成 15 星的 `grafana/business-charts`）。這代表**舊教學文與舊星數資料在 2025 年 9 月之後可能已過時**[^volkovlabs-ceased][^echarts-github]。

3. **CSS 注入類手法本質上是對私有 DOM 結構的依賴。** Grafana 官方在 `@layer` 議題上的回應明確表示不支援把外部樣式優先於核心樣式，並建議使用 `@grafana/ui` 與 `@emotion/css`[^layer-issue]。因此所有依賴 `.panel-container`、`data-panelid` 等選擇器的手法，都可能在未來版本失效。

4. **`disable_sanitize_html` 是一個真實的安全風險，不是理論風險。** 開啟後任何能編輯儀表板的人都能執行任意 JavaScript；官方文件本身即標註此警告，Azure Managed Grafana 直接不支援[^text-panel-docs]。

5. **部分外掛的「實例數」統計可能只反映自願回報的安裝。** 例如 Business Charts 在某些來源顯示「2 個實例」，但官方目錄的下載量達數百萬，兩者差距極大，說明實例數欄位並非可靠的普及度指標[^echarts-catalog]。

6. **本報告中數個外掛的更新日期落在 2026 年 10 月至 11 月（例如 Split Flap 的 v2.4.3、TAVS Spinner 的 v1.1.0、Clock 的 v3.2.5、Business Charts 的 v7.3.0），代表 Grafana 外掛生態在 2026 年底仍相當活躍；但同時也有多個曾受歡迎的外掛停滯於 2021 至 2023 年（ae3e Plotly、Word Cloud、Odometer、MapTrack3D），採用前應先確認維護狀態。**

---

## 10. 建議的實驗路徑

若想在最短時間內體驗「有趣的面板客製」，建議依下列順序進行，每一步都能獨立看到成果：

```mermaid
flowchart LR
    S1["1. 零成本暖身<br/>Value Mapping 貼 ✅❌<br/>Unit 填 suffix:🐢"] --> S2["2. 不用外掛的視覺改造<br/>Field Overrides 分欄閾值<br/>Text 面板注入 CSS"]
    S2 --> S3["3. 裝趣味外掛<br/>Split Flap / Traffic Light<br/>Polystat"]
    S3 --> S4["4. 裝繪圖外掛<br/>Business Charts (ECharts)<br/>nline-plotlyjs-panel"]
    S4 --> S5["5. 玩 Canvas<br/>Server 閃爍 + 連線動畫<br/>按鈕發 HTTP 請求"]
    S5 --> S6["6. 自寫外掛<br/>create-plugin + PanelPlugin<br/>useStyles2 主題 token"]
```

1. **零成本暖身**：在任一 Stat 面板用 Value mapping 把 `1` 對應成 `UP ✅`，並把 Unit 設成 `suffix:🐢`。不需安裝任何東西[^value-mappings-docs][^standard-options-docs]。
2. **不裝外掛的視覺改造**：用 Field Overrides 為不同欄位設定不同閾值，並在儀表板頂端加一個透明 Text 面板注入 CSS 改變字體與面板外框[^overrides-docs][^custom-themes-community]。
3. **安裝趣味外掛**：從 Catalog 安裝 Split Flap（翻牌看板）、Traffic Light（紅綠燈）與 Polystat（蜂巢）各一，感受「同一份資料、完全不同的敘事方式」[^splitflap][^trafficlight][^polystat]。
4. **安裝繪圖外掛**：Business Charts 可先從 100 多個官方範例中挑一個複製貼上，體會「整個 ECharts 生態都在面板裡」的感覺；若需要 3D 或桑基圖，改用 `nline-plotlyjs-panel`[^echarts-examples][^nline-plotly]。
5. **玩 Canvas**：畫一個「伺服器 → 資料庫」的連線圖，把連線做成動畫、Server 燈泡閃爍頻率綁定 CPU 使用率，再放一顆按鈕去呼叫外部 API[^canvas-docs]。
6. **自寫外掛**：以 `@grafana/create-plugin` 產生骨架，改寫 `SimplePanel.tsx` 畫一個自訂圖形，並用 `useStyles2` 讓它自動支援明暗主題[^create-plugin][^visual-design-refresh]。

---

## 參考文獻

[^grafana-about]: Grafana Labs. (n.d.). Grafana documentation: Introduction. Retrieved 2026-11-27, from https://grafana.com/docs/grafana/latest/

[^panel-plugin-tutorial]: Grafana Labs. (n.d.). Build a panel plugin. Retrieved 2026-11-27, from https://grafana.com/developers/plugin-tools/tutorials/build-a-panel-plugin

[^grafana-viz-index]: Grafana Labs. (n.d.). Visualizations. Retrieved 2026-11-27, from https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/

[^grafana-catalog-panels]: Grafana Labs. (n.d.). Grafana plugins catalog: Panels. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/?type=panel

[^grafana-plugin-install]: Grafana Labs. (n.d.). Install Grafana plugins. Retrieved 2026-11-27, from https://grafana.com/docs/grafana/latest/administration/plugin-management/

[^splitflap]: dzaczek. (n.d.). Split Flap Display panel. Grafana plugins catalog. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/dzaczek-splitflap-panel/

[^alpineclock]: dzaczek. (n.d.). Alpine Clock panel. Grafana plugins catalog. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/dzaczek-alpineclock-panel/

[^clock]: Grafana Labs. (n.d.). Clock panel. Grafana plugins catalog. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/grafana-clock-panel/

[^odometer]: sameeraswal. (n.d.). Odometer panel. Grafana plugins catalog. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/sameeraswal-odometer-panel/

[^tavs-spinner]: Team Advanced Visualization Solutions. (n.d.). TAVS Spinner panel. Grafana plugins catalog. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/tavs-spinner-panel/

[^compass]: oceandatatools. (n.d.). Compass panel. Grafana plugins catalog. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/oceandatatools-compass-panel/

[^radio]: teuwsenservices. (n.d.). Radio panel. Grafana plugins catalog. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/teuwsenservices-radio-panel/

[^trafficlight]: heywesty. (n.d.). Traffic Light panel. Grafana plugins catalog. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/heywesty-trafficlight-panel/

[^status-panel]: Fourmaux, B. (n.d.). Status Panel. Grafana plugins catalog. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/benjaminfourmaux-status-panel/

[^polystat]: Grafana Labs. (n.d.). Polystat panel. Grafana plugins catalog. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/grafana-polystat-panel/

[^wordcloud]: Speroni, R. (n.d.). Word Cloud panel. Grafana plugins catalog. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/magnesium-wordcloud-panel/

[^qrcode]: Beta Technologies. (n.d.). QR Code panel. Grafana plugins catalog. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/betatech-qrcode-panel/

[^astrotheme]: rocketcom. (n.d.). Astro Theme panel. Grafana plugins catalog. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/rocketcom-astrotheme-panel/

[^dalvany]: Dalvany. (n.d.). Dynamic Image panel. Grafana plugins catalog. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/dalvany-image-panel/

[^video]: innius. (n.d.). Video panel. Grafana plugins catalog. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/innius-video-panel/

[^epict]: larona. (n.d.). ePict panel. Grafana plugins catalog. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/larona-epict-panel/

[^maptrack3d]: flaminggoat. (n.d.). MapTrack3D panel. Grafana plugins catalog. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/flaminggoat-maptrack3d-panel/

[^geoloop]: CitiLogics. (n.d.). GeoLoop panel. Grafana plugins catalog. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/citilogics-geoloop-panel/

[^grafanimate]: Grafana Toolbox. (n.d.). grafanimate: Animate your Grafana dashboards. GitHub. Retrieved 2026-11-27, from https://github.com/grafana-toolbox/grafanimate

[^echarts-catalog]: Grafana Labs. (n.d.). Business Charts (Apache ECharts) panel. Grafana plugins catalog. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/volkovlabs-echarts-panel/

[^echarts-examples]: Volkov Labs. (n.d.). Business Charts examples. Retrieved 2026-11-27, from https://echarts.volkovlabs.io/

[^echarts-charts-function]: Grafana Labs. (n.d.). Business Charts: Charts function. Retrieved 2026-11-27, from https://grafana.com/docs/plugins/volkovlabs-echarts-panel/latest/charts-function/

[^echarts-github]: Grafana Labs. (n.d.). business-charts. GitHub. Retrieved 2026-11-27, from https://github.com/grafana/business-charts

[^volkovlabs-ceased]: Volkov Labs. (n.d.). VolkovLabs repositories. GitHub. Retrieved 2026-11-27, from https://github.com/orgs/VolkovLabs/repositories

[^ae3e-plotly]: ae3e. (n.d.). Plotly panel. Grafana plugins catalog. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/ae3e-plotly-panel/

[^nline-plotly]: nLine. (n.d.). Plotly.js panel. Grafana plugins catalog. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/nline-plotlyjs-panel/

[^natel-plotly]: Natel Energy. (n.d.). grafana-plotly-panel. GitHub. Retrieved 2026-11-27, from https://github.com/NatelEnergy/grafana-plotly-panel

[^bilibala]: Billiballa. (n.d.). bilibala-echarts-panel. GitHub. Retrieved 2026-11-27, from https://github.com/Billiballa/bilibala-echarts-panel

[^canvas-docs]: Grafana Labs. (n.d.). Canvas visualization. Retrieved 2026-11-27, from https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/canvas/

[^canvas-links]: Grafana Labs. (n.d.). Canvas panel in Grafana: Create custom visualizations with all the latest features. Grafana blog. Retrieved 2026-11-27, from https://grafana.com/blog/canvas-panel-in-grafana-create-custom-visualizations-with-all-the-latest-features/

[^flowcharting]: Genty, A. (n.d.). grafana-flowcharting. GitHub. Retrieved 2026-11-27, from https://github.com/algenty/grafana-flowcharting

[^flowcharting-deprecated]: Grafana Labs. (n.d.). FlowCharting panel. Grafana plugins catalog. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/agenty-flowcharting-panel/

[^flow-panel]: McHugh, A. (n.d.). Flow panel. Grafana plugins catalog. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/andrewbmchugh-flow-panel/

[^diagram-panel]: Branham, J. (n.d.). Diagram panel. Grafana plugins catalog. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/jdbranham-diagram-panel/

[^graphviz]: Grafana Labs. (n.d.). Graphviz panel. Grafana plugins catalog. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/grafana-graphviz-panel/

[^geomap-docs]: Grafana Labs. (n.d.). Geomap visualization. Retrieved 2026-11-27, from https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/geomap/

[^state-timeline]: Grafana Labs. (n.d.). State timeline visualization. Retrieved 2026-11-27, from https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/state-timeline/

[^status-history]: Grafana Labs. (n.d.). Status history visualization. Retrieved 2026-11-27, from https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/status-history/

[^xy-chart]: Grafana Labs. (n.d.). XY chart visualization. Retrieved 2026-11-27, from https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/xy-chart/

[^trend-docs]: Grafana Labs. (n.d.). Trend visualization. Retrieved 2026-11-27, from https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/trend/

[^histogram-docs]: Grafana Labs. (n.d.). Histogram visualization. Retrieved 2026-11-27, from https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/histogram/

[^overrides-docs]: Grafana Labs. (n.d.). Configure field overrides. Retrieved 2026-11-27, from https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/configure-overrides/

[^value-mappings-docs]: Grafana Labs. (n.d.). Configure value mappings. Retrieved 2026-11-27, from https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/configure-value-mappings/

[^emoji-reddit]: r/grafana. (n.d.). Emojis in Grafana, this changes everything. Reddit. Retrieved 2026-11-27, from https://www.reddit.com/r/grafana/comments/ig3s7a/emojis_in_grafana_this_changes_everything/

[^standard-options-docs]: Grafana Labs. (n.d.). Configure standard options. Retrieved 2026-11-27, from https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/configure-standard-options/

[^stackoverflow-unit]: Stack Overflow. (n.d.). Display Grafana values with unit without automatic change of metric prefix. Retrieved 2026-11-27, from https://stackoverflow.com/questions/72716814/display-grafana-values-with-unit-without-automatic-change-of-metric-prefix

[^thresholds-docs]: Grafana Labs. (n.d.). Configure thresholds. Retrieved 2026-11-27, from https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/configure-thresholds/

[^text-panel-docs]: Grafana Labs. (n.d.). Text visualization. Retrieved 2026-11-27, from https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/text/

[^gapit]: gapitio. (n.d.). HTML Graphics panel. GitHub. Retrieved 2026-11-27, from https://github.com/gapitio/gapit-htmlgraphics-panel

[^themes-blog]: Grafana Labs. (2025-04-11). Introducing experimental themes. Grafana What's New. Retrieved 2026-11-27, from https://grafana.com/whats-new/2025-04-11-introducing-experimental-themes/

[^org-preferences]: Grafana Labs. (n.d.). Organization preferences. Retrieved 2026-11-27, from https://grafana.com/docs/grafana/latest/administration/organization-preferences/

[^panel-options-docs]: Grafana Labs. (n.d.). Configure panel options. Retrieved 2026-11-27, from https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/configure-panel-options/

[^custom-branding]: Grafana Labs. (n.d.). Configure custom branding. Retrieved 2026-11-27, from https://grafana.com/docs/grafana/latest/setup-grafana/configure-grafana/configure-custom-branding/

[^custom-themes-community]: Grafana Community. (n.d.). Custom themes/styles: The final frontier. Retrieved 2026-11-27, from https://community.grafana.com/t/custom-themes-styles-the-final-frontier/108236

[^boom-theme]: yesoreyeram. (n.d.). yesoreyeram-boomtheme-panel. GitHub. Retrieved 2026-11-27, from https://github.com/yesoreyeram/yesoreyeram-boomtheme-panel

[^theme-park]: theme.park. (n.d.). Grafana themes. Retrieved 2026-11-27, from https://docs.theme-park.dev/themes/grafana/

[^custom-css-repo]: Hirschberger, T. (n.d.). grafana-custom-css. GitHub. Retrieved 2026-11-27, from https://github.com/Tom-Hirschberger/grafana-custom-css

[^layer-issue]: Grafana Labs. (n.d.). Issue #98781: Use CSS @layer to reduce priority of Grafana's default CSS. GitHub. Retrieved 2026-11-27, from https://github.com/grafana/grafana/issues/98781

[^panel-plugin-source]: Grafana Labs. (n.d.). PanelPlugin.ts. GitHub. Retrieved 2026-11-27, from https://github.com/grafana/grafana/blob/main/packages/grafana-data/src/panel/PanelPlugin.ts

[^hide-title-discussion]: Grafana Labs. (n.d.). Discussion #38206: How to hide the panel title. GitHub. Retrieved 2026-11-27, from https://github.com/grafana/grafana/discussions/38206

[^hide-header-tutorial]: Grafana Community. (n.d.). Tutorial: How to make the panel header disappear. Retrieved 2026-11-27, from https://community.grafana.com/t/tutorial-how-to-make-the-panel-header-disappear/21987

[^chrome-issue]: Grafana Labs. (n.d.). Issue #135530: PanelChrome CSS workaround. GitHub. Retrieved 2026-11-27, from https://github.com/grafana/grafana/issues/135530

[^create-plugin]: Grafana Labs. (n.d.). @grafana/create-plugin. npm. Retrieved 2026-11-27, from https://www.npmjs.com/package/@grafana/create-plugin

[^plugin-tools]: Grafana Labs. (n.d.). Grafana plugin tools. GitHub. Retrieved 2026-11-27, from https://github.com/grafana/plugin-tools

[^panel-props-source]: Grafana Labs. (n.d.). panel.ts (PanelProps). GitHub. Retrieved 2026-11-27, from https://github.com/grafana/grafana/blob/main/packages/grafana-data/src/types/panel.ts

[^read-data]: Grafana Labs. (n.d.). Read data from a data source. Retrieved 2026-11-27, from https://grafana.com/developers/plugin-tools/how-to-guides/panel-plugins/read-data-from-a-data-source

[^data-frames]: Grafana Labs. (n.d.). Data frames. Retrieved 2026-11-27, from https://grafana.com/developers/plugin-tools/key-concepts/data-frames

[^custom-editors]: Grafana Labs. (n.d.). Custom panel option editors. Retrieved 2026-11-27, from https://grafana.com/developers/plugin-tools/how-to-guides/panel-plugins/custom-panel-option-editors

[^scenes]: Grafana Labs. (n.d.). Grafana Scenes. GitHub. Retrieved 2026-11-27, from https://github.com/grafana/scenes

[^visual-design-refresh]: Grafana Labs. (n.d.). Visual design refresh migration guide. Retrieved 2026-11-27, from https://grafana.com/developers/plugin-tools/migration-guides/visual-design-refresh

[^themes-style-guide]: Grafana Labs. (n.d.). Themes style guide. GitHub. Retrieved 2026-11-27, from https://github.com/grafana/grafana/blob/main/contribute/style-guides/themes.md

[^sign-plugin]: Grafana Labs. (n.d.). Sign a plugin. Retrieved 2026-11-27, from https://grafana.com/developers/plugin-tools/publish-a-plugin/sign-a-plugin

[^signature-levels]: Grafana Labs. (n.d.). Signature levels. Retrieved 2026-11-27, from https://grafana.com/docs/learning-hub/plugin-development/03-publish-to-the-catalog/04-signature-levels/

[^marketplace-ga]: Grafana Labs. (2026-10-20). Grafana Marketplace general availability. Grafana press release. Retrieved 2026-11-27, from https://grafana.com/press/2026/10/20/marketplace-ga/

[^publish-plugin]: Grafana Labs. (n.d.). Publish a plugin. Retrieved 2026-11-27, from https://grafana.com/developers/plugin-tools/publish-a-plugin/publish-a-plugin
