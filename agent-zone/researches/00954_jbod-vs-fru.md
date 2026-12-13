# JBOD 與 FRU 的關聯性、差異與相似之處

## 摘要

JBOD（Just a Bunch Of Disks，直譯為「只是一堆磁碟」）與 FRU（Field Replaceable Unit，現場可更換單元）是兩個來自不同層面的術語：前者描述的是一種**儲存架構／裝置的組織方式**，後者描述的是一種**硬體元件的可維修性設計概念**。兩者並非同一分類軸上的對立概念，但在企業級儲存裝置（特別是磁碟櫃／磁碟擴充櫃，disk shelf）中緊密交會：JBOD 機箱內的每一顆硬碟、電源供應器、風扇與 I/O 模組，通常都被設計成 FRU。本報告將先分別定義兩者，再分析其關聯、差異與相似之處。

---

## 一、什麼是 JBOD

### 1.1 定義

JBOD 是「Just a Bunch Of Disks」或「Just a Bunch Of Drives」的縮寫，指一種「使用多顆硬碟、並將其以個別裝置形式暴露出來」的架構[^jbodwiki]。這些硬碟可以被**各自獨立看待**，也可以透過邏輯卷管理器（如 LVM、mdadm）或支援跨裝置的檔案系統（如 btrfs）合併為單一或多個邏輯卷[^jbodwiki]。

當多顆磁碟被端對端串接、外觀上如同單一大磁碟時，這種組態被稱為 **SPAN** 或 **BIG**，也就是所謂的「串接（concatenation）」或「線性（linear）」模式[^jbodwiki]。

### 1.2 JBOD 與 RAID 的差異

JBOD 常被拿來與 RAID 對比，關鍵差異如下[^jbodwiki][^jbodwd]：

| 面向 | JBOD | RAID |
|------|------|------|
| 冗餘 | 無；任一硬碟故障即該卷／該碟資料遺失 | 依等級提供鏡像或同位元檢查等冗餘 |
| 效能 | 無等量分割（striping），速度不會如 RAID 0 般倍增 | RAID 0/5/6/10 將資料分散於多碟以提升吞吐量 |
| 容量利用 | 所有硬碟容量完整可用，容量直接相加 | 常需犧牲部分容量（鏡像複製或同位元） |
| 硬碟混用 | 可自由混用不同容量、型號、速度的硬碟 | 通常要求硬碟容量相近，否則浪費空間 |
| 典型用途 | 大量儲存、歸檔、視訊監控、nearline 儲存 | 效能敏感工作負載、資料庫、虛擬化、關鍵任務 |

維基百科指出，串接卷不提供任何冗餘，因此「單一硬碟故障即等於整個邏輯卷故障」；且其速度不會像 RAID 0 一樣倍增；不過其容量不受最小硬碟容量乘上硬碟數的限制，而是直接累加，也不要求所有硬碟容量相同[^jbodwiki]。

### 1.3 企業環境中的 JBOD 磁碟櫃

在企業環境中，JBOD 常以「磁碟櫃（enclosure／disk shelf）」的形式出現，用來擴充伺服器的儲存容量，並可透過菊花鏈（daisy-chaining）串接更多磁碟櫃來擴充[^jbodwiki]。這種磁碟櫃本質上是一組具備電源、散熱與連線能力的機箱，本身通常**不含（或僅含極少的）RAID 控制器邏輯**，硬碟以個別裝置形式暴露給主機，由主機端的軟體（如 ZFS、Ceph、LVM、btrfs）負責冗餘與資料管理[^jbodwiki]。

在部分 RAID 控制器／HBA 上，也提供所謂的「JBOD 模式」：控制器以**直通（pass-through）**方式，讓作業系統直接存取未經 RAID 抽象化的實體硬碟。Oracle 的文件說明：「JBOD 模式允許作業系統直接存取硬碟，而不需先在硬碟上建立 RAID 卷。若未啟用 JBOD 模式，作業系統在硬碟被納入 RAID 卷之前無法看見該硬碟。」[^jbodoracle] 此時每顆硬碟與作業系統裝置節點呈 1:1 對應，可被個別定位與替換，無須陣列重建[^jbodwd]。

---

## 二、什麼是 FRU

### 2.1 定義

FRU（Field Replaceable Unit，現場可更換單元）的定義為：「一種印刷電路板、零件或組件，可從電腦或其他電子設備上迅速且輕易地移除，並由使用者或技術人員就地更換，而無須將整個產品或系統送回維修廠。」[^fruwiki]

FRU 的設計目的，是讓「缺乏深入產品知識的技術人員也能隔離故障並更換故障元件」[^fruwiki]。一個系統中 FRU 的**粒度（granularity）**，會影響整體擁有成本（TCO）、備品庫存策略、診斷工具的設計、現場人員的訓練需求，以及終端使用者是否能自行更換等因素[^fruwiki]。

### 2.2 常見的 FRU 範例

伺服器與電腦中常見的 FRU 包括：電源供應器（PSU）、記憶體模組（RAM DIMM）、硬碟／SSD、散熱風扇與散熱片、主機板／系統板、網路介面卡（NIC）、處理器模組（CPU）與電池模組等[^frutarget]。

### 2.3 FRU 與 CRU 的區別

與 FRU 密切相關的另一個詞是 **CRU（Customer Replaceable Unit，客戶可更換單元）**。兩者差別主要在於**由誰執行更換**[^ibmcru]：

| 面向 | FRU（現場可更換單元） | CRU（客戶可更換單元） |
|------|----------------------|----------------------|
| 由誰更換 | 受訓的服務技術人員 | 終端使用者／客戶 |
| 工具需求 | 可能需要專用工具 | 通常免工具或僅需一般工具 |
| 範例 | 主機板、背板（backplane）、配電板 | 硬碟、電源供應器、記憶體、風扇 |
| 保固風險 | 未受訓者自行更換風險較高 | 設計上允許使用者自行更換 |

IBM 明確指出：「CRU 是客戶可更換單元……客戶預期在無需 IBM 現場服務人員協助下自行更換標示為 CRU 的零件。然而，FRU 則需要由 IBM 服務人員或 IBM 授權的保固服務供應商執行更換。」[^ibmcru] 部分廠商（如 Lenovo）還進一步將 CRU 細分為 **Tier 1**（使用者必須自行更換）與 **Tier 2**（使用者可自行更換，或由廠商免費代為更換）[^ibmcru]。

### 2.4 FRU 與 IPMI FRU 資訊

在伺服器管理中，FRU 一詞也延伸指涉一種標準化的資料儲存格式。FRU 資料通常儲存於 EEPROM（常透過 SMBus 存取），並遵循 IPMI（Intelligent Platform Management Interface）的「Platform Management FRU Information Storage Definition」格式[^fruwiki]。此格式以一個 8 位元組的通用標頭（Common Header）開頭，指向最多五個區域（Internal Use、Chassis Info、Board Info、Product Info、MultiRecord），各自存放製造商、產品名稱、序號、料號與製造日期等盤點資訊[^fruwiki]。維基百科指出，現今 FRU 儲存裝置已不僅用於識別 FRU 本身，「還包含系統序號、MAC 位址，甚至安全資訊等關鍵系統資訊的備份副本」[^fruwiki]。管理工具如 `ipmitool` 可透過 `ipmitool fru print` 讀取並解碼這些資訊。

---

## 三、JBOD 與 FRU 的關聯性

JBOD 與 FRU 之間最直接的關聯，出現在**企業級磁碟櫃（JBOD 機箱）的硬體設計與維修**上。兩者交會於「可現場維修的儲存硬體」這個場景：

1. **JBOD 磁碟櫃內的元件本身就是 FRU／CRU。** 典型的 JBOD／磁碟櫃機箱包含：多顆硬碟（置於熱插拔硬碟托盤中）、背板（backplane／midplane）、SAS 擴充器模組（I/O 模組）、備援且可熱插拔的電源供應器與風扇模組，以及負責環境監控的機箱管理控制器[^jbodwiki][^jbodwd]。這些元件大多被設計為可現場更換的 FRU 或 CRU。

2. **FRU 設計讓 JBOD 磁碟櫃能就地維修。** FRU 的核心理念，是讓技術人員不需將整個機箱送回維修廠，就能在客戶端更換故障元件，並以「拆換（remove and replace）」取代逐顆晶片診斷，進而縮短停機時間、降低整體擁有成本[^fruwiki]。

3. **硬碟是最典型的交會點。** 在 JBOD 架構下，每顆硬碟以個別裝置形式呈現，更換時無須進行 RAID 陣列重建，僅影響該顆硬碟的資料[^jbodwd]。在伺服器廠商的分類中，硬碟幾乎普遍被歸類為 CRU（客戶可更換單元），可由使用者自行熱插拔更換——這正是 JBOD「個別定位、個別替換」特性在維修層面的體現[^ibmcru][^oraclecru]。

4. **FRU 料號與盤點管理。** 每款硬碟常被賦予專屬的 FRU 料號，作為「可庫存的維修備品」識別碼，有別於硬碟本身的型號或序號。當磁碟櫃中的硬碟故障時，技術人員以 FRU 料號訂購替換品，以確保與該機箱的韌體、背板與 I/O 模組相容[^fruwiki]。

下圖說明 JBOD 磁碟櫃與 FRU 概念的對應關係：

```mermaid
graph TD
    A[JBOD 磁碟櫃 / 磁碟擴充櫃] --> B[硬碟 HDD/SSD<br/>通常為 CRU]
    A --> C[SAS 擴充器 / I/O 模組<br/>通常為 FRU]
    A --> D[電源供應器 PSU<br/>可熱插拔]
    A --> E[散熱風扇模組<br/>可熱插拔]
    A --> F[背板 / 中板<br/>通常為 FRU]
    A --> G[機箱管理控制器<br/>負責環境監控]

    B --> H[可個別定位與替換<br/>無需陣列重建]
    C --> I[現場技術人員更換]
    D --> I
    E --> I
    F --> I
```

---

## 四、JBOD 與 FRU 的差異

儘管在磁碟櫃場景中緊密相關，JBOD 與 FRU 本質上屬於**不同分類軸**的概念，差異如下：

| 面向 | JBOD | FRU |
|------|------|-----|
| 概念類別 | 儲存**架構／組態**（多顆硬碟如何組織與呈現） | 硬體**可維修性設計**（元件能否就地更換） |
| 回答的問題 | 「這些磁碟如何被組合與暴露給主機？」 | 「這個元件故障時該如何、由誰更換？」 |
| 涉及層級 | 系統／儲存層 | 元件／零件層 |
| 是否為實體物件 | 否，是一種配置方式或一類裝置的統稱 | 是，指實際的硬體零件或組件 |
| 相反／對照概念 | RAID（具冗餘與效能的磁碟陣列） | CRU（客戶可自行更換）、或需回廠維修的元件 |
| 核心關注點 | 容量、冗餘、效能、成本 | 停機時間、維修性、備品策略、TCO |

換言之，JBOD 描述的是「**怎麼用**這些磁碟」，FRU 描述的是「**怎麼修**這些零件」。一個 JBOD 磁碟櫃可以全部由 FRU／CRU 元件組成，但 JBOD 本身不是一個 FRU；同樣地，一顆硬碟是 FRU／CRU，但它的存在本身並不構成 JBOD 架構。

---

## 五、相似之處

1. **皆服務於「降低停機與總擁有成本」的目標。** JBOD 透過簡單、可個別替換硬碟的架構降低管理複雜度與成本[^jbodwd]；FRU 透過就地更換故障元件、避免整機送修來降低停機與維修成本[^fruwiki]。

2. **皆強調模組化與可替換性。** JBOD 磁碟櫃以模組化機箱容納眾多可插拔硬碟；FRU 哲學則是把系統拆解為可獨立拆換的模組（硬碟、PSU、風扇、I/O 模組）[^fruwiki][^jbodwd]。

3. **皆與「熱插拔」高度相關。** 企業級 JBOD 磁碟櫃的硬碟、電源與風扇多支援熱插拔；而 FRU 若同時具備熱插拔能力，即可在系統持續運作下更換[^jbodwd]。不過需注意：FRU／CRU 的標示**並不保證**該元件能在開機狀態下移除，仍須個別確認其散熱、電氣與冗餘條件[^fruwiki]。

4. **皆常見於企業級／資料中心儲存產品。** 兩者的應用場景高度重疊，都圍繞著伺服器、磁碟櫃與資料中心儲存基礎設施[^jbodwiki][^frutarget]。

---

## 六、結論

JBOD 與 FRU 並非同一層次的概念，也不互為對立或替代關係。JBOD 是一種**儲存架構**，描述多顆硬碟以個別裝置或串接方式被組織與提供給主機；FRU 則是一種**硬體可維修性設計原則**，描述元件能在現場被快速更換。

兩者在企業級儲存磁碟櫃（JBOD 機箱）中交會：此類機箱的硬碟、電源、風扇與 I/O 模組等，通常都被設計為可現場更換的 FRU（或由使用者更換的 CRU），而 JBOD「個別定位、個別替換、無需陣列重建」的特性，正是這些 FRU 設計在儲存架構上的具體展現。理解這兩個概念的差異，有助於在規劃儲存架構與維修策略時，釐清「如何組織磁碟」與「如何維修零件」這兩個不同層面的問題。

---

## 參考資料

[^jbodwiki]: Non-RAID drive architectures. (n.d.). In *Wikipedia*. Retrieved 2026-12-13, from https://en.wikipedia.org/wiki/Non-RAID_drive_architectures

[^jbodwd]: Western Digital. (n.d.). *What is JBOD? Benefits, limitations, and use cases*. Retrieved 2026-12-13, from https://www.westerndigital.com/solutions/raid/what-is-jbod

[^jbodoracle]: Oracle. (n.d.). *Enable or disable JBOD mode*. Retrieved 2026-12-13, from https://docs.oracle.com/en/servers/management/hardware-management-pack/2.4/cli-tools-guide/enable-or-disable-jbod-mode.html

[^fruwiki]: Field-replaceable unit. (n.d.). In *Wikipedia*. Retrieved 2026-12-13, from https://en.wikipedia.org/wiki/Field-replaceable_unit

[^frutarget]: TechTarget. (n.d.). *What is a field-replaceable unit (FRU)?* Retrieved 2026-12-13, from https://www.techtarget.com/it-infrastructure/definition/field-replaceable-unit-FRU

[^ibmcru]: IBM. (n.d.). *Customer replaceable units (CRU) frequently asked questions (FAQ) — IBM BladeCenter and System x*. Retrieved 2026-12-13, from https://www.ibm.com/support/pages/customer-replaceable-units-cru-frequently-asked-questions-faq-ibm-bladecenter-and-system-x

[^oraclecru]: Oracle. (n.d.). *List of customer replaceable units and field replaceable units (Sun Fire X4640 server service manual)*. Retrieved 2026-12-13, from https://docs.oracle.com/cd/E19273-01/html/821-0243/gizpi.html
