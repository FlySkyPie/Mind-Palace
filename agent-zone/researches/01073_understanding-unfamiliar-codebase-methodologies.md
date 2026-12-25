# 快速理解陌生專案程式碼的方法論綜述

## 摘要

面對陌生程式碼庫（codebase），軟體工程領域確實存在多種被命名、可操作的方法論，但其核心前提是：程式碼理解不是「把全部程式碼讀完」，而是在有限工作記憶下建立**可驗證、可修正的心智模型（mental model）**。本文整理認知模型、實證研究與實務方法論，涵蓋架構視圖優先、介面契約優先、領域模型優先、測試/行為優先、端到端情境追蹤等路線，並比較其證據強度與適用時機。結論是：不存在單一最佳順序；較可靠的策略是「以任務為範圍、以外部契約為入口、以架構視圖為骨架、以領域詞彙為索引、以一條端到端路徑為驗證」，並在過程中持續以測試、圖示或假設檢驗來確認理解是否正確[^vans95][^roehm12]。

---

## 1. 問題本質：理解程式碼的認知限制

程式碼理解之所以緩慢，並非單純因為程式碼量大，而是因為人類工作記憶容量有限，且必須同時維護多個抽象層次（控制流、資料流、領域概念、架構責任）。認知心理學與程式理解研究指出，開發者並非線性地逐行閱讀，而是以假設驅動、機會式切換（opportunistic）的方式建構心智模型[^brooks83][^vans95]。

Norman 指出，人對系統的心智模型通常是不完整、矛盾、不穩定且可能錯誤的；設計者與文件必須協助使用者校正模型[^norman83]。把這個觀點套用到程式碼庫：讀者的「我以為系統怎麼運作」必須透過原始碼、測試、文件與執行結果不斷校正。

```mermaid
flowchart LR
    A[陌生程式碼庫] --> B[既有心智模型與領域知識]
    B --> C[形成假設：這段程式在做什麼]
    C --> D[尋找證據：命名、結構、測試、執行]
    D --> E{假設是否成立？}
    E -- 是 --> F[擴充模型：加入新區塊與關係]
    E -- 否 --> G[修正假設與詞彙]
    G --> C
    F --> H[可執行變更或回答問題]
```

上述迴圈對應 Letovsky 提出的三個認知過程：提出猜想（conjecturing/assimilation）、發現缺口（questioning）、搜尋資訊（searching）[^letovsky87]。Brooks 則強調由上而下的假設驅動理解：讀者以領域知識形成高層假設，再以程式碼中的可辨識特徵（beacons）驗證[^brooks83]。Soloway 與 Ehrlich 亦指出，專家會運用程式計畫（programming plans）與論述規則（rules of discourse）來辨識並預期程式碼中的常見模式[^soloway84]。Pennington 由下而上模型則指出，讀者常先建立控制流與資料流的「文字結構表徵」，再逐步形成功能層次的情境模型[^pennington87]。von Mayrhauser 與 Vans 的整合模型將上述路線合併，主張理解會在不同策略間切換，並受任務類型、既有知識與程式碼特徵影響[^vans94][^vans95]。

**實證層面的重點**：Roehm 等人觀察專業開發者後發現，理解活動佔開發者相當高比例的時間，且開發者會依任務需求採用不同策略、頻繁在程式碼與文件之間切換，而非先完整讀懂整個系統[^roehm12]。Minelli 等人的研究亦顯示開發者花費大量時間在理解與導覽，而非僅撰寫新程式碼[^minelli15]。因此，任何「快速理解」方法都應以**當前任務所需的局部理解**為目標，而非追求全系統通盤掌握。

---

## 2. 主要方法論路線

Storey 對程式理解研究的回顧整理了此領域理論、方法與工具的發展脈絡，並指出理解策略與工具設計密切相關[^storey05]。以下依切入點整理數條常見路線。

### 2.1 架構視圖優先（Architecture-first / views-first）

此路線主張先建立系統的結構骨架：有哪些元件、彼此責任與依賴關係、部署與執行單元為何，再進入細節。

| 方法 | 核心內容 | 對理解陌生專案的用途 |
| :--- | :--- | :--- |
| 4+1 視圖模型（Kruchten, 1995） | 邏輯、流程、開發、實體視圖，加上情境（scenarios） | 提供多視角提問框架：功能、執行期、套件結構、部署拓撲[^kruchten95] |
| C4 模型（Brown, 2018） | Context → Container → Component → Code 四層抽象 | 由外而內逐層下鑽，避免一開始陷於檔案細節[^brown18] |
| arc42 模板（Hruschka & Starke, 2005） | 12 節架構文件模板：目標、限制、脈絡、解決策略、建構區塊、執行期、部署、橫切概念、決策、品質、風險、詞彙表 | 可作為「反向工程文件」的檢查清單，逐節補齊理解缺口[^arc42] |
| 架構決策紀錄（ADR）（Nygard, 2011） | 以短文記錄決策的背景、選項、結果與狀態 | 理解「為何程式碼長這樣」而非只理解「它做什麼」[^nygard11] |
| 軟體反射模型（Murphy, Notkin, & Sullivan, 1995） | 將高層架構模型與原始碼實際依賴比對，找出不一致 | 把「我以為的架構」與「程式碼證明的事實」對照，校正心智模型[^murphy95] |

**優點**：能快速界定範圍、辨識熱點與非熱點，避免閱讀不相關的檔案。
**限制**：若專案缺乏可信任的架構文件，讀者需要從程式碼反向重建視圖，這本身即是一項有成本的活動；且架構圖容易過時，必須以原始碼與依賴關係驗證[^padoan24]。

### 2.2 介面契約優先（Contract-first / interface-first）

此路線主張先讀「外部可見的承諾」，而非實作：API 規格、請求與回應結構、錯誤碼、前後條件、不變量、訊息格式、CLI 參數、事件結構等。

- **Design by Contract**（Meyer, 1997）以 precondition、postcondition、invariant 描述元件的義務與保證；閱讀契約可在不讀內部實作的情況下得知如何正確使用元件[^meyer97]。
- **OpenAPI/Swagger** 等機器可讀介面規格描述 REST API 的路徑、schema、驗證與錯誤回應，適合做為服務理解的入口[^openapi]。
- **消費者驅動契約**（Robinson, 2006）從消費者期望推導提供者必須滿足的義務，能揭示服務之間實際依賴的行為範圍[^robinson06]。

**優點**：契約通常比實作短、穩定性較高，且直接對應「如何使用」與「修改時不能破壞什麼」。
**限制**：契約只描述邊界，不描述內部流程、資料一致性策略或跨服務的動態行為；沒有正式契約的專案仍需從型別宣告、路由、測試與呼叫端反推。

### 2.3 領域模型優先（Domain-first / DDD）

Eric Evans 的領域驅動設計（Domain-Driven Design, DDD）強調以**通用語言（Ubiquitous Language）**連結領域專家與程式碼，並以**限界上下文（Bounded Context）**切分模型邊界[^evans03]。對理解陌生專案而言：

1. 先從程式碼中的名詞、動詞、模組名稱與資料表名稱蒐集詞彙，建立詞彙表。
2. 辨識限界上下文：哪些模組共用同一組概念，哪些概念同名但語意不同。
3. 再閱讀聚合（aggregate）、實體（entity）、值物件（value object）與領域事件，理解業務規則所在位置。

**Event Storming**（Brandolini, 2013）以領域事件為起點，透過工作坊快速排列事件、命令、參與者、聚合與外部系統，適合重建業務流程全貌[^brandolini13]。**Example Mapping**（Wynne, 2015）則以規則、範例、待釐清問題拆解使用者故事，可作為進入單一功能前的行為釐清工具[^wynne15]。

**優點**：對業務邏輯密集、命名與領域高度相關的系統特別有效；能直接回答「這個功能在業務上代表什麼」。
**限制**：技術基礎設施密集的專案（例如框架、驅動、基礎設施層）未必有清晰的領域模型；詞彙表也可能與實際程式碼命名不一致，需要交叉驗證。

### 2.4 測試與行為優先（Test-first reading）

實務上常見「先讀測試」的策略：測試（尤其是整合測試與端到端測試）以可執行形式描述系統的預期行為、邊界條件與使用方式。Feathers 在《Working Effectively with Legacy Code》中提出以**特徵測試（characterization tests）**捕捉既有行為，再做低風險修改；其 seam 模型則協助辨識可在不修改原位置的情況下替換行為的接點[^feathers04]。Kent Beck 的測試驅動開發實務亦將測試視為規格的具體化[^beck02]。

**優點**：測試是可執行、可驗證的文件；能直接提供輸入輸出範例與重要情境。
**限制**：測試可能不完整、過時或只覆蓋實作細節；沒有測試的專案需自行補寫特徵測試，成本較高。

### 2.5 情境與端到端追蹤優先（Scenario-first / concept location）

此路線主張「選一條真實的使用者情境，從進入點一路追到資料儲存與回應」，而非同時閱讀所有模組。

- **概念定位（concept location）** 與 **特徵定位（feature location）** 研究提供系統化方法：以資訊檢索（如 LSI）將功能描述對應到程式碼元素，或以執行情境、動態追蹤找出功能實作位置[^marcus04][^dit13][^wilde95]。
- **程式碼閱讀**（Spinellis, 2003）整理從控制流、資料結構、架構到大型專案切入點的系統化閱讀技巧，包括由一個具體情境追蹤呼叫鏈[^spinellis03]。
- **軟體考古學**（Hunt & Thomas, 2002）則針對文件缺失的遺留系統，建議結合版本控制歷史、依賴分析、文字索引與「邊探索邊畫地圖」等方式重建理解[^hunt02]。

**優點**：直接對應任務，能快速建立「這條路徑上哪些檔案重要」的局部地圖；與開發者實際的機會式理解行為一致[^roehm12]。
**限制**：容易只看到路徑上的片段而忽略橫切關注點（日誌、權限、交易、快取）；需要搭配架構視圖與詞彙表避免見樹不見林。

### 2.6 工具輔助與視覺化

工具可以降低「尋找與關聯」的成本，但不能取代理解與驗證：

- 呼叫圖、依賴圖、繼承圖與軟體地圖可協助辨識結構與熱點；Sourcetrail 曾是代表性的互動式相依圖工具，但已於 2021 年停止維護[^sourcetrail]。
- 現代 AI 編碼工具會產生「倉庫地圖（repo map）」：例如 Aider 以 tree-sitter 擷取符號並以圖排名挑選重要定義，將精簡的專案結構提供給模型[^aider]；RepoBench 等基準則評估跨檔案檢索與補全能力[^repobench]。
- 視覺化在實務導入仍有落差：Padoan 等人的混合研究指出，從業者對軟體視覺化工具在入職（onboarding）上的系統化使用不足，主要原因是缺乏概念認識與工具意識[^padoan24]。
- 空間化程式碼表示（例如 code canvas）不一定直接提升理解成績；Bouraffa 等人的實驗發現其對整體理解表現無顯著影響，但會改變導覽與標註等活動的時間分配[^bouraffa23]。

---

## 3. 證據強度與方法比較

需要區分三種陳述：(a) 認知理論與實證觀察；(b) 實務方法論（主要由專家經驗與案例累積）；(c) 針對「哪種順序更快」的對照實驗。目前 (c) 的直接證據相對稀少，多數方法論的價值在於提供可重複的流程與檢核點，而非證明某一順序普遍優於另一順序。

| 路線 | 主要來源類型 | 較強的支持 | 主要風險 |
| :--- | :--- | :--- | :--- |
| 架構視圖優先 | 架構實務傳統＋部分工具研究 | 能快速界定範圍、支援溝通與變更影響分析[^kruchten95][^brown18] | 文件過時；反向建模成本高 |
| 介面契約優先 | 設計方法論與 API 實務 | 邊界清楚、穩定性較高、可獨立於實作閱讀[^meyer97][^openapi] | 不涵蓋內部動態與資料一致性 |
| 領域模型優先 | DDD 實務與工作坊方法 | 對業務規則密集系統可建立共同詞彙與邊界[^evans03][^brandolini13] | 技術密集型專案未必適用；命名可能不一致 |
| 測試/行為優先 | 遺留碼與 TDD 實務 | 可執行規格、可驗證理解[^feathers04][^beck02] | 測試覆蓋不足或綁定實作細節 |
| 情境/端到端追蹤 | 程式理解與特徵定位研究 | 與實際任務對齊、符合開發者機會式行為[^roehm12][^dit13] | 易忽略橫切關注點與全域結構 |
| 工具視覺化 | 工具研究與實務調查 | 降低搜尋與關聯成本[^aider][^repobench] | 工具採用落差；圖形可能掩蓋細節[^padoan24] |

此外，入職（onboarding）研究中，系統性文獻回顧顯示現有軟體方案多集中於推薦系統與流程面向，仍有許多障礙未被處理，且評估多在實驗室環境進行[^santos24]。這提醒我們：方法論與工具的效果需要以真實任務與長期指標驗證，而不能只看短期示範。

---

## 4. 綜合流程：一個可操作的分階段方法

綜合上述證據與實務，可採用以下順序。關鍵原則是：**先建立範圍與外部行為，再建立骨架與詞彙，最後以一條真實路徑驗證並沉澱**。

```mermaid
flowchart TD
    S[0. 明確當前任務與範圍] --> A[1. 讀取外部入口與契約<br/>README、API 規格、CLI、路由、設定]
    A --> B[2. 建立領域詞彙表<br/>名詞、動詞、事件、狀態]
    B --> C[3. 建立架構視圖<br/>C4 Context/Container、依賴圖、部署單元]
    C --> D[4. 選一條端到端情境追蹤<br/>entry → 核心邏輯 → 資料 → 回應]
    D --> E[5. 對照測試與實際執行<br/>特徵測試、log、debugger、範例請求]
    E --> F{理解是否足以完成任務？}
    F -- 否 --> G[縮小問題、針對缺口再追蹤]
    G --> D
    F -- 是 --> H[6. 沉澱：更新圖、詞彙表、ADR、註解或測試]
```

各階段的具體做法：

1. **界定任務與停止條件**：先寫下「我要回答什麼問題／修改什麼行為」。程式理解應是任務導向的，完成任務所需的局部模型即足夠，不需讀完整個倉庫[^roehm12]。
2. **從外部契約進入**：先看 README、API 文件、OpenAPI、CLI 說明、路由表、設定檔、訊息 schema、資料庫 schema 與測試。這些通常是系統中最穩定、最短且最接近「使用方式」的資訊[^openapi][^meyer97]。
3. **建立詞彙表**：從型別、類別、函式、資料表與事件名稱萃取領域詞彙，標記同義詞、同名異義與狀態轉移。DDD 的通用語言與限界上下文可作為組織方式[^evans03]。
4. **畫出最小架構視圖**：至少畫出系統脈絡（誰呼叫它、它呼叫誰）、容器（應用、資料庫、佇列、外部服務）與主要模組依賴。C4 的 Context/Container 兩層通常已足以支撐陌生專案的第一次切入[^brown18]。若團隊已有架構文件，則以反射模型方式比對文件與實際依賴[^murphy95]。
5. **追一條端到端情境**：選擇最具代表性或與任務最相關的一條路徑，從進入點追到資料層與回應，記錄經過的模組、關鍵決策與副作用。這與特徵定位和程式碼閱讀的建議一致[^dit13][^spinellis03]。
6. **以可執行證據驗證理解**：執行測試、呼叫 API、加中斷點或日誌，確認「我以為的流程」與實際一致。若沒有測試，可先寫特徵測試固定行為[^feathers04]。驗證假設是避免錯誤心智模型擴散的關鍵[^norman83]。
7. **沉澱與共享**：把修正後的圖、詞彙表、決策理由（ADR）與關鍵測試留在專案中。這不僅幫助下一位讀者，也迫使自己把隱性理解外顯化[^nygard11]。

---

## 5. 何時優先採用哪條路線

| 情境 | 建議優先路線 | 理由 |
| :--- | :--- | :--- |
| 服務邊界清楚、有 API 規格或微服務架構 | 介面契約優先 → 端到端追蹤 | 可先掌握外部行為與消費者依賴，再深入實作[^openapi][^robinson06] |
| 業務規則複雜、命名與領域高度對應 | 領域模型優先 → 架構視圖 | 通用語言與限界上下文能快速定位規則所在[^evans03] |
| 遺留系統、文件缺失 | 軟體考古學＋特徵測試＋端到端追蹤 | 先以版本歷史、依賴與實際執行重建事實，再逐步固定行為[^hunt02][^feathers04] |
| 大型系統、需與他人溝通或評估變更影響 | 架構視圖優先 → 反射模型驗證 | 視圖提供共同語言與範圍界定，但需以實際依賴校正[^kruchten95][^murphy95] |
| 測試完整、行為即規格 | 測試優先 → 端到端追蹤 | 測試提供可執行範例與邊界條件[^beck02] |
| 框架或技術基礎設施密集 | 架構視圖＋端到端追蹤，領域模型為輔 | 領域詞彙可能較弱，需以執行期路徑與依賴關係為主 |

---

## 6. 結論

「先建立架構視圖」、「先識別介面契約」、「先識別領域模型」都是合理且互補的路線，但研究並不支持某一條路線在所有情境下都最快。程式理解本質上是假設驅動、機會式切換的過程[^vans95][^roehm12]；因此最可操作的原則是：

1. **以任務界定理解範圍**，避免無止境閱讀。
2. **先外部契約、再內部結構**：外部契約通常資訊密度最高且最穩定。
3. **以架構視圖與領域詞彙建立索引**，讓細節有位置可掛。
4. **以一條端到端情境與可執行測試驗證理解**，避免錯誤心智模型累積。
5. **把理解成果沉澱為圖、詞彙表、ADR 與測試**，降低後續維護與交接成本。

對個人學習者而言，最有效的「快速」不是找到神奇閱讀順序，而是把上述步驟變成可重複的習慣，並依專案特徵調整優先順序。

---

## 註腳

[^vans94]: von Mayrhauser, A., & Vans, A. M. (1994). Comprehension processes during large scale maintenance. In *Proceedings of the 16th International Conference on Software Engineering* (pp. 39–48). IEEE. https://doi.org/10.1109/ICSE.1994.296764
[^vans95]: von Mayrhauser, A., & Vans, A. M. (1995). Program comprehension during software maintenance and evolution. *Computer*, *28*(8), 44–55. https://doi.org/10.1109/2.402076
[^brooks83]: Brooks, R. (1983). Towards a theory of the comprehension of computer programs. *International Journal of Man-Machine Studies*, *18*(6), 543–554. https://doi.org/10.1016/S0020-7373(83)80031-5
[^pennington87]: Pennington, N. (1987). Stimulus structures and mental representations in expert comprehension of computer programs. *Cognitive Psychology*, *19*(3), 295–341. https://doi.org/10.1016/0010-0285(87)90007-8
[^letovsky87]: Letovsky, S. (1987). Cognitive processes in program comprehension. *Journal of Systems and Software*, *7*(4), 325–339. https://doi.org/10.1016/0164-1212(87)90032-X
[^norman83]: Norman, D. A. (1983). Some observations on mental models. In D. Gentner & A. L. Stevens (Eds.), *Mental models* (pp. 7–14). Lawrence Erlbaum Associates.
[^roehm12]: Roehm, T., Tiarks, R., Koschke, R., & Maalej, W. (2012). How do professional developers comprehend software? In *Proceedings of the 34th International Conference on Software Engineering* (pp. 255–265). IEEE. https://doi.org/10.1109/ICSE.2012.6227188
[^minelli15]: Minelli, R., Mocci, A., & Lanza, M. (2015). I know what you did last summer: An investigation of how developers spend their time. In *Proceedings of the 23rd IEEE International Conference on Program Comprehension* (pp. 25–35). IEEE. https://doi.org/10.1109/ICPC.2015.12
[^kruchten95]: Kruchten, P. (1995). Architectural blueprints: The "4+1" view model of software architecture. *IEEE Software*, *12*(6), 42–50. https://doi.org/10.1109/52.469759
[^brown18]: Brown, S. (2018-06-25). *The C4 model for software architecture*. InfoQ. https://www.infoq.com/articles/c4-architecture-model/
[^arc42]: Hruschka, P., & Starke, G. (2005). *arc42: The template for documenting software and system architectures*. https://arc42.org/overview
[^nygard11]: Nygard, M. (2011-11-15). *Documenting architecture decisions*. Cognitect Blog. https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions
[^murphy95]: Murphy, G. C., Notkin, D., & Sullivan, K. (1995). Software reflexion models: Bridging the gap between source and high-level models. In *Proceedings of the 3rd ACM SIGSOFT Symposium on the Foundations of Software Engineering* (pp. 18–28). ACM. https://doi.org/10.1145/222124.222136
[^meyer97]: Meyer, B. (1997). *Object-oriented software construction* (2nd ed.). Prentice Hall.
[^openapi]: OpenAPI Initiative. (n.d.). *About OpenAPI*. Retrieved 2026-12-25, from https://www.openapis.org/about
[^robinson06]: Robinson, I. (2006). *Consumer-driven contracts: A service evolution pattern*. martinfowler.com. https://martinfowler.com/articles/consumerDrivenContracts.html
[^evans03]: Evans, E. (2003). *Domain-driven design: Tackling complexity in the heart of software*. Addison-Wesley.
[^brandolini13]: Brandolini, A. (2013). *Introducing event storming*. https://www.eventstorming.com
[^wynne15]: Wynne, M. (2015-12-08). *Example mapping introduction*. Cucumber Blog. https://cucumber.io/blog/bdd/example-mapping-introduction/
[^feathers04]: Feathers, M. (2004). *Working effectively with legacy code*. Prentice Hall.
[^beck02]: Beck, K. (2002). *Test-driven development: By example*. Addison-Wesley.
[^marcus04]: Marcus, A., Sergeyev, A., Rajlich, V., & Maletic, J. I. (2004). An information retrieval approach to concept location in source code. In *Proceedings of the 11th Working Conference on Reverse Engineering* (pp. 214–223). IEEE. https://doi.org/10.1109/WCRE.2004.10
[^dit13]: Dit, B., Revelle, M., Gethers, M., & Poshyvanyk, D. (2013). Feature location in source code: A taxonomy and survey. *Journal of Software: Evolution and Process*, *25*(1), 53–95. https://doi.org/10.1002/smr.567
[^wilde95]: Wilde, N., & Scully, M. C. (1995). Software reconnaissance: Mapping program features to code. *Journal of Software Maintenance: Research and Practice*, *7*(1), 49–62.
[^spinellis03]: Spinellis, D. (2003). *Code reading: The open source perspective*. Addison-Wesley.
[^hunt02]: Hunt, A., & Thomas, D. (2002). Software archaeology. *IEEE Software*, *19*(2), 20–22. https://doi.org/10.1109/52.991327
[^sourcetrail]: CoatiSoftware. (n.d.). *Sourcetrail* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/CoatiSoftware/Sourcetrail
[^aider]: Gauthier, P. (n.d.). *Repository map*. Aider. Retrieved 2026-12-25, from https://aider.chat/docs/repomap.html
[^repobench]: Liu, T., Xu, C., & McAuley, J. (2023). *RepoBench: Benchmarking repository-level code auto-completion systems* [Preprint]. arXiv. https://arxiv.org/abs/2306.03091
[^padoan24]: Padoan, F., de Souza Santos, R., & Medeiros, R. P. (2024). *Charting a path to efficient onboarding: The role of software visualization* [Preprint]. arXiv. https://arxiv.org/abs/2401.09605
[^bouraffa23]: Bouraffa, A., Fuhrmann, G.-L., & Maalej, W. (2023). *Developers' visuo-spatial mental model and program comprehension* [Preprint]. arXiv. https://arxiv.org/abs/2304.09301
[^santos24]: Santos, I., Felizardo, K. R., Gerosa, M. A., & Steinmacher, I. (2024). *Software solutions for newcomers' onboarding in software projects: A systematic literature review* [Preprint]. arXiv. https://arxiv.org/abs/2408.15989
[^soloway84]: Soloway, E., & Ehrlich, K. (1984). Empirical studies of programming knowledge. *IEEE Transactions on Software Engineering*, *SE-10*(5), 595–609. https://doi.org/10.1109/TSE.1984.5010283
[^storey05]: Storey, M.-A. (2005). Theories, methods and tools in program comprehension: Past, present and future. In *Proceedings of the 13th International Workshop on Program Comprehension* (pp. 181–191). IEEE. https://doi.org/10.1109/WPC.2005.38
