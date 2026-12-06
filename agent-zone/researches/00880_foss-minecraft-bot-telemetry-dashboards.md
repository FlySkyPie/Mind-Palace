# Minecraft 機器人／代理遙測視覺化：rosboard 的 FOSS 對應方案調查

## 摘要

本報告調查「自由與開源軟體」(FOSS, Free and Open Source Software) 生態中，可用於在瀏覽器或終端機上即時視覺化 Minecraft 機器人（bot／agent）遙測資料的專案。此需求以 `dheera/rosboard` 為類比對象：rosboard 是一套輕量的 ROS 節點，能把機器人上的 ROS topic（影像、點雲、地圖、IMU、GPS、時序數值等）即時呈現在瀏覽器上，讓操作者用瀏覽器或手機觀看機器人狀態[^rosboard]。

Minecraft 領域並不存在一個名稱、定位完全等同 rosboard 的單一專案；取而代之的是一組分工明確的工具鏈。本報告將其分為四大類：(1) 3D 世界即時檢視器、(2) 機器人狀態（inventory／位置／血量）網頁面板、(3) Prometheus／Grafana 指標遙測、(4) 伺服器端效能與地圖檢視。報告最後給出「若要自建 rosboard 式 Minecraft 儀表板」的建議組合。

---

## 一、背景：rosboard 是什麼

rosboard 由 Dheera Venkatraman 開發，是一套可在 ROS1 與 ROS2 上運作的單一程式碼庫，將機器人本身變成一台網頁伺服器：在瀏覽器開啟 `http://<robot-ip>:8888/` 即可看到即時遙測[^rosboard]。其架構要點如下：

- **後端**：以 Python 撰寫的 ROS 節點，使用 Tornado 同時作為網頁伺服器與 WebSocket 伺服器（未採用 rosbridge-suite），並透過 `rospy`（ROS1）或 `rospy2` 墊片（ROS2）與 ROS 系統溝通[^rosboard]。
- **前端**：純 JavaScript／HTML5，卡片式版面使用 Masonry，主題使用 Material Design Lite[^rosboard]。
- **視覺化元件**：每種訊息型別對應一個專屬 viewer，例如 `ImageViewer.js`、`PointCloud2Viewer.js`、`MapViewer.js`、`ImuViewer.js`、`LaserScanViewer.js`、`TimeSeriesPlotViewer.js`（基於 uPlot）、`GPS`（基於 Leaflet）等；新增一種視覺化只需新增一個 `.js` 檔並在 `index.js` 匯入，後端無須修改[^rosboard]。
- **特點**：可離線播放 ROS1 `.bag` 檔（透過 Cruise Automation 的 `rosbag.js`），且相依極少（僅需 `tornado`，`simplejpeg` 與 `PIL` 為選用）[^rosboard]。
- **社群關注度**：GitHub 約 1,200 顆星[^rosboard]。

換言之，rosboard 的核心價值是「**把結構化的即時遙測資料，用可擴充的網頁卡片呈現**」。Minecraft 的對應方案必須提供類似的資料通道：機器人位置與朝向、世界／區塊狀態、背包與方塊計數（時序圖）、聊天／日誌、尋路航點、實體位置等。

---

## 二、方案分類總覽

```mermaid
graph TD
    A["Minecraft 機器人遙測視覺化"] --> B["3D 世界即時檢視器"]
    A --> C["機器人狀態網頁面板"]
    A --> D["Prometheus / Grafana 指標遙測"]
    A --> E["伺服器端效能 / 地圖檢視"]

    B --> B1["prismarine-viewer (411★)"]
    B --> B2["prismarine-web-client (564★)"]
    B --> B3["mineflayer-panorama (12★)"]

    C --> C1["mineflayer-web-inventory (99★)"]
    C --> C2["mineflayer-dashboard (72★, TUI)"]
    C --> C3["mineflayer-radar (44★)"]
    C --> C4["mc-bot-dashboard (0★)"]
    C --> C5["bot-dashboard (2★)"]

    D --> D1["mineflayer-prometheus (1★)"]
    D --> D2["hmc-prometheus (4★)"]
    D --> D3["sladkoff/minecraft-prometheus-exporter (540★)"]
    D --> D4["cpburnz/minecraft-prometheus-exporter (110★)"]
    D --> D5["bungeecord-prometheus-exporter (94★)"]

    E --> E1["spark (1.4k★)"]
    E --> E2["BlueMap (2.9k★)"]
    E --> E3["VoxelDash (260★)"]
```

---

## 三、第一類：3D 世界即時檢視器

這類工具最接近 rosboard 的「即時看到機器人周遭世界」體驗。

### 3.1 prismarine-viewer

- **專案**：`PrismarineJS/prismarine-viewer`[^pv]
- **星數**：約 411[^pv]
- **功能**：在瀏覽器中以 Three.js 渲染 Minecraft 世界，呈現機器人視角（第一人稱、第三人稱或自由視角）、實體位置、方塊與區塊；提供 `drawLine` 之類的 API 可把尋路路徑或標記疊加在畫面上[^pv]。支援 Minecraft 1.8.8 至 1.21.4 以上版本[^pv]。
- **技術**：Node.js／JavaScript 後端、Three.js（WebGL）前端、Express 網頁伺服器、WebSocket 即時更新、mineflayer 外掛 API[^pv]。
- **定位**：**最接近 rosboard 的單一元件**，但它是純視覺化，不含時序指標或 Prometheus 端點。許多其他專案（如下述面板類）都以它作為 3D 視圖引擎[^pv]。

### 3.2 prismarine-web-client

- **專案**：`PrismarineJS/prismarine-web-client`[^pwc]
- **星數**：約 564[^pwc]
- **功能**：本質上是「跑在瀏覽器裡的完整 Minecraft 客戶端」，以 mineflayer 為遊戲邏輯、prismarine-viewer 為渲染引擎，透過 WebSocket 代理連上真實伺服器；會把 `bot`、`viewer`、`worldView`、`pathfinder` 等除錯變數暴露到全域供檢查[^pwc]。
- **定位**：可作為「如何在瀏覽器渲染 mineflayer 狀態」的參考實作[^pwc]。

### 3.3 mineflayer-panorama

- **專案**：`IceTank/mineflayer-panorama`[^panorama]
- **星數**：約 12[^panorama]
- **功能**：從機器人所在位置拍攝 360 度全景並以 Three.js 全景檢視器在網頁呈現，附帶一個網頁伺服器[^panorama]。
- **定位**：偏截圖／影像工具，而非即時遙測[^panorama]。

---

## 四、第二類：機器人狀態網頁面板

這類工具聚焦於機器人自身的狀態（背包、位置、血量、實體雷達），但不提供時間序列資料保存。

### 4.1 mineflayer-web-inventory

- **專案**：`ImHarvol/mineflayer-web-inventory`[^inv]
- **星數**：約 99[^inv]
- **功能**：即時呈現機器人背包與容器內容，含物品堆疊數、耐久度條、tooltip、自訂名稱；支援所有視窗型別（玩家背包、箱子、工作台、熔爐、附魔台等），透過 Socket.IO 即時更新，並可在無瀏覽器情況下於伺服器端截圖[^inv]。
- **技術**：TypeScript、Node.js、Express、Socket.IO、HTML5 Canvas；已預先建置、無需建置步驟[^inv]。

### 4.2 mineflayer-dashboard

- **專案**：`wvffle/mineflayer-dashboard`[^dash]
- **星數**：約 72[^dash]
- **功能**：**終端機**多面板儀表板（非網頁），含模式視窗、日誌視窗、文字輸入、模式指示；提供 REPL 模式可在機器人上執行 JavaScript、CHAT 模式可檢視遊戲內聊天，並支援自訂模式與指令[^dash]。
- **技術**：Node.js、blessed／blessed-contrib（終端機 UI）[^dash]。
- **定位**：雖非網頁，但是 mineflayer 生態中最受歡迎的「儀表板」外掛，故一併收錄[^dash]。

### 4.3 mineflayer-radar

- **專案**：`PrismarineJS/mineflayer-radar`[^radar]
- **星數**：約 44[^radar]
- **功能**：以 2D 俯視雷達即時顯示機器人周遭實體，並支援以鍵盤／滑鼠遠端操控機器人[^radar]。
- **技術**：Node.js、Socket.IO、HTML5 Canvas、Express[^radar]。
- **備註**：PrismarineJS 組織已不再維護，屬概念驗證性質[^radar]。

### 4.4 新興整合型面板（低星數，僅供參考）

- **mc-bot-dashboard**（`itskeimy/mc-bot-dashboard`，約 0 星）：單機器人全功能面板，顯示位置、血量、飽食度、維度、背包、3D 玩家外觀、小地圖（64 格半徑）與實體雷達，並整合 Telegram 遠端控制與自動化模組（自動農場、自動裝備等）；以 Express、Socket.IO、Three.js、prismarine-viewer 實作[^mcbdbot]。
- **bot-dashboard**（`AsylantenAnanas/bot-dashboard`，約 2 星）：多機器人管理面板，含建立／啟動／停止、聊天日誌、玩家清單與 prismarine-viewer 整合，以 Express、React、Socket.IO、MySQL 實作[^asydash]。
- **RogueZephyr/MineFlayer**（約 0 星）：多機器人管理面板，顯示各機器人位置、血量、飽食度、維度與即時視角，支援網格／單一檢視模式與每機器人日誌過濾；以 Express、Socket.IO、SQLite 實作[^rogue]。

> 依研究規範，星數極低（<約 100）的專案須附帶說明；上述三者在撰寫當下皆為新專案，功能完整度與長期維護性仍待觀察，故僅列為參考，不建議作為生產環境首選。

---

## 五、第三類：Prometheus／Grafana 指標遙測

若需求偏向「可長期保存、可繪製時間序列、可告警」的遙測（rosboard 的 `TimeSeriesPlotViewer` 之對應），Minecraft 生態的標準做法是 **Prometheus 匯出器 + Grafana 儀表板**。

### 5.1 機器人（bot）導向

- **mineflayer-prometheus**（`headlesshq/mineflayer-prometheus`，約 1 星）：mineflayer 外掛，將 FPS、伺服器 TPS、ping、連線玩家數、機器人位置（x/y/z）、血量、飽食度等暴露為 Prometheus 指標；可把機器人日誌（含顏色、被踢、錯誤）推送至 Loki；並可透過 prismarine-viewer 提供截圖（`/screenshot.png`）與即時 JPEG 串流（`/live`），以及 `/console` 網頁主控台執行指令。附帶範例 `docker-compose.yml`，可一次啟動 Prometheus + Loki + Grafana 並預載儀表板[^mfp]。
- **hmc-prometheus**（`headlesshq/hmc-prometheus`，約 4 星）：從**真實 Minecraft 客戶端**（而非機器人）匯出 FPS、TPS、ping、玩家清單、位置、血量、連線狀態、JVM 指標等；同樣搭配 Grafana。其設計刻意與 mineflayer-prometheus 使用相同的指標標籤，讓真實客戶端與機器人能出現在同一張 Grafana 儀表板上[^hmc]。

### 5.2 伺服器導向

- **sladkoff/minecraft-prometheus-exporter**（約 540 星）：Bukkit／Spigot／Paper／Folia 外掛，暴露 TPS、tick 時長（平均／中位／最小／最大）、JVM 記憶體與執行緒、各世界線上玩家數、已載入區塊數、實體數、白名單、世界大小等，並附預建 Grafana 儀表板 JSON；預設埠 9940[^sladkoff]。
- **cpburnz/minecraft-prometheus-exporter**（約 110 星）：Fabric／Forge／NeoForge 模組版本，範圍與上者相近[^cpburnz]。
- **weihao/bungeecord-prometheus-exporter**（約 94 星）：BungeeCord／Waterfall／Velocity 代理外掛，暴露線上玩家清單、玩家 ping 直方圖、伺服器列表 ping 次數、連線／斷線／踢出／聊天事件計數等；預設埠 9985[^weihao]。

---

## 六、第四類：伺服器端效能與地圖檢視

- **spark**（`lucko/spark`，約 1,400 星）：Java 多平台（Bukkit／Spigot／Paper、Fabric、Forge、NeoForge、BungeeCord、Velocity、Sponge、獨立 agent）效能分析工具，可量測 TPS、tick 時長、CPU 使用率、記憶體與 GC、磁碟用量，並提供網頁檢視器分析取樣結果（CPU 呼叫圖、記憶體分析）；其網頁檢視器屬「結果檢視」而非即時儀表板[^spark]。
- **BlueMap**（`BlueMap-Minecraft/BlueMap`，約 2,900 星）：Java 伺服器外掛／模組／獨立 CLI，將世界檔渲染為可在瀏覽器以 WebGL（Three.js）瀏覽的 3D 地圖，支援縮放、旋轉、導覽，非同步渲染以避免影響 TPS[^bluemap]。
- **VoxelDash**（`gnmyt/VoxelDash`，約 260 星）：完整網頁管理面板（Spigot／Paper／Fabric／Forge／Vanilla 獨立模式），顯示 TPS、記憶體、CPU、玩家數，並提供玩家管理、檔案管理、即時主控台、外掛安裝、備份等；後端 Java、前端 React／TypeScript／Vite／Tailwind；預設埠 7867[^voxeldash]。
- **MineTrax**（`MineTrax/minetrax`，約 117 星）：完整網頁套件加 Bukkit 外掛，提供玩家分析（遊玩時間、工作階段、活躍趨勢）、伺服器效能、投票統計等；以 PHP（Laravel）、MySQL／MariaDB、Redis、Vue.js 實作[^minetrax]。

---

## 七、研究代理框架（附帶視覺化）

- **Voyager**（`MineDojo/Voyager`，約 7,360 星）：以 GPT-4 驅動、透過 mineflayer 與 Minecraft 互動的 LLM 具身代理，內部使用 prismarine-viewer 取得視覺回饋；其「技能庫」與「課程」等遙測資料主要以日誌／技能檔呈現，並無獨立即時儀表板[^voyager]。
- **Mindcraft**（原 `kolbytn/mindcraft`，現為 `mindcraft-bots/mindcraft`，約 6,077 星）：LLM 驅動的 Minecraft 代理，使用 mineflayer 與 prismarine-viewer，於可設定埠（約 3000–3003）提供網頁介面，主要即為 prismarine-viewer 的 3D 畫面[^mindcraft]。
- **MineRL viewer**（`minerllabs/minerl` 內建，整體約 982 星）：用於**離線**檢視 MineRL 資料集軌跡（畫面、動作、獎勵）的桌面 GUI，非網頁、非即時[^minerl]。
- **MineDojo**（`MineDojo/MineDojo`，約 2,300 星）：Gym 風格的 Minecraft AI 代理研究框架，提供多模態觀測與複合動作空間，**本身不含遙測儀表板**[^minedojo]。

---

## 八、比較表

| 專案 | 星數 | 遙測內容 | 網頁即時 | Prometheus／Grafana | 對象 |
|---|---|---|---|---|---|
| prismarine-viewer | 411 | 3D 世界、實體、路徑 | 是（3D 檢視器） | 否 | 機器人與客戶端 |
| prismarine-web-client | 564 | 完整客戶端世界渲染 | 是 | 否 | 客戶端 |
| mineflayer-web-inventory | 99 | 背包、容器 | 是 | 否 | 機器人 |
| mineflayer-dashboard | 72 | 聊天、REPL、狀態 | 否（終端機） | 否 | 機器人 |
| mineflayer-radar | 44 | 實體雷達、位置 | 是 | 否 | 機器人 |
| mc-bot-dashboard | 0 | 位置、血量、背包、雷達 | 是 | 否 | 單一機器人 |
| bot-dashboard | 2 | 多機器人管理、日誌 | 是 | 否 | 多機器人 |
| mineflayer-prometheus | 1 | FPS、TPS、ping、位置、血量、日誌 | 是（Grafana） | 是 | 機器人 |
| hmc-prometheus | 4 | FPS、TPS、ping、玩家、JVM | 是（Grafana） | 是 | 真實客戶端 |
| sladkoff/minecraft-prometheus-exporter | 540 | TPS、JVM、玩家、區塊、實體 | 是（Grafana） | 是 | 伺服器 |
| cpburnz/minecraft-prometheus-exporter | 110 | 同上（Fabric／Forge） | 是（Grafana） | 是 | 伺服器 |
| bungeecord-prometheus-exporter | 94 | 代理網路、玩家 ping | 是（Grafana） | 是 | 代理 |
| spark | 1,400 | TPS、CPU、記憶體、取樣分析 | 是（結果檢視） | 否 | 伺服器 |
| BlueMap | 2,900 | 3D 世界地圖 | 是 | 否 | 伺服器 |
| VoxelDash | 260 | TPS、記憶體、CPU、玩家 | 是 | 否 | 伺服器 |
| MineTrax | 117 | 玩家分析、伺服器效能 | 是 | 否 | 伺服器 |

---

## 九、結論與建議

1. **沒有單一專案等同 rosboard。** rosboard 是「通用型機器人遙測儀表板」，而 Minecraft 生態將「3D 世界檢視」、「機器人狀態面板」、「時間序列指標」三者拆分成不同工具[^rosboard][^pv][^mfp]。

2. **最接近 rosboard 體驗的單一元件的，是 prismarine-viewer**：它提供即時 3D 世界與繪線 API（可疊加尋路路徑等標記），支援版本範圍廣，且是許多整合型面板的底層引擎[^pv]。

3. **若需要時間序列與告警，採 Prometheus／Grafana 路線**：機器人端用 mineflayer-prometheus、真實客戶端用 hmc-prometheus、伺服器端用 sladkoff 的匯出器，三者可整合到同一張 Grafana 儀表板[^mfp][^hmc][^sladkoff]。

4. **若要自建 rosboard 式 Minecraft 儀表板**，建議組合為：
   - **資料源**：mineflayer（提供位置、血量、飽食度、背包、世界狀態、實體等）[^pv][^mfp]。
   - **3D 世界元件**：prismarine-viewer（可疊加路徑與標記）[^pv]。
   - **背包元件**：mineflayer-web-inventory（或以其 TypeScript 實作為參考）[^inv]。
   - **時間序列與告警**：mineflayer-prometheus + Prometheus + Grafana[^mfp]。
   - **伺服器健康**：spark 或 sladkoff 匯出器[^spark][^sladkoff]。

5. **來源反思**：本報告多數星數與功能敘述來自各專案 GitHub 頁面與社群整理，屬第一手專案文件；惟多個「整合型機器人面板」（mc-bot-dashboard、bot-dashboard、RogueZephyr/MineFlayer、mineflayer-prometheus）皆為 0 至數星的新專案，功能宣稱可能未經廣泛驗證，且維護持續性未知，引用時應保留此不確定性。相對地，PrismarineJS 生態、spark、BlueMap 等為長期活躍且被廣泛採用，可信度較高[^pv][^spark][^bluemap]。此外，Prometheus／Grafana 類專案之指標清單以各專案 README 為準，實際可用指標可能隨版本變動。

---

## 參考文獻

[^rosboard]: Venkatraman, D. (n.d.). *rosboard* [Computer software]. Retrieved 2026-12-05, from https://github.com/dheera/rosboard

[^pv]: PrismarineJS. (n.d.). *prismarine-viewer* [Computer software]. Retrieved 2026-12-05, from https://github.com/PrismarineJS/prismarine-viewer

[^pwc]: PrismarineJS. (n.d.). *prismarine-web-client* [Computer software]. Retrieved 2026-12-05, from https://github.com/PrismarineJS/prismarine-web-client

[^panorama]: IceTank. (n.d.). *mineflayer-panorama* [Computer software]. Retrieved 2026-12-05, from https://github.com/IceTank/mineflayer-panorama

[^inv]: ImHarvol. (n.d.). *mineflayer-web-inventory* [Computer software]. Retrieved 2026-12-05, from https://github.com/ImHarvol/mineflayer-web-inventory

[^dash]: wvffle. (n.d.). *mineflayer-dashboard* [Computer software]. Retrieved 2026-12-05, from https://github.com/wvffle/mineflayer-dashboard

[^radar]: PrismarineJS. (n.d.). *mineflayer-radar* [Computer software]. Retrieved 2026-12-05, from https://github.com/PrismarineJS/mineflayer-radar

[^mcbdbot]: itskeimy. (n.d.). *mc-bot-dashboard* [Computer software]. Retrieved 2026-12-05, from https://github.com/itskeimy/mc-bot-dashboard

[^asydash]: AsylantenAnanas. (n.d.). *bot-dashboard* [Computer software]. Retrieved 2026-12-05, from https://github.com/AsylantenAnanas/bot-dashboard

[^rogue]: RogueZephyr. (n.d.). *MineFlayer* [Computer software]. Retrieved 2026-12-05, from https://github.com/RogueZephyr/MineFlayer

[^mfp]: headlesshq. (n.d.). *mineflayer-prometheus* [Computer software]. Retrieved 2026-12-05, from https://github.com/headlesshq/mineflayer-prometheus

[^hmc]: headlesshq. (n.d.). *hmc-prometheus* [Computer software]. Retrieved 2026-12-05, from https://github.com/headlesshq/hmc-prometheus

[^sladkoff]: sladkoff. (n.d.). *minecraft-prometheus-exporter* [Computer software]. Retrieved 2026-12-05, from https://github.com/sladkoff/minecraft-prometheus-exporter

[^cpburnz]: cpburnz. (n.d.). *minecraft-prometheus-exporter* [Computer software]. Retrieved 2026-12-05, from https://github.com/cpburnz/minecraft-prometheus-exporter

[^weihao]: weihao. (n.d.). *bungeecord-prometheus-exporter* [Computer software]. Retrieved 2026-12-05, from https://github.com/weihao/bungeecord-prometheus-exporter

[^spark]: lucko. (n.d.). *spark* [Computer software]. Retrieved 2026-12-05, from https://github.com/lucko/spark

[^bluemap]: BlueMap-Minecraft. (n.d.). *BlueMap* [Computer software]. Retrieved 2026-12-05, from https://github.com/BlueMap-Minecraft/BlueMap

[^voxeldash]: gnmyt. (n.d.). *VoxelDash* [Computer software]. Retrieved 2026-12-05, from https://github.com/gnmyt/VoxelDash

[^minetrax]: MineTrax. (n.d.). *minetrax* [Computer software]. Retrieved 2026-12-05, from https://github.com/MineTrax/minetrax

[^voyager]: MineDojo. (n.d.). *Voyager* [Computer software]. Retrieved 2026-12-05, from https://github.com/MineDojo/Voyager

[^mindcraft]: mindcraft-bots. (n.d.). *mindcraft* [Computer software]. Retrieved 2026-12-05, from https://github.com/mindcraft-bots/mindcraft

[^minerl]: minerllabs. (n.d.). *MineRL* [Computer software]. Retrieved 2026-12-05, from https://github.com/minerllabs/minerl

[^minedojo]: MineDojo. (n.d.). *MineDojo* [Computer software]. Retrieved 2026-12-05, from https://github.com/MineDojo/MineDojo
