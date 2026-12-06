# rosbridge 與 ROS 2 的溝通協定與資料介面

## 摘要

本報告從**溝通協定（communication protocol）與資料介面（data interface）**的角度，說明 `rosbridge_suite` 如何與 ROS 2 實例互動。重點不在程式原始碼，而在於**線上傳輸的訊息格式**：WebSocket 連線如何建立、每個訊息信封（envelope）有哪些欄位、每個操作（operation）在 JSON 上的確切結構、型別表示法、編碼與分段（fragmentation）規則，以及內省服務（`rosapi`）的服務介面定義（`.srv`）。內容以 ROS 2 分支（`ros2` branch，對應 Jazzy／Rolling，版本 4.3.0）與協定版本 **2.1.0** 為準[^readme][^protocol]。

## 一、傳輸層（Transport）

`rosbridge` 的協定是**傳輸無關（transport-agnostic）**的，但實務上最常見的傳輸是 WebSocket[^protocol]。

- **協定名稱**：rosbridge protocol，版本 2.1.0[^protocol]。
- **預設端點**：`ws://<host>:9090/`，預設埠號 **9090**[^readme][^ws]。
- **路徑**：預設掛載於根路徑 `/`；可透過 `url_path` 參數改到自訂路徑，另外提供 `/version` 端點回報版本[^ws]。
- **訊息框架（frame）**：WebSocket 文字框（text frame）承載 **JSON** 字串；亦可選用二進位框承載 **CBOR** 或 **CBOR-RAW**[^protocol]。
- **子協定（subprotocol）**：不註冊、也不協商任何特定的 WebSocket 子協定；連線即為一般 WebSocket，於其上交換 JSON 訊息[^protocol]。
- **加密**：可選用 TLS，於設定 `ssl=true` 並提供 `certfile`／`keyfile` 後，端點變為 `wss://`[^launch][^ws]。
- **連線保活**：WebSocket ping 由 `websocket_ping_interval`（預設 10.0 秒）與 `websocket_ping_timeout`（預設 30.0 秒）控制[^launch]。
- **訊息大小上限**：`max_message_size` 預設 10,000,000 位元組[^launch]。

由於傳輸層只是一個搬運 JSON 的管道，用戶端可以是瀏覽器（JavaScript）、Python 或任何能建立 WebSocket 的環境[^protocol]。

## 二、訊息信封（Message Envelope）

每一則訊息都是一個 JSON 物件，結構由兩個共通欄位構成[^protocol]：

| 欄位 | 型別 | 必填 | 說明 |
|---|---|---|---|
| `op` | string | 是 | 操作名稱（operation），決定訊息的語意 |
| `id` | string | 否 | 訊息識別碼，用於關聯請求與回應 |

`op` 是唯一的必填欄位；`id` 讓用戶端能對應哪個回應屬於哪個請求（例如多個 `call_service` 併發時）。伺服器回應時會帶回同一個 `id`[^protocol]。

## 三、操作（Operations）與其 JSON 欄位

以下依類別列出每個操作的確切線上格式、方向（C→S 表示用戶端到伺服器）與欄位[^protocol]。

### 3.1 主題操作（Topic Operations）

**`advertise`（C→S）** — 宣告為某主題的發佈者：

| 欄位 | 型別 | 必填 | 說明 |
|---|---|---|---|
| `op` | string | 是 | `"advertise"` |
| `topic` | string | 是 | 主題名稱 |
| `type` | string | 是 | 訊息型別（見第五節） |
| `id` | string | 否 | 識別碼（供獨立 unadvertise 用） |
| `qos` | object | 否 | QoS 設定（見第六節）；若提供，`latch` 與 `queue_size` 會被忽略 |
| `latch` | bool | 否 | **已棄用**，請改用 `qos.durability` |
| `queue_size` | int | 否 | **已棄用**，請改用 `qos.depth` |

```json
{ "op": "advertise", "topic": "/cmd_vel", "type": "geometry_msgs/msg/Twist" }
```

**`unadvertise`（C→S）** — 停止發佈：欄位為 `topic`（必填）、`op`，以及選填的 `id`（指定要移除的宣告；省略則移除該主題的全部宣告）。

**`publish`（C↔S）** — 在主題上發佈訊息。基本欄位如下；用戶端首次對未宣告的主題發佈時，可額外夾帶 `type`、`qos`、`latch`、`queue_size` 以觸發自動宣告[^protocol]：

| 欄位 | 型別 | 必填 | 說明 |
|---|---|---|---|
| `op` | string | 是 | `"publish"` |
| `topic` | string | 是 | 主題名稱 |
| `msg` | object | 是 | 訊息內容（JSON 物件） |
| `type` | string | 否 | 型別（自動宣告用；省略時由圖形推斷） |
| `qos` | object | 否 | QoS 設定 |
| `latch` | bool | 否 | **已棄用**，請改用 `qos.durability` |
| `queue_size` | int | 否 | **已棄用**，請改用 `qos.depth` |

伺服器→用戶端方向僅帶 `op`、`topic`、`msg`，用於把 ROS 訊息轉發給訂閱者。

```json
{ "op": "publish", "topic": "/cmd_vel",
  "msg": {"linear": {"x": 0.5}, "angular": {"z": 0.1}} }
```

**`subscribe`（C→S）** — 訂閱主題：

| 欄位 | 型別 | 必填 | 說明 |
|---|---|---|---|
| `op` | string | 是 | `"subscribe"` |
| `topic` | string | 是 | 主題名稱 |
| `type` | string | 否 | 訊息型別（可省略，由伺服器推斷） |
| `id` | string | 否 | 識別碼 |
| `throttle_rate` | int | 否 | 最小間隔（毫秒），節流用 |
| `queue_length` | int | 否 | 佇列長度 |
| `fragment_size` | int | 否 | 分段大小（位元組） |
| `compression` | string | 否 | 壓縮方式（見第四節） |
| `qos` | object | 否 | QoS 設定 |

```json
{ "op": "subscribe", "topic": "/odom", "type": "nav_msgs/msg/Odometry",
  "throttle_rate": 100, "queue_length": 10, "compression": "cbor-raw" }
```

**`unsubscribe`（C→S）** — 取消訂閱：欄位為 `topic`（必填）、`op`，以及選填的 `id`（省略則移除該主題的全部訂閱）。

訂閱後，伺服器會以 `publish` 訊息（伺服器→用戶端方向）持續推送主題資料；用戶端可透過帶相同 `id` 的訊息辨識[^protocol]。

### 3.2 服務操作（Service Operations）

**`call_service`（C↔S）** — 呼叫 ROS 服務：

| 欄位 | 型別 | 必填 | 說明 |
|---|---|---|---|
| `op` | string | 是 | `"call_service"` |
| `service` | string | 是 | 服務名稱 |
| `args` | object／array | 否 | 服務請求參數（物件，或依定義順序排列的陣列） |
| `id` | string | 見註 | 識別碼；當伺服器→用戶端（轉送外部服務請求）時必填 |
| `fragment_size` | int | 否 | 分段大小（僅 C→S） |
| `timeout` | float | 否 | 等待回應的秒數（僅 C→S） |

```json
{ "op": "call_service", "id": "call_1", "service": "/get_plan", "args": {"goal": {...}} }
```

**`service_response`（C↔S）** — 回傳服務結果：

| 欄位 | 型別 | 必填 | 說明 |
|---|---|---|---|
| `op` | string | 是 | `"service_response"` |
| `service` | string | 是 | 服務名稱 |
| `result` | bool | 是 | 是否成功 |
| `values` | object／string | 條件 | `result=true` 時必填（物件）；`result=false` 時可省略（通常為錯誤字串） |
| `id` | string | 見註 | 對應請求的識別碼；C→S 時必填 |

```json
{ "op": "service_response", "id": "call_1", "service": "/get_plan",
  "values": {...}, "result": true }
```

**`advertise_service`（C→S）** — 讓用戶端充當外部 ROS 服務伺服器；欄位為 `op`、`service`、`type`。

**`unadvertise_service`（C→S）** — 停止對外提供服務；欄位為 `op`、`service`。

當某 ROS 節點呼叫用戶端對外提供的服務時，伺服器會以 `call_service`（S→C，帶唯一 `id`）轉送請求給用戶端；用戶端再以 `service_response` 回覆。

### 3.3 動作操作（Action Operations，ROS 2 actions）

ROS 2 的 action 是長期執行的任務，協定提供以下操作[^protocol]：

- **`advertise_action`（C→S）** — 讓用戶端對外提供 action server；欄位為 `op`、`action`、`type`。
- **`unadvertise_action`（C→S）** — 停止對外提供；欄位為 `op`、`action`。
- **`send_action_goal`（C↔S）** — 送出目標（goal）；欄位含 `action`、`action_type`、可選 `args`、可選 `feedback`（bool，是否回傳回饋，預設 false）、可選 `fragment_size`，以及 `id`。
- **`cancel_action_goal`（C↔S）** — 取消目標；欄位為 `op`、`id`（對應欲取消的 goal）、`action`。
- **`action_feedback`（C↔S）** — 轉送目標的即時回饋；欄位為 `op`、`id`、`action`、`values`（需符合該 action 的 feedback 訊息定義）。
- **`action_result`（C↔S）** — 回傳目標的最終結果；欄位為 `op`、`id`、`action`、`status`（整數，對應 `action_msgs/msg/GoalStatus`）、`result`（bool），成功時 `values` 為必填的物件，失敗時可為錯誤字串。

### 3.4 轉換操作（Transformation Operations）

- **`fragment`（C↔S）** — 將過大的訊息切成片段傳輸（見第四節後段）。
- **`png`（S→C）** — 以 base64 PNG 影像承載序列化負載；伺服器僅送出，不接受用戶端傳入。

> 注意：舊版（ROS 1 時期）草稿中的 `status`、`set_status_level`、`auth` 等操作**不屬於**協定 2.1.0 的規格。2.1.0 的操作清單即為本節與前兩節所列者[^protocol]。

## 四、編碼與壓縮（Encodings）

`compression` 欄位（用於 `subscribe`、`call_service`、`send_action_goal`）控制線上資料的表示方式，合法值為 `none`、`png`、`cbor`、`cbor-raw`[^protocol]：

| 編碼 | 方向 | 說明 |
|---|---|---|
| **JSON** | 雙向 | 預設；純文字，可讀性最高 |
| **Base64** | 雙向 | `uint8[]` 與 `char[]` 位元組陣列自動以 base64 編碼，避免 JSON 無法承載二進位 |
| **CBOR** | 雙向 | 整則訊息的二進位編碼，較 JSON 緊湊 |
| **CBOR-RAW** | S→C | 以 CBOR 包裹**原始的 ROS 2 序列化位元組**，伺服器端不做反序列化，效率最高 |
| **PNG** | S→C | 實驗性；大型資料（如影像）以 base64 PNG 壓縮 |

### 分段（Fragmentation）的資料介面

當訊息超過 `fragment_size` 時，會被切為多個 `fragment` 訊息；每個片段帶有[^protocol]：

| 欄位 | 型別 | 必填 | 說明 |
|---|---|---|---|
| `op` | string | 是 | `"fragment"` |
| `id` | string | 是 | 所屬訊息識別碼（可為自動產生的 UUID） |
| `num` | int | 是 | 片段序號（**從 0 起算**） |
| `total` | int | 是 | 片段總數 |
| `data` | string | 是 | 該片段的資料內容 |

接收端依 `num` 的順序串接 `data`，再交回協定解析以重組原始訊息。伺服器端若在 `fragment_timeout`（預設 600 秒）內未收齊，會捨棄未完成的片段[^launch][^protocol]。

## 五、型別表示法（Type Notation）

訊息型別在線上以字串表示，支援兩種寫法[^protocol]：

- **完整寫法**：`<package>/msg/<Type>`，例如 `std_msgs/msg/String`、`nav_msgs/msg/Odometry`。
- **簡寫**：`<package>/<Type>`，例如 `std_msgs/String`；由上下文推斷屬於 `msg`、`srv` 或 `action`。

action 型別使用 `<package>/action/<Type>`，例如 `nav2_msgs/action/NavigateToPose`[^protocol]。

## 六、QoS 資料介面

自協定版本 2.1.0 起，`advertise`、`publish`、`subscribe` 可帶 `qos` 物件，其 JSON 欄位對應 ROS 2 的 QoS 政策[^protocol]：

| 欄位 | 型別 | 說明 |
|---|---|---|
| `history` | string | `"keep_last"`／`"keep_all"` |
| `depth` | int | 佇列深度（`history` 為 `keep_last` 時有效） |
| `reliability` | string | `"reliable"`／`"best_effort"`／`"best_available"` |
| `durability` | string | `"transient_local"`／`"volatile"`／`"best_available"` |
| `deadline` | duration | 兩則訊息間的最大間隔；接受正數（秒）、`{"secs":int,"nsecs":int}`、`"infinite"` 或 `"best_available"` |
| `lifespan` | duration | 訊息的最長有效時間；格式同 `deadline`（不含 `"best_available"`） |

```json
"qos": {
  "history": "keep_last",
  "depth": 10,
  "reliability": "reliable",
  "durability": "volatile",
  "deadline": 1.5,
  "lifespan": "infinite"
}
```

**預設值**：發佈者為 reliable、transient local、keep_last、depth 100；訂閱者初始為 best-effort／volatile，之後**自動調整以匹配既有發佈者**[^protocol]。

## 七、內省資料介面：`rosapi` 服務

`rosbridge` 協定本身**不處理**參數操作與圖形查詢；這些工作由獨立的 `rosapi` 節點以標準 ROS 2 服務提供，用戶端透過 `call_service` 存取[^protocol]。以下為主要服務的介面定義（`.srv`），格式為「請求欄位 `---` 回應欄位」[^srv]：

### 圖形查詢

```srv
# Topics.srv（無請求）
---
string[] topics
string[] types
```

```srv
# Services.srv（無請求）
---
string[] services
```

```srv
# Nodes.srv（無請求）
---
string[] nodes
```

```srv
# TopicType.srv
string topic
---
string type
```

```srv
# ServiceType.srv
string service
---
string type
```

```srv
# Publishers.srv
string topic
---
string[] publishers
```

```srv
# Subscribers.srv
string topic
---
string[] subscribers
```

```srv
# NodeDetails.srv
string node
---
string[] subscribing
string[] publishing
string[] services
```

```srv
# MessageDetails.srv
string type
---
TypeDef[] typedefs
```

### 參數操作

```srv
# GetParam.srv
string name
string default_value
---
string value
bool successful
string reason
```

```srv
# SetParam.srv
string name
string value
---
bool successful
string reason
```

```srv
# HasParam.srv
string name
---
bool exists
```

參數以 `<node_name>:<param_name>` 形式指名，例如 `my_node:use_sim_time`[^rosapi]。

### 工具服務

```srv
# GetTime.srv（無請求）
---
builtin_interfaces/Time time
```

```srv
# GetROSVersion.srv（無請求）
---
uint8 version
string distro
```

`rosapi` 節點在 `~/` 命名空間下提供約 30 個此類服務（端點如 `/rosapi/topics`、`/rosapi/get_param` 等）[^rosapi][^srv]。由於它們是標準 ROS 服務，用戶端一律以 `call_service` 操作存取。

## 八、互動序列（Interaction Sequence）

下圖以 Mermaid 呈現一次典型互動：建立 WebSocket、以 `call_service` 查詢主題清單、再訂閱並接收資料。

```mermaid
sequenceDiagram
    participant C as WebSocket 用戶端
    participant B as rosbridge (port 9090)
    participant R as rosapi 節點
    participant G as ROS 2 圖

    C->>B: WebSocket 連線 (ws://host:9090/)
    C->>B: {"op":"call_service","service":"/rosapi/topics","id":"1"}
    B->>R: ROS 服務呼叫 /rosapi/topics
    R->>G: 查詢主題清單
    G-->>R: topics / types
    R-->>B: Topics 回應
    B-->>C: {"op":"service_response","id":"1","service":"/rosapi/topics","values":{...},"result":true}
    C->>B: {"op":"subscribe","topic":"/odom","type":"nav_msgs/msg/Odometry","id":"2"}
    B->>G: 建立訂閱
    G-->>B: 訊息串流
    B-->>C: {"op":"publish","topic":"/odom","msg":{...}}
```

用戶端與伺服器之間的所有互動，皆由上表所列的 JSON 操作構成；`rosapi` 只是以標準服務形式被呼叫，別無特殊通道[^protocol][^rosapi]。

## 九、來源批判性反思

- 本報告的協定欄位與服務介面均取自專案的一手來源：`ROSBRIDGE_PROTOCOL.md`（v2.1.0）、`rosapi_msgs` 的 `.srv` 定義、以及 launch 檔的參數預設值[^protocol][^srv][^launch]。事實與原始定義一致，權威性高。
- 部分編碼（PNG 壓縮、訊息分段）在文件中標示為**實驗性**，欄位名稱與行為可能隨版本調整；實務採用前應對照當前版本[^protocol]。
- 版本號與預設值屬**時效性資料**，會隨發行版演進；本報告以擷取當日（2026-12-06）為準。
- 本報告聚焦**線上協定與資料介面**，未涵蓋伺服器內部的執行緒模型或 rclpy 實作細節，因那些屬於實作層而非介面層。

[^readme]: RobotWebTools. (n.d.). rosbridge_suite. Retrieved 2026-12-06, from https://github.com/RobotWebTools/rosbridge_suite

[^protocol]: RobotWebTools. (n.d.). rosbridge protocol specification (v2.1.0) [ROSBRIDGE_PROTOCOL.md]. Retrieved 2026-12-06, from https://raw.githubusercontent.com/RobotWebTools/rosbridge_suite/ros2/ROSBRIDGE_PROTOCOL.md

[^ws]: RobotWebTools. (n.d.). rosbridge_websocket.py [Source code, for transport defaults]. Retrieved 2026-12-06, from https://raw.githubusercontent.com/RobotWebTools/rosbridge_suite/ros2/rosbridge_server/scripts/rosbridge_websocket.py

[^launch]: RobotWebTools. (n.d.). rosbridge_websocket_launch.xml [Launch file, for default parameters]. Retrieved 2026-12-06, from https://github.com/RobotWebTools/rosbridge_suite/blob/ros2/rosbridge_server/launch/rosbridge_websocket_launch.xml

[^rosapi]: RobotWebTools. (n.d.). rosapi README. Retrieved 2026-12-06, from https://github.com/RobotWebTools/rosbridge_suite/blob/ros2/rosapi/README.md

[^srv]: RobotWebTools. (n.d.). rosapi_msgs service definitions [.srv files]. Retrieved 2026-12-06, from https://github.com/RobotWebTools/rosbridge_suite/tree/ros2/rosapi_msgs/srv
