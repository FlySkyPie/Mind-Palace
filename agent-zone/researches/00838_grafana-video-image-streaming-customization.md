# Grafana 的趣味與特殊客製化：影像與視訊串流專題

> 本報告為獨立文件。所有內容以網路檢索（Web Search／Web Fetch）為依據，並於 2026-11-27 擷取。凡涉及 GitHub 專案者均標註星數，以利判斷社群關注度。

## 摘要

Grafana 本質上是一套「時間序列資料的視覺化工具」，它的面板（panel）是以量測值為輸入、以圖表為輸出的元件。因此「在 Grafana 裡面播放影像或視訊」是一件刻意違反設計初衷、卻因此充滿趣味的事：社群用兩種方式達成這件事——

1. **把影像當成外部內容嵌入**（iframe／`<video>`／`<img>` 標籤），影像本身不進入 Grafana 的資料模型。
2. **把影像的每個像素轉換成時間序列**，讓影像「真的」成為 Grafana 的資料，用折線圖與顏色覆寫（color override）畫出來。

前者是實務上常見的監控攝影機整合；後者則催生了「在 Grafana 裡玩 DOOM」、「在 Grafana 裡播整首 Rickroll」這類著名的黑客松作品。本報告依序整理：原生面板手法、外掛清單、串流協定與伴隨伺服器、具體整合專案、趣味／藝術類客製，最後附上延遲比較與批判性反思。

## 一、為什麼「在 Grafana 播影像」是有趣的挑戰

Grafana 的面板外掛架構（panel plugin）只接受資料來源查詢回傳的資料框架（data frame），面板負責把框架渲染成視覺元素。瀏覽器原生的 `<video>`、`<img>`、`<iframe>` 都不在資料框架的語意範圍內，所以：

- 若要走「正規路線」，就得把影像的內容**編碼成數值**（例如亮度、RGB 通道），再交給既有的圖表面板渲染。這正是 Prometheus 影片渲染器的做法。
- 若要走「務實路線」，就得**繞過面板的資料管線**，用純 HTML 模式或專用的 iframe／媒體外掛把外部串流掛上去。

這個「繞道」的張力，就是本主題大部分趣味的來源。Grafana Labs 自己在 2022 年的內部黑客松中證明了極端做法可行：把 DOOM 編譯成 WebAssembly，寫一個自訂資料來源把畫面像素當成時間序列送進 Grafana[^doom]。

## 二、原生面板手法（不裝外掛）

### 2.1 Text 面板（HTML／Markdown 模式）

Grafana 內建的 Text 面板支援 Markdown 與 HTML 渲染。最簡單的做法是：

- **靜態快照**：用 Markdown 圖片語法 `![Camera Feed](http://camera-ip/snapshot.jpg)`，面板會直接渲染圖片。
- **MJPEG 串流**：以 `<img src="http://camera-ip/video.mjpg">` 嵌入，但並非所有瀏覽器都會自動更新畫面。
- **iframe 嵌入**：以 `<iframe>` 指向串流伺服器的播放頁面。

**關鍵限制**：Grafana 預設會消毒（sanitize）HTML，`<iframe>` 會被過濾掉。要讓 iframe 生效，必須在 `grafana.ini` 設定 `disable_sanitize_html = true`，這是一個安全性風險，官方並不建議[^iframepanel]。因此若要在生產環境嵌入 iframe，建議改用專用的 iframe 外掛。

### 2.2 Canvas 面板

Canvas 面板是 Grafana 官方內建（自 Grafana 10 起，另於 13.3 起獨立為外掛）的「可組合式」視覺化，讓使用者在自由版面中放置矩形、文字、圖示、圖片、按鈕等元素，並把**任何屬性**（位置、顏色、文字、可見度）綁定到即時資料[^canvasdocs]。就影像而言，Canvas 支援：

- 整個畫布的**背景圖片**（URL 或固定值）
- 個別元素的**背景圖片**（URL）
- 自訂 SVG 圖示（放入 `public/img/icons` 後引用）
- 元素背景可綁定資料，隨閾值變色

Canvas 本身不是媒體播放器，但它是「資料驅動的美術版面」首選，常用於機房平面圖、感測器疊圖、機隊監控等[^canvasblog]。

## 三、媒體／影像／視訊外掛清單

### 3.1 Business Media（外掛 ID：`volkovlabs-image-panel`）

這是本主題最重要的一個外掛。它原名「Base64 Image/PDF」，由 Volkov Labs 開發，後更名 Business Media，並於 2025 年 9 月由 Grafana Labs 接手維護（Volkov Labs 被 Enerview.AI 收購後關閉）[^bizmedia][^volkovacq]。

| 項目 | 內容 |
|---|---|
| 外掛 ID | `volkovlabs-image-panel` |
| 現行維護者 | Grafana Labs（原 Volkov Labs） |
| 現行 repo | `grafana/business-media`（3 星）[^bizmediarepo] |
| 原始 repo | `VolkovLabs/business-media`（29 星，2025-09-26 封存）[^volkovrepo] |
| 授權 | Apache-2.0[^bizmediarepo] |
| 支援格式 | 圖片 PNG／JPG／GIF；影片 MP4／WEBM；音訊 MP3／OGG；文件 PDF[^bizmediarepo] |
| 資料來源 | base64 編碼內容，或直接 URL[^bizmediarepo] |
| 已簽章（Grafana Cloud） | 是，社群簽章，活躍實例約 27,279 個[^bizmedia] |

它與影像串流的關聯在於：只要你的資料來源能週期性地把**影像以 base64 形式**寫入（例如 Redis Streams、MQTT、Postgres），這個面板就能逐格顯示，形成近似 MJPEG 的連續播放效果[^rediscamera]。

### 3.2 Video 面板（外掛 ID：`innius-video-panel`）

innius 開發的專用影片外掛，支援三種模式[^innius][^inniusrepo]：

- **檔案／URL 模式**：直接播放 MP4 等影片檔 URL，支援 Grafana 樣板變數。
- **YouTube 模式**：填入 YouTube 影片 ID，可自動播放與循環。
- **iFrame 模式**：嵌入任意網址，**這是嵌入 IP 攝影機畫面的建議模式**。

| 項目 | 內容 |
|---|---|
| repo | `innius/grafana-video-panel`（17 星）[^inniusrepo] |
| 最後更新 | 1.0.7（2023-04-14）[^innius] |
| Grafana 需求 | >= 7.1.5[^innius] |
| 已簽章 | 是，活躍實例約 10,874 個[^innius] |

它不支援 RTSP／HLS／WebRTC 原生播放，但 iFrame 模式可掛上任何已經轉好協定的播放頁面。缺點是自 2023 年後未再維護。

### 3.3 HTML Graphics（外掛 ID：`gapit-htmlgraphics-panel`）

gapit 開發的通用 HTML／SVG 渲染面板，可讓使用者撰寫自訂 HTML 與 JavaScript。雖然不是媒體外掛，但可自行嵌入 `<video>` 標籤並搭配 hls.js 等前端函式庫[^gapit]。

| 項目 | 內容 |
|---|---|
| repo | `gapitio/gapit-htmlgraphics-panel`（83 星）[^gapitrepo] |
| 最後更新 | 2.2.3（2025-11-12）[^gapitrepo] |
| Grafana 需求 | >= 8.2.0[^gapit] |
| 已簽章 | 是，活躍實例約 61,674 個（三者中最高）[^gapit] |

### 3.4 iframe 面板（`nmcclain-iframe-panel`）

nmcclain 開發的專用 iframe 外掛，是「不想關閉 HTML 消毒」時的替代方案，支援縮放、pointer-events 控制與 Grafana 變數，需 Grafana 10 以上[^nmcclain][^iframepanel]。

| 項目 | 內容 |
|---|---|
| repo | `nmcclain/nmcclain-iframe-panel`（25 星）[^nmcclain] |

### 3.5 Ajax 面板（`ryantxu/ajax-panel`）

ryantxu 開發的通用面板，支援 GET／POST／iFrame 三種模式，可定時抓取攝影機的 HTTP 快照端點，或嵌入攝影機的網頁介面[^ajaxpanel]。

| 項目 | 內容 |
|---|---|
| repo | `ryantxu/ajax-panel`（158 星）[^ajaxpanel] |
| 授權 | MIT[^ajaxpanel] |

**小結**：三個已上架 Grafana 官方目錄的媒體相關外掛（Business Media、Video、HTML Graphics）皆為社群簽章並可用於 Grafana Cloud，但**沒有任何一個原生支援 RTSP／HLS／WebRTC**；串流協定一律要靠 iframe 或自訂 HTML 承接[^bizmedia][^innius][^gapit]。

## 四、串流協定與伴隨伺服器

瀏覽器無法直接播放 RTSP，因此要把 IP 攝影機畫面帶進 Grafana，通常需要一台「協定轉換」的伴隨伺服器。

### 4.1 go2rtc（超低延遲首選）

`AlexxIT/go2rtc` 是一支 Go 語言撰寫、零相依的串流伺服器，主打最低延遲[^go2rtc]。

| 項目 | 內容 |
|---|---|
| repo | `AlexxIT/go2rtc`（14.8k 星）[^go2rtc] |
| 最新版本 | v1.9.15（2026-10-25）[^go2rtc] |
| 授權 | MIT[^go2rtc] |
| 支援輸入 | rtsp、rtmp、webrtc、mpjpeg、onvif、hls、mjpeg、mpegts，以及數十種私有協定與裝置（alsa／v4l2）[^go2rtc] |
| 支援輸出 | webrtc、hls、rtsp、rtmp、mp4、mpjpeg、mpegts、jpeg 等[^go2rtc] |

內建 FFmpeg 轉碼支援，並提供 Web UI（預設埠 1984）與 `stream.html` 播放頁，可指定 `mode=webrtc` 等輸出模式[^livecamera]。

### 4.2 MediaMTX

`bluenviron/mediamtx`（原名 rtsp-simple-server）是另一款零相依的媒體伺服器，支援 Media-over-QUIC、SRT、WebRTC、RTSP、RTMP、HLS、MPEG-TS、RTP，可自動在不同協定間轉換[^mediamtx]。社群另有 `PsymoNiko/mediamtx-dashboard`（64 星）提供 Next.js 管理介面與內建 Prometheus／Grafana 可觀測性整合[^mediamtxdash]。

### 4.3 NGINX RTMP（HLS／DASH 路線）

傳統做法：`ffmpeg` 從攝影機拉 RTSP，轉碼成 H.264 後以 RTMP 推給內建 RTMP 模組的 NGINX，再由 NGINX 輸出 HLS／DASH，最後在 Grafana 的 Text 面板用 Video.js 播放[^rtmpdash]。延遲約 10 秒以上，明顯高於 WebRTC。

## 五、具體整合專案

### 5.1 grafana-livecamera-rtsp-webrtc

| 項目 | 內容 |
|---|---|
| repo | `cxnturi0n/grafana-livecamera-rtsp-webrtc`（58 星）[^livecamera] |
| 授權 | MIT[^livecamera] |
| 架構 | RTSP 攝影機 → go2rtc → WebRTC → Grafana Text 面板 iframe[^livecamera] |

做法是把 iframe 指向 `http://go2rtc-host:1984/stream.html?src=串流名稱&mode=webrtc`，並附上 `docker-compose.yaml` 一鍵部署。作者實測延遲幾乎無法察覺（低於 1 秒）[^livecamera]。

### 5.2 grafana-livecamera-rtmp-hls-dash

| 項目 | 內容 |
|---|---|
| repo | `cxnturi0n/grafana-livecamera-rtmp-hls-dash`（6 星）[^rtmpdash] |
| 授權 | MIT[^rtmpdash] |
| 架構 | RTSP → ffmpeg → NGINX+RTMP → HLS／DASH → Grafana Text 面板（Video.js）[^rtmpdash] |
| 延遲 | 約 10 秒以上[^rtmpdash] |

### 5.3 Redis Camera AI（結合 AI 推論）

| 項目 | 內容 |
|---|---|
| repo | `RedisGrafana/redis-camera-ai`（25 星）[^rediscamera] |
| 授權 | Apache-2.0[^rediscamera] |
| 架構 | 攝影機 → Python／OpenCV → Redis Streams → AI 推論（YOLO／RedisAI）→ Grafana Business Media 面板[^rediscamera] |

這個專案把每一格畫面以 base64 JPEG 存入 Redis Streams，再用 Business Media 面板播放，同時跑物件偵測，把「畫面」與「指標（佇列長度、人數等）」放在同一個儀表板上[^rediscamera]。

## 六、趣味與藝術類客製化

### 6.1 DOOM in Grafana（93 星）

2022 年 3 月 Grafana Labs 黑客松作品，由 Bogdan Matei、Domas Lapinskas、Kostas Pelelis 完成：把 DOOM 以 Emscripten 編譯成 WebAssembly，寫一個自訂「Doom 資料來源」把像素以時間序列送入 Grafana，用 256 條時間序列（每種顏色一條）在約 30 FPS 下渲染。鍵盤輸入會經由資料來源回傳給 WASM 遊戲引擎，因此是**可實際遊玩**的[^doom][^doomrepo]。

| 項目 | 內容 |
|---|---|
| repo | `grafana-cold-storage/doom-datasource`（93 星，已封存）[^doomrepo] |
| 可玩展示 | `play.grafana.org` 上的 Doom 全解析度／半解析度儀表板[^doom] |

### 6.2 Prometheus 影片渲染器（110 星）

Jacob Colvin（MacroPower）的作品，把影片每一格的像素編碼成 Prometheus 指標，再用 Grafana 的 timeseries 面板與顏色覆寫還原畫面[^pvrr][^pvrrrepo]。

| 項目 | 內容 |
|---|---|
| repo | `MacroPower/prometheus_video_renderer`（110 星）[^pvrrrepo] |
| 說明 | 「Render videos using Prometheus and Grafana, e.g. Bad Apple.」[^pvrrrepo] |
| 模式 | Bitmap（亮／暗二值）、Grayscale（灰階）、RGB（三通道偏移指標）[^pvrr] |
| 面板型別 | Grafana 8.x 用 `timeseries`，舊版用 `graphPanel`[^pvrr] |
| 顏色覆寫 | 指標命名如 `r128`、`g64`、`b0`、`y200`，以 `byName` 比對器套用 `fixed` 顏色，例如 `rgba(l,0,0,1)`（紅）、`rgba(l,l,l,1)`（灰）[^pvrr] |

著名的應用是「用 Prometheus 與 Grafana Rickroll 朋友」——把 Rick Astley 的《Never Gonna Give You Up》整首渲染進儀表板。另有案例把 2 小時的 Prometheus Dev Summit 錄影以 24 FPS、175,000 格、約 30 GB 指標渲染出來，耗時三天[^pvrrblog]。經典動畫《Bad Apple》也有人在 Prometheus 上重現[^badapple]。

### 6.3 Quest World：文字冒險遊戲（52 星）

Grafana Labs 官方專案，把「文字冒險遊戲」與可觀測性結合：玩家要探索地圖、與 NPC 對話、完成任務，但**必須查看 Grafana 儀表板**才能取得線索（例如查看鍛造爐溫度、翻查日誌）。技術上以 Python 撰寫並用 OpenTelemetry 埋點，後端為 Grafana Alloy／Loki／Tempo／Prometheus，主要作為 CNCF 與 GrafanaCon 的教學示範[^adventure]。

### 6.4 GTA 風格城市（社群）

社群成員在 Grafana 面板中打造 GTA 風格的 3D 城市，並在第二部把 SolarWinds 監控節點與建築物以 SQL 對應：節點回報 Down 時，對應建築物的外觀也會反映該狀態。屬於社群論壇實驗，無獨立 repo[^gta1][^gta2]。

### 6.5 Shape Renderer：p5.js 資料藝術

由日本宇宙航空研究開發機構（JAXA）旗下的 ISAS 開發的 `shaperenderer-panel`，讓使用者在 Grafana 面板中用 **p5.js** 組合互動式 2D 圖形（點、線、矩形、橢圓、三角形、多邊形、圖片、文字），每個幾何屬性都可綁定即時查詢結果。授權為 LGPL-3.0。這實質上把 Grafana 當成極簡的圖形／遊戲渲染器，可做出資料驅動的生成藝術[^shaperenderer]。

### 6.6 Flowcharting 外掛（1.0k 星）

`algenty/grafana-flowcharting` 讓使用者以 draw.io 在 Grafana 中繪製複雜圖表（架構圖、平面圖、UML），並把即時資料綁定到顏色、形狀、可見度，甚至觸發 API 呼叫。雖偏實用，但常被用來製作具藝術感的儀表板[^flowcharting]。

### 6.7 儀表板當桌布（25 星）

`luizbizzio/grafana-wallpaper` 提供逐步指南，用開源的 Lively Wallpaper 把 Grafana 儀表板變成 Windows 的動態桌布：啟用匿名驗證，將儀表板網址加上 `&kiosk=tv` 與 `&refresh=5s` 參數即可[^wallpaper]。

### 6.8 自訂 CSS 與主題（Boom Theme，100 星）

`yesoreyeram/yesoreyeram-boomtheme-panel` 曾允許自訂整個儀表板的 CSS、明暗主題背景圖、外部樣式表與漸層背景。雖已封存（Grafana 之後提供原生主題支援），社群仍常引用它作為「工廠產線儀表板換成海灘背景」這類需求的來源[^boomtheme][^beachbg]。

## 七、Kiosk：把儀表板放上電視牆

`grafana/grafana-kiosk`（498 星，官方專案）是讓 Raspberry Pi、NUC 等裝置變成專用 Grafana 展示機的工具，以 Go 撰寫[^kiosk]。

| 項目 | 內容 |
|---|---|
| repo | `grafana/grafana-kiosk`（498 星）[^kiosk] |
| 最新版本 | v1.0.13（2026-09-11）[^kiosk] |
| 登入方式 | 匿名、本機、Grafana Cloud、OAuth、API key、AWS、Azure AD[^kiosk] |
| Kiosk 模式 | `full`（無導覽列）、`tv`（無側邊欄）、`disabled`（完整介面）[^kiosk] |
| 特色 | 面板自動適配螢幕、LXDE 自動設定（關閉螢幕保護、隱藏游標）、多螢幕、播放清單、systemd 整合、headless 模式[^kiosk] |

另有社群方案 `Josh-McFarlin/raspi-grafana-kiosk`，提供 Raspberry Pi 自動登入、Chromium kiosk 模式、API key 認證、當機自動重啟等腳本[^raspikiosk]。Grafana 本身也支援在網址後加 `?kiosk` 或 `?kiosk=tv` 直接進入展示模式[^kioskblog]。

## 八、延遲與方案比較

| 方案 | 協定 | 延遲 | 需外掛 | 複雜度 | 適用情境 |
|---|---|---|---|---|---|
| Video 面板（innius） | MP4／WebM／iframe | 檔案播放無延遲 | 是 | 低 | 影片檔、YouTube、嵌入攝影機網頁 |
| Business Media | base64／URL | 依資料來源 | 是 | 中 | 資料庫／Redis 的逐格影像 |
| Ajax 面板 | HTTP 快照輪詢 | 輪詢間隔 | 是 | 低 | 週期性快照 |
| go2rtc + WebRTC | RTSP → WebRTC | 低於 1 秒 | 否（Text 面板） | 中 | 超低延遲即時監控 |
| NGINX RTMP + HLS／DASH | RTSP → HLS／DASH | 約 10 秒以上 | 否（Text 面板） | 中高 | 相容性優先、可接受延遲 |
| Redis Camera AI | OpenCV → base64 | 依管線 | 是 | 高 | 影像＋AI 推論＋指標 |
| 原生 Text／HTML | MJPEG、iframe、`<video>` | 不一 | 否 | 低 | 快速嵌入（需注意 HTML 消毒） |
| Prometheus 影片渲染 | 像素 → 時間序列 | 依抓取間隔 | 否 | 高 | 純趣味、資料藝術 |

### 架構示意

```mermaid
flowchart LR
  CAM["IP 攝影機<br/>RTSP 輸出"] --> SRV{"協定轉換伺服器"}
  SRV -->|go2rtc / WebRTC| G2["go2rtc<br/>埠 1984"]
  SRV -->|MediaMTX| MTX["MediaMTX<br/>WebRTC / HLS"]
  SRV -->|NGINX RTMP| NX["HLS / DASH<br/>約 10 秒延遲"]
  G2 --> PANEL["Grafana<br/>Text 面板 iframe<br/>或 Video 面板"]
  MTX --> PANEL
  NX --> PANEL
  PANEL --> KIOSK["grafana-kiosk<br/>Raspberry Pi / NUC"]
  KIOSK --> TV["電視牆 / HDMI 螢幕"]

  DB[("Redis Streams<br/>base64 影像格")] --> BM["Business Media 面板"]
  BM --> PANEL
```

## 九、批判性反思

1. **外掛生態正在整併**：Business Media 由 Volkov Labs 轉手 Grafana Labs，原始 repo 已於 2025-09-26 封存。任何依賴該外掛的儀表板，長期應追蹤新 repo（`grafana/business-media`）而非舊位址。此外新 repo 僅 3 星，星數在此並不能反映實際使用量——官方目錄顯示活躍實例約 27,279 個，因此**以外掛的實例數（installation count）判斷普及度比星數更可靠**[^bizmedia][^bizmediarepo][^volkovacq]。
2. **維護狀態落差極大**：innius Video 面板自 2023-04 未更新，卻仍有超過一萬個活躍實例；HTML Graphics 則在 2025-11 仍持續更新。選擇外掛時應同時檢視「最後更新日」與「Grafana 版本需求」，而非只看功能列表[^innius][^gapit]。
3. **來源時效性**：go2rtc 的最新版本為 v1.9.15（2026-10-25），屬高度活躍專案；相對地，社群教學文（例如 Rickroll 部落格）多為 2021 年前後，其中的面板型別與 Grafana 版本已明顯過時，程式碼需自行調整[^go2rtc][^pvrrblog]。
4. **趣味專案多為封存狀態**：DOOM 資料來源位於 `grafana-cold-storage` 組織，已封存；它們的價值在於「示範可行性」與啟發，而非可長期依賴的生產元件[^doomrepo]。
5. **安全性取捨**：以 `disable_sanitize_html = true` 換取 iframe 能力，等於關閉 Grafana 對 HTML 的防護，對多人共用的 Grafana 實例是實質風險。官方與社群一致建議改用專用 iframe 外掛[^iframepanel][^nmcclain]。
6. **低星數但值得關注**：`grafana-livecamera-rtmp-hls-dash` 僅 6 星、`shaperenderer-panel` 星數未公開，但前者提供 HLS／DASH 的完整參考實作，後者來自 JAXA 的官方機構開發，兩者的技術內容仍具參考價值，不應僅以星數否定[^rtmpdash][^shaperenderer]。

## 參考文獻

[^doom]: Grafana Labs. (2022, March 29). Can Grafana run Doom? Retrieved 2026-11-27, from https://grafana.com/blog/can-grafana-run-doom/
[^doomrepo]: grafana-cold-storage. (n.d.). doom-datasource [Source code]. Retrieved 2026-11-27, from https://github.com/grafana-cold-storage/doom-datasource
[^pvrr]: MacroPower. (n.d.). prometheus_video_renderer [Source code]. Retrieved 2026-11-27, from https://github.com/MacroPower/prometheus_video_renderer
[^pvrrrepo]: MacroPower. (n.d.). prometheus_video_renderer: Render videos using Prometheus and Grafana, e.g. Bad Apple [Source code]. Retrieved 2026-11-27, from https://github.com/MacroPower/prometheus_video_renderer
[^pvrrblog]: Grafana Labs. (2021, April 1). How to use Grafana and Prometheus to rickroll your friends (or enemies). Retrieved 2026-11-27, from https://grafana.com/blog/how-to-use-grafana-and-prometheus-to-rickroll-your-friends-or-enemies/
[^badapple]: MacroPower. (n.d.). Bad Apple in Prometheus [Video]. Retrieved 2026-11-27, from https://www.youtube.com/watch?v=ApJxFprSTqA
[^adventure]: Grafana Labs. (2024, November 20). Metrics, logs, traces, and mayhem: Introducing an observability adventure game powered by Grafana Alloy and OTel. Retrieved 2026-11-27, from https://grafana.com/blog/2024/11/20/metrics-logs-traces-and-mayhem-introducing-an-observability-adventure-game-powered-by-grafana-alloy-and-otel/
[^gta1]: Grafana Community. (n.d.). I tried building a GTA-style game in Grafana. Retrieved 2026-11-27, from https://community.grafana.com/t/i-tried-building-a-gta-style-game-in-grafana/164985
[^gta2]: Grafana Community. (n.d.). Grand Theft Availability part 2: Real monitoring data, playable demo. Retrieved 2026-11-27, from https://community.grafana.com/t/grand-theft-availability-part-2-real-monitoring-data-playable-demo/165109
[^shaperenderer]: Institute of Space and Astronautical Science, Japan Aerospace Exploration Agency. (n.d.). shaperenderer-panel [Source code]. Retrieved 2026-11-27, from https://github.com/darts-isas/shaperenderer-panel
[^flowcharting]: algenty. (n.d.). grafana-flowcharting [Source code]. Retrieved 2026-11-27, from https://github.com/algenty/grafana-flowcharting
[^wallpaper]: luizbizzio. (n.d.). grafana-wallpaper [Source code]. Retrieved 2026-11-27, from https://github.com/luizbizzio/grafana-wallpaper
[^boomtheme]: yesoreyeram. (n.d.). yesoreyeram-boomtheme-panel [Source code]. Retrieved 2026-11-27, from https://github.com/yesoreyeram/yesoreyeram-boomtheme-panel
[^beachbg]: Grafana Community. (n.d.). Use dashboard background image in either light or dark theme. Retrieved 2026-11-27, from https://community.grafana.com/t/use-dashboard-background-image-in-either-light-or-dark-theme/19659
[^canvasdocs]: Grafana Labs. (n.d.). Canvas. Retrieved 2026-11-27, from https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/canvas/
[^canvasblog]: Grafana Labs. (n.d.). Canvas panel in Grafana: Create custom visualizations with all the latest features. Retrieved 2026-11-27, from https://grafana.com/blog/canvas-panel-in-grafana-create-custom-visualizations-with-all-the-latest-features/
[^bizmedia]: Grafana Labs. (n.d.). Business Media. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/volkovlabs-image-panel/
[^bizmediarepo]: Grafana Labs. (n.d.). business-media [Source code]. Retrieved 2026-11-27, from https://github.com/grafana/business-media
[^volkovrepo]: Volkov Labs. (n.d.). business-media [Source code]. Retrieved 2026-11-27, from https://github.com/VolkovLabs/business-media
[^volkovacq]: Grafana Community. (n.d.). VolkovLabs acquisition: What does it mean for Grafana users? Retrieved 2026-11-27, from https://community.grafana.com/t/volkovlabs-acquisition-what-does-it-mean-for-grafana-users/157946
[^innius]: Grafana Labs. (n.d.). Video. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/innius-video-panel/
[^inniusrepo]: innius. (n.d.). grafana-video-panel [Source code]. Retrieved 2026-11-27, from https://github.com/innius/grafana-video-panel
[^gapit]: Grafana Labs. (n.d.). HTML graphics. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/gapit-htmlgraphics-panel/
[^gapitrepo]: gapit. (n.d.). gapit-htmlgraphics-panel [Source code]. Retrieved 2026-11-27, from https://github.com/gapitio/gapit-htmlgraphics-panel
[^nmcclain]: McClain, N. (n.d.). nmcclain-iframe-panel [Source code]. Retrieved 2026-11-27, from https://github.com/nmcclain/nmcclain-iframe-panel
[^iframepanel]: McClain, N. (n.d.). iFrame panel for Grafana. Retrieved 2026-11-27, from https://www.nedmcclain.com/iframe-panel-for-grafana/
[^ajaxpanel]: ryantxu. (n.d.). ajax-panel [Source code]. Retrieved 2026-11-27, from https://github.com/ryantxu/ajax-panel
[^go2rtc]: AlexxIT. (n.d.). go2rtc [Source code]. Retrieved 2026-11-27, from https://github.com/AlexxIT/go2rtc
[^mediamtx]: bluenviron. (n.d.). mediamtx [Source code]. Retrieved 2026-11-27, from https://github.com/bluenviron/mediamtx
[^mediamtxdash]: PsymoNiko. (n.d.). mediamtx-dashboard [Source code]. Retrieved 2026-11-27, from https://github.com/PsymoNiko/mediamtx-dashboard
[^livecamera]: cxnturi0n. (n.d.). grafana-livecamera-rtsp-webrtc [Source code]. Retrieved 2026-11-27, from https://github.com/cxnturi0n/grafana-livecamera-rtsp-webrtc
[^rtmpdash]: cxnturi0n. (n.d.). grafana-livecamera-rtmp-hls-dash [Source code]. Retrieved 2026-11-27, from https://github.com/cxnturi0n/grafana-livecamera-rtmp-hls-dash
[^rediscamera]: RedisGrafana. (n.d.). redis-camera-ai [Source code]. Retrieved 2026-11-27, from https://github.com/RedisGrafana/redis-camera-ai
[^kiosk]: Grafana Labs. (n.d.). grafana-kiosk [Source code]. Retrieved 2026-11-27, from https://github.com/grafana/grafana-kiosk
[^kioskblog]: Grafana Labs. (n.d.). Grafana tutorial: How to create kiosks to display dashboards on a TV. Retrieved 2026-11-27, from https://grafana.com/blog/grafana-tutorial-how-to-create-kiosks-to-display-dashboards-on-a-tv/
[^raspikiosk]: McFarlin, J. (n.d.). raspi-grafana-kiosk [Source code]. Retrieved 2026-11-27, from https://github.com/Josh-McFarlin/raspi-grafana-kiosk
