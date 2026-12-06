# rosapi 是什麼？

## 摘要

`rosapi` 是 ROS（Robot Operating System，機器人作業系統）生態系中的一個套件，全名可理解為「ROS API」。它隸屬於 `rosbridge_suite` 這個由 Robot Web Tools 組織維護的開源專案，主要提供一組 ROS 服務（services），讓外部或遠端用戶端（例如網頁應用、Python 腳本）能夠查詢執行中 ROS 系統的「後設資訊」（meta-information），包括有哪些 topic、service、node、action、parameter，以及各種訊息型別的定義[^rosapi-readme][^rosindex]。

簡單說：`rosapi` 把平常在終端機用 `rostopic list`、`rosservice list`、`rosnode list`、`rosparam list` 等指令才能看到的系統盤點資訊，包裝成可透過 `rosbridge` 呼叫的服務，讓網頁或遠端程式也能「探索」整個 ROS 圖（ROS graph）[^deepwiki]。

## 所屬專案：rosbridge_suite

`rosapi` 是 `rosbridge_suite` 的一個子套件。該專案位於 GitHub 的 `RobotWebTools/rosbridge_suite` 儲存庫，採用 BSD-3-Clause 授權，截至撰寫時約有 1.3k 顆星[^github]。`rosbridge_suite` 由數個協同運作的套件組成：

| 套件 | 角色 |
|---|---|
| `rosbridge_library` | 核心 Python API，將 JSON 指令轉譯為 ROS 操作（發佈、訂閱、呼叫服務） |
| `rosbridge_server` | 對外提供 WebSocket 與 TCP 伺服器實作 |
| `rosapi` | 提供查詢 ROS 系統後設資訊與管理參數的服務 |
| `rosapi_msgs` | `rosapi` 所使用的訊息與服務定義 |

[^github][^rosapi-readme][^deepwiki]

其中 `rosapi` 提供的節點執行檔名為 `rosapi_node`，節點名稱預設為 `rosapi`（命名空間為 `~/`）[^rosapi-readme][^rosindex]。

## 提供哪些服務

`rosapi_node` 會公告（advertise）一大組服務，依功能可分為以下幾類[^rosapi-readme][^rosindex]：

### Topic 探索

| 服務 | 說明 |
|---|---|
| `~/topics` | 列出所有被發佈的 topic |
| `~/topics_for_type` | 列出發佈指定型別的 topic |
| `~/topics_and_raw_types` | 列出所有 topic 及其原始型別字串 |
| `~/topic_type` | 給定 topic 名稱，回傳其型別 |
| `~/publishers` | 給定 topic，回傳發佈它的節點 |
| `~/subscribers` | 給定 topic，回傳訂閱它的節點 |

### Service 探索

| 服務 | 說明 |
|---|---|
| `~/services` | 列出所有被公告的 service |
| `~/services_for_type` | 列出指定型別的 service |
| `~/service_type` | 給定 service 名稱，回傳其型別 |
| `~/service_providers` | 給定 service，回傳提供它的節點 |
| `~/service_node` | 給定 service，回傳提供它的節點名稱 |

### Node 探索

| 服務 | 說明 |
|---|---|
| `~/nodes` | 列出所有已註冊的節點 |
| `~/node_details` | 回傳節點的訂閱、發佈與服務資訊 |

### Action 探索

| 服務 | 說明 |
|---|---|
| `~/action_servers` | 依標準 action topic 列出 action 伺服器 |
| `~/action_type` | 給定 action 名稱，回傳其型別 |

### 型別／介面內省（Introspection）

| 服務 | 說明 |
|---|---|
| `~/interfaces` | 列出系統中所有介面 |
| `~/message_details` | 給定訊息型別，回傳其 TypeDef |
| `~/service_request_details` | 回傳服務請求訊息的 TypeDef |
| `~/service_response_details` | 回傳服務回應訊息的 TypeDef |
| `~/action_goal_details` | 回傳 action goal 訊息的 TypeDef |
| `~/action_result_details` | 回傳 action result 訊息的 TypeDef |
| `~/action_feedback_details` | 回傳 action feedback 訊息的 TypeDef |

### 參數管理

| 服務 | 說明 |
|---|---|
| `~/get_param` | 取得指定節點的參數值 |
| `~/set_param` | 設定指定節點的參數值 |
| `~/has_param` | 檢查指定節點是否存在某參數 |
| `~/delete_param` | 刪除指定節點的參數 |
| `~/get_param_names` | 列出所有參數名稱 |

### 系統資訊

| 服務 | 說明 |
|---|---|
| `~/get_time` | 取得目前 ROS 時間 |
| `~/get_ros_version` | 取得 ROS 版本與發行版名稱 |

[^rosapi-readme][^rosindex]

## 節點參數（Glob 過濾）

`rosapi` 支援以 glob 樣式過濾回傳的資訊，這在只想對外暴露系統一部分時特別有用[^rosapi-readme][^rosindex]：

| 參數 | 型別 | 預設值 | 說明 |
|---|---|---|---|
| `topics_glob` | string | `""` | 同時套用於發佈與訂閱 topic 的舊式 glob |
| `topics_pub_glob` | string | `""` | 過濾要回傳的發佈 topic |
| `topics_sub_glob` | string | `""` | 過濾要回傳的訂閱 topic |
| `services_glob` | string | `""` | 過濾要回傳的 service |
| `params_glob` | string | `""` | 過濾要回傳的參數 |
| `params_timeout` | float | `5.0` | 參數相關服務的逾時秒數 |

- 空字串（`""`）代表停用過濾、回傳全部。
- 空列表（`"[]"`）代表過濾掉全部。
- 可提供樣式列表，例如 `"'[/cmd_vel, /initialpose]'"` 只回傳符合的資源。

[^rosapi-readme][^rosindex]

## 如何被使用

```mermaid
flowchart LR
    Client["外部用戶端<br/>(roslibjs / roslibpy / 網頁)"]
    Bridge["rosbridge_server<br/>(WebSocket)"]
    RLibrary["rosbridge_library"]
    ROSAPI["rosapi_node"]
    Graph["ROS 圖<br/>(topics / services / nodes / params)"]

    Client -->|JSON 指令| Bridge
    Bridge --> RLibrary
    RLibrary -->|呼叫服務| ROSAPI
    ROSAPI -->|rclpy / rospy 查詢| Graph
    Graph -->|結果| ROSAPI
    ROSAPI --> RLibrary
    RLibrary --> Bridge
    Bridge -->|JSON 回應| Client
```

典型的 `rosapi` 使用情境有三種[^rosapi-readme][^deepwiki]：

1. **隨 `rosbridge_suite` 一起啟動**：通常會將 `rosapi` 與 `rosbridge_server` 一同啟動，讓網頁或遠端用戶端能完整存取 ROS 圖。例如在 ROS 2 中執行 `ros2 launch rosbridge_server rosbridge_websocket_launch.xml` 會自動帶起 WebSocket 伺服器與 `rosapi` 節點。
2. **由用戶端透過 `rosbridge` 呼叫**：以 `roslibjs`（JavaScript）、`roslibpy`（Python）等用戶端程式，在實際互動前先呼叫 `rosapi` 服務進行探索。例如網頁儀表板可先呼叫 `~/topics` 列出所有 topic，再呼叫 `~/topic_type` 查出型別，接著呼叫 `~/message_details` 取得欄位定義，最後才訂閱並開始接收資料。
3. **程式化內省**：除了網頁介面，任何能存取 ROS 服務的節點或外部程式，都能呼叫這些服務來盤點系統。

### 啟動設定範例

以下為 ROS 2 中暴露全部資訊（不啟用過濾）的範例[^rosapi-readme]：

```xml
<launch>
    <node name="rosapi" pkg="rosapi" exec="rosapi_node">
      <param name="topics_pub_glob" value="'[*]'" />
      <param name="topics_sub_glob" value="'[*]'" />
      <param name="services_glob" value="'[*]'" />
      <param name="params_glob" value="'[*]'" />
    </node>
</launch>
```

只暴露特定 topic 與 service 的範例[^rosapi-readme]：

```xml
<launch>
    <node name="rosapi" pkg="rosapi" exec="rosapi_node">
      <param name="topics_pub_glob" value="'[/cmd_vel, /initialpose]'" />
      <param name="topics_sub_glob" value="'[/rosout, /camera/rgb/*]'" />
    </node>
</launch>
```

## ROS 1 與 ROS 2 的差異

`rosapi` 同時存在於 ROS 1 與 ROS 2，但實作方式不同[^rosindex]：

| 面向 | ROS 1（Melodic、Noetic） | ROS 2（Humble、Jazzy、Kilted、Rolling 等） |
|---|---|---|
| 版本 | 0.11.18 | 各發行版不同：Humble 為 2.0.8、Jazzy 為 2.7.1、Kilted 為 3.3.1、Rolling 為 4.2.1 |
| 建置系統 | CATKIN | AMENT_CMAKE |
| VCS 分支 | `ros1` | 各發行版分支（如 `humble`、`jazzy`、`kilted`、`ros2`） |
| 相依套件 | `rospy`、`rosnode`、`rosgraph` 等 | `rclpy`、`ros2node`、`ros2topic`、`ros2service`、`ros2param`、`ros2interface` 等 |
| 維護者 | Russell Toris、Jihoon Lee | Błażej Sowa |

`rosapi` 原始作者為 Jonathan Mace，採用 BSD 授權[^rosindex]。ROS 2 的移植自 2.0.0 版（2024-10-08）起大幅重整，後續版本陸續加入 action 型別與細節服務、async 參數模組、以及把發佈與訂閱 topic 的 glob 拆分成獨立的 `topics_pub_glob` 與 `topics_sub_glob`[^rosindex]。

## 來源批判性反思

- **來源權威性**：本報告主要事實來自 `rosbridge_suite` 官方 GitHub 儲存庫（由 Robot Web Tools 維護）、ROS 官方套件索引 `index.ros.org` 與 ROS Wiki，皆屬第一手或官方來源，可信度高。
- **時效性**：ROS 2 分支的版本迭代相當頻繁（Humble 2.0.8、Jazzy 2.7.1、Kilted 3.3.1、Rolling 4.2.1），服務清單可能隨版本增加或調整；使用時應以對應發行版的文件為準。
- **潛在偏誤**：星等數字（約 1.3k）為動態值，會隨時間變動，僅供量級參考。第三方彙整站（如 DeepWiki）內容與官方 README 高度一致，可作為交叉驗證，但仍以官方文件為最終依據。

## 參考文獻

[^rosapi-readme]: Robot Web Tools. (n.d.). *rosapi README*. Retrieved 2025-12-05, from https://github.com/RobotWebTools/rosbridge_suite/blob/ros2/rosapi/README.md

[^rosindex]: ROS Index. (n.d.). *rosapi*. Retrieved 2025-12-05, from https://index.ros.org/p/rosapi/

[^github]: Robot Web Tools. (n.d.). *rosbridge_suite*. Retrieved 2025-12-05, from https://github.com/RobotWebTools/rosbridge_suite

[^deepwiki]: DeepWiki. (n.d.). *rosapi package*. Retrieved 2025-12-05, from https://deepwiki.com/RobotWebTools/rosbridge_suite/6-rosapi-package
