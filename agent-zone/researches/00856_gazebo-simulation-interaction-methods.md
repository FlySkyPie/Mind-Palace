# Gazebo 模擬建立之後：如何與其互動

## 摘要

Gazebo Sim（新版基於 Ignition 的 Gazebo，套件名稱 `gz-sim`）採用前端（GUI）與後端（server）分離的主從架構[^arch]。當一個世界（world）已經啟動並正在模擬時，使用者可以透過四種主要途徑與其互動：(1) GUI 的圖形化操作（拖曳移動物件、旋轉、對齊、外觀檢視）；(2) 命令列工具（`gz service`、`gz topic`、`gz model`）直接對執行中的 server 下命令；(3) 程式化介面（C++、Python 的 `gz.transport` 與 `gz.sim` 綁定）；(4) 透過 ROS 2 生態系（`ros2_control`、`MoveIt 2`、`teleop_twist_keyboard`、`ros_gz_bridge`）操控機器人。本報告以「操作機械手臂」與「移動物件」兩個具體情境為主軸，完整說明上述互動方式的原理、指令語法與版本差異。

---

## 1. 背景：Gazebo Sim 的主從架構

Gazebo Sim 由兩個獨立行程組成[^arch]：

- **Server（後端）**：執行模擬迴圈、物理引擎、感測器與系統外掛（system plugin）。
- **GUI / Client（前端）**：呈現 3D 場景、實體樹、工具列與各種面板。

兩者之間**完全透過 Gazebo Transport（`gz-transport`）通訊**，這是一套建構於 ZeroMQ 與 Protocol Buffers 之上的發布／訂閱與服務呼叫框架，沒有中央仲介（broker），採純分散式架構[^arch][^gztools]。任何元件（server、GUI、外掛、命令列工具、外部程式）都是一個 `gz-transport` 節點（node），可以發布、訂閱與提供／請求服務。

```mermaid
flowchart LR
    subgraph Server["Gazebo Server (後端)"]
        PHYS[Physics 引擎]
        SYS[System Plugins<br/>UserCommands / SceneBroadcaster / Sensors]
        ECM[(Entity Component Manager)]
        PHYS --- ECM
        SYS --- ECM
    end

    subgraph GUI["Gazebo GUI (前端)"]
        SCENE[3D 場景 / Scene3D]
        TREE[Entity Tree]
        XFORM[Transform Control]
        INSP[Component Inspector]
    end

    CLI["命令列工具<br/>gz service / gz topic / gz model"]
    ROS["ROS 2 節點<br/>ros2_control / MoveIt 2 / teleop"]

    GUI -- "gz-transport<br/>pub/sub + service" --> Server
    CLI -- "gz-transport" --> Server
    ROS -- "gz-transport 或 ros_gz_bridge" --> Server
```

Server 端有兩個關鍵的預設外掛，負責所有互動的底層實作：

- **`SceneBroadcaster`**：每次模擬迭代讀取整個世界的狀態，打包成精簡的 `gz::msgs::Scene` 訊息，週期性發布給 GUI[^arch][^scenebc]。GUI 端的 ECM 解包後分派給各前端外掛，藉此讓 3D 場景、實體樹與元件檢視器保持同步。
- **`UserCommands`**：對外提供 `gz-transport` 服務，讓 GUI 或命令列工具能修改模擬狀態（生成實體、設定位姿、刪除實體等）[^arch][^uc]。

---

## 2. 方法一：GUI 圖形化互動

### 2.1 Transform Control（變換控制）工具列

要移動物件，最直覺的方式是使用左上角工具列的 **Transform Control** 外掛[^gui][^manip]。它包含以下模式：

| 模式 | 快速鍵 | 操作說明 |
|---|---|---|
| Select（選取） | `Esc` | 左鍵點選場景中的實體，或在 Entity Tree 點名稱；`Ctrl` + 點擊可多選。此模式下無法操控[^hotkeys]。 |
| Translate（平移） | `T` | 顯示紅（X）、綠（Y）、藍（Z）三個箭頭，拖曳箭頭沿軸移動[^manip]。 |
| Rotate（旋轉） | `R` | 顯示代表 roll／pitch／yaw 的三個彩色圓環，拖曳圓環繞軸旋轉[^manip]。 |

**座標框架切換**：預設平移與旋轉是在實體的「區域座標系（local frame）」中進行；按住 `Shift` 可暫時對齊世界座標系（world frame），放開後即還原[^manip]。

**吸附（Snapping）**：拖曳時按住 `Ctrl` 可將移動量吸附到預設間距，**預設為平移 1 公尺、旋轉 45°**；可點擊工具列上的吸附圖示自訂數值。平移吸附相對於世界座標系，旋轉吸附相對於物件當前姿態；同時按 `Shift` + `Ctrl` 可在世界座標系下對已旋轉的物件進行吸附[^manip]。

### 2.2 其他 GUI 操作與面板

- **Entity Tree（實體樹）**：階層式列出世界中的所有實體（model、link、visual、collision、joint、light 等），可展開、多選與定位[^gui]。
- **Component Inspector（元件檢視器）**：顯示選取實體的屬性（Pose、風、是否為 static 等），數值會即時更新；可暫停更新，或鎖定於某實體後再開第二個檢視器同時觀察另一實體[^manip]。
- **形狀插入**：工具列可直接插入 box（1×1×1）、sphere（半徑 0.5）、cylinder（半徑 0.5、長 1.0）、capsule（半徑 0.2、長 0.6）、ellipsoid（半徑 0.2／0.3／0.5），以及點光源、方向光、聚光燈。點擊後形狀會跟隨滑鼠並吸附地面，點擊場景即放置；產生的實體以 `box_0`、`sphere_0` 等自動命名[^gui]。其底層即呼叫 server 的 `/world/<world>/create` 服務，使用 `src/Primitives.cc` 中定義的 SDF 字串[^entitycreate]。
- **右鍵選單**：在 3D 場景中可執行 Move To、Follow、Track、Remove、Copy／Paste、切換碰撞體／質心顯示等[^gui]。
- **World Control**：場景下方有播放／暫停（`Space`）、單步、重置按鈕，並顯示即時因子（RTF）[^gui]。
- **Align Tool**：以 `Ctrl` + 點擊選取兩個以上模型後，可沿或繞另一模型的邊界框對齊[^manip]。
- **View Angle**：套用前、後、上、下等預設視角[^manip]。

### 2.3 GUI 如何與 Server 溝通

GUI 的每一個操作，最終都轉為 `gz-transport` 的發布或服務呼叫[^arch]：

- 拖曳移動／旋轉物件 → 呼叫 `/world/<world>/set_pose` 服務（`gz.msgs.Pose`）[^uc]。
- 插入形狀或貼上物件 → 呼叫 `/world/<world>/create` 服務（`gz.msgs.EntityFactory`）[^uc]。
- 右鍵 Remove → 呼叫 `/world/<world>/remove`（`gz.msgs.Entity`）[^uc]。
- 播放／暫停／單步 → 對 `/world/<world>/control` 主題發布訊息；server 則經由 `/world/<world>/stats` 回報狀態[^arch]。

值得強調的是：**互動式的 3D 拖曳操控（點選、拖曳、環繞攝影機）只存在於 GUI**，命令列無法做到；反之，**外掛設定、物理調校、感測器設定**只能透過 SDF 檔或 server 設定完成，GUI 不提供[^arch]。

---

## 3. 方法二：命令列工具（CLI）

所有命令列工具都透過 `gz` 這個統一入口（由 `gz-tools` 提供）呼叫，子命令以 YAML 外掛方式註冊[^gztools]。

### 3.1 `gz service`：生成、移動、刪除物件

`UserCommands` 提供的服務如下[^uc][^entitycreate]：

| 服務 | 請求型別 | 回應型別 | 用途 |
|---|---|---|---|
| `/world/<name>/create` | `gz.msgs.EntityFactory` | `gz.msgs.Boolean` | 生成模型或光源 |
| `/world/<name>/create_multiple` | `gz.msgs.EntityFactory_V` | `gz.msgs.Boolean` | 批次生成 |
| `/world/<name>/set_pose` | `gz.msgs.Pose` | `gz.msgs.Boolean` | 設定單一實體位姿 |
| `/world/<name>/set_pose_vector` | `gz.msgs.Pose_V` | `gz.msgs.Boolean` | 批次設定位姿 |
| `/world/<name>/remove` | `gz.msgs.Entity` | `gz.msgs.Boolean` | 刪除實體 |
| `/world/<name>/set_physics` | `gz.msgs.Physics` | `gz.msgs.Boolean` | 動態調整物理參數 |

使用前，世界的 SDF 必須包含 `UserCommands` 外掛[^uc]：

```xml
<plugin
  filename="gz-sim-user-commands-system"
  name="gz::sim::systems::UserCommands">
</plugin>
```

**生成一個球體**（以行內 SDF 字串）[^entitycreate]：

```bash
gz service -s /world/empty/create \
  --reqtype gz.msgs.EntityFactory \
  --reptype gz.msgs.Boolean \
  --timeout 5000 \
  --req 'sdf: "<?xml version=\"1.0\" ?><sdf version=\"1.7\"><model name=\"sphere\"><link name=\"link\"><pose>0 0 0.5 0 0 0</pose><visual name=\"visual\"><geometry><sphere><radius>1</radius></sphere></geometry></visual><collision name=\"collision\"><geometry><sphere><radius>1</radius></sphere></geometry></collision></link></model></sdf>"'
```

**移動既有物件**（依名稱或實體 ID）[^uc]：

```bash
gz service -s /world/empty/set_pose \
  --reqtype gz.msgs.Pose \
  --reptype gz.msgs.Boolean \
  --timeout 5000 \
  --req 'name: "sphere" position { x: 1.0 y: 2.0 z: 0.5 } orientation { w: 1.0 x: 0 y: 0 z: 0 }'
```

**刪除物件**[^uc]：

```bash
gz service -s /world/empty/remove \
  --reqtype gz.msgs.Entity \
  --reptype gz.msgs.Boolean \
  --timeout 5000 \
  --req 'name: "sphere" type: MODEL'
```

**批次移動多個實體**（`/world/<name>/set_pose_vector`，請求型別 `gz.msgs.Pose_V`）[^gztools]：

```bash
gz service -s /world/empty/set_pose_vector \
  --reqtype gz.msgs.Pose_V \
  --reptype gz.msgs.Boolean \
  --req 'pose { name: "sphere" position { x: 1.0 y: 0.0 z: 0.5 } }
         pose { name: "box"    position { x: 3.0 y: 2.0 z: 1.0 } }'
```

`gz service` 的常用旗標整理如下[^gztools]：

| 旗標 | 說明 |
|---|---|
| `-s, --service <NAME>` | 指定服務名稱（必填） |
| `-l, --list` | 列出所有可用服務 |
| `-i, --info` | 顯示該服務的型別資訊 |
| `-r, --req [TEXT]` | 送出請求，`TEXT` 為 protobuf TextFormat 字串 |
| `--reqtype <TYPE>` | 請求型別（省略時會自動推斷） |
| `--reptype <TYPE>` | 回應型別（省略時會自動推斷） |
| `--timeout <MS>` | 逾時毫秒數（預設 5000） |
| `--oneway` | 送出後不等待回應 |
| `--verbose` | 顯示推斷出的型別等額外資訊 |

請求的 `TEXT` 格式即 Protobuf 的 `TextFormat` 語法；`--req`／`--reptype` 省略時，CLI 會在逾時時間內向服務提供者查詢型別[^gztools]。生成實體時，若名稱已存在，預設會被**靜默忽略**；可在請求中設 `allow_renaming: true` 讓系統自動改名[^entitycreate]。

上述每個服務都另有 **blocking 變體**（如 `/world/<name>/set_pose/blocking`），會等到命令實際執行完畢才回應[^uc]。此外，若要查詢當下有哪些服務，可執行 `gz service -l`；查詢服務資訊用 `gz service -i -s <service>`[^gztools]。

### 3.2 `gz topic`：檢視與發布主題訊息

```bash
gz topic -l                              # 列出所有主題
gz topic -i -t /topic_name               # 查詢主題資訊
gz topic -e -t /topic_name               # 回顯（echo）主題訊息
gz topic -e -t /topic_name -n 5          # 只回顯 5 則
gz topic -e -t /topic_name --json-output # 以 JSON 格式輸出
gz topic -f -t /topic_name               # 計算發布頻率
gz topic -p -t /topic_name \
  -m gz.msgs.StringMsg 'data:"Custom data"'   # 發布訊息
```

[^gztools]

### 3.3 `gz model`：查詢執行中模型（gz-sim 10 / Jetty 新增）

```bash
gz model --list                          # 列出所有模型
gz model -m model_name                   # 顯示完整資訊（位姿、link、joint、sensor）
gz model -m model_name -p                # 只顯示位姿
gz model -m model_name -l                # 列出所有 link
gz model -m model_name -j                # 列出所有 joint
```

[^gztools]

### 3.4 啟動與版本

```bash
gz sim shapes.sdf                        # 啟動 server + GUI
gz sim -s shapes.sdf -v 4                # 只啟動 server（無 GUI，headless）
gz sim -g                                # 只啟動 GUI，連線到既有 server
gz sim -r shapes.sdf                     # 啟動後立即執行（-r = run）
gz sim shapes.sdf --record               # 錄製模擬
gz sim shapes.sdf --force-version 10     # 指定版本
```

[^gui]

> **注意**：`gz sim` **沒有** `--spawn` 或 `--insert` 之類的旗標；要在執行中的模擬動態插入物件，唯一途徑是前述的 `gz service /world/<name>/create`（或使用 GUI 的插入按鈕）。開機時就要有的物件則寫在 SDF 世界中（可用 `<include>` 搭配本機路徑或 Fuel URL）[^entitycreate]。

> **版本注意**：在較舊版本（如 Fortress／Harmonic，使用 `ign gazebo` 而非 `gz sim`，且尚無 `gz model`）命令語法不同。`gz model` 子命令是 gz-sim 10（Jetty）才新增[^gztools]。

---

## 4. 方法三：程式化介面（C++ / Python）

### 4.1 gz-transport 與其 Python 綁定

Gazebo 的 Python 綁定**只能透過系統套件管理員（apt）或自行編譯安裝，沒有 PyPI／pip 套件**；且模組名稱帶有主版本號，隨 Gazebo 版本改變[^pytx][^pyinstall]。對照如下表：

| 函式庫 | Fortress（gz-sim8） | Jetty（gz-sim10，本報告主要對應版本） |
|---|---|---|
| transport | `gz.transport13` | `gz.transport15` |
| 訊息（protobuf） | `gz.msgs10.*_pb2` | `gz.msgs12.*_pb2` |
| sim | `gz.sim8` | `gz.sim10` |
| math | `gz.math7` | `gz.math9` |
| apt 套件 | `python3-gz-transport13` 等 | `python3-gz-transport15` 等 |

以下範例以 **Fortress 的模組名（`gz.transport13`／`gz.msgs10`）** 撰寫；若使用 Jetty，請把 `13` 換成 `15`、`msgs10` 換成 `msgs12`[^pytx][^pyinstall]。

**發布訊息**[^pytx]：

```python
from gz.msgs10.stringmsg_pb2 import StringMsg
from gz.transport13 import Node
import time

node = Node()
pub = node.advertise("/my_topic", StringMsg)

msg = StringMsg()
msg.data = "Hello from gz-transport Python!"
while True:
    if not pub.publish(msg):
        break
    time.sleep(0.1)
```

**訂閱訊息**[^pytx]：

```python
from gz.msgs10.stringmsg_pb2 import StringMsg
from gz.transport13 import Node
import time

def cb(msg: StringMsg):
    print(f"Received: [{msg.data}]")

node = Node()
node.subscribe(StringMsg, "/my_topic", cb)
while True:
    time.sleep(0.001)
```

**呼叫服務**（Python 目前「只能請求、不能提供」服務；service responser 需以 C++ 撰寫）[^pytx]：

```python
from gz.msgs10.stringmsg_pb2 import StringMsg
from gz.transport13 import Node

node = Node()
req = StringMsg(); req.data = "Hello world"
result, response = node.request("/echo", req, StringMsg, StringMsg, 5000)
print(result, response.data)
```

換句話說，Python 可直接呼叫第 3.1 節的 `/world/<name>/set_pose` 等服務來移動物件，只要帶上正確的請求／回應型別與 protobuf 訊息。

### 4.2 gz-sim 的 Python 綁定（`gz.sim`）

`gz-sim` 本身以 pybind11 提供 Python 綁定，模組名為 `gz.sim<主版本>`（Jetty 為 `gz.sim10`，Fortress 為 `gz.sim8`）[^pysim][^pyinstall]。可操作 `Server`、`EntityComponentManager`、`World`、`Model`、`Link`、`Joint`、`Light`、`Sensor`、`Actor` 等類別[^pysim]：

```python
from gz.sim10 import Server, ServerConfig   # Fortress 為 gz.sim8

config = ServerConfig()
config.set_sdf_file("/path/to/my_world.sdf")

server = Server(config)
server.run(blocking=True, iterations=100, pause=False)

print(server.iteration_count(0))
with server.ecm_scope() as ecm:      # 讀寫 ECM，存取實體與元件
    print(ecm.entity_count())
```

另有 `TestFixture` 供測試使用，可註冊 `on_pre_update`／`on_update`／`on_post_update` 回呼[^pysim]。此路徑適合需要直接操作模擬內部狀態（ECM）的進階用途，而非單純對外下命令。

**限制**：綁定涵蓋範圍並非完整，官方明言「並非所有 C++ 功能都已可用」；`gz-sim` 另提供 `PythonSystemLoader` 類別，可載入 Python 腳本作為 system plugin，但 API 仍有限[^pysim]。

---

## 5. 方法四：透過 ROS 2 操控機器人

若情境是「操作機械手臂」，實務上幾乎都走 ROS 2 生態系。核心是 **ros2_control** 框架與 **`gz_ros2_control`** 橋接外掛[^ros2control][^gzros2control]。

### 5.1 架構

```mermaid
flowchart TD
    MOVEIT["MoveIt 2<br/>(move_group 運動規劃)"]
    CM["Controller Manager<br/>(controller_manager 節點)"]
    JTC["JointTrajectoryController<br/>提供 FollowJointTrajectory action"]
    HI["Hardware Interface<br/>(gz_ros2_control/GazeboSimSystem)"]
    GZ["Gazebo Sim<br/>模擬的 joint 狀態與命令"]

    MOVEIT -->|"FollowJointTrajectory action goal"| JTC
    CM --- JTC
    JTC -->|"寫入 command_interfaces"| HI
    HI -->|"讀寫 Gazebo 關節"| GZ
    GZ -->|"state_interfaces"| HI
```

- **Hardware Interface**：抽象 API，定義 `command_interfaces`（position／velocity／effort）與 `state_interfaces`[^ros2control]。
- **Controller Manager**（`controller_manager` 節點）：負責載入、卸載、啟動、停止控制器[^ros2control]。
- **`gz_ros2_control`**：一個 Gazebo system plugin（`libgz_ros2_control-system.so`），在 Gazebo 行程內實例化 `controller_manager`，並提供 `gz_ros2_control/GazeboSimSystem` 硬體介面，把 ROS 2 命令接到 Gazebo 的關節上[^gzros2control]。

### 5.2 URDF／SDF 設定片段

```xml
<ros2_control name="GazeboSimSystem" type="system">
  <hardware>
    <plugin>gz_ros2_control/GazeboSimSystem</plugin>
  </hardware>
  <joint name="joint1">
    <command_interface name="position">
      <param name="min">-3.14</param>
      <param name="max">3.14</param>
    </command_interface>
    <state_interface name="position"/>
    <state_interface name="velocity"/>
  </joint>
</ros2_control>

<gazebo>
  <plugin filename="libgz_ros2_control-system.so"
          name="gz_ros2_control::GazeboSimROS2ControlPlugin">
    <parameters>$(find my_robot_bringup)/config/arm_controllers.yaml</parameters>
  </plugin>
</gazebo>
```

[^gzros2control]

### 5.3 控制器設定與發送軌跡

`JointTrajectoryController` 是關節空間軌跡的標準控制器，會依時間插補路徑點[^jtc]。其 action server 位於 `/arm_controller/follow_joint_trajectory`，型別為 `control_msgs/action/FollowJointTrajectory`[^jtc]。

以命令列手動測試送出一條軌跡[^jtc]：

```bash
ros2 action send_goal /arm_controller/follow_joint_trajectory \
  control_msgs/action/FollowJointTrajectory \
  "{
    trajectory: {
      joint_names: ['joint1', 'joint2'],
      points: [
        { positions: [0.0, 0.0], time_from_start: {sec: 0, nanosec: 0} },
        { positions: [1.0, 0.5], time_from_start: {sec: 2, nanosec: 0} },
        { positions: [0.5, 1.0], time_from_start: {sec: 4, nanosec: 0} }
      ]
    }
  }"
```

常用管理命令[^ros2control]：

| 命令 | 用途 |
|---|---|
| `ros2 control list_controllers` | 列出已載入控制器與狀態 |
| `ros2 control load_controller --set-state active <name>` | 載入並啟用控制器 |
| `ros2 control set_controller_state <name> active` | 切換控制器狀態 |
| `ros2 launch gz_ros2_control_demos cart_example_position.launch.py` | 啟動 Gazebo + ros2_control 範例 |

安裝（以代號 `<distro>` 表示 ROS 2 版本）[^ros2control]：

```bash
sudo apt install ros-${ROS_DISTRO}-ros2-control \
                 ros-${ROS_DISTRO}-ros2-controllers \
                 ros-${ROS_DISTRO}-gz-ros2-control \
                 ros-${ROS_DISTRO}-moveit
```

### 5.4 MoveIt 2 整合

MoveIt 2 規劃出關節軌跡後，預設即以 `FollowJointTrajectory` action 送出，流程為：`move_group` 規劃 → action goal → `JointTrajectoryController` 執行 → 經硬體介面 → `gz_ros2_control` 套用到 Gazebo 模擬關節[^jtc][^gzros2control]。其設定檔 `moveit_controllers.yaml` 需把 MoveIt 的控制器名稱對應到實際的 `JointTrajectoryController`[^jtc]。

版本相容對照[^gzros2control]：

| ROS 2 版本 | 建議 Gazebo 版本 |
|---|---|
| Rolling | Jetty |
| Jazzy | Harmonic |
| Humble | Fortress 或 Harmonic |
| Kilted | Ionic |

### 5.5 遙操作（Teleop）：讓機器人動起來

若只想手動驅動移動底座或關節，有四種常見做法[^moving][^teleopkb][^teleopjoy]：

**(a) 直接對 Gazebo 主題發布 Twist（無 ROS）**：前提是世界已載入 `DiffDrive` 外掛並訂閱 `cmd_vel`[^moving]：

```bash
gz topic -t "/cmd_vel" -m gz.msgs.Twist -p "linear: {x: 0.5}, angular: {z: 0.05}"
```

**(b) 內建 KeyPublisher + TriggeredPublisher（無 ROS）**：先從 GUI 外掛選單開啟 KeyPublisher（它會把按鍵以 `gz.msgs.Int32` 發布到 `/keyboard/keypress`），再於世界 SDF 加入 `TriggeredPublisher`，把特定按鍵掃描碼對應到 `cmd_vel` 的 Twist[^moving]。例如方向鍵上（掃描碼 `16777235`）對應前進：

```xml
<plugin filename="gz-sim-triggered-publisher-system"
        name="gz::sim::systems::TriggeredPublisher">
    <input type="gz.msgs.Int32" topic="/keyboard/keypress">
        <match field="data">16777235</match>
    </input>
    <output type="gz.msgs.Twist" topic="/cmd_vel">
        linear: {x: 0.5}, angular: {z: 0.0}
    </output>
</plugin>
```

**(c) ROS 2 `teleop_twist_keyboard`**：標準鍵盤遙操作節點，發布 `geometry_msgs/msg/Twist` 到 `/cmd_vel`[^teleopkb]：

```bash
sudo apt install ros-<distro>-teleop-twist-keyboard
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

按鍵對應：`i` 前進、`,` 後退、`j` 左轉、`l` 右轉、`k` 停止；`q`／`z` 調整速度[^teleopkb]。若 Gazebo 使用 `gz.msgs.Twist`，需以 `ros_gz_bridge` 橋接[^moving]：

```bash
ros2 run ros_gz_bridge parameter_bridge \
  /cmd_vel@geometry_msgs/msg/Twist@gz.msgs.Twist
```

**(d) 實體搖桿 `joy` + `teleop_twist_joy`**：`joy_node` 讀取搖桿並發布 `sensor_msgs/msg/Joy`，`teleop_twist_joy_node` 再轉為 Twist[^teleopjoy]：

```bash
sudo apt install ros-<distro>-teleop-twist-joy ros-<distro>-joy
ros2 launch teleop_twist_joy teleop-launch.py joy_config:='xbox'
```

### 5.6 典型整合流程

```bash
# 終端 1：啟動 Gazebo 世界
gz sim my_robot_world.sdf

# 終端 2：橋接 cmd_vel
ros2 run ros_gz_bridge parameter_bridge \
  /cmd_vel@geometry_msgs/msg/Twist@gz.msgs.Twist

# 終端 3：鍵盤遙操作
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

[^moving]

---

## 6. 綜合對照：GUI vs CLI vs 程式化 vs ROS 2

| 能力 | GUI | CLI（`gz service` / `gz topic`） | 程式化（Python） | ROS 2 |
|---|---|---|---|---|
| 啟動模擬 | 經 `gz sim` | `gz sim <world>` | `gz.sim.Server` | launch 檔 |
| 生成模型 | 點擊形狀／拖放 | `/world/<name>/create` | `node.request(...)` | `ros_gz_sim create` |
| 互動式拖曳／旋轉 | 是 | 否（僅能設定位姿） | 否 | 否 |
| 設定位姿 | Transform Control | `/world/<name>/set_pose` | 服務請求 | 透過控制器 |
| 播放／暫停／單步 | 按鈕 + `Space` | `/world/<name>/control` | 服務請求 | 服務橋接 |
| 檢視實體屬性 | Component Inspector | `gz model`、`gz topic -e` | 訂閱主題 | `ros2 topic echo` |
| 調整物理參數 | 否 | `/world/<name>/set_physics` | 服務請求 | 服務橋接 |
| 關節軌跡控制 | 否 | 否 | 否 | `FollowJointTrajectory` |
| 運動規劃 | 否 | 否 | 否 | MoveIt 2 |
| 鍵盤／搖桿遙操作 | 內建 KeyPublisher | `gz topic -p` | 自訂程式 | `teleop_twist_keyboard`／`joy` |

[^arch][^uc][^gui][^gztools]

**核心區別**：
- **互動式 3D 操控只存在於 GUI**；命令列與程式化介面只能以服務／主題「設定」狀態，無法做滑鼠拖曳。
- **外掛、物理、感測器設定只能改 SDF 或 server 設定**，GUI 不提供。
- **功能性自動化（生成、位移、服務呼叫）在 GUI、CLI、程式化三邊都能做到**。
- **要控制機械手臂這類多關節機構，實務上走 ROS 2 + ros2_control + MoveIt 2**；單純「移動物件」則用 GUI 或 `gz service` 最為直接。

---

## 7. 來源批判與限制

- **版本差異是最大陷阱**：本報告的 `gz` 命令列語法主要對應 Gazebo Jetty（`gz-sim10`）。較舊版本使用 `ign gazebo`，且沒有 `gz model` 子命令[^gztools]。實作前務必以 `gz sim --versions` 確認版本，並對照官方文件對應版本。
- **套件名稱隨版本遞增**：Python 綁定的模組名（`gz.transport13`／`gz.transport15`、`gz.msgs10`／`gz.msgs12`、`gz.sim8`／`gz.sim10`）與 Gazebo 版本綁定，升級 Gazebo 時 import 名稱會改變，這是 Gazebo 專案以「版本化套件」並行安裝的設計[^pytx][^pyinstall]。
- **沒有 PyPI 套件**：Gazebo 的 Python 綁定只能經 apt 系統套件或自行編譯安裝；PyPI 上同名專案與 Gazebo 無關[^pyinstall]。
- **Python 服務能力的缺口**：截至可查證資料，`gz.transport` 的 Python 綁定**只能請求服務、不能提供服務**（service responser 需 C++ 實作）[^pytx]。若需以 Python 扮演服務端，需另尋他法（例如改用 C++ 外掛）。
- **GUI 外掛生態的 API 命名仍見 `ignition::`**：部分 GUI 外掛的 C++ 命名空間文件仍掛在 `ignition::gui` 下，反映 Gazebo 從 Ignition 更名為 Gazebo 的歷史遺留[^gui]。這不影響使用，但查文件時需留意兩種命名。
- **型別推斷是雙面刃**：`gz service` 省略 `--reqtype`／`--reptype` 時會向服務提供者查詢型別，若對方未在逾時內回應便會失敗；在腳本或自動化中建議明確指定型別並搭配 `--timeout`[^gztools]。
- **遙操作的前提是模型已載入對應外掛**：對 `cmd_vel` 發布 Twist 能否驅動機器人，取決於 SDF 是否載入 `DiffDrive` 等訂閱該主題的 system plugin；同理，機械手臂需要對應的關節介面（透過 `gz_ros2_control`）才會對軌跡命令有反應[^moving][^gzros2control]。沒有外掛時，發布訊息不會產生任何動作。
- **本報告的指令範例未經實機執行驗證**，係整理自官方文件與原始碼；實際執行時請以本地版本的 `gz service -i`、`gz service -l` 等指令查詢實際服務名稱與型別為準。

---

## 參考文獻

[^arch]: Gazebo Sim. (n.d.). *Architecture*. Retrieved 2026-11-27, from https://gazebosim.org/docs/jetty/architecture/

[^gui]: Gazebo Sim. (n.d.). *GUI*. Retrieved 2026-11-27, from https://gazebosim.org/docs/jetty/gui/

[^manip]: Gazebo Sim. (n.d.). *Manipulating models*. Retrieved 2026-11-27, from https://gazebosim.org/docs/jetty/manipulating_models/

[^hotkeys]: Gazebo Sim. (n.d.). *Hotkeys*. Retrieved 2026-11-27, from https://gazebosim.org/docs/jetty/hotkeys/

[^scenebc]: Gazebo Sim. (n.d.). *Class gz::sim::systems::SceneBroadcaster*. Retrieved 2026-11-27, from https://gazebosim.org/api/sim/8/classgz_1_1sim_1_1systems_1_1SceneBroadcaster.html

[^uc]: Gazebo Sim. (n.d.). *Class gz::sim::systems::UserCommands*. Retrieved 2026-11-27, from https://gazebosim.org/api/sim/8/classgz_1_1sim_1_1systems_1_1UserCommands.html

[^gztools]: Gazebo Sim. (n.d.). *Command line tools: gz sim, gz topic, gz service, gz model*. Retrieved 2026-11-27, from https://github.com/gazebosim/gz-tools and https://gazebosim.org/docs/jetty/getstarted/

[^entitycreate]: Gazebo Sim. (n.d.). *Entity creation*. Retrieved 2026-11-27, from https://github.com/gazebosim/gz-sim/blob/main/tutorials/entity_creation.md

[^pytx]: Gazebo Transport. (n.d.). *Python API*. Retrieved 2026-11-27, from https://gazebosim.org/api/transport/13/python.html and https://github.com/gazebosim/gz-transport/tree/gz-transport13/python

[^pysim]: Gazebo Sim. (n.d.). *Python bindings (gz.sim)*. Retrieved 2026-11-27, from https://github.com/gazebosim/gz-sim/tree/main/python/src/gz/sim

[^pyinstall]: Gazebo Sim. (n.d.). *Install Gazebo on Ubuntu*. Retrieved 2026-11-27, from https://gazebosim.org/docs/latest/install_ubuntu/

[^ros2control]: ROS 2 Control. (n.d.). *ros2_control documentation*. Retrieved 2026-11-27, from https://control.ros.org/rolling/index.html

[^gzros2control]: ROS 2 Control. (n.d.). *gz_ros2_control*. Retrieved 2026-11-27, from https://control.ros.org/rolling/doc/gz_ros2_control/doc/index.html

[^jtc]: ROS 2 Control. (n.d.). *Joint Trajectory Controller*. Retrieved 2026-11-27, from https://control.ros.org/rolling/doc/ros2_controllers/joint_trajectory_controller/doc/userdoc.html

[^moving]: Gazebo Sim. (n.d.). *Moving the robot*. Retrieved 2026-11-27, from https://github.com/gazebosim/docs/blob/master/fortress/moving_robot.md

[^teleopkb]: ROS 2. (n.d.). *teleop_twist_keyboard*. Retrieved 2026-11-27, from https://github.com/ros2/teleop_twist_keyboard

[^teleopjoy]: ROS 2. (n.d.). *teleop_twist_joy*. Retrieved 2026-11-27, from https://github.com/ros2/teleop_twist_joy
