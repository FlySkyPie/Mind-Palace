# Vizanti 前端與後端通訊協定分析

## 摘要

Vizanti 是一個用於控制戶外 ROS 機器人的任務規劃與視覺化工具，以瀏覽器為前端、機器人上的 ROS 節點為後端。其前端（瀏覽器）與後端之間的核心即時通訊協定是 **rosbridge v2 協定，透過 WebSocket 承載，預設使用 5001 埠**，並在瀏覽器端以 `roslibjs` 函式庫實作。此外，網頁應用程式本身（靜態檔案與啟動參數）則透過另一條 **HTTP 通道（Flask + Waitress，預設 5000 埠）** 提供[^repo][^ros1readme]。ROS2 分支額外推薦一個 C++ 的 drop-in 替代伺服器 RWS（ROS WebSocket Server），但其協定本質仍與 rosbridge 相容[^ros2readme][^rws]。

## 研究對象背景

Vizanti 由 GitHub 使用者 MoffKalast 開發，專案描述為「A mission planner and visualizer for controlling outdoor ROS robots」（用於控制戶外 ROS 機器人的任務規劃器與視覺化工具）[^repo]。截至本研究擷取時，該專案約有 **276 顆星**，主要語言為 JavaScript，其次為 HTML、CSS、Python、CMake 與 Dockerfile[^repo]。專案同時維護 ROS1 與 ROS2 兩個分支[^ros1readme][^ros2readme]。

## 核心結論

| 通道 | 用途 | 協定 | 預設埠 |
|---|---|---|---|
| HTTP（Flask + Waitress） | 提供靜態網頁檔案與啟動參數（`/ros_launch_params`） | HTTP/1.1 | 5000 |
| WebSocket（rosbridge） | 所有 ROS 主題訂閱、發布、服務呼叫與 introspect | rosbridge v2 over WebSocket | 5001 |
| WebRTC（選用） | 影像元件以 H.264 串流相機主題 | WebRTC / UDP（隨機埠） | 隨機 |

前端與後端之間**並非**使用 socket.io、HTTP 輪詢或 ROS2 原生 DDS 直接通訊；即時 ROS 資料一律經由 rosbridge WebSocket 通道[^ros1readme][^rosbridgejs][^ros2readme]。

## 架構總覽

```mermaid
flowchart LR
    subgraph Browser["瀏覽器前端"]
        UI["Vizanti Web UI<br/>(JavaScript ES Modules)"]
        RL["roslibjs<br/>(ROSLIB.Ros)"]
        UI --> RL
    end

    subgraph Robot["機器人端"]
        FLASK["Flask + Waitress<br/>HTTP :5000"]
        RB["rosbridge_websocket<br/>WebSocket :5001"]
        ROSAPI["rosapi_node"]
        NODES["rospy 節點<br/>(topic_handler / service_handler / image_streamer)"]
        MASTER["ROS Master"]
    end

    RL -- "HTTP GET<br/>靜態檔與參數" --> FLASK
    RL -- "rosbridge v2<br/>WebSocket ws://" --> RB
    RB --> ROSAPI
    RB --> MASTER
    NODES --> MASTER
    FLASK -.->|"rospy 讀取參數"| MASTER
```

## 通道一：HTTP（Flask + Waitress，5000 埠）

網頁應用程式的靜態檔案與設定由一個 Flask 應用程式提供，並以 Waitress 作為正式 WSGI 伺服器[^serverpy][^ros1readme]。ROS1 分支的 README 明確指出：「The web app can be accessed at `http://<host_ip>:5000`」（網頁應用程式可於 `http://<host_ip>:5000` 存取）[^ros1readme]。

伺服器啟動參數以 ROS 參數讀取，預設值如下[^serverpy]：

```python
param_host = rospy.get_param('~host', '0.0.0.0')
param_port = rospy.get_param('~port', 5000)
param_port_rosbridge = rospy.get_param('~port_rosbridge', 5001)
```

其中 `/ros_launch_params` 路由會把 rosbridge 的埠號以 JavaScript 模組形式提供給前端[^serverpy]：

```python
@app.route(param_base_url + '/ros_launch_params')
def list_ros_launch_params():
	params = {
		"port": param_port,
		"port_rosbridge": param_port_rosbridge
	}
	js_module = f"const params = {json.dumps(params)};\n\nexport default params;"
	...
```

Flask 伺服器本身以背景執行緒搭配 Waitress 啟動，主執行緒則以 `rospy.spin()` 維持 ROS 節點運作[^serverpy]：

```python
server = ServerThread(app, param_host, param_port)
server.start()
rospy.on_shutdown(server.shutdown)
rospy.spin()
```

值得強調的是，**Flask 並不負責 WebSocket 的 ROS 通訊**，它僅是靜態檔案與設定的 HTTP 伺服器；真正的 ROS 資料交換走的是下一節的 rosbridge 通道[^serverpy][^rosbridgejs]。

## 通道二：rosbridge WebSocket（5001 埠）

這是前端與後端之間**最主要的即時通訊協定**。啟動檔會啟動 `rosbridge_server` 套件中的 `rosbridge_websocket` 節點，並額外啟動 `rosapi_node` 以提供 ROS 中繼資訊查詢服務[^launch][^ros1readme]：

```xml
<arg name="port_rosbridge" default="5001" />

<node name="vizanti_rosbridge" pkg="rosbridge_server" type="rosbridge_websocket" output="screen">
    <param name="port" value="$(arg port_rosbridge)"/>
    <param name="address" value=""/>
    <param name="websocket_ping_interval" value="4" />
    <param name="websocket_ping_timeout" value="15" />
</node>

<node name="vizanti_rosapi" pkg="rosapi" type="rosapi_node" />
```

README 亦指出：「By default the rosbridge instance also occupies port 5001」（rosbridge 實例預設也佔用 5001 埠）[^ros1readme]。啟動檔同時設定 WebSocket 的 ping 間隔為 4 秒、ping 逾時為 15 秒，用以維持連線穩定[^launch]。

### 前端實作（roslibjs）

前端在 `public/js/modules/rosbridge.js` 中匯入 `roslib.min.js`（即 roslibjs 函式庫），並以 `ROSLIB.Ros` 建立連線[^rosbridgejs]：

```javascript
import '../lib/roslib.min.js';
...
this.ros = new ROSLIB.Ros({
    url: 'ws://' + this.url + ':' + this.port
});
```

其中 `this.url` 取自瀏覽器目前頁面的主機名稱、`this.port` 取自伺服器提供的 `params.port_rosbridge`[^rosbridgejs]：

```javascript
export var rosbridge = new Rosbridge(window.location.hostname);
```

因此最終連線位址為 `ws://<window.location.hostname>:<port_rosbridge>`，預設即 `ws://<host>:5001`。值得注意的是此處使用**未加密的 `ws://`**，而非 `wss://`[^rosbridgejs]。連線中斷後會於 1 秒後自動重連；當瀏覽器分頁切換至背景時（`visibilitychange` 事件）則會主動暫停連線，以避免重連風暴[^rosbridgejs]。

前端亦透過六個 `ROSLIB.Service` 用戶端呼叫 `/rosapi/*` 服務，以查詢主題、節點、發布者、訂閱者與服務清單等中繼資訊[^rosbridgejs]：

```javascript
this.topics_client = new ROSLIB.Service({
    ros : this.ros,
    name : '/rosapi/topics',
    serviceType : 'rosapi/Topics',
});
```

### rosbridge 協定本身

rosbridge 是由 RobotWebTools 維護的協定，其描述為「Server Implementations of the rosbridge v2 Protocol」，提供對 ROS 的 JSON 介面，允許任何用戶端以 JSON 發布或訂閱 ROS 主題、呼叫 ROS 服務，並支援 WebSocket 與 TCP 等多種傳輸層[^rosbridge]。預設編碼為 JSON 文字，另支援 CBOR、CBOR-RAW、PNG 與 Base64 等編碼[^rosbridge]。Vizanti 的 TF 模組即採用 CBOR 壓縮訂閱合併後的 TF 主題[^tfjs]。

### 後端對 ROS 的通訊方式

後端由多個以 `rospy` 撰寫的 Python 節點組成，直接與 ROS Master 通訊，而非經由 rosbridge 用戶端函式庫[^packagexml]：

- `server.py`：Flask + Waitress，僅以 `rospy.get_param` 讀取參數[^serverpy]。
- `topic_handler.py`：訂閱 `/tf` 並重新發布合併後的 `/vizanti/tf_consolidated`，屬效能最佳化[^repo]。
- `service_handler.py`：對外提供 `vizanti/*` 自訂服務（如載入/儲存地圖、錄製 bag、啟動/終止節點）[^repo]。
- `image_streamer.py`：訂閱影像主題，支援 MJPEG 與選用的 WebRTC（H.264）串流[^repo][^ros1readme]。

套件依賴關係亦印證此架構，`package.xml` 列出 `rospy`、`python3-flask`、`python3-waitress` 與 `rosbridge_suite`[^packagexml]：

```xml
<depend>rospy</depend>
<exec_depend>python3-flask</exec_depend>
<exec_depend>python3-waitress</exec_depend>
<exec_depend>rosbridge_suite</exec_depend>
```

## ROS2 分支的差異

ROS2 分支支援 ROS 2 Humble（22.04）、Jazzy（24.04）與 Lyrical（26.04）[^ros2readme]。其前端與後端之間的通訊協定**仍是 rosbridge WebSocket，預設同樣為 5001 埠**，並未改用 Foxglove WebSocket 或在前後端之間直接使用 ROS2 原生 DDS；DDS 僅用於後端與 ROS2 節點之間的內部通訊[^ros2readme]。

差異在於 ROS2 分支額外推薦一個以 C++ 撰寫的 drop-in 替代伺服器 **RWS（ROS WebSocket Server）**，作者為 v-kiniv，描述為「WebSocket gateway for ROS2 topics and services」[^rws]。Vizanti 的 ROS2 README 指出，由於 rosbridge 為 Tornado Python 套件且 rclpy 過於耗費 CPU，改用這個 C++ 替代伺服器可望帶來約 5 倍的開銷降低[^ros2readme]。RWS 部分相容於 rosbridge v2 協定，支援 advertise、publish、subscribe 與 `call_service` 等操作，並支援 CBOR-RAW、CBOR、BSON 與 MessagePack 壓縮[^rws]。截至本研究擷取時，RWS 約有 27 顆星[^rws]。

## 來源批判性反思

- **主要來源為專案自身程式碼**：本報告的關鍵結論（埠號、協定、函式庫）皆直接取自 Vizanti 的 README、啟動檔與原始碼，屬一手證據，可信度高；然其仍可能隨分支與版本演進而變動，讀者應以實際程式碼為準[^ros1readme][^launch][^rosbridgejs]。
- **分支差異需留意**：ROS1 與 ROS2 分支雖共用 rosbridge 協定，但後端實作（rosbridge 對 RWS）不同，引用時須指明分支[^ros1readme][^ros2readme]。
- **星數與相依套件為動態數據**：Vizanti（約 276 星）與 RWS（約 27 星）的星數，以及 rosbridge_suite（約 1.3k 星）的數字皆為擷取當下的快照，會隨時間變動[^repo][^rws][^rosbridge]。
- **RWS 屬相對小眾專案**：其星數偏低，代表性有限，但在 ROS2 效能受限的嵌入式機器人場景下具針對性價值；此處因其為 Vizanti 官方推薦的替代後端而納入[^ros2readme][^rws]。

## 參考文獻

[^repo]: MoffKalast. (n.d.). *vizanti* [Computer software]. Retrieved 2026-12-05, from https://github.com/MoffKalast/vizanti

[^ros1readme]: MoffKalast. (n.d.). *ReadMe.md* (ros1 branch) [Computer software]. Retrieved 2026-12-05, from https://raw.githubusercontent.com/MoffKalast/vizanti/ros1/ReadMe.md

[^ros2readme]: MoffKalast. (n.d.). *ReadMe.md* (ros2 branch) [Computer software]. Retrieved 2026-12-05, from https://raw.githubusercontent.com/MoffKalast/vizanti/ros2/ReadMe.md

[^launch]: MoffKalast. (n.d.). *launch/server.launch* (ros1 branch) [Computer software]. Retrieved 2026-12-05, from https://raw.githubusercontent.com/MoffKalast/vizanti/ros1/launch/server.launch

[^serverpy]: MoffKalast. (n.d.). *scripts/server.py* (ros1 branch) [Computer software]. Retrieved 2026-12-05, from https://raw.githubusercontent.com/MoffKalast/vizanti/ros1/scripts/server.py

[^rosbridgejs]: MoffKalast. (n.d.). *public/js/modules/rosbridge.js* (ros1 branch) [Computer software]. Retrieved 2026-12-05, from https://raw.githubusercontent.com/MoffKalast/vizanti/ros1/public/js/modules/rosbridge.js

[^tfjs]: MoffKalast. (n.d.). *public/js/modules/tf.js* (ros1 branch) [Computer software]. Retrieved 2026-12-05, from https://raw.githubusercontent.com/MoffKalast/vizanti/ros1/public/js/modules/tf.js

[^packagexml]: MoffKalast. (n.d.). *package.xml* (ros1 branch) [Computer software]. Retrieved 2026-12-05, from https://raw.githubusercontent.com/MoffKalast/vizanti/ros1/package.xml

[^rosbridge]: RobotWebTools. (n.d.). *rosbridge_suite* [Computer software]. Retrieved 2026-12-05, from https://github.com/RobotWebTools/rosbridge_suite

[^rws]: v-kiniv. (n.d.). *rws* [Computer software]. Retrieved 2026-12-05, from https://github.com/v-kiniv/rws
