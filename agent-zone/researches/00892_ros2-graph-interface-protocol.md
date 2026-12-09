# ROS 2 圖、界面與協定：三個關鍵詞的釐清

## 摘要

本報告釐清 ROS 2 生態中三個常被混用的關鍵詞：**圖（graph）**、**界面（interface）**與**協定（protocol）**。三者分屬不同層次：**圖**是系統的執行期拓樸（有哪些節點、彼此如何連接）；**界面**是節點之間交換資料的**結構定義**（`.msg`／`.srv`／`.action`）；**協定**是外部用戶端與 ROS 2 系統對話時所用的**線上訊息規則**（例如 rosbridge protocol）。本報告以 ROS 2 Rolling 官方文件與 rosbridge_suite 的 `ros2` 分支規格為一手來源，並說明它們如何對應到「rosbridge 與 ROS 2 的溝通協定與資料介面」這一主題。

## 一、問題背景

在一份描述 rosbridge 如何與 ROS 2 互動的報告中，常會出現一張互動序列圖，其中一方被標示為 **「ROS 2 圖」**（例如 `participant G as ROS 2 圖`）。該處的「圖」並非圖片，而是 **ROS 2 的計算圖（graph）**；圖中亦會提到 **界面**與 **協定**。以下逐一釐清。

## 二、ROS 2 圖（Graph）

### 2.1 定義

**ROS 圖（ROS graph）** 指的是「一個 ROS 系統中**節點的網路**，以及它們彼此通訊所用的**連接**」[^howros]。官方文件亦定義：「ROS 圖描述系統中的節點，以及它們彼此的關係；它代表節點如何透過主題、服務與動作進行通訊，並可用 `rqt_graph` 等工具視覺化」[^howros]。

換言之，**圖 = 節點（頂點）+ 節點之間的連接（邊）**。它不是程式碼，也不是檔案，而是系統**執行期（runtime）**實際形成的通訊拓樸。

### 2.2 節點（Nodes）

**節點（node）** 是圖中的參與者：「節點是 ROS 圖中負責某項特定任務的參與者」[^nodes]。每個節點是獨立的計算單元，一個執行檔（C++ 或 Python 程式）可包含一個或多個節點[^nodes]。

節點可同時扮演下列任一或多種角色[^nodes]：

- **發佈者（publisher）**：把資料送到其他節點。
- **訂閱者（subscriber）**：從其他節點取得資料。
- **服務客戶端（service client）**：請另一個節點代為計算。
- **服務伺服器（service server）**：對其他節點提供功能。
- **動作客戶端（action client）**：請另一個節點執行長期計算。
- **動作伺服器（action server）**：對其他節點提供長期功能。

### 2.3 圖的組成要素

一個 ROS 圖由下列通訊實體構成[^howros][^iface]：

| 要素 | 角色 | 對應界面定義檔 |
|---|---|---|
| 節點（node） | 圖的參與者、計算單元 | 無（程式本體） |
| 主題（topic） | 連續資料串流的發佈／訂閱 | `.msg` |
| 服務（service） | 短時間的請求／回應 | `.srv` |
| 動作（action） | 長期任務，含回饋與取消 | `.action` |
| 參數（parameter） | 節點的執行期設定值 | 無（由節點宣告） |

### 2.4 節點如何互相發現：分散式探索

ROS 2 的圖是**自動探索**而成，不依賴中央主節點（ROS 1 的 master 已被移除）。節點啟動時會透過中介軟體（DDS）向同一 **ROS 網域（domain）** 的節點宣告自己的存在；此網域由環境變數 `ROS_DOMAIN_ID` 設定[^disc]。節點只會與 **QoS 設定相容**的對象建立連線[^disc]。

### 2.5 圖的視覺化

`rqt_graph` 是「用來視覺化 ROS 計算圖的 GUI 外掛」，可顯示哪些節點正在執行、它們發佈或訂閱哪些主題，以及彼此的連接關係[^rqtgraph]。需注意：圖上出現連線**不代表訊息一定能送達**，只表示 ROS 2 已探索到這些實體[^rqtgraph]。

```mermaid
graph LR
    A["節點 A<br/>(publisher)"] -->|publish| T["主題 /odom<br/>型別 nav_msgs/msg/Odometry"]
    T -->|subscribe| B["節點 B<br/>(subscriber)"]
    C["節點 C<br/>(service client)"] -->|request| S["服務 /rosapi/topics"]
    S -->|response| C
```

## 三、界面（Interface）

### 3.1 定義

**界面（interface）** 是「ROS 中定義節點如何交換資料的結構化描述」[^ifacespec]。節點之間的連接之所以能成立，是因為雙方對資料的**結構**有共同定義；這些定義就是界面[^iface]。

ROS 2 有三種界面型別，分別對應圖上的三種通訊模式[^iface][^ifacespec]：

| 界面 | 定義檔 | 模式 | 方向 | 提供結果 | 典型用途 | 可取消 |
|---|---|---|---|---|---|---|
| **主題（Topics）** | `.msg` | 發佈／訂閱 | 單向 | 否 | 連續資料串流 | 不支援 |
| **服務（Services）** | `.srv` | 請求／回應 | 雙向 | 是 | 快速查詢 | 不支援 |
| **動作（Actions）** | `.action` | 目標／回饋／結果 | 雙向含回饋 | 是 | 長期任務 | 支援 |

### 3.2 界面定義檔的結構

- **`.msg`**：由「欄位（fields）」與「常數（constants）」組成；每個欄位是「型別 名稱」[^ifacespec]。
- **`.srv`**：由**請求**與**回應**兩段訊息組成，以一行 `---` 分隔；「任何兩個以 `---` 串接的 `.msg` 檔都是一份合法的服務定義」[^ifacespec]。
- **`.action`**：由**目標（goal）**、**結果（result）**、**回饋（feedback）**三段訊息組成，同樣以 `---` 分隔[^ifacespec]。

```srv
# 服務定義範例
string str
---
string str
```

```action
# 動作定義範例（Fibonacci）
int32 order
---
int32[] sequence
---
int32[] sequence
```

### 3.3 型別與程式碼產生

界面定義使用簡化的**界面定義語言（IDL）** 撰寫，再轉為各目標語言（C++、Python 等）的原始碼，使不同語言的節點能互通[^ifacespec]。內建型別包含 `bool`、`byte`、`char`、`float32/64`、`int8`～`int64`、`uint8`～`uint64`、`string`、`wstring`；並支援靜態陣列 `T[N]`、無界動態陣列 `T[]`、有界動態陣列 `T[<=N]` 與有界字串 `string<=N`[^ifacespec]。

在線上（例如經由 rosbridge）型別以字串表示，例如完整寫法 `nav_msgs/msg/Odometry`，或簡寫 `nav_msgs/Odometry`。

## 四、協定（Protocol）

### 4.1 定義

**協定（protocol）** 在此指外部用戶端與 ROS 2 系統之間的**線上訊息規則**。以 rosbridge 為例，其規格定義「建構於結構化訊息物件（如 JSON 或 CBOR）之上、以 `op` 欄位識別操作」的規則[^protocol]。

### 4.2 傳輸無關

rosbridge protocol 是**傳輸無關（transport-agnostic）** 的：「此協定與傳輸無關，可承載於 WebSocket、TCP 或其他合適的傳輸之上」[^protocol]。預設實作使用 WebSocket，並把訊息解析與底層傳輸分離，以便擴充[^protocol]。

### 4.3 每則訊息的信封

每則訊息是一個物件，至少帶一個 `op` 欄位，用來決定語意；`id` 為選填，用於關聯請求與回應[^protocol]。常見操作包括 `advertise`、`publish`、`subscribe`、`call_service`、`send_action_goal` 等[^protocol]。

### 4.4 協定不處理圖查詢與參數

rosbridge protocol **刻意不處理**參數操作與圖查詢：「為保持協定簡單且聚焦，rosbridge 協定**不**處理 ROS 參數操作，也**不**查詢 ROS 圖（列出節點、主題、服務及其型別）；這些工作交由專屬的 ROS 服務處理，例如 `rosapi` 套件所提供的服務」[^protocol]。

`rosapi` 節點即為「ROS 計算圖的內省介面」，透過約 30 個標準服務（如 `~/topics`、`~/nodes`、`~/publishers`、`~/get_param`）對外揭露圖中實體的元資訊[^rosapi]。外部用戶端以 rosbridge 的 `call_service` 操作呼叫它們。

## 五、三者的層次關係

三個詞分屬不同抽象層次，**不可互換**：

```mermaid
graph TD
    subgraph L3["圖（Graph）：執行期拓樸"]
        N1["節點"] --- N2["節點"]
        N1 -.->|"經由"| TOP["主題／服務／動作"]
        N2 -.-> TOP
    end
    subgraph L2["界面（Interface）：資料結構定義"]
        M[".msg／.srv／.action"]
    end
    subgraph L1["協定（Protocol）：線上訊息規則"]
        P["rosbridge protocol<br/>op-based JSON／CBOR"]
    end
    TOP --> M
    P -->|"外部用戶端<br/>透過此規則對話"| L3
    P -->|"查詢圖時轉呼叫"| L2
```

| 面向 | 圖（Graph） | 界面（Interface） | 協定（Protocol） |
|---|---|---|---|
| 層次 | 執行期拓樸 | 資料結構定義 | 線上訊息規則 |
| 載體 | 節點與連接 | `.msg`／`.srv`／`.action` | 操作（`op`）物件 |
| 問題 | 「有誰、怎麼連」 | 「資料長什麼樣」 | 「訊息怎麼講」 |
| 別名 | 計算圖（computation graph） | 訊息／服務／動作定義 | rosbridge protocol 2.1.0 |

## 六、在「rosbridge 與 ROS 2」主題中的對應

回到最初的主題「rosbridge 與 ROS 2 的**溝通協定**與**資料介面**」：

- **溝通協定** = rosbridge protocol：外部用戶端（瀏覽器／Python）以 WebSocket 承載、以 `op` 為核心的 JSON／CBOR 訊息規則[^protocol]。
- **資料介面** = 兩個層次：其一是 rosbridge 訊息信封的欄位結構（JSON 物件），其二是它所轉述的 ROS **界面**（`.msg`／`.srv`／`.action` 所定義的型別）[^protocol][^ifacespec]。
- **ROS 2 圖** = 被 rosbridge 間接存取的那個執行期網路；協定本身不查詢它，而是經由 `rosapi` 的標準服務代為內省[^protocol][^rosapi]。

因此，序列圖中的「ROS 2 圖」是**被內省的對象**（節點與連接的網路），而「界面」與「協定」分別是**資料的結構定義**與**訊息的線上規則**。

## 七、來源批判性反思

- 本報告的「圖」「節點」「界面」定義取自 ROS 2 官方文件（Rolling 分支），屬一手來源，權威性高[^howros][^nodes][^iface][^ifacespec]。
- ROS 2 官方文件網站 `docs.ros.org` 部分頁面受 Anubis 機器人防護阻擋，直接抓取曾遭拒；內容已改由官方 GitHub 原始 `.rst` 來源（`ros2/ros2_documentation`）與鏡像站交互佐證，兩者一致[^ifacespec]。
- 「計算圖（computation graph）」一詞在 ROS 2 Rolling 文件中已少用，官方改用 **ROS 圖（ROS graph）**；`rqt_graph` 的套件描述仍保留「computation graph」舊稱[^rqtgraph]。兩者指同一概念。
- 協定欄位、預設值與服務清單屬**時效性資料**，會隨版本演進；本報告以擷取當日（2026-12-05）為準[^protocol][^rosapi]。
- 本報告聚焦概念層次與其相互關係，未深入 DDS 的 SPDP／SEDP 封包格式或 rosbridge 內部實作。

## 參考文獻

[^howros]: Open Robotics. (n.d.). How ROS works. *ROS 2 Documentation*. Retrieved 2026-12-05, from https://docs.ros.org/en/rolling/ROS-Framework/How-ROS-Works.html

[^nodes]: Open Robotics. (n.d.). About nodes. *ROS 2 Documentation*. Retrieved 2026-12-05, from https://docs.ros.org/en/rolling/ROS-Framework/About-Nodes.html

[^iface]: Open Robotics. (n.d.). Interfaces (topics, services, actions). *ROS 2 Documentation*. Retrieved 2026-12-05, from https://docs.ros.org/en/rolling/ROS-Framework/Interfaces-Topics-Services-Actions.html

[^ifacespec]: Open Robotics. (n.d.). Interface specifications. *ROS 2 Documentation*. Retrieved 2026-12-05, from https://docs.ros.org/en/rolling/ROS-Framework/interfaces/Working-with-interfaces/Interface-specifications.html

[^disc]: Open Robotics. (n.d.). About discovery. *ROS 2 Documentation*. Retrieved 2026-12-05, from https://docs.ros.org/en/rolling/Concepts/Basic/About-Discovery.html

[^rqtgraph]: ros-visualization. (n.d.). *rqt_graph* [package.xml]. Retrieved 2026-12-05, from https://github.com/ros-visualization/rqt_graph

[^protocol]: RobotWebTools. (n.d.). *rosbridge protocol specification (v2.1.0)* [ROSBRIDGE_PROTOCOL.md]. Retrieved 2026-12-05, from https://raw.githubusercontent.com/RobotWebTools/rosbridge_suite/ros2/ROSBRIDGE_PROTOCOL.md

[^rosapi]: RobotWebTools. (n.d.). *rosapi README*. Retrieved 2026-12-05, from https://github.com/RobotWebTools/rosbridge_suite/blob/ros2/rosapi/README.md
