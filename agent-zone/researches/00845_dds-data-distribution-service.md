# DDS（Data Distribution Service，資料分散式服務）介紹

## 摘要

DDS（Data Distribution Service，資料分散式服務）是由 OMG（Object Management Group，物件管理組織）制定的開放式中介軟體（middleware）標準，採用「以資料為中心」（data-centric）的發布／訂閱（publish-subscribe）模型，目標是為即時（real-time）、高效能、可擴充且可靠的分散式系統提供資料交換機制[^ddsfound-what]。與傳統以「訊息」為中心的訊息佇列不同，DDS 讓應用程式面對的是一個虛擬的「全域資料空間」（Global Data Space），應用程式僅需依名稱與鍵值讀寫資料，無須知曉對方是誰、位於何處、或如何連線[^ddsfound-what]。DDS 廣泛被航太國防、自動化、車用電子、能源電網、醫療設備與機器人領域採用，並且是 ROS 2（Robot Operating System 2）的底層通訊中介軟體[^ddsfound-who]。

本報告涵蓋 DDS 的制定歷程與版本、架構分層（DCPS／DLRL）、核心實體與資料模型、QoS 政策、探索與匹配機制、線路協定 RTPS、安全性規範、主流實作與供應商、產業應用，以及與其他訊息中介軟體的比較。

---

## 一、什麼是 DDS

### 1.1 一句話定義

DDS 是一套開放式國際中介軟體標準，用以支援可依賴、高效能、即時且可擴充的資料交換，其通訊範式為發布／訂閱[^ddsfound-what]。DDS 位於作業系統與應用程式之間，代為處理所有通訊細節，包括定址、序列化（marshalling）、探索（discovery）、可靠性、流量控制與安全性等[^ddsfound-what]。

### 1.2 全域資料空間（Global Data Space）

DDS 的核心抽象是「全域資料空間」。對應用程式而言，這個空間看起來就像可透過 API 存取的本地記憶體：應用程式寫入看似本地端的儲存，實際上 DDS 會負責將訊息送出，更新遠端節點上對應的儲存[^ddsfound-what]。

```mermaid
flowchart LR
    subgraph AppA["應用程式 A（發布者）"]
        W1["DataWriter"]
    end
    subgraph GDS["全域資料空間（Global Data Space）"]
        T1["Topic: Temperature"]
        T2["Topic: Position"]
        T3["Topic: Pressure"]
    end
    subgraph AppB["應用程式 B（訂閱者）"]
        R1["DataReader"]
    end
    W1 -->|寫入| T1
    T2 -->|讀取| R1
    T3 -.->|未訂閱| R1
```

### 1.3 核心特性

| 特性 | 說明 |
|---|---|
| 架構 | 完全去中心化、點對點（peer-to-peer），沒有仲介（broker）或伺服器[^ddsfound-what] |
| 探索 | 執行期自動、動態探索參與者與端點，無須手動設定 IP[^ddsfound-what] |
| QoS | 20 餘種細緻的可調政策，涵蓋可靠性、持久性、時限、存活偵測等[^omg-dds-14] |
| 互通性 | 標準化 RTPS 線路協定確保跨廠商互通[^omg-rtps] |
| 安全性 | DDS-Security 提供認證、存取控制、加密與完整性保護[^ddsfound-what] |
| 語言支援 | C、C++、Java、C#、Python、Ada 等多種語言綁定[^ddsfound-what] |

### 1.4 去中心化的意義

由於沒有中央仲介，DDS 系統沒有單點故障（single point of failure），且具備容錯性[^ddsfound-what]。發布者與訂閱者彼此「匿名」且解耦：發布者不需要知道有誰訂閱，反之亦然，路由、傳遞與容錯皆由 DDS 中介軟體處理[^ddsfound-what]。

---

## 二、標準化歷程與版本演進

### 2.1 制定組織：OMG

DDS 由 OMG（Object Management Group）制定。OMG 是全球最大的電腦產業聯盟之一，會員包含 IBM、Microsoft、Oracle 等數百家組織；相同聯盟亦制定了 UML、CORBA 與 IDL 等標準[^wiki-dds]。DDS 的制定工作約始於 2001 年，1.0 版於 2004 年發布[^wiki-dds]。任何組織皆可加入 OMG 參與標準化流程，通過的標準可於 omg.org 免費取得[^wiki-dds]。

### 2.2 DDS 核心規範版本

| 版本 | 通過日期 | 狀態 |
|---|---|---|
| 1.0 | 2004 年 12 月 | Formal（正式） |
| 1.1 | 2005 年 12 月 | Formal |
| 1.2 | 2006 年 12 月 | Formal |
| 1.4 | 2015 年 3 月 | Formal，**現行版本** |

需特別注意的是，DDS **並不存在 1.3 版**的正式規範，OMG 由 1.2（2006 年 12 月）直接跳到 1.4（2015 年 3 月）[^omg-dds]。在 DDS 1.4 中，原本可選的 DLRL（Data Local Reconstruction Layer）被移出，另立獨立規範[^omg-dds-14]。截至本研究查證時，DDS 1.4 仍為最新正式版本[^omg-dds]。

### 2.3 DDSI-RTPS 線路協定版本

RTPS（Real-Time Publish-Subscribe，即時發布訂閱）是 DDS 的互通線路協定，其正式名稱為「DDS Interoperability Wire Protocol (DDSI-RTPS)」[^omg-rtps]。

| 版本 | 通過日期 | 狀態 |
|---|---|---|
| 2.0 | 2008 年 4 月 | Formal，首個線路協定版本 |
| 2.1 | 2010 年 11 月 | Formal |
| 2.2 | 2014 年 9 月 | Formal |
| 2.3 | 2019 年 5 月 | Formal |
| 2.5 | 2022 年 4 月 | Formal，**現行版本** |

與核心規範類似，RTPS **並不存在 2.4 版**，編號由 2.3（2019 年 5 月）直接跳至 2.5（2022 年 4 月）[^omg-rtps]。

### 2.4 相關延伸規範

除核心 DDS 與 RTPS 外，OMG 另制定一系列延伸規範，擴充 DDS 的能力邊界[^ddsfound-omg]：

| 規範 | 用途 |
|---|---|
| DDS-XTypes | 可延伸與動態的主題型別（Extensible and Dynamic Topic Types） |
| DDS-Security | 安全性模型與服務外掛介面（SPI） |
| DDS-RPC | 以 DDS 為底層的遠端程序呼叫 |
| DDS-XRCE | 針對極度資源受限裝置的通訊協定 |
| DDS-WEB | 讓 Web 用戶端存取 DDS |
| DDS-OPCUA | DDS 與 OPC UA 之間的閘道 |
| DDS-TSN | 與時效性網路（Time-Sensitive Networking）的整合 |

---

## 三、架構分層：DCPS 與 DLRL

DDS 規範定義兩個架構層次：DCPS 為必要核心，DLRL 為可選上層[^wiki-dds]。

```mermaid
flowchart TB
    App["應用程式（Application）"]
    DLRL["DLRL — 資料本地重建層（可選）<br/>以本地物件同步全域資料空間"]
    DCPS["DCPS — 資料中心發布訂閱層（必要）<br/>DomainParticipant / Topic / Publisher / Subscriber / DataWriter / DataReader"]
    RTPS["DDSI-RTPS — 線路互通協定"]
    Net["網路傳輸（UDP / TCP / 共享記憶體 / TSN）"]
    App --> DLRL
    App --> DCPS
    DLRL --> DCPS
    DCPS --> RTPS
    RTPS --> Net
```

### 3.1 DCPS（Data-Centric Publish-Subscribe，資料中心發布訂閱層）

DCPS 是 DDS 的核心與必要層，提供基礎的發布／訂閱通訊模型[^wiki-dds]。它定義了 `DomainParticipant`、`Topic`、`Publisher`、`Subscriber`、`DataWriter`、`DataReader` 等實體（entity），並提供以主題名稱與鍵值交換資料物件的 API[^wiki-dds]。DCPS 的設計目標是「有效率地將正確的資訊送達正確的接收者」[^wiki-dds]。

### 3.2 DLRL（Data Local Reconstruction Layer，資料本地重建層）

DLRL 是位於 DCPS 之上的可選高階抽象層，讓應用程式直接操作「本地物件」，這些物件會自動與全域資料空間同步[^wiki-dds]。DLRL 將 DDS 的資料物件對應到本地物件實例（如 C++／Java 物件），使開發者能以熟悉的物件導向方式整合 DDS，而不必直接處理低階資料樣本[^wiki-dds]。自 DDS 1.4（2015 年）起，DLRL 被移出核心規範，另立獨立文件[^omg-dds-14]。

簡言之：**DCPS 是高效能引擎，DLRL 是便利的物件導向外衣**[^wiki-dds]。

---

## 四、核心實體與資料模型

### 4.1 實體階層

| 實體 | 角色 |
|---|---|
| DomainParticipant | 應用程式進入某一網域（domain）的入口，同時是建立 Topic、Publisher、Subscriber 等實體的工廠（factory），並負責遠端參與者的探索 |
| Topic | 連接發布者與訂閱者的基礎手段，具備網域內唯一名稱、資料型別（以 OMG IDL 定義）與 QoS |
| Publisher | DataWriter 的容器，負責將資料散播給相關訂閱者，可將多個 DataWriter 的寫入組成連貫序列 |
| DataWriter | 發布端用來寫入某特定 Topic 的資料樣本，繫結於單一 Topic，負責序列化（marshalling） |
| Subscriber | DataReader 的容器，負責接收來自主題的資料並轉交對應 DataReader |
| DataReader | 訂閱端接收某特定 Topic 的資料樣本，繫結於單一 Topic，負責反序列化（demarshalling） |

```mermaid
flowchart LR
    DP["DomainParticipant"]
    DP --> PUB["Publisher"]
    DP --> SUB["Subscriber"]
    PUB --> DW1["DataWriter"]
    SUB --> DR1["DataReader"]
    DW1 -->|"寫入 Topic（名稱＋型別）"| TOPIC["Topic"]
    TOPIC -->|"讀取"| DR1
```

### 4.2 樣本、實例與鍵值

DDS 的資料模型有三個關鍵概念：

- **樣本（Sample）**：某一時間點寫入的單一資料值。
- **實例（Instance）**：由唯一鍵值（key）識別的主題內邏輯物件。
- **鍵值（Key）**：主題資料型別中用以區分不同實例的欄位，例如以 `sensor_id` 作為鍵值，即可在同一主題上追蹤多個感測器。

同一實例的多個樣本構成時間序列歷史（history）。

### 4.3 網域（Domain）

網域是 DDS 最基礎的劃分單位。所有 DDS 實體都歸屬於某個網域，且僅能與同一網域內的實體互動；網域以整數 ID 識別（例如 `domain_id = 0`）。單一應用程式可同時參與多個網域，但必須為每個網域使用各自獨立的實體。

---

## 五、QoS 政策

### 5.1 為何 QoS 是 DDS 的核心

DDS 與其他訊息中介軟體最大的差異之一，在於其豐富且細緻的服務品質（QoS，Quality of Service）控制能力。DDS 允許開發者針對資料傳遞的各個面向逐一設定行為，而不必以應用層程式碼自行實作重傳、心跳、逾時等機制[^omg-dds-14]。

### 5.2 主要 QoS 政策

| 政策 | 控制內容 |
|---|---|
| DURABILITY | 資料對「遲到」訂閱者的保留程度 |
| RELIABILITY | 盡力遞送（BEST_EFFORT）或可靠遞送（RELIABLE） |
| DEADLINE | 相鄰兩個樣本之間的最大預期週期 |
| LIVELINESS | 服務如何偵測某實體是否仍存活 |
| HISTORY | 每個實例保留多少樣本 |
| RESOURCE_LIMITS | 記憶體／資源使用上限 |
| PARTITION | 網域內的邏輯分區 |
| OWNERSHIP | 是否允許多個 DataWriter 更新同一實例 |
| OWNERSHIP_STRENGTH | EXCLUSIVE 所有權下的優先權仲裁值 |
| TIME_BASED_FILTER | 訂閱者要求的最小樣本間隔 |
| LATENCY_BUDGET | 端到端延遲的可接受提示 |
| TRANSPORT_PRIORITY | 傳輸層優先權提示 |
| DESTINATION_ORDER | 多寫入者更新同一實例時的排序方式 |
| PRESENTATION | 變更呈現給訂閱者的順序與一致性範圍 |

### 5.3 關鍵政策詳解

#### DURABILITY（持久性）

| 種類 | 說明 |
|---|---|
| VOLATILE | 丟棄過去樣本；遲到的讀取者只收到加入後才寫入的資料（讀取者預設值） |
| TRANSIENT_LOCAL | DataWriter 在本地歷史中保存樣本；只要寫入者仍在，遲到的讀取者可取得過去樣本（寫入者預設值） |
| TRANSIENT | 樣本存放於獨立於寫入者的持久化服務中；即使原始寫入者消失，遲到者仍可取得過去資料 |
| PERSISTENT | 樣本可存活於系統重啟，仰賴永久儲存 |

**相容規則**：寫入者的種類須「不低於」讀取者的種類，順序為 `VOLATILE < TRANSIENT_LOCAL < TRANSIENT < PERSISTENT`。

#### RELIABILITY（可靠性）

- **BEST_EFFORT**：不重傳遺失樣本。額外負擔低、吞吐量高，適合週期性且舊值很快被取代的感測器資料。
- **RELIABLE**：服務會重傳遺失樣本，所有樣本依序送達；`write()` 可能阻塞（受 `max_blocking_time` 限制）。

**相容規則**：寫入者的種類須不低於讀取者，`BEST_EFFORT < RELIABLE`。BEST_EFFORT 寫入者無法滿足 RELIABLE 讀取者。此外，將 RELIABILITY 設為 BEST_EFFORT 亦會強制 DURABILITY 呈現 VOLATILE 行為。

#### DEADLINE（時限）

定義相鄰兩個資料樣本間的最大預期週期。寫入者端定義應用程式最遲須在此週期內提供新樣本；讀取者端定義最遲須在此週期內收到新樣本；逾時將觸發 listener 回呼。對具鍵值的主題，此政策**逐實例**適用（例如每輛車的位置更新各自獨立計算）。**相容規則**：寫入者的週期須 ≤ 讀取者的週期。

#### LIVELINESS（存活偵測）

| 種類 | 說明 |
|---|---|
| AUTOMATIC | 只要行程與網路連線存在，服務即自動宣示存活；適合偵測遠端應用程式是否存活 |
| MANUAL_BY_PARTICIPANT | 應用程式須在該 participant 內任一實體呼叫 `assert_liveliness()`；一旦有實體宣示，同 participant 內其他實體一併視為存活 |
| MANUAL_BY_TOPIC | 最嚴格；每個 DataWriter 須個別宣示存活（明確呼叫或寫入資料） |

關鍵參數為 `lease_duration`（多久未見訊號即判定寫入者已死）與 `announcement_period`（存活公告頻率）。**相容規則**：寫入者種類須不低於讀取者，`AUTOMATIC < MANUAL_BY_PARTICIPANT < MANUAL_BY_TOPIC`；且寫入者的 `lease_duration` 須 ≤ 讀取者的 `lease_duration`。

#### HISTORY（歷史）

- **KEEP_LAST**：僅保留最新的 *N* 個樣本（`depth` 參數），最舊者被丟棄，預設 depth 為 1。
- **KEEP_ALL**：保留所有樣本直到可送達，僅受 RESOURCE_LIMITS 限制。

**一致性**：`depth` 須 ≤ RESOURCE_LIMITS 中的 `max_samples_per_instance`。

#### RESOURCE_LIMITS（資源上限）

| 參數 | 說明 | 預設值 |
|---|---|---|
| `max_samples` | 所有實例的樣本總數上限 | 5000 |
| `max_instances` | 不同實例數上限 | 10 |
| `max_samples_per_instance` | 單一實例的樣本數上限 | 400 |
| `allocated_samples` | 預先配置的樣本緩衝量 | 100 |

**一致性規則**：`max_samples` ≥ `max_samples_per_instance` × `max_instances`。

#### PARTITION（分區）

在單一網域內再行邏輯劃分。Publisher／Subscriber 可被指派一個或多個分區名稱字串；DataWriter 與 DataReader 除主題相符外，還須**共用至少一個分區名稱**才能通訊。分區名稱可使用正規表示式進行彈性匹配，空字串 `""` 亦為合法分區名稱。例如發布者分區為 `"Floor-1"` 時，僅與同樣位於 `"Floor-1"` 的訂閱者通訊。

#### OWNERSHIP（所有權）與 OWNERSHIP_STRENGTH

- **SHARED**（預設）：允許多個 DataWriter 更新同一實例，所有更新皆對讀取者可見。
- **EXCLUSIVE**：同一實例一次僅能由一個 DataWriter 擁有；擁有者為 OWNERSHIP_STRENGTH 最高者，非擁有者的變更將被丟棄。

OWNERSHIP_STRENGTH 僅在 OWNERSHIP = EXCLUSIVE 時有意義，預設值為 0，數值越高所有權越強；若兩寫入者強度相同，則以 GUID 較小者勝出。**相容規則**：寫入者與讀取者的 OWNERSHIP 種類須**完全相等**。

#### TIME_BASED_FILTER（時間濾波）

讀取者指定最小間隔 `minimum_separation`，比此更頻繁抵達的樣本會被濾除而不交付應用程式，可避免慢速消費者被淹沒。**一致性**：須與 DEADLINE 一致（DEADLINE 週期 ≥ 最小間隔）。

#### LATENCY_BUDGET（延遲預算）

關於「寫入到交付」可接受端到端延遲的提示，預設為 0（即最佳化為最低延遲）。實作可據此調整內部行為（例如批次傳送或立即傳送）。**相容規則**：寫入者的時長須 ≤ 讀取者的時長。

#### TRANSPORT_PRIORITY（傳輸優先權）

傳輸／網路層的優先權整數值（越高越優先），讓實作能在頻寬受限的網路上為重要資料優先分配頻寬。由 DDS 優先權對應到網路層優先權（如 DiffServ DSCP）的方式為實作特定。

#### DESTINATION_ORDER（目的地排序）

| 種類 | 說明 |
|---|---|
| BY_RECEPTION_TIMESTAMP | 依樣本抵達讀取者的時間排序；不同讀取者可能看到不同的最終值 |
| BY_SOURCE_TIMESTAMP | 依 DataWriter 送出樣本的時間排序；所有讀取者看到相同的最終值（一致） |

**相容規則**：寫入者種類須不低於讀取者，`BY_RECEPTION_TIMESTAMP < BY_SOURCE_TIMESTAMP`。

#### PRESENTATION（呈現）

| 參數 | 說明 |
|---|---|
| `access_scope` | 排序／一致性適用的範圍：INSTANCE、TOPIC 或 GROUP |
| `coherent_access` | 變更群組是否以原子集合方式交付 |
| `ordered_access` | 變更是否依發生順序呈現 |

`access_scope` 的三種範圍：INSTANCE 僅逐實例；TOPIC 涵蓋同一 DataWriter 的所有實例；GROUP 涵蓋同一 Publisher 內所有 DataWriter 的所有實例。**相容規則**：Publisher 的 `access_scope` 須不低於 Subscriber 的，`INSTANCE < TOPIC < GROUP`。

### 5.4 其他 QoS 政策

| 政策 | 用途 | 適用對象 |
|---|---|---|
| LIFESPAN | 資料到期時間，自動移除過期樣本 | Topic、Writer、Reader |
| DURABILITY_SERVICE | 為 TRANSIENT／PERSISTENT 持久性設定持久化服務 | Topic、Writer |
| USER_DATA | 附加於參與者、讀取者、寫入者的自訂位元組序列（如安全憑證） | Participant、Reader、Writer |
| TOPIC_DATA | 附加於主題的自訂位元組序列（如型別中介資料） | Topic |
| GROUP_DATA | 附加於 Publisher／Subscriber 的自訂位元組序列 | Publisher、Subscriber |
| ENTITY_FACTORY | 子實體建立時是否自動啟用 | Participant、Publisher、Subscriber |
| WRITER_DATA_LIFECYCLE | 寫入者取消註冊（unregister）時是否自動處置實例 | Writer |
| READER_DATA_LIFECYCLE | 寫入者消失或處置資料後是否自動清除實例資源 | Reader |

### 5.5 Request vs. Offered（RxO）匹配原則

DDS 匹配的基本原則是：**寫入者（offered）所提供的服務品質，必須至少滿足讀取者（requested）所要求的**，以確保讀取者的需求永遠被滿足。

| 政策 | 是否 RxO | 規則 |
|---|---|---|
| DURABILITY | 是 | 寫入者種類 ≥ 讀取者種類 |
| RELIABILITY | 是 | 寫入者種類 ≥ 讀取者種類 |
| DEADLINE | 是 | 寫入者週期 ≤ 讀取者週期 |
| LATENCY_BUDGET | 是 | 寫入者時長 ≤ 讀取者時長 |
| LIVELINESS | 是 | 寫入者種類 ≥ 讀取者種類；寫入者 lease_duration ≤ 讀取者 |
| DESTINATION_ORDER | 是 | 寫入者種類 ≥ 讀取者種類 |
| OWNERSHIP | 是 | 寫入者種類須**等於**讀取者種類 |
| PRESENTATION | 是 | Publisher 範圍 ≥ Subscriber 範圍 |

非 RxO 的政策（如 HISTORY、RESOURCE_LIMITS、TIME_BASED_FILTER、PARTITION、LIFESPAN）屬於本地設定，不影響匹配。

---

## 六、探索（Discovery）與端點匹配

- **探索（Discovery）**：參與者在執行期自動於網路上互相發現，無須中央仲介[^ddsfound-what]。
- **匹配（Matching）**：當 DataWriter 與 DataReader 共用相同的主題名稱、型別相容，且 QoS 政策相容時，兩者即完成匹配。
- **關聯（Association）**：匹配完成後，資料即可由 DataWriter 流向 DataReader。

匹配使用 RxO 模型：讀取者「要求」（request）特定 QoS 等級，寫入者「提供」（offer）特定 QoS 等級，唯有提供的等級不低於要求時才會匹配成功。

---

## 七、線路協定：RTPS

DDSI-RTPS 是確保**跨廠商互通**的標準線路協定：使用甲廠商實作的發布者，可與使用乙廠商實作的訂閱者通訊[^omg-rtps]。其主要特性包括[^ddsfound-what]：

- **效能導向**：為即時、高吞吐的資料交換而設計。
- **可透過 QoS 配置**：所有服務品質參數皆表達於線路（on the wire）之上。
- **容錯**：無單點故障，完全去中心化。
- **可延伸**：可隨時間支援新的傳輸與功能。
- **隨插即用**：內建參與者、端點與資料型別的動態探索。
- **傳輸無關**：可運行於 UDP/IP（多播與單播）、TCP/IP、共享記憶體、TSN 等之上。

RTPS 定義兩種主要通訊模型：**發布／訂閱協定**（由發布者傳遞資料給訂閱者）與**複合狀態傳輸（Composite State Transfer, CST）協定**（傳遞狀態資訊，用於探索）[^omg-rtps]。此協定的根源來自工業自動化，並已由 IEC 納入即時工業乙太網路套件（IEC-PAS-62030）[^ddsfound-omg]。

---

## 八、安全性：DDS-Security

DDS-Security 為 DDS 的延伸規範，定義安全性模型與服務外掛介面（Service Plugin Interface, SPI），提供[^ddsfound-omg]：

- **認證（Authentication）**：驗證參與者身分。
- **存取控制（Access Control）**：限制哪些參與者能發布／訂閱哪些主題。
- **加密（Encryption）**：保護資料內容。
- **完整性（Integrity）**：偵測竄改。

由於 DDS 系統可能部署於國防、醫療等敏感場域，安全性規範是使 DDS 得以進入高保證（high-assurance）應用的關鍵[^ddsfound-omg]。

---

## 九、主流實作與供應商

DDS 規範本身只定義介面與行為，實際產品由各廠商與開源專案實作。以下為主要實作（GitHub 星數為本研究查證時之數值，僅供量級參考）[^gh-fastdds][^gh-cyclone][^gh-opendds][^gh-opensplice][^rti][^gurum]：

| 廠商／專案 | 產品 | 授權 | GitHub 星數 | 開源 | ROS 2 |
|---|---|---|---|:---:|:---:|
| RTI | Connext DDS | 專有（商用） | 不適用（核心閉源） | 否 | 有（rmw） |
| eProsima | Fast DDS | Apache License 2.0 | 約 3.0k | 是 | 是（預設） |
| Eclipse 基金會 | Cyclone DDS | EPL-2.0／EDL-1.0 雙授權 | 約 1.4k | 是 | 是（Tier-1） |
| ADLINK／Zettascale | OpenSplice CE | Apache License 2.0 | 約 266 | 是（已棄用） | 是 |
| OCI／Twin Oaks | OpenDDS | 自訂寬鬆授權 | 約 1.5k | 是 | 否 |
| GurumNetworks | GurumDDS | 專有（商用） | 不適用 | 否 | 有（RMW） |

### 9.1 RTI Connext DDS

由美國 Real-Time Innovations（RTI）開發，產品線涵蓋 Connext Professional、Connext Drive（車用）、Connext Micro（資源受限裝置）、Connext Cert（安全認證，對應 ISO 26262、DO-178C）與 Connext TSS（符合 FACE 標準）[^rti]。核心中介軟體為專有商用授權，其 GitHub 社群（`rticommunity`）僅提供範例與工具[^rti]。RTI 為市場領導者，支援 C、C++、Java、Python、Ada、JavaScript、Lua、Go 等多種語言綁定[^rti]。

### 9.2 eProsima Fast DDS

由西班牙 eProsima 開發，是目前採用最廣的開源 DDS 實作，採 Apache License 2.0，為 ROS 2 LTS 版本的預設中介軟體，並被 FIWARE 機器人相關專案採用，支援 Linux、Windows、macOS、QNX 等平台，並符合 ROS 2 的 Quality Level 1 準則[^gh-fastdds]。

### 9.3 Eclipse Cyclone DDS

為 Eclipse 基金會的開源專案，採 EPL-2.0 與 EDL-1.0 雙授權，是 ROS 2 的 Tier-1 中介軟體，以高效能著稱，支援 DDS Security、XTypes 與 Iceoryx 共享記憶體／零複製（zero-copy）[^gh-cyclone]。Cyclone DDS 亦被視為 Vortex OpenSplice 開源使用者的後繼選擇[^gh-opensplice]。

### 9.4 ADLINK／Zettascale OpenSplice

由 ADLINK Technology（現為 Zettascale）維護，社群版採 Apache License 2.0，在 DDS 歷史上具重要地位，然而其社群版現已棄用，官方建議使用者遷移至 Cyclone DDS；商用版 Vortex OpenSplice Professional Edition 仍持續支援[^gh-opensplice]。

### 9.5 OpenDDS（OCI／Twin Oaks）

由美國 Object Computing, Inc.（OCI）主導，建構於 ACE/TAO 抽象層之上，採自訂的寬鬆開源授權（允許專有使用而無須釋出原始碼）[^gh-opendds]。支援 DDS Security 與 XTypes，並具備針對 DO-178C／LynxOS-178 的安全設定檔（Safety Profile）[^gh-opendds]。

### 9.6 GurumNetworks GurumDDS

由韓國 GurumNetworks 開發的商用 DDS 實作，符合 OMG DCPS 1.4 與 RTPS 2.2 標準；產品線包含 GurumDDS 核心、ROS 2 中介軟體（RMW）、廣域網路路由服務（RS）、閘道、XRCE 與安全模組，應用於機器人、自駕車、鐵道、能源與國防（C4I）系統[^gurum]。

### 9.7 其他「疑似但未經證實」的對象

研究過程中亦查核若干被提及為 DDS 供應商的對象，但**未能在公開資料中證實其開發或銷售 DDS 中介軟體產品**：

- **InterCOM（日本）**：為 EDI／企業通訊軟體廠商，未發現 DDS 實作產品[^intercom]。
- **MilSoft**：其網域無法解析，未能取得可靠公開資訊。
- **Kongsberg（挪威）**：為國防、航太、海事領域的科技集團，屬於 DDS 的**使用者／系統整合者**，並非 DDS 中介軟體供應商[^kongsberg]。

---

## 十、產業應用

DDS 已從早期的工業自動化根基，擴展到航太國防、車用電子、醫療、能源與機器人等多個關鍵領域。以下分類整理，並標註資料來源的性質（部分案例來自供應商 RTI 的官方網站，具有行銷性質，讀者宜留意其來源偏誤）。

```mermaid
mindmap
  root((DDS 應用領域))
    機器人
      ROS 2 底層中介軟體
      Autoware 自駕堆疊
    車用電子
      XPENG Connext Drive
      Level 4 自駕與區域架構
    航太國防
      FACE 標準 TSS
      DO-178C DAL A
      海軍艦艇與 JADC2
    航太
      NASA Artemis 發射控制
      ESA ISS 通訊
    醫療
      手術機器人
      遠端手術
    工業物聯網
      IIC 連線框架
      礦業自動化
    能源電網
      水力發電 SCADA
      風力與微電網
    飛航管制
      大型商用 ATC
```

### 10.1 機器人：ROS 2

ROS 2（Robot Operating System 2）自 2014 年設計之初即評估「自建中介軟體」與「採用 DDS」兩條路線，最終選擇 DDS，原因在於 DDS 開箱即提供探索、發布／訂閱傳輸、訊息序列化與細緻 QoS，且能消除 ROS 1 中作為單點故障的 ROS master[^ros2-design]。ROS 2 的 rclcpp／rclpy 用戶端程式庫將 DDS 抽象為簡化的 Node／Publisher／Subscriber API，進階使用者仍可直接下降到 DDS 層以追求極致效能[^ros2-design]。目前 ROS 2 的預設中介軟體包含 eProsima Fast DDS 與 Eclipse Cyclone DDS，RTI Connext 亦為部分平台的預設選項[^gh-fastdds][^gh-cyclone][^ros2-design]。

### 10.2 車用電子與自駕車

DDS 已被量產自駕車與軟體定義車輛採用：

- **XPENG Motors**：全車系採用 RTI Connext Drive 作為通訊框架，支援從 ECU 到 HPC 的統一區域架構（zonal architecture）。RTI 宣稱截至 2024 至 2025 年已有超過 200 萬輛在道路上運行其中介軟體[^rti-auto]。
- **Volkswagen**：駕駛輔助與整合安全系統以 DDS 結合雷達、LiDAR 與影像資料；V-Charge 自動代客泊車研究專案亦採用 DDS[^rti-auto]。
- **Audi**：於硬體迴路（HIL）模擬中使用 DDS，進行數百台裝置的模組化測試[^rti-auto]。
- **Indy Autonomous Challenge**（2021 年 10 月）：9 支大學隊伍駕駛改裝賽車以時速 173 英里以上競速，RTI Connext 提供連結中介軟體；RTI 宣稱透過直接使用 Connext 略過 ROS 2 中介軟體層，可將關鍵路徑延遲降低達 98%（例如 64 位元組訊息由 231 微秒降至 9 微秒）[^rti-indy]。此為供應商單方數據，宜審慎看待。
- **Autoware**：開源自駕堆疊，運行於 ROS 2（因而使用 DDS）之上[^rti-auto]。

RTI 的 Connext Drive 宣稱通過 TÜV SÜD 的 ASIL D（ISO 26262）與 ISO 21434 網路安全認證[^rti-auto]。

### 10.3 航太國防

DDS 是美國國防部開放式架構計畫的主流中介軟體標準[^rti-aerodef]。

**FACE（Future Airborne Capability Environment）**：由 The Open Group 管理的 FACE 聯盟定義軍用航空電子軟體架構標準，DDS 為其中的「傳輸服務段」（Transport Services Segment, TSS）。RTI Connext TSS 宣稱是首個取得 FACE Technical Standard Edition 3.1 符合性認證、以及首個提供 RTCA DO-178C DAL A 安全認證證據的 TSS[^rti-face]。RTI 自 2010 年起為 FACE 成員[^rti-face]。

**DO-178C 安全認證**：RTI Connext Cert 與 Connext TSS 提供 DO-178C DAL A（機載軟體最高保證等級）認證證據。General Atomics 的 MQ-9 Reaper／Predator 計畫即採用此版本[^rti-avionics]。

**美國海軍主要計畫**（依 RTI 官方敘述）[^rti-aerodef]：

- **Zumwalt DDG 1000**：Connext 協調數百台電腦、數千個應用程式與超過 1,000 萬組發布／訂閱配對。
- **Ship Self-Defense System（SSDS）**：以 DDS 傳遞即時訊息，協調高速雷達與防禦飛彈，每秒 1000 發以上。
- **LPD-17 艦艇廣域網路（SWAN）**：機械、損管、操舵、導航與任務控制皆運行於 DDS 之上。
- **Littoral Combat Ship（LCS）**：RTI 為 General Dynamics 與 Lockheed Martin 兩種構型連接各系統。

**JADC2（Joint All-Domain Command and Control）**：RTI 於 2022 年 7 月取得美國空軍 IDIQ 合約以支援 JADC2（價值最高 9.5 億美元），並於 2023 年 1 月取得 AFLCMC/XA 架構與整合處 IDIQ[^rti-jadc2]。DDS 支援 MOSA（模組化開放系統方針）[^rti-jadc2]。

其他國防案例包含 Boeing AWACS 升級、美國陸軍 Blue Force Tracker（JBC-P）、Airbus Defence and Space 的下一代管制與報告中心、IAI Avionics、Rockwell Collins 的 Networked Joint Fires，以及 Thales 的 TACTICOS 海軍作戰管理系統[^rti-aerodef]。

### 10.4 航太

- **NASA Artemis 任務**：RTI Connext 於甘迺迪太空中心的太空船指揮控制系統（SCCS）取得發射認證，在裝載與發射期間即時傳遞指令與狀態資料[^rti-aerodef]。
- **NASA 發射控制系統（LCS）**：全球最大 SCADA 系統之一（約 40 萬個控制點），首次用於 Orion 太空船的成功發射[^rti-aerodef]。
- **歐洲太空總署（ESA）**：於國際太空站（ISS）以 Connext 進行通訊與視訊，示範長距離物件控制[^rti-aerodef]。
- **CAE**：全球主要飛行模擬器製造商，其 Sim XXI 全動飛行模擬器在 IEEE-1394（FireWire）上運行 DDS[^rti-aerodef]。

### 10.5 醫療設備

- **Levita Magnetics**：其 MARS 手術機器人平台宣稱為首個採用 DDS 的 FDA 核准手術機器人平台，Connext 連結醫師控制台與機械手臂[^rti-health]。
- **Monogram Orthopaedics**：宣稱完成全球首例遠距全膝關節置換手術（距離超過 2,000 英里），使用 Connext[^rti-health]。
- **DLR（德國航太中心）**：微創機器人手術（MIRS）系統以 DDS 協調三台機器人，進行 3 kHz 閉迴路的心臟手術[^rti-health]。
- 其他包含 GE Healthcare（MRI／CT 影像）、Mevion Medical Systems（質子治療）、Physio-Control／Stryker（緊急應變設備）等[^rti-health]。

### 10.6 工業物聯網

- **Industrial Internet Consortium（IIC）**：DDS 是「工業網際網路連線框架」（IICF）的核心層，為官方 IIoT 連線參考架構[^rti-industrial]。
- **Komatsu**：以小松 14CM 連續採礦機系統使用 DDS，將即時資料送往地面以進行監控與預測性維護[^rti-industrial]。
- **Atlas Copco**：以 DDS 作為其通用礦業自動化平台的資料共享基礎，部署於所有產品線[^rti-industrial]。
- **自動移動機器人（AMR）與自動導引車（AGV）**：DDS 用於製造與倉儲場域的群體協調與車隊管理[^rti-industrial]。

### 10.7 能源與智慧電網

- **Grand Coulee Dam**（美國陸軍工兵團）：北美最大發電廠以其 SCADA 系統現代化，改用 RTI Connext 作為基礎通訊平台[^rti-energy]。
- **Siemens Wind Power**：DDS 支援風機內部快速控制與陣列間的陣風緩解，並整合預測性維護[^rti-energy]。
- **Toronto Hydro／LocalGrid**：以 DDS 進行微電網（MicroGrid）的分散式控制，連結發電、負載與儲能[^rti-energy]。
- **Duke Energy**：其分散式智慧平台使用 DDS，以對分散式能源（DER）提供精確控制[^rti-energy]。

### 10.8 飛航管制

RTI 宣稱其方案被用於運行全球各地的飛航管制系統，包含全球最大的商用飛航系統[^rti-atc]。Airbus Defence and Space 則以 Connext 建構次世代軍用管制與報告中心，整併數十個雷達來源與軍民兩用 ATC[^rti-aerodef]。

### 10.9 安全性規範的採用

DDS Security 1.1 於 2018 年 7 月由 OMG 正式採納（1.0 版為 2016 年 8 月）[^omg-ddssec]。其定義安全性模型與服務外掛介面（SPI）架構，涵蓋認證（PKI／憑證）、存取控制、加密、簽章、雜湊、日誌與資料標記等；貢獻廠商包含 RTI、ADLINK（前 PrismTech）、THALES 與 Twin Oaks[^omg-ddssec]。DDS Security 被廣泛用於國防（跨網域安全）、車用（對應 ISO 21434）與醫療（對應 FDA 網路安全要求）場域[^omg-ddssec]。

> **來源批判**：本節多數具體案例數字（如車隊規模、延遲改善幅度、專案得標金額）來自供應商 RTI 的官方網站，屬於行銷性質的一手資料，缺乏第三方獨立驗證。讀者應區分「標準本身的技術事實」與「特定廠商的應用宣稱」；若需決策依據，建議進一步查證官方合約公告或第三方報導。

---

## 十一、與其他訊息技術的比較

### 11.1 架構：仲介式 vs 無仲介式

| 技術 | 架構 | 關鍵特徵 |
|---|---|---|
| **DDS** | **無仲介（brokerless）**，完全去中心化、點對點 | 無中央仲介，透過 RTPS 線路協定互相探索，任一節點可同時身兼發布者與訂閱者[^wiki-dds] |
| **MQTT** | **仲介式** | 所有用戶端連線至中央訊息仲介，由仲介路由；沒有仲介則無法進行用戶端間通訊[^wiki-mqtt] |
| **AMQP** | **仲介式** | 生產者與消費者之間的訊息仲介處理佇列、路由與遞送保證（exchanges、queues、bindings）[^wiki-amqp] |
| **Kafka** | **仲介式**（分散式仲介叢集） | 以日誌為基礎的分散式事件儲存，訊息持久保存，以 ZooKeeper 或 KRaft 協調叢集[^wiki-kafka] |
| **Zenoh** | **無仲介**（去中心化，可選路由） | 為 IoT／邊緣設計，可全點對點運作，或由路由器／對等節點中介以擴充[^zenoh-cmp] |
| **ZeroMQ** | **無仲介** | 網路程式庫而非獨立仲介；名稱中的 "zero" 即指「零仲介」，提供多種 socket 模式[^wiki-zmq] |
| **OPC UA** | **主從式**（傳統）＋ **Pub/Sub**（Part 14 之後） | 原為服務導向主從架構，後新增 Pub/Sub，可走 UDP 多播（無仲介）或 MQTT／AMQP（仲介）[^wiki-opcua] |

**小結**：DDS、Zenoh、ZeroMQ 為無仲介式；MQTT、AMQP、Kafka 需要仲介；OPC UA 預設主從式但可選用 Pub/Sub[^wiki-dds][^wiki-mqtt][^wiki-amqp][^wiki-kafka][^wiki-zmq][^wiki-opcua][^zenoh-cmp]。

### 11.2 QoS 豐富度

| 技術 | QoS | 說明 |
|---|---|---|
| **DDS** | **20 餘種可配置政策** | 所有協定中最豐富，涵蓋 RELIABILITY、DURABILITY、DEADLINE、LIFESPAN、LATENCY_BUDGET、OWNERSHIP、RESOURCE_LIMITS、HISTORY、PARTITION、TRANSPORT_PRIORITY、TIME_BASED_FILTER 等，且逐主題協商與強制[^omg-dds-14] |
| **MQTT** | **3 級** | QoS 0（最多一次）、QoS 1（至少一次）、QoS 2（恰好一次）[^wiki-mqtt] |
| **AMQP** | **3 種遞送保證** | 最多一次、至少一次、恰好一次（連結層結算協定），另支援信用式流量控制[^wiki-amqp] |
| **Kafka** | **可配置持久性**（acks=0／1／all） | 生產者可設定確認層級，消費者自行管理 offset[^wiki-kafka] |
| **Zenoh** | **可配置** | 支援可靠與盡力遞送，具連結層可靠性與壅塞控制[^zenoh-cmp] |
| **ZeroMQ** | **極少內建 QoS** | 除所選模式外幾無內建 QoS，應用層可靠性由開發者自行負責[^wiki-zmq] |
| **OPC UA** | **豐富但與 DDS 不同** | 具工作階段管理、心跳與緩衝重取；安全設定檔亦屬其服務品質一環[^wiki-opcua] |

### 11.3 探索（Discovery）

| 技術 | 探索機制 | 說明 |
|---|---|---|
| **DDS** | **內建、自動、去中心化** | 以 RTPS 的 Simple Discovery Protocol 進行；參與者透過多播自我公告，端點自動被發現，無須 DNS 或中央註冊[^wiki-dds] |
| **MQTT** | **無** | 用戶端須事先知道仲介位址與主題名稱[^wiki-mqtt] |
| **AMQP** | **無（應用層處理）** | 須先由外部解析位址後才建立連結[^wiki-amqp] |
| **Kafka** | **用戶端向 ZooKeeper／KRaft 查詢** | 連上 bootstrap 仲介取得叢集拓撲中介資料[^wiki-kafka] |
| **Zenoh** | **內建、去中心化、scouting** | 對等節點可於網路中探索其他 Zenoh 實體[^zenoh-cmp] |
| **ZeroMQ** | **無（應用層處理）** | 開發者須明確將 socket 連線至對等位址[^wiki-zmq] |
| **OPC UA** | **Local／Global Discovery Server** | 用戶端可查詢 LDS／GDS 尋找可用伺服器，亦支援 mDNS[^wiki-opcua] |

**小結**：DDS 與 Zenoh 具備內建、自動、去中心化的探索；其餘多需預先設定位址、外部協調或獨立探索伺服器[^wiki-dds][^zenoh-cmp]。

### 11.4 即時性保證

| 技術 | 即時性 | 說明 |
|---|---|---|
| **DDS** | **最佳** | 自設計之初即為即時系統打造，提供 DEADLINE、LATENCY_BUDGET、TRANSPORT_PRIORITY 等正式 QoS，具確定性行為，廣泛用於航太、國防、自駕車與醫療[^omg-dds-14][^rti-aerodef] |
| **MQTT** | **無即時保證** | 建構於 TCP，延遲隨網路狀況變動，無時限機制[^wiki-mqtt] |
| **AMQP** | **無即時保證** | 交易導向、仲介式，佇列引入不可預測延遲[^wiki-amqp] |
| **Kafka** | **非即時（高吞吐批次導向）** | 實務上延遲低，但本質為日誌／批次導向，重點在吞吐量而非確定性[^wiki-kafka] |
| **Zenoh** | **低延遲、近即時** | 目標為次毫秒級邊緣／機器人延遲，較 DDS 輕量，但非 OMG 標準，無正式即時 QoS[^zenoh-cmp] |
| **ZeroMQ** | **低延遲但無保證** | 延遲極低、吞吐極高，但無內建即時保證[^wiki-zmq] |
| **OPC UA** | **軟即時** | 主從模式引入延遲，Pub/Sub over UDP 可改善，但通常不用於硬即時控制迴路[^wiki-opcua] |

### 11.5 何時選擇 DDS

**適合選擇 DDS 的情境**[^wiki-dds][^omg-dds-14]：

1. **需要硬即時或確定性資料遞送**：航太、國防、自駕車、機器人、醫療等安全關鍵系統。
2. **需要去中心化／點對點通訊**：不希望存在單點故障，節點可自由加入與離開。
3. **需要內建自動探索**：以多播自動發現發布者、訂閱者與其資料型別，零設定。
4. **需要細緻的資料中心式 QoS**：逐主題設定可靠性、持久性、時限、所有權與延遲政策。
5. **需要對「資料本身」建模**：DDS 以資料為中心而非以訊息為中心，具豐富型別系統。
6. **動態系統**：參與者頻繁進出的情境（如自駕車隊）。

**不適合選擇 DDS 的情境**（應改用替代方案）：

| 替代方案 | 適用時機 |
|---|---|
| **MQTT** | 資源受限的 IoT 裝置、低頻寬、極小協定負擔、雲端連接的感測網路[^wiki-mqtt] |
| **AMQP** | 需要企業級訊息佇列與複雜路由（topic exchange、headers、bindings）的金融或企業整合場景[^wiki-amqp] |
| **Kafka** | 需要可重播的持久事件串流、日誌儲存或串流處理（Kafka Streams），如資料管線、事件溯源與分析工作負載[^wiki-kafka] |
| **Zenoh** | 想要比 DDS 更輕量、更易部署、內建儲存與查詢、支援更多傳輸（TCP、UDP、QUIC、藍牙）的邊緣／IoT 方案[^zenoh-cmp] |
| **ZeroMQ** | 需要輕量的 socket 程式庫，於微服務架構中自建訊息模式，追求最大控制權與最少內建功能[^wiki-zmq] |
| **OPC UA** | 工業自動化／製造，需要 PLC、感測器、致動器與 SCADA 的標準化資訊模型，為 Industry 4.0 事實標準[^wiki-opcua] |

---

## 十二、優點與限制

### 12.1 優點

- **去中心化**：無仲介、無單點故障，具容錯性[^ddsfound-what]。
- **細緻 QoS**：20 餘種政策可精準控制可靠性、時限、持久性與資源使用[^omg-dds-14]。
- **標準互通**：RTPS 線路協定確保跨廠商互通，避免供應商鎖定[^omg-rtps]。
- **隨插即用探索**：執行期自動發現端點，免除手動設定[^ddsfound-what]。
- **可擴充性**：可從微控制器延伸到雲端[^ddsfound-what]。
- **內建安全**：DDS-Security 提供認證、存取控制、加密與完整性[^ddsfound-omg]。

### 12.2 限制與注意事項

- **學習曲線陡峭**：QoS 政策繁多且相互牽連（如 RxO 相容規則、一致性限制），設定錯誤容易導致端點無法匹配。
- **規範繁多**：核心規範加上 XTypes、Security、RPC 等延伸規範，整體理解成本高[^ddsfound-omg]。
- **開源與商用落差**：部分廠商核心產品為專有商用（如 RTI Connext、GurumDDS），開源選項雖多但需自行評估支援與認證需求[^rti][^gurum]。

---

## 十三、結論

DDS 由 OMG 制定，自 2001 年起步、2004 年發布 1.0 版，現行核心規範為 1.4（2015 年）搭配 RTPS 2.5（2022 年）線路協定[^omg-dds][^omg-rtps]。其核心價值在於以「全域資料空間」抽象搭配去中心化發布／訂閱與豐富 QoS，滿足即時、可靠、可擴充且安全的資料交換需求[^ddsfound-what]。在有 RTI Connext、Fast DDS、Cyclone DDS、OpenDDS 與 GurumDDS 等多元實作，並被 ROS 2 等大型生態系採用之下，DDS 已成為航太國防、車用、能源、醫療與機器人等關鍵領域的重要通訊基礎[^gh-fastdds][^gh-cyclone][^ddsfound-who]。

---

## 參考文獻

[^ddsfound-what]: DDS Foundation. (n.d.). *What is DDS?* Retrieved 2026-11-27, from https://www.dds-foundation.org/what-is-dds-3/
[^ddsfound-omg]: DDS Foundation. (n.d.). *OMG DDS standard*. Retrieved 2026-11-27, from https://www.dds-foundation.org/omg-dds-standard/
[^ddsfound-who]: DDS Foundation. (n.d.). *Who is using DDS?* Retrieved 2026-11-27, from https://www.dds-foundation.org/who-is-using-dds-2/
[^wiki-dds]: Wikipedia. (n.d.). *Data Distribution Service*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Data_Distribution_Service
[^omg-dds]: Object Management Group. (n.d.). *Data Distribution Service (DDS), Version 1.4*. Retrieved 2026-11-27, from https://www.omg.org/spec/DDS/
[^omg-dds-14]: Object Management Group. (2015, March). *Data Distribution Service (DDS), Version 1.4*. Retrieved 2026-11-27, from https://www.omg.org/spec/DDS/1.4/
[^omg-rtps]: Object Management Group. (n.d.). *DDS Interoperability Wire Protocol (DDSI-RTPS), Version 2.5*. Retrieved 2026-11-27, from https://www.omg.org/spec/DDSI-RTPS/
[^rti]: Real-Time Innovations. (n.d.). *DDS standard and Connext DDS*. Retrieved 2026-11-27, from https://www.rti.com/products/dds-standard
[^gh-fastdds]: eProsima. (n.d.). *Fast-DDS* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/eProsima/Fast-DDS
[^gh-cyclone]: Eclipse Foundation. (n.d.). *cyclonedds* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/eclipse-cyclonedds/cyclonedds
[^gh-opendds]: Object Computing, Inc. (n.d.). *OpenDDS* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/OpenDDS/OpenDDS
[^gh-opensplice]: ADLINK Technology. (n.d.). *OpenSplice* [Computer software]. GitHub. Retrieved 2026-11-27, from https://github.com/ADLINK-IST/opensplice
[^gurum]: GurumNetworks. (n.d.). *GurumDDS*. Retrieved 2026-11-27, from https://gurum.cc
[^intercom]: Intercom, Inc. (n.d.). *Corporate website*. Retrieved 2026-11-27, from https://www.intercom.co.jp
[^kongsberg]: Kongsberg Gruppen. (n.d.). *Corporate website*. Retrieved 2026-11-27, from https://www.kongsberg.com
