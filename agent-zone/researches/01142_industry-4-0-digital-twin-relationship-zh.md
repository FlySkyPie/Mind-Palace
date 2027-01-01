# 工業 4.0 與數位孿生的關連性

## 摘要

工業 4.0（Industry 4.0）與數位孿生（Digital Twin）之間並非只是概念上的偶然並存，而是存在明確的**包含與實現關係**：數位孿生是工業 4.0 的核心使能技術之一，工業 4.0 則為數位孿生提供了標準化框架與實作規格。最具代表性的官方表述來自工業數位孿生協會（Industrial Digital Twin Association, IDTA）：「數位孿生是工業 4.0 的關鍵技術，而我們以資產管理殼（Asset Administration Shell, AAS）讓這項技術能被每家公司使用並建立產業標準。」[^idta-home] 在德國工業 4.0 的參考架構模型 RAMI 4.0 中，每一個工業 4.0 元件（I4.0 Component）都配有一個 AAS，而 AAS 正是該資產的數位孿生實作[^idta-tech]。換言之，數位孿生之於工業 4.0，如同資料模型之於資訊系統：前者是後者所描繪的虛擬對應物，後者則定義了讓前者可互通、可交換、可標準化的規則。

本報告先分別釐清工業 4.0 與數位孿生的定義與起源，再說明兩者的關連機制、標準化路徑，最後對來源進行批判性反思。

## 一、工業 4.0：定義與起源

工業 4.0（亦稱第四次工業革命，Fourth Industrial Revolution, 4IR）指的是製造業與其他產業朝向數位轉型的整體趨勢，其核心在於整合網宇實體系統（Cyber-Physical Systems, CPS）、物聯網（IoT）、雲端運算、人工智慧與資料分析等技術，以實現即時決策、提升生產力與彈性[^ibm-i40]。

IBM 將工業 4.0 歸納為四項設計原則[^ibm-i40]：

1. **互通性（Interoperability）**：機器、裝置、感測器與人員彼此連結並通訊。
2. **資訊透明性（Information transparency）**：透過蒐集與脈絡化生產資料，建立實體流程的虛擬表徵。
3. **技術協助（Technical assistance）**：以資料驅動的工具協助人類做出更好的決策。
4. **分散式決策（Decentralized decision-making）**：網宇實體系統在設定範圍內自行做出決策。

「Industrie 4.0」一詞起源於德國政府的高科技策略專案，於 2011 年漢諾威工業博覽會（Hannover Messe）提出，其後由「工業 4.0 平台」（Plattform Industrie 4.0）進一步制度化；該平台由德國聯邦經濟事務與能源部及聯邦教育與研究部於 2013 年共同推動[^wiki-4ir]。世界經濟論壇的 Klaus Schwab 則於 2015 年在《Foreign Affairs》撰文，將「第四次工業革命」一詞推廣至全球讀者[^wiki-4ir]。

值得注意的是，維基百科對工業 4.0 的描述本身就包含數位孿生的雛形：「工業 4.0 以網宇實體系統監控實體流程，並可設計出實體世界的虛擬副本。」[^wiki-4ir] 這正是後文所述數位孿生的核心定義。

## 二、數位孿生：定義與起源

IBM 對數位孿生的定義是：「數位孿生是一個實體物件或系統的虛擬表徵，它使用即時資料來準確反映其現實對應物的行為、效能與狀態。」[^ibm-dt] 其關鍵特徵在於物件與虛擬副本之間的**即時雙向資料交換**。

維基百科進一步區分了數位孿生與一般模擬的差異：「嚴格定義下，數位孿生與普通模擬的區別在於，它持續使用來自實體對應物的真實資料，以與真實系統動態同步。」[^wiki-dt] 換言之，靜態的 3D 模型或一次性模擬並不足以構成數位孿生，持續同步的資料流才是必要條件。

在標準層面，由 NIST 主導技術開發的 ISO 23247《製造業數位孿生框架》（Digital Twin Framework for Manufacturing）將數位孿生定義為：「一種實體物件或系統的動態數位表徵，提供強化的決策與預測能力。」[^nist-award] NIST 亦將數位孿生與「數位線」（Digital Thread）並列，作為製造業數位化的重要研究主題[^nist-dt]。

起源方面，數位孿生的概念可追溯至 NASA 在阿波羅計畫中使用實體複製品模擬太空船狀態的作法；2002 年 Michael Grieves 在產品生命週期管理（PLM）的簡報中首次提出由「實體物件、數位表徵、通訊通道」三部分構成的概念（當時稱為 Mirrored Spaces Model）；2010 年 NASA 的 John Vickers 正式提出「Digital Twin」一詞[^wiki-dt][^nasa]。2010 年代之後，製造業開始將數位孿生從產品定義延伸到整個製造流程，涵蓋庫存管理、工具設計、故障排除與預防性維護等領域[^wiki-dt]。

## 三、兩者的關連機制

### 3.1 數位孿生直接對應工業 4.0 的設計原則

數位孿生並非工業 4.0 的附屬品，而是其設計原則的具體實現方式：

- **資訊透明性**：工業 4.0 要求建立實體流程的虛擬表徵，而數位孿生本身就是這個虛擬表徵。IBM 明確指出，資料分析、數位孿生與連網感測器可讓維護團隊、操作員與管理者更清楚掌握設備健康、生產狀態、品質績效與供應鏈狀況[^ibm-i40]。
- **互通性**：透過標準化資料交換，數位孿生讓機器、感測器與系統之間得以互通。
- **技術協助**：數位孿生可在虛擬環境中模擬各種條件或超實時運行，協助判斷設備何時可能故障或需要維修，進而規劃預防性維護並避免停機損失[^ibm-i40]。
- **分散式決策**：網宇實體系統可在虛擬環境中先模擬結果，再於實體環境中執行自主決策。

### 3.2 IBM 的觀點：數位孿生是驅動工業 4.0 的關鍵技術

IBM 將數位孿生與數位線列為驅動工業 4.0 的關鍵技術，並指出企業可連接多個數位孿生，以模擬更複雜的系統，服務於更大規模的數位轉型或工業 4.0 策略[^ibm-dt]。在智慧工廠情境中，製造商可透過追蹤與監控設備（細至個別零件），建構特定機械的虛擬模擬，即數位孿生[^ibm-i40]。

### 3.3 IDTA 的官方定位：數位孿生是工業 4.0 的關鍵技術

工業數位孿生協會（IDTA）由德國機械設備製造業聯合會（VDMA）、德國電氣電子資訊技術協會（ZVEI）與工業 4.0 平台共同發起，是工業 4.0 標準的營運與治理組織。其官方網站首頁即宣告：「數位孿生是工業 4.0 的關鍵技術。透過我們的資產管理殼（AAS），我們讓這項技術能被每家公司使用並建立產業標準。」[^idta-home]

IDTA 的技術頁面進一步說明[^idta-tech]：

- 「工業 4.0 承諾透過跨製造商、以產業中立標準交換資訊來創造價值。」
- 「滿足這項需求最重要的工具就是數位孿生，即資產的資料映像。資產是要被整合進工業 4.0 資訊世界的物件，範圍從機器及其零組件、供應材料、產品、軟體，到圖紙、合約或採購單等文件。」
- 「依 IDTA 的作法，數位孿生並非主要著眼於物件的擬真虛擬圖像。就效果而言，它很像一個 USB 接頭，因為標準已被定義，所以能在多種應用中不分製造商地運作。」
- 「數位孿生包含定義資產特性與行為的所有資訊。IDTA 設計的資產管理殼（AAS）為工業 4.0 實作了這個數位孿生。」

### 3.4 標準化路徑：RAMI 4.0、I4.0 元件與 AAS

德國工業 4.0 平台提出的參考架構模型 RAMI 4.0（Reference Architectural Model Industrie 4.0）以三個軸向整合工業生產的各個面向：階層（從產品、現場裝置、控制裝置、工作站、工作中心到互聯世界）、生命週期與價值流（從開發、生產、維護到使用），以及層次（商業、功能、資訊、通訊、整合與資產層）。在此架構下，工業 4.0 的基本建構單元是 **I4.0 元件**，亦即任何參與工業 4.0 生態系的實體或邏輯資產（機器、產品、軟體模組等）。

每一個 I4.0 元件都配有一個 **資產管理殼（AAS）**：這是一套標準化的數位表徵，包含描述該資產所有資料與功能的子模型（特性、屬性、狀態、參數、量測資料與能力），並具備標準化介面與唯一識別碼[^idta-tech]。AAS 即為該資產的數位孿生在工業 4.0 框架中的標準化實作。其關係可表示為：

```
數位孿生（概念）
  → 由資產管理殼（技術規格）實作
    → 安裝於資產上 → 形成「I4.0 元件」
```

IDTA 亦說明，AAS 由一系列子模型組成，可用不同的通訊通道與應用，將物件連結到連網、數位且去中心化的世界[^idta-tech]。

## 四、關連性示意圖

```mermaid
graph TD
    I40["工業 4.0<br/>（網宇實體系統、IoT、AI、雲端等）"]
    RAMI["RAMI 4.0<br/>參考架構模型"]
    COMP["I4.0 元件<br/>（機器、產品、軟體等資產）"]
    AAS["資產管理殼 AAS<br/>= 該資產的數位孿生"]
    DT["數位孿生概念<br/>（虛擬表徵 + 即時雙向資料）"]

    I40 --> RAMI
    RAMI --> COMP
    COMP --> AAS
    AAS --> DT
    DT -.->|"核心使能技術"| I40
```

上圖呈現的是「概念—實作—框架」的三層關係：數位孿生是概念層，AAS 是其在工業 4.0 中的標準化實作，I4.0 元件是承載 AAS 的資產實體，RAMI 4.0 則是整體參考架構，而工業 4.0 是容納上述一切的產業轉型框架。

## 五、來源批判性反思

本報告所依據的來源主要有三類，其權威性與偏誤需分別評估：

1. **廠商文件（IBM、Siemens）**：IBM 與 Siemens 對數位孿生的定義清晰且被廣泛引用，但其論述不可避免帶有推廣自家產品與服務的商業傾向，可能強調數位孿生的效益而較少著墨導入成本與失敗案例。因此本報告僅採用其定義性陳述，並以其他來源交叉驗證。
2. **產業標準組織（IDTA、NIST）**：IDTA 是工業 4.0 標準的官方治理組織，其對「數位孿生是工業 4.0 關鍵技術」的定位具有高度權威性，但同時也是標準推廣者，立場偏向強調標準化的重要性。NIST 透過 ISO 23247 提供的定義屬中立技術標準，權威性較高。
3. **百科全書（Wikipedia）**：維基百科適合用來補充歷史脈絡與起源細節，但屬可動態編輯的來源，因此本報告僅以其作為輔助，並以廠商與標準組織文件驗證核心論點。整體而言，三類來源在「數位孿生是工業 4.0 核心技術」這一點上高度一致，相互佐證。

本報告未能直接取得德國工業 4.0 平台（plattform-i40.de）的原始文件（網站存取時回傳錯誤），因此關於 AAS 與 I4.0 元件的細節主要引用其營運組織 IDTA 的公開資料，此為本報告在來源覆蓋上的一項限制。

## 參考文獻

[^ibm-i40]: IBM. (2021-08-04, updated 2026-09-16). *What is Industry 4.0?* https://www.ibm.com/think/topics/industry-4-0

[^ibm-dt]: IBM. (2020-12-04, updated 2026-08-07). *What is a digital twin?* https://www.ibm.com/topics/digital-twin

[^idta-home]: Industrial Digital Twin Association. (n.d.). *Industrial Digital Twin Association*. Retrieved 2027-01-01, from https://industrialdigitaltwin.org/en/

[^idta-tech]: Industrial Digital Twin Association. (n.d.). *Technology*. Retrieved 2027-01-01, from https://industrialdigitaltwin.org/en/technology

[^wiki-4ir]: Wikipedia. (n.d.). *Fourth Industrial Revolution*. Retrieved 2027-01-01, from https://en.wikipedia.org/wiki/Fourth_Industrial_Revolution

[^wiki-dt]: Wikipedia. (n.d.). *Digital twin*. Retrieved 2027-01-01, from https://en.wikipedia.org/wiki/Digital_twin

[^nist-award]: National Institute of Standards and Technology. (2022-12). *2022 Bronze Medal Award: Guodong Shao*. https://www.nist.gov/nist-awards/2022-bronze-medal-award-guodong-shao

[^nist-dt]: National Institute of Standards and Technology. (2025-03-26). *Digital Thread for Smart Manufacturing*. https://www.nist.gov/programs-projects/digital-thread-smart-manufacturing

[^nasa]: Allen, B. D. (2021-11-03). *Digital Twins and Living Models at NASA*. NASA Technical Reports Server. https://ntrs.nasa.gov/citations/20210023699
