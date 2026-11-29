# 領域驅動設計 (Domain-Driven Design, DDD) 導論

## 摘要

領域驅動設計（Domain-Driven Design，以下簡稱 DDD）是一套以「領域模型」為核心的軟體開發方法論，由 Eric Evans 於 2003 年提出[^evans-book]。其核心主張是：軟體專案真正困難的部分通常不是技術，而是領域本身的複雜度；因此開發團隊應與領域專家共同建立一個嚴謹、共享的模型，並讓該模型驅動程式碼結構與團隊溝通方式[^fowler-ddd]。本報告依序介紹 DDD 的起源、核心概念、戰略設計與戰術設計、常見的軟體架構整合方式、批評與限制，以及 2003 年以降的演進脈絡，所有事實均標註可追溯的來源。

---

## 一、起源與定位

### 1.1 原始著作

DDD 一詞由 Eric Evans 在其同名著作中提出。該書全名為 *Domain-Driven Design: Tackling Complexity in the Heart of Software*，由 Addison-Wesley 於 2003 年出版，ISBN 為 978-0-321-12521-7[^evans-book]。書中序言署名地點與時間為「San Francisco, California, March 2003」[^evans-book]。

Martin Fowler 對 DDD 的定位描述如下：

> DDD 是一種軟體開發取向，它將開發重心放在「編寫一個對領域流程與規則有豐富理解的領域模型」之上[^fowler-ddd]。

換言之，DDD 不是一套框架或函式庫，而是一種**設計思維**，包含詞彙（patterns）、協作方式（與領域專家溝通）與組織原則（團隊與系統邊界的對應）[^fowler-ddd]。

### 1.2 為什麼需要 DDD

多數系統的技術難度並非來自程式語言或基礎設施，而是來自領域規則本身：保險的核保邏輯、物流的配送排程、金融的交易規則等，這些規則彼此交織、充滿例外，才是系統複雜度的主要來源[^fowler-ddd]。DDD 的回應方式是：把這些規則顯式地建模，並讓模型成為程式碼與人類語言的共同基礎[^fowler-ddd][^fowler-ul]。

```mermaid
mindmap
  root((Domain-Driven<br/>Design))
    核心支柱
      Ubiquitous Language 通用語言
      Strategic Design 戰略設計
      Tactical Design 戰術設計
    戰略設計
      Subdomain 子領域
      Bounded Context 限界脈絡
      Context Map 脈絡圖
    戰術設計
      Entity 實體
      Value Object 值物件
      Aggregate 聚合
      Domain Event 領域事件
      Domain Service 領域服務
      Repository 儲存庫
      Factory 工廠
      Module 模組
```

---

## 二、核心概念

### 2.1 Ubiquitous Language（通用語言）

**定義**：在一個限界脈絡（Bounded Context）之內，由開發者與領域專家共同建立並持續維護的一套嚴謹共享詞彙。這套詞彙同時出現在對話、文件與程式碼之中[^fowler-ul]。

Martin Fowler 於 2006 年指出，通用語言應以軟體中的領域模型為基礎，因此必須嚴謹，因為軟體無法容納模糊性；他也強調，在與領域專家的對話中使用通用語言，本身就是測試該語言（以及模型）是否正確的重要方式[^fowler-ul]。語言與模型應隨著團隊對領域理解的加深而共同演化[^fowler-ul]。

**實務要點**：

- 每個限界脈絡擁有自己的通用語言；同一個詞在不同脈絡中可能代表不同概念[^fowler-bc]。
- 程式碼中的類別名稱與方法名稱應與領域專家使用的詞彙一致，例如使用 `Order.Place()` 而非 `Order.UpdateStatus()`；事件使用過去式命名，例如 `OrderPlaced`[^jovanovic-ul]。
- 通用語言的使用會**強制精確化**：當領域專家說「訂單處理好了」時，建模對話會迫使對方釐清究竟是指已付款、已出貨、已送達，或已過退貨期[^jovanovic-ul]。
- 避免以技術語彙取代領域語彙，例如以 `InsertOrder()` 取代 `PlaceOrder()`，或以 `OrderDTO` 取代 `OrderSummary`[^jovanovic-ul]。

### 2.2 Bounded Context（限界脈絡）

**定義**：一個明確的邏輯邊界，在此邊界內，特定的領域模型與其通用語言保持一致。同一個現實概念（例如「客戶」）在不同限界脈絡中可以擁有完全不同的模型[^fowler-bc]。

Martin Fowler 將限界脈絡稱為 DDD 的「中央模式」，並指出 DDD 戰略設計章節的主題正是「如何處理大型模型與大型團隊」；DDD 的作法是將大型模型切分為多個限界脈絡，並明確記錄它們之間的相互關係[^fowler-bc]。維基百科亦記載，DDD 反對「單一統一模型」的想法，而是將大型系統切分為多個限界脈絡，各自擁有自己的模型[^wikipedia-ddd]。

**範例對照**：

| 限界脈絡 | 「客戶」模型的內容 |
|---|---|
| 銷售脈絡 | 姓名、公司、購買紀錄、偏好 |
| 帳務脈絡 | 付款方式、帳單地址、信用額度 |

### 2.3 Context Map（脈絡圖）

**定義**：一種高層次圖示，用來記錄系統中各限界脈絡之間的關係：誰是上游（upstream）、誰是下游（downstream），以及彼此之間採用的整合與翻譯策略[^jovanovic-cm]。

**上下游的語意**：上游的決策（模型、結構描述、發布時程）會流向並影響下游，而下游承受這些變更的成本；因此上下游描述的是「影響力方向」，而不是單純的資料流向[^jovanovic-cm]。

### 2.4 戰略設計與戰術設計

DDD 的實作內容可分為兩個層次[^jovanovic-strat]：

```mermaid
flowchart LR
    subgraph S["Strategic Design 戰略設計"]
        S1["商業優先級與投資決策"]
        S2["Subdomain 分類"]
        S3["Bounded Context 邊界"]
        S4["Context Map 關係與團隊互動"]
    end
    subgraph T["Tactical Design 戰術設計"]
        T1["限界脈絡內部的程式碼建構區塊"]
        T2["一致性與不變量的強制執行"]
        T3["Entity / Value Object / Aggregate"]
        T4["Domain Event / Domain Service"]
    end
    S -->|決定邊界與優先順序| T
    T -->|回饋模型可行性| S
```

| 面向 | 戰略設計 (Strategic) | 戰術設計 (Tactical) |
|---|---|---|
| 焦點 | 商業優先級、模型邊界、團隊協作 | 限界脈絡內部的行為與一致性 |
| 主要工具 | 子領域、限界脈絡、脈絡圖 | 實體、值物件、聚合、領域事件 |
| 關鍵提問 | 哪個模型屬於哪個脈絡？ | 這條規則應該在哪裡強制執行？ |
| 主要參與者 | 領域專家、開發者、負責團隊 | 領域專家與開發者共同實作行為 |

戰略設計負責決定「要投資在哪裡」與「邊界在哪裡」；戰術設計則負責「在邊界內如何實作」[^jovanovic-strat]。

### 2.5 子領域分類（Core / Supporting / Generic）

子領域（Subdomain）是「領域」的細分，Eric Evans 以「蒸餾（Distillation）」的概念主張：應把最佳的設計資源集中在最重要的地方[^vaadin-ddd]。

| 類型 | 定義 | 建議策略 |
|---|---|---|
| **Core Domain（核心領域）** | 使組織與競爭對手區隔的獨特能力；缺少它組織將無法成功 | 最高優先級，投入最佳人力，自行建模開發 |
| **Supporting Subdomain（支援子領域）** | 組織成功所需，但不具區分性，且無法直接購買現成方案 | 在現有方案基礎上適度客製，中等投入 |
| **Generic Subdomain（通用子領域）** | 不具組織特殊性、但整體方案仍需具備的領域（如身分驗證、通知） | 直接採用現成軟體或開源方案，最低投入 |

同一個子領域在不同組織中可能被歸為不同類型：身分管理對多數公司是通用子領域，但對專門提供身分管理的公司就是核心領域[^vaadin-ddd]。一個實用的判斷流程是：能否直接購買現成產品而不損害競爭優勢（若是，則為通用子領域）→ 業務邏輯是否簡單（若是，則為支援子領域）→ 否則即為核心領域[^lazebny-sub]。

---

## 三、戰略設計的脈絡圖模式

Eric Evans 定義了一組脈絡圖關係模式，用來描述限界脈絡之間的合作與權力關係[^dddref][^wikipedia-ddd]。

### 3.1 團隊關係的三種分類

脈絡圖模式可依團隊耦合程度分為三類[^dddref]：

1. **互相依賴 (Mutually Dependent)**：兩個團隊必須同時交付才能成功，需要大量協調（Partner）。
2. **上游／下游 (Upstream / Downstream)**：上游決策影響下游，但下游決策不影響上游（Customer-Supplier、Conformist、Anticorruption Layer、Open Host Service）。
3. **自由 (Free)**：兩個限界脈絡之間沒有組織或技術連結（Separate Ways）。

### 3.2 九種模式

| 模式 | 說明 | 團隊關係 |
|---|---|---|
| **Partnership（夥伴關係）** | 兩個脈絡的交付成敗互為因果時，建立協調規劃與聯合管理整合的流程 | 對等合作 |
| **Shared Kernel（共享核心）** | 標記一小塊雙方同意共享的模型子集，任何變更需雙方同意 | 程式碼級共享 |
| **Customer-Supplier（客戶－供應商）** | 上游為供應商、下游為客戶，下游需求納入上游規劃與預算 | 上游 → 下游 |
| **Conformist（順從者）** | 下游直接採用上游模型，不做任何翻譯，以簡化整合 | 下游順從上游 |
| **Anticorruption Layer（防腐層，ACL）** | 下游建立隔離層，以上游的功能為基礎，但轉譯為自己的領域術語 | 下游隔離上游 |
| **Open Host Service（開放主機服務，OHS）** | 上游以協議方式將子系統開放為一組服務，供所有需要整合者使用 | 上游提供公開 API |
| **Published Language（發布語言）** | 使用一份文件完善的共享語言作為溝通媒介，必要時雙向翻譯 | 標準化通訊語言 |
| **Separate Ways（各走各路）** | 宣告與其他脈絡毫無連結，讓開發者在小範圍內尋求簡單專門的解法 | 不整合 |
| **Big Ball of Mud（泥球）** | 邊界不清、依賴糾纏的混亂狀態；這不是選項，而是應避免的警訊 | 反模式 |

上表的定義整理自 Eric Evans 的 DDD Reference 原始模式摘要[^dddref]，並經社群版本重新編排[^dddcrew-cm]。

### 3.3 三種整合姿態的關鍵差異

三種常見的整合姿態，差別在於「誰負責翻譯」[^archref]：

```mermaid
flowchart TB
    subgraph Conf["Conformist 順從者"]
        C1["上游模型"] --> C2["下游直接使用<br/>（無翻譯）"]
    end
    subgraph ACL["Anticorruption Layer 防腐層"]
        A1["上游模型"] --> A2["下游自建翻譯層"] --> A3["下游自有模型"]
    end
    subgraph OHS["Open Host Service 開放主機服務"]
        O1["上游以發布語言<br/>對外暴露 API"] --> O2["下游以標準介面接入"]
    end
```

- **Conformist**：下游不做翻譯，完全採納上游模型，節省成本但完全承受上游變更的衝擊[^dddref]。
- **Anticorruption Layer**：由**下游**自行做翻譯，保護本地模型不受上游混亂模型汙染，常用於對接遺留系統[^dddref]。
- **Open Host Service**：由**上游**做好翻譯（對外暴露穩定的發布語言），讓多個下游輕鬆接入[^dddref]。

---

## 四、戰術設計的建構區塊

戰術設計是限界脈絡**內部的程式碼層級**建構元素，用於實作領域模型[^ms-tactical][^wikipedia-ddd]。

### 4.1 各建構區塊

| 建構區塊 | 定義 | 身分 | 可變性 | 主要用途 |
|---|---|---|---|---|
| **Entity（實體）** | 具有唯一身分標識，且該標識貫穿時間與不同狀態的物件 | 有 | 可變 | 需被長期追蹤、有生命週期的業務概念 |
| **Value Object（值物件）** | 由屬性值組合定義、不具概念身分的物件 | 無 | 不可變 | 描述性／量測性概念，如金額、地址、日期區間 |
| **Aggregate（聚合）** | 圍繞實體與值物件所定義的一致性邊界 | — | — | 確保交易一致性與業務不變量 |
| **Aggregate Root（聚合根）** | 聚合中唯一允許外部直接參考的實體，也是唯一進入點 | 有 | 可變 | 維護不變量、發布領域事件 |
| **Repository（儲存庫）** | 以類集合介面存取聚合根，隱藏持久化機制 | — | — | 隔離領域層與資料映射層 |
| **Factory（工廠）** | 封裝複雜物件的建立邏輯，確保產出物件處於有效初始狀態 | — | — | 分離建立與儲存的職責 |
| **Domain Service（領域服務）** | 無狀態物件，封裝不適合放在單一實體或值物件中的領域邏輯 | 無狀態 | 無狀態 | 跨多個聚合的業務規則與計算 |
| **Domain Event（領域事件）** | 記錄領域中已發生的有意義事實的不可變物件 | — | 不可變 | 跨聚合通訊、實現最終一致性 |
| **Module（模組）** | 將相關領域概念分組的機制，對應套件或命名空間 | — | — | 組織結構、降低認知負荷 |

以上九項為 Eric Evans 書中定義的主要戰術模式[^wikipedia-ddd]，並經 Microsoft Azure 架構中心與 Martin Fowler 的整理加以補充[^ms-tactical][^fowler-evans]。

### 4.2 Entity 與 Value Object 的判準

Martin Fowler 引述 Evans 的分類方式指出[^fowler-evans]：

- **Entity**：具有「貫穿時間與不同表述形式」的獨特身分之物件；兩個實體即使屬性完全相同，只要身分不同即為不同物件。
- **Value Object**：只在「屬性組合」的意義下具有意義之物件；兩個值物件若所有屬性值相等即視為相同。

Microsoft 的建議是：**預設優先使用值物件**，只有在需要長期追蹤身分時，才將概念提升為實體[^ms-tactical]。

### 4.3 Aggregate 的設計原則

聚合是 DDD 中最常被誤用的模式，實務上有以下原則[^ms-tactical]：

1. **設計小型聚合**：聚合內只包含必須在同一交易中保持一致性的資料。
2. **以識別碼引用其他聚合**：跨聚合引用使用 ID，而非直接持有物件參考。
3. **跨聚合採最終一致性**：透過領域事件協調，而非分散式交易。
4. **只透過聚合根修改聚合**：外部不得繞過聚合根直接操作內部子實體[^lexicon]。
5. **由聚合根發布領域事件**：狀態變更後由聚合根負責發布事件[^ms-eventsourcing]。

```mermaid
flowchart TB
    subgraph Agg["Aggregate: Order（一致性邊界）"]
        AR["Order (Aggregate Root)<br/>OrderId"]
        E1["OrderLine (Entity)<br/>身分僅在聚合內有意義"]
        V1["Money (Value Object)<br/>不可變"]
        V2["ShippingAddress (Value Object)<br/>不可變"]
        AR --> E1
        AR --> V1
        AR --> V2
    end
    Repo["OrderRepository<br/>只以聚合根為存取單位"] --> AR
    AR -.->|"發布 OrderPlaced"| DE["Domain Event"]
    AR -.->|"以 ID 引用"| Other["Customer (另一個聚合根)"]
```

### 4.4 Domain Service 與 Application Service

| 類型 | 內容 | 範例 |
|---|---|---|
| **Domain Service（領域服務）** | 純業務規則與政策，不依賴基礎設施 | 信用審核政策、稅金計算、路徑規劃 |
| **Application Service（應用服務）** | 用例編排、交易管理、授權，本身不含商業邏輯 | `PlaceOrderUseCase` |

領域服務與應用服務的區別在於：前者是領域語言的一部分，後者則是連接外部世界與領域模型的協調者[^ms-tactical][^fowler-evans]。

### 4.5 Domain Event 的實務要點

- 使用**過去式命名**，例如 `OrderPlaced`、`PaymentDeclined`、`DeliveryCompleted`[^jovanovic-ul]。
- 事件應包含事件識別碼、發生時間、聚合識別碼與相關領域資料[^ms-tactical]。
- 發布時機應確保在資料庫交易提交之後，可搭配 Outbox 模式以保證可靠性[^ms-eventsourcing]。
- 領域事件是跨聚合邊界協調工作的主要機制[^ms-tactical]。

---

## 五、與常見軟體架構的整合

### 5.1 DDD 與微服務

Martin Fowler 與 James Lewis 於 2014 年的經典文章中指出，限界脈絡是 DDD 與微服務之間的核心橋樑[^fowler-ms]：

> DDD 將複雜領域切分為多個限界脈絡，並描繪它們之間的關係。這個過程對單體與微服務架構都有用，但「服務邊界」與「脈絡邊界」之間存在自然的對應關係[^fowler-ms]。

Microsoft 的官方指導原則是[^ms-tactical]：

> 一般而言，微服務的設計粒度應「不小於一個聚合，不大於一個限界脈絡」[^ms-tactical]。

限界脈絡與微服務的對應關係並非僅有一種[^wikipedia-ddd]：

- **一對一**（理想情況）：一個限界脈絡對應一個微服務。
- **一對多**：因擴展性需求，一個限界脈絡拆分為多個微服務。
- **多對一**：為簡化營運，多個限界脈絡合併為一個微服務。

### 5.2 DDD 與六角形架構／Ports and Adapters

六角形架構（Hexagonal Architecture，又稱 Ports and Adapters）由 Alistair Cockburn 於 2005 年提出[^cockburn]。它與 DDD 有自然的互補關係[^ms-ddd-ms]：

- DDD 要求領域模型具備「持久化無知（Persistence Ignorance）」與「基礎設施無知（Infrastructure Ignorance）」，領域模型類別應為 POCO，完全不依賴資料持久化細節[^ms-ddd-ms]。
- 儲存庫（Repository）介面即為 Port，而 ORM 或資料庫存取實作即為 Adapter[^ms-ddd-ms]。

### 5.3 DDD 與 CQRS

命令查詢職責分離（Command Query Responsibility Segregation，CQRS）由 Greg Young 命名並推廣[^fowler-cqrs]。Martin Fowler 指出[^fowler-cqrs]：

> CQRS 適合複雜領域，也正是能從 DDD 獲益的那類領域[^fowler-cqrs]。

同時他也強調，CQRS 只應用於系統中的特定部分（以 DDD 術語而言，就是特定的限界脈絡），而非整個系統[^fowler-cqrs]。Microsoft 的 CQRS 文件亦直接將 DDD 聚合概念納入其中：寫入模型可能將一組相關物件視為單一資料變更單位，這在 DDD 術語中即為「聚合」[^ms-cqrs]。

### 5.4 DDD 與 Event Sourcing

事件溯源（Event Sourcing）由 Martin Fowler 於 2005 年描述：它確保應用程式狀態的所有變更都以事件序列儲存，因此不僅能查詢這些事件，還能利用事件日誌重建過去的狀態[^fowler-es]。Microsoft 的 Event Sourcing 文件明確連結 DDD 聚合與 CQRS[^ms-eventsourcing]：

> 在採用 DDD 的系統中，擁有事件串流的實體通常是聚合，也就是接收命令、強制執行業務規則並發出事件的一致性邊界[^ms-eventsourcing]。

事件溯源常與 CQRS 搭配使用，透過回應事件執行資料管理工作，並由已儲存的事件物化讀取視圖[^ms-eventsourcing]。

### 5.5 Clean / Onion / Hexagonal Architecture 的關係

Clean Architecture（Robert C. Martin，2012）、Onion Architecture（Jeffrey Palermo，2008）、Hexagonal Architecture（Alistair Cockburn，2005）本質上是同一理念的不同表述[^jovanovic-arch]：

> 業務邏輯位於最內層，基礎設施位於最外層，依賴方向一律指向內側[^jovanovic-arch]。

| 面向 | Hexagonal (2005) | Onion (2008) | Clean (2012) |
|---|---|---|---|
| 核心概念 | Ports & Adapters 環繞應用核心 | 同心圓，領域模型居中 | 依賴規則，用例為一等公民 |
| 層次命名 | Application / Ports / Adapters | Domain Model / Domain Services / Application Services / Infrastructure | Entities / Use Cases / Interface Adapters / Frameworks & Drivers |
| 主要關注 | 對稱處理所有外部系統 | 層次紀律與內部層的介面所有權 | 隔離應用特定的業務規則 |
| 規範程度 | 低，偏心智模型 | 中 | 高，最具主張性 |

DDD 在此的角色是「填入內容」：這些架構定義了層次結構，DDD 則定義每一層要放什麼（應用服務、領域服務、實體、值物件、領域事件）[^jovanovic-arch]。實務上建議：三者解決的是同一個問題，選擇團隊最熟悉的一種即可，不要為了架構而架構[^jovanovic-arch]。

---

## 六、限界脈絡與團隊邊界：康威定律

康威定律（Conway's Law）指出：「設計系統的組織，其產出的系統結構會是該組織溝通結構的翻版。」DDD 的限界脈絡與此定律存在雙向關係[^jovanovic-cm]：

- **團隊結構應反映限界脈絡邊界**：每個限界脈絡理想上由一個團隊負責，團隊內共享一致的通用語言；團隊之間的溝通成本則對應到脈絡之間的翻譯機制（防腐層或開放主機服務）[^jovanovic-cm][^fowler-bc]。
- **脈絡圖即為團隊權力關係圖**：上下游關係反映的是組織中的影響力與決策方向，而非單純的資料流向[^jovanovic-cm]。

---

## 七、批評與限制

### 7.1 學習曲線陡峭

DDD 的核心概念眾多且抽象，對新手需要相當時間才能掌握。ddd-crew 社群為此建立了 `welcome-to-ddd` 儲存庫，其明確目標正是「降低學習曲線與混淆」[^dddcrew]。

### 7.2 與資料驅動設計的衝突

DDD 主張以領域模型為核心，而非以資料庫結構為核心；但許多開發者習慣先設計資料庫結構描述再建立領域模型，導致兩種思維產生摩擦。Julie Lerman 曾在 MSDN Magazine 發表系列文章，專門協助資料導向背景的開發者轉向 DDD[^lerman]。

### 7.3 不適用於簡單 CRUD 應用

維基百科的 DDD 條目引述 Microsoft 的建議：DDD 僅推薦用於**複雜領域**，也就是當模型能為共同理解帶來明確效益時才採用[^wikipedia-ddd]。對簡單的建立／讀取／更新／刪除（CRUD）應用強行導入 DDD，只會帶來不必要的物件關聯映射（O/R mapping）成本與複雜度[^wikipedia-ddd]。

### 7.4 貧血領域模型（Anemic Domain Model）

Martin Fowler 於 2003 年 11 月 25 日將「貧血領域模型」標示為反模式[^fowler-anemic]：

> 這個反模式最根本的可怕之處在於，它與物件導向設計的基本理念背道而馳；物件導向的本意是將資料與處理資料的程序結合在一起[^fowler-anemic]。

貧血領域模型表面上擁有實體與關聯，看起來像真正的領域模型，但實體上幾乎沒有行為，只是 getter 與 setter 的集合；業務邏輯被抽離到 Service 物件中，實質上退化為交易腳本（Transaction Script）式的程序化設計，卻仍承受完整的 O/R mapping 成本[^fowler-anemic]。

### 7.5 與關聯式資料庫的阻抗不匹配

DDD 的領域模型需要 O/R mapping，在關聯式資料庫環境中會產生阻抗不匹配（impedance mismatch）。Fowler 指出其主要成本在於映射到資料庫的彆扭，通常因而產生一整層 O/R mapping[^fowler-anemic]。批評者亦指出，開發者必須實作大量隔離與封裝來維護模型的純粹性，這在傳統關聯式思維下顯得格格不入[^wikipedia-ddd]。

### 7.6 導入建議

綜合各家實務經驗，DDD 的導入建議如下[^jovanovic-strat][^jovanovic-ul][^vaadin-ddd]：

- **從戰略設計開始**：先畫出限界脈絡、找出核心領域，這是最有價值的一半。
- **只在核心領域投入完整 DDD 能量**：支援子領域保持簡單實作，通用子領域直接採購現成方案。
- **戰術模式有選擇地使用**：戰術模式只在真正複雜的核心領域使用，不要全系統套用。

---

## 八、DDD 的演進

### 8.1 時間軸

| 年份 | 事件 | 人物／組織 |
|---|---|---|
| 2003 | 出版《Domain-Driven Design: Tackling Complexity in the Heart of Software》 | Eric Evans[^evans-book] |
| 2003-11-25 | 發表〈AnemicDomainModel〉，將貧血模型標示為反模式 | Martin Fowler[^fowler-anemic] |
| 2005-09-04 | 提出六角形架構（Ports and Adapters） | Alistair Cockburn[^cockburn] |
| 2005-12-12 | 描述事件溯源模式，奠定後續詞彙基礎 | Martin Fowler[^fowler-es] |
| 2006-10-31 | 發表〈UbiquitousLanguage〉 | Martin Fowler[^fowler-ul] |
| 2008–2010 | CQRS 概念萌芽與正式命名 | Udi Dahan → Greg Young[^fowler-cqrs] |
| 2013-11-18 | 正式發表 EventStorming | Alberto Brandolini[^eventstorming] |
| 2015-03 | 出版《Domain-Driven Design Reference: Definitions and Pattern Summaries》 | Eric Evans[^dddref] |
| 2019 起 | ddd-crew GitHub 組織成立並持續發布實務工具 | 社群[^dddcrew] |
| 2021-09-07 | 出版《Domain Storytelling》 | Stefan Hofer、Henning Schwentner[^domainstorytelling] |
| 2020s | DDD 廣泛應用於微服務與模組化單體 | 業界[^ms-tactical][^wikipedia-ddd] |

### 8.2 DDD Reference（2015）

Eric Evans 於 2015 年 3 月出版《Domain-Driven Design Reference: Definitions and Pattern Summaries》，由 Addison-Wesley Professional 發行，ISBN 為 978-0-321-98992-5，內容濃縮原書的核心定義與模式摘要，作為快速查閱手冊；PDF 版本可自 domainlanguage.com 免費取得[^dddref]。

### 8.3 ddd-crew 社群工具

ddd-crew 是一個由社群維護的 GitHub 組織，提供多項實務工具，均採 CC BY-SA 4.0 授權[^dddcrew]：

| 工具 | 用途 |
|---|---|
| `welcome-to-ddd` | 定義 DDD 與基本概念，降低學習曲線 |
| `ddd-starter-modelling-process` | 引導團隊逐步實踐 DDD |
| `bounded-context-canvas` | 以結構化方式設計與記錄限界脈絡 |
| `context-mapping` | 整理九種脈絡圖模式，並引用 Evans 原文定義 |
| `eventstorming-glossary-cheat-sheet` | EventStorming 詞彙表與速查表 |
| `aggregate-design-canvas` | 聚合設計畫布 |
| `core-domain-charts` | 找出核心領域的策略工具 |
| `domain-message-flow-modelling` | 跨限界脈絡的訊息流設計 |

### 8.4 EventStorming

EventStorming 由 Alberto Brandolini 於 2013 年發明，最初是 DDD 中用來快速建模複雜業務流程的工具，後演變為跨領域的協作建模方法[^eventstorming]。其核心特點包括[^eventstorming]：

- 極輕量，不需要電腦支援，以彩色便利貼在牆面或紙捲上進行。
- 三種主要格式：Big Picture（全景）、Process Modeling（流程建模）、Design-Level（設計層級）。
- 被視為 DDD 復興的關鍵因素之一，並促成協作建模（Collaborative Modelling）運動的興起[^eventstorming]。

### 8.5 CQRS 與 Event Sourcing

CQRS 由 Greg Young 命名並推廣（約 2010 年），其概念前身可追溯至 Udi Dahan 在 2008 至 2009 年間的相關論述[^fowler-cqrs]。CQRS 與事件溯源經常與 DDD 搭配使用：聚合根負責驗證並套用命令，輸出領域事件並儲存至事件存放區[^ms-eventsourcing]。維基百科指出，雖然 CQRS 不一定需要 DDD，但它讓命令與查詢的區別變得明確[^wikipedia-ddd]。

### 8.6 Domain Storytelling

Domain Storytelling 由 Stefan Hofer 與 Henning Schwentner 開發，是一種協作建模方法：由領域專家講述工作故事，建模者以圖像化語言記錄，領域專家可立即確認理解是否正確[^domainstorytelling]。其書籍《Domain Storytelling: A Collaborative, Visual, and Agile Way to Build Domain-Driven Software》於 2021 年 9 月 7 日由 Addison-Wesley Professional 出版，ISBN 為 978-0-13-745891-2[^domainstorytelling]。用途包括發掘領域知識、尋找模組／微服務／限界脈絡的邊界、推導需求，以及支援組織變革[^domainstorytelling]。

### 8.7 2020 年代的應用趨勢

在微服務架構中，限界脈絡與微服務的對應關係（一對一、一對多、多對一）已被廣泛討論[^wikipedia-ddd]；Microsoft 的 Azure 架構中心持續更新戰術 DDD 的微服務設計指南，其最後更新日為 2026 年 2 月 26 日[^ms-tactical]。另一方面，模組化單體（Modular Monolith）也成為先以編譯期邊界強制脈絡隔離、待真正需要獨立部署時再抽取為服務的實務取向[^domainstorytelling][^ms-tactical]。

---

## 九、結論

DDD 的核心價值在於提供一組共同語言，讓「商業複雜度」成為設計的第一公民，而非事後補救的對象。其實踐可歸納為三句話：

1. **先談邊界，再談程式碼**：戰略設計（子領域、限界脈絡、脈絡圖）決定投資方向與團隊互動方式[^jovanovic-strat]。
2. **讓語言與程式碼一致**：通用語言是把模型寫進程式碼與對話的黏著劑[^fowler-ul]。
3. **只在複雜處使用重型工具**：戰術模式用於核心領域，簡單 CRUD 不應強行套用[^wikipedia-ddd]。

DDD 並非萬靈丹；它對簡單系統是過重投資，且需要組織層級的配合（領域專家的參與、團隊邊界與脈絡邊界的一致性）[^wikipedia-ddd][^jovanovic-cm]。但對於領域規則複雜、且需要長期演進的系統而言，DDD 提供了目前最完整的詞彙與方法體系[^fowler-ddd][^dddref]。

---

## 參考文獻

[^evans-book]: Evans, E. (2003). *Domain-driven design: Tackling complexity in the heart of software*. Addison-Wesley. Retrieved 2026-11-27, from https://dl.acm.org/doi/book/10.5555/861502

[^fowler-ddd]: Fowler, M. (2020-04-22). *Domain driven design*. martinfowler.com. Retrieved 2026-11-27, from https://martinfowler.com/bliki/DomainDrivenDesign.html

[^fowler-bc]: Fowler, M. (2014-01-15). *Bounded context*. martinfowler.com. Retrieved 2026-11-27, from https://martinfowler.com/bliki/BoundedContext.html

[^fowler-ul]: Fowler, M. (2006-10-31). *Ubiquitous language*. martinfowler.com. Retrieved 2026-11-27, from https://martinfowler.com/bliki/UbiquitousLanguage.html

[^fowler-anemic]: Fowler, M. (2003-11-25). *Anemic domain model*. martinfowler.com. Retrieved 2026-11-27, from https://martinfowler.com/bliki/AnemicDomainModel.html

[^fowler-evans]: Fowler, M. (2005-12-14). *Evans classification*. martinfowler.com. Retrieved 2026-11-27, from https://martinfowler.com/bliki/EvansClassification.html

[^fowler-cqrs]: Fowler, M. (2011-07-14). *CQRS*. martinfowler.com. Retrieved 2026-11-27, from https://martinfowler.com/bliki/CQRS.html

[^fowler-es]: Fowler, M. (2005-12-12). *Event sourcing*. martinfowler.com. Retrieved 2026-11-27, from https://martinfowler.com/eaaDev/EventSourcing.html

[^fowler-ms]: Fowler, M., & Lewis, J. (2014-03-25). *Microservices*. martinfowler.com. Retrieved 2026-11-27, from https://martinfowler.com/articles/microservices.html

[^wikipedia-ddd]: Wikipedia contributors. (2026). Domain-driven design. In *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Domain-driven_design

[^dddref]: Evans, E. (2015-03). *Domain-driven design reference: Definitions and pattern summaries*. Addison-Wesley Professional. Retrieved 2026-11-27, from https://www.domainlanguage.com/wp-content/uploads/2016/05/DDD_Reference_2015-03.pdf

[^ms-tactical]: Microsoft. (2026-02-26). *Use tactical DDD to design microservices*. Microsoft Azure Architecture Center. Retrieved 2026-11-27, from https://learn.microsoft.com/en-us/azure/architecture/microservices/model/tactical-domain-driven-design

[^ms-ddd-ms]: Microsoft. (2022-04-13). *Designing a DDD-oriented microservice*. .NET Microservices Architecture. Retrieved 2026-11-27, from https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/ddd-oriented-microservice

[^ms-cqrs]: Microsoft. (2025-02-21). *CQRS pattern*. Microsoft Azure Architecture Center. Retrieved 2026-11-27, from https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs

[^ms-eventsourcing]: Microsoft. (2026-03-28). *Event sourcing pattern*. Microsoft Azure Architecture Center. Retrieved 2026-11-27, from https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing

[^cockburn]: Cockburn, A. (2005-09-04). *Hexagonal architecture (ports and adapters)*. Retrieved 2026-11-27, from https://alistair.cockburn.us/hexagonal-architecture/

[^jovanovic-strat]: Jovanović, M. (n.d.). *Strategic DDD vs tactical DDD*. Retrieved 2026-11-27, from https://milanjovanovic.tech/blog/strategic-vs-tactical-ddd

[^jovanovic-cm]: Jovanović, M. (n.d.). *Context mapping in DDD: Patterns and team relationships*. Retrieved 2026-11-27, from https://milanjovanovic.tech/blog/context-mapping-ddd

[^jovanovic-ul]: Jovanović, M. (n.d.). *Ubiquitous language in DDD*. Retrieved 2026-11-27, from https://milanjovanovic.tech/blog/ubiquitous-language-ddd

[^jovanovic-arch]: Jovanović, M. (n.d.). *Clean architecture vs onion vs hexagonal*. Retrieved 2026-11-27, from https://milanjovanovic.tech/blog/clean-architecture-vs-onion-vs-hexagonal

[^dddcrew-cm]: ddd-crew. (n.d.). *Context mapping*. GitHub. Retrieved 2026-11-27, from https://github.com/ddd-crew/context-mapping

[^dddcrew]: ddd-crew. (n.d.). *ddd-crew GitHub organization*. Retrieved 2026-11-27, from https://github.com/ddd-crew

[^archref]: ehabterra. (n.d.). *Context mapping and integration patterns*. The Architecture Reference. Retrieved 2026-11-27, from https://arch.ehabterra.com/ddd/context-mapping/

[^vaadin-ddd]: Holmström, P. (n.d.). *DDD part 1: Strategic domain-driven design*. Vaadin. Retrieved 2026-11-27, from https://vaadin.com/blog/ddd-part-1-strategic-domain-driven-design

[^lazebny-sub]: Lazebny, M. (n.d.). *Domain-driven design: Core, supporting and generic subdomains*. Retrieved 2026-11-27, from https://lazebny.io/domain-driven-design-core-supporting-generic-subdomains/

[^lexicon]: Software Patterns Lexicon. (n.d.). *Tactical patterns in domain-driven design*. Retrieved 2026-11-27, from https://softwarepatternslexicon.com/java/domain-driven-design-ddd-patterns/tactical-patterns/

[^eventstorming]: Brandolini, A. (2013-11-18). *Introducing eventstorming*. Retrieved 2026-11-27, from https://www.eventstorming.com/book/

[^domainstorytelling]: Hofer, S., & Schwentner, H. (2021-09-07). *Domain storytelling: A collaborative, visual, and agile way to build domain-driven software*. Addison-Wesley Professional. Retrieved 2026-11-27, from https://domainstorytelling.org/

[^lerman]: Lerman, J. (2013). Coding for domain-driven design: Tips for data-focused devs. *MSDN Magazine*. Retrieved 2026-11-27, from https://www.dddcommunity.org/
