# OWL（Web Ontology Language）是怎麼運作的？

## 摘要

OWL（Web Ontology Language，網頁本體語言）是 W3C 制定的本體（ontology）表示語言，用來以機器可處理的形式描述某一領域的概念、屬性、個體及其邏輯關係[^owl2-overview]。OWL 不是程式語言，也不是資料庫查詢語言；它的核心是一套**形式化語意**與**知識庫**，讓推理機（reasoner）能從已宣告的事實推導出未明確寫出的結論，例如自動算出類別階層、檢查定義矛盾、判斷個體屬於哪些類別[^owl2-primer][^wiki-owl]。

OWL 的運作可以拆成四個層次來理解：

1. **資料模型**：以 RDF 三元組（主詞—述詞—受詞）為基礎，承襲 RDFS 的類別與屬性概念[^wiki-owl][^wiki-rdfs]。
2. **邏輯基礎**：OWL DL 對應描述邏輯（Description Logic），OWL 2 對應 𝒮ℛ𝒪ℐ𝒬(𝐃)，語意以模型論（model theory）定義[^wiki-owl]。
3. **推理機制**：推理機執行一致性檢查、分類（classification）、實現（realization）等工作[^protege-reasoners][^wiki-reasoner]。
4. **可計算性取捨**：OWL 2 提供 EL、QL、RL 三個剖面（profiles），用不同表達力換取多項式時間推理或資料庫相容性[^owl2-profiles][^owl2-overview]。

以下依序說明這些層次，並以實際範例與工具生態收尾。

## 一、OWL 在語意網堆疊中的位置

語意網（Semantic Web）的標準堆疊中，RDF 提供最基本的「主詞—述詞—受詞」三元組資料模型，RDFS 在其上加入類別、子類別、屬性、定義域（domain）與值域（range）等詞彙；OWL 則建構在 RDF 與 RDFS 之上，提供更豐富的本體建構子[^wiki-owl][^wiki-rdfs]。

```mermaid
flowchart TB
    A["RDF：三元組資料模型"] --> B["RDFS：類別、屬性、子類別、定義域/值域"]
    B --> C["OWL：形式化本體語言"]
    C --> D1["OWL 2 EL：大型本體、多項式時間"]
    C --> D2["OWL 2 QL：資料庫查詢改寫"]
    C --> D3["OWL 2 RL：規則引擎、RDF 三元組"]
    C --> E["推理機：HermiT、Pellet、ELK 等"]
    E --> F["推論結果：分類、一致性、實現"]
```

OWL 文件中常以 RDF 文件交換，RDF/XML 是規範性的交換語法；OWL 2 另外定義了 Function-Style Syntax、OWL/XML、Manchester Syntax 與 Turtle 等語法[^owl2-overview][^wiki-owl]。換言之，OWL 本體可以被序列化成多種表面語法，但背後的語意是同一套。

## 二、核心構成要素

### 2.1 類別、屬性與個體

OWL 知識庫的基本元素包括[^owl2-primer]：

- **類別（classes）**：一組個體的集合，例如 `Person`、`Physician`、`Hospital`。類別對應描述邏輯中的概念（concept）。
- **屬性（properties）**：個體之間或個體與資料值之間的關係。物件屬性（object property）連結個體，例如 `hasParent`；資料屬性（data property）連結個體與字面值（literal），例如 `hasAge`。
- **個體（individuals）**：領域中的具體物件，例如 `Alice`、`TaipeiHospital`。
- **資料值（data values）**：如整數、字串、日期等，使用 XML Schema 資料型別。

在 OWL 的抽象語法與描述邏輯對照中，OWL 類別對應 DL 概念，OWL 屬性對應 DL 角色（role），個體在兩邊同名[^wiki-owl]。

### 2.2 TBox 與 ABox

本體與事實資料通常分成兩部分[^owl2-primer]：

- **TBox（terminological box，術語框）**：宣告概念層次的知識，也就是類別之間的關係與限制，例如「醫師是人的子類別」、「每位醫師至少受僱於一間醫院」。
- **ABox（assertional box，斷言框）**：宣告個體層次的事實，例如「`Alice` 是 `Physician`」、「`Alice` 受僱於 `TaipeiHospital`」。

推理機同時讀取 TBox 與 ABox，才能推出關於具體個體的結論。

### 2.3 公理（axioms）與類別表達式

OWL 用公理描述知識，常見的種類包括：

- **子類別公理**：`SubClassOf(Physician Person)`，表示醫師是人的子類別。
- **等價公理**：`EquivalentClasses(Doctor Physician)`。
- **類別表達式**：以交集、聯集、互補、存在量詞、全稱量詞、基數限制等組合出複雜的類別。例如 `Person and hasChild some Person` 定義「有小孩的人」。
- **屬性公理**：定義屬性之間的子屬性關係、逆屬性、遞移性、對稱性、函數性（functional）、反函數性等。
- **個體公理**：宣告個體屬於某類別、個體之間相等或不同。

一個教學性的例子是：定義「開心家庭」為所有「有小孩且所有小孩都只有女孩」的人[^owl2-primer]。在 OWL 中可寫成概念層次的公理；推理機便能判斷某個已宣告為具有某種小孩狀況的個體是否屬於此類，即使使用者從未明確宣告該個體是「開心家庭」。

## 三、邏輯基礎：描述邏輯與模型論語意

### 3.1 描述邏輯

OWL DL 的語意直接建立在描述邏輯（Description Logic, DL）上。DL 是一階邏輯（first-order logic）的一個可判定（decidable）片段，設計目標是在可接受的計算複雜度下提供足夠的表達力[^wiki-owl]。

OWL 1 的 DL 對應 𝒮ℋ𝒪ℐ𝒩(𝐃)，OWL 2 則對應 𝒮ℛ𝒪ℐ𝒬(𝐃)[^wiki-owl]。這些符號代表一組邏輯特性的縮寫組合，例如：

| 符號 | 對應特性 |
|---|---|
| 𝒮 | 遞移角色（transitive roles） |
| ℋ | 角色階層（role hierarchy） |
| 𝒪 | 名詞類別／`one of` 列舉 |
| ℐ | 逆屬性（inverse properties） |
| 𝒩 | 基數限制（cardinality restrictions） |
| 𝒬 | 合格基數限制（qualified cardinality） |
| 𝐃 | 資料型別（data types） |
| ℛ | 角色組合、反身性、非反身性、非對稱性 |

（符號含義整理自 Wikipedia 對 OWL 的描述[^wiki-owl]。）

### 3.2 模型論語意

OWL 的語意不是「用規則執行」的運算語意，而是模型論語意：一個本體對應一組模型（interpretation），本體中的公理是對模型的約束。若某個結論在所有滿足公理的模型中皆成立，該結論就是本體所蘊含（entailed）的[^owl2-overview]。

這帶來兩個重要結果：

1. **單調性（monotonicity）**：加入新事實不會推翻舊的蘊含；新的知識只會讓模型集合縮小，不會讓原本成立的結論失效。
2. **開放世界假設（Open World Assumption, OWA）**：知識庫沒有寫出來的事實，不視為假，而是未知[^wiki-owl][^owlready2-owa]。

### 3.3 開放世界與封閉世界

傳統關聯式資料庫與 Prolog 採用封閉世界假設（Closed World Assumption, CWA）：資料庫沒有的資料就當成假。OWL、RDF 與描述邏輯則採用開放世界假設：未陳述的資訊是未知，不是假[^wiki-owl][^owlready2-owa]。

| 面向 | 開放世界假設（OWA） | 封閉世界假設（CWA） |
|---|---|---|
| 核心原則 | 沒有證據不代表不存在 | 沒有證據即為不存在 |
| 典型系統 | OWL、RDF、描述邏輯、語意網 | SQL 資料庫、Prolog |
| 未知事實的查詢結果 | 未知／無法判定 | 假 |
| 否定資訊 | 需以公理明示（如 disjointness） | 以否定即失敗（negation as failure）處理 |
| 名稱假設 | 無唯一名稱假設，兩個 IRI 未必指不同物件 | 通常視不同識別為不同物件 |

（比較整理自 OWA 的說明資料與 Owlready2 文件[^owlready2-owa]。）

在 OWL 中，若要知道某個個體「不屬於」某類別，必須明確宣告，例如透過互斥（disjointness）公理或基數限制。這也是為何實務上常需要額外工具做「局部封閉世界推理」[^owlready2-owa]。

## 四、推理如何運作

### 4.1 核心推理任務

推理機（reasoner）對 OWL 本體執行下列常見任務[^protege-reasoners][^wiki-reasoner]：

- **一致性檢查（consistency checking）**：本體是否存在至少一個模型？若某個類別是「不可能存在」的（unsatisfiable），推理機可回報。
- **分類（classification）**：計算完整的類別階層，把透過定義隱含的 `SubClassOf` 關係找出來，形成推論後的類別樹。
- **實現（realization）／個體分類**：判斷每個個體最特定（most specific）的類別。
- **可滿足性（satisfiability）與蘊含（entailment）**：判斷類別是否有實例、判斷某公理是否被本體蘊含。
- **查詢（query answering）**：找出符合某個類別表達式的個體。

```mermaid
flowchart LR
    A["OWL 本體（TBox + ABox）"] --> B["推理機"]
    C["形式化語意（DL / 模型論）"] --> B
    B --> D["一致性檢查"]
    B --> E["分類：推論類別階層"]
    B --> F["實現：個體歸類"]
    B --> G["蘊含與查詢"]
```

### 4.2 演算法與複雜度

不同表達力的片段需要不同推理演算法。OWL 2 定義的三個剖面就是這個取捨的產物[^owl2-overview][^owl2-profiles]：

- **OWL 2 EL**：基於 ℰℒ 描述邏輯，所有標準推理任務可在**多項式時間**內完成，適合具有大量類別與屬性的應用，例如生物醫學本體。
- **OWL 2 QL**：基於 DL-Lite 家族，聯結查詢（conjunctive queries）可在 **LogSpace（AC⁰）**層級以改寫成 SQL 的方式回答，適合以關聯式資料庫為底層的查詢場景。
- **OWL 2 RL**：基於 Description Logic Programs（DLP），可在**多項式時間**內以規則引擎（如 Datalog 風格）對 RDF 三元組進行推理。

OWL 2 DL 本身具有可判定性，但最壞情況複雜度很高；實務上推理機使用最佳化過的演算法與啟發式，並常針對特定剖面選用專用推理機[^wiki-reasoner][^owl2-profiles]。

### 4.3 推理機範例

常見的 OWL 推理機包括[^wiki-reasoner][^protege-reasoners]：

- **Pellet**：開源、Java 實作的 OWL DL 推理機，常與 Protégé 搭配。
- **HermiT**：以 hypertableau 演算法為核心的 OWL 2 推理機。
- **FaCT++**：C++ 實作、強調效能與完備性的 OWL DL 推理機。
- **ELK**：針對 OWL 2 EL 最佳化的高效能推理機，常用於 SNOMED CT 等大型本體。
- **RacerPro**：商業推理機與推論伺服器。
- **Jena**：Java 框架，內含 RDFS/OWL 的語意推理子系統。

## 五、語法與工具

### 5.1 多種語法

OWL 2 本體可用不同語法書寫[^owl2-overview][^wiki-owl]：

- **RDF/XML**：規範性的交換格式，OWL 本體常以 RDF 文件發布。
- **Turtle**：RDF 的簡潔文字序列化語法，較易人讀。
- **OWL/XML**：直接對應 OWL 結構的 XML 語法，方便用 XML 工具處理。
- **Function-Style Syntax**：貼近邏輯結構的語法，用於定義規格與語意。
- **Manchester Syntax**：人類可讀的框架式語法，常見於本體編輯器與 DL 查詢介面。

不同語法之間的語意等價，僅是編碼方式不同。實務上不會直接手寫全部的 RDF 三元組，通常透過編輯器產生，再以 RDF/XML 或 Turtle 交換。

### 5.2 編輯器與生態

**Protégé** 是 Stanford University 開發的免費開源本體編輯器，支援 OWL 2，並可連接描述邏輯推理機執行一致性檢查、分類與個體歸類[^protege]。WebProtégé 提供瀏覽器版編輯功能，WHO 的 ICD-11 即透過 WebProtégé 建置[^protege]。推理機可透過 DIG 介面或直接 API 與編輯器整合[^protege-reasoners]。

在實際應用上，**SNOMED CT** 的臨床術語模型以描述邏輯為基礎[^snomed-owl]。其概念定義以 OWL Functional-Style Syntax 表示，且其邏輯剖面是 OWL 2 EL 的子集[^snomed-owl]。這讓大型醫學本體能自動推論階層與檢查定義一致性。

## 六、為何「運作」起來與其限制

### 6.1 OWL 的主要價值

OWL 讓領域知識可以[^owl2-primer][^wiki-owl]：

- 以明確、可共用的詞彙描述概念與關係；
- 由推理機自動檢查本體是否矛盾；
- 從宣告的規則推導未明寫的分類與個體歸屬；
- 讓不同系統與資料集能以同一套本體對齊、交換與整合。

### 6.2 常見誤解與限制

- **OWL 不是資料庫**：它不假設世界封閉，也不能直接回傳「查無資料即為否」；需要封閉世界語意的場景必須額外處理[^owlready2-owa]。
- **OWL Full 不可判定**：OWL Full 允許類別同時被當作個體（metaclass），語意是 RDFS 的擴充，但推理不可判定，實務上通常使用 OWL DL 及其剖面[^wiki-owl]。
- **表達力與效能需取捨**：越豐富的公理通常推理越昂貴；大型本體常選用 OWL 2 EL 等剖面，並以專用推理機處理[^owl2-profiles][^owl2-overview]。

## 七、結論

OWL 的運作基礎是「以 RDF 三元組承載資料、以描述邏輯定義語意、以推理機執行蘊含計算」。使用者透過 TBox 描述概念與規則、透過 ABox 宣告個體事實，OWL 的模型論語意決定哪些結論必然成立，推理機則負責算出分類、實現與一致性等結果。OWL 2 進一步以 EL、QL、RL 三個剖面調節表達力與計算成本，並與 RDF、SPARQL、Protégé 及各式推理機形成完整生態。理解 OWL 的關鍵，在於區分「宣告的知識」、「語意蘊含的知識」以及「開放世界下的未知」，這三者共同構成了 OWL 的運作方式。

## 參考文獻

[^owl2-overview]: W3C OWL Working Group. (2012, December 11). OWL 2 Web Ontology Language document overview (Second Edition). W3C Recommendation. Retrieved 2026-12-18, from https://www.w3.org/TR/owl2-overview/

[^owl2-primer]: W3C OWL Working Group. (2009, October 27). OWL 2 Web Ontology Language primer. W3C Recommendation. Retrieved 2026-12-18, from https://www.w3.org/TR/owl2-primer/

[^owl2-profiles]: W3C OWL Working Group. (2012, December 11). OWL 2 Web Ontology Language profiles (Second Edition). W3C Recommendation. Retrieved 2026-12-18, from https://www.w3.org/TR/owl2-profiles/

[^wiki-owl]: Wikipedia contributors. (2026). Web Ontology Language. Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/Web_Ontology_Language

[^wiki-rdfs]: Wikipedia contributors. (2026). RDF Schema. Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/RDFS

[^wiki-reasoner]: Wikipedia contributors. (2026). Semantic reasoner. Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/Semantic_reasoner

[^owlready2-owa]: Owlready2 documentation. (n.d.). Disjointness, open and local closed world reasoning. Retrieved 2026-12-18, from https://owlready2.readthedocs.io/en/latest/disjoint.html

[^protege]: Stanford Center for Biomedical Informatics Research. (n.d.). Protégé. Retrieved 2026-12-18, from https://protege.stanford.edu/

[^protege-reasoners]: Protégé Wiki. (n.d.). Using reasoners. Retrieved 2026-12-18, from https://protegewiki.stanford.edu/wiki/Using_Reasoners

[^snomed-owl]: SNOMED International. (n.d.). SNOMED CT logical profile specification. Retrieved 2026-12-18, from https://docs.snomed.org/snomed-ct-specifications/snomed-ct-logical-profile-specification/specification/3.2-profile-specification
