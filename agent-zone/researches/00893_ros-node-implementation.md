# 如何實作一個 ROS 節點 (ROS Node)

## 摘要

本報告說明在 ROS (Robot Operating System) 中「節點 (node)」的意義，以及如何從零開始實作一個 ROS 節點。內容涵蓋 ROS 2 的 Python (`rclpy`) 與 C++ (`rclcpp`) 兩種最小範例、套件結構、建置系統 (`ament` + `colcon`)、執行方式、發布者/訂閱者 (publisher/subscriber)、參數 (parameter)，以及 ROS 1 與 ROS 2 的關鍵差異。所有敘述皆以官方文件與官方範例原始碼為依據。

---

## 1. 什麼是節點 (Node)

節點是 ROS 運算圖 (computation graph) 中的基本運算單元，是一個具名的參與者 (named participant)，負責一項內聚的功能[^about-nodes]。一個節點可以擁有以下任意組合的介面[^about-nodes]：

- **發布者 (Publisher)**：將資料送到某個主題 (topic) 上
- **訂閱者 (Subscriber)**：從某個主題接收資料
- **服務伺服器 (Service server)**：提供請求/回應 (request/response) 功能
- **服務客戶端 (Service client)**：向其他節點請求運算
- **動作伺服器/客戶端 (Action server/client)**：提供長時間執行、可取消且有回饋的任務
- **參數 (Parameters)**：可於執行期調整的設定值
- **計時器 (Timers)**：以固定頻率觸發回呼 (callback)

一個重要的觀念是：**節點不等於行程 (process)，也不等於執行檔 (executable)**。一個作業系統行程可以承載一個或多個節點；以 `ros2 run` 啟動的執行檔會產生一個行程，該行程可容納多個節點[^about-nodes]。

在 ROS 1 中，一個行程通常只執行單一節點，且所有通訊都必須經過中央的 `roscore` 主節點 (master)；在 ROS 2 中沒有中央主節點，節點透過 DDS 中介軟體彼此直接探索 (discovery)，且允許在同一行程中執行多個節點[^changes]。

---

## 2. ROS 運算圖與節點探索

ROS 2 運算圖是「節點」與「節點之間連線」所形成的網路。節點之間透過中介軟體 (通常是 DDS) 自動互相探索，其流程為[^about-nodes]：

1. 節點啟動時，向同一 ROS 網域 (`ROS_DOMAIN_ID`) 上的其他節點宣告自身存在。
2. 其他節點回覆自身資訊，使連線得以建立。
3. 節點會週期性重新宣告，以便後續加入的實體也能被探索到。
4. 節點正常關閉時會發出通知；若節點崩潰，則在週期性宣告停止後被偵測到。

需要留意的是：探索成功並不保證資料交換成功，每個發布者/訂閱者配對仍須通過 **QoS (Quality of Service) 相容性**檢查；若 QoS 不相容，該配對即使雙方都出現在圖上也不會連線[^about-nodes]。

```mermaid
graph LR
    A[Node A<br/>Publisher] -->|topic: /chatter| B[Node B<br/>Subscriber]
    A -->|topic: /chatter| C[Node C<br/>Subscriber]
    D[Node D<br/>Service client] -->|service: /add_two_ints| E[Node E<br/>Service server]
```

---

## 3. 最小 Python 節點範例 (rclpy)

### 3.1 發布者

以下為官方範例 `publisher_member_function.py`[^py-pub]：

```python
import rclpy
from rclpy.executors import ExternalShutdownException
from rclpy.node import Node
from std_msgs.msg import String


class MinimalPublisher(Node):

    def __init__(self):
        super().__init__('minimal_publisher')
        self.publisher_ = self.create_publisher(String, 'topic', 10)
        timer_period = 0.5  # seconds
        self.timer = self.create_timer(timer_period, self.timer_callback)
        self.i = 0

    def timer_callback(self):
        msg = String()
        msg.data = 'Hello World: %d' % self.i
        self.publisher_.publish(msg)
        self.get_logger().info('Publishing: "%s"' % msg.data)
        self.i += 1


def main(args=None):
    try:
        with rclpy.init(args=args):
            minimal_publisher = MinimalPublisher()
            rclpy.spin(minimal_publisher)
    except (KeyboardInterrupt, ExternalShutdownException):
        pass


if __name__ == '__main__':
    main()
```

重點[^py-pub]：

- `rclpy.init()` 初始化 ROS 2 的 Python 客戶端函式庫。
- 繼承 `Node` 並以 `super().__init__('node_name')` 指定節點名稱。
- `self.create_publisher(MsgType, 'topic', qos)` 建立發布者。
- `self.create_timer(period, callback)` 建立週期性計時器。
- `rclpy.spin(node)` 讓節點持續存活並處理回呼。

### 3.2 訂閱者

以下為官方範例 `subscriber_member_function.py`[^py-sub]：

```python
import rclpy
from rclpy.executors import ExternalShutdownException
from rclpy.node import Node
from std_msgs.msg import String


class MinimalSubscriber(Node):

    def __init__(self):
        super().__init__('minimal_subscriber')
        self.subscription = self.create_subscription(
            String,
            'topic',
            self.listener_callback,
            10)
        self.subscription  # prevent unused variable warning

    def listener_callback(self, msg):
        self.get_logger().info('I heard: "%s"' % msg.data)


def main(args=None):
    try:
        with rclpy.init(args=args):
            minimal_subscriber = MinimalSubscriber()
            rclpy.spin(minimal_subscriber)
    except (KeyboardInterrupt, ExternalShutdownException):
        pass


if __name__ == '__main__':
    main()
```

訂閱者以 `self.create_subscription(MsgType, 'topic', callback, qos)` 註冊回呼，每當主題上有資料時即被觸發[^py-sub]。

---

## 4. 最小 C++ 節點範例 (rclcpp)

### 4.1 發布者

以下為官方範例 `lambda.cpp`[^cpp-pub]：

```cpp
#include <chrono>
#include <memory>
#include <string>

#include "rclcpp/rclcpp.hpp"
#include "std_msgs/msg/string.hpp"

using namespace std::chrono_literals;

class MinimalPublisher : public rclcpp::Node
{
public:
  MinimalPublisher()
  : Node("minimal_publisher"), count_(0)
  {
    publisher_ = this->create_publisher<std_msgs::msg::String>("topic", 10);
    auto timer_callback =
      [this]() -> void {
        auto message = std_msgs::msg::String();
        message.data = "Hello, world! " + std::to_string(this->count_++);
        RCLCPP_INFO(this->get_logger(), "Publishing: '%s'", message.data.c_str());
        this->publisher_->publish(message);
      };
    timer_ = this->create_wall_timer(500ms, timer_callback);
  }

private:
  rclcpp::TimerBase::SharedPtr timer_;
  rclcpp::Publisher<std_msgs::msg::String>::SharedPtr publisher_;
  size_t count_;
};

int main(int argc, char * argv[])
{
  rclcpp::init(argc, argv);
  rclcpp::spin(std::make_shared<MinimalPublisher>());
  rclcpp::shutdown();
  return 0;
}
```

重點[^cpp-pub]：

- `rclcpp::init(argc, argv)` 初始化 ROS 2 的 C++ 客戶端函式庫。
- 以公開繼承方式繼承 `rclcpp::Node`。
- `create_publisher<MsgType>("topic", qos)` 為樣板 (template) 形式。
- `create_wall_timer(500ms, callback)` 建立壁鐘計時器。
- `RCLCPP_INFO` 巨集用於記錄訊息。
- `rclcpp::spin(...)` 進入主迴圈，`rclcpp::shutdown()` 關閉。

### 4.2 訂閱者

以下為官方範例 `lambda.cpp` (訂閱者版本)[^cpp-sub]：

```cpp
#include <memory>

#include "rclcpp/rclcpp.hpp"
#include "std_msgs/msg/string.hpp"

class MinimalSubscriber : public rclcpp::Node
{
public:
  MinimalSubscriber()
  : Node("minimal_subscriber")
  {
    auto topic_callback =
      [this](std_msgs::msg::String::UniquePtr msg) -> void {
        RCLCPP_INFO(this->get_logger(), "I heard: '%s'", msg->data.c_str());
      };
    subscription_ =
      this->create_subscription<std_msgs::msg::String>("topic", 10, topic_callback);
  }

private:
  rclcpp::Subscription<std_msgs::msg::String>::SharedPtr subscription_;
};

int main(int argc, char * argv[])
{
  rclcpp::init(argc, argv);
  rclcpp::spin(std::make_shared<MinimalSubscriber>());
  rclcpp::shutdown();
  return 0;
}
```

回呼可以是 lambda、`std::bind`、成員函式或一般函式[^cpp-sub]。

---

## 5. 套件結構與建置系統

### 5.1 Python 套件 (`ament_python`)

目錄結構[^py-pub]：

```
ros2_ws/src/py_pubsub/
├── package.xml              # 套件中介資料 + 依賴
├── setup.py                 # 進入點 + 建置設定
├── setup.cfg                # setuptools 安裝路徑
├── py_pubsub/               # Python 套件 (同名)
│   ├── __init__.py
│   ├── publisher_member_function.py
│   └── subscriber_member_function.py
└── test/
```

`setup.py` 的關鍵在 `entry_points` 的 `console_scripts`，它把節點名稱對應到 Python 函式[^py-pub]：

```python
entry_points={
    'console_scripts': [
        'talker = py_pubsub.publisher_member_function:main',
        'listener = py_pubsub.subscriber_member_function:main',
    ],
},
```

### 5.2 C++ 套件 (`ament_cmake`)

目錄結構[^cpp-pub]：

```
ros2_ws/src/cpp_pubsub/
├── package.xml
├── CMakeLists.txt
├── src/
│   ├── publisher_lambda_function.cpp
│   └── subscriber_lambda_function.cpp
└── include/
```

`CMakeLists.txt` 的核心[^cpp-pub]：

```cmake
cmake_minimum_required(VERSION 3.20)
project(cpp_pubsub)

if(NOT CMAKE_CXX_STANDARD)
  set(CMAKE_CXX_STANDARD 20)
endif()

find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(std_msgs REQUIRED)

add_executable(talker src/publisher_lambda_function.cpp)
target_link_libraries(talker PUBLIC rclcpp::rclcpp std_msgs::std_msgs)

add_executable(listener src/subscriber_lambda_function.cpp)
target_link_libraries(listener PUBLIC rclcpp::rclcpp std_msgs::std_msgs)

install(TARGETS
  talker
  listener
  DESTINATION lib/${PROJECT_NAME})

ament_package()
```

### 5.3 建置指令

ROS 2 使用 `colcon` 取代 ROS 1 的 `catkin`[^changes]：

```bash
# 建立套件
ros2 pkg create --build-type ament_python --license Apache-2.0 my_python_pkg
ros2 pkg create --build-type ament_cmake --license Apache-2.0 my_cpp_pkg

# 檢查依賴
rosdep install -i --from-path src --rosdistro jazzy -y

# 建置 (可選擇特定套件)
colcon build --packages-select my_pkg

# 載入環境
source install/setup.bash

# 執行節點
ros2 run my_pkg my_node
```

與 ROS 1 的差異在於：ROS 2 採用隔離式建置 (isolated build)，每個套件獨立編譯，且建置後必須安裝 (install)，沒有 devel space；Python 節點改用進入點 (entry point) 而非加上執行權限的腳本[^changes]。

---

## 6. 執行與除錯

建置並載入環境後，可分別於兩個終端機執行節點[^py-pub]：

```bash
# 終端機 1
ros2 run py_pubsub talker

# 終端機 2
ros2 run py_pubsub listener
```

常用的檢查指令[^about-nodes]：

```bash
ros2 node list                 # 列出所有節點
ros2 node info /minimal_publisher   # 檢視節點介面
ros2 topic list                # 列出主題
ros2 topic echo /topic         # 印出主題訊息
```

ROS 1 的對應指令為 `rosnode list`、`rostopic echo`，且執行前須先以 `roscore` 啟動主節點[^ros1-pub]。

---

## 7. 發布者與訂閱者 API 對照

| 面向 | ROS 1 | ROS 2 |
|------|-------|-------|
| 建立發布者 | `n.advertise<MsgType>("topic", queue_size)` | `self.create_publisher(MsgType, "topic", qos)` |
| 建立訂閱者 | `n.subscribe("topic", queue_size, callback)` | `self.create_subscription(MsgType, "topic", callback, qos)` |
| 佇列大小 | 固定整數 | QoS profile (向後相容整數) |
| 探索方式 | 中央主節點 (`roscore`) | 分散式 (DDS) |
| QoS | 無 | 完整 QoS：reliability、durability、history、depth 等 |

資料來源為官方文件與官方範例原始碼[^cpp-pub][^py-pub][^changes]。

---

## 8. 參數 (Parameters)

### 8.1 rclpy (Python)

```python
# 宣告並取得值
self.declare_parameter('my_param', 'world')
my_param = self.get_parameter('my_param').value

# 動態參數回呼 (驗證變更)
from rcl_interfaces.msg import SetParametersResult

def parameters_callback(self, params):
    for param in params:
        if param.name == 'my_param' and param.type_ != param.Type.STRING:
            return SetParametersResult(successful=False, reason='must be string')
    return SetParametersResult(successful=True)

self.add_on_set_parameters_callback(self.parameters_callback)
```

### 8.2 rclcpp (C++)

```cpp
int my_param = this->declare_parameter<int>("my_param_name", 42);

rcl_interfaces::msg::SetParametersResult updateCallback(
    const std::vector<rclcpp::Parameter> & parameters)
{
    rcl_interfaces::msg::SetParametersResult result;
    result.successful = true;
    for (const auto & param : parameters) {
        if (param.get_name() == "my_param") {
            if (param.get_type() != rclcpp::ParameterType::PARAMETER_STRING) {
                result.successful = false;
                result.reason = "must be string";
                break;
            }
        }
    }
    return result;
}
```

執行期設定參數[^params]：

```bash
ros2 param set /node_name param_name value
ros2 run my_pkg my_node --ros-args -p my_param:=42
```

ROS 1 使用位於 `roscore` 的**全域參數伺服器**，任何節點皆可讀寫，動態調整需另外使用 `dynamic_reconfigure`；ROS 2 則由**每個節點各自持有參數**，透過服務存取，且內建 `add_on_set_parameters_callback` 動態更新機制[^changes][^params]。

---

## 9. 節點進階概念

### 9.1 組合 (Composition / Component)

ROS 2 建議以 **Component (組件)** 形式撰寫程式碼：建構子接受 `rclcpp::NodeOptions`，並以 `RCLCPP_COMPONENTS_REGISTER_NODE` 註冊。組件會被編譯為共享函式庫 (`.so`)，可於執行期由 **component container** 行程載入[^about-nodes]。同一行程內的組件可啟用 **行程內通訊 (intra-process communication)** 以達到零拷貝 (zero-copy)，但需顯式設定 `use_intra_process_comms: True`；其代價是共用行程會共享失效域 (failure domain)，一個組件崩潰可能影響同行程內其他組件[^about-nodes]。

### 9.2 生命週期節點 (Lifecycle Node)

生命週期節點 (亦稱受管理節點) 提供標準化狀態機，用於硬體驅動等需要受控初始化與關閉順序的場景[^lifecycle]。四個主要狀態為 `Unconfigured`、`Inactive`、`Active`、`Finalized`[^lifecycle]。

```mermaid
stateDiagram-v2
    [*] --> Unconfigured
    Unconfigured --> Inactive : configure
    Inactive --> Active : activate
    Active --> Inactive : deactivate
    Inactive --> Unconfigured : cleanup
    Unconfigured --> Finalized : shutdown
    Inactive --> Finalized : shutdown
    Active --> Finalized : shutdown
    Finalized --> [*]
```

需注意：生命週期節點**不會**在 inactive 時自動暫停計時器或訂閱；`LifecyclePublisher` 會自行管制發布，但計時器與訂閱必須由使用者在 `on_configure`/`on_activate`/`on_deactivate`/`on_cleanup` 回呼中顯式管理[^lifecycle]。

### 9.3 執行器 (Executor)

執行器負責派送 (dispatch) 已就緒的回呼；建立節點與回呼並不代表它們正在執行，必須有執行器在 spin[^executors]。主要類型為[^executors]：

| 執行器類型 | 說明 |
|-----------|------|
| SingleThreadedExecutor | 以單一執行緒依序處理所有回呼，最簡單且具決定性；`rclcpp::spin(node)` 預設使用此類 |
| MultiThreadedExecutor | 以可設定的多執行緒平行處理多個回呼 |
| StaticSingleThreadedExecutor | 於節點加入時僅掃描結構一次，降低每次 spin 的執行期成本 |

**回呼群組 (callback group)** 決定多執行緒執行器下哪些回呼可重疊：`mutually exclusive` (預設，同群組一次僅一個回呼執行) 與 `reentrant` (同群組回呼可重疊)[^executors]。

---

## 10. ROS 1 與 ROS 2 關鍵差異

| 特性 | ROS 1 (Noetic) | ROS 2 (Jazzy / Rolling) |
|------|----------------|--------------------------|
| 中介軟體 | 自訂 TCPROS/UDPROS + 中央 `roscore` | DDS，分散式，無主節點 |
| 建置系統 | `catkin` (`catkin_make` / `catkin build`) | `ament` + `colcon` |
| Python | Python 2 (Noetic 亦支援 Python 3) | Python 3 |
| 節點建立 | `ros::init()` + `ros::NodeHandle` | 繼承 `rclcpp::Node` |
| 單一行程多節點 | 不支援 (一節點一行程) | 支援 (composition/component) |
| Nodelet | 另立 API (`nodelet::Nodelet`) | Component，同一 API，載入共享函式庫 |
| 參數 | 全域參數伺服器 | 每節點參數 + 內建動態更新 |
| QoS | 無 | 完整 QoS |
| Launch 檔 | XML (`.launch`) | Python (`.launch.py`) |
| 安全性 | 無 | SROS2 (DDS 加密、認證、存取控制) |

以上對照整理自 ROS 2 官方設計文件與官方教學[^changes][^py-pub][^cpp-pub]。

### 10.1 最小 talker 程式碼對照

ROS 1 (rospy) 版本[^ros1-pub]：

```python
import rospy
from std_msgs.msg import String

def talker():
    pub = rospy.Publisher('chatter', String, queue_size=10)
    rospy.init_node('talker', anonymous=True)
    rate = rospy.Rate(10)  # 10hz
    while not rospy.is_shutdown():
        hello_str = "hello world %s" % rospy.get_time()
        rospy.loginfo(hello_str)
        pub.publish(hello_str)
        rate.sleep()
```

ROS 1 (roscpp) 版本[^ros1-cpp]：

```cpp
#include "ros/ros.h"
#include "std_msgs/String.h"
#include <sstream>

int main(int argc, char **argv)
{
  ros::init(argc, argv, "talker");
  ros::NodeHandle n;
  ros::Publisher chatter_pub = n.advertise<std_msgs::String>("chatter", 1000);
  ros::Rate loop_rate(10);
  int count = 0;
  while (ros::ok())
  {
    std_msgs::String msg;
    std::stringstream ss;
    ss << "hello world " << count++;
    msg.data = ss.str();
    ROS_INFO("%s", msg.data.c_str());
    chatter_pub.publish(msg);
    ros::spinOnce();
    loop_rate.sleep();
  }
  return 0;
}
```

由 ROS 1 遷移到 ROS 2 的結構性差異[^changes]：

1. `ros::init()` 改為 `rclcpp::init()`，`ros::NodeHandle` 改為繼承 `rclcpp::Node`。
2. 手動 `while(ros::ok())` 迴圈改為由 `rclcpp::spin()` 處理。
3. `ros::Rate` 週期改為 `create_wall_timer(period, callback)`。
4. `ROS_INFO` 改為命名空間化的 `RCLCPP_INFO`。
5. `n.advertise<MsgType>(...)` 改為 `this->create_publisher<MsgType>(...)`。

---

## 11. 版本與生命週期 (2026 年狀態)

ROS 2 採每年 5 月 23 日左右的發布節奏：偶數年 (2024、2026) 為 **LTS**，支援 5 年；奇數年 (2025、2027) 為非 LTS，支援約 1.5 年[^eol]。

| 發行版 | 代號 | 類型 | 發布日 | 終止支援 (EOL) |
|--------|------|------|--------|----------------|
| Lyrical Luth | lyrical | LTS | 2026-05-22 | 2031-05-31 |
| Kilted Kaiju | kilted | 非 LTS | 2025-05-23 | 2026-12-31 |
| Jazzy Jalisco | jazzy | LTS | 2024-05-23 | 2029-05-31 |
| Humble Hawksbill | humble | LTS | 2022-05-23 | 2027-05-31 |

2026 年的實務建議：生產環境應選用 LTS 版本，如 **Jazzy Jalisco** (支援至 2029-05-31) 或最新的 **Lyrical Luth** (支援至 2031-05-31)，兩者皆以 Ubuntu 24.04 (Noble) 為目標平台；Kilted Kaiju 於 2026 年底即終止支援[^eol]。

> 註：ROS 1 Noetic 已於 2025 年 5 月終止支援，故新專案應以 ROS 2 為主要開發平台[^changes]。

---

## 12. 結論

實作一個 ROS 節點的核心步驟為：

1. **選擇語言與客戶端函式庫**：Python 用 `rclpy`，C++ 用 `rclcpp`。
2. **繼承 Node 類別**：Python 繼承 `rclpy.node.Node`，C++ 繼承 `rclcpp::Node`，並於建構子指定節點名稱。
3. **建立介面**：以 `create_publisher` / `create_subscription` / `create_timer` 等 API 建立發布、訂閱與計時器。
4. **撰寫回呼**：處理收到的訊息或週期性任務。
5. **建置與執行**：以 `colcon build` 建置、`source install/setup.bash` 載入環境，再以 `ros2 run <pkg> <node>` 執行。
6. **進階需求**：需要行程內零拷貝時改用 Component；需要受控初始化/關閉順序時改用 Lifecycle Node；需要並行處理時選用多執行緒執行器與回呼群組。

---

## 參考文獻

[^about-nodes]: ROS 2 Documentation. (n.d.). *About nodes*. Retrieved 2026-12-05, from https://github.com/ros2/ros2_documentation/blob/rolling/source/ROS-Framework/About-Nodes.rst

[^py-pub]: ROS 2 Documentation. (n.d.). *Writing a simple publisher and subscriber (Python)*. Retrieved 2026-12-05, from https://raw.githubusercontent.com/ros2/ros2_documentation/rolling/source/ROS-Framework/client-libraries/Working-with-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.rst

[^py-sub]: ROS 2 Examples. (n.d.). *Minimal subscriber (rclpy)* [Computer software]. Retrieved 2026-12-05, from https://raw.githubusercontent.com/ros2/examples/rolling/rclpy/topics/minimal_subscriber/examples_rclpy_minimal_subscriber/subscriber_member_function.py

[^cpp-pub]: ROS 2 Documentation. (n.d.). *Writing a simple publisher and subscriber (C++)*. Retrieved 2026-12-05, from https://raw.githubusercontent.com/ros2/ros2_documentation/rolling/source/ROS-Framework/client-libraries/Working-with-Client-Libraries/Writing-A-Simple-Cpp-Publisher-And-Subscriber.rst

[^cpp-sub]: ROS 2 Examples. (n.d.). *Minimal subscriber (rclcpp)* [Computer software]. Retrieved 2026-12-05, from https://raw.githubusercontent.com/ros2/examples/rolling/rclcpp/topics/minimal_subscriber/lambda.cpp

[^changes]: ROS 2 Design. (n.d.). *Changes between ROS 1 and ROS 2*. Retrieved 2026-12-05, from https://design.ros2.org/articles/changes.html

[^ros1-pub]: ROS Wiki. (n.d.). *Writing a simple publisher and subscriber (Python)*. Retrieved 2026-12-05, from https://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28python%29

[^ros1-cpp]: ROS Tutorials. (n.d.). *Talker (roscpp)* [Computer software]. Retrieved 2026-12-05, from https://raw.githubusercontent.com/ros/ros_tutorials/kinetic-devel/roscpp_tutorials/talker/talker.cpp

[^params]: ROS 2 Documentation. (n.d.). *About parameters*. Retrieved 2026-12-05, from https://docs.ros.org/en/rolling/ROS-Framework/About-Parameters.html

[^lifecycle]: ROS 2 Design. (n.d.). *Managed nodes (lifecycle)*. Retrieved 2026-12-05, from https://design.ros2.org/articles/node_lifecycle.html

[^executors]: ROS 2 Documentation. (n.d.). *Executors*. Retrieved 2026-12-05, from https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Executors.html

[^eol]: endoflife.date. (n.d.). *ROS 2*. Retrieved 2026-12-05, from https://endoflife.date/ros-2
