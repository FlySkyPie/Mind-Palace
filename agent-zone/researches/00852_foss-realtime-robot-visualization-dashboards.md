# 以機器人／自駕為核心的 Grafana 類開源即時視覺化儀表板調查

## 摘要

Grafana 是一套以時間序列指標（metrics）為核心的通用觀測與視覺化平台，但其對「即時影像串流」與「機器人資料模型」的支援並非原生，需要外掛或中介服務拼湊[^grafvideo][^graflive]。本報告調查是否存在「類似 Grafana、但更聚焦機器人／自駕車領域、且原生具備即時（real-time）、即時影像（live image／video streaming）」能力的自由暨開源軟體（FOSS）方案。

結論是：此類方案確實存在，且可分為三大類別：(1) 機器人資料視覺化工具（Foxglove 系、Rerun、PlotJuggler、Webviz、Lichtblick）；(2) 任務控制／遙測框架（NASA Open MCT、Yamcs、OpenC3 COSMOS）；(3) 遙操作（teleoperation）與影像串流基礎層（LiveKit Portal、MediaMTX、go2rtc）。若需求同時涵蓋「即時影像串流」與「遙操作」，目前最貼近的組合是 Foxglove／Lichtblick 生態與 LiveKit Robotics 生態[^foxglove_remote][^livekit_robotics]。

---

## 問題定義：為什麼要尋找「Grafana 但更偏機器人」

Grafana 為 AGPL v3 授權的開源視覺化平台，設計上以「資料來源（datasource）＋面板（panel）＋時間序列」為核心抽象[^graflive]。它被廣泛用於 IoT／機器人遙測，但存在兩項本質落差：

- **影像串流非原生**：Grafana 沒有內建 RTSP／WebRTC／MJPEG 面板，社群作法是以 `go2rtc` 等中介將 RTSP 轉為 WebRTC，再以 `iframe` 嵌入 Text／HTML 面板[^grafvideo][^go2rtc]。
- **資料模型非機器人導向**：Grafana 原生不理解 ROS topic、TF 座標樹、點雲（point cloud）、URDF 模型、里程計（odometry）等機器人／自駕領域的資料型別，需靠外掛或中介轉換。

Grafana Live 是為「結構化資料串流」設計（WebSocket 的 pub/sub 通道），並非為視訊影格設計[^graflive]。因此，追求「原生支援即時影像與機器人語意」的使用者，需要轉向專門工具。

---

## 方案分類總覽

```mermaid
mindmap
  root((Grafana 類<br/>機器人即時視覺化))
    機器人資料視覺化工具
      Foxglove 生態
      Lichtblick
      Rerun
      PlotJuggler
      Webviz
      rosboard
    任務控制與遙測框架
      NASA Open MCT
      Yamcs
      OpenC3 COSMOS
    遙操作與影像串流基礎層
      LiveKit Portal
      MediaMTX
      go2rtc
      rosbridge_suite
      ros-foxglove-bridge
    車廠級自駕 HMI
      Apollo Dreamview Plus
```

---

## 一、機器人資料視覺化工具（最接近「Grafana for Robotics」）

### 1. Foxglove Studio（已封存）與其生態

Foxglove Studio 原為 Cruise 自動駕駛團隊衍生的 Webviz 分支，曾是最受歡迎的機器人視覺化桌面／網頁應用。原始開源儲存庫 `foxglove/studio` 原以 Apache 2.0 授權，但**已於 2024-07-18 被官方封存（archived）**，封存後儲存庫被壓縮為僅含 README 的單一提交，星數顯示為 93[^foxstudio_arch]。

目前 Foxglove 公司採開放核心（open-core）模式：核心 SDK 與檔案格式維持開源，旗艦產品（資料平台、Remote Access）為專有 SaaS[^foxglove_pricing]。開源元件包括：

| 元件 | 授權 | 星數 | 說明 |
|---|---|---|---|
| `foxglove/mcap` | MIT | 約 1,200 | 多模態資料記錄檔格式[^foxmcap] |
| `foxglove/foxglove-sdk` | MIT | 約 329 | C++／Python／Rust 記錄與視覺化 SDK[^foxsdk] |
| `foxglove/ros-foxglove-bridge` | MIT | 約 295 | ROS 1 WebSocket 橋接（ROS 1 已 EOL，維護模式）[^foxbridge] |

Foxglove 的即時影像與遙操作能力：其 **Remote Access** 以 WebRTC（STUN／TURN 中繼）傳輸，影像資料被轉碼為可自適應位元率的視訊軌，點雲以 Draco 壓縮，並透過 SFU 分送；**Teleop 面板**可發布 `geometry_msgs/Twist` 指令[^foxglove_remote][^foxglove_teleop]。Foxglove 本身亦被 LiveKit 列為機器人生態合作夥伴[^livekit_robotics]。

### 2. Lichtblick（Foxglove Studio 的開源分支）

由於 Foxglove 桌面應用走向專有，社群另立分支 **Lichtblick**，聲明「originally began as a fork of Foxglove Studio」，採 Mozilla Public License 2.0（MPL-2.0）授權，星數約 1.3k，提供 Web 與桌面（Linux／Windows／macOS）版本，並有 Docker 映像 `ghcr.io/lichtblick-suite/lichtblick:latest`[^lichtblick]。它支援 MCAP 與 ROS 1／2，是目前**最直接可自架、且具備 Foxglove 同等面板生態（含影像面板）**的選項。

### 3. Rerun

Rerun 自稱「The data layer for physical AI」，以 Rust 撰寫，提供 Python／Rust／C++ SDK，採 MIT 與 Apache-2.0 雙授權，星數約 11.9k，屬本調查中星數最高者[^rerun]。它支援 MCAP、ROS 1／2，可記錄、查詢、視覺化並串流多模態資料，並提供瀏覽器檢視器；商業化的 Rerun Hub 則為專有[^rerun]。其定位較 Foxglove 更通用（general-purpose），不限於 ROS。

### 4. PlotJuggler（v4）

PlotJuggler 為 C++／Qt 撰寫的擴充式多模態視覺化平台，採 MPL-2.0（瀏覽器 WebAssembly 版因 Qt 靜態連結 GPL-3.0 元件而採 GPL-3.0），星數約 6.4k[^plotjuggler]。特色是時間序列與 XY 圖，並支援 3D 場景、影像、視訊、點雲、URDF 模型；即時串流來源包含 ROS 2、MQTT、ZeroMQ、WebSocket、WebRTC；可讀取 CSV、MCAP、Parquet、PX4 ULog、LeRobot、MP4、PCD、PLY 等格式，並具外掛 SDK[^plotjuggler]。

### 5. Webviz（Cruise Automation）

Webviz 是 Foxglove Studio 的前身，由 Cruise 自動駕駛團隊開源，採 Apache 2.0，星數約 2.3k[^webviz]。它可於瀏覽器播放 ROS bag 並經 `rosbridge_server` 即時連線機器人；面板包含 2D／3D 場景（`regl-worldview`）、點雲、影像／視訊檢視器、繪圖、遙操作（鍵盤／搖桿）、診斷等，並可離線部署[^webviz]。官方聲明 Cruise 目前不提供商業支援，社群支援為臨時性質，實質上已被 Foxglove Studio 取代[^webviz]。

### 6. rosboard

rosboard 是輕量的 ROS 節點，讓機器人本身成為網頁伺服器，於 8888 埠提供主題視覺化，支援 ROS1／ROS2，對行動裝置友善，依賴極少（Tornado）[^rosboard]。它以 WebSocket 搭配 JPEG 壓縮傳輸影像，**不使用 WebRTC**，功能上僅有 2D 繪圖與影像，無 3D[^rosboard]。

### 7. ROS Web 基礎元件（自行組裝用）

若欲「自建 Grafana 類儀表板」，以下為底層積木：

| 專案 | 授權 | 星數 | 用途 |
|---|---|---|---|
| `RobotWebTools/rosbridge_suite` | BSD-3-Clause | 約 1.3k | ROS 1／2 的 JSON／WebSocket 橋接（事實標準）[^rosbridge] |
| `RobotWebTools/roslibjs` | BSD-3-Clause | 約 830 | JavaScript 客戶端函式庫[^roslibjs] |
| `RobotWebTools/ros3djs` | BSD-3-Clause | 約 450 | 基於 Three.js 的 3D 視覺化（URDF、TF、點雲）[^ros3djs] |
| `jsk-ros-pkg/jsk_visualization` | BSD | 約 360 | rviz／rqt 外掛，含 OverlayImage、ImageView2 等 HMI 元件[^jskviz] |

---

## 二、任務控制與遙測框架（即時影像與指令控制歷史悠久）

此類框架源自航太任務控制，天生支援「即時遙測＋即時影像＋指令下達」，與機器人需求高度重疊。

### 1. NASA Open MCT

NASA 開發的任務控制框架，採 Apache 2.0，星數約 13.2k[^openmct]。官方描述其可「顯示串流與歷史資料、**影像（imagery）**、時間軸、程序」等，並明確用於「實驗性**漫遊車（rover）**系統」的規劃與操作，亦支援 NASA Ames 研究中心的月球漫遊車任務概念開發，可能性清單涵蓋機器人與無人機[^openmct]。

### 2. Yamcs

由 Space Applications Services 開發的 Java 任務控制框架，採 AGPL-3.0，星數約 339[^yamcs]。提供資料聚合、處理、synoptic 顯示、警報、事件與任務時間軸，支援 CCSDS、**ROS 2** 與 SCPI 協定[^yamcs]。其影像／視訊能力偏向間接（透過 synoptic 顯示與與 Open MCT 的整合外掛），核心強項為封包層級遙測與指令[^yamcs]。

### 3. OpenC3 COSMOS

原為 Ball Aerospace 的 COSMOS，現由 OpenC3 維護，星數約 272，採 **OpenC3 Builder's License V2**（衍生自 Elastic License 2.0，**非 OSI 認可之開源授權**，具商業限制）[^cosmos]。內含遙測顯示、遙測繪圖（明確標示支援**即時**與離線折線圖）、封包檢視器、極限監控等 13 項工具，但未將即時視訊／影像列為內建旗艦功能[^cosmos]。因授權限制，嚴格而言不算 FOSS。

---

## 三、遙操作與即時影像串流基礎層（真正的「即時影像」解法）

### 1. LiveKit Robotics／Portal（目前最貼近需求的組合）

LiveKit 為 Apache 2.0 授權的自架 WebRTC SFU，星數約 22.4k[^livekit]。近年官方推出機器人專用套件：

- **LiveKit Portal**（`livekit/portal`，Apache 2.0，星數約 45）：「A Simple Transport Layer For Teleoperation And Inference」，提供低延遲視訊（WebRTC，區域內迴路往返延遲可低至約 26ms 以內）、控制仲裁（control arbitration）、同步觀測（observation matching）、共用機器人時間（clock sync）、資料記錄 sink 與策略評估；支援 WebRTC／PNG／RAW／MJPEG 影像輸出[^livekit_portal]。
- **LiveKit ROS Portal**（`livekit/ros-portal`，Apache 2.0，星數約 11）：將 ROS 2 圖與 LiveKit 房間互連，把 topic 轉為 DataTrack，將 `sensor_msgs/msg/Image` 以 WebRTC 視訊串流，並可透過 LiveKit RPC 轉發 service 呼叫；支援 ROS 2 Humble／Jazzy／Kilted／Lyrical[^livekit_ros_portal]。

LiveKit 官網設有獨立的 Robotics 分類頁，明言「Ultra low latency video, audio, and data」與「Enable AI policy control with human-in-the-loop takeover」，客戶含 Polymath Robotics（重機械遙操作）與 Skydio（無人機）[^livekit_robotics]。這套組合是**同時具備即時影像與遙操作、且完全自架可行**的方案。

### 2. 通用媒體伺服器（影像串流骨幹）

| 專案 | 授權 | 星數 | 特性 |
|---|---|---|---|
| MediaMTX | MIT | 約 20.8k | 支援 WebRTC／RTSP／RTMP／SRT／HLS，單一零依賴執行檔，常作為機器人鏡頭 WebRTC 中繼[^mediamtx] |
| go2rtc | MIT | 約 14.8k | 主打 IP 攝影機串流（Home Assistant 生態），支援 WebRTC 與雙向音訊，亦被用來把 RTSP 嵌入 Grafana[^go2rtc] |
| Janus Gateway | GPL-3.0 | 約 9.2k | 通用 WebRTC 閘道（SFU／MCU），較重、依賴較多[^janus] |

實務上常見架構為：機器人鏡頭 RTSP → MediaMTX／go2rtc → 瀏覽器 WebRTC，ROS 遙測則走 rosbridge 或 foxglove bridge。

---

## 四、車廠級自駕 HMI：Apollo Dreamview

百度 Apollo 為 Apache 2.0 授權的開源自駕平台，星數約 26.9k[^apollo]。其網頁式 HMI **Dreamview** 與新版 **Dreamview+**（Apollo 9.0 起，React 18＋TypeScript）為少見的「自駕車專用 Web 儀表板」[^dreamview_plus]。

- **即時影像串流**：Dreamview+ 後端內含 `perception_camera_updater` 模組，訂閱 `apollo::drivers::Image` 與 `CompressedImage`，結合定位資料將 HD 地圖投影至相機視圖，再透過 WebSocket 推送到前端[^dreamview_cam]。
- **即時感測資料**：涵蓋定位、底盤狀態、規劃軌跡、監控訊息、感知障礙物、預測、路由、點雲與相機影像[^dreamview_plus]。
- **遙操作**：Dreamview+ 本身定位為視覺化／HMI；遙操作能力來自 `modules/external_command` 指令介面，而非儀表板內建[^apollo_extcmd]。

Dreamview+ 的「模式（modes）＋可自訂面板佈局＋資源中心」設計，在概念上最接近「Grafana for 自駕車」[^dreamview_plus]。

對照 Autoware（Apache 2.0，星數約 12.3k），其視覺化**以 RViz2 外掛為主，並無網頁式儀表板**，相機影像僅能透過 `tier4_camera_view_rviz_plugin` 等外掛在 RViz 內顯示[^autoware][^autoware_viz]。

---

## 五、機器人機隊管理平台（多為專有，僅少數開源）

| 平台 | 開源狀態 | 授權 | 即時影像 | 遙操作 |
|---|---|---|---|---|
| Transitive Robotics（framework＋transAct dashboard） | 開放核心 | Apache 2.0 | 是（WebRTC capability）[^transitive][^transact] | 是（Remote Teleop capability）[^transitive_teleop] |
| Viam（RDK＋agent） | 開放核心（雲端專有） | AGPL-3.0 | 是（`gostream` WebRTC）[^viam] | 是（SDK／雲端）[^viam] |
| OpenRobOps（ORO） | 開源 | Apache 2.0 | 可插拔（相機模組）[^oro] | 有限（偏監控）[^oro] |
| Open-RMF Free Fleet | 開源 | Apache 2.0 | 否 | 是（任務派送）[^freefleet] |
| InOrbit／Formant／Freedom Robotics／FlytBase | 專有 SaaS | 封閉 | 是 | 是 |

其中 Transitive 的 framework（約 154 星）與 **transAct** 機隊儀表板（約 137 星，Apache 2.0）可自架，影像與遙操作以商業 capability 形式計價（WebRTC Video 約 15 美元／機器人／月、Remote Teleop 約 20 美元／機器人／月）[^transitive][^transact][^transitive_teleop]。Viam 的開源 RDK 以 AGPL-3.0 授權（約 185 星），各語言 SDK 則為 Apache 2.0[^viam]。Freedom Robotics 支援 WebRTC 遙操作（區網往返延遲 < 100ms），但同時僅接受一個 LiDAR 與一個相機來源[^freedom]。

---

## 六、綜合比較

| 方案 | 授權 | 星數 | 網頁／桌面 | 即時影像 | 遙操作 | 機器人資料模型 | 定位 |
|---|---|---|---|---|---|---|---|
| Lichtblick | MPL-2.0 | ~1.3k | 兩者 | 是（面板） | 有限 | ROS／MCAP | Foxglove 開源分支，最接近 |
| Rerun | MIT＋Apache-2.0 | ~11.9k | 兩者 | 是 | 否 | 多模態／ROS | 通用「physical AI」資料層 |
| PlotJuggler | MPL-2.0 | ~6.4k | 桌面／WASM | 是（視訊） | 否 | 多協定 | 時間序列＋多模態 |
| Webviz | Apache-2.0 | ~2.3k | 僅網頁 | 是 | 是（搖桿） | ROS bag | 維護模式，Foxglove 前身 |
| rosboard | Apache-2.0 | ~1.2k | 僅網頁 | 是（JPEG） | 否 | ROS1／2 | 極輕量 2D |
| NASA Open MCT | Apache-2.0 | ~13.2k | 網頁 | 是（imagery） | 有限 | 遙測／rover | 任務控制框架 |
| Yamcs | AGPL-3.0 | ~339 | 網頁 | 部分 | 有限 | CCSDS／ROS 2 | 任務控制框架 |
| OpenC3 COSMOS | 非開源授權 | ~272 | 網頁／桌面 | 未內建 | 有限 | 封包遙測 | 指令控制系統 |
| LiveKit Portal＋ROS Portal | Apache-2.0 | ~45／~11 | 網頁 | 是（WebRTC） | 是 | ROS 2 | 遙操作傳輸層 |
| Apollo Dreamview+ | Apache-2.0 | ~26.9k（主庫） | 網頁 | 是（WebSocket） | 部分 | 自駕（CyberRT） | 自駕 HMI |
| Transitive transAct | Apache-2.0 | ~137 | 網頁 | 是（商業 cap） | 是（商業 cap） | ROS／非 ROS | 機隊管理 |
| Viam RDK | AGPL-3.0 | ~185 | 網頁（雲端） | 是 | 是 | 自訂元件 | 機器人平台 |

---

## 七、建議選型

1. **只需要「即時機器人資料＋影像」的視覺化儀表板** → **Lichtblick**（可自架、MPL-2.0、面板齊全）或 **Rerun**（星數最高、支援面最廣）。
2. **需要低延遲雙向遙操作＋即時影像，且要自架** → **LiveKit Portal ＋ LiveKit ROS Portal**（Apache-2.0，專為遙操作設計）；影像骨幹可搭配 **MediaMTX**。
3. **自駕車領域的網頁 HMI** → **Apollo Dreamview+**（Apache-2.0，唯一成熟的自駕專用 Web 儀表板）。
4. **航太／任務控制語意的即時遙測＋影像** → **NASA Open MCT**（Apache-2.0）。
5. **機隊規模化管理且可接受商業 capability 計價** → **Transitive Robotics（transAct）**。

若仍偏好 Grafana 生態，實務上可行的作法為：ROS 遙測經 Telegraf／InfluxDB 或 MQTT 外掛寫入後由 Grafana 呈現，影像則以 MediaMTX／go2rtc 轉 WebRTC 後用 iframe 嵌入面板，但此組合在即時性與機器人語意上不如上述專門工具[^grafvideo][^graflive]。

---

## 參考資料

[^grafvideo]: Innius. (2023, April). *Video Panel plugin for Grafana*. Retrieved 2026-11-27, from https://grafana.com/grafana/plugins/innius-video-panel/
[^graflive]: Grafana Labs. (n.d.). *Set up Grafana Live*. Retrieved 2026-11-27, from https://grafana.com/docs/grafana/latest/setup-grafana/set-up-grafana-live/
[^foxstudio_arch]: Foxglove Technologies. (2024). *foxglove/studio* [Computer software]. Retrieved 2026-11-27, from https://github.com/foxglove/studio
[^foxglove_pricing]: Foxglove Technologies. (n.d.). *Pricing*. Retrieved 2026-11-27, from https://foxglove.dev/pricing
[^foxglove_remote]: Foxglove Technologies. (n.d.). *Remote access*. Retrieved 2026-11-27, from https://docs.foxglove.dev/docs/fleet/remote-access
[^foxglove_teleop]: Foxglove Technologies. (n.d.). *Teleop panel*. Retrieved 2026-11-27, from https://docs.foxglove.dev/docs/visualization/panels/teleop
[^foxmcap]: Foxglove Technologies. (n.d.). *foxglove/mcap* [Computer software]. Retrieved 2026-11-27, from https://github.com/foxglove/mcap
[^foxsdk]: Foxglove Technologies. (n.d.). *foxglove/foxglove-sdk* [Computer software]. Retrieved 2026-11-27, from https://github.com/foxglove/foxglove-sdk
[^foxbridge]: Foxglove Technologies. (n.d.). *foxglove/ros-foxglove-bridge* [Computer software]. Retrieved 2026-11-27, from https://github.com/foxglove/ros-foxglove-bridge
[^lichtblick]: Lichtblick Suite. (n.d.). *lichtblick* [Computer software]. Retrieved 2026-11-27, from https://github.com/Lichtblick-Suite/lichtblick
[^rerun]: Rerun. (n.d.). *rerun* [Computer software]. Retrieved 2026-11-27, from https://github.com/rerun-io/rerun
[^plotjuggler]: PlotJuggler. (n.d.). *PlotJuggler* [Computer software]. Retrieved 2026-11-27, from https://github.com/PlotJuggler/PlotJuggler
[^webviz]: Cruise Automation. (n.d.). *webviz* [Computer software]. Retrieved 2026-11-27, from https://github.com/cruise-automation/webviz
[^rosboard]: dheera. (n.d.). *rosboard* [Computer software]. Retrieved 2026-11-27, from https://github.com/dheera/rosboard
[^rosbridge]: Robot Web Tools. (n.d.). *rosbridge_suite* [Computer software]. Retrieved 2026-11-27, from https://github.com/RobotWebTools/rosbridge_suite
[^roslibjs]: Robot Web Tools. (n.d.). *roslibjs* [Computer software]. Retrieved 2026-11-27, from https://github.com/RobotWebTools/roslibjs
[^ros3djs]: Robot Web Tools. (n.d.). *ros3djs* [Computer software]. Retrieved 2026-11-27, from https://github.com/RobotWebTools/ros3djs
[^jskviz]: JSK Robotics Laboratory. (n.d.). *jsk_visualization* [Computer software]. Retrieved 2026-11-27, from https://github.com/jsk-ros-pkg/jsk_visualization
[^openmct]: National Aeronautics and Space Administration. (n.d.). *Open MCT* [Computer software]. Retrieved 2026-11-27, from https://github.com/nasa/openmct
[^yamcs]: Space Applications Services. (n.d.). *Yamcs* [Computer software]. Retrieved 2026-11-27, from https://github.com/yamcs/yamcs
[^cosmos]: OpenC3. (n.d.). *COSMOS* [Computer software]. Retrieved 2026-11-27, from https://github.com/OpenC3/cosmos
[^livekit]: LiveKit. (n.d.). *livekit* [Computer software]. Retrieved 2026-11-27, from https://github.com/livekit/livekit
[^livekit_portal]: LiveKit. (n.d.). *portal: A Simple Transport Layer For Teleoperation And Inference* [Computer software]. Retrieved 2026-11-27, from https://github.com/livekit/portal
[^livekit_ros_portal]: LiveKit. (n.d.). *ros-portal* [Computer software]. Retrieved 2026-11-27, from https://github.com/livekit/ros-portal
[^livekit_robotics]: LiveKit. (n.d.). *Robotics*. Retrieved 2026-11-27, from https://livekit.com/robotics
[^mediamtx]: bluenviron. (n.d.). *MediaMTX* [Computer software]. Retrieved 2026-11-27, from https://github.com/bluenviron/mediamtx
[^go2rtc]: AlexxIT. (n.d.). *go2rtc* [Computer software]. Retrieved 2026-11-27, from https://github.com/AlexxIT/go2rtc
[^janus]: Meetecho. (n.d.). *Janus Gateway* [Computer software]. Retrieved 2026-11-27, from https://github.com/meetecho/janus-gateway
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
[^freefleet]: Open-RMF. (n.d.). *free_fleet* [Computer software]. Retrieved 2026-11-27, from https://github.com/open-rmf/free_fleet
[^freedom]: Freedom Robotics. (n.d.). *WebRTC install and mission control*. Retrieved 2026-11-27, from https://docs.freedomrobotics.ai/docs/webrtc-install

## 資料來源評論（Critical Source Reflection）

- **時效性**：本報告的星數與授權狀態以 2026-11-27 之 GitHub／官方頁面為準，社群專案星數變動快速，特別是 Lichtblick、Rerun、LiveKit 生態；閱讀時應視為快照。
- **權威性**：GitHub 儲存庫與官方文件為一手來源；Grafana 社群教學與外掛頁屬社群內容，品質參差，已與官方文件交叉比對。
- **偏誤風險**：Foxglove 與 Transitive 屬商業公司，其文件與部落格自然傾向自家產品；本報告另以 Lichtblick（社群分支）與 LiveKit（開放授權）作為對照，以降低單一廠商敘事偏誤。
- **授權陷阱**：OpenC3 COSMOS 使用非 OSI 認可之 Builder's License；ThingsBoard 自 4.4 版起由 Apache 2.0 改為 Business Source License 1.1（每次發行後四年轉回 Apache 2.0），星數約 22.7k，若以嚴格 FOSS 標準衡量須留意[^thingsboard]。Viam RDK 為 AGPL-3.0，商用整合需注意 copyleft 義務。
- **未能證實者**：部分名稱（Robby、Nimbus、Roboto、Nexus Robot、Nomad）查無對應之成熟開源機器人機隊專案；Rocos 網域已失效且查無開源儲存庫，故不列入。
- **未取得確切星數者**：Go2rtc 之機器人專用程度屬推論（其原始設計為 IP 攝影機／智慧家庭），並非專為機器人遙操作而生，使用時應自行驗證延遲與可靠性。

[^thingsboard]: ThingsBoard. (n.d.). *thingsboard* [Computer software]. Retrieved 2026-11-27, from https://github.com/thingsboard/thingsboard
