# RMW（ROS Middleware Interface）介紹

> 本報告為獨立文件，不假設讀者具備任何背景知識。所有事實皆標註註腳，並以改良式 APA 格式（採用 ISO 8601 日期）列出參考來源。

## 摘要

RMW 全名為 **ROS Middleware**，是 ROS 2（Robot Operating System 2，第二代機器人作業系統）中的一個抽象介面層。它位於上層的 ROS 2 客戶端函式庫（client library，例如 `rclcpp`、`rclpy`）與下層的實際通訊中介軟體（middleware，通常為 DDS，Data Distribution Service）之間。RMW 的主要目的，是讓 ROS 2 的應用程式碼與中介軟體實作徹底解耦，使使用者能在不改動程式碼的情況下，自由切換不同的中介軟體供應商[^rmw-design][^rmw-repo]。

---

## 1. 背景：為什麼需要 RMW

ROS 1 依賴自行實作的 TCP/UDP 通訊與集中式的 Master 節點，擴充性與即時性受限。ROS 2 改用業界標準的 DDS 作為底層傳輸，但 DDS 規格龐大且複雜，若直接暴露給使用者，將造成學習與移植負擔[^ros-on-dds]。

為此，ROS 2 的設計文件明確訂立了以下目標[^rmw-design]：

- **隱藏 DDS 細節**：使用者程式碼不應出現任何 DDS 專屬的 API 或訊息定義。
- **支援多種 DDS 實作**：不同 DDS 實作在平台、語言、效能、記憶體占用、相依性與授權條款上各有優劣，ROS 2 應能同時支援而不綁定單一供應商。
- **中介軟體無關的使用者程式碼**：應用層程式碼完全不含特定中介軟體邏輯。
- **可於編譯期或執行期切換**：切換中介軟體實作應盡可能簡單。
- **未使用的功能零成本**：不使用的實作不應帶來建置期或執行期的額外負擔。
- **以 C 語言為基礎的 API**：便於 Python、Java、C++ 等各種語言綁定。

---

## 2. 分層架構

RMW 是整個 ROS 2 通訊堆疊中的關鍵抽象層。其上下關係如下圖所示：

```mermaid
flowchart TD
    A["使用者應用程式<br/>(rclcpp / rclpy / 其他語言綁定)"] --> B["ROS 客戶端函式庫<br/>rcl (C API)：Node、Publisher、Subscriber"]
    B --> C["RMW 抽象介面層<br/>rmw_* 函式 (純 C API)"]
    C --> D1["rmw_fastrtps_cpp"]
    C --> D2["rmw_cyclonedds_cpp"]
    C --> D3["rmw_connextdds"]
    C --> D4["rmw_zenoh_cpp"]
    D1 --> E1["eProsima Fast DDS"]
    D2 --> E2["Eclipse Cyclone DDS"]
    D3 --> E3["RTI Connext DDS"]
    D4 --> E4["Eclipse Zenoh"]
```

客戶端函式庫不會直接呼叫任何 DDS API，而是呼叫 `rmw` 套件中宣告的函式；這些函式再由對應的「中介軟體配接器」（adapter，即 RMW 實作）轉譯為特定中介軟體的呼叫[^rmw-design][^rmw-repo]。

設計文件同時指出，雖然 ROS 2 目前以 DDS 為主要目標，但該介面刻意保持「與 DDS 無關」，以保留未來支援非 DDS 中介軟體（如 Zenoh）的彈性[^rmw-design]。

---

## 3. RMW C API 的核心

RMW 是一套純 C 語言的函式介面，並非 C++。採用 C 的關鍵原因，是為了提供「第一級、功能完整的 C API」，讓其他語言能以更一致的行為進行綁定[^ros-on-dds]。

主要標頭檔與其用途如下[^rmw-header][^rmw-types][^rmw-init]：

| 標頭檔 | 用途 |
|---|---|
| `rmw/init.h` | 初始化與關閉：`rmw_init()`、`rmw_shutdown()`、`rmw_context_fini()` |
| `rmw/rmw.h` | 核心原語：節點、發布者、訂閱、服務、客戶端、守衛條件、等待集、圖形 introspection |
| `rmw/types.h` | 型別定義：`rmw_node_t`、`rmw_publisher_t`、`rmw_subscription_t`、`rmw_service_t`、`rmw_client_t`、`rmw_qos_profile_t` 及 QoS 列舉 |
| `rmw/init_options.h` | 初始化選項：`rmw_init_options_t`、探索選項、安全性、domain ID |
| `rmw/allocators.h` | 記憶體配置函式 |
| `rmw/error_handling.h` | C 風格錯誤處理 |

`rmw/rmw.h` 中宣告的關鍵函式包括[^rmw-header]：

- `rmw_get_implementation_identifier()`：回傳目前使用的中介軟體名稱（例如 `"rmw_fastrtps_cpp"`）。
- `rmw_get_serialization_format()`：回傳序列化格式（例如 `"cdr"`）。
- `rmw_create_node()` / `rmw_destroy_node()`：節點生命週期。
- `rmw_create_publisher()` / `rmw_destroy_publisher()` / `rmw_publish()`：發布者與發布訊息。
- `rmw_create_subscription()` / `rmw_destroy_subscription()` / `rmw_take()`：訂閱與接收訊息。
- `rmw_create_service()` / `rmw_create_client()`：服務與客戶端。
- `rmw_create_guard_condition()` / `rmw_wait()`：用於阻塞式等待事件。
- 圖形查詢函式：`rmw_get_topic_names_and_types()`、`rmw_get_node_names()` 等。

### 3.1 具型別安全的識別碼

RMW 中的每個結構都以 `implementation_identifier` 欄位開頭，該字串由實作本身設定。這提供了執行期型別安全：若把由 `rmw_fastrtps_cpp` 建立的發布者傳給 `rmw_cyclonedds_cpp` 的函式，會回傳錯誤碼 `RMW_RET_INCORRECT_RMW_IMPLEMENTATION`[^rmw-types]。

### 3.2 不透明控制代碼

RMW 對外只暴露「不透明控制代碼」（opaque handle），例如 `NodeHandle`、`PublisherHandle`。這些控制代碼的內部結構僅有建立它們的配接器能解讀，客戶端函式庫完全無需知曉其內容。若進階使用者需要存取原生（native）控制代碼，中介軟體實作可「選擇性」提供額外 API，但代價是使用者程式碼將變得與特定中介軟體相依[^rmw-design]。

---

## 4. 型別支援（Type Support）與 rosidl

RMW 本身不處理訊息的序列化細節，而是透過「型別支援」（type support）機制進行。`rosidl` 套件負責 ROS 介面定義語言（`.msg`、`.srv`、`.action`）的解析與程式碼產生[^rosidl]：

- `rosidl_adapter`：將 `.msg` / `.srv` / `.action` 轉換為 OMG IDL 格式（DDS 所使用）。
- `rosidl_generator_c` / `rosidl_generator_cpp`：產生 C / C++ 介面程式碼。
- `rosidl_typesupport_introspection_c` / `_cpp`：產生用於動態建構訊息的型別支援。
- `rosidl_runtime_c` / `rosidl_runtime_cpp`：執行期函式。

流程為：`.msg` 檔 → `rosidl_adapter` → `.idl` 檔 → 程式碼產生 → 型別支援結構 → 由 RMW 用於序列化／反序列化[^rosidl]。設計文件指出，型別資訊是透過 `get_type_support_handle()` 這類函式取得，藉此將「型別處理」與「中介軟體處理」解耦[^rmw-design]。

---

## 5. RMW 實作（Middleware Vendors）

每個 RMW 實作皆為獨立套件，實作同一套 RMW 介面。截至 2025 至 2026 年，ROS 2 支援的實作如下[^middleware-vendors]：

| 產品名稱 | 授權條款 | RMW 套件 | 支援狀態 | 是否為預設 |
|---|---|---|---|---|
| eProsima Fast DDS | Apache 2.0 | `rmw_fastrtps_cpp` | 完整支援 | ✅ 是（預設） |
| Eclipse Cyclone DDS | Eclipse Public License v2.0 | `rmw_cyclonedds_cpp` | 完整支援 | 否 |
| RTI Connext DDS | 商業授權 | `rmw_connextdds` | 完整支援（需另行安裝） | 否 |
| Eclipse Zenoh | Eclipse Public License v2.0 | `rmw_zenoh_cpp` | 完整支援（自 Kilted Kaiju 起） | 否 |
| GurumNetworks GurumDDS | 商業授權 | `rmw_gurumdds_cpp` | 社群支援（需另行安裝） | 否 |

### 5.1 DDS 與非 DDS：Zenoh 的出現

歷史上 ROS 2 與 DDS 緊密綁定，但 DDS 存在線路額外負擔（wire overhead）大、探索依賴 UDP 多播（在子網、容器、錯誤設定的網路中常出問題）等缺點。**Eclipse Zenoh** 是一個以 Rust 實作、強調低負擔的 pub/sub/query 協定，其線路額外負擔僅約 5 bytes[^rmw-zenoh]。

`rmw_zenoh_cpp` 已被列為 ROS 2 的 **Tier 1（完整支援）** 實作，並自 **Kilted Kaiju**（2025 年 5 月釋出）起隨二進位套件一同發布[^middleware-vendors][^rep-2000]。其架構與 DDS 版本不同：以 Zenoh 路由器（`rmw_zenohd`）處理探索，資料則在同主機內以點對點（peer-to-peer）直連傳輸[^rmw-zenoh]。

### 5.2 GitHub 星數（社群關注度參考）

| 儲存庫 | 星數 |
|---|---|
| `ros2/rmw`（介面本身） | 約 121 |
| `ros2/rmw_implementation` | 約 25 |
| `ros2/rmw_fastrtps` | 約 210 |
| `ros2/rmw_cyclonedds` | 約 180 |
| `ros2/rmw_zenoh` | 約 513 |
| `ros2/rosidl` | 約 112 |
| `ros2/rclcpp`（上層客戶端函式庫，供對照） | 約 831 |

其中 `rmw_zenoh` 的星數顯著高於其他 RMW 實作儲存庫，反映社群對非 DDS 中介軟體的高度興趣[^github-stars]。

---

## 6. 執行期切換：rmw_implementation 與 RMW_IMPLEMENTATION

`rmw_implementation` 套件是一個「代理（proxy）」實作，本身不含中介軟體邏輯，而是在執行期動態載入真正的 RMW 實作，並將所有 RMW 呼叫轉發給它[^rmw-impl]。

### 6.1 選擇演算法

其選擇邏輯（位於 `src/functions.cpp` 的 `load_library()`）採三步驟回退演算法[^rmw-impl]：

1. **檢查 `RMW_IMPLEMENTATION` 環境變數**：若有設定，僅嘗試載入該實作。
2. **嘗試預設實作**：若未設定環境變數，嘗試載入編譯期定義的預設實作（`DEFAULT_RMW_IMPLEMENTATION`）。
3. **嘗試所有可用實作**：若預設失敗，透過 `ament_index_cpp::get_resources_by_name("rmw_typesupport")` 列舉系統上所有可用實作並逐一嘗試。

若全部失敗，會設定錯誤訊息 `"failed to load any RMW implementations"`[^rmw-impl]。

### 6.2 動態載入機制

載入使用 `rcpputils::SharedLibrary`：先將套件名稱轉為平台專屬的共享函式庫檔名，再以 `dlopen()`（Linux）載入，之後透過 `dlsym()` 解析各 RMW 函式符號。這些函式指標儲存在靜態變數中，並以 `CALL_SYMBOL` 巨集呼叫。`rmw_init()` 時會呼叫 `prefetch_symbols()` 預先解析所有符號，以避免延遲解析造成的競態[^rmw-impl]。

### 6.3 環境變數用法

`RMW_IMPLEMENTATION` 的值即為 RMW 實作的套件名稱[^rmw-impl]：

```bash
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp    # Fast DDS（預設）
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp  # Eclipse Cyclone DDS
export RMW_IMPLEMENTATION=rmw_connextdds       # RTI Connext DDS
```

亦可針對單一指令設定：

```bash
RMW_IMPLEMENTATION=rmw_cyclonedds_cpp ros2 run demo_nodes_cpp talker
```

### 6.4 預設實作

預設實作於建置期決定：`CMakeLists.txt` 透過 `rmw_implementation_cmake` 的 `get_default_rmw_implementation()` 巨集取得結果，並以 `DEFAULT_RMW_IMPLEMENTATION` 巨集硬編碼。一般為 `rmw_fastrtps_cpp`（Fast DDS）[^rmw-impl]。若以 CMake 選項 `RMW_IMPLEMENTATION_DISABLE_RUNTIME_SELECTION` 關閉執行期選擇，該套件會退化為直接連結所選實作的介面目標[^rmw-impl]。

---

## 7. 如何撰寫自訂 RMW 實作

若要為新的中介軟體撰寫 RMW 實作，ROS 2 官方文件提供了「Creating an RMW Implementation」教學[^rmw-tutorial]，現有實作（`rmw_fastrtps`、`rmw_cyclonedds`、`rmw_connextdds`）亦可作為範本[^rmw-design]。主要步驟包括：

1. 建立一個依賴 `rmw`、`rosidl_runtime_c`、`rosidl_typesupport_interface` 的 CMake 套件。
2. 實作所有公開的 RMW 函式。`rmw/rmw.h` 本身約有 70 個函式，加上 `init.h`、`init_options.h`、`allocators.h`、`event.h`、名稱驗證等標頭檔，整體約 125 個函式，涵蓋初始化、節點、發布者、訂閱、服務、客戶端、等待集、守衛條件、圖形查詢、QoS、序列化與事件等類別[^rmw-functions]。
3. 為每個建立的結構設定唯一的 `implementation_identifier`。
4. 使用型別抹除（type-erased）的 `void *` 資料欄位，儲存中介軟體專屬的控制代碼。
5. 正確使用 `rosidl_message_type_support_t` 型別支援結構進行序列化／反序列化。
6. 讓 `rcl` 能探索到你的實作（通常需提供 `rmw_init` 並設定 `rmw_init_options_impl_t`、`rmw_context_impl_t`）。
7. 遵守各函式 API 註解中記載的執行緒安全與記憶體配置契約。

### 7.1 關鍵 CMake 註冊巨集

RMW 相關的 CMake 巨集分別由兩個套件提供[^rmw-cmake][^register-cmake]：

**`rmw_implementation_cmake`** 提供：

- `get_available_rmw_implementations(var)`：透過 `ament_index` 中登錄於 `"rmw_typesupport"` 的資源，探索所有可用的 RMW 實作。可透過 CMake 或環境變數 `RMW_IMPLEMENTATIONS` 覆寫。
- `get_default_rmw_implementation(var)`：回傳預設 RMW 實作名稱（優先選 `rmw_fastrtps_cpp`，否則取字母序第一個）。可透過 `RMW_IMPLEMENTATION` 覆寫。
- `call_for_each_rmw_implementation(macro_name)`：對每個可用實作呼叫指定巨集，並設定 `rmw_implementation` 與 `target_suffix` 變數。

**`rmw`** 套件本身提供：

- `configure_rmw_library(library_target)`：設定共享函式庫的可見性旗標（GCC/Clang 下為 `-fvisibility=hidden`，Windows 下為 `RMW_BUILDING_DLL`）。
- `register_rmw_implementation(...)`：接受 `<語言:型別支援>` 形式的參數，並將其登錄至 ament index。它會登錄 `rmw_typesupport_<語言>` 與彙總用的 `rmw_typesupport` 資源[^register-cmake]。
- `get_rmw_typesupport(var, rmw_implementation)`：取得指定實作的型別支援套件名稱。

以 `rmw_fastrtps_cpp` 為例，其 `CMakeLists.txt` 中的註冊方式為[^rmw-cmake]：

```cmake
configure_rmw_library(rmw_fastrtps_cpp)

register_rmw_implementation(
  "c:rosidl_typesupport_fastrtps_c:rosidl_typesupport_introspection_c"
  "cpp:rosidl_typesupport_fastrtps_cpp:rosidl_typesupport_introspection_cpp")
```

其中 Fast DDS 同時提供自家的 `rosidl_typesupport_fastrtps_*` 與後備的 `rosidl_typesupport_introspection_*`；相對地，`rmw_cyclonedds_cpp` 僅使用內省式型別支援[^rmw-cmake]：

```cmake
configure_rmw_library(rmw_cyclonedds_cpp)

register_rmw_implementation(
  "c:rosidl_typesupport_introspection_c"
  "cpp:rosidl_typesupport_introspection_cpp")
```

### 7.2 package.xml 要點

自訂 RMW 套件需依賴 `rmw` 及所需的型別支援套件，並宣告自己屬於 `rmw_implementation_packages` 群組。此群組標記會讓 ament 於索引中建立記錄，`rmw_implementation` 則透過 `<group_depend>rmw_implementation_packages</group_depend>` 拉入所有成員[^rmw-tutorial][^register-cmake]：

```xml
<package format="3">
  <name>my_rmw_impl</name>
  <buildtool_depend>ament_cmake_ros_core</buildtool_depend>
  <depend>rmw</depend>
  <depend>rosidl_typesupport_introspection_c</depend>
  <depend>rosidl_typesupport_introspection_cpp</depend>
  <member_of_group>rmw_implementation_packages</member_of_group>
  <export>
    <build_type>ament_cmake</build_type>
  </export>
</package>
```

> 注意：`package.xml` 中使用的群組名稱是 `rmw_implementation_packages`，但 CMake / C++ 在探索可用實作時查詢的 ament index 資源名稱是 `"rmw_typesupport"`。兩者用途不同，不可混淆[^register-cmake]。

### 7.3 型別支援整合方式

RMW 實作與 `rosidl_typesupport` 系統整合時，可採下列三種方式之一[^rmw-cmake]：

1. **Introspection（內省式）**：使用 `rosidl_typesupport_introspection_c` / `_cpp`，讓訊息結構可在執行期被內省。
2. **Static（靜態／編譯期）**：使用自訂的型別支援產生器，產生中介軟體專屬型別（例如 `rosidl_typesupport_fastrtps_cpp`）。
3. **Dynamic（動態式）**：使用 `rosidl_dynamic_typesupport`，處理無編譯期程式碼產生的訊息型別。

### 7.4 名稱對應

ROS 主題與服務名稱需對應到中介軟體的主題名稱。以 DDS 為例，ROS 主題 `/foo` 會被映射為帶有 ROS 專屬前綴的 DDS 主題（如 `rt/foo`；服務則使用 `rq/`、`rr/` 前綴）[^rmw-names]。

---

## 8. 限制與考量

- **跨發行版互通性**：以 Zenoh 為例，型別雜湊（type hash）自 Iron 版引入，Humble 與較新版本之間通訊會靜默丟棄訊息[^rmw-zenoh]。
- **原生控制代碼的取捨**：使用中介軟體專屬 API 可獲得更高效能或特殊功能，但會犧牲程式碼的可移植性[^rmw-design]。
- **QoS 對應差異**：不同 RMW 實作對 DDS QoS 的支援程度不一。例如 `rmw_zenoh` 目前僅支援 `AUTOMATIC` 的 liveliness，`DEADLINE` 與 `LIFESPAN` 尚未實作[^rmw-zenoh]。
- **網路組態**：DDS 的探索依賴多播，在容器與跨子網環境常有問題；這也是推動非 DDS 中介軟體（如 Zenoh）發展的動機之一[^rmw-zenoh]。

---

## 參考文獻

[^rmw-design]: ROS 2 Design. (n.d.). *ROS middleware interface*. Retrieved 2026-11-27, from https://design.ros2.org/articles/ros_middleware_interface.html

[^ros-on-dds]: ROS 2 Design. (n.d.). *ROS on DDS*. Retrieved 2026-11-27, from https://design.ros2.org/articles/ros_on_dds.html

[^rmw-repo]: ROS 2. (n.d.). *rmw*. GitHub. Retrieved 2026-11-27, from https://github.com/ros2/rmw

[^rmw-header]: ROS 2. (n.d.). *rmw.h* [Source code]. GitHub. Retrieved 2026-11-27, from https://github.com/ros2/rmw/blob/rolling/rmw/include/rmw/rmw.h

[^rmw-types]: ROS 2. (n.d.). *types.h* [Source code]. GitHub. Retrieved 2026-11-27, from https://github.com/ros2/rmw/blob/rolling/rmw/include/rmw/types.h

[^rmw-init]: ROS 2. (n.d.). *init.h* [Source code]. GitHub. Retrieved 2026-11-27, from https://github.com/ros2/rmw/blob/rolling/rmw/include/rmw/init.h

[^rosidl]: ROS 2. (n.d.). *rosidl*. GitHub. Retrieved 2026-11-27, from https://github.com/ros2/rosidl

[^middleware-vendors]: ROS 2 Documentation. (n.d.). *About different middleware vendors*. Retrieved 2026-11-27, from https://docs.ros.org/en/rolling/Concepts/Intermediate/About-Different-Middleware-Vendors.html

[^rmw-impl]: ROS 2. (n.d.). *rmw_implementation*. GitHub. Retrieved 2026-11-27, from https://github.com/ros2/rmw_implementation

[^rmw-zenoh]: ROS 2. (n.d.). *rmw_zenoh*. GitHub. Retrieved 2026-11-27, from https://github.com/ros2/rmw_zenoh

[^rep-2000]: ROS 2. (n.d.). *REP-2000: ROS 2 target platforms*. Retrieved 2026-11-27, from https://reps.openrobotics.org/rep-2000/

[^rmw-functions]: ROS 2. (n.d.). *rmw.h function list* [Source code]. GitHub. Retrieved 2026-11-27, from https://github.com/ros2/rmw/blob/rolling/rmw/include/rmw/rmw.h

[^rmw-names]: ROS 2 Design. (n.d.). *Topic and service name mapping to DDS*. Retrieved 2026-11-27, from https://design.ros2.org/articles/topic_and_service_names.html

[^rmw-cmake]: ROS 2. (n.d.). *rmw_implementation_cmake* [Source code]. GitHub. Retrieved 2026-11-27, from https://github.com/ros2/rmw/tree/rolling/rmw_implementation_cmake

[^register-cmake]: ROS 2. (n.d.). *register_rmw_implementation.cmake* [Source code]. GitHub. Retrieved 2026-11-27, from https://github.com/ros2/rmw/blob/rolling/rmw/cmake/register_rmw_implementation.cmake

[^rmw-tutorial]: ROS 2 Documentation. (n.d.). *Creating an RMW implementation*. Retrieved 2026-11-27, from https://docs.ros.org/en/rolling/ROS-Framework/middleware/Creating-An-RMW-Implementation.html

[^github-stars]: GitHub REST API. (n.d.). *Repositories* [Data file]. Retrieved 2026-11-27, from https://api.github.com/repos/ros2/rmw
