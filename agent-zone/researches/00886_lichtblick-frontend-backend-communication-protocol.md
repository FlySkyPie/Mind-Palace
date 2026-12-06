# Lichtblick Web 前後端通訊協定研究

## 摘要

Lichtblick 是一套開源機器人資料視覺化與診斷工具，可在瀏覽器或桌面環境執行[^repo]。本報告針對其「網頁版」（web）探討前端與後端之間的通訊協定。

核心結論是：**Lichtblick 網頁版本質上是一個純前端（pure frontend）應用程式，本身不包含傳統意義上的後端伺服器**。專案維護者明確表示「Lichtblick 是一個純前端應用程式，所有處理都在客戶端進行」[^disc364]。因此，Lichtblick 網頁版並非「前端呼叫自家後端」，而是以**客戶端（client）角色主動向外部的資料來源伺服器建立連線**。最主要的即時資料協定是 **Foxglove WebSocket Protocol**（子協定字串為 `foxglove.websocket.v1` 與 `foxglove.sdk.v1`）[^fwwsplayer]，預設連線埠為 **8765**[^fwfactory]。

---

## 1. 背景：Lichtblick 的架構定位

### 1.1 專案概述

Lichtblick 由 Lichtblick-Suite 組織維護，採用 Mozilla Public License v2.0（MPL 2.0）授權，專案說明為「一套整合式的機器人視覺化與診斷工具，可在瀏覽器或 Linux、Windows、macOS 桌面環境使用」[^repo]。截至 2026-12-06，該倉庫約有 1.3k 顆星、768 個 fork，最新版本標籤為 `v1.31.0`（發布於 2026-11-16）[^repo][^releases]。

Lichtblick 源自 Foxglove Studio 的 fork，其架構與 Foxglove Studio 高度相似。

### 1.2 「沒有後端」的意義

在 GitHub 討論區中，維護者針對「Lichtblick 是純前端還是包含後端」的提問回覆：

> Lichtblick is a pure frontend application, everything is processed in client side. Maybe it can change in the future, but not soon probably.
> （Lichtblick 是一個純前端應用程式，所有處理都在客戶端進行。未來也許會改變，但短期內大概不會。）

該回覆發布於 2025-03-18[^disc364]。這代表：

- Lichtblick 網頁版是一個以 React／TypeScript 撰寫、由 Webpack 打包的單頁應用程式（SPA）。
- 網頁版部署時僅需一個**靜態檔案伺服器**（例如透過 Docker 映像檔 `ghcr.io/lichtblick-suite/lichtblick:latest` 於 8080 埠提供服務），容器內沒有任何應用邏輯後端[^repo]。
- Lichtblick 不「托管」資料；它扮演 **WebSocket 客戶端**，主動連線至外部伺服器（例如 rosbridge、Foxglove WebSocket 伺服器或自訂伺服器）。

```mermaid
graph LR
    subgraph Browser["瀏覽器 / 桌面（Lichtblick 前端）"]
        UI["React SPA<br/>Lichtblick 前端"]
    end
    subgraph External["外部資料來源（各自獨立運行的伺服器）"]
        FW["Foxglove WebSocket 伺服器<br/>ws://host:8765"]
        RB["rosbridge_server<br/>ws://host:9090"]
        HF["HTTP 檔案伺服器<br/>遠端 MCAP / bag"]
    end
    UI -- "WebSocket（出站連線）" --> FW
    UI -- "WebSocket（出站連線）" --> RB
    UI -- "HTTP（出站連線）" --> HF
```

> 圖 1：Lichtblick 網頁版以出站（outbound）連線方式，主動連接外部資料來源伺服器；前端本身不提供伺服器端邏輯。

---

## 2. 主要通訊協定：Foxglove WebSocket Protocol

### 2.1 傳輸層與子協定

Lichtblick 網頁版最主要、用於即時串流機器人資料的協定是 **Foxglove WebSocket Protocol**，其底層為標準 WebSocket（RFC 6455）[^fwwsblog]。

在 Lichtblick 原始碼 `packages/suite-base/src/players/FoxgloveWebSocketPlayer/index.ts` 中，建立連線時會同時提供兩個子協定字串：

```typescript
const subprotocols = [FoxgloveClient.SUPPORTED_SUBPROTOCOL, "foxglove.sdk.v1"];

this.#client = new FoxgloveClient({
  ws:
    typeof Worker !== "undefined"
      ? new WorkerSocketAdapter(this.#url, subprotocols)
      : (new WebSocket(this.#url, subprotocols) as IWebSocket),
});
```

其中 `FoxgloveClient.SUPPORTED_SUBPROTOCOL` 的值為 `"foxglove.websocket.v1"`[^fwclient]。因此實際送出的子協定清單為：

```
["foxglove.websocket.v1", "foxglove.sdk.v1"]
```

`foxglove.websocket.v1` 為原始 Foxglove WebSocket 協定；`foxglove.sdk.v1` 則是為相容於新版 Foxglove SDK 伺服器而加入的備援子協定[^disc547]。

### 2.2 預設連線埠與連線設定

在 `packages/suite-base/src/dataSources/FoxgloveWebSocketDataSourceFactory.ts` 中，連線對話框的 URL 欄位定義如下[^fwfactory]：

```typescript
{
  id: "url",
  label: "WebSocket URL",
  defaultValue: "ws://localhost:8765",
  ...
}
```

因此 **Foxglove WebSocket 的預設連線埠為 8765**，但使用者可於連線對話框中自由輸入任意 URL。

### 2.3 訊息格式

Foxglove WebSocket 協定在同一條 WebSocket 連線上，混合使用兩種訊框型態[^fwspec]：

- **JSON 文字訊框（text frame）**：用於控制訊息，例如訂閱、廣播、參數讀寫、服務呼叫等。
- **二進位訊框（binary frame）**：用於資料訊息，以 1 位元組的 opcode 開頭標示型別。

#### 2.3.1 伺服器 → 客戶端 控制訊息（JSON）

| 操作 | 說明 |
|---|---|
| `serverInfo` | 連線後立即發送，宣告伺服器名稱、能力（capabilities）、支援的編碼與 sessionId |
| `advertise` | 公告可用通道（channels），包含主題（topic）、編碼（encoding）、schema 名稱與內容 |
| `unadvertise` | 取消公告的通道 |
| `status` | 狀態訊息，等級分為 INFO / WARNING / ERROR |
| `parameterValues` | 回傳參數值 |
| `advertiseServices` | 公告可用服務 |
| `connectionGraphUpdate` | 連線圖更新（已發布／已訂閱主題、已公告服務） |

伺服器可在 `serverInfo` 中宣告下列能力（capabilities）[^fwspec]：`clientPublish`（允許客戶端發布）、`time`（時間廣播）、`parameters`、`parametersSubscribe`、`services`、`connectionGraph`、`assets`（提供 URDF／mesh 等資源），以及 Foxglove SDK 新增的 `PlaybackControl`（播放／暫停／跳轉）。

#### 2.3.2 客戶端 → 伺服器 控制訊息（JSON）

| 操作 | 說明 |
|---|---|
| `subscribe` | 訂閱通道 |
| `unsubscribe` | 取消訂閱 |
| `advertise` | 客戶端向伺服器公告自己可發布的通道（需 `clientPublish` 能力） |
| `getParameters` / `setParameters` | 參數讀取／設定 |
| `subscribeConnectionGraph` | 訂閱連線圖更新 |
| `fetchAsset` | 取得資源檔（如 URDF、mesh） |

#### 2.3.3 二進位資料訊框（opcode）

| 方向 | opcode | 名稱 | 說明 |
|---|---|---|---|
| 伺服器 → 客戶端 | `0x01` | MESSAGE_DATA | 訂閱通道上的序列化資料 |
| 伺服器 → 客戶端 | `0x02` | TIME | 伺服器時間廣播（用於時間軸同步） |
| 伺服器 → 客戶端 | `0x03` | SERVICE_CALL_RESPONSE | 服務呼叫回應 |
| 伺服器 → 客戶端 | `0x04` | FETCH_ASSET_RESPONSE | 資源取得回應 |
| 客戶端 → 伺服器 | `0x01` | MESSAGE_DATA | 客戶端發布資料 |
| 客戶端 → 伺服器 | `0x02` | SERVICE_CALL_REQUEST | 客戶端發起服務呼叫 |

以「伺服器 → 客戶端」的 MESSAGE_DATA 為例，其封包結構為[^fwspec]：

```
[opcode: 1 byte][subscriptionId: 4 bytes LE][timestamp: 8 bytes LE][payload: ...]
```

### 2.4 支援的資料編碼與 Schema 編碼

Lichtblick 的 Foxglove WebSocket Player 支援多種訊息編碼（message encoding）與對應的 schema 編碼（schema encoding）[^fwconstants]：

| 訊息編碼 | 對應 Schema 編碼 |
|---|---|
| `json` | `jsonschema` |
| `protobuf` | `protobuf` |
| `flatbuffer` | `flatbuffer` |
| `ros1` | `ros1msg` |
| `cdr` | `ros2idl`、`ros2msg`、`omgidl` |

`ros1` 為 ROS 1 的訊息序列化格式；`cdr` 為 ROS 2／DDS 使用的 CDR 序列化格式。

### 2.5 客戶端實作架構（Web Worker 設計）

Lichtblick 將 WebSocket 連線置於 **Web Worker** 中執行，以避免阻塞主執行緒（UI）。相關檔案位於 `packages/suite-base/src/players/FoxgloveWebSocketPlayer/`[^fwplayer_dir]：

| 檔案 | 用途 |
|---|---|
| `index.ts` | 主類別 `FoxgloveWebSocketPlayer`，負責連線、訂閱管理與訊息反序列化 |
| `worker.ts` | Web Worker 封裝，於獨立執行緒操作原生 `WebSocket` API |
| `WorkerSocketAdapter.ts` | 介接 Web Worker 與 `@foxglove/ws-protocol` 的 `IWebSocket` 介面 |
| `constants.ts` | 編碼常數（`SUPPORTED_PUBLICATION_ENCODINGS`、`ROS_ENCODINGS` 等） |
| `types.ts` | 通道、發布、服務等 TypeScript 型別 |
| `helpers.ts` | 資料型別名稱對應與狀態等級轉換工具 |
| `JsonMessageWriter.ts` | 將客戶端資料以 JSON 格式寫回伺服器 |

```mermaid
sequenceDiagram
    participant UI as Lichtblick UI（React）
    participant Player as FoxgloveWebSocketPlayer
    participant Worker as Web Worker（worker.ts）
    participant WS as 原生 WebSocket
    participant Srv as Foxglove WebSocket 伺服器

    UI->>Player: 以 URL 建立連線（ws://host:8765）
    Player->>Player: subprotocols = [foxglove.websocket.v1, foxglove.sdk.v1]
    Player->>Worker: WorkerSocketAdapter(url, subprotocols)
    Worker->>WS: new WebSocket(url, subprotocols)
    WS->>Srv: WebSocket 握手（帶子協定）
    Srv-->>WS: serverInfo（capabilities）
    Srv-->>WS: advertise（channels）
    Player->>Srv: subscribe（JSON 文字訊框）
    Srv-->>Player: MESSAGE_DATA（二進位訊框）
```

> 圖 2：Lichtblick 網頁版與 Foxglove WebSocket 伺服器的連線與訂閱流程。

---

## 3. 其他通訊方式與資料來源

Lichtblick 的「開啟連線」對話框（Open Connection）提供多種資料來源類型。下表整理各類型的協定與預設設定[^fwfactory][^rosbridge_factory][^ros1_factory][^velodyne_factory][^remote_factory][^webroot][^desktop_root]：

| 顯示名稱 | 識別碼 | 預設連線 | 網頁版可用 |
|---|---|---|---|
| Foxglove WebSocket | `foxglove-websocket` | `ws://localhost:8765` | 是 |
| Rosbridge | `rosbridge-websocket` | `ws://localhost:9090` | 是 |
| Remote file | `remote-file` | 遠端 `.bag`／`.mcap` 檔案 URL（HTTP） | 是 |
| ROS 1（原生 TCP） | `ros1-socket` | `http://localhost:11311`（ROS_MASTER_URI） | 否（僅桌面版） |
| Velodyne Lidar | `velodyne-device` | UDP 埠 `2369` | 否（僅桌面版） |

### 3.1 Rosbridge（ROS 1／ROS 2）

Lichtblick 可透過 `rosbridge_server` 套件提供的 WebSocket 端點直接連接 ROS 系統，預設埠為 9090。使用者只需在連線設定中輸入機器人的 IP 與埠號即可[^rosconde]。其實作位於 `packages/suite-base/src/players/RosbridgePlayer.ts`，使用 `@lichtblick/roslibjs` 函式庫，採用 rosbridge v2.0 協定（JSON 格式）[^rosbridge_factory]。

### 3.2 Remote file（HTTP）

Remote file 資料來源允許 Lichtblick 透過 **HTTP** 以 URL 讀取遠端的 `.bag` 或 `.mcap` 記錄檔，屬於一般 HTTP 檔案下載，而非即時串流[^remote_factory]。

### 3.3 僅限桌面版的原生連線

- **ROS 1 原生連線**（`ros1-socket`）：透過 XMLRPC（埠 11311）連接 ROS 1 Master，並以 TCPROS 訂閱主題，使用 `@lichtblick/xmlrpc` 與 `@lichtblick/ros1`[^ros1_factory]。
- **Velodyne Lidar**：直接解析 Velodyne 光達的 UDP 封包[^velodyne_factory]。
- **ROS 2 原生 DDS**：桌面版（Electron）可透過 DDS 直接連接 ROS 2，但瀏覽器環境受限制無法使用[^repo]。

上述兩者之所以僅限桌面版，是因為瀏覽器沙箱不允許任意 TCP／UDP Socket 存取；在原始碼中，它們註冊於桌面版的 `packages/suite-desktop/src/renderer/Root.tsx`，而未註冊於網頁版的 `packages/suite-web/src/WebRoot.tsx`[^webroot][^desktop_root]。

---

## 4. 檔案型資料來源（非連線）

除連線型資料來源外，Lichtblick 亦可開啟本機或遠端記錄檔，這些屬於檔案解析而非前後端通訊[^repo]：

- MCAP（`.mcap`）
- ROS 1 Bag（`.bag`）
- ROS 2 Bag（`.db3`）
- PX4 ULog（`.ulg`、`.ulog`）

---

## 5. 關鍵函式庫

| 函式庫 | 角色 |
|---|---|
| `@foxglove/ws-protocol` | Foxglove WebSocket 協定的客戶端／伺服器實作（提供 `FoxgloveClient`） |
| `@foxglove/schemas` | Foxglove 標準訊息 schema |
| `@lichtblick/roslibjs` | ROS 1 rosbridge WebSocket 客戶端 |
| `@lichtblick/ros1` | ROS 1 訊息定義與序列化 |
| `@lichtblick/rosmsg-serialization` | ROS 1 訊息寫入器 |
| `@lichtblick/rosmsg2-serialization` | ROS 2（CDR）訊息寫入器 |
| `@lichtblick/xmlrpc` | ROS 1 Master API 的 XMLRPC 客戶端 |
| `@mcap/core` | MCAP 檔案的讀寫 |
| `@lichtblick/electron-socket` | UDP／TCP Socket 支援（僅桌面版） |

---

## 6. 協定演進與注意事項

原始的 **`foxglove/ws-protocol`** 函式庫與其規格文件已於 **2025-08-05 前後封存（archived）並標示為 deprecated**，官方建議改用 **Foxglove SDK**（提供 C++、Python、Rust 版本）[^fwwsproto]。該規格頁面亦標註「本規格已過時……請改用 Foxglove SDK」[^fwspec]。Lichtblick 則透過在握手時額外提供 `foxglove.sdk.v1` 子協定來維持與新版 SDK 伺服器的相容性[^disc547]。

需注意的是，由於 Lichtblick 網頁版本身即為純前端應用，此處的「後端」並非 Lichtblick 專案的一部分，而是由使用者自行部署、與 Lichtblick 分離運行的資料來源伺服器（例如 rosbridge 或自訂的 Foxglove WebSocket 伺服器）。因此，「Lichtblick 的前後端通訊協定」實質上等同於「Lichtblick 作為客戶端所使用的對外資料協定」。

---

## 參考文獻

[^repo]: Lichtblick-Suite. (2026). *Lichtblick*. GitHub. Retrieved 2026-12-06, from https://github.com/Lichtblick-Suite/lichtblick

[^releases]: Lichtblick-Suite. (2026). *Releases · Lichtblick-Suite/lichtblick*. GitHub. Retrieved 2026-12-06, from https://github.com/Lichtblick-Suite/lichtblick/releases

[^disc364]: Lichtblick-Suite. (2025, March 18). *Frontend only or includes backend?* [Discussion #364]. GitHub. Retrieved 2026-12-06, from https://github.com/Lichtblick-Suite/lichtblick/discussions/364

[^disc547]: Lichtblick-Suite. (2025). *Discussion #547*. GitHub. Retrieved 2026-12-06, from https://github.com/Lichtblick-Suite/lichtblick/discussions/547

[^fwplayer_dir]: Lichtblick-Suite. (n.d.). *packages/suite-base/src/players/FoxgloveWebSocketPlayer*. GitHub. Retrieved 2026-12-06, from https://github.com/Lichtblick-Suite/lichtblick/tree/develop/packages/suite-base/src/players/FoxgloveWebSocketPlayer

[^fwwsplayer]: Lichtblick-Suite. (n.d.). *index.ts* [FoxgloveWebSocketPlayer source code]. GitHub. Retrieved 2026-12-06, from https://raw.githubusercontent.com/Lichtblick-Suite/lichtblick/develop/packages/suite-base/src/players/FoxgloveWebSocketPlayer/index.ts

[^fwconstants]: Lichtblick-Suite. (n.d.). *constants.ts* [FoxgloveWebSocketPlayer source code]. GitHub. Retrieved 2026-12-06, from https://raw.githubusercontent.com/Lichtblick-Suite/lichtblick/develop/packages/suite-base/src/players/FoxgloveWebSocketPlayer/constants.ts

[^fwfactory]: Lichtblick-Suite. (n.d.). *FoxgloveWebSocketDataSourceFactory.ts*. GitHub. Retrieved 2026-12-06, from https://raw.githubusercontent.com/Lichtblick-Suite/lichtblick/develop/packages/suite-base/src/dataSources/FoxgloveWebSocketDataSourceFactory.ts

[^fwclient]: Foxglove. (n.d.). *FoxgloveClient.ts* [ws-protocol source code]. GitHub. Retrieved 2026-12-06, from https://github.com/foxglove/ws-protocol/blob/main/typescript/ws-protocol/src/FoxgloveClient.ts

[^fwspec]: Foxglove. (n.d.). *spec.md* [Foxglove WebSocket protocol specification]. GitHub. Retrieved 2026-12-06, from https://github.com/foxglove/ws-protocol/blob/main/docs/spec.md

[^fwwsproto]: Foxglove. (n.d.). *ws-protocol* [Repository README]. GitHub. Retrieved 2026-12-06, from https://github.com/foxglove/ws-protocol

[^fwwsblog]: Foxglove. (2021). *Announcing the Foxglove WebSocket protocol*. Foxglove Blog. Retrieved 2026-12-06, from https://foxglove.dev/blog/announcing-the-foxglove-websocket-protocol

[^rosbridge_factory]: Lichtblick-Suite. (n.d.). *RosbridgeDataSourceFactory.ts*. GitHub. Retrieved 2026-12-06, from https://raw.githubusercontent.com/Lichtblick-Suite/lichtblick/develop/packages/suite-base/src/dataSources/RosbridgeDataSourceFactory.ts

[^ros1_factory]: Lichtblick-Suite. (n.d.). *Ros1SocketDataSourceFactory.ts*. GitHub. Retrieved 2026-12-06, from https://raw.githubusercontent.com/Lichtblick-Suite/lichtblick/develop/packages/suite-base/src/dataSources/Ros1SocketDataSourceFactory.ts

[^velodyne_factory]: Lichtblick-Suite. (n.d.). *VelodyneDataSourceFactory.ts*. GitHub. Retrieved 2026-12-06, from https://raw.githubusercontent.com/Lichtblick-Suite/lichtblick/develop/packages/suite-base/src/dataSources/VelodyneDataSourceFactory.ts

[^remote_factory]: Lichtblick-Suite. (n.d.). *RemoteDataSourceFactory.tsx*. GitHub. Retrieved 2026-12-06, from https://raw.githubusercontent.com/Lichtblick-Suite/lichtblick/develop/packages/suite-base/src/dataSources/RemoteDataSourceFactory.tsx

[^webroot]: Lichtblick-Suite. (n.d.). *WebRoot.tsx*. GitHub. Retrieved 2026-12-06, from https://raw.githubusercontent.com/Lichtblick-Suite/lichtblick/develop/packages/suite-web/src/WebRoot.tsx

[^desktop_root]: Lichtblick-Suite. (n.d.). *Root.tsx* [suite-desktop renderer]. GitHub. Retrieved 2026-12-06, from https://raw.githubusercontent.com/Lichtblick-Suite/lichtblick/develop/packages/suite-desktop/src/renderer/Root.tsx

[^rosconde]: Schnattinger, P. (2025). *Lichtblick: Connection with robot* [ROSCon DE 2025 navigation workshop]. Retrieved 2026-12-06, from https://pschnattinger.github.io/roscon_de_2025_navigation_workshop/lichtblick/lichtblick.html
