# 有沒有像 Grafana、但更專注於即時／直播／影像串流的 FOSS 方案？

## 摘要

Grafana 是當今最普及的開源可觀測性與資料視覺化平台，但它的核心模型是「向資料源查詢時間序列，再以面板繪製圖表」，其即時子系統 Grafana Live 傳輸的是 **JSON 編碼的結構化資料訊框（data frames）**，並非影像或視訊；Grafana 本身也**沒有內建影像／視訊面板**，官方甚至額外提供一個以無頭 Chromium 截圖的 Image Renderer 服務來產生 PNG/PDF[^graf-live][^graf-render][^graf-live-image]。因此「像 Grafana、但更專注即時影像串流」這個需求，實際上並不存在單一的直接對應產品，而是分成幾條不同技術路線。

本報告以網路搜尋與官方文件為依據，整理出 **六大類、數十個 FOSS 專案**，涵蓋工業物聯網儀表板、機器人／自駕資料視覺化、影像監控（NVR）、機器學習實驗追蹤、可組合視覺化元件、以及可觀測性平台，並比較其授權、GitHub 星數、即時傳輸機制（WebSocket／WebRTC／MJPEG）與影像支援程度。結論是：**若「即時影像」是首要需求，最佳選擇通常落在 ThingsBoard、Frigate、Rerun、Lichtblick、Gradio 這幾條路線；若只是想要比 Grafana 更強的即時推送能力，則 Netdata、ClickStack、Node-RED／FlowFuse 更貼近。**

所有星數為檢索當日（2026-11-27）之近似值，會隨時間變動。

---

## 1. 問題定義：Grafana 到底缺什麼？

在尋找替代方案之前，必須先釐清 Grafana 的能力邊界，否則容易拿錯工具。

### 1.1 Grafana 的授權與架構

Grafana 自 2021 年 4 月起改採 **AGPL-3.0-only** 授權（部分子套件如 `packages/grafana-data`、`packages/grafana-ui` 為 Apache-2.0 例外）[^graf-license]。這對「以 SaaS 形式提供 Grafana 給外部使用者」的場景有 copyleft 傳染性考量。

Grafana 的即時能力來自 **Grafana Live**（v8.0 引入），它是一個基於 **Pub/Sub 模型、透過持久化 WebSocket 連線**推送事件的即時訊息引擎，通道命名規則為 `scope/namespace/path`[^graf-live]。

### 1.2 Grafana Live 的三個關鍵限制

| 限制 | 說明 |
|------|------|
| **只傳結構化資料** | 官方文件明言，透過 WebSocket 通道傳給前端用戶端的資料**必須是 JSON 編碼**；資料模型是時間序列欄位，而非二進位影像[^graf-live] |
| **預設連線數上限 100** | 官方文件指出「預設情況下 Grafana Live 最多支援 100 條同時連線」，因為每條 WebSocket 連線約佔 50 KB 記憶體與一個檔案描述符；可調高或設為 `-1`，但需作業系統與基礎設施調校[^graf-live] |
| **無原生影像／視訊面板** | Grafana 官方插件市集中，影像與視訊仰賴社群插件（見 1.3）[^graf-render] |

除此之外，社群長期回報多個與 Live 相關的問題，例如 `max_connections=0` 無法真正停用 Live[^issue-72072]、WebSocket 連線 30 秒逾時（PING/PONG 未回應）[^issue-60905]、全域自動重新整理會中斷 Live 面板串流[^issue-120252]、以及在高負載下出現資料抖動與丟失[^issue-99640]。這些問題多屬工程細節，但顯示 Grafana Live 的「軟性即時」定位，並非為高頻影像串流而設計。

### 1.3 Grafana 的影像／視訊替代做法

Grafana 生態系中處理影像／視訊的方式如下：

- **Grafana Image Renderer**：獨立後端服務，以無頭 Chromium 載入儀表板後截圖成 PNG、PDF 或 CSV，建議至少 16 GiB RAM 與 4 核心[^graf-render]。這是「產生靜態快照」，不是即時串流。
- **Innius Video Panel**（`innius-video-panel`）：Grafana 社群插件，支援影片檔案 URL、YouTube 與 iFrame 模式，可用於嵌入攝影機串流；在 Grafana 插件目錄中擁有約 5,307 個活躍實例[^graf-video-panel]。
- **Volkov Labs Business Media Panel**（`volkovlabs-image-panel`）：由 Grafana Labs 相關團隊維護，支援 PNG／JPG／GIF／MP4／WEBM／MP3／OGG／PDF，可透過 base64 或 URL 呈現[^graf-media-panel]。
- **MJPEG 嵌入**：透過 iFrame 型面板（如 Innius Video Panel 或 `ryantxu/ajax-panel`）指向 mjpg-streamer／ustreamer 的 HTTP 端點，是社群常見的即時影像做法[^mjpeg-grafana]。

```mermaid
flowchart LR
    A[Grafana 面板] -->|Grafana Live WebSocket| B[結構化 JSON 資料訊框]
    A -->|無原生影像| C[需要社群插件]
    C --> D[Innius Video Panel<br/>iFrame/影片]
    C --> E[Volkov Labs Media Panel<br/>URL/base64]
    C --> F[Image Renderer<br/>無頭 Chromium 截圖]
    D --> G[外部 MJPEG/WebRTC 串流]
```

**小結**：Grafana 是「以查詢為中心的通用儀表板」，即時影像只是透過插件與外部串流伺服器拼湊出來的能力，並非設計核心。

---

## 2. 六大替代路線總覽

```mermaid
mindmap
  root((即時影像<br/>儀表板 FOSS))
    工業物聯網
      ThingsBoard
      Apache StreamPipes
      Node-RED Dashboard / FlowFuse
      FUXA
    機器人自駕
      Rerun
      Lichtblick
      PlotJuggler
      NASA Open MCT
      Webviz
    影像監控 NVR
      Frigate
      ZoneMinder
      MediaMTX
      go2rtc
      ustreamer / mjpg-streamer
    機器學習追蹤
      TensorBoard
      Aim
      FiftyOne
      Weights & Biases
    視覺化元件框架
      Perspective
      uPlot
      Panel / Streamlit / Gradio
      FastRTC
    可觀測性平台
      Netdata
      OpenObserve
      ClickStack
      SigNoz / Perses
```

---

## 3. 路線 A：工業物聯網／SCADA 即時儀表板

這條路線最接近「Grafana + 即時影像面板」的整體定位，因為它們天生就是為了即時遙測與設備控制而設計。

### 3.1 ThingsBoard

ThingsBoard 是開源 IoT 平台，內建儀表板與 **Video Streaming 小工具組**，同時提供兩種視訊小工具[^tb-video]：

| 小工具 | 協定 | 延遲 | 適用場景 |
|--------|------|------|----------|
| HLS Video Stream | HLS（`.m3u8`） | 數秒 | 瀏覽器支援廣、NAT 友善 |
| WebRTC Video Stream | WebRTC over WHEP | 連線後次秒級 | 需低延遲的即時監看 |

運作方式是：每台攝影機在 ThingsBoard 中表示為一個 **device**，其串流 URL 存在伺服器屬性（如 `hlsStreamUrl`、`webrtcStreamUrl`），小工具讀取該屬性後由**瀏覽器直接向 URL 取流**——影像位元組不經過 ThingsBoard[^tb-video]。靜態影像則可用 **Image Map 小工具**（圖片以 base64 存在屬性中）或 static HTML card 嵌入 `<img>`[^tb-widgets]。

**授權警訊**：自 **4.4 版起**，ThingsBoard 改採 **Business Source License 1.1（BUSL-1.1）**，屬於「source-available」而非標準開源；免費授權條件為「無商業用途且設備數 ≤ 1,000」或「有商業用途但設備數 ≤ 100 且僅部署於單一伺服器」，且需保留品牌標示。每次發行會在其後四年自動轉為 Apache-2.0；4.4 之前的版本維持 Apache 2.0[^tb-license]。GitHub 約 **22.7k 星**[^tb-repo]。

### 3.2 Apache StreamPipes

由 Apache 軟體基金會治理的工業 IoT 平台，結合圖形化 UI 與可擴充框架，支援 OPC UA、PLC、MQTT、Kafka 等，能建立視覺化串流管線、儲存時序資料並製作即時儀表板。訊息層預設使用 NATS，亦支援 Kafka／MQTT／Pulsar；儀表板約每 5 秒自動更新。授權為 Apache-2.0，GitHub 約 **762 星**[^streampipes]。

其定位偏重工業 IIoT 的「連接 → 管線 → 分析 → 儀表板」全流程，部署較重。

### 3.3 Node-RED Dashboard 與 FlowFuse Dashboard

Node-RED 是流程式程式設計工具，其儀表板以 **Socket.IO（WebSocket）** 將流程資料即時推送給前端小工具[^nodered-dash]。

- **原版 Node-RED Dashboard**（`node-red/node-red-dashboard`）：約 **1.4k 星**、Apache-2.0，但已於 **2024-06-27 標記為 deprecated**，基於不再維護的 Angular v1，僅接受關鍵修補[^nodered-dash]。
- **FlowFuse Dashboard**（`FlowFuse/node-red-dashboard`、npm 套件 `@flowfuse/node-red-dashboard`）：以 **Vue 3／Vite** 重寫，約 **361 星**、Apache-2.0，支援 Markdown／Mermaid 與自訂 Vue 元件模板[^flowfuse-dash]。

### 3.4 FUXA

FUXA 是 MIT 授權的網頁式 SCADA／HMI 儀表板建構工具，以 WebSocket 推送即時製程資料[^websocket-dashboard]。

---

## 4. 路線 B：機器人／自駕資料視覺化（原生支援影像串流）

這條路線在「即時影像」上最為原生，因為機器人領域的感測器資料本質上就包含高頻相機影像、點雲與多模態時間軸對齊。

### 4.1 Rerun

Rerun 是專為多速率、多模態資料設計的檢視器與 SDK（Python／Rust／C++）。支援影像、點雲、影片，並可解碼 H.264／H.265／AV1；檢視器可作為子程序啟動或透過 gRPC 連線做即時記錄[^rerun]。授權為 **Apache-2.0／MIT 雙授權**（開源核心），商業 Hub 為專有；GitHub 約 **11.9k 星**[^rerun]。

### 4.2 Lichtblick（前身 Foxglove Studio 的開源延續）

Foxglove Studio 曾是機器人視覺化的熱門開源工具（MPL-2.0），但其 GitHub 倉庫已於 **2024-07-18 被擁有者封存**，改為專有 SaaS 平台[^foxglove-archived]。**BMW 集團（Critical TechWorks）** 隨後從 MPL-2.0 程式碼庫分支，持續維護為 **Lichtblick**（`Lichtblick-Suite/lichtblick`），授權 **MPL-2.0**，約 **1,255 星**[^lichtblick]。

Lichtblick 具備專門的 **Image Panel**（含 2D 標註疊加）、自 **v1.27.0** 起支援 **H.265／HEVC** 視訊解碼、支援 ROS 1／ROS 2 透過 rosbridge 的即時連線，以及 MCAP／rosbag 播放[^lichtblick]。

### 4.3 PlotJuggler

PlotJuggler 是成熟的時序繪圖與訊號分析工具，可透過 ROS 2、MQTT、ZeroMQ、UDP、WebSocket、WebRTC、Lab Streaming Layer 等即時串流，支援原始與編碼影像、H.264／H.265／AV1 影片，以及 scene2D 的 2D 標註[^plotjuggler]。授權 **MPL-2.0**（桌面版），瀏覽器 WebAssembly 版為 GPL-3.0；GitHub 約 **6.4k 星**[^plotjuggler]。

### 4.4 NASA Open MCT

由 NASA Ames 研究中心與 JPL 共同開發、用於太空任務的網頁式任務控制框架。其遙測介面同時支援**歷史資料請求**與**即時訂閱**（實作 `supportsSubscribe()`／`subscribe()`，通常經 WebSocket），並內建 **imagery（影像）** 資料型別，可在同一版面混合圖表、影像與時間軸[^openmct]。授權 **Apache-2.0**，GitHub 約 **13.2k 星**[^openmct]。

已實際用於 ASTERIA 立方衛星、ISS 冷原子實驗室、MarCO 等任務，以及支援 Mars 2020 的 VISTA 工具[^openmct]。

### 4.5 Webviz

由 Cruise Automation 開源、用於自駕機器人資料視覺化，透過 rosbridge WebSocket 連接即時機器人，並以 `regl-worldview` 渲染相機影像、LiDAR 點雲與 3D 場景[^webviz]。約 **2.3k 星**、Apache-2.0，但某種程度上已進入維護模式，其 README 指向 Foxglove／Lichtblick 作為積極維護的後繼[^webviz]。

---

## 5. 路線 C：影像監控（NVR）——最純粹的「即時影像儀表板」

若需求本質是「很多路攝影機即時畫面在同一面牆上」，NVR 路線是最成熟的答案。

### 5.1 Frigate（最推薦的全方位選項）

Frigate 是本地端 NVR，內建完整儀表板：**多攝影機即時網格、時間軸捲動、多攝影機同步回放、內建遮罩／區域編輯器、事件檢視**，並以 **WebRTC／MSE** 提供低延遲即時檢視（內部使用 go2rtc，v0.12 起）[^frigate]。結合 TensorFlow／OpenCV 的 AI 物件偵測、24/7 錄影與依偵測物件的保留策略，並與 Home Assistant 深度整合。授權 **MIT**，GitHub 約 **38.0k 星**[^frigate]。

### 5.2 ZoneMinder

成熟的全功能 CCTV／VMS，提供多攝影機 montage（拼貼）即時檢視、ONVIF、H.264／H.265、分散式部署與動作偵測。授權 **GPL-2.0**，約 **6k 星**[^zoneminder]。

### 5.3 串流骨幹：MediaMTX 與 go2rtc

- **MediaMTX**（前 rtsp-simple-server）：Go 撰寫的零依賴媒體伺服器／代理，原生支援 **WebRTC** 發佈與讀取，並涵蓋 Media-over-QUIC、SRT、RTSP、RTMP、LL-HLS、MPEG-TS、RTP；提供 Control API 與 Prometheus 指標，但**無內建儀表板**。授權 **MIT**，約 **20.8k 星**[^mediamtx]。
- **go2rtc**：專注於**超低延遲 WebRTC** 的攝影機串流應用，輸入支援數十種格式（RTSP、RTMP、ONVIF、MJPEG、HLS 及各類專有攝影機協定），輸出 WebRTC／MSE／HLS／MP4／MJPEG／RTSP／RTMP 等；內建簡易 Web UI（`:1984`）。授權 **MIT**，約 **14.8k 星**[^go2rtc]。go2rtc 被 Frigate 內部採用，並自 Home Assistant 2024.11 起整合[^go2rtc]。

### 5.4 MJPEG 串流工具

- **mjpg-streamer**：從 USB 網路攝影機、樹莓派相機等抓取 JPEG 並以 HTTP MJPEG 輸出，經典且穩定；**GPL-2.0**，約 **3.3k 星**[^mjpg-streamer]。
- **µStreamer（ustreamer，PiKVM）**：針對 V4L2 裝置的高效能 MJPEG 串流，具多執行緒 JPEG 編碼、樹莓派硬體編碼、DV-timings、同框丟棄（`--drop-same-frames`）、UNIX domain socket 等；相容 mjpg-streamer 的 HTTP API，並可搭配 Janus WebRTC 輸出 H.264，LAN 下 1080p 延遲可低於 110 ms。**GPL-3.0**，約 **2.0k 星**[^ustreamer]。
- **Motion**：以動作偵測為核心，內建支援 MJPEG 串流的網頁控制介面，搭配 **MotionEye** 前端更完整；**GPL-3.0**，約 **4.1k 星**[^motion]。

### 5.5 低延遲視訊基礎設施

- **SRS**：高效能即時媒體伺服器（RTMP／WebRTC／HLS／SRT），**MIT**，約 **29.5k 星**，可作為自建影像牆的串流後端[^srs]。
- **LiveKit**：以 Go（Pion WebRTC）實作的分散式 **WebRTC SFU**，附網頁與行動 SDK，可用於自建即時視訊儀表板；**Apache-2.0**，約 **22.4k 星**[^livekit]。
- **Janus Gateway**：通用型開源 WebRTC 伺服器，附視訊會議／串流示範頁；**GPL-3.0**，約 **9.2k 星**[^janus]。

```mermaid
flowchart LR
    Cam[IP 攝影機 RTSP] --> MTX[MediaMTX / go2rtc]
    Cam --> MJPG[mjpg-streamer / ustreamer]
    MTX -->|WebRTC 低延遲| UI1[Frigate 多路網格]
    MJPG -->|MJPEG over HTTP| UI2[自建儀表板 iframe/img]
    MTX -->|HLS| UI3[任何 HLS 播放器]
    UI1 --> HA[Home Assistant]
```

---

## 6. 路線 D：機器學習實驗追蹤（影像為一等公民）

訓練電腦視覺模型時，「即時看訓練中的影像」是剛需，這條路線把影像面板做到極致。

| 專案 | 星數 | 授權 | 即時性 | 影像支援 |
|------|------|------|--------|----------|
| **TensorBoard** | ~7.3k | Apache-2.0 | 輪詢式（v2.3 起預設關閉自動重載，需手動開啟或 `--reload_multifile`）[^tensorboard] | Image Dashboard（每 tag 顯示**最新**一張）[^tensorboard] |
| **Aim** | ~6.3k | Apache-2.0 | 內建 live updates（2021 起）[^aim] | Images Explorer，可跨 run 分組、查詢、比較[^aim] |
| **FiftyOne** | ~11.3k | Apache-2.0 | 具 live `Session`，可 `session.refresh()` 即時更新[^fiftyone] | 影像／影片與標註的互動式探索、2D/3D 標註[^fiftyone] |
| **Weights & Biases** | ~11.3k | MIT（SDK） | 透過 WebSocket 即時串流指標[^wandb] | **原生**記錄與顯示影像、影片、媒體與模型產物[^wandb] |

Aim 的差異化在於把追蹤參數視為一等公民，可依任一參數搜尋、分組、聚合，且設計上能處理**數千個 run** 而不明顯變慢；TensorBoard 在數百個 run 時會變慢[^aim][^tensorboard]。

需注意：**Weights & Biases 開源的僅是 SDK（MIT）**，託管平台為免費＋付費模式[^wandb]。

---

## 7. 路線 E：可組合視覺化元件與 Python 儀表板框架

這條路線不提供「開箱即用的產品」，而是提供打造自訂即時影像儀表板的積木。

### 7.1 FINOS／OpenJS Perspective

Perspective 是為**大規模、即時、串流資料集**設計的高效能視覺化、網格、樞紐分析與圖表元件，底層為 C++／Rust 的串流查詢引擎（WebAssembly 或伺服器端），支援 Apache Arrow／CSV／JSON[^perspective]。其架構**原生以 WebSocket 做 client/server 通訊**：同一套 client API 可在程序內、Web Worker 或遠端 WebSocket 上連接引擎，並只將可見資料串流給瀏覽器[^perspective]。授權 **Apache-2.0**，約 **11.9k 星**（注意：`finos/perspective` 現已重導向至 `perspective-dev/perspective`，專案現為 **OpenJS Foundation** 成員）[^perspective]。

缺點：它是**元件／函式庫**，不是完整儀表板平台，需自行整合。

### 7.2 uPlot

MIT 授權的極高效能時序繪圖函式庫（約 50 KB），專為串流設計，可 60 fps 即時更新，冷啟動 25 ms 處理逾 16 萬資料點；約 **10.7k 星**[^uplot]。同樣是函式庫，需自建 WebSocket 整合。

### 7.3 HoloViz Panel、Streamlit、Gradio

| 框架 | 星數 | 授權 | 即時影像串流 | WebSocket |
|------|------|------|--------------|-----------|
| **Panel** | ~5.8k | BSD-3-Clause | 透過 `pn.state.add_periodic_callback` 定期回呼與 async 函式；可串流影格至 Bokeh 圖表／影像／影片 pane[^panel] | 是（Bokeh server）[^panel] |
| **Streamlit** | ~46.5k | Apache-2.0 | **無原生**網路攝影機／串流輸入，`st.image` 僅接受靜態影像，架構為整支腳本重跑[^streamlit] | 是（Starlette/Uvicorn）[^streamlit] |
| **Gradio** | ~44.2k | Apache-2.0 | **原生支援**：`gr.Image(streaming=True)`、`sources=["webcam"]`、`.stream()` 事件，`stream_every` 可低至 0.1 秒；`gr.Video(streaming=True)` 搭配生成器函式[^gradio] | 是[^gradio] |

**Gradio 是三者中唯一原生支援即時網路攝影機／視訊串流的框架**；搭配 MIT 授權的 **FastRTC**（約 4.6k 星）可將 Python 函式轉為 **WebRTC 或 WebSocket** 的即時音視訊串流[^fastrtc]。

---

## 8. 路線 F：可觀測性平台的即時推送能力

若需求其實是「比 Grafana 更強的即時資料推送」，而非影像，這條路線更貼近。

| 專案 | 星數 | 授權 | 即時機制 | 影像／自訂面板 |
|------|------|------|----------|----------------|
| **Netdata** | ~81.7k | GPL-3.0（Agent）<br/>UI 為專有 [^netdata] | **WebSocket**，逐秒收集與視覺化，含 Agent 串流（Parent-Child）[^netdata] | 以 SVG 圖表為主，無影像面板[^netdata] |
| **ClickStack**（前 HyperDX） | ~10.1k | MIT | **Live tail** 日誌與追蹤，CLI `hdx` 亦支援終端 live tail[^clickstack] | 標準面板，無 HTML／影像面板[^clickstack] |
| **OpenObserve** | ~23.2k | AGPL-3.0 | 儀表板 Auto Run 查詢重跑；日誌即時索引[^openobserve] | **支援 HTML、Markdown、Custom Chart** 等 32 種面板型別，可嵌圖[^openobserve] |
| **SigNoz** | ~32.8k | MIT（核心）＋EE | 以 ClickHouse 為底的查詢檢視，無明確 live tail[^signoz] | 面板型別含 Text，但**無** HTML／影像面板[^signoz] |
| **Perses** | ~2.6k | Apache-2.0 | **無**串流能力，純查詢式，CNCF sandbox[^perses] | 插件架構；核心含 markdown 面板，**無** HTML／影像[^perses] |

**重要警訊**：Netdata 的 **Agent 為開源（GPL-3.0+），但網頁 UI 為閉源、透過 CDN 提供**，受 Netdata Cloud UI License v1.0（NCUL1）約束，明文禁止反向工程、反編譯、反組譯或修改[^netdata]。

---

## 9. 綜合比較表

| 專案 | 星數 | 授權 | 即時機制 | 原生影像／視訊 | 類型 |
|------|------|------|----------|----------------|------|
| **Grafana**（基準） | — | AGPL-3.0-only[^graf-license] | Live WebSocket（JSON 訊框，預設 100 連線）[^graf-live] | 否（需插件）[^graf-render] | 通用儀表板 |
| **ThingsBoard** | ~22.7k[^tb-repo] | BUSL-1.1（4.4+）[^tb-license] | WebSocket／MQTT | **是**（HLS／WebRTC 小工具）[^tb-video] | IIoT 平台 |
| **Apache StreamPipes** | ~762[^streampipes] | Apache-2.0[^streampipes] | NATS／Kafka；5 秒刷新[^streampipes] | 否 | IIoT 平台 |
| **FlowFuse Dashboard** | ~361[^flowfuse-dash] | Apache-2.0[^flowfuse-dash] | Socket.IO[^nodered-dash] | 有限 | Node-RED 儀表板 |
| **Rerun** | ~11.9k[^rerun] | Apache-2.0／MIT[^rerun] | gRPC 即時記錄[^rerun] | **是**（影像／影片／點雲，H.264/265/AV1）[^rerun] | 機器人視覺化 |
| **Lichtblick** | ~1.3k[^lichtblick] | MPL-2.0[^lichtblick] | rosbridge WebSocket[^lichtblick] | **是**（Image Panel、H.265）[^lichtblick] | 機器人視覺化 |
| **PlotJuggler** | ~6.4k[^plotjuggler] | MPL-2.0[^plotjuggler] | ROS2／MQTT／WebRTC 等[^plotjuggler] | **是**[^plotjuggler] | 時序分析 |
| **NASA Open MCT** | ~13.2k[^openmct] | Apache-2.0[^openmct] | 訂閱式（WebSocket）[^openmct] | **是**（imagery 型別）[^openmct] | 任務控制框架 |
| **Webviz** | ~2.3k[^webviz] | Apache-2.0[^webviz] | rosbridge WebSocket[^webviz] | **是**（3D／相機）[^webviz] | 機器人視覺化 |
| **Frigate** | ~38.0k[^frigate] | MIT[^frigate] | WebRTC／MSE | **是**（多路網格）[^frigate] | NVR |
| **ZoneMinder** | ~6k[^zoneminder] | GPL-2.0[^zoneminder] | MJPEG／串流 | **是**（montage）[^zoneminder] | NVR |
| **MediaMTX** | ~20.8k[^mediamtx] | MIT[^mediamtx] | WebRTC／SRT／RTSP 等 | 串流伺服器（無 UI）[^mediamtx] | 媒體伺服器 |
| **go2rtc** | ~14.8k[^go2rtc] | MIT[^go2rtc] | WebRTC（超低延遲）[^go2rtc] | 簡易 UI[^go2rtc] | 串流引擎 |
| **ustreamer** | ~2.0k[^ustreamer] | GPL-3.0[^ustreamer] | MJPEG／H.264（Janus）[^ustreamer] | 是（單路）[^ustreamer] | MJPEG 串流 |
| **Aim** | ~6.3k[^aim] | Apache-2.0[^aim] | Live updates[^aim] | **是**（Images Explorer）[^aim] | ML 追蹤 |
| **FiftyOne** | ~11.3k[^fiftyone] | Apache-2.0[^fiftyone] | Live Session[^fiftyone] | **是**[^fiftyone] | CV 資料集工具 |
| **Perspective** | ~11.9k[^perspective] | Apache-2.0[^perspective] | **原生 WebSocket client/server**[^perspective] | 否（元件）[^perspective] | 視覺化元件 |
| **Gradio** | ~44.2k[^gradio] | Apache-2.0[^gradio] | WebSocket；`.stream()`[^gradio] | **是**（webcam／video）[^gradio] | Python 框架 |
| **Netdata** | ~81.7k[^netdata] | GPL-3.0／UI 專有[^netdata] | **WebSocket**，逐秒[^netdata] | 否（SVG）[^netdata] | 可觀測性 |
| **OpenObserve** | ~23.2k[^openobserve] | AGPL-3.0[^openobserve] | Auto Run 查詢[^openobserve] | 部分（HTML/Markdown 面板）[^openobserve] | 可觀測性 |
| **ClickStack** | ~10.1k[^clickstack] | MIT[^clickstack] | **Live tail**[^clickstack] | 否[^clickstack] | 可觀測性 |

> 註：星數為 2026-11-27 檢索時之近似值，會隨時間變動；`implemented` 與功能細節請以官方最新文件為準。

---

## 10. 選型建議

```mermaid
flowchart TD
    Q{核心需求是什麼？} --> A[多路攝影機即時畫面牆]
    Q --> B[工業設備即時遙測 + 少量影像]
    Q --> C[機器人/自駕多模態感測資料]
    Q --> D[訓練時即時看影像]
    Q --> E[比 Grafana 更強的即時推送]
    Q --> F[自建高度客製化儀表板]
    A --> A1[Frigate 38k MIT]
    A --> A2[ZoneMinder / MediaMTX + 自建前端]
    B --> B1[ThingsBoard<br/>注意 BUSL-1.1]
    C --> C1[Rerun / Lichtblick / PlotJuggler]
    D --> D1[Aim / FiftyOne / W&B]
    E --> E1[Netdata / ClickStack / FlowFuse]
    F --> F1[Perspective / uPlot / Gradio / Panel]
```

### 10.1 依情境的推薦

1. **「我要一面很多攝影機的即時畫面牆」** → **Frigate**（最成熟、38k 星、MIT、內建多路網格與 AI 偵測）；若只要串流骨幹，用 **MediaMTX** 或 **go2rtc** 自建前端。
2. **「工業設備遙測 + 少量攝影機在同一个儀表板」** → **ThingsBoard**（內建 HLS／WebRTC 小工具），**但務必注意 4.4 起改為 BUSL-1.1 的商業授權條件**[^tb-license]。
3. **「機器人／自駕的多模態感測資料視覺化」** → **Rerun**（11.9k 星、Apache-2.0／MIT）或 **Lichtblick**（MPL-2.0、Foxglove Studio 的開源延續、H.265 支援）。
4. **「訓練電腦視覺模型時即時看影像」** → **Aim**（Apache-2.0、live updates、可處理數千 run）或 **FiftyOne**；若接受 SDK 開源但平台託管，則 **W&B** 原生支援影像／影片。
5. **「想要比 Grafana 更即時的通用儀表板」** → **Netdata**（逐秒、WebSocket，但 UI 閉源）或 **ClickStack**（MIT、live tail）；**OpenObserve** 則在面板型別上最靈活（支援 HTML 面板）。
6. **「我要自己從零打造即時影像儀表板」** → **Perspective**（原生 WebSocket client/server）、**uPlot**（60 fps 時序）、**Gradio + FastRTC**（Python 生態、WebRTC）或 **Panel**。

### 10.2 反直覺的觀察

- **即時影像最成熟的開源方案不在「儀表板」類別，而在 NVR 與機器人視覺化類別。** Grafana 類的通用工具反而在影像上是拼湊的。
- **「開源」標籤需要逐項驗證**：ThingsBoard 4.4+ 為 BUSL-1.1、Netdata UI 為專有、W&B 僅 SDK 開源、Foxglove 平台為專有（僅 Lichtblick 分支維持 MPL-2.0）[^tb-license][^netdata][^wandb][^foxglove-archived]。
- **星數不等於適用性**：Uptime Kuma（~95k 星）星數極高，但它是 uptime 監控工具，並非通用影像儀表板；反之 Lichtblick（~1.3k 星）在即時機器人影像上遠比它適合[^uptime-kuma]。

---

## 11. 批判性反思（來源評估）

本報告的來源主要分為三類，各有其偏差與限制：

1. **官方文件與 GitHub 倉庫（高可信度）**：授權、星數、功能規格等以官方 README／LICENSE／docs 為準，例如 Grafana 的 AGPL-3.0-only 與 `max_connections=100` 皆經官方文件與 LICENSE 雙重核對[^graf-license][^graf-live]。須注意**星數為動態值**，且 GitHub 上的星數可能因倉庫遷移（如 Foxglove Studio 被 squashed 封存、Perspective 由 `finos` 移至 `perspective-dev`）而失真[^foxglove-archived][^perspective]。
2. **授權文件（極高可信度，但易被忽略）**：多個專案在近期變更授權（ThingsBoard 4.4 起 BUSL-1.1、EMQX 5.9 起 BSL 1.1、Chartbrew 為 FSL-1.1-MIT 雙軌），「開源」與「source-available」的分界對商業使用者至關重要，不能只看 README 的「Open Source」字樣[^tb-license]。
3. **聚合比較與社群討論（中低可信度）**：部分星數與功能對照來自搜尋聚合，可能混入不同時間點或不同倉庫（例如 Foxglove Studio 與 Foxglove SDK 的星數差異）。社群 issue 能反映真實痛點（如 Grafana Live 的 30 秒逾時、全域重整中斷串流），但屬個案，不宜推論為全體行為[^issue-60905][^issue-120252]。

**未盡之處**：本報告未進行實際部署與效能測試，所有即時性與延遲數字均引用自官方或第三方文件；實際延遲會受網路、編解碼與硬體影響。「即時」的門檻（次秒級 vs. 數秒級）應依應用場景重新定義。

---

## 參考文獻

[^graf-live]: Grafana Labs. (n.d.). *Set up Grafana Live*. Retrieved 2026-11-27, from https://grafana.com/docs/grafana/latest/setup-grafana/set-up-grafana-live/

[^graf-render]: Grafana Labs. (n.d.). *Image rendering*. Retrieved 2026-11-27, from https://grafana.com/docs/grafana/latest/setup-grafana/image-rendering/

[^graf-license]: Grafana Labs. (n.d.). *LICENSING.md*. Retrieved 2026-11-27, from https://github.com/grafana/grafana/blob/main/LICENSING.md

[^graf-video-panel]: Grafana Labs. (n.d.). *Video panel by Innius*. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/innius-video-panel/

[^graf-media-panel]: Grafana Labs. (n.d.). *Business Media panel (volkovlabs-image-panel)*. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/volkovlabs-image-panel/

[^issue-72072]: Grafana Labs. (2023, July). Unable to disable grafana live [Issue #72072]. Retrieved 2026-11-27, from https://github.com/grafana/grafana/issues/72072

[^issue-60905]: Grafana Labs. (n.d.). Grafana live websocket closes after 30s [Issue #60905]. Retrieved 2026-11-27, from https://github.com/grafana/grafana/issues/60905

[^issue-120252]: Grafana Labs. (2026, March). Global refresh breaks Live panels [Issue #120252]. Retrieved 2026-11-27, from https://github.com/grafana/grafana/issues/120252

[^issue-99640]: Grafana Labs. (2025, January). Grafana Live erratic behaviour, dropped data [Issue #99640]. Retrieved 2026-11-27, from https://github.com/grafana/grafana/issues/99640

[^tb-video]: ThingsBoard. (n.d.). *Video streaming widgets*. Retrieved 2026-11-27, from https://thingsboard.io/docs/reference/widgets/video/overview/

[^tb-widgets]: ThingsBoard. (n.d.). *Widget library*. Retrieved 2026-11-27, from https://thingsboard.io/docs/user-guide/ui/widget-library/

[^tb-license]: ThingsBoard. (n.d.). *LICENSE*. Retrieved 2026-11-27, from https://raw.githubusercontent.com/thingsboard/thingsboard/master/LICENSE

[^tb-repo]: ThingsBoard. (n.d.). *thingsboard/thingsboard*. Retrieved 2026-11-27, from https://github.com/thingsboard/thingsboard

[^streampipes]: Apache Software Foundation. (n.d.). *apache/streampipes*. Retrieved 2026-11-27, from https://github.com/apache/streampipes

[^nodered-dash]: Node-RED. (2024, June 27). *node-red/node-red-dashboard* (deprecated). Retrieved 2026-11-27, from https://github.com/node-red/node-red-dashboard

[^flowfuse-dash]: FlowFuse. (n.d.). *FlowFuse/node-red-dashboard*. Retrieved 2026-11-27, from https://github.com/FlowFuse/node-red-dashboard

[^rerun]: Rerun. (n.d.). *rerun-io/rerun*. Retrieved 2026-11-27, from https://github.com/rerun-io/rerun

[^lichtblick]: Lichtblick Suite. (n.d.). *Lichtblick-Suite/lichtblick*. Retrieved 2026-11-27, from https://github.com/Lichtblick-Suite/lichtblick

[^foxglove-archived]: Foxglove. (2024, July 18). *foxglove/studio* (archived). Retrieved 2026-11-27, from https://github.com/foxglove/studio

[^plotjuggler]: PlotJuggler. (n.d.). *PlotJuggler/PlotJuggler*. Retrieved 2026-11-27, from https://github.com/PlotJuggler/PlotJuggler

[^openmct]: National Aeronautics and Space Administration. (n.d.). *Open MCT*. Retrieved 2026-11-27, from https://github.com/nasa/openmct

[^webviz]: Cruise Automation. (n.d.). *cruise-automation/webviz*. Retrieved 2026-11-27, from https://github.com/cruise-automation/webviz

[^frigate]: Frigate. (n.d.). *blakeblackshear/frigate*. Retrieved 2026-11-27, from https://github.com/blakeblackshear/frigate

[^zoneminder]: ZoneMinder. (n.d.). *ZoneMinder/zoneminder*. Retrieved 2026-11-27, from https://github.com/ZoneMinder/zoneminder

[^mediamtx]: mediamtx. (n.d.). *bluenviron/mediamtx*. Retrieved 2026-11-27, from https://github.com/bluenviron/mediamtx

[^go2rtc]: AlexxIT. (n.d.). *AlexxIT/go2rtc*. Retrieved 2026-11-27, from https://github.com/AlexxIT/go2rtc

[^ustreamer]: PiKVM. (n.d.). *pikvm/ustreamer*. Retrieved 2026-11-27, from https://github.com/pikvm/ustreamer

[^mjpg-streamer]: jacksonliam. (n.d.). *mjpg-streamer*. Retrieved 2026-11-27, from https://github.com/jacksonliam/mjpg-streamer

[^motion]: Motion Project. (n.d.). *Motion-Project/motion*. Retrieved 2026-11-27, from https://github.com/Motion-Project/motion

[^mjpeg-grafana]: Grafana Community. (n.d.). *Adding video stream to dashboard*. Retrieved 2026-11-27, from https://community.grafana.com/t/adding-video-stream-to-dashboard/2283

[^tensorboard]: TensorFlow. (n.d.). *tensorflow/tensorboard*. Retrieved 2026-11-27, from https://github.com/tensorflow/tensorboard

[^aim]: Aimhub. (n.d.). *aimhubio/aim*. Retrieved 2026-11-27, from https://github.com/aimhubio/aim

[^fiftyone]: Voxel51. (n.d.). *voxel51/fiftyone*. Retrieved 2026-11-27, from https://github.com/voxel51/fiftyone

[^wandb]: Weights & Biases. (n.d.). *wandb/wandb*. Retrieved 2026-11-27, from https://github.com/wandb/wandb

[^perspective]: OpenJS Foundation. (n.d.). *perspective-dev/perspective*. Retrieved 2026-11-27, from https://github.com/perspective-dev/perspective

[^uplot]: Leeoniya. (n.d.). *leeoniya/uPlot*. Retrieved 2026-11-27, from https://github.com/leeoniya/uPlot

[^panel]: HoloViz. (n.d.). *holoviz/panel*. Retrieved 2026-11-27, from https://github.com/holoviz/panel

[^streamlit]: Streamlit. (n.d.). *streamlit/streamlit*. Retrieved 2026-11-27, from https://github.com/streamlit/streamlit

[^gradio]: Gradio. (n.d.). *gradio-app/gradio*. Retrieved 2026-11-27, from https://github.com/gradio-app/gradio

[^fastrtc]: Gradio. (n.d.). *gradio-app/fastrtc*. Retrieved 2026-11-27, from https://github.com/gradio-app/fastrtc

[^netdata]: Netdata. (n.d.). *netdata/netdata*. Retrieved 2026-11-27, from https://github.com/netdata/netdata

[^openobserve]: OpenObserve. (n.d.). *openobserve/openobserve*. Retrieved 2026-11-27, from https://github.com/openobserve/openobserve

[^clickstack]: ClickHouse. (n.d.). *ClickStack*. Retrieved 2026-11-27, from https://github.com/ClickHouse/ClickStack

[^signoz]: SigNoz. (n.d.). *SigNoz/signoz*. Retrieved 2026-11-27, from https://github.com/SigNoz/signoz

[^perses]: Perses. (n.d.). *perses/perses*. Retrieved 2026-11-27, from https://github.com/perses/perses

[^srs]: SRS. (n.d.). *ossrs/srs*. Retrieved 2026-11-27, from https://github.com/ossrs/srs

[^livekit]: LiveKit. (n.d.). *livekit/livekit*. Retrieved 2026-11-27, from https://github.com/livekit/livekit

[^janus]: Meetecho. (n.d.). *meetecho/janus-gateway*. Retrieved 2026-11-27, from https://github.com/meetecho/janus-gateway

[^uptime-kuma]: Louis Lam. (n.d.). *louislam/uptime-kuma*. Retrieved 2026-11-27, from https://github.com/louislam/uptime-kuma

[^websocket-dashboard]: Reddit r/selfhosted. (n.d.). Real-time dashboard tools that push data via WebSocket. Retrieved 2026-11-27, from https://www.reddit.com/r/selfhosted/comments/10x8k8j/real_time_dashboard_tools_that_push_data_via/
