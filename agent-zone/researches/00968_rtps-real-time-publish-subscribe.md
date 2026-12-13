# RTPS (Real-Time Publish-Subscribe) 協定介紹

## 摘要

RTPS（Real-Time Publish-Subscribe，即時發布訂閱）是一套由物件管理組織（OMG, Object Management Group）制定的網路傳輸層（wire protocol）標準，正式名稱為 **DDS Interoperability Wire Protocol（DDSI-RTPS，DDS 互通傳輸協定）**[^omg25]。它的核心目的是確保不同廠商實作的 DDS（Data Distribution Service，資料分散式服務）中介軟體之間能夠互相溝通[^omg25][^wiki-dds]。本報告說明 RTPS 的定義、歷史、與 DDS 的關係、封包結構、探索（discovery）機制、可靠性設計，以及其在 ROS 2 等領域的應用。

---

## 1. 什麼是 RTPS

RTPS 是一套網路協定，定義資料在網路上應如何被格式化與交換[^zettascale]。它與 DDS 的關係如下：

- **DDS**：定義高階應用程式介面（API）、資料模型與 QoS（Quality of Service，服務品質）語意[^wiki-dds]。
- **RTPS（DDSI）**：定義資料實際如何在網路上傳輸，也就是「傳輸格式（wire format）」[^zettascale]。

RTPS 被設計為可在不可靠的傳輸層（主要為 UDP/IP）上運作，並同時支援單播（unicast）與多播（multicast）模式[^zettascale]。由於 OMG 標準本身常被稱為 DDSI，而其所使用的協定稱為 RTPS，兩者在實務上有時會互換使用[^zettascale]。

> 註：RTPS 的完整名稱是「The Real-time Publish-Subscribe Wire Protocol — DDS Interoperability Wire Protocol Specification」[^zettascale]。

---

## 2. 歷史與標準化

RTPS 最初由美商 **Real-Time Innovations, Inc.（RTI）** 開發，作為其 NDDS（Network Data Distribution Service）產品所用的私有傳輸協定[^wiki-dds]。此協定源自工業自動化領域，並曾被國際電工委員會（IEC）納入即時工業乙太網路套件（IEC-PAS-62030）[^wiki-dds]。約在 2002 年，OMG 開始將 RTPS 標準化，作為 DDS 的互通傳輸協定[^wiki-dds]。

OMG 正式採納的版本與日期如下[^omg25]：

| 版本 | 採納日期 | 文件編號 |
|------|----------|----------|
| 2.0  | 2008 年 4 月 | formal/08-04-09[^omg20] |
| 2.1  | 2010 年 11 月 | formal/10-11-01[^omg21] |
| 2.2  | 2014 年 9 月 | formal/14-09-01[^omg22] |
| 2.3  | 2019 年 5 月 | formal/19-04-03[^omg23] |
| 2.5  | 2022 年 4 月 | formal/22-04-01[^omg25] |

值得注意的是，OMG 的版本歷史表中**並不存在正式的 2.4 版**，版本編號直接從 2.3 跳至 2.5[^omg25]。目前的正式最新版本為 **2.5**，於 2022 年 4 月採納，貢獻者包含 RTI、eProsima、Kongsberg、MITRE、Twin Oaks Computing、OCI 等多家廠商[^omg25]。

早在 2009 年 3 月，已有三家廠商透過實作 RTPS 2.1 進行跨廠商的 DDS 互通示範，內容涵蓋探索、QoS 匹配，以及在 Windows 與 Linux 上的單播與多播通訊[^wiki-dds]。

---

## 3. RTPS 與 DDS、OMG 的關係

| 層級 | 說明 | 標準 |
|------|------|------|
| **DDS API** | 高階應用介面：`DomainParticipant`、`DataWriter`、`DataReader`、QoS 政策 | OMG DDS 1.4[^omg-dds14] |
| **RTPS（DDSI）** | 傳輸協定：二進位訊息格式、探索、可靠性機制 | OMG DDSI-RTPS 2.5[^omg25] |
| **傳輸層** | 通常為 UDP/IP，亦可為 TCP、共享記憶體等 | — |

DDS 採用**資料中心發布訂閱（data-centric publish-subscribe, DCPS）**模型：發布者建立具名主題（topic）並發布樣本（sample），訂閱者宣告對某主題的興趣後，DDS 便自動遞送資料[^wiki-dds]。應用程式之間彼此「解耦」——發布者不需知道訂閱者的存在或位置[^wiki-dds]。

若沒有 RTPS 這層互通協定，各家 DDS 實作將各自使用私有傳輸格式，導致無法跨廠商溝通[^zettascale]。OMG 對其定位的官方敘述為：「本規格定義了一套 DDS 的互通傳輸協定。其目的與範疇在於確保基於不同廠商 DDS 實作的應用程式能夠互通。」[^omg25]

```mermaid
graph TD
    A["應用程式 (Application)"] --> B["DDS API / DCPS<br/>DomainParticipant、DataWriter、DataReader、QoS"]
    B --> C["RTPS (DDSI)<br/>傳輸格式、探索、可靠性"]
    C --> D["傳輸層<br/>UDP / TCP / 共享記憶體"]
```

---

## 4. RTPS 規格架構（四大模組）

RTPS 規格在結構上分為四個模組[^eprosima-wp]：

1. **Structure Module（結構模組）**：定義通訊端點（Participant、Writer、Reader）及其與 DDS 實體的對應關係。
2. **Message Module（訊息模組）**：定義二進位訊息格式（標頭與子訊息）。
3. **Behavior Module（行為模組）**：定義合法的訊息交換與狀態機轉換。
4. **Discovery Module（探索模組）**：定義 Participant 與 Endpoint 如何自動互相發現。

一個 RTPS Domain 的階層結構如下[^eprosima-wp]：

```mermaid
graph TD
    Dom["RTPS Domain"] --> P["DomainParticipant"]
    P --> W["Writer<br/>(對應 DDS DataWriter)"]
    P --> R["Reader<br/>(對應 DDS DataReader)"]
    W --> WHC["HistoryCache<br/>(儲存待送出的 CacheChange)"]
    R --> RHC["HistoryCache<br/>(儲存收到的 CacheChange)"]
```

Writer 透過將 **CacheChange**（資料樣本）加入其歷史快取（HistoryCache）來發布資料，再傳送給相符的 Reader；Reader 收到資料後放入自身的 HistoryCache，並通知上層 DDS 應用[^eprosima-wp]。HistoryCache 是 RTPS 與 DDS 之間的介面[^eprosima-wp]。

---

## 5. 傳輸格式（Wire Protocol / 封包結構）

一則 RTPS 訊息由**固定大小的標頭（header）**加上零或多個**子訊息（submessage）**組成[^rti-wireshark]。

### 5.1 RTPS 標頭

| 欄位 | 大小 | 說明 |
|------|------|------|
| `RTPS` 字面值 | 4 位元組 | ASCII "RTPS"（0x52 0x54 0x50 0x53） |
| 協定版本 | 2 位元組 | 主版本與次版本編號 |
| Vendor ID | 2 位元組 | 標識實作廠商（例如 0x0101 = RTI、0x015F = eProsima） |
| GUID Prefix | 12 位元組 | 發送 Participant 的全域唯一識別前綴 |

完整的 GUID 由 12 位元組的 **GUID Prefix**（含主機 ID、應用 ID、實例 ID）加上 4 位元組的 **EntityId** 組成[^rti-wireshark]。

### 5.2 子訊息結構

每個子訊息開頭為 4 位元組的通用標頭[^rti-wireshark]：

| 欄位 | 大小 | 說明 |
|------|------|------|
| `submessageId` | 1 位元組 | 子訊息類型識別碼 |
| `flags` | 1 位元組 | 第 0 位（E）表位元組序（1 = little-endian，0 = big-endian） |
| `submessageLength` | 2 位元組 | 子訊息主體長度（`octetsToNextHeader`） |

`submessageLength`（又稱 `octetsToNextHeader`）讓接收端能**跳過不認識的子訊息**，藉此保有向前相容性與可擴充性[^rti-wireshark]。

### 5.3 子訊息類型（標準 ID）

| ID（十六進位） | 名稱 | 用途 |
|----------------|------|------|
| 0x00 | HEADER_EXTENSION | 擴充標頭（訊息長度、時間戳、檢查碼等），自 2.5 起[^rti-wireshark] |
| 0x01 | PAD | 記憶體對齊用的填充，無語意[^rti-wireshark] |
| 0x06 | ACKNACK | Reader 對 Writer 的正／負確認，含遺漏序號位元圖[^rti-wireshark] |
| 0x07 | HEARTBEAT | Writer 宣告可用的序號範圍[^rti-wireshark] |
| 0x08 | GAP | 告知 Reader 特定序號永不會送出[^rti-wireshark] |
| 0x09 | INFO_TS | 為後續子訊息提供來源時間戳[^rti-wireshark] |
| 0x0E | INFO_DST | 將後續子訊息導向特定 Participant[^rti-wireshark] |
| 0x12 | NACK_FRAG | Reader 要求特定的遺漏資料片段[^rti-wireshark] |
| 0x13 | HEARTBEAT_FRAG | Writer 宣告可用的片段範圍[^rti-wireshark] |
| 0x15 | DATA | 承載應用資料（序列化後的樣本或探索流量）[^rti-wireshark] |
| 0x16 | DATA_FRAG | 承載大型資料物件的片段[^rti-wireshark] |
| 0x30 | SEC_BODY | 包裹已加密／認證的子訊息[^rti-wireshark] |
| 0x31 | SEC_PREFIX | 單一安全子訊息的前綴（指定加密種類）[^rti-wireshark] |
| 0x32 | SEC_POSTFIX | 單一安全子訊息的尾綴（認證標籤）[^rti-wireshark] |
| 0x33 | SRTPS_PREFIX | 一串安全子訊息的前綴[^rti-wireshark] |
| 0x34 | SRTPS_POSTFIX | 一串安全子訊息的認證尾綴[^rti-wireshark] |

安全相關子訊息（SEC_*、SRTPS_*）自 RTPS 2.3 起納入標準，支援 AES-GCM 等加密與認證[^omg23]。

---

## 6. 探索機制（Discovery）

RTPS 定義一套兩層的探索協定，其中 **Simple Discovery Protocol（SDP，簡易探索協定）** 為所有相容實作必支援[^rti-discovery][^fastdds-simple]。

### 6.1 SPDP（Simple Participant Discovery Protocol）

**目的**：讓各 DomainParticipant 發現彼此的存在[^rti-spdp]。

- 每個 Participant 週期性地發送 **DATA 子訊息**，內容包含其識別（GUID）、傳輸定位點（IP:port）、QoS 設定，於最佳努力（best-effort）傳輸上送出（通常為多播）[^rti-spdp]。
- 每個 Participant 監聽兩個已知的**中繼資料（metatraffic）埠**：一個多播埠接收未知 Participant 的宣告，一個單播埠供定向通訊[^fastdds-simple]。
- **預設埠計算**[^fastdds-simple]：
  - 多播中繼埠：`7400 + 250 × domainID`
  - 單播中繼埠：`7400 + 250 × domainID + 10 + 2 × participantID`
- **存活性（Liveliness）**：透過週期性宣告維持；若超過租約期（lease duration）未收到公告，則視對方已離線[^rti-spdp]。
- **初始宣告**：啟動時預設以 100 毫秒間隔連送 5 次，以提升不可靠網路下的探索可靠性[^rti-spdp][^fastdds-simple]。

### 6.2 SEDP（Simple Endpoint Discovery Protocol）

**目的**：在兩個 Participant 互相發現後，交換各自**端點**（DataWriter、DataReader）的資訊[^rti-discovery]。

- 每個 Participant 內建四個**內建端點（built-in endpoints）**[^rti-discovery]：
  - `BUILTIN_PUBLICATIONS_WRITER`／`BUILTIN_PUBLICATIONS_READER` — 交換 DataWriter 資訊
  - `BUILTIN_SUBSCRIPTIONS_WRITER`／`BUILTIN_SUBSCRIPTIONS_READER` — 交換 DataReader 資訊
- SEDP 使用**可靠（reliable）**傳輸，與 SPDP 的最佳努力不同[^rti-discovery]。
- **匹配（matching）**：端點依主題名稱、資料型別相容性，以及 QoS 相容性（如 Reliability、Partition、Durability）進行配對[^rti-discovery]。

### 6.3 探索訊息流程（簡化）

```mermaid
sequenceDiagram
    participant A as Participant A
    participant B as Participant B
    A->>B: DATA(p) [multicast] — SPDP 自我宣告
    B->>A: DATA(p) [multicast] — SPDP 自我宣告
    A->>B: DATA(w) [unicast] — SEDP 送出 DataWriter 資訊
    A->>B: DATA(r) [unicast] — SEDP 送出 DataReader 資訊
    B->>A: DATA(w) [unicast] — SEDP 送出 DataWriter 資訊
    B->>A: DATA(r) [unicast] — SEDP 送出 DataReader 資訊
    A->>B: DATA（使用者資料）— 應用層通訊開始
```

在 Wireshark 中，這些探索訊息會標記為 `DATA(p)`（Participant 宣告）、`DATA(w)`（發布端）、`DATA(r)`（訂閱端）等[^rti-wireshark]。

### 6.4 靜態探索（Static Discovery）

另一種模式仍使用 SPDP，但藉由預先配置所有端點資訊（IP、埠、主題、型別）來略過 SEDP；當網路不支援多播時特別有用[^fastdds-simple]。

---

## 7. 可靠性與 QoS 機制

### 7.1 可靠傳輸（選擇性重傳 ARQ）

RTPS 在不可靠的 UDP 之上實作**選擇性重傳自動重複請求（selective-repeat ARQ）**[^rti-reliable]：

1. Writer 為每個樣本賦予遞增的**序號（sequence number）**[^rti-reliable]。
2. **DATA** 訊息承載資料與其序號[^rti-reliable]。
3. Writer 週期性送出 **HEARTBEAT**，宣告可用序號範圍（例如 `HB(1-6)`）[^rti-reliable]。
4. Reader 以 **ACKNACK** 回應，用位元圖指出已收到（ACK）與遺漏（NACK）的序號[^rti-reliable]。
5. Writer 重傳被 NACK 的資料；已被確認的資料則從傳送佇列中移除[^rti-reliable]。

此機制同時支援**推送模式（push mode）**（Writer 主動送資料與心跳）與**拉取模式（pull mode）**（Reader 主動透過 NACK 索取）[^rti-reliable]。

### 7.2 分片（Fragmentation）

當資料物件超過傳輸層的 MTU 時[^rti-wireshark]：

- **DATA_FRAG**：將資料切成帶有片段序號的碎片。
- **HEARTBEAT_FRAG**：宣告可用的片段範圍。
- **NACK_FRAG**：Reader 要求特定遺漏片段（僅做負向確認，與 ACKNACK 兼做正負確認不同）。
- 所有碎片收齊後，重組為一般 DATA 子訊息。

### 7.3 主要 QoS 政策

| QoS 政策 | 說明 |
|----------|------|
| Reliability | 每條資料流可為 BEST_EFFORT 或 RELIABLE[^rti-reliable] |
| Durability | VOLATILE、TRANSIENT_LOCAL、TRANSIENT、PERSISTENT，控制晚期加入訂閱者的資料可得性[^wiki-dds] |
| Deadline | 預期更新週期；逾時觸發事件[^wiki-dds] |
| Latency Budget | 可接受的端對端延遲[^wiki-dds] |
| Liveliness | 監控 Participant／Publisher 是否存活[^wiki-dds] |
| History | KEEP_LAST（深度 N）或 KEEP_ALL[^wiki-dds] |
| Ownership | SHARED 或 EXCLUSIVE，控制由哪個 Publisher「擁有」某實例[^wiki-dds] |
| Partition | 對 Domain 做邏輯分割[^rti-discovery] |

---

## 8. 互通性（Interoperability）

DDSI-RTPS 的首要目標是跨廠商互通[^omg25]。其設計原則包含[^omg25]：

- **隨插即用**：無需手動設定即可自動探索。
- **可擴充**：子訊息採「ID + 長度 + 內容」結構，未知類型可安全略過。
- **CDR 編碼**：採用 OMG 的 Common Data Representation 進行平台無關的序列化。
- **模組化**：簡易設備可僅實作子集仍能參與。
- **容錯**：無單點故障。

### OMG 互通性測試套件

OMG 維護一套開源互通性驗證套件（GitHub 專案 `omg-dds/dds-rtps`），測試跨廠商的探索、主題／QoS 匹配、資料傳輸等情境[^omg-testsuite]。參與廠商包括 RTI（Connext DDS）、ADLINK（OpenSplice、CycloneDDS）、Twin Oaks Computing（CoreDX DDS）、Kongsberg（InterComm DDS）、eProsima（Fast DDS）、OCI 等[^omg-testsuite]。測試報告公布於 `omg-dds.github.io/dds-rtps/`[^omg-testsuite]。

---

## 9. 應用領域

RTPS／DDS 被用作多種即時系統的底層傳輸協定，包括[^wiki-dds]：

- **ROS 2（Robot Operating System 2）**：以 DDS／RTPS 作為預設中介軟體[^ros2-why]。
- **自駕車**：感測器融合與控制迴路。
- **航太與國防**：雷達、任務電腦、模擬系統。
- **工業自動化**：IEC-PAS-62030。
- **醫療裝置**：病人監測、輸液幫浦。
- **智慧電網與能源管理**。

ROS 2 之所以選擇 DDS，是為了克服 ROS 1 的種種限制，例如僅支援單一機器人、需仰賴工作站等級硬體、缺乏即時保證、需要良好網路環境，以及過度依賴自製程式碼等問題[^ros2-why]。

---

## 10. 小結

RTPS（DDSI-RTPS）是 DDS 生態系中負責「網路上實際傳輸」的互通傳輸協定，由 OMG 標準化，最新正式版本為 2.5（2022 年 4 月）[^omg25]。它具備以下特點：

- **解耦架構**：發布者與訂閱者不直接互指，而是透過主題溝通[^wiki-dds]。
- **自動探索**：SPDP + SEDP 提供隨插即用能力[^rti-discovery]。
- **豐富 QoS**：可在每條資料流層級設定可靠性、持久性、期限與排序[^wiki-dds]。
- **高效傳輸**：子訊息可綑綁於單一 UDP 資料包中，並支援多播[^rti-wireshark]。
- **標準化安全**：自 2.3 起提供 AES-GCM 加密、認證與完整性保護[^omg23]。

---

## 參考文獻

[^omg25]: Object Management Group. (2022, April). *DDSI-RTPS Version 2.5*. Retrieved 2026-12-13, from https://www.omg.org/spec/DDSI-RTPS/2.5/About-DDSI-RTPS
[^omg23]: Object Management Group. (2019, May). *DDSI-RTPS Version 2.3*. Retrieved 2026-12-13, from https://www.omg.org/spec/DDSI-RTPS/2.3/About-DDSI-RTPS
[^omg22]: Object Management Group. (2014, September). *DDSI-RTPS Version 2.2*. Retrieved 2026-12-13, from https://www.omg.org/spec/DDSI-RTPS/2.2/About-DDSI-RTPS
[^omg21]: Object Management Group. (2010, November). *DDSI-RTPS Version 2.1*. Retrieved 2026-12-13, from https://www.omg.org/spec/DDSI-RTPS/2.1/About-DDSI-RTPS
[^omg20]: Object Management Group. (2008, April). *DDSI-RTPS Version 2.0*. Retrieved 2026-12-13, from https://www.omg.org/spec/DDSI-RTPS/2.0/About-DDSI-RTPS
[^omg-dds14]: Object Management Group. (2015, April). *DDS Version 1.4*. Retrieved 2026-12-13, from https://www.omg.org/spec/DDS/1.4/About-DDS
[^wiki-dds]: Wikipedia. (n.d.). *Data Distribution Service*. Retrieved 2026-12-13, from https://en.wikipedia.org/wiki/Data_Distribution_Service
[^zettascale]: ZettaScale Technology. (n.d.). *What is RTPS and DDSI?*. Retrieved 2026-12-13, from https://kbase.zettascale.tech/article/what-is-rtps-and-ddsi/
[^eprosima-wp]: eProsima. (n.d.). *RTPS (Real-Time Publish-Subscribe) whitepaper*. Retrieved 2026-12-13, from https://www.eprosima.com/developer-resources/whitepapers/rtps
[^rti-wireshark]: Real-Time Innovations, Inc. (n.d.). *Understanding the RTPS protocol*. Retrieved 2026-12-13, from https://community.rti.com/static/documentation/wireshark/current/doc/understanding_rtps.html
[^rti-reliable]: Real-Time Innovations, Inc. (n.d.). *Overview of the reliable protocol*. Retrieved 2026-12-13, from https://community.rti.com/static/documentation/connext-dds/current/doc/manuals/connext_dds_professional/users_manual/users_manual/Overview_of_the_Reliable_Protocol.htm
[^rti-discovery]: Real-Time Innovations, Inc. (n.d.). *Discovery overview*. Retrieved 2026-12-13, from https://community.rti.com/static/documentation/connext-dds/current/doc/manuals/connext_dds_professional/users_manual/users_manual/Discovery.htm
[^rti-spdp]: Real-Time Innovations, Inc. (n.d.). *Simple Participant Discovery Protocol*. Retrieved 2026-12-13, from https://community.rti.com/static/documentation/connext-dds/current/doc/manuals/connext_dds_professional/users_manual/users_manual/Simple_Participant_Discovery.htm
[^fastdds-simple]: eProsima. (n.d.). *Simple Discovery*. In *Fast DDS documentation*. Retrieved 2026-12-13, from https://fast-dds.docs.eprosima.com/en/latest/fastdds/discovery/simple.html
[^omg-testsuite]: Object Management Group. (n.d.). *DDS-RTPS interoperability testsuite* [Computer software]. Retrieved 2026-12-13, from https://github.com/omg-dds/dds-rtps
[^ros2-why]: Open Robotics. (n.d.). *Why ROS 2?*. Retrieved 2026-12-13, from https://design.ros2.org/articles/why_ros2.html
