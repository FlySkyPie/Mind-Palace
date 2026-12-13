# JBOD 現場更換與更新作業：標準作業程序（SOP）、人因工程與設計考量

## 摘要

本報告探討企業級儲存環境中 JBOD（Just a Bunch Of Disks，直譯為「一堆磁碟」）在現場（field）的實務更換與更新流程。內容涵蓋 JBOD 的架構定位、常見外形與連線拓樸、硬碟熱插拔更換與容量擴充的標準作業程序（Standard Operating Procedure, SOP）、控制器層與軟體層（mdadm、ZFS、Ceph 等）兩套並行的作業程序、擴充的反向操作（縮減／移除容量）在各系統的支援情形、診斷與退貨授權（Return Merchandise Authorization, RMA）流程，以及支撐這些流程的人因工程（human factors）與機櫃實體設計考量，包括硬碟托架卡榫、免工具維修、發光二極體（Light-Emitting Diode, LED）指示與顏色編碼、線材管理臂（Cable Management Arm, CMA）、機櫃標準、搬運重量限制、靜電防護、空白面板與安全鎖具。報告以官方文件、標準規範與實際站點可靠性工程師（Site Reliability Engineer, SRE）的操作手冊（runbook）為依據，並在最後對來源進行批判性反思。全文使用之縮寫另彙整於下節對照表。

---

## 縮寫對照表

為使本報告成為可獨立閱讀的文件，以下彙整全文使用的縮寫與專有名詞。儲存、硬體與軟體工具類如表 1，維運流程與角色類如表 2，標準與規範類如表 3，度量單位如表 4。

**表 1：儲存、硬體與軟體工具名稱**

| 縮寫 | 全稱（英文） | 中文說明 |
|------|-------------|---------|
| JBOD | Just a Bunch Of Disks | 一堆磁碟；僅提供硬碟插槽而不做硬體 RAID 的機櫃架構 |
| JBOF | Just a Bunch of Flash | 全快閃版 JBOD，以 PCIe 交換器取代 SAS 擴充器 |
| RAID | Redundant Array of Independent Disks | 獨立磁碟冗餘陣列 |
| ADG | Advanced Data Guarding | 進階資料防護；NetApp 對 RAID 6 的稱法，可容許兩顆硬碟同時故障 |
| HBA | Host Bus Adapter | 主機匯流排介面卡；讓主機連接外部儲存裝置的介面卡 |
| LUN | Logical Unit Number | 邏輯單元編號；控制器呈現給主機的虛擬磁碟 |
| IOM | I/O Module | 輸入／輸出模組，JBOD 上負責與主機通訊的控制器模組 |
| HCI | Hyper-Converged Infrastructure | 超融合基礎架構；運算與儲存整合於同一節點 |
| SAS | Serial Attached SCSI | 序列式 SCSI（Small Computer System Interface，小型電腦系統介面）；企業級硬碟與擴充機櫃常用的傳輸介面 |
| SATA | Serial ATA | 序列式 ATA；消費級與低階儲存常用的傳輸介面 |
| NVMe | Non-Volatile Memory Express | 非揮發性記憶體 Express；為固態硬碟設計的高速協定 |
| PCIe | Peripheral Component Interconnect Express | 週邊元件互連 Express；主機內部高速匯流排 |
| SCSI | Small Computer System Interface | 小型電腦系統介面；一套用於儲存裝置的指令集標準 |
| ATA | AT Attachment | 早期硬碟介面標準，SATA 為其序列版本 |
| LFF | Large Form Factor | 大型外形；3.5 吋硬碟 |
| SFF | Small Form Factor | 小型外形；2.5 吋硬碟 |
| HDD | Hard Disk Drive | 硬碟機（機械式磁碟） |
| SSD | Solid-State Drive | 固態硬碟 |
| SED | Self-Encrypting Drive | 自我加密硬碟 |
| URE | Unrecoverable Read Error | 不可復原讀取錯誤；俗稱潛在磁區錯誤 |
| SMART | Self-Monitoring, Analysis and Reporting Technology | 硬碟自我監控分析與回報技術 |
| SES | SCSI Enclosure Services | SCSI 機箱服務；標準化的機箱狀態／指示燈協定 |
| OSD | Object Storage Daemon | 物件儲存守護程序；Ceph 中管理單一硬碟的程序 |
| vdev | virtual device | 虛擬裝置；ZFS 中由一或多顆硬碟組成的底層單元 |
| CRUSH | Controlled Replication Under Scalable Hashing | Ceph 的資料分佈演算法 |
| PG | Placement Group | 放置群組；Ceph 中物件所屬的邏輯分組 |
| LVM | Logical Volume Manager | 邏輯磁碟區管理員 |
| PV | Physical Volume | 實體磁碟區；LVM 管理的底層裝置 |
| OCE | Online Capacity Expansion | 線上容量擴充 |
| CMA | Cable Management Arm | 線材管理臂 |
| bay | drive bay | 硬碟槽；機櫃中安裝單顆硬碟的位置 |
| stripe | stripe | 條帶；RAID 中橫跨多顆硬碟的資料分割單位 |
| patrol read | patrol read | 巡邏讀取；背景主動掃描硬碟所有磁區以提早發現壞軌 |
| scrub | scrub | 洗刷；ZFS／Ceph 中與 patrol read 等效的背景資料驗證機制 |
| resilver | resilver | 重新同步；ZFS 中重建或更換硬碟後同步資料的過程 |
| rebalance | rebalance | 重平衡；NetApp 磁碟池中將資料重新平均分佈至硬碟的程序 |
| copyback | copyback | 複製回寫；將熱備援上的資料複製回新更換硬碟的程序 |
| rebuild / reconstruction | rebuild / reconstruction | 重建；以同位元或鏡像資料在新硬碟上還原資料的過程 |
| backfill | backfill | 回填；Ceph 將資料重新複寫到其他 OSD 的過程 |
| degraded | degraded | 降級；陣列失去冗餘但仍在運作的狀態 |
| optimal | optimal | 最佳；陣列所有成員健康且具完整冗餘的狀態 |
| recovery | recovery | 復原；分散式儲存（如 Ceph）在故障後重新達到資料完整的過程 |
| ORLM | Online RAID Level Migration | 線上 RAID 層級遷移；不停機變更 RAID 層級的操作 |
| detach | detach | 分離；自 ZFS 鏡像中移除單一成員裝置的操作 |
| dRAID | distributed RAID | ZFS 的分散式 RAID 模式，具備內建備援與快速重建特性 |
| ashift | ashift | ZFS 中設定的磁區大小指數（2 的冪次，如 ashift=12 即 4 KiB） |
| cephadm | cephadm | Ceph 官方的部署與管理工具，以容器方式執行各服務 |
| OSD flag | OSD flag | Ceph 的叢集層級旗標（如 noout、nobackfill），用於暫停自動資料操作 |
| ZFS | Zettabyte File System | 具完整性驗證的開源檔案系統，常搭配 JBOD 直通硬碟使用（原始名稱即為 ZFS） |
| Ceph | Ceph Storage | 開源分散式物件／區塊／檔案儲存系統 |
| mdadm | multiple-device admin | 管理 Linux 軟體 RAID 的工具 |
| ONTAP | ONTAP | NetApp 的儲存作業系統 |
| SANtricity | NetApp SANtricity | NetApp（原 LSI）E-Series 的儲存管理軟體 |
| MegaRAID | Broadcom MegaRAID | Broadcom（原 LSI）的 RAID 控制器產品線 |
| StorCLI | Storage Command-Line Interface | Broadcom MegaRAID 的命令列管理工具 |
| E-Series | NetApp E-Series | NetApp（原 LSI）的 SAN 陣列與擴充機櫃產品線 |
| OpenZFS | OpenZFS | ZFS 的開源實作專案 |
| sg_ses | SCSI generic SES | Linux 下查詢與控制 SES 機箱狀態的命令列工具 |
| RAIDZ | RAID-Z | ZFS 原生的軟體 RAID 模式，提供類似 RAID 5／6 的單／雙同位元保護 |
| SAN | Storage Area Network | 儲存區域網路；以區塊層級供多台主機存取的專用儲存網路 |

**表 2：維運流程與角色縮寫**

| 縮寫 | 全稱（英文） | 中文說明 |
|------|-------------|---------|
| SOP | Standard Operating Procedure | 標準作業程序 |
| RFC | Request for Change | 變更請求單 |
| CAB | Change Advisory Board | 變更諮詢委員會；審查變更請求的跨部門小組 |
| ITIL | Information Technology Infrastructure Library | 資訊技術基礎架構庫；IT 服務管理的業界框架 |
| SLA | Service Level Agreement | 服務等級協定 |
| RMA | Return Merchandise Authorization | 退貨授權；故障品送回廠商的程序 |
| CSR | Customer Self Repair | 客戶自我維修；廠商授權客戶自行更換零件的方案 |
| SRE | Site Reliability Engineer | 站點可靠性工程師 |
| CLI | Command-Line Interface | 命令列介面 |
| OMSA | OpenManage Server Administrator | Dell 的伺服器管理工具 |
| iDRAC | integrated Dell Remote Access Controller | Dell 的內建遠端存取控制器 |
| MDSM | Modular Disk Storage Manager | Dell 模組化磁碟儲存管理程式 |
| SSA | Smart Storage Administrator | HPE 智慧儲存管理員 |
| SIM | Systems Insight Manager | HPE 系統洞察管理員 |
| ADU | Array Diagnostics Utility | HPE 陣列診斷工具 |
| SMcli | Storage Manager command-line interface | NetApp SANtricity 的命令列工具 |
| IPMI | Intelligent Platform Management Interface | 智慧平台管理介面；用於帶外管理伺服器 |
| PERC | PowerEdge RAID Controller | Dell 的 RAID 控制器系列 |
| NRP | Non-Removable Pin | 不可拆卸銷；防止鉸鏈被拆下的設計 |
| RFID | Radio Frequency Identification | 無線射頻識別 |
| PIN | Personal Identification Number | 個人識別碼 |
| runbook | runbook | 操作手冊；供維運人員逐步依循的標準化操作文件 |
| cookbook | cookbook | 自動化手冊；維基媒體以 Puppet（組態管理自動化工具）等工具編寫的維運程序集 |
| systemd | systemd | Linux 的系統與服務管理員，負責啟動與管理背景服務 |
| Proxmox | Proxmox VE | 開源的虛擬化平台，內建 Ceph 儲存整合 |
| Rook | Rook | 在 Kubernetes（容器協調平台）上部署與管理 Ceph 的開源協調器 |

**表 3：標準與規範縮寫**

| 縮寫 | 全稱（英文） | 中文說明 |
|------|-------------|---------|
| IEC | International Electrotechnical Commission | 國際電工委員會 |
| ISO | International Organization for Standardization | 國際標準化組織 |
| ANSI | American National Standards Institute | 美國國家標準協會 |
| EIA | Electronic Industries Alliance | 電子工業聯盟 |
| NIST | National Institute of Standards and Technology | 美國國家標準與技術研究院 |
| NIOSH | National Institute for Occupational Safety and Health | 美國國家職業安全衛生研究所 |
| RNLE | Revised NIOSH Lifting Equation | 修訂版 NIOSH 抬舉方程式 |
| LC | Load Constant | 載重常數；RNLE 中的基準重量 |
| RWL | Recommended Weight Limit | 建議重量限制；RNLE 計算出的安全負荷 |
| ESD | Electrostatic Discharge | 靜電放電 |
| NEBS | Network Equipment-Building System | 網路設備建置系統；電信機房設備標準 |
| EMC | Electromagnetic Compatibility | 電磁相容性 |
| PWB | Printed Wiring Board | 印刷線路板 |
| ICT | Information and Communication Technology | 資訊與通訊技術 |
| AV | Audio/Visual | 音訊／視訊 |
| OCP | Open Compute Project | 開放運算計畫 |
| SOC 2 | System and Organization Controls 2 | 系統與組織控制第 2 號；服務組織的資訊安全稽核框架 |
| PCI-DSS | Payment Card Industry Data Security Standard | 支付卡產業資料安全標準 |
| Telcordia | Telcordia Technologies（現為 Ericsson 旗下） | 制定電信設備 NEBS 系列標準的機構 |
| ENERGY STAR | — | 美國環保署與能源部推動的節能標章計畫 |

**表 4：度量與技術單位**

| 符號 | 說明 |
|------|------|
| U / RU | 機架單位；1U = 1.75 吋（44.45 mm） |
| GB / TB / PB | 十億／兆／千兆位元組（依 10 進位） |
| Hz | 赫茲；每秒振盪次數（LED 閃爍頻率） |
| Gb/s | 每秒十億位元 |
| GB/s | 每秒十億位元組 |
| MΩ | 百萬歐姆（電阻） |
| Ω | 歐姆（電阻） |
| V | 伏特（電壓） |
| kg / lb | 公斤／磅（重量） |
| mm / cm | 公釐／公分（長度） |
| °F / °C | 華氏／攝氏（溫度） |
| I/O | Input/Output；輸入／輸出 |
| CPU | Central Processing Unit；中央處理器 |

---

## 1. 什麼是 JBOD

### 1.1 定義

JBOD 是一種磁碟機櫃架構，它**直接將個別硬碟暴露給主機系統或外部儲存控制器**，而**不在機櫃內執行硬體 RAID（Redundant Array of Independent Disks，獨立磁碟冗餘陣列）運算**。對主機作業系統而言，每一顆硬碟都是各自獨立的區塊裝置（如 `/dev/sda`、`/dev/sdb`）。RAID、資源池化、冗餘與分層等邏輯，全部由主機端軟體（ZFS（Zettabyte File System，一個具備完整性驗證的開源檔案系統）、Ceph（開源分散式物件儲存系統）、Linux mdadm（管理 Linux 軟體 RAID 的工具）、Windows Storage Spaces（微軟的軟體定義儲存功能），或前端儲存控制器）負責[^jbodraid]。

換言之，JBOD 機櫃本身刻意「不聰明」：它只提供實體基礎設施（插槽、電源、散熱、SAS（Serial Attached SCSI，序列式 SCSI）交換），其餘智慧都在上游主機[^jbodraid]。

### 1.2 與 RAID 的差異

| 面向 | JBOD | 硬體 RAID |
|------|------|-----------|
| 智慧所在層級 | 主機／軟體層 | 控制器韌體 |
| 硬碟可見性 | 個別硬碟各自暴露 | 聚合成虛擬 LUN（Logical Unit Number，邏輯單元編號） |
| 機櫃內冗餘 | 無；須由主機（ZFS、Ceph 等）實現 | 控制器處理同位元／鏡像 |
| 寫入快取 | 機櫃無；由主機記憶體擔任 | 控制器具備電池備援快取 |
| 重建 | 消耗主機 CPU（Central Processing Unit，中央處理器）進行同位元運算 | 控制器專用處理器 |
| 最適情境 | 軟體定義儲存、HCI（Hyper-Converged Infrastructure，超融合基礎架構）、物件儲存、冷資料歸檔 | 需要可預期延遲的傳統資料庫工作負載 |

軟體定義儲存平台（VMware vSAN、Nutanix、Microsoft Storage Spaces Direct、Red Hat Ceph Storage）經常採用 JBOD 或直接硬碟存取，而非硬體 RAID[^jbodraid][^trenton]。

### 1.3 磁碟槽與磁碟抽屜兩種更換粒度

需先區分兩種實體更換粒度，因為兩者的現場程序不同：

- **磁碟槽級（drive bay）**：最常見，一顆硬碟對應一個前方面板可見的槽位，可單獨熱插拔，如前述 Dell、HPE、Supermicro 機型。
- **磁碟抽屜級（drawer）**：高密度機櫃（如 NetApp E-Series DE460C）將多顆硬碟安裝在可整體拉出的抽屜上。若機櫃啟用**抽屜遺失防護（drawer loss protection）**，整抽屜可在線上更換；若未啟用，則必須停機排定維護窗[^eseriesdrive]。

```mermaid
flowchart LR
  subgraph Host["主機 / 儲存控制器"]
    APP["應用 / 檔案系統"]
    SW["軟體 RAID · ZFS · Ceph · mdadm（Linux 軟體 RAID 工具）"]
  end
  subgraph JBOD["JBOD 機櫃（無 RAID 智慧）"]
    EXP["SAS Expander（擴充器）背板 / PCIe Switch（交換器）"]
    D1["Disk 1（硬碟 1）"]
    D2["Disk 2（硬碟 2）"]
    D3["Disk 3（硬碟 3）"]
  end
  APP --> SW
  SW -->|"個別硬碟直通"| EXP
  EXP --> D1
  EXP --> D2
  EXP --> D3
```

---

## 2. 常見外形與連線拓樸

### 2.1 外形

**SAS JBOD 擴充機櫃**是企業最常見的類型，使用 SAS expander（擴充器，將多個硬碟連接埠集中並串接到主機的晶片）背板，採標準機架尺寸[^infortrend][^supermicro]：

| 外形 | 硬碟槽數 | 範例產品 |
|------|---------|---------|
| 2U 12 bay（LFF，3.5 吋） | 12 | Dell PowerVault MD1200、Dell PowerVault MD1400、HPE D3610、Promise VTrak J5300s[^dellmd1200][^dellmd1400] |
| 2U 24 bay（SFF，2.5 吋） | 24 | Dell PowerVault MD1420、HPE D3710、NetApp DS224C |
| 2U 25 bay（SFF，2.5 吋） | 25 | Infortrend JB 3025B |
| 3U 16 bay | 16 | Promise VTrak J5600s、Infortrend JB 3016 |
| 4U 60 bay（高密度） | 60 | Supermicro SC946SE2C-R1K66JBOD、Promise VTrak J5960 |
| 4U 90 bay | 90 | Infortrend JB 4000（90 bay） |

**NVMe（Non-Volatile Memory Express，非揮發性記憶體 Express）JBOD（又稱 JBOF，Just a Bunch of Flash）** 使用 **PCIe（Peripheral Component Interconnect Express，週邊元件互連 Express）switch（交換器）** 而非 SAS expander。Infortrend 的 JB 4000U 為 2U 24 bay 全快閃擴充機櫃，單機可提供近 1.5 PB（Petabyte，千兆位元組）容量，雙控制器配置下吞吐量可達 24 GB/s（每秒十億位元組）[^infortrend]。

**SATA（Serial ATA，序列式 ATA）JBOD** 使用 **port multiplier（連接埠倍增器，讓單一主機埠對應多顆 SATA 硬碟的晶片）**（SATA 6Gb/s，每秒六十億位元），屬較低階／桌上型產品。例如 QNAP TL-D800S 為 8 bay 桌上型 SATA JBOD，採多通道 SATA 6Gb/s 與 SFF-8088／SFF-8644 連接器[^qnap]。

### 2.2 拓樸

**單域（single domain）直連**：以 SAS 線材將 JBOD 直接連接至主機的 HBA（Host Bus Adapter，主機匯流排介面卡，如 Broadcom SAS 9300-8E）或 RAID 控制器。單域部署下，機櫃到主機僅有一條路徑，使用一個 I/O（Input/Output，輸入／輸出）模組[^hped3610]。

**SAS 串接（daisy chain／cascade）**：可將多個 JBOD 串接，把一個機櫃的 SAS「out」埠接到下一個機櫃的 SAS「in」埠。HPE D3000 使用手冊定義：I/O 模組上的 P1 視為 SAS「in」埠，P2 視為 SAS「out」埠[^hped3610]。

**雙域／雙路徑（dual domain）**：同時使用兩個 I/O 模組（IOM（I/O Module，輸入／輸出模組）A 與 IOM B），提供兩條獨立資料路徑。HPE 文件指出，雙域部署確保即使發生裝置、線材或電源故障，仍能存取儲存，且雙域環境需要雙埠硬碟[^hped3610]。NetApp 稱之為 **multipath HA**（High Availability，高可用性）佈線；Promise 的 VTrak J5000 則以雙主動／主動 SAS JBOD I/O 模組提供冗餘路徑[^promise]。

```mermaid
flowchart TB
  HBA1["主機 A / HBA 埠 1"]
  HBA2["主機 A / HBA 埠 2"]
  subgraph S1["JBOD Shelf 1"]
    IA1["IOM A"]
    IB1["IOM B"]
  end
  subgraph S2["JBOD Shelf 2"]
    IA2["IOM A"]
    IB2["IOM B"]
  end
  HBA1 -->|"P1 in（輸入）"| IA1
  HBA2 -->|"P1 in（輸入）"| IB1
  IA1 -->|"P2 out（輸出）→ 下一櫃 in"| IA2
  IB1 -->|"P2 out（輸出）→ 下一櫃 in"| IB2
```

---

## 3. 現場更換 SOP

### 3.1 SOP 總覽

下圖為**硬體／控制器層**的通用流程；若 JBOD 採軟體定義儲存（ZFS、mdadm、Ceph）或立即可用的直通（passthrough）模式，物理抽換後另需執行**軟體層作業程序**，詳見 3.4。

```mermaid
flowchart TD
  A["監控告警：硬碟故障 / 預測故障"] --> B["變更管理：開立 RFC（變更請求單），取得 CAB（變更諮詢委員會）核准，安排維護窗"]
  B --> C["前置檢查：確認故障、確認冗餘、確認備份、備妥同規格備品"]
  C --> D["以 LED（發光二極體，Locate 定位／Fault 故障燈）與管理軟體定位實體硬碟"]
  D --> E["邏輯上標記故障並 'Prepare to Remove'（準備移除），等待轉速下降"]
  E --> F["熱插拔：鬆開卡榫、抽出舊硬碟、等待 10 秒以上"]
  F --> G["空槽先裝空白面板，或立即安裝新硬碟"]
  G --> H["安裝新硬碟：對齊、推入、闔上卡榫至定位"]
  H --> I["驗證：綠燈亮起、管理軟體辨識、自動指派擁有權"]
  I --> J["監控重建／copyback（複製回寫）／rebalance（重平衡）至 Optimal（最佳狀態）"]
  J --> K["RMA（退貨授權）：舊硬碟依原包裝退回"]
  K --> L["必要時安全抹除（依 NIST SP 800-88 媒體淨化方法）後除役"]
```

### 3.2 步驟細節

**（1）變更管理**：正式環境中任何硬體更換都須走正式變更流程。ITIL（Information Technology Infrastructure Library，資訊技術基礎架構庫）的變更諮詢委員會（Change Advisory Board, CAB）會審查 Normal change（一般變更）的變更請求單（Request for Change, RFC），內容包含變更描述、風險／影響分析、實作時程、測試計畫與**回復（rollback）計畫**[^cab]。以 Wikimedia 為例，SRE（Site Reliability Engineer，站點可靠性工程師）會以 Phabricator（維基媒體基金會使用的開源任務追蹤系統）任務搭配「Hardware Troubleshooting Template」開單，標註正確的機房專案標籤，並透過 Netbox（開源的機房與 IP 資源管理資料庫）查核保固狀態；其硬體故障／維修的 SLA（Service Level Agreement，服務等級協定）目標為自開單起 10 個工作天[^wmtrouble]。

**（2）前置檢查**：確認故障（系統記錄、RAID 控制器記錄、SMART（Self-Monitoring, Analysis and Reporting Technology，硬碟自我監控分析與回報技術）、監控告警）、確認陣列仍具備至少一份健康複本、確認備份為最新、備妥相容備品（同容量或更大、同介面、同媒體類型、同韌體版本）、通知利害關係人、備妥 ESD（Electrostatic Discharge，靜電放電）腕帶[^netapphdd]。

**（3）以 LED 定位**：多數機櫃支援「Blink／Locate」功能閃爍藍色 UID（Unit Identification，單位識別）燈以在實體上定位硬碟。HPE D3610 的硬碟 LED 定義為：**白燈恆亮**代表「請勿移除」（移除會導致邏輯磁碟機故障）；**熄滅**代表可安全移除；**綠燈恆亮**代表硬碟為邏輯磁碟機成員；**綠燈閃爍**代表重建中或正在做 RAID 遷移／容量擴充；**琥珀燈閃爍**代表未配置且預測將故障；**琥珀燈恆亮**代表硬碟已故障[^hped3610]。

**（4）準備移除**：對內含熱備援（hot spare）的 RAID 磁碟群組，熱備援會自動接手，等待重建完成；對磁碟池（disk pool），會自動啟動重建／重平衡。以 Dell OMSA（OpenManage Server Administrator，Dell 伺服器管理工具）執行「prepare for removal」後，硬碟電源會下降，當指示燈熄滅即代表可安全移除[^dellmd1400]。

**（5）熱插拔**：按壓托架上的釋放鈕打開凸輪把手，將硬碟拉出約 1 吋（2.5 cm），**等待至少 10 秒**讓碟片停止旋轉；HDD（Hard Disk Drive，硬碟機）可能需長達 **1 分鐘**才能安全降速[^netapphdd][^hped3610]。注意：**請至少間隔 10 秒**再插入新硬碟，以便系統正確辨識移除動作[^netapphdd]。

**（6）安裝新硬碟**：從 ESD 袋取出（以手或剪刀開袋，切勿使用金屬工具或刀片），對齊導軌後推入直到接觸背板，闔上凸輪把手至完全定位[^netapphdd]。若無法立即更換，**必須在空槽安裝空白面板**以維持氣流與散熱[^netapphdd]。

**（7）驗證**：確認綠色活動指示燈亮起，管理軟體辨識到新硬碟；若自動指派擁有權已停用，須手動指派（如 NetApp 的 `storage disk assign`）[^netapphdd]。

**（8）監控重建**：磁碟群組具熱備援時會發生 **copyback**（由熱備援複製回新硬碟）；無熱備援時控制器自動以同位元進行 **reconstruction**（重建）；磁碟池則自動 **rebalance**（重平衡）。HPE 估計在無 I/O 情況下，重建約需**每 GB 五分鐘**[^hpe3700]。後續在管理軟體中應持續監控，直到陣列回到 **Optimal（最佳狀態）**。

### 3.3 一次一顆硬碟原則（關鍵）

生產環境儲存中最重要的安全規則，是**絕不同時更換同一 RAID 群組中的多顆硬碟**。HPE D3000 手冊明確指出：「在第一顆故障或遺失的硬碟被更換、且重建程序完成之前，請勿從陣列中移除第二顆硬碟。」[^hped3610]

背後原因有三[^rossmann][^runbookceph]：

- **重建視窗風險**：重建會讀取所有存活硬碟的每一個區塊；現代 4–8 TB（Terabyte，兆位元組）HDD 可能需**超過 12 小時**的持續循序 I/O。
- **潛在磁區錯誤（URE，Unrecoverable Read Error，不可復原讀取錯誤）**：企業級 HDD 規格約為每 10^15–10^16 位元讀取出現 1 次 URE。全陣列重建期間撞上潛在錯誤的機率大幅上升；若在單同位元 RAID 5 上撞到不可讀磁區，整個 stripe（條帶）將遺失。
- **第二顆硬碟故障**：重建的持續壓力可能觸發同批次老化硬碟的連鎖故障。RAID 5 若在重建期間第二顆硬碟故障，即**整卷遺失**；RAID 6 可容許兩顆，但出現第三顆時仍暴露於風險中。

例外情況：RAID 6（ADG（Advanced Data Guarding，進階資料防護））可同時更換任意兩顆；RAID 1+0 可同時更換彼此非鏡像對的硬碟，只要兩顆故障硬碟不屬於同一鏡像對[^runbookceph]。

### 3.4 軟體層作業程序

3.1 至 3.3 描述的是**硬體／控制器層**（RAID 控制器、機櫃韌體自動接手）。但若 JBOD 是直接以硬碟直通（passthrough）方式掛給主機（例如搭配 ZFS、mdadm、Ceph 等軟體定義儲存），則控制器不會自動完成重建，**必須由作業系統軟體層手動介入**。以下分為「抽換前」與「抽換後」兩階段。

#### 抽換前（軟體層前置動作）

**（a）確認裝置對應**：務必先確認「實體插槽」對應到哪個 OS 裝置，避免拔錯顆[^lsblk][^storcli][^cephdevices]。

```bash
# 以 WWN／序號確認裝置身分（勿只看 /dev/sdX，此名稱會變動）
ls -la /dev/disk/by-id/
smartctl -i /dev/sdX                      # 比對序號與機櫃插槽標籤

# MegaRAID／PERC 直通模式：查詢 EID（機櫃）:Slot（插槽）→ DID（裝置）對應
sudo storcli /c0 /eall /sall show
sudo perccli /c0 /eall /sall show

# Ceph：由 OSD 反查其主機與實體裝置（分散式環境必做，因一顆 OSD 對應一台主機的一個裝置）
ceph osd tree                             # 檢視 OSD 所屬主機與權重
ceph osd metadata <id> | grep -E "hostname|devices|device_paths"
ceph device ls                            # 列出 Ceph 追蹤的裝置與其 device ID
ceph device light on <devid>              # 閃爍機櫃 LED 以實體定位
```

> 補充：Ceph 閃燈指令的正確語法為 `ceph device light on|off <devid> [ident|fault] [--force]`；官方明言此功能**不一定有效**，取決於核心版本、SES 韌體與 HBA 設定，且需啟用 cephadm 或 Rook 協調器模組（可用 `ceph orch status` 確認）[^cephdevices]。

**（b）確認冗餘仍在**：確認陣列處於健康（非降級）狀態、仍有至少一份健康複本[^mdadm][^zfsstatus][^cephosd]。

```bash
cat /proc/mdstat                          # mdadm：確認無 recovery 進行中
sudo mdadm --detail /dev/md0              # State: clean、各成員 Active sync
zpool status <pool>                       # ZFS：state 為 ONLINE，無 DEGRADED／FAULTED
sudo storcli /c0 /vall show               # 確認 VD（Virtual Drive）State 為 Optl
ceph -s                                   # Ceph：確認 HEALTH_OK 且無 inactive／undersized PG
```

**（c）將裝置標記為離線／故障**：告訴軟體層「此裝置即將移除」，觸發資料遷移至其他成員或備援[^mdadm][^zfsonline][^cephosd]。

```bash
sudo mdadm /dev/md0 --fail /dev/sdX       # mdadm：標記為故障
sudo mdadm /dev/md0 --remove /dev/sdX     # mdadm：自陣列移除
sudo zpool offline <pool> <device>        # ZFS：優雅地將裝置離線
sudo storcli /c0 /e<eid> /s<slot> set offline   # MegaRAID／PERC

# Ceph：先凍結叢集自動操作，再將 OSD 標記為 out 啟動排空
ceph osd set noout nobackfill norebalance noscrub nodeep_scrub
ceph osd out <id>                         # 或 ceph osd crush reweight osd.<id> 0
```

Ceph 的旗標設定一次可帶多個，官方建議在維護前一次設定，使其在單次 OSD map 更新中一起生效而非逐次更新；`noout` 防止系統自動將 OSD 標記為 out，`nobackfill`／`norebalance` 暫停回填與重平衡，`noscrub`／`nodeep_scrub` 暫停洗刷[^cephhealth]。維護完成後記得解除：

```bash
ceph osd unset noout nobackfill norebalance noscrub nodeep_scrub
```

**（d）確認降級運作**：在實際拔除前，確認陣列仍可運作（mdadm 顯示 `degraded` 但可讀寫；ZFS 顯示 OFFLINE 但池狀態為 DEGRADED 而非 FAULTED；MegaRAID VD 顯示 `Dgrd`；Ceph 顯示 `degraded` 但 HEALTH 仍可接受）[^mdadm][^zfsstatus][^cephosd]。

Ceph 需等待資料排空完成後才可安全移除，並以輪詢確認[^cephosd]：

```bash
while ! ceph osd safe-to-destroy osd.<id>; do sleep 10; done   # 等待排空完成
ceph pg ls-by-osd osd.<id>                                     # 監看殘餘 PG；清單清空即排空完成
```

`ceph osd safe-to-destroy` 會確認沒有 PG 僅剩此 OSD 上的最後一份複本；若在排空未完成前就抽換，將直接損失資料[^cephosd]。

完成以上前置步驟後，才執行 3.2 的物理抽換。

#### 抽換後（軟體層重新納管）

**（a）重新掃描匯流排**：讓 OS 辨識到新插入的硬碟。以下三種方式擇一（`- - -` 代表掃描所有 channel／LUN／target）[^kernelscsi]：

```bash
# 方法 A：SCSI 掃描（適用任何 SAS／SATA HBA）
ls /sys/class/scsi_host/                  # 先找出 host 編號，再逐一或全部掃描
echo "- - -" | sudo tee /sys/class/scsi_host/host*/scan

# 方法 B：rescan-scsi-bus.sh（lsscsi／sg3-utils 套件）
sudo rescan-scsi-bus.sh -a                # -a 僅新增裝置；-r 亦移除失效裝置

# 方法 C：通知 OS 分割表變更
sudo partprobe /dev/sdX

# 驗證新硬碟已出現
lsblk
ls -la /dev/disk/by-id/ | grep <新序號>
dmesg | tail -20

# Ceph：OSD 由主機上的磁碟重新建立，仍須先確認 OS 已偵測到新裝置
ceph orch device ls --refresh             # cephadm 環境：重新整理裝置清單
```

**（b）重新加入陣列並觸發重建**：

```bash
# mdadm：若新碟需分割，先複製分割表
sudo sfdisk -d /dev/sda | sudo sfdisk /dev/sdX
sudo sgdisk -R /dev/sdX /dev/sda          # 或複製 GPT

# mdadm：加入新碟（成為備援並自動重建）
sudo mdadm /dev/md0 --add /dev/sdX1

# mdadm：或使用 --replace（熱替換，重建期間原裝置仍提供服務以增加容錯）
sudo mdadm /dev/md0 --replace /dev/sdb1

# ZFS：替換裝置（若新碟沿用相同 /dev 路徑可省略 new-device）
sudo zpool replace <pool> <old-device> <new-device>
sudo zpool online <pool> <device>         # 若先前曾 offline，需帶回上線

# MegaRAID／PERC：掃描控制器；若新碟顯示為 UBad（未配置且不良）先設為 UGood
sudo storcli /c0 /eall /sall scan
sudo storcli /c0 /e<eid> /s<slot> set good
sudo storcli /c0 /fall import             # 若為外來（foreign）設定，匯入後自動重建

# NetApp ONTAP：硬碟由 SAS 背板自動偵測，再指派擁有權
storage disk show -broken
storage disk autoassign                   # 或 storage disk assign -d <disk_id>

# Ceph：先清除舊 OSD 殘留（保留 ID 供替換），再以同一 ID 重建
ceph osd destroy <id>                     # 或 ceph osd purge <id>（永久移除，見 4.5）
sudo ceph-volume lvm zap --destroy /dev/sdX
sudo ceph-volume lvm create --osd-id <id> --data /dev/sdX
```

上列 `ceph-volume` 的 `lvm zap --destroy` 會清除裝置上的 Ceph 相關資料與分割；`lvm create` 則包裹 `prepare` 與 `activate` 兩步，一次完成 OSD 的建立與啟用[^cephvolume]。

`ceph osd destroy` 與 `ceph osd purge` 的差異在於：`destroy` **保留 OSD 的 ID 與 CRUSH 位置**供替換後重用（換碟情境），`purge` 則永久自 CRUSH map、OSD map 與 cephx 金鑰中移除該 OSD（縮減情境）；兩者都會先檢查 `safe-to-destroy`，除非加上 `--force`[^cephosd]。若叢集由 cephadm 管理，建議改用協調器路徑（`ceph orch osd rm <id> --replace`、`ceph orch daemon add osd <host>:<device>`），可自動完成排空、停止與清除[^cephorchosd]。

其中 mdadm 的 `--replace` 定義為：將指定裝置標記為待替換，一旦有備援可用即著手重建並取代該裝置；此舉類似標記故障，但**該裝置在復原過程中仍持續服務**，以提升對多重故障的容錯[^mdadm]。ZFS 的 `zpool replace` 等同於先 attach 新裝置、等待 resilver（重新同步）完成、再 detach 舊裝置[^zfsreplace]。

**（c）監控重建進度**[^mdadm][^zfsstatus][^storcli][^cephosd]：

```bash
watch cat /proc/mdstat                    # mdadm：recovery = X%、finish=Xmin
sudo mdadm --wait /dev/md0                # 阻塞直到重建完成
zpool status <pool>                       # ZFS：resilver in progress、X% done
sudo storcli /c0 /eall /sall show rebuild # MegaRAID／PERC：進度與剩餘時間
storage aggr show -<aggr>                 # ONTAP：確認 aggregate 回到 optimal
watch ceph -s                             # Ceph：misplaced／degraded 物件數隨復原下降
ceph pg stat                              # Ceph：PG 狀態統計
```

Ceph 的復原並非單一硬碟的重建，而是**全叢集重新平衡**：PG 會歷經 `active+remapped+backfill_wait`、`active+remapped+backfilling` 等狀態，`ceph -s` 期間會回報 misplaced objects，直到遷移完成才回到 `active+clean`[^cephosd]。

**（d）驗證回到健康狀態**[^mdadm][^zfsstatus][^storcli][^cephosd]：

```bash
lsblk && dmesg | grep -i "error\|fail" | tail   # 確認無 I/O 錯誤
sudo smartctl -H /dev/sdX                       # 新碟 SMART 應為 PASSED
sudo mdadm --detail /dev/md0                    # State: clean、Failed Devices: 0
cat /proc/mdstat                                # 應顯示 [UU...]，無 recovery 字樣
zpool status <pool>                             # state: ONLINE、resilvered ... with 0 errors
zpool scrub <pool>                              # 選用：完整資料完整性驗證
sudo storcli /c0 /vall show                     # State: Optl
sudo storcli /c0 /eall /sall show               # 全部硬碟為 Onln，無 Rbld／Offln／Ubad
ceph -s                                         # 應回到 HEALTH_OK、無 misplaced／degraded
ceph osd tree                                   # 確認新 OSD 為 up 且 in、權重正確
ceph osd unset noout nobackfill norebalance noscrub nodeep_scrub  # 解除維護旗標
```

#### 軟體層指令速查

| 步驟 | mdadm | ZFS | MegaRAID／PERC（storcli） | NetApp ONTAP | Ceph |
|------|-------|-----|--------------------------|--------------|------|
| 確認故障碟 | `mdadm --detail /dev/md0` | `zpool status` | `storcli /c0 /eall /sall show` | `storage disk show -broken` | `ceph osd tree`／`ceph device ls` |
| 實體定位 | — | — | `storcli … start locate` | — | `ceph device light on <devid>` |
| 抽換前離線 | `mdadm --fail` + `--remove` | `zpool offline` | `storcli /c0 /e0 /s1 set offline` | — | `ceph osd out <id>`（+`set noout…`） |
| 等待排空 | — | — | — | — | `while ! ceph osd safe-to-destroy osd.<id>; do sleep 10; done` |
| 重掃匯流排 | `echo "- - -" > /sys/class/scsi_host/hostN/scan` | 同左 | `storcli /c0 /eall /sall scan` | 自動（SAS 背板） | 自動（OSD 由主機重掃） |
| 設定新碟可用 | — | — | `storcli /c0 /e0 /s1 set good` | `storage disk autoassign` | `ceph-volume lvm zap --destroy` |
| 重新加入 | `mdadm --add`／`--replace` | `zpool replace` | `storcli /c0 /fall import` | — | `ceph-volume lvm create --osd-id <id> --data` |
| 監控復原 | `watch cat /proc/mdstat` | `zpool status` | `storcli /c0 /eall /sall show rebuild` | `storage aggr show -<aggr>` | `watch ceph -s` |
| 驗證健康 | `mdadm --detail` | `zpool status` + `zpool scrub` | `storcli /c0 /vall show`（Optl） | `storage aggr show -<aggr>` | `ceph -s`（HEALTH_OK） |

> 補充說明：硬體 RAID 控制器（第 3.2 節）與軟體定義儲存的最大差異在於，前者由控制器自動完成 Failover、掃描與重建；後者則**每一階段都需要管理員以指令介入**，且抽換前務必先確認 OS 裝置對應與冗餘狀態，否則有拔錯碟或使陣列失效的風險。其中 Ceph 又與 mdadm／ZFS 不同：其復原單位是分散於全叢集的 PG 而非單一硬碟的重建，因此維護時通常會先以 `noout`／`nobackfill`／`norebalance` 等旗標凍結叢集自動操作，待全部維護完成再一併解除，以避免資料反覆搬移。本節指令與第 9 節的實際 runbook 相互對應。

---

## 4. 擴充／更新與縮減 SOP

### 4.1 熱增機櫃（hot-add shelf）

NetApp 針對 DS212C／DS224C／DS460C 機櫃的熱增流程為：將機櫃裝入機架、接上電源、設定唯一 shelf ID（00–99）、接好 SAS 佈線（機櫃對機櫃與控制器對堆疊）；ONTAP（NetApp 的儲存作業系統）會自動辨識新機櫃，若啟用自動指派則自動分派硬碟擁有權；機櫃（IOM）韌體與硬碟韌體會自動更新，最長約 30 分鐘[^netapphotadd]。

### 4.2 線上容量擴充（OCE / Reconstruction）

當 JBOD 上接 Broadcom／LSI（兩家儲存控制器晶片廠商，LSI 現為 Broadcom 旗下）MegaRAID（Broadcom 的 RAID 控制器產品線）控制器時，擴充虛擬磁碟稱為**線上容量擴充（Online Capacity Expansion, OCE）**或 **Reconstruction**。MegaRAID 提供 **Reconstruction Rate** 設定，用以指定投入 OCE 的系統資源百分比[^broadcomoce]。

### 4.3 NetApp ONTAP 加入磁碟

在 ONTAP 中，向本機 tier（aggregate，聚合體，ONTAP 的儲存池單位）增加容量使用指令[^netappadddisks]：

```text
storage aggregate add-disks -aggregate <aggr_name> -raidgroup new -diskcount <n>
```

指令接受已分割或未分割硬碟，並可先以 `-simulate true` 模擬，在不實際配置的情況下預覽結果[^netappadddisks]。

### 4.4 軟體定義儲存擴充

- **ZFS**：可以 `zpool add` 新增頂層 vdev（virtual device，虛擬裝置）；或以 `zpool set autoexpand=on` 後逐顆 `zpool replace` 換成更大硬碟（每次之間等待 resilver，即重新同步）；亦可 `zpool attach` 對既有 vdev 擴充（RAIDZ expansion）[^zfslayout]。
- **Ceph**：將 OSD（Object Storage Daemon，物件儲存守護程序）標記為 out 觸發 backfill（回填），等待 `safe-to-destroy` 後銷毀，實體更換後再重建 OSD[^cephosd]。

### 4.5 縮減／移除容量（相對應的反向操作）

前述擴充動作多為單向（grow-only），許多系統**不支援線上縮減**。此點在現場規劃階段至關重要，因為「多加幾顆」容易，「拿掉幾顆」往往需要重建。以下逐系統說明。

**硬體 RAID（MegaRAID／PERC）：不支援線上縮減。** 控制器提供**線上容量擴充（OCE）**與**線上 RAID 層級遷移（Online RAID Level Migration, ORLM）**，但兩者皆為單向。OCE 只能利用陣列現有未用空間或新增實體硬碟來擴大容量；ORLM 只能改變 RAID 層級（且多數情況需增加硬碟，例如 RAID 5 升 RAID 6 需多一顆硬碟放第二組同位元）[^broadcomoce][^intelraid]。**沒有**「反向 OCE」或「線上容量縮減」這種操作。若真要縮減，唯一途徑是：備份資料 → 刪除虛擬磁碟 → 以較少硬碟重建 → 還原資料，且需停機。此外 OCE 有諸多限制：僅支援非跨接（non-spanned）的 RAID 磁碟區（無法以 OCE 擴充 RAID 10／50／60）、陣列中若已有多個虛擬磁碟則不允許、若陣列仍有剩餘空間則不得先加硬碟（必須先用完現有空間）[^broadcomoce]。

**Ceph：可真正縮減叢集。** Ceph 官方文件明確將 OSD 移除列為「縮小叢集規模」的手段之一[^cephosd][^cephdrain]。做法是先將 OSD 的 CRUSH 權重設為 0 使其資料排空（drain），再永久移除。需注意 `ceph osd out` 與 `ceph osd crush reweight 0` 的關鍵差異：`out` 只把資料移到**同一主機**上的其他 OSD（因為主機的 bucket 權重不變），而 `crush reweight 0` 會把該 OSD 的權重從主機扣除，使資料移到**其他主機**[^cephdrain]。永久移除建議用 `ceph osd purge`（等於 `crush remove` + `destroy` + `rm` 一次完成）或 cephadm 的 `ceph orch osd rm`；兩者都會先檢查 `safe-to-destroy`，確認沒有 PG（Placement Group，放置群組）僅剩此 OSD 上的最後一份複本[^cephdrain]。

**NetApp ONTAP：無法以移除硬碟來縮減 aggregate。** NetApp 知識庫明確指出：「硬碟一旦加入 aggregate，就無法移除。」[^netappkb]官方文件亦載明：「您無法藉由移除資料碟來減少 aggregate 中的硬碟數量；唯一的方式是複製資料、轉移到硬碟數更少的新 aggregate。」[^netappsmg]`storage aggregate modify` 只能變更 RAID 類型、最大 RAID 群組大小、快照空間與閾值，**不能移除硬碟**；也**沒有** `storage aggregate remove-disks` 這個子命令[^netappmodify]。可移除的僅限：已故障的資料碟（屬故障復原，非縮減）、熱備援碟，或整個 aggregate（`storage aggregate delete`，但需先搬走所有 volume）。實務上的「縮減」是資料搬遷流程：建立較小的新 aggregate → 把 volume 搬過去 → 刪除舊 aggregate。

**ZFS：部分情境可移除。** `zpool detach` 可從鏡像（mirror）中移除單一成員，但若該鏡像已無其他有效複本則會被拒絕[^zfsdetach]。`zpool remove` 可移除整個頂層 vdev，但**有嚴格限制**：池中只要存在任何頂層 raidz 或 dRAID vdev，就不得移除任何主要資料 vdev（只能移除熱備援、快取與日誌裝置）；此外所有頂層 vdev 的 ashift 必須一致、所有加密資料集的金鑰必須已載入，且剩餘 vdev 必須有足夠空間容納被撤離的資料[^zfsremove]。移除會啟用 `device_removal` 功能旗標，此旗標一旦啟用即**永久無法回到停用狀態**，且會建立常駐記憶體的間接對應表（mapping table），對匯入時間與之後的操作造成影響[^zfsfeatures]。因此，以 raidz 為基礎的池實際上**無法縮減**（除非該 vdev 為空，而此能力仍屬開發中的功能）。

以下整理各系統的縮減能力：

| 系統 | 可否移除硬碟 | 可否真正縮減容量 | 是否需停機 |
|------|-------------|-----------------|-----------|
| **Ceph** | 可（`ceph osd purge`／`ceph orch osd rm`） | 可，叢集權重下降、PG 重新平衡 | 線上（先排空再移除） |
| **NetApp ONTAP** | 無移除硬碟之命令 | 不可，須搬遷至新 aggregate | 需離線重建 |
| **MegaRAID／PERC** | 無反向 OCE | 不可，須備份→刪 VD→重建 | 需停機 |
| **ZFS（mirror／單碟 vdev）** | 可（`zpool detach`／`zpool remove`） | 可（但池中不得有 raidz／dRAID） | 線上（背景撤離） |
| **ZFS（raidz／dRAID）** | 不可 | 不可（架構上難以實現） | — |

---

## 5. 診斷、監控與工具

### 5.1 廠商工具對照

| 廠商 | 工具 | 用途 |
|------|------|------|
| Dell | OpenManage Server Administrator（OMSA，Dell 伺服器管理工具）、iDRAC（integrated Dell Remote Access Controller，內建遠端存取控制器）、MDSM（Modular Disk Storage Manager，模組化磁碟儲存管理程式） | 硬碟狀態、prepare for removal、機櫃 LED 控制、事件記錄、韌體更新 |
| HPE | HPE Smart Storage Administrator（SSA，智慧儲存管理員）、HPE OneView（HPE 的基礎架構自動化管理平台）、SIM（Systems Insight Manager，系統洞察管理員）、ADU（Array Diagnostics Utility，陣列診斷工具） | 故障偵測、定位 LED、錯誤計數檢查、重建監控 |
| NetApp | SANtricity System Manager（E-Series 的圖形管理介面）、Recovery Guru（自動診斷與修復建議引擎）、SMcli（Storage Manager command-line interface，命令列介面）、AutoSupport（自動回報與開案服務） | 硬碟／邏輯狀態、換盤、池管理、drawer loss protection（磁碟抽屜遺失防護）驗證 |
| Supermicro | IPMI（Intelligent Platform Management Interface，智慧平台管理介面）、SuperDoctor（Supermicro 的硬體監控軟體）、SES utility（sg_ses） | 硬碟 LED 控制、SES（SCSI Enclosure Services，SCSI 機箱服務）頁面資料、感測器監控 |
| Infortrend | EonOne（網頁式管理介面）、SANWatch（SAN 管理套件）CLI | 硬碟健康、韌體、事件記錄 |

### 5.2 重建進度監控指令範例

```bash
# MegaRAID / StorCLI
sudo storcli /c0 /eall /sall show rebuild
sudo storcli /c0 /e32 /s4 pause rebuild    # 暫停
sudo storcli /c0 /e32 /s4 resume rebuild   # 恢復

# Dell PERC（perccli64）
sudo perccli64 /c0/e64/s8 show rebuild
sudo perccli64 /c0/e64/s4 start locate     # 閃燈定位

# Linux mdadm
watch cat /proc/mdstat                     # 顯示 recovery 百分比、完成時間、速率

# ZFS
zpool status                               # 顯示 resilver（重新同步）進度與剩餘時間

# Ceph
watch ceph status                          # 顯示 degraded（降級）物件與 recovery（復原）進度
ceph osd df                                # OSD（物件儲存守護程序）使用率
```

以上指令集整併自 StorCLI（Broadcom 的儲存控制器命令列工具）官方文件、Wikimedia PERCCli（Dell PERC，PowerEdge RAID Controller，RAID 控制器命令列工具）指引與 OpenZFS／Ceph 手冊[^storcli][^wmperc][^zfsreplace][^cephosd]。

### 5.3 淨化硬碟媒體掃描（Patrol Read / Scrub）

Patrol read（又稱 media scan、surface scan）是背景工作，會主動讀取已配置硬碟的每一個磁區，目的是在重建**之前**就找出壞軌。當在健康陣列中發現不可讀磁區時，控制器可從同位元或鏡像重建該區塊並重新對應，在修復成本幾乎為零的時刻悄然修正[^dellpatrol]。Dell PERC 預設每 7 天對 SAS／SATA HDD 自動執行一次 patrol read，並在重負載 I/O 時自我節流；PERC 控制器上的 SSD（Solid-State Drive，固態硬碟）**不執行** patrol read[^dellpatrol]。ZFS 的等效機制為 `zpool scrub`（洗刷），Ceph 則有 scrub 與 deep-scrub 兩種層級[^zfsscrub][^cephosd]。

實務經驗提醒：若某顆硬碟在連續數月的 patrol read 中反覆被標記，代表它正在**失效**，即使陣列仍回報 optimal，也應主動更換；重分配磁區（reallocated）與待處理磁區（pending sector）計數上升即是訊號[^techseller]。

### 5.4 韌體更新

- **NetApp ONTAP**：建議啟用背景自動更新 `storage disk option modify -node * -bkg-firmware-update on`，此方式會將備援碟與檔案系統碟逐一離線下載，屬非破壞性；手動更新 `storage disk firmware update` 則為破壞性，硬碟可能不可存取達 5 分鐘[^netappfw]。
- **Windows Storage Spaces Direct**：Health Service 支援自動輪替式韌體更新，會逐節點將 I/O 導離受影響硬碟、更新韌體、啟動修復後再移至下一節點；伺服器 1→2 預設間隔 7 天，其後節點間隔 1 天[^winfw]。
- **NetApp E-Series（SANtricity）**：Online（預設）為一次一顆、支援冗餘；Offline（平行）需停止所有 I/O，較快但具破壞性[^eseriesfw]。
- 通用最佳實務：先閱讀 release notes（發行說明）、在實驗室相同硬體上測試、HA（High Availability，高可用性）配對中一次更新一個節點、更新後驗證所有硬碟韌體一致、**切勿在同一 JBOD 內混用同型硬碟的不同韌體版本**[^netappfw]。

### 5.5 除役與安全抹除

NIST（National Institute of Standards and Technology，美國國家標準與技術研究院）SP 800-88 Rev. 2（2025 年 9 月）定義三種方法：**Clear**（簡單覆寫，阻止隨手復原）、**Purge**（可對抗實驗室級復原，裝置仍可用）、**Destroy**（實體銷毀）[^nist]。對 HDD 而言 Purge 可採 ATA（AT Attachment，早期硬碟介面標準）Secure Erase 或覆寫；對 SSD 則採 Sanitize Block Erase 或**密碼抹除（Cryptographic Erase）**[^nist]。

```bash
# ATA（AT Attachment）Secure Erase（安全抹除，SSD）
hdparm -I /dev/sdb                                 # 確認支援且非 frozen 狀態
hdparm --user-master u --security-set-pass p /dev/sdb
time hdparm --user-master u --security-erase p /dev/sdb
hdparm -I /dev/sdb                                 # 驗證已復原

# StorCLI（MegaRAID）
storcli /c0/e25/s1 secureerase                     # 僅 SED（Self-Encrypting Drive，自我加密硬碟）
storcli /c0/e25/s1 start erase thorough patternA=10010011 patternB=11110000
```

上述指令整併自 Broadcom StorCLI 文件、NetApp ONTAP 硬碟淨化流程與 Wikimedia 安全抹除程序[^storclierase][^netappsanitize][^wmerase]。

---

## 6. RMA 流程

標準 RMA（Return Merchandise Authorization，退貨授權）流程為[^dellmd1400][^hpe2600][^netapprma]：

1. **確認故障**：透過管理軟體與實體 LED 檢查雙重確認。
2. **查核保固／授權**：Dell 以機櫃 Service Tag（服務標籤）、HPE 以序號查詢、NetApp 由 AutoSupport 自動開案。
3. **蒐集資訊**：機櫃型號、故障硬碟序號、插槽位置、系統記錄。
4. **向廠商開案**：電話、網頁入口或 AutoSupport。
5. **退回故障品**：使用更換品的原包裝與隨附 RMA 指示；Dell 使用套件內預付退貨標籤，HPE 依客戶自我維修（Customer Self Repair, CSR）指示辦理。

---

## 7. 人因工程與實體設計考量

JBOD 的現場作業之所以能標準化，很大程度來自硬體設計上對「人手、眼睛與姿勢」的刻意配合。以下分項說明。

### 7.1 硬碟托架卡榫與凸輪設計

熱插拔硬碟托架使用**凸輪槓桿（cam lever）**旋轉來使硬碟連接器就位或脫離。此槓桿機構可放大操作者的施力，降低將硬碟插入或拔出背板所需的力氣[^hotswap]。熱插拔連接器採用**長度錯開的針腳**（接地針最長，其次為預充電、再為訊號與電源），以確保插拔時的安全通電順序[^hotswap]。托架另有導引槽、定位銷與防呆鍵，協助正確插入並防止方向錯誤[^hotswap]。

### 7.2 免工具維修（tool-less serviceability）

免工具設計貫穿機箱、滑軌、硬碟托架與空白面板。EIA（Electronic Industries Alliance，電子工業聯盟）-310 的方孔機架格式使設備無須螺栓即可安裝：設備只需插入並向下卡入方孔唇緣，再以固定夾固定[^rack19]。硬碟托架通常具備彈簧式卡榫或凸輪桿，僅憑手部即可操作。OCP（Open Compute Project，開放運算計畫）Open Rack V3 規範亦強調整個機架生態系的免工具、可熱維修元件[^ocp]。

### 7.3 LED 指示與顏色編碼（IEC 60073）

**IEC（International Electrotechnical Commission，國際電工委員會）60073:2002** 是規範指示燈顏色的關鍵標準[^iec60073]：

| 顏色 | 指示燈意義 | 伺服器／硬碟典型應用 |
|------|-----------|---------------------|
| 紅 | 緊急、危險狀態或需立即行動 | 硬碟故障、過溫告警 |
| 黃／琥珀 | 異常、接近臨界或警告 | 預測故障、重建中、降級狀態 |
| 綠 | 安全、正常運作或可啟動 | 硬碟就緒、電源開啟、正常運作 |
| 藍 | 需操作者執行特定動作的強制狀態 | 特殊功能／識別定位 |
| 白／灰／黑 | 無特定安全意義 | 電源存在、一般活動 |

閃爍節奏方面，**慢閃（0.4–0.8 Hz，赫茲，即每秒振盪次數）**代表較低優先的注意、未確認的警告或待處理異常；**快閃（1.4–2.8 Hz）**代表高優先的緊急、主動安全故障或需立即介入[^iec60073]。此顏色邏輯直接對應到硬碟托架 LED：綠（活動／正常）、琥珀（活動、重建或預測故障）、紅（故障）、熄滅（無電源／無硬碟）[^iec60073]。

### 7.4 線材管理臂（Cable Management Arm, CMA）

線材管理臂為裝設於滑軌上的關節式臂，負責在機箱滑出維修時管理網路與電源線。關鍵設計考量包括：**應力消除**（保護線材與埠的連接處免受機械應力）、**最小彎曲半徑**（光纖與銅纜皆有不可違反的規格）、**電源與資料線分離**（以直角交錯以降低電磁干擾），以及避免「線材義大利麵」纏繞阻礙排氣氣流[^cablemgmt]。

### 7.5 機櫃標準與安裝（EIA-310 / IEC 60297）

**EIA-310 / ANSI（American National Standards Institute，美國國家標準協會）/EIA RS-310-D**（現為 EIA-ECA-310-E）是 19 吋機架的基礎標準[^rack19][^rackunit]：

- **機架單位（U 或 RU，Rack Unit）**：1U = 1.75 吋（44.45 mm）
- **面板高度公式**：h = 1.75n − 0.031 吋，n 為 U 數
- **安裝孔模式**：每 U 三孔，中心距為 0.5、0.625、0.625 吋，每 1.75 吋重複
- **水平間距**：安裝軌中心距 18.28–18.34 吋（464.2–465.8 mm）
- **螺紋種類**：No. 10-32、No. 12-24、M6，或方孔搭配卡式螺帽（現今最常見）

**IEC 60297** 為 19 吋機架標準的國際採用版本[^rack19]。

### 7.6 搬運重量限制（NIOSH 抬舉方程式）

**NIOSH（National Institute for Occupational Safety and Health，美國國家職業安全衛生研究所）修訂抬舉方程式（Revised NIOSH Lifting Equation, RNLE）** 提供權威的重量限制指引：**載重常數（Load Constant, LC）為 23 kg（公斤）/51 lb（磅）**，代表在**理想條件**下約 75% 女性與 90% 男性可安全抬起的最大重量；建議重量限制（Recommended Weight Limit, RWL）= LC × 各項任務條件的乘數[^niosh]。實務上，18 kg（40 lb）以上的伺服器機箱通常需要雙人搬運或機械輔具，尤其在非理想人因條件下（伸臂、機架高度作業、扭轉姿勢、精密對位）。

Ergo Global 的評估指出：「團隊抬舉並非自動低風險；團隊必須有足夠空間、相容的工作高度、清楚的溝通與穩定路徑。」且「伺服器安裝可能需要與滑軌、螺絲或連接器精密對位；即使是中等負載，當它必須被穩定持住、同時由另一人調整硬體時，也會變得吃力。」[^ergoglobal]

### 7.7 機架作業的人因

機架維修的人因風險隨高度而異[^ergoglobal]：

- **低位置（0–12U）**：增加軀幹彎曲、跪姿，難以安全施力。
- **高位置（30–42U 以上）**：增加肩部負荷、伸臂，需將負載遠離身體支撐。
- **最佳作業區**：頻繁維修的設備應置於機架中段（約 16–30U，即腰至肩高）。
- **精密定位**：伺服器安裝最吃力的往往是對位階段，一邊穩定持住機箱，一邊對齊滑軌與連接器。
- **機械輔具**：伺服器舉升設備（如液壓升降台）可顯著降低手動施力，但須配合走道寬度、機架高度與作業流程。

### 7.8 靜電防護（ANSI/ESD S20.20、ANSI/ESD S1.1）

現場維修的靜電控制主要受 **ANSI（American National Standards Institute，美國國家標準協會）/ESD（Electrostatic Discharge，靜電放電）S20.20** 規範[^esda][^wrist]：

- **腕帶（ANSI/ESD S1.1）**：現場維修人員接地的首要手段，由導電纖維腕帶與含 **1 MΩ（百萬歐姆）限流電阻**（防觸電危險）的接地線構成。
- **必須為有線（tethered）型式**：無線或耗散型腕帶普遍被認為無效。
- **工作站要求**（EN 61340-5-1 / ANSI/ESD S20.20）：靜電耗散工作檯面（對地電阻 1×10⁶ 至 1×10⁹ Ω（歐姆））、人員接地（腕帶或鞋具／地板系統）、共同點接地連接至交流設備接地、適當標示（ANSI/ESD S8.1 三角形伸手斜線符號）。
- **地板／鞋具系統**：需移動時採 ESD 地板搭配 ESD 鞋具，對地電阻 < 1×10⁹ Ω、人體電壓 < 100 V（伏特）（ANSI/ESD STM97.1、STM97.2）。

實務要點：硬碟在安裝前應留在 ESD 袋中；以手或剪刀開袋，**切勿**使用金屬工具或刀片；處置時避免碰觸底部裸露電路板；切勿堆疊硬碟或使其撞擊其他表面；遠離磁性裝置[^netapphdd][^broadcomkb]。

### 7.9 空白面板與氣流

空白面板是關鍵的氣流管理裝置，用於封閉未使用的 U 空間，防止**旁通氣流**（冷氣繞過設備）與**熱氣回流**（設備進氣口吸入排出的熱氣）。ENERGY STAR（美國環保署與能源部推動的節能標章計畫）指引指出：「單一條 12 吋空白面板可降低機架溫度達 20°F（華氏）」，每機架約可省下 1–2% 能源[^energystar]。面板須安裝在未使用的 U 位置前緣，且不得遮蓋伺服器進氣柵、排氣口或所需淨空區[^energystar]。同理，移除 JBOD 元件會顯著改變機櫃內氣流，因此**空槽必須安裝空白面板**才能維持正確散熱；若元件故障但尚無替換品，應讓它留在原位，而非留空[^netapphdd]。

### 7.10 安全鎖具與前飾板

實體存取控制採分層設計：機械式凸輪鎖（基本）、高安全性管狀鎖、限制鑰匙道鎖芯；不可拆卸銷（Non-Removable Pin, NRP）鉸鏈可防止鉸鏈側繞過[^fabcon]。**電子式存取控制**（RFID（Radio Frequency Identification，無線射頻識別）、PIN（Personal Identification Number，個人識別碼）、生物辨識）可提供稽核軌跡（含使用者身分與時間戳）。**帶鎖前飾板**（如 Dell PowerEdge 前飾板）提供實體鎖定面蓋，覆蓋硬碟槽與控制按鈕，防止未授權存取電源／重置開關與硬碟托架[^fabcon]。

需注意的合規框架：SOC 2（System and Organization Controls 2，系統與組織控制第 2 號）Type II（CC6.4）、PCI-DSS（Payment Card Industry Data Security Standard，支付卡產業資料安全標準）v4.0（Requirement 9）、NIST SP 800-53（PE-3）、ISO（International Organization for Standardization，國際標準化組織）27001（Annex A.11）均要求機櫃層級控制[^fabcon]。此外，機櫃**後門**是最常被忽略的存取點，必須獨立可鎖[^fabcon]。

---

## 8. 標準整理

| 標準 | 範疇 | 關鍵關聯 |
|------|------|---------|
| Telcordia GR-63-CORE（Issue 5, 2017） | NEBS（Network Equipment-Building System，網路設備建置系統）實體保護 | 機架間距、走道淨空、地震（Seismic Zone 4，美國高地震風險分區）、振動／衝擊、熱操作範圍 |
| GR-78-CORE（Issue 2） | 電信產品實體設計與製造 | 材料、表面處理、連接器、PWB（Printed Wiring Board，印刷線路板）組裝、ESD 控制、標示、包裝 |
| GR-1089-CORE | NEBS EMC（Electromagnetic Compatibility，電磁相容性）與電氣安全 | 與 GR-63 互補；定義 NEBS Level 1–3 |
| EIA-310-E / EIA-ECA-310 | 19 吋機架尺寸與固定 | 機架單位（1.75 吋）、孔模式、面板寬度 19 吋（482.6 mm（公釐）） |
| IEC 60297 | 電子設備機械結構（19 吋系列） | EIA-310 的國際採用；子架與插入單元尺寸 |
| IEC 62368-1 | AV（Audio/Visual，音訊／視訊）／ICT（Information and Communication Technology，資訊與通訊技術）設備安全 | 設備穩定性、外殼要求、標示、接地 |
| IEC 60073:2002 | 指示器與致動器編碼原則 | LED 顏色編碼（紅=緊急、黃=注意、綠=正常、藍=強制、白=中性） |
| ANSI/ESD S20.20 | ESD 控制計畫建立 | 接地、腕帶、工作檯面、包裝、離子化、訓練 |
| ANSI/ESD S1.1 | 腕帶規格與測試 | 1 MΩ 電阻、接地要求、每日測試 |
| NIST SP 800-88 Rev. 2 | 媒體淨化指引 | Clear／Purge／Destroy 三法 |
| NIOSH 抬舉方程式（RNLE） | 人工抬舉建議重量限制 | 載重常數 23 kg（51 lb）、六項乘數 |
| OCP Open Rack V3 | 開放運算機架規範（Open Rack 標準第 3 版） | 21 吋機架寬、48 mm OpenU（開放機架單位高度，高於標準 1U）、48V 直流匯流排、免工具維修 |

整併自 Telcordia／Wikipedia／ESD Association／NIST／OCP 等來源[^gr63][^rack19][^iec60073][^esda][^nist][^ocp]。

---

## 9. 實際 Runbook 範例

### 9.1 軟體 RAID（mdadm，Wikimedia SRE）

```bash
sudo lshw -class disk                        # 檢查新硬碟是否被偵測
sudo sgdisk -R /dev/sdh /dev/sda             # 從正常碟複製分割表
sudo sgdisk -G /dev/sdh                      # 為新碟產生隨機 GUID（Globally Unique Identifier，全域唯一識別碼）
sudo sgdisk -p /dev/sda && sudo sgdisk -p /dev/sdh   # 稽核確認一致
sudo mdadm --manage /dev/md0 --add /dev/sdh2 # 加入陣列
cat /proc/mdstat                             # 檢查重建狀態
sudo grub-install /dev/sdh                   # 若 /boot 在陣列上，重裝開機程式
```

來源自 Wikimedia 的軟體 RAID 重建指引[^wmmdadm]。

### 9.2 Ceph OSD 更換（Rook-Ceph／Proxmox）

本節為 3.4 節 Ceph 流程的實際 runbook 對照；差異在於此處以 Rook-Ceph／Proxmox 等協調器環境為例。完整的前置確認（`ceph osd tree`、`ceph device light`）與排空等待步驟請見 3.4。

```bash
# 將 OSD（物件儲存守護程序）標記為 out（移出），觸發資料回填
ceph osd out osd.5
# 輪詢確認可安全銷毀
while ! ceph osd safe-to-destroy osd.5; do sleep 10; done
# 銷毀 OSD 並清除 LVM 相關殘留
ceph osd destroy osd.5
ceph-volume lvm zap --destroy /dev/sdX
# 以同一 OSD ID 重建
ceph-volume lvm create --osd-id 5 --data /dev/sdX
ceph -s                                      # 確認回歸 active+clean（啟用且乾淨）
```

Wikimedia 的 Ceph runbook 特別強調：其 cookbook（自動化手冊）會先解析 OSD→主機、檢查存在性與安全停止，將 OSD 對應到實體位置（控制器／機櫃／插槽），標記為 out 觸發 PG（Placement Group，放置群組）排空，再以每 5 分鐘（最長 24 小時）輪詢 `safe-to-destroy`，最後才停止 systemd 單元、自 CRUSH（Controlled Replication Under Scalable Hashing，可擴充雜湊下的受控複製）移除、清除 ID、卸載並移除資料目錄、清除 LVM（Logical Volume Manager，邏輯磁碟區管理員）PV（Physical Volume，實體磁碟區）[^wmceph]。此設計反映大規模環境中「先確認可安全移除、再動手」的核心原則。

---

## 10. 批判性來源反思

本報告的來源可概分為四類，各有其限制：

1. **廠商官方文件（Dell、HPE、NetApp、Broadcom、Supermicro、Infortrend、Promise、QNAP）**：權威性最高、步驟最精確，但屬產品推廣與保固導向，且部分文件（如 HPE D3610 手冊）僅透過第三方彙整站（easymanua.ls、manualsdir）取得，原始 PDF 難以完全驗證；本報告對 LED 定義與步驟等關鍵事實採多廠商交叉比對，以降低單一來源偏誤。

2. **標準規範（IEC 60073、EIA-310、ANSI/ESD S20.20、NIST SP 800-88、NIOSH RNLE、Telcordia GR-63）**：為設計與合規的客觀基礎。惟部分標準（如 EIA-310、GR-63）為付費文件，本報告僅能透過公開摘要與百科條目間接引用，細節可能有落差；IEC 60073 的顏色與閃爍頻率數值來自二手整理，實務仍應以原始標準為準。

3. **SRE／社群 runbook（Wikimedia、Rook-Ceph、Proxmox、Runbook Academy）**：最能反映「現場實際上怎麼做」，具高度實務價值且開源可稽核；但其為特定組織環境（大型機房、軟體定義儲存）之最佳化流程，未必可直接套用於中小型部署。

4. **商用內容農場型來源（部分散熱、機架安全文章）**：用以補充業界慣例與量化數據（如空白面板節能效果），但權威性較低、原始數據出處不明，本報告僅將其用於輔助性說明，並與 ENERGY STAR 等權威來源交叉印證。

整體而言，「一次一顆硬碟」原則、60 秒轉速下降、10 秒插拔間隔、ESD 腕帶須為有線型式、空槽須裝空白面板等關鍵事實，均獲得多個獨立來源一致支持，可信度高。另需強調，硬體 RAID 與軟體定義儲存的操作風險層級不同：控制器層可自動完成 Failover 與重建，管理員僅需確認狀態；軟體層則每一階段皆須手動介入，且抽換前若未正確辨識裝置對應，可能誤拔健康硬碟而使陣列失效。惟各廠商對 LED 顏色與閃爍節奏的實作細節仍存在差異，現場作業務必以該機型的最新官方手冊為準。

---

## 參考文獻

[^jbodraid]: Server-Hardware. (n.d.). JBOD vs RAID: What's the difference? Retrieved 2026-12-11, from https://www.server-hardware.com/knowledge/jbod-vs-raid/
[^trenton]: Trenton Systems. (n.d.). JBOD vs. RAID: What are the differences? Retrieved 2026-12-11, from https://www.trentonsystems.com/en-us/resource-hub/blog/jbod-vs-raid-what-are-the-differences
[^infortrend]: Infortrend. (n.d.). JBOD product line (SAS and NVMe JBOF expansion enclosures). Retrieved 2026-12-11, from https://www.infortrend.com/global/products/JB
[^supermicro]: Supermicro. (n.d.). SC946SE2C-R1K66JBOD 4U 60-bay JBOD chassis. Retrieved 2026-12-11, from https://www.supermicro.com/en/products/chassis/4U/946/SC946SE2C-R1K66JBOD
[^promise]: Promise Technology. (n.d.). VTrak J5000 series 12Gb/s SAS JBOD. Retrieved 2026-12-11, from https://www.promise.com/Products/VTrak/J5000
[^qnap]: QNAP. (n.d.). TL-D800S 8-bay SATA JBOD enclosure. Retrieved 2026-12-11, from https://www.qnap.com/en/product/tl-d800s
[^hped3610]: HPE. (n.d.). HPE D3610 disk enclosure user guide (drives, LEDs, deployment types, cascading). Retrieved 2026-12-11, from https://www.easymanua.ls/hpe/d3610/manual
[^hpe3700]: HPE. (n.d.). HP D3700 disk enclosure maintenance and service guide (drive replacement and rebuild). Retrieved 2026-12-11, from https://www.easymanua.ls/hp/d3700/manual
[^hpe2600]: HPE. (n.d.). HP StorageWorks D2600/D2700 disk enclosure user guide. Retrieved 2026-12-11, from https://www.easymanua.ls/hp/d2700/manual
[^dellmd1400]: Dell. (n.d.). Dell PowerVault MD1400 storage hardware owner's manual. Retrieved 2026-12-11, from https://www.manualshelf.com/manual/dell/storage-md1400/owners-manual-english.html
[^dellmd1200]: Dell. (n.d.). Dell PowerVault MD1200 hardware owner's manual. Retrieved 2026-12-11, from https://www.manualsdir.com/manuals/620168/dell-powervault-md1200.html
[^netapphdd]: NetApp. (n.d.). Hot-swap a drive: DS224C and DS212C disk shelves. Retrieved 2026-12-11, from https://docs.netapp.com/us-en/ontap-systems/sas3/service-hot-swap-drive-ds224c-ds212c.html
[^netapphotadd]: NetApp. (n.d.). Hot-add a SAS shelf with IOM12 modules. Retrieved 2026-12-11, from https://docs.netapp.com/us-en/ontap-systems/sas3/install-hot-add-shelf.html
[^netappadddisks]: NetApp. (n.d.). Add capacity to a local tier (aggregate) in ONTAP. Retrieved 2026-12-11, from https://docs.netapp.com/us-en/ontap/disks-aggregates/add-disks-local-tier-aggr-task.html
[^netapprma]: NetApp. (n.d.). Part return and replacements (RMA). Retrieved 2026-12-11, from https://mysupport.netapp.com/site/info/rma
[^netappfw]: NetApp. (n.d.). How to upgrade disk firmware (ONTAP). Retrieved 2026-12-11, from https://kb.netapp.com/on-prem/ontap/OHW/OHW-KBs/How_to_upgrade_disk_firmware
[^eseriesfw]: NetApp. (n.d.). E-Series: Upgrade drive firmware task. Retrieved 2026-12-11, from https://docs.netapp.com/us-en/e-series/upgrade-santricity/upgrade-drive-firmware-task.html
[^netappsanitize]: NetApp. (n.d.). Sanitize disks task (ONTAP maintenance mode). Retrieved 2026-12-11, from https://docs.netapp.com/us-en/ontap/disks-aggregates/sanitize-disk-maintenance-mode-task.html
[^eseriesdrive]: NetApp. (n.d.). E-Series EF600 drive drawer replacement (DE460C). Retrieved 2026-12-11, from https://docs.netapp.com/us-en/e-series/maintenance-ef600/drive-drawer-de460c-replace.html
[^broadcomoce]: Broadcom. (n.d.). MegaRAID 8 tri-mode: Task rates (Reconstruction Rate for online capacity expansion). Retrieved 2026-12-11, from https://techdocs.broadcom.com/us/en/storage-and-ethernet-connectivity/enterprise-storage-solutions/megaraid8-tri-mode-software/1-0/MR8-HII_Configuration_Utility/v11670430/v11671338.html
[^broadcomkb]: Broadcom. (n.d.). Finding and replacing failed drives in JBOD. Retrieved 2026-12-11, from https://knowledge.broadcom.com/external/article/173756/finding-and-replacing-failed-drives-in-j.html
[^storcli]: Thomas-Krenn. (n.d.). StorCLI commands. Retrieved 2026-12-11, from https://www.thomas-krenn.com/en/wiki/StorCLI_commands
[^storclierase]: Broadcom. (n.d.). StorCLI secure erase commands. Retrieved 2026-12-11, from https://techdocs.broadcom.com/us/en/storage-and-ethernet-connectivity/enterprise-storage-solutions/storcli-12gbs-megaraid-tri-mode/1-0/v11869215/v11673749/v11675603/v11675989.html
[^dellpatrol]: Alskyline. (n.d.). Dell PERC patrol read and consistency check guide. Retrieved 2026-12-11, from https://alskyline.com/kb/dell-perc-patrol-read-consistency-check
[^techseller]: Tech Seller USA. (n.d.). Patrol reads, consistency checks, and bit rot. Retrieved 2026-12-11, from https://techsellerusa.com/blogs/guides/patrol-reads-consistency-checks-and-bit-rot
[^winfw]: Microsoft. (n.d.). Update firmware on a drive (Windows Server). Retrieved 2026-12-11, from https://learn.microsoft.com/en-us/windows-server/storage/update-firmware
[^nist]: NIST. (2025). Guidelines for media sanitization (NIST SP 800-88 Rev. 2). Retrieved 2026-12-11, from https://csrc.nist.gov/pubs/sp/800/88/r2/final
[^cab]: ManageEngine. (n.d.). ITIL change advisory board (CAB). Retrieved 2026-12-11, from https://www.manageengine.com/products/service-desk/it-change-management/cab-change-advisory-board.html
[^wmtrouble]: Wikimedia. (n.d.). SRE/Dc-operations/Hardware troubleshooting runbook. Retrieved 2026-12-11, from https://wikitech.wikimedia.org/wiki/SRE/Dc-operations/Hardware_Troubleshooting_Runbook
[^wmmdadm]: Wikimedia. (n.d.). SRE/Dc-operations/Sw raid rebuild directions. Retrieved 2026-12-11, from https://wikitech.wikimedia.org/wiki/SRE/Dc-operations/Sw_raid_rebuild_directions
[^wmperc]: Wikimedia. (n.d.). PERCCli. Retrieved 2026-12-11, from https://wikitech.wikimedia.org/wiki/PERCCli
[^wmceph]: Wikimedia. (n.d.). Data Platform/Systems/Ceph/Troubleshooting. Retrieved 2026-12-11, from https://wikitech.wikimedia.org/wiki/Data_Platform/Systems/Ceph/Troubleshooting
[^wmerase]: Wikimedia. (n.d.). SRE/Dc-operations/Securely erasing media. Retrieved 2026-12-11, from https://wikitech.wikimedia.org/wiki/SRE/Dc-operations/Securely_Erasing_Media
[^zfsreplace]: OpenZFS. (n.d.). zpool-replace manual page. Retrieved 2026-12-11, from https://openzfs.github.io/openzfs-docs/man/master/8/zpool-replace.8.html
[^zfsscrub]: OpenZFS. (n.d.). zpool-scrub manual page. Retrieved 2026-12-11, from https://openzfs.github.io/openzfs-docs/man/master/8/zpool-scrub.8.html
[^zfslayout]: OpenZFS. (n.d.). Changing pool layout. Retrieved 2026-12-11, from https://openzfs.github.io/openzfs-docs/Basic%20Concepts/Pool%20Structure/Changing%20Pool%20Layout.html
[^cephosd]: Ceph. (n.d.). Adding/removing OSDs. Retrieved 2026-12-11, from https://docs.ceph.com/en/latest/rados/operations/add-or-rm-osds/
[^cephdrain]: Ceph. (2014). The difference between ceph osd reweight and ceph osd crush reweight. Retrieved 2026-12-11, from https://ceph.io/en/news/blog/2014/difference-between-ceph-osd-reweight-and-ceph-osd-crush-reweight/
[^netappkb]: NetApp. (n.d.). Can disks be removed from the aggregate. Retrieved 2026-12-11, from https://kb.netapp.com/on-prem/ontap/Ontap_OS/OS-KBs/Can_disks_be_removed_out_from_the_aggregate
[^netappsmg]: NetApp. (n.d.). Removing disks from an aggregate (ONTAP storage management guide). Retrieved 2026-12-11, from https://documents.uow.edu.au/~blane/netapp/ontap/smg/provisioning/task/t_oc_prov_disk-removing.html
[^netappmodify]: NetApp. (n.d.). storage aggregate modify (ONTAP CLI reference). Retrieved 2026-12-11, from https://docs.netapp.com/us-en/ontap-cli/storage-aggregate-modify.html
[^intelraid]: Intel. (n.d.). RAID online capacity expansion and RAID level migration transition matrix. Retrieved 2026-12-11, from https://www.intel.com/content/www/us/en/support/articles/000023761/server-products.html
[^zfsdetach]: OpenZFS. (n.d.). zpool-detach manual page. Retrieved 2026-12-11, from https://openzfs.github.io/openzfs-docs/man/master/8/zpool-detach.8.html
[^zfsremove]: OpenZFS. (n.d.). zpool-remove manual page. Retrieved 2026-12-11, from https://openzfs.github.io/openzfs-docs/man/master/8/zpool-remove.8.html
[^zfsfeatures]: OpenZFS. (n.d.). zpool-features manual page (device_removal). Retrieved 2026-12-11, from https://openzfs.github.io/openzfs-docs/man/master/7/zpool-features.7.html
[^mdadm]: Linux man-pages project. (n.d.). mdadm(8) — manage MD devices. Retrieved 2026-12-11, from https://man7.org/linux/man-pages/man8/mdadm.8.html
[^zfsstatus]: OpenZFS. (n.d.). zpool-status manual page. Retrieved 2026-12-11, from https://openzfs.github.io/openzfs-docs/man/master/8/zpool-status.8.html
[^zfsonline]: OpenZFS. (n.d.). zpool-online manual page. Retrieved 2026-12-11, from https://openzfs.github.io/openzfs-docs/man/master/8/zpool-online.8.html
[^kernelscsi]: The Linux Kernel Documentation. (n.d.). SCSI subsystem (/sys/class/scsi_host/*/scan). Retrieved 2026-12-11, from https://docs.kernel.org/scsi/
[^lsblk]: util-linux. (n.d.). lsblk(8) — list block devices. Retrieved 2026-12-11, from https://man7.org/linux/man-pages/man8/lsblk.8.html
[^cephdevices]: Ceph. (n.d.). Device management (ceph device ls, ceph device light). Retrieved 2026-12-11, from https://docs.ceph.com/en/latest/rados/operations/devices/
[^cephhealth]: Ceph. (n.d.). Health checks and OSD flags (noout, nobackfill, norebalance, noscrub, nodeep_scrub). Retrieved 2026-12-11, from https://docs.ceph.com/en/latest/rados/operations/health-checks/
[^cephorchosd]: Ceph. (n.d.). Cephadm OSD service (ceph orch osd rm, ceph orch daemon add osd). Retrieved 2026-12-11, from https://docs.ceph.com/en/latest/cephadm/services/osd/
[^cephvolume]: Ceph. (n.d.). ceph-volume manual (lvm zap, lvm create, lvm list). Retrieved 2026-12-11, from https://docs.ceph.com/en/latest/man/8/ceph-volume/
[^rossmann]: Rossmann Group. (n.d.). RAID rebuild failure causes and recovery. Retrieved 2026-12-11, from https://rossmanngroup.com/home/problems/raid-rebuild-failed-recovery/
[^runbookceph]: Runbook Academy. (n.d.). Proxmox Ceph day-2 runbook. Retrieved 2026-12-11, from https://runbook.academy/courses/proxmox/lessons/viii-ceph-day2/
[^hotswap]: Wikipedia. (n.d.). Hot swapping. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/Hot_swapping
[^rack19]: Wikipedia. (n.d.). 19-inch rack. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/19-inch_rack
[^rackunit]: Wikipedia. (n.d.). Rack unit. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/Rack_unit
[^cablemgmt]: Wikipedia. (n.d.). Cable management. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/Cable_management
[^wrist]: Wikipedia. (n.d.). Antistatic wrist strap. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/Antistatic_wrist_strap
[^iec60073]: Viox. (n.d.). IEC 60073 color code for push button indicators. Retrieved 2026-12-11, from https://viox.com/iec-60073-color-code-push-button-indicator/
[^esda]: ESD Association. (n.d.). ESD fundamentals, Part 3: Basic ESD control procedures and materials. Retrieved 2026-12-11, from https://www.esda.org/esd-overview/esd-fundamentals/part-3-basic-esd-control-procedures-and-materials/
[^energystar]: ENERGY STAR. (n.d.). Manage airflow for cooling efficiency. Retrieved 2026-12-11, from https://www.energystar.gov/products/data_center_equipment/16-more-ways-cut-energy-waste-data-center/manage-airflow-cooling-efficiency
[^niosh]: CCOHS. (n.d.). NIOSH lifting equation: Calculating the recommended weight limit. Retrieved 2026-12-11, from https://www.ccohs.ca/oshanswers/ergonomics/niosh/calculating_rwl.html
[^ergoglobal]: Ergo Global. (n.d.). Data centre server lifting ergonomics. Retrieved 2026-12-11, from https://ergoglobal.com/data-centre-server-lifting-ergonomics/
[^fabcon]: Fabcon. (n.d.). Server rack enclosure security features. Retrieved 2026-12-11, from https://fabcon.com/articles/sheet-metal-fabrication/server-rack-enclosure-security-features/
[^gr63]: Electron Metal. (n.d.). Bellcore/Telcordia GR-63-CORE compliance guide for data centers. Retrieved 2026-12-11, from https://electronmetal.ca/blogs/news/bellcore-gr-63-core-compliance-guide-data-center
[^ocp]: Open Compute Project. (n.d.). Open Rack V3 specification. Retrieved 2026-12-11, from https://www.opencompute.org/
