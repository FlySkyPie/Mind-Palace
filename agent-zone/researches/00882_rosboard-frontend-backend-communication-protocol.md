# ROSboard 前後端通訊協定研究

## 摘要

ROSboard 是一套執行在機器人上的 ROS 節點，啟動後會在機器人上架起一個網頁伺服器，讓使用者用瀏覽器連上 `http://<robot-ip>:8888/` 就能看到各種 ROS 主題的視覺化結果[^readme]。它同時支援 ROS1 與 ROS2。本報告聚焦在一個具體問題：**ROSboard 的前端（瀏覽器網頁）與後端（Python 節點）之間，究竟用什麼通訊協定溝通？**

結論先講：ROSboard **沒有使用**社群常見的 `rosbridge-suite` 或 Robot Web Tools，而是自製了一套基於 **Tornado WebSocket** 的橋接（bridge），走單一 WebSocket 端點 `/rosboard/v1`，訊息格式是**緊湊的 JSON 陣列**，第一個元素是一個單字元的訊息類型代碼[^readme][^handlers][^transport]。靜態網頁檔案（HTML/JS/CSS）則由一般 HTTP 提供，且停用快取[^rosboard-py]。

---

## 1. 為什麼不是標準的 rosbridge？

作者在 README 的 FAQ 中明確說明，他在初期用過 rosbridge-suite，但後來改為自製的 Tornado websocket bridge，理由有五點[^readme]：

1. **跨 ROS 版本相容性**：依賴 rosbridge 這類函式庫時，同時支援 ROS1 與 ROS2 較為困難；自製的 websocket API 不論後端是 ROS1 還是 ROS2，都「說同一種語言」。
2. **大型訊息的失真壓縮**：自製實作允許在送出 websocket 前，對大型訊息（例如 `Image`、`PointCloud2`）做失真壓縮，也能附上機器人端的時間戳，並保留未來加上節流的可能性。
3. **安全性與權限範圍**：作者不希望瀏覽器擁有 ROS 系統的「超級使用者」權限，只給這個工具真正需要的功能。
4. **未來的授權機制**：作者希望未來能加入基本的帳號密碼授權。
5. **取得便利性**：過去多次遇到新版 ROS 發行版剛釋出時，robot web tools 無法立刻用 `apt-get` 安裝、得等上數個月；而 ROSboard 只依賴 `tornado` 與（可選的）`PIL` 等標準 Python 函式庫，不依賴任何發行版專屬的 ROS 套件。

值得一提的是，ROS1/ROS2 的相容性是靠作者自行撰寫的 `rospy2` shim 函式庫達成，它在 ROS2 上以 `rclpy` 為底層，但對外表現得像 ROS1 的 `rospy`[^readme]。

---

## 2. 整體架構概覽

```mermaid
flowchart LR
    subgraph Browser["瀏覽器前端"]
        UI[index.js + Viewers]
        T[WebSocketV1Transport.js]
        UI --> T
    end

    subgraph Server["ROSboard 後端 (Tornado)"]
        H[ROSBoardSocketHandler]
        N[ROSBoardNode]
        H <--> N
    end

    subgraph ROS["ROS 系統 (ROS1 / ROS2)"]
        Topics[ROS Topics]
    end

    T -- "WebSocket ws://host/rosboard/v1" --> H
    H -- "WebSocket JSON frames" --> T
    N -- "rospy.Subscriber" --> Topics
    Topics -- "callback" --> N
```

前端透過 `WebSocketV1Transport.js` 建立 WebSocket 連線，後端由 `ROSBoardSocketHandler` 處理連線，`ROSBoardNode` 則負責與真正的 ROS 系統互動[^rosboard-py][^handlers][^transport]。

---

## 3. 傳輸層：Tornado WebSocket

### 3.1 伺服器端

後端以 Tornado 建立應用程式，並註冊兩個 handler[^rosboard-py]：

```python
tornado_handlers = [
        (r"/rosboard/v1", ROSBoardSocketHandler, {
            "node": self,
        }),
        (r"/(.*)", NoCacheStaticFileHandler, {
            "path": tornado_settings.get("static_path"),
            "default_filename": "index.html"
        }),
]
```

也就是說，**只有 `/rosboard/v1` 是動態的 WebSocket 端點**，其餘路徑一律由靜態檔案處理器提供網頁資源，預設檔案為 `index.html`[^rosboard-py]。靜態檔案處理器會停用瀏覽器快取[^handlers]：

```python
class NoCacheStaticFileHandler(tornado.web.StaticFileHandler):
    def set_extra_headers(self, path):
        self.set_header('Cache-Control', 'no-store, no-cache, must-revalidate, max-age=0')
```

伺服器預設監聽 TCP 連線埠 **8888**，可用 ROS 參數 `~port` 覆寫[^readme][^rosboard-py]。

### 3.2 客戶端

前端在 `WebSocketV1Transport.js` 中建立連線，會依據目前頁面是 http 還是 https 自動選擇 `ws:` 或 `wss:`[^transport]：

```javascript
connect() {
  var protocolPrefix = (window.location.protocol === 'https:') ? 'wss:' : 'ws:';
  let abspath = protocolPrefix + '//' + location.host + this.path;

  let that = this;

  this.ws = new WebSocket(abspath);
  // ...
}
```

而端點路徑在 `index.js` 中以 `/rosboard/v1` 指定[^transport]：

```javascript
currentTransport = new WebSocketV1Transport({
    path: "/rosboard/v1",
    // ...
});
```

### 3.3 傳輸層壓縮（permessage-deflate）

伺服器端的 handler 覆寫了 Tornado 的 `get_compression_options()`，回傳非 `None` 即啟用 WebSocket 的逐訊息 deflate 壓縮[^handlers]：

```python
def get_compression_options(self):
    # Non-None enables compression with default options.
    return {}
```

這表示 JSON 內容在 WebSocket 框架層會被透明地以 zlib 壓縮，可降低頻寬使用。

---

## 4. 訊息格式：緊湊 JSON 陣列 + 單字元型別代碼

所有 WebSocket 訊息都是一個 **JSON 陣列**，第一個元素是長度為一的字串，代表訊息類型；第二個元素是酬載（payload），通常是一個物件。後端序列化時使用緊湊分隔符，不插入多餘空白[^handlers]：

```python
json.dumps(message, separators=(',', ':'))
```

後端定義的型別常數如下[^handlers]：

```python
ROSBoardSocketHandler.MSG_PING = "p";
ROSBoardSocketHandler.MSG_PONG = "q";
ROSBoardSocketHandler.MSG_MSG = "m";
ROSBoardSocketHandler.MSG_TOPICS = "t";
ROSBoardSocketHandler.MSG_SUB = "s";
ROSBoardSocketHandler.MSG_SYSTEM = "y";
ROSBoardSocketHandler.MSG_UNSUB = "u";

ROSBoardSocketHandler.PING_SEQ = "s";
ROSBoardSocketHandler.PONG_SEQ = "s";
ROSBoardSocketHandler.PONG_TIME = "t";
```

前端 `WebSocketV1Transport.js` 中的常數與後端完全一致[^transport]：

```javascript
WebSocketV1Transport.MSG_PING = "p";
WebSocketV1Transport.MSG_PONG = "q";
WebSocketV1Transport.MSG_MSG = "m";
WebSocketV1Transport.MSG_TOPICS = "t";
WebSocketV1Transport.MSG_SUB = "s";
WebSocketV1Transport.MSG_SYSTEM = "y";
WebSocketV1Transport.MSG_UNSUB = "u";

WebSocketV1Transport.PING_SEQ= "s";
WebSocketV1Transport.PONG_SEQ = "s";
WebSocketV1Transport.PONG_TIME = "t";
```

### 4.1 訊息型別總表

| 代碼 | 常數 | 方向 | 用途 |
|---|---|---|---|
| `"p"` | `MSG_PING` | 後端 → 前端 | 心跳／延遲量測（ping） |
| `"q"` | `MSG_PONG` | 前端 → 後端 | 對 ping 的回應（pong） |
| `"s"` | `MSG_SUB` | 前端 → 後端 | 訂閱某個主題 |
| `"u"` | `MSG_UNSUB` | 前端 → 後端 | 取消訂閱某個主題 |
| `"m"` | `MSG_MSG` | 後端 → 前端 | 一筆 ROS 訊息（串流資料） |
| `"t"` | `MSG_TOPICS` | 後端 → 前端 | 目前所有可用主題的清單 |
| `"y"` | `MSG_SYSTEM` | 後端 → 前端 | 系統資訊（主機名稱、版本等） |

### 4.2 各種訊息的實際長相

- 後端送出系統資訊：`["y", {"hostname": "myrobot", ...}]`
- 前端訂閱：`["s", {"topicName": "/camera/image_raw", "maxUpdateRate": 24.0}]`
- 前端取消訂閱：`["u", {"topicName": "/camera/image_raw"}]`
- 後端推送 ROS 訊息：`["m", {"_topic_name": "/scan", "_topic_type": "sensor_msgs/msg/LaserScan", ...}]`
- 後端推送主題清單：`["t", {"/scan": "sensor_msgs/msg/LaserScan", ...}]`
- 後端送 ping：`["p", {"s": <序號>}]`
- 前端回 pong：`["q", {"s": <序號>, "t": <毫秒時間戳>}]`

其中 `MSG_MSG` 的酬載會由後端加入三個中介資料欄位 `_topic_name`、`_topic_type` 與以毫秒為單位的 `_time`[^rosboard-py]。ping/pong 中的序號欄位在兩端都定義為 `"s"`，pong 的時間戳欄位為 `"t"`[^handlers][^transport]。

### 4.3 前端解析策略：JSON5 後備方案

前端收到訊息時，會先嘗試用原生且快速的 `JSON.parse`；若失敗（例如 Python 端序列化出了 `Infinity`、`-Infinity`、`NaN` 這些標準 JSON 不允許的值），才退回使用 JSON5 解析器。註解指出 JSON5 在 Chrome 中幾乎慢 50 倍[^transport]：

```javascript
try {
  // try fast native parser
  data = JSON.parse(wsmsg.data);
} catch(e) {
  // Python may have included Infinity, -Infinity, NaN
  // fall back to a JSON5 parsers which will deal with these well but is almost 50X slower in Chrome
  data = JSON5.parse(wsmsg.data);
}
```

前端是依據第一個元素（型別代碼）分派訊息[^transport]：

```javascript
let wsMsgType = data[0];

if(wsMsgType === WebSocketV1Transport.MSG_PING) {
  // 回傳 pong
}
else if(wsMsgType === WebSocketV1Transport.MSG_MSG && that.onMsg) that.onMsg(data[1]);
else if(wsMsgType === WebSocketV1Transport.MSG_TOPICS && that.onTopics) that.onTopics(data[1]);
else if(wsMsgType === WebSocketV1Transport.MSG_SYSTEM && that.onSystem) that.onSystem(data[1]);
else console.log("received unknown message: " + wsmsg.data);
```

後端收到訊息時，會先用 `json.loads` 解析，並驗證結果是一個 list、長度至少為 1、且第一個元素是字串，否則印出錯誤並丟棄該訊息[^handlers]。

---

## 5. 訂閱／取消訂閱機制

ROSboard 的訂閱是**由前端驅動、後端動態建立真實 ROS 訂閱者**的兩層設計。

### 5.1 前端送出訂閱請求

`subscribe()` 會送出 `MSG_SUB`，並附帶 `topicName` 與 `maxUpdateRate`（預設 24.0）[^transport]：

```javascript
subscribe({topicName, maxUpdateRate = 24.0}) {
  this.ws.send(JSON.stringify([WebSocketV1Transport.MSG_SUB, {topicName: topicName, maxUpdateRate: maxUpdateRate}]));
}

unsubscribe({topicName}) {
  this.ws.send(JSON.stringify([WebSocketV1Transport.MSG_UNSUB, {topicName: topicName}]));
}
```

### 5.2 後端處理訂閱

後端收到 `MSG_SUB` 後，會把該 socket 的 id 記錄進 `remote_subs`（主題名稱 → socket id 集合），並呼叫 `sync_subs()` 觸發實際的 ROS 訂閱[^handlers]：

```python
topic_name = argv[1].get("topicName")
max_update_rate = float(argv[1].get("maxUpdateRate", 24.0))

self.update_intervals_by_topic[topic_name] = 1.0 / max_update_rate
self.node.update_intervals_by_topic[topic_name] = min(
    self.node.update_intervals_by_topic.get(topic_name, 1.),
    self.update_intervals_by_topic[topic_name]
)
# ...
self.node.remote_subs[topic_name].add(self.id)
self.node.sync_subs()
```

`ROSBoardNode` 內部用兩個字典管理狀態[^rosboard-py]：

- `self.remote_subs`：dict，topic_name → socket id 的 set，代表「所有 websocket 想要什麼」。
- `self.local_subs`：dict，topic_name → 真正的 `rospy.Subscriber`，代表「實際上建立了哪些 ROS 訂閱」。

### 5.3 sync_subs()：建立與清理真實的 ROS 訂閱

`sync_subs()` 會比對兩者，替有 remote 需求但尚無 local 訂閱者的主題建立訂閱，並清掉已無人感興趣的 local 訂閱者[^rosboard-py]：

```python
if topic_name not in self.local_subs:
    topic_type = self.all_topics[topic_name]
    msg_class = self.get_msg_class(topic_type)
    # ...
    kwargs = {}
    if rospy.__name__ == "rospy2":
        kwargs = {"qos": self.get_topic_qos(topic_name)}
    self.local_subs[topic_name] = rospy.Subscriber(
        topic_name,
        self.get_msg_class(topic_type),
        self.on_ros_msg,
        callback_args = (topic_name, topic_type),
        **kwargs
    )

# clean up local subscribers for which remote clients have lost interest
for topic_name in list(self.local_subs.keys()):
    if topic_name not in self.remote_subs or \
        len(self.remote_subs[topic_name]) == 0:
        rospy.loginfo("Unsubscribing from %s" % topic_name)
        self.local_subs[topic_name].unregister()
        del(self.local_subs[topic_name])
```

`sync_subs_loop` 每隔 **1 秒**呼叫一次 `sync_subs()`，因此除了 websocket 觸發的即時同步外，也有週期性的清理[^rosboard-py]。

### 5.4 非 ROS 的特殊主題

除了真正的 ROS 主題，ROSboard 還提供三個以底線開頭的特殊主題，同樣走訂閱機制，但由專屬的訂閱者類別產生資料[^rosboard-py]：

| 主題名稱 | 專屬訂閱者類別 | 內容 |
|---|---|---|
| `_dmesg` | `DMesgSubscriber` | 系統核心訊息 |
| `_system_stats` | `SystemStatsSubscriber` | 系統資源使用狀況 |
| `_top` | `ProcessesSubscriber` | 處理程序清單 |

### 5.5 ROS1 / ROS2 差異處理

- 載入階段依環境變數 `ROS_VERSION` 決定 import 哪個 `rospy`：ROS1 用原生 `rospy`，ROS2 用 `rosboard.rospy2`（底層 `rclpy`），偵測不到則直接結束[^rosboard-py]。
- ROS2 有個「先訂閱至少一個主題，後續動態訂閱才會生效」的 hack，因此程式在 ROS2 下會先對 `/rosout` 建立一個 dummy 訂閱[^rosboard-py]。
- ROS2 建立訂閱者時會帶入 QoS：`get_topic_qos()` 讀取該主題發布者的 QoS profile 以盡量避免不相容；若該主題沒有發布者，則回退為 sensor data 風格的 QoS（`depth=10`、`BEST_EFFORT`、`VOLATILE`）[^rosboard-py]。
- ROS2 回傳的主題型別是 list，程式取第一個元素當作型別字串[^rosboard-py]。

---

## 6. 訊息推送與節流（Throttling）

### 6.1 從 ROS 訊息到廣播

當 ROS 訊息抵達時，`on_ros_msg` 會先做一次主題層級的節流檢查，再透過 `ros2dict` 轉成 dict，補上中介資料，然後排入 Tornado event loop 廣播[^rosboard-py]：

```python
def on_ros_msg(self, msg, topic_info):
    topic_name, topic_type = topic_info
    t = time.time()
    if t - self.last_data_times_by_topic.get(topic_name, 0) < self.update_intervals_by_topic[topic_name] - 1e-4:
        return
    # ...
    ros_msg_dict = ros2dict(msg)
    ros_msg_dict["_topic_name"] = topic_name
    ros_msg_dict["_topic_type"] = topic_type
    ros_msg_dict["_time"] = time.time() * 1000
    self.last_data_times_by_topic[topic_name] = t
    self.event_loop.add_callback(
        ROSBoardSocketHandler.broadcast,
        [ROSBoardSocketHandler.MSG_MSG, ros_msg_dict]
    )
```

### 6.2 廣播時的逐 socket 節流與延遲序列化

`broadcast()` 是 classmethod，會依訊息型別處理。對於 `MSG_TOPICS`，它對所有連線廣播；對於 `MSG_MSG`，則逐一檢查每個 socket 是否訂閱了該主題，並以該 socket 自己的 `update_intervals_by_topic` 做節流[^handlers]：

```python
elif message[0] == ROSBoardSocketHandler.MSG_MSG:
    topic_name = message[1]["_topic_name"]
    json_msg = None
    for socket in cls.sockets:
        if topic_name not in socket.node.remote_subs:
            continue
        if socket.id not in socket.node.remote_subs[topic_name]:
            continue
        t = time.time()
        if t - socket.last_data_times_by_topic.get(topic_name, 0.0) < \
                socket.update_intervals_by_topic.get(topic_name) - 2e-4:
            continue
        if socket.ws_connection and not socket.ws_connection.is_closing():
            if json_msg is None:
                json_msg = json.dumps(message, separators=(',', ':'))
            socket.write_message(json_msg)
        socket.last_data_times_by_topic[topic_name] = t
```

兩個關鍵設計：

1. **逐 socket 節流**：每個 websocket 可以要求不同的 `maxUpdateRate`，後端會為各 socket 獨立丟棄過快的訊框。
2. **延遲序列化（lazy serialization）**：`json_msg` 只在確定至少有一個 socket 需要、且尚未序列化時才產生，因此同一筆訊息只需序列化一次即可發給多個 socket。

---

## 7. 各類資料的送出時機

ROSboard 的資料流本質上是**事件驅動**的：訂閱一旦成立，該主題每筆（受節流後）訊息都會被推送。**沒有**「重播緩衝區」或「最新值快取」會補發給新加入的訂閱者。不同型別的訊息有各自的送出節奏：

| 訊息型別 | 頻率／時機 | 對象 |
|---|---|---|
| `MSG_SYSTEM` (`"y"`) | 連線建立時一次 | 該連線 |
| `MSG_TOPICS` (`"t"`) | 約每 1 秒（由 `sync_subs_loop` 帶動） | 所有連線 |
| `MSG_MSG` (`"m"`) | 訂閱後，隨 ROS 訊息抵達並受節流 | 訂閱該主題的連線 |
| `MSG_PING` (`"p"`) | 每 5 秒（由 `pingpong_loop` 帶動） | 所有連線 |

`sync_subs()` 每次執行都會把完整主題清單廣播出去[^rosboard-py]：

```python
self.all_topics = {}
for topic_tuple in rospy.get_published_topics():
    topic_name = topic_tuple[0]
    topic_type = topic_tuple[1]
    if type(topic_type) is list:
        topic_type = topic_type[0] # ROS2
    self.all_topics[topic_name] = topic_type

self.event_loop.add_callback(
    ROSBoardSocketHandler.broadcast,
    [ROSBoardSocketHandler.MSG_TOPICS, self.all_topics ]
)
```

前端收到主題清單後，會先比較字串化結果，只有在清單真正改變時才重建左側的主題樹，以避免無謂的重新渲染[^readme]。

---

## 8. 大型資料的失真壓縮與二進位編碼

由於 WebSocket 上只傳 JSON 文字，二進位資料（點陣圖像素、點雲座標、雷射測距值）都必須先轉成可放進 JSON 的形式。ROSboard 的作法是：**對大型且容許失真的資料先做有損壓縮**，再把結果以 base64 字串夾帶在 JSON 中，並以 `__comp` 欄位標記哪些原始欄位已被取代[^compression]。

| ROS 訊息型別 | 產生的欄位 | 壓縮方式與常數 |
|---|---|---|
| `CompressedImage` | `_data_jpeg`、`_data_shape`、`__comp: ["data"]` | 若 `len(data) < 250000` 且格式含 `jpeg` 則直接沿用；否則以 **quality 50** 重新編碼[^compression] |
| `Image` | `_data_jpeg`、`_data_shape`、`__comp: ["data"]` | JPEG **quality 50**；任一邊超過 **800** 像素時以降採樣縮小[^compression] |
| `OccupancyGrid` | `_data_jpeg`、`__comp: ["data"]` | 渲染成 RGB 後以 JPEG **quality 50** 編碼[^compression] |
| `PointCloud2` | `_data_uint16`（`type: "xyz"`、`bounds`、`points`）、`__comp: ["data"]` | 每個軸以 uint16 量化（係數 **65535**），最多 **65536** 點（超過則隨機次採樣）[^compression] |
| `LaserScan` | `_ranges_uint16`（`type: "r"`）、`_intensities_uint16`（`type: "i"`）、`__comp: ["ranges", "intensities"]` | 量測值以 uint16 量化（**65534** 為有效上限，**65535** 代表 nan/inf/-inf 的無效值）[^compression] |

前端在收到資料時會檢查 `__comp` 欄位來決定要用哪個解碼路徑；例如影像檢視器會把 `_data_jpeg` 直接塞回 `img` 的 `src`（`data:image/jpeg;base64,` 前綴）[^readme]。

---

## 9. 心跳與延遲量測

`pingpong_loop` 每 **5 秒**對所有連線送出 ping[^rosboard-py]：

```python
def pingpong_loop(self):
    """
    Loop to send pings to all active sockets every 5 seconds.
    """
    while True:
        time.sleep(5)
        # ...
        self.event_loop.add_callback(ROSBoardSocketHandler.send_pings)
```

前端收到 ping 後會回傳 pong，附上序號與時間戳[^transport]。後端收到 pong 後計算往返延遲，延遲超過 1000 ms 會發出警告，超過 **10000 ms** 則直接關閉該連線[^handlers]：

```python
received_pong_time = time.time() * 1000
self.latency = (received_pong_time - self.last_ping_times[argv[1].get(ROSBoardSocketHandler.PONG_SEQ, 0) % 1024]) / 2
if self.latency > 1000.0:
    self.node.logwarn("socket %s has high latency of %.2f ms" % (str(self.id), self.latency))

if self.latency > 10000.0:
    self.node.logerr("socket %s has excessive latency of %.2f ms; closing connection" % (str(self.id), self.latency))
    self.close()
```

---

## 10. 安全性：沒有認證、沒有 REST API

ROSboard **沒有任何認證機制**，也**沒有提供 REST / HTTP 資料 API**。唯一的 HTTP 端點就是提供靜態網頁資源；所有動態資料一律走單一 WebSocket `/rosboard/v1`。作者在 README 中表示這是刻意的設計，他不想讓瀏覽器擁有 ROS 系統的超級使用者權限，且希望未來再加入基本的帳號密碼授權[^readme]。這也意味著**部署 ROSboard 等同把 ROS 主題的讀取能力暴露給任何能連上該連線埠的人**，在非受信任網路上使用時需自行加上網路層的保護。

---

## 11. 協定總結

| 面向 | 內容 |
|---|---|
| 傳輸層 | Tornado 實作的 WebSocket，啟用 permessage-deflate 壓縮[^handlers] |
| HTTP 用途 | 僅提供靜態網頁檔案，停用快取[^rosboard-py] |
| WebSocket 路徑 | `/rosboard/v1`[^rosboard-py][^transport] |
| 預設連線埠 | 8888（可用 ROS 參數 `~port` 覆寫）[^readme][^rosboard-py] |
| 連線協定選擇 | 依頁面 http/https 自動選 `ws:` 或 `wss:`[^transport] |
| 線路格式 | 緊湊 JSON 陣列 `["<型別代碼>", <酬載>]`，使用 `separators=(',', ':')`[^handlers] |
| 訊息型別 | `"p"` ping、`"q"` pong、`"s"` 訂閱、`"u"` 取消訂閱、`"m"` ROS 訊息、`"t"` 主題清單、`"y"` 系統資訊[^handlers][^transport] |
| 序列化 | `ros2dict()` 遞迴把 ROS 訊息轉成純 dict；大型資料先做失真壓縮[^compression] |
| 二進位資料 | base64 夾帶於 JSON（影像為 JPEG、點雲與雷測為 uint16 緩衝）[^compression] |
| 初始資料 | 無重播緩衝；連線時收到 `MSG_SYSTEM`，其後週期性收到 `MSG_TOPICS`，訂閱後才有串流[^rosboard-py][^handlers] |
| 節流 | 每 socket、每主題的 `maxUpdateRate`；序列化前與送出前各做一次檢查[^rosboard-py][^handlers] |
| 訂閱生命週期 | 動態建立／銷毀真實 ROS 訂閱者，`sync_subs()` 即時觸發、`sync_subs_loop` 每秒清理[^rosboard-py] |
| 心跳 | 每 5 秒 ping；延遲 > 10 秒關閉連線[^rosboard-py][^handlers] |
| 認證 | 無；無 REST API[^readme] |

---

## 12. 對來源的批判性反思

- **來源權威性**：本報告所有技術細節取自專案的原始程式碼（`rosboard.py`、`handlers.py`、`compression.py`、`WebSocketV1Transport.js`）與作者撰寫的 README，屬於第一手來源，可信度高。GitHub 上的 star 數（約 1.2k）、授權（BSD 3-Clause）與最後提交時間等後設資料則來自 GitHub 頁面與其 API[^repo]。
- **時效性**：程式碼取自 `main` 分支；本報告的檢視時間點為 2026-12-05。該專案在 2026 年仍有提交（例如針對 NumPy 2.0 造成 PointCloud2 崩潰的修正），顯示仍在維護[^repo]。協定常數（單字元型別代碼）自早期版本以來大致穩定，但仍應以實際檢視的版本為準。
- **可能的偏誤**：README 的 FAQ 由專案作者主觀陳述「為何不用 rosbridge」，屬於作者立場的說明，並非中立比較；本報告忠實轉述其理由，但讀者宜理解這是單方觀點。
- **未能確認之處**：本報告未涵蓋所有檢視器（viewer）的實作細節，也未逐一驗證每個前端檢視器對 `__comp` 的處理；若需要特定訊息型別的完整解碼流程，仍須直接閱讀對應的 `.js` 檢視器檔案。
- **與主題無關的附註**：檢視前端傳輸程式碼時，觀察到 `WebSocketV1Transport` 的建構子參數名為 `onRosMsg`，但函式體內使用的是 `this.onMsg`；這在特定載入情境下可能導致 `onMsg` 未被正確綁定。此點與通訊協定本身無關，僅為順帶觀察，未經實際執行驗證。

---

## 參考文獻

[^readme]: Venkatraman, D. (2021). ROSboard (Version main) [Computer software]. GitHub. Retrieved 2026-12-05, from https://github.com/dheera/rosboard

[^rosboard-py]: Venkatraman, D. (n.d.). rosboard.py [Source code]. In ROSboard. Retrieved 2026-12-05, from https://github.com/dheera/rosboard/blob/main/rosboard/rosboard.py

[^handlers]: Venkatraman, D. (n.d.). handlers.py [Source code]. In ROSboard. Retrieved 2026-12-05, from https://github.com/dheera/rosboard/blob/main/rosboard/handlers.py

[^compression]: Venkatraman, D. (n.d.). compression.py [Source code]. In ROSboard. Retrieved 2026-12-05, from https://github.com/dheera/rosboard/blob/main/rosboard/compression.py

[^transport]: Venkatraman, D. (n.d.). WebSocketV1Transport.js [Source code]. In ROSboard. Retrieved 2026-12-05, from https://github.com/dheera/rosboard/blob/main/rosboard/html/js/transports/WebSocketV1Transport.js

[^repo]: Venkatraman, D. (2021). ROSboard repository metadata [Data set]. GitHub. Retrieved 2026-12-05, from https://api.github.com/repos/dheera/rosboard
