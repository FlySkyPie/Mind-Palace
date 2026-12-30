# OWL 推論與 SPARQL 查詢：意義、關係與實務界線

## 摘要

在語意網（Semantic Web）技術堆疊中，**OWL 推論**是依據 OWL 的形式語意，從已宣告的知識推導出邏輯上必然成立、但未明說的知識；**SPARQL 查詢**則是對 RDF 圖資料進行模式比對與擷取的 W3C 標準查詢語言。兩者並非同一件事：SPARQL 的預設行為只比對「明寫在圖中的三元組」，本身不做推論；但 SPARQL 1.1 定義了**蘊含制度（entailment regimes）**，讓查詢引擎可以結合 RDFS 或 OWL 的蘊含關係來回答「推論後才成立」的答案。實務上，兩者通常透過「先用推論機（reasoner）飽和化圖，再用 SPARQL 查詢」或「查詢改寫」兩種方式接合。本報告說明兩者的定義、核心任務、關聯機制，以及開放世界假設、效能取捨與常見誤用。

---

## 1. 背景：三層技術堆疊

語意網的資料與知識表徵大致分為三層：

- **RDF**：以「主詞—述詞—受詞」三元組構成的有向標籤圖，是資料模型。
- **OWL**：建立在 RDF 之上的本體描述語言，加入類別階層、屬性特徵（遞移、對稱、反轉、函數性）、互斥、基數限制等具形式語意的構造。
- **SPARQL**：查詢與操作 RDF 圖的標準語言。

OWL 本體本身也是以 RDF 三元組序列化；因此 SPARQL 可以直接讀取 OWL 檔案，但「讀取本體的三元組」與「依 OWL 語意進行推論」是不同層次的事[^owl2-primer][^sparql-overview]。

```mermaid
flowchart TB
    A["SPARQL 查詢／更新"] --> B["OWL 本體與知識（具形式語意）"]
    B --> C["RDF 資料模型（三元組圖）"]
    D["OWL 推論機"] --> B
    D --> E["蘊含的新三元組"]
    E --> C
    A -. "蘊含制度：可選用推論結果" .-> D
```

---

## 2. OWL 推論是什麼？

### 2.1 定義

OWL 2 Primer 指出，OWL 是一種基於計算邏輯的語言，其知識可由電腦程式進行推論，用途包括**驗證知識的一致性**，以及**把隱含知識顯式化**（make implicit knowledge explicit）[^owl2-primer]。推論（reasoning）、推論（inference）與蘊含（entailment）在 OWL 語境中常互換使用：給定一組公理（axioms），推論機依形式語意計算出所有在邏輯上被蘊含的結論，也就是「在所有滿足該公理的模型中皆為真」的陳述[^owl2-primer]。

OWL 2 DL 的直接語意與描述邏輯 **SROIQ** 相容，並在其上加入資料型別等構造[^owl2-direct]。這使 OWL 2 DL 的推論具備可靠（sound）且完備（complete）的理論基礎，但也帶來很高的最壞情況計算複雜度；因此 W3C 另定義 OWL 2 EL、QL、RL 三個可處理的子集（profiles）[^owl2-direct][^owl2-profiles]。

### 2.2 推論的兩大前提

- **開放世界假設（Open-World Assumption, OWA）**：若某事實未出現在本體中，它只是「可能缺少但可能為真」，而不是假。Primer 明確對比資料庫的封閉世界假設：資料庫查不到通常視為假，OWL 文件查不到則可能是尚未陳述[^owl2-primer]。
- **無唯一名稱假設（No Unique Name Assumption）**：不同名稱不必然代表不同個體；除非明示 `owl:differentFrom` 或不同個體公理，兩個 IRI 可能指涉同一對象[^owl2-primer]。

此外，OWL 的模型論蘊含本質上具單調性（monotonic）：新增公理只會增加、不會撤回已蘊含的結論[^owl2-primer]。

### 2.3 常見推論任務與可推得的結果

| 任務 | 說明 | 例子 |
| :--- | :--- | :--- |
| 一致性檢查（consistency checking） | 判斷整組公理是否存在模型 | 個體同時屬於兩個互斥類別即不一致 |
| 可滿足性檢查（satisfiability） | 判斷某類別是否可能擁有實例 | 定義自相矛盾的類別歸入 `owl:Nothing` |
| 分類（classification） | 計算類別與屬性的包含階層 | 由 `Mother ≡ Woman ⊓ ∃hasChild.Person` 推出 `Mother ⊑ Person` |
| 實現化（realization） | 找出個體最特定的所屬類別 | 有 `hasChild` 的 `Alice` 被歸為 `Parent` |
| 屬性與個體事實推導 | 套用屬性特徵、反轉、遞移等 | `siblingOf` 對稱且 `Alice siblingOf Bob`，推出 `Bob siblingOf Alice` |

這些結果可以「具體化（materialization）」成額外三元組存入圖中，也可以在查詢時按需計算[^sparql-entailment]。

### 2.4 代表性推論機

- **HermiT**：基於 hypertableau 演算，為 OWL 2 DL 推論機，常作為 Protégé 的預設推論機[^hermit]。
- **Pellet**：Java 實作的 OWL 2 DL 推論機，可檢查一致性、計算分類階層、解釋推論，並**回答 SPARQL 查詢**[^pellet]。
- **ELK**：針對 OWL 2 EL 子集的 Java 推論機，適用於大型生物醫學本體等可於多項式時間推論的場景[^elk]。

---

## 3. SPARQL 查詢是什麼？

SPARQL 是「SPARQL Protocol and RDF Query Language」的遞迴縮寫，為 W3C 標準的 RDF 查詢與操作語言；SPARQL 1.1 於 2013-03-21 成為 W3C 建議書，提供查詢、更新、聯邦查詢、屬性路徑等規格[^sparql-overview][^sparql-query]。

SPARQL 的基本操作是**子圖比對（subgraph matching）**：查詢中的基本圖形模式（Basic Graph Pattern, BGP）會與資料圖中的三元組進行比對，變數綁定到符合的 IRI、空白節點或字面值。主要查詢形式包括：

- `SELECT`：回傳符合的變數綁定表。
- `ASK`：回傳布林值，表示是否存在符合結果。
- `CONSTRUCT`：以符合結果建構新的 RDF 圖。
- `DESCRIBE`：回傳描述某資源的 RDF 圖。

SPARQL 1.1 另加入屬性路徑（property paths）、聚合、子查詢、`SERVICE` 聯邦查詢，以及 `INSERT`／`DELETE` 等更新能力[^sparql-query][^sparql-overview]。

**關鍵點**：SPARQL 規格的預設語意是**簡單蘊含（simple entailment）**，也就是只比對「明確存在於資料集中的三元組」，並不會自動套用 RDFS 或 OWL 的語意推論[^sparql-entailment]。

---

## 4. 兩者有何關聯？

答案是「**有關聯，但預設不互相包含**」：推論負責產生隱含知識，查詢負責取用知識；SPARQL 透過「蘊含制度」這個擴充點，把推論能力接進來。

### 4.1 若不接合：查詢只看明寫的三元組

假設圖中只有：

```turtle
:ex Dog rdfs:subClassOf :ex Mammal .
:ex Fido rdf:type :ex Dog .
```

在 SPARQL 預設（simple entailment）下，查詢 `SELECT ?x WHERE { ?x rdf:type :ex Mammal }` **不會**回傳 `:ex Fido`，因為圖中沒有這條三元組。只有先推論並把 `:ex Fido rdf:type :ex Mammal` 加入圖中，查詢才會命中[^sparql-entailment]。

### 4.2 接合機制：SPARQL 1.1 蘊含制度

SPARQL 1.1 Entailment Regimes 規格指出，由於 RDF、RDFS、OWL 等標準提供了語意解讀，可從明示斷言推得額外 RDF 陳述，因此許多應用需要讓 SPARQL 的基本圖形模式比對改以「語意蘊含關係」而非「明示圖結構」來定義[^sparql-entailment]。規格定義的蘊含制度包括：

- **RDF entailment**：辨識少量 RDF 詞彙語意。
- **RDFS entailment**：套用 `rdfs:subClassOf`、`rdfs:subPropertyOf`、`rdfs:domain`、`rdfs:range` 等規則。
- **D-entailment**：辨識資料型別語意。
- **OWL 2 Direct Semantics entailment regime**：以 OWL 2 DL 直接語意回答查詢，但對查詢有嚴格限制：被查詢的圖必須是合法的 OWL 2 DL 本體，查詢只能使用可對應為 OWL 公理的合取式基本圖形模式，變數需以 `rdf:type` 宣告其為類別、屬性、個體等角色，且不允許屬性路徑等構造；若本體不一致，系統必須回報錯誤[^sparql-entailment][^owl2-direct]。
- **OWL 2 RDF-Based Semantics entailment regime**：對 RDF 圖的限制較寬鬆，任何合法 SPARQL 查詢皆可，但對應的蘊含關係較弱且語意不同於直接語意[^sparql-entailment]。
- **OWL 2 RL**：規格指出 OWL 2 RL 是適合以規則技術實作的子集，其查詢答案可在 RDF 三元組上套用 OWL 2 RL/RDF 規則計算[^sparql-entailment][^owl2-profiles]。
- **RIF Core**：以規則交換格式進行規則式推論[^sparql-entailment]。

```mermaid
flowchart LR
    Q["SPARQL 查詢\n（BGP／SELECT 等）"] --> E{"查詢引擎"}
    E -->|"預設：simple entailment"| G["RDF 圖中明寫的三元組"]
    E -->|"啟用 entailment regime"| R["推論機／規則引擎"]
    R -->|"RDFS、OWL 2 DL、OWL 2 RL…"| G
    G --> A["答案：可能包含蘊含三元組"]
```

### 4.3 實作方式：具體化 vs 查詢改寫

規格本身只定義「哪些答案才算正確」（以 E-entailment 與作用圖 scoping graph 等條件描述），並不強制實作方式[^sparql-entailment]。把推論接進 SPARQL 有兩種常見策略：

1. **前向鏈結／具體化（materialization）**：先由推論機（或 OWL 2 RL 規則引擎）把所有蘊含三元組算出並寫回三元組儲存庫，之後 SPARQL 只查「飽和後的圖」。查詢速度快，但儲存量增加、匯入與更新成本較高[^sparql-entailment]。
2. **反向鏈結／查詢改寫（query rewriting）**：不預存推論結果，而是在查詢時改寫或擴展查詢，以取得蘊含答案。沒有額外儲存成本，但查詢時計算較重[^sparql-entailment]。

部分推論機本身就能回答 SPARQL 查詢，例如 Pellet 的文件列出的功能包含「answer SPARQL queries」[^pellet]，顯示推論與查詢在工具層次也可直接整合。

### 4.4 容易混淆的點：屬性路徑不是推論

SPARQL 1.1 的**屬性路徑**（例如 `?x :partOf+ ?y`）可沿著圖中既有的邊做任意長度比對，外觀上像「沿著關聯推導」，但本質上是**圖遍歷的語法糖**，只走訪已存在的邊；它不會像 OWL 蘊含制度那樣產生「原本不存在的邊」或套用類別階層、對稱、反轉、基數等語意。兩者可互補：可以在已具體化推論結果的圖上，再使用屬性路徑查詢[^sparql-query][^sparql-entailment]。

---

## 5. 實務注意事項與批判性反思

- **開放世界與查詢結果的落差**：OWL 推論不會因為「查不到」而推得「不存在」。若應用需要「未登錄即為否」的封閉世界行為，必須另外以關閉世界規則、SHACL 驗證或明確否定公理處理；直接假設 SPARQL `ASK` 的失敗等同否定，會違背 OWL 語意[^owl2-primer]。
- **一致性的代價**：OWL 2 DL 完整推論最壞情況複雜度高，且不一致的本體在 Direct Semantics 蘊含制度下必須報錯[^sparql-entailment][^owl2-direct]。實務上常選 OWL 2 RL（規則式、可預測）或 OWL 2 EL（多項式時間）以換取規模[^owl2-profiles][^elk]。
- **工具支援差異**：並非所有三元組儲存庫都內建完整的 OWL 2 DL 推論；「SPARQL 端點」也不必然啟用蘊含制度。使用前應確認查詢引擎的預設蘊含層級，否則同一查詢在不同系統可能得到不同答案[^sparql-entailment]。
- **來源權威性**：本報告主要依賴 W3C 建議書與推論機官方文件，屬規範性與專案層級的高權威來源；W3C 文件年份為 2012–2013，但 SPARQL 1.1 與 OWL 2 仍是現行穩定標準，相關語意定義未變。個別推論機的效能與功能宣稱則來自專案自身頁面，讀者應以實際版本與基準測試為準[^hermit][^pellet][^elk]。

---

## 結論

- **OWL 推論**＝依 OWL 形式語意，從公理導出邏輯蘊含的新知識，核心任務包含一致性檢查、分類、可滿足性與實現化。
- **SPARQL 查詢**＝對 RDF 圖做子圖比對的標準查詢語言；預設只匹配明寫三元組，不做推論。
- **關聯**：兩者共享 RDF 三元組模型；SPARQL 1.1 以蘊含制度為橋梁，讓查詢可以採用 RDFS/OWL 蘊含結果，可透過預先具體化或查詢改寫實作；OWL 2 DL 蘊含制度對查詢格式有嚴格限制，OWL 2 RL 則適合規則式實作。

---

[^owl2-primer]: World Wide Web Consortium. (2012-12-11). *OWL 2 Web Ontology Language Primer (Second Edition)*. https://www.w3.org/TR/owl2-primer/
[^owl2-direct]: World Wide Web Consortium. (2012-12-11). *OWL 2 Web Ontology Language Direct Semantics (Second Edition)*. https://www.w3.org/TR/owl2-direct-semantics/
[^owl2-profiles]: World Wide Web Consortium. (2012-12-11). *OWL 2 Web Ontology Language Profiles (Second Edition)*. https://www.w3.org/TR/owl2-profiles/
[^sparql-overview]: World Wide Web Consortium. (2013-03-21). *SPARQL 1.1 Overview*. https://www.w3.org/TR/sparql11-overview/
[^sparql-query]: World Wide Web Consortium. (2013-03-21). *SPARQL 1.1 Query Language*. https://www.w3.org/TR/sparql11-query/
[^sparql-entailment]: World Wide Web Consortium. (2013-03-21). *SPARQL 1.1 Entailment Regimes*. https://www.w3.org/TR/sparql11-entailment/
[^hermit]: Information Systems Group, University of Oxford. (n.d.). *HermiT Reasoner*. Retrieved 2026-12-29, from http://www.hermit-reasoner.com/
[^pellet]: Stardog Union. (n.d.). *Pellet: OWL 2 reasoner for Java* [Computer software]. GitHub. Retrieved 2026-12-29, from https://github.com/stardog-union/pellet
[^elk]: Live Ontologies Project. (n.d.). *ELK reasoner* [Computer software]. GitHub. Retrieved 2026-12-29, from https://github.com/liveontologies/elk-reasoner
