# 純網頁式（Web-based）開源機器人即時視覺化與遙操作方案調查

## 摘要

本報告調查「**僅限瀏覽器存取（web-based）**」的自由暨開源軟體（FOSS）方案，聚焦機器人／自駕車領域的即時（real-time）資料視覺化、即時影像串流（live image／video streaming）與遙操作（teleoperation）。

通用視覺化平台 Grafana 雖可在瀏覽器中使用，但對影像串流與機器人語意（ROS topic、TF、點雲、URDF）並非原生支援，需以 `go2rtc` 等中介轉為 WebRTC 再以 `iframe` 嵌入，且 Grafana Live 僅串流結構化資料而非視訊影格[^graflive]。因此純網頁的機器人方案有其獨立價值。

調查結果可歸為五類：(1) 純網頁 ROS 視覺化／控制工具（Vizanti、rvizweb、rosboard）；(2) 具網頁版本的桌上型工具（Lichtblick、Rerun、PlotJuggler）；(3) 網頁遙操作與影像串流基礎層（WebRTC 系列、`web_video_server`、`rosbridge_suite`、LiveKit Portal）；(4) 網頁任務控制框架（NASA Open MCT、Yamcs）；(5) 網頁自駕 HMI（Apollo Dreamview+）。其中**能同時提供「瀏覽器即時影像＋搖桿遙操作」且完全自架的方案，以 Vizanti 最具代表性**[^vizanti]。

```mermaid
flowchart LR
    A[瀏覽器 Browser] --> B{方案類型}
    B --> C[純網頁 ROS 工具]
    B --> D[有網頁版的桌面工具]
    B --> E[影像／遙操作基礎層]
    B --> F[任務控制框架]
    B --> G[自駕 HMI]
    C --> C1[Vizanti]
    C --> C2[rvizweb]
    C --> C3[rosboard]
    D --> D1[Lichtblick Web]
    D --> D2[Rerun Web Viewer]
    D --> D3[PlotJuggler WASM]
    E --> E1[web_video_server]
    E --> E2[rosbridge_suite]
    E --> E3[LiveKit Portal]
    F --> F1[NASA Open MCT]
    F --> F2[Yamcs]
    G --> G1[Apollo Dreamview+]
```

---

## 一、純網頁 ROS 視覺化與控制工具（web-native）

此類工具本身就是網頁應用程式，透過瀏覽器存取，不需安裝桌面軟體。

### 1. Vizanti（最貼近本調查需求）

Vizanti 是單頁網頁應用（SPA），以後端 Flask 搭配 rosbridge 運作，瀏覽器存取 `http://<主機IP>:5000` 即可使用，採 **BSD 3-Clause** 授權，星數約 276，支援 ROS 1（Noetic）與 ROS 2（Humble／Jazzy／Lyrical）[^vizanti]。

- **即時影像**：內建 **CompressedImage** 小工具，訂閱 `sensor_msgs/msg/CompressedImage`，支援 JPEG／PNG／TIFF／WebP 等壓縮格式，顯示解析度、速率、頻寬、畫格資訊，並可處理深度影像，能在地圖畫布上定位、縮放、旋轉疊加[^vizanti]。
- **遙操作**：Teleop 小工具提供螢幕虛擬搖桿（NippleJS），發布至 `/cmd_vel`（Twist 或 TwistStamped）；支援差速、阿克曼、全向、高度（UAV）、pan/tilt、pitch/roll 等驅動預設；具可設定之速度與加速度斜坡、可重綁按鍵、航點／任務規劃（點擊地圖派送導航目標）、InitialPose 設定，以及**失去焦點即停止**、即時停止、可鎖定搖桿等安全機制[^vizanti]。
- **其他**：衛星影像（離線圖磚快取）、TF 視覺化、機器人模型、地圖、LaserScan、PointCloud2、里程計、GPS、電池、高度計、速率表、診斷、rosbag 控制[^vizanti]。

### 2. rvizweb（OSRF）

由 Open Source Robotics Foundation 維護，定位為「瀏覽器上的 RViz」，採 **Apache 2.0** 授權，星數約 320，以 Polymer／Web Component 建構，瀏覽器存取 `http://localhost:8001/rvizweb/www/index.html`[^rvizweb]。

- 支援 2D／3D 標記、機器人模型（URDF）、互動式標記、深度點雲（透過 `web_video_server` ＋ `depthcloud_encoder` 將 RGB 與深度流合成 3D 串流）、JSON 啟動設定與 Docker[^rvizweb]。
- **限制**：偏向視覺化，**無內建遙操作／搖桿小工具**；技術棧較舊（Polymer 1.x、Bower、Node 8），處於維護模式[^rvizweb]。原始 `code-iai/rvizweb` 位置已 404，應以 `osrf/rvizweb` 為準[^rvizweb]。

### 3. rosboard

rosboard 是輕量 ROS 節點，讓機器人本身成為網頁伺服器，瀏覽器存取 `http://<機器人IP>:8888/`，支援 ROS1／ROS2，對行動裝置友善，依賴極少（Tornado）[^rosboard]。以 WebSocket 搭配 JPEG 壓縮傳輸影像，**不使用 WebRTC**，功能限於 2D 繪圖與影像，無 3D 與遙操作[^rosboard]。

---

## 二、具網頁版本的桌上型工具（桌面＋瀏覽器雙模式）

此類工具原本為桌面應用，但提供瀏覽器版本，故仍屬 web-based 範疇。

### 1. Lichtblick（網頁版）

Lichtblick 為 Foxglove Studio 的開源分支（官方聲明「originally began as a fork of Foxglove Studio」），採 **MPL-2.0** 開放核心授權，星數約 1.3k[^lichtblick]。官方明言提供「瀏覽器或桌面應用」兩種形式，網頁版位於 `lichtblick-suite.github.io/lichtblick`，儲存庫含 `web/` 目錄，並有 Docker 映像 `ghcr.io/lichtblick-suite/lichtblick:latest`[^lichtblick]。支援 MCAP 與 ROS 1／2，面板生態與 Foxglove 相近（含影像面板）[^lichtblick]。

### 2. Rerun（瀏覽器檢視器）

Rerun 以 Rust 撰寫，採 **MIT 與 Apache-2.0 雙授權**，星數約 11.9k，為本調查星數最高者[^rerun]。官方提供瀏覽器檢視器 `rerun.io/viewer`，可經 `rr.spawn()` 或遠端連線在瀏覽器中顯示多模態資料，支援 MCAP 與 ROS 1／2；商業化的 Rerun Hub 為專有[^rerun]。

### 3. PlotJuggler（WebAssembly 版）

PlotJuggler 為 C++／Qt 撰寫之擴充式多模態視覺化平台，原始碼採 **MPL-2.0**，但**瀏覽器 WebAssembly 版因 Qt 之 GPL-3.0 外掛而採 GPL-3.0**，星數約 6.4k[^plotjuggler]。官方提供 `app.plotjuggler.io`，為同一多執行緒 C++ 應用編譯為 WebAssembly、以 WebGL2 硬體加速，首次下載小於 16 MB，無需安裝與帳號[^plotjuggler]。支援時間序列、XY 圖、3D 場景、影像、視訊、點雲、URDF，即時串流來源含 ROS 2、MQTT、ZeroMQ、WebSocket、WebRTC[^plotjuggler]。

### 4. Webviz（僅網頁）

Webviz 由 Cruise 自動駕駛團隊開源，採 **Apache 2.0**，星數約 2.3k，為 **web-only** 工具[^webviz]。可於瀏覽器播放 ROS bag 並經 `rosbridge_server` 即時連線機器人；面板含 2D／3D 場景（`regl-worldview`）、點雲、影像／視訊檢視器、繪圖、遙操作（鍵盤／搖桿）、診斷等，可離線部署[^webviz]。官方表示 Cruise 不提供商業支援、社群支援為臨時性質，實質上已被 Foxglove Studio 取代[^webviz]。外流的 Foxglove 商業網頁版 `app.foxglove.dev` 雖為瀏覽器存取，但屬**專有 SaaS**，不列入 FOSS[^foxstudio_arch]。

---

## 三、網頁影像串流與遙操作基礎層（自建儀表板的積木）

此類並非完整儀表板，而是構成網頁機器人介面的必要元件。

| 專案 | 授權 | 星數 | 角色 |
|---|---|---|---|
| `RobotWebTools/web_video_server` | BSD 3-Clause | 約 389 | 將 ROS 影像主題以 MJPEG／PNG／VP8／VP9／H264 經 HTTP 串流至瀏覽器，網頁介面於 8080 埠[^webvideo] |
| `RobotWebTools/rosbridge_suite` | BSD 3-Clause | 約 1.3k | ROS 1／2 之 JSON／WebSocket 橋接，事實標準，支撐 Vizanti、rvizweb[^rosbridge] |
| `RobotWebTools/roslibjs` | BSD 3-Clause | 約 833 | 瀏覽器端 JavaScript API（主題／服務／TF／參數），幾乎所有網頁 ROS 工具的基礎[^roslibjs] |
| `RobotWebTools/ros3djs` | BSD 3-Clause | 約 450 | 基於 Three.js 的 3D 視覺化（URDF、TF、點雲）[^ros3djs] |
| `RobotWebTools/ros2-web-bridge` | Apache 2.0 | 約 246 | 早期 ROS 2 WebSocket 橋接（Node.js），**已於 2025-11-26 封存**，官方建議改用 `rosbridge_suite`[^ros2wsbridge] |

**WebRTC 遙操作層**（瀏覽器端低延遲影像與雙向控制）：

- **LiveKit Portal**（`livekit/portal`，Apache 2.0，星數約 45）：定位為「A Simple Transport Layer For Teleoperation And Inference」，提供低延遲 WebRTC 視訊、控制仲裁、同步觀測、共用時鐘、資料記錄；支援 WebRTC／PNG／RAW／MJPEG 輸出[^livekit_portal]。
- **LiveKit ROS Portal**（`livekit/ros-portal`，Apache 2.0，星數約 11）：將 ROS 2 圖與 LiveKit 房間互連，將 `sensor_msgs/msg/Image` 以 WebRTC 視訊串流，並可透過 LiveKit RPC 轉發 service 呼叫；支援 ROS 2 Humble／Jazzy／Kilted／Lyrical[^livekit_ros_portal]。LiveKit 官網設有 Robotics 分類頁，強調「Ultra low latency video, audio, and data」與人類在環（human-in-the-loop）接管[^livekit_robotics]。
- **MediaMTX**（MIT，約 20.8k）：通用媒體伺服器，支援 WebRTC／RTSP／RTMP／SRT／HLS，常作為機器人鏡頭 WebRTC 中繼[^mediamtx]。
- **go2rtc**（MIT，約 14.8k）：主打 IP 攝影機串流，支援 WebRTC 與雙向音訊，亦常被用來把 RTSP 嵌入 Grafana[^go2rtc]。

---

## 四、網頁任務控制框架

源自航太任務控制，天生支援「瀏覽器中的即時遙測＋即時影像＋指令下達」。

### 1. NASA Open MCT

NASA 開發，明確定位為「A web based mission control framework」，採 **Apache 2.0**，星數約 13.2k，以 `npm start` 啟動後於 `http://localhost:8080/` 存取[^openmct]。官方描述可顯示「串流與歷史資料、**影像（imagery）**、時間軸、程序」等，並用於「實驗性**漫遊車（rover）**系統」及 NASA Ames 的月球漫遊車任務概念，可能性清單涵蓋機器人與無人機[^openmct]。另有與 Yamcs 整合的外掛。

### 2. Yamcs

由 Space Applications Services 開發之 Java 任務控制框架，採 **AGPL-3.0**，星數約 339，內含 `yamcs-web/` 模組，啟動後於 `http://localhost:8090` 使用瀏覽器介面[^yamcs]。提供資料聚合、處理、synoptic 顯示、警報、事件、任務時間軸，支援 CCSDS、**ROS 2** 與 SCPI[^yamcs]。影像能力偏間接，核心強項為封包層級遙測與指令[^yamcs]。

> 註：OpenC3 COSMOS（星數約 272）亦有瀏覽器介面，但採 **OpenC3 Builder's License V2**（衍生自 Elastic License 2.0，非 OSI 認可之開源授權），嚴格而言不算 FOSS，故不列入[^cosmos]。

---

## 五、網頁自駕 HMI

### Apollo Dreamview／Dreamview+

百度 Apollo 為 Apache 2.0 開源自駕平台，星數約 26.9k，其 HMI 為**純網頁應用**，官方描述為「A web-based dynamic 3D rendering of the monitored messages」，無原生桌面用戶端[^apollo][^dreamview_plus]。Apollo 9.0 起推出 **Dreamview+**（React 18＋TypeScript），提供模式（modes）、可自訂面板佈局與資源中心[^dreamview_plus]。

- **即時影像串流**：後端 `perception_camera_updater` 模組訂閱 `apollo::drivers::Image` 與 `CompressedImage`，結合定位資料將 HD 地圖投影至相機視圖，再經 WebSocket 推送前端[^dreamview_cam]。
- **即時感測資料**：定位、底盤狀態、規劃軌跡、監控、感知障礙物、預測、路由、點雲與相機影像[^dreamview_plus]。
- **遙操作**：Dreamview+ 本身為視覺化／HMI，遙操作來自 `modules/external_command` 指令介面，非面板內建[^apollo_extcmd]。

對照 Autoware（Apache 2.0，約 12.3k），其視覺化以**原生 RViz2 外掛為主，並非網頁式**（相機影像僅能透過 `tier4_camera_view_rviz_plugin` 等外掛在 RViz 內顯示），故不符合本報告「web-based」條件[^autoware][^autoware_viz]。

---

## 六、網頁機隊管理平台

| 平台 | 開源狀態 | 授權 | 網頁 | 即時影像 | 遙操作 |
|---|---|---|---|---|---|
| Transitive Robotics **transAct** | 開放核心 | Apache 2.0 | 是（React／Vite，3000 埠）[^transact] | 是（商業 capability）[^transitive] | 是（商業 capability）[^transitive_teleop] |
| OpenRobOps **ORO** | 開源 | Apache 2.0 | 是（Meteor／React，3000 埠）[^oro] | 可插拔（相機模組）[^oro] | 有限（偏監控）[^oro] |
| Viam **app.viam.com** | 開放核心（RDK AGPL-3.0） | AGPL-3.0 | 是[^viam] | 是（`gostream` WebRTC）[^viam] | 是（SDK／雲端）[^viam] |
| Foxglove **app.foxglove.dev** | 專有 SaaS | 封閉 | 是[^foxstudio_arch] | 是（WebRTC Remote Access）[^foxglove_remote] | 是（Teleop 面板）[^foxglove_teleop] |
| InOrbit／Formant／Freedom Robotics／FlytBase | 專有 SaaS | 封閉 | 是 | 是 | 是 |

Transitive 的 framework（約 154 星）與 **transAct** 機隊儀表板（約 137 星，Apache 2.0）可自架；其中影像與遙操作以商業 capability 形式計價（WebRTC Video 約 15 美元／機器人／月、Remote Teleop 約 20 美元／機器人／月）[^transitive][^transact][^transitive_teleop]。Viam 的開源 RDK 為 AGPL-3.0（約 185 星），各語言 SDK 為 Apache 2.0[^viam]。

---

## 七、綜合比較（僅網頁可行者）

| 方案 | 授權 | 星數 | 網頁形式 | 即時影像 | 遙操作 | 純 FOSS |
|---|---|---|---|---|---|---|
| **Vizanti** | BSD 3-Clause | ~276 | 純網頁 SPA | 是（CompressedImage） | 是（搖桿＋鍵盤） | 是 |
| **rvizweb** | Apache 2.0 | ~320 | 純網頁 | 深度點雲 | 否 | 是 |
| **rosboard** | BSD-like | ~1.2k | 純網頁 | 是（JPEG） | 否 | 是 |
| **Lichtblick（網頁版）** | MPL-2.0 | ~1.3k | 桌面＋網頁 | 是（面板） | 有限 | 是（開放核心） |
| **Rerun（瀏覽器檢視器）** | MIT＋Apache-2.0 | ~11.9k | 桌面＋網頁 | 是 | 否 | 是 |
| **PlotJuggler（WASM）** | MPL-2.0／GPL-3.0 | ~6.4k | 桌面＋WASM | 是（視訊） | 否 | 是 |
| **Webviz** | Apache 2.0 | ~2.3k | 僅網頁 | 是 | 是（搖桿） | 是 |
| **web_video_server** | BSD 3-Clause | ~389 | 串流服務 | 是（MJPEG／H264） | 否 | 是 |
| **LiveKit Portal＋ROS Portal** | Apache 2.0 | ~45／~11 | 網頁（WebRTC） | 是 | 是 | 是 |
| **NASA Open MCT** | Apache 2.0 | ~13.2k | 純網頁 | 是（imagery） | 有限 | 是 |
| **Yamcs** | AGPL-3.0 | ~339 | 純網頁 | 部分 | 有限 | 是 |
| **Apollo Dreamview+** | Apache 2.0 | ~26.9k（主庫） | 純網頁 | 是（WebSocket） | 部分 | 是 |
| **Transitive transAct** | Apache 2.0 | ~137 | 純網頁 | 是（商業 cap） | 是（商業 cap） | 開放核心 |
| **ORO** | Apache 2.0 | ~43 | 純網頁 | 可插拔 | 有限 | 是 |
| **Viam（app.viam.com）** | AGPL-3.0 | ~185 | 純網頁 | 是 | 是 | 開放核心 |

---

## 八、建議選型

1. **要「瀏覽器即時影像＋虛擬搖桿遙操作」且完全自架** → **Vizanti**（BSD 3-Clause，唯一同時具備影像與完整遙操作之純網頁 FOSS 儀表板）。
2. **要接近 Grafana 的面板式機器人視覺化、且接受瀏覽器版本** → **Lichtblick 網頁版**（MPL-2.0）或 **Rerun 瀏覽器檢視器**（MIT／Apache-2.0）。
3. **只要時間序列／多模態曲線且零安裝** → **PlotJuggler WASM**（`app.plotjuggler.io`）。
4. **網頁自建儀表板** → 以 `rosbridge_suite` ＋ `roslibjs`／`ros3djs` 為骨幹，影像走 `web_video_server` 或 MediaMTX。
5. **低延遲雙向遙操作** → **LiveKit Portal ＋ ROS Portal**（Apache-2.0）。
6. **航太／任務控制語意** → **NASA Open MCT**（Apache-2.0）。
7. **自駕車網頁 HMI** → **Apollo Dreamview+**（Apache-2.0）。

---

## 參考資料

[^graflive]: Grafana Labs. (n.d.). *Set up Grafana Live*. Retrieved 2026-11-27, from https://grafana.com/docs/grafana/latest/setup-grafana/set-up-grafana-live/
[^vizanti]: Rijavec, V. (n.d.). *vizanti* [Computer software]. Retrieved 2026-11-27, from https://github.com/MoffKalast/vizanti
[^rvizweb]: Open Source Robotics Foundation. (n.d.). *rvizweb* [Computer software]. Retrieved 2026-11-27, from https://github.com/osrf/rvizweb
[^rosboard]: dheera. (n.d.). *rosboard* [Computer software]. Retrieved 2026-11-27, from https://github.com/dheera/rosboard
[^lichtblick]: Lichtblick Suite. (n.d.). *lichtblick* [Computer software]. Retrieved 2026-11-27, from https://github.com/Lichtblick-Suite/lichtblick
[^rerun]: Rerun. (n.d.). *rerun* [Computer software]. Retrieved 2026-11-27, from https://github.com/rerun-io/rerun
[^plotjuggler]: PlotJuggler. (n.d.). *PlotJuggler* [Computer software]. Retrieved 2026-11-27, from https://github.com/PlotJuggler/PlotJuggler
[^webviz]: Cruise Automation. (n.d.). *webviz* [Computer software]. Retrieved 2026-11-27, from https://github.com/cruise-automation/webviz
[^foxstudio_arch]: Foxglove Technologies. (2024). *foxglove/studio* [Computer software]. Retrieved 2026-11-27, from https://github.com/foxglove/studio
[^foxglove_remote]: Foxglove Technologies. (n.d.). *Remote access*. Retrieved 2026-11-27, from https://docs.foxglove.dev/docs/fleet/remote-access
[^foxglove_teleop]: Foxglove Technologies. (n.d.). *Teleop panel*. Retrieved 2026-11-27, from https://docs.foxglove.dev/docs/visualization/panels/teleop
[^webvideo]: Robot Web Tools. (n.d.). *web_video_server* [Computer software]. Retrieved 2026-11-27, from https://github.com/RobotWebTools/web_video_server
[^rosbridge]: Robot Web Tools. (n.d.). *rosbridge_suite* [Computer software]. Retrieved 2026-11-27, from https://github.com/RobotWebTools/rosbridge_suite
[^roslibjs]: Robot Web Tools. (n.d.). *roslibjs* [Computer software]. Retrieved 2026-11-27, from https://github.com/RobotWebTools/roslibjs
[^ros3djs]: Robot Web Tools. (n.d.). *ros3djs* [Computer software]. Retrieved 2026-11-27, from https://github.com/RobotWebTools/ros3djs
[^ros2wsbridge]: Robot Web Tools. (2025). *ros2-web-bridge* [Computer software]. Retrieved 2026-11-27, from https://github.com/RobotWebTools/ros2-web-bridge
[^livekit_portal]: LiveKit. (n.d.). *portal: A Simple Transport Layer For Teleoperation And Inference* [Computer software]. Retrieved 2026-11-27, from https://github.com/livekit/portal
[^livekit_ros_portal]: LiveKit. (n.d.). *ros-portal* [Computer software]. Retrieved 2026-11-27, from https://github.com/livekit/ros-portal
[^livekit_robotics]: LiveKit. (n.d.). *Robotics*. Retrieved 2026-11-27, from https://livekit.com/robotics
[^mediamtx]: bluenviron. (n.d.). *MediaMTX* [Computer software]. Retrieved 2026-11-27, from https://github.com/bluenviron/mediamtx
[^go2rtc]: AlexxIT. (n.d.). *go2rtc* [Computer software]. Retrieved 2026-11-27, from https://github.com/AlexxIT/go2rtc
[^openmct]: National Aeronautics and Space Administration. (n.d.). *Open MCT* [Computer software]. Retrieved 2026-11-27, from https://github.com/nasa/openmct
[^yamcs]: Space Applications Services. (n.d.). *Yamcs* [Computer software]. Retrieved 2026-11-27, from https://github.com/yamcs/yamcs
[^cosmos]: OpenC3. (n.d.). *COSMOS* [Computer software]. Retrieved 2026-11-27, from https://github.com/OpenC3/cosmos
[^apollo]: ApolloAuto. (n.d.). *Apollo* [Computer software]. Retrieved 2026-11-27, from https://github.com/ApolloAuto/apollo
[^dreamview_plus]: ApolloAuto. (n.d.). *Dreamview+ README*. Retrieved 2026-11-27, from https://github.com/ApolloAuto/apollo/blob/master/modules/dreamview_plus/README.md
[^dreamview_cam]: ApolloAuto. (n.d.). *perception_camera_updater*. Retrieved 2026-11-27, from https://github.com/ApolloAuto/apollo/tree/master/modules/dreamview_plus/backend/perception_camera_updater
[^apollo_extcmd]: ApolloAuto. (n.d.). *external_command*. Retrieved 2026-11-27, from https://github.com/ApolloAuto/apollo/tree/master/modules/external_command
[^autoware]: Autoware Foundation. (n.d.). *autoware* [Computer software]. Retrieved 2026-11-27, from https://github.com/autowarefoundation/autoware
[^autoware_viz]: Autoware Foundation. (n.d.). *autoware_universe visualization*. Retrieved 2026-11-27, from https://github.com/autowarefoundation/autoware_universe/tree/main/visualization
[^transitive]: Transitive Robotics. (n.d.). *transitive* [Computer software]. Retrieved 2026-11-27, from https://github.com/transitiverobotics/transitive
[^transact]: Transitive Robotics. (n.d.). *transAct* [Computer software]. Retrieved 2026-11-27, from https://github.com/transitiverobotics/transact
[^transitive_teleop]: Transitive Robotics. (n.d.). *Remote teleop capability*. Retrieved 2026-11-27, from https://www.transitiverobotics.com/caps/transitive-robotics/remote-teleop
[^viam]: Viam. (n.d.). *rdk* [Computer software]. Retrieved 2026-11-27, from https://github.com/viamrobotics/rdk
[^oro]: InOrbit.AI. (n.d.). *OpenRobOps ORO* [Computer software]. Retrieved 2026-11-27, from https://github.com/OpenRobOps/oro

## 資料來源評論（Critical Source Reflection）

- **時效性**：本報告之授權與星數以 2026-11-27 之 GitHub／官方頁面為準，社群專案變動快速，閱讀時應視為快照。
- **「web-based」定義**：本報告採寬鬆定義，凡「可經瀏覽器存取」者皆納入，故同時包含「純網頁」與「桌面＋網頁雙模式」工具，並於表格中標明其網頁形式。
- **已排除者**：RViz／RViz2、`jsk_visualization`（rviz／rqt 原生外掛）、`rqt_web`（Qt 內嵌網頁檢視器，非獨立網頁應用）等，因非瀏覽器存取不符條件；Autoware 之視覺化亦因此排除[^autoware_viz]。
- **授權陷阱**：PlotJuggler 之 WebAssembly 版因 Qt 之 GPL-3.0 外掛而採 GPL-3.0，與原始碼之 MPL-2.0 不同；OpenC3 COSMOS 使用非 OSI 認可之 Builder's License，星數約 272，故不列入 FOSS 方案[^plotjuggler][^cosmos]。
- **商業敘事偏誤**：Foxglove、Transitive、Viam 屬商業公司，其文件自然傾向自家產品；本報告另以 Lichtblick（社群分支）、Vizanti（社群專案）與 LiveKit（開放授權）作為對照，以降低單一廠商偏誤。
- **未能證實者**：部分名稱（Robby、Nimbus、Roboto、Nexus Robot、Nomad、Rocos）查無對應之成熟開源網頁機器人專案，故不列入。
- **推論成分**：go2rtc 之機器人適用性屬推論（原始設計為 IP 攝影機／智慧家庭），並非專為機器人遙操作而生，使用時應自行驗證延遲與可靠性[^go2rtc]。
