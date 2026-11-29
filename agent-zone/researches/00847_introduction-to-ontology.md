# 本體論（Ontology）導論

## 摘要

「本體論」（ontology）是一個橫跨哲學與資訊科學的詞彙，兩者共享同一個字根，卻指向截然不同的活動。在哲學上，本體論是形上學（metaphysics）的核心分支，追問「何物存在」以及「存在本身是什麼意思」；在資訊科學上，本體論則是一份人工製品，用形式化語言描述某個領域的概念、關係與規則，以便機器交換與推論知識[^wiki-onto]。本報告先梳理哲學本體論的詞源、核心問題、關鍵概念與主要思想家，再說明本體論在資訊科學中的定義、構成要素、語言標準、上層本體論、工程方法論與工具，最後整理兩者之間的張力與批判。全報告為獨立文件，不需任何背景預設即可閱讀。

---

## 1. 什麼是哲學的本體論

本體論是研究「存有」（being）的哲學學科，字源為希臘文 ὄντως（ontos，意為「存有者」）與 λογία（logia，意為「學問、論述」）[^wiki-onto]。它傳統上被理解為形上學的一個子領域，處理「實在界最普遍的特徵」：存在（existence）的本性、所有存有者共有的特徵，以及存有者如何被劃分為基本的存有範疇（categories of being）[^wiki-onto]。

本體論與各別科學（生物學、天文學等）的差別在於後者只研究有限的存有領域，而本體論企圖找出世界的「基本積木」，並在最普遍的層次上刻畫實在界整體[^wiki-onto]。

亞里斯多德（Aristotle）在《形上學》第四卷稱這門學問為「第一哲學」（prōtē philosophia），其對象是「就存有而論的存有」（to on hēi on）——即中立地適用於一切真實之物的探究[^britannica-onto]。

---

## 2. 詞源與術語史

古希臘人並未使用「ontology」一字。拉丁文形式 *ontologia* 要到十七世紀初才出現：

- **Jacob Lorhard（Lorhardus）** 於其著作《Ogdoas Scholastica》（1606）中最早使用 *ontologia* 一詞。在一幅著名的圖示中，Lorhard 將「Ontologia」描繪為研究超越性概念（transcendentals：存有、本質、某物、一、真、善）的學問[^wiki-onto-is][^britannica-onto]。
- **Rudolf Goclenius（Göckel）** 在《Lexicon philosophicum》（1613）中收錄 *ontologia* 作為形上學的同義詞；部分文獻將該詞的創制歸功於他[^britannica-onto][^encyclopedia-history]。
- **Christian Wolff（1679–1754）** 則透過《Philosophia prima sive Ontologia methodo scientifica pertractata》（1730）讓這個詞在哲學界普及。Wolff 將本體論定義為 *scientia entis in genere*（「關於一般存有的科學」），並把它安置為形上學的基礎部分——「一般形上學」，與「特殊形上學」（宇宙論、心理學、自然神學）相對[^sep-wolff][^jstor-history]。

關於這個詞的早期歷史，學界公認的關鍵文獻之一為「On the Early History of 'Ontology'」[^jstor-history]。

---

## 3. 核心問題

本體論追問一些最根本的問題：

1. **何物存在？**（清單式問題：世界上有哪些東西？）
2. **存有的本性是什麼？**（某物「存在」是什麼意思？）
3. **最普遍的存有範疇有哪些？**（如何把所有存在之物歸入基本種類？）
4. **所有存有者共有的特徵是什麼？**
5. **存有與非存有（虛無）差別何在？**（為何有物存在而非一無所有？）
6. **存有者之間如何相互關聯？**（依賴、組成、同一等關係）
7. **不同種類之物的存在模式為何？**（例如數、虛構對象、道德事實、共相的存在地位）[^wiki-onto][^britannica-onto]

---

## 4. 關鍵概念

### 4.1 存有／存在（Being / Existence）

本體論最基本的概念。存有涵蓋整個實在界與其中每一個存有者；最廣義下，存有只與非存有或虛無相對。有哲學家主張存在是心靈性的（如 George Berkeley：「存在即是被知覺」），也有「埃利亞原理」（Eleatic principle）主張「力量是存有的標記」，亦即唯有具因果力者才真正存在[^wiki-onto]。

### 4.2 共相與個別（Universals vs. Particulars）

**個別物（particulars）** 是獨一、不可重複的存有者（例如蘇格拉底、泰姬瑪哈陵）；**共相（universals）** 是一般、可重複出現的存有者（例如顏色「綠」、性質「圓」）。「共相問題」——共相究竟客觀存在（柏拉圖式實在論）、僅存在於心中（概念論 conceptualism）、抑或根本不存在（唯名論 nominalism）——是本體論中持久的核心爭議[^wiki-onto]。

### 4.3 實體（Substance）

實體是承載性質與關係的個別存有者。實體被視為實在界的基本積木，可獨立存在（具有本體獨立性）；性質與關係則無法脫離實體而存在[^wiki-onto]。

### 4.4 範疇（Categories）

範疇是存有的最高種類（genera）。一套範疇系統旨在提供實在界的完整清單。亞里斯多德的十範疇——實體、量、質、關係、地點、時間、姿態、狀態、動作、遭受——是史上第一個系統性的例子；康德（Kant）則提出十二範疇，分為量、質、關係、模態四類[^sep-categories][^wiki-onto]。

### 4.5 模態（Modality）

模態處理**可能性**、**必然性**與**現實性**。模態邏輯將這些概念形式化；「可能世界」（possible worlds）語意學把「可能」分析為「至少在某個可能世界中為真」，把「必然」分析為「在所有可能世界中為真」。模態實在論（David Lewis）主張可能世界與現實世界一樣真實而具體[^wiki-onto]。

### 4.6 部分整體學（Mereology）

部分整體學研究**部分與整體**的關係。關鍵問題包括：任何一組存有者是否都構成一個整體？整體是否為「多於其各部分的嶄新對象」？（此即「材料構成問題」material constitution）[^sep-mereology]。

### 4.7 同一性（Identity）

**性質同一性**指兩個東西擁有完全相同的特徵；**數目同一性**指只有單一存有者。**歷時同一性**（diachronic identity）則追問一個存有者在時間中歷經變化後是否仍是同一者[^wiki-onto]。

### 4.8 本體依賴（Ontological Dependence）

若某物在缺乏另一物時無法存在，則前者本體上依賴後者（例如蘋果的表面依賴該顆蘋果）。與之密切相關的是「形上奠基」（metaphysical grounding）——奠基項與被奠基事實之間的關係[^wiki-onto]。

---

## 5. 主要人物與立場

### 5.1 亞里斯多德（384–322 BCE）

西方本體論的奠基者。《形上學》第四卷將研究對象界定為「就存有而論的存有」。他提出史上第一個系統性的範疇理論（十範疇，以**實體**為首），主張實體是基本存有者，其餘範疇（質、量、關係等）皆依賴實體。他對共相的立場是**溫和實在論**：共相存在於個別實體之中（in re），而非像柏拉圖的理型那樣獨立自存[^sep-aristotle]。

### 5.2 多瑪斯．阿奎那（1224–1274）

阿奎那融合亞里斯多德本體論與基督教神學。他提出**本質**（essence，一物是什麼）與**存在／存有活動**（esse，存在的行動）之區分：對阿奎那而言，esse 是使本質得以存在的現實活動；存在不是本質的一項性質，而是本質的現實性。在上帝之中，本質與存在同一（上帝是純現實）；在受造物中，二者有實在區別。他也發展了**超越性概念**（transcendentals）理論——即適用於一切存有者的最普遍屬性（一、真、善）[^wiki-onto][^aquinas].

### 5.3 笛卡兒（1596–1650）

笛卡兒提出**實體二元論**：實在界由兩種不同種類的實體構成——**心靈**（res cogitans，思維實體）與**物質**（res extensa，延展實體）；兩者互相獨立卻又因果互動。他也提出上帝存在的**本體論論證**：上帝既定義為「至為完美的存有者」，就必然存在，因為存在是一種完善性[^wiki-onto][^sep-descartes-arg]。

### 5.4 Christian Wolff（1679–1754）

Wolff 將本體論確立為一門獨立的學院學科，定義為 *philosophia prima sive ontologia*（「第一哲學或本體論」），並將其置於形上學的基礎位置，為特殊形上學提供原理（矛盾律、充足理由律）與基本概念（實體、屬性、樣態等）[^sep-wolff][^jstor-history]。

### 5.5 康德（1724–1804）——對本體論的批判

康德對傳統本體論提出毀滅性批判。在《純粹理性批判》（A247/B304）中，他寫道，**「那自詡能提供關於一般之物的先天綜合知識的、驕傲的『本體論』之名……必須讓位給更為謙遜的『先驗分析論』之名。」** 康德主張我們無法認識「物自身」（noumena），只能認識現象（phenomena）；知性範疇（他的十二範疇）並非描述獨立於我們之外的實在界，而是經驗所以可能的條件。對康德而言，本體論不是對外在實在界的研究，而是構成我們經驗的純粹知性概念之系統[^sep-kant-meta][^wiki-onto]。

### 5.6 海德格（1889–1976）——基礎本體論

海德格《存有與時間》（1927）企圖**重新喚起存有問題**（Seinsfrage）——他認為西方哲學傳統遺忘了這個問題。他區分**存有者層次**（ontical，關注存有者／entities）與**本體層次**（ontological，關注存有本身），此即**本體論差異**（ontological difference）。傳統本體論在追問「何物存在」時，其實仍停留在存有者層次；海德格的**基礎本體論**則追問「某物『存在』是什麼意思」。他透過對**此在**（Dasein，即「存有對其自身成為問題」的人）的分析切入，指出此在的存在模式是「存在」（Existenz），其特徵為「在世存有」、時間性與「向死而存」。海德格寫道：「基本上，一切本體論……若未首先充分釐清存有的意義，就仍舊是盲目的，並偏離了它最本己的目標。」[^wiki-fund-onto][^sep-heidegger]

### 5.7 蒯因（1908–2000）——本體論承諾

蒯因以**本體論承諾**（ontological commitment）準則革新了本體論方法論：一個理論承諾了那些「必須被假定為存在、其語句才為真」的存有者。其名言為：**「存在就是成為一個約束變元的值。」**（To be is to be the value of a bound variable.）在〈On What There Is〉（1948）中，蒯因主張我們藉由分析最佳科學理論的邏輯形式（翻譯為一階邏輯）來確定何物存在，也就是檢視存在量詞必須涵蓋什麼。這種自然主義取徑使本體論與科學連續：本體論不是先天的學科，而是對我們最佳理論之本體論承諾的經驗探究[^wiki-onto][^sep-quine]。

---

## 6. 本體論與知識論的區別

- **本體論**追問「什麼存在？」（what is there?）、「實在界的本性為何？」
- **知識論**（epistemology）追問「我們如何知道？」（how do we know?）、「什麼算是有證成的信念？」

兩者互補：一方的本體論承諾必然形塑其知識論架構，反之亦然；但二者仍是不同的分支——本體論關乎**存有**，知識論關乎**認識**。史丹佛哲學百科全書將兩者視為各自獨立的基礎領域[^sep-epistemology]。

```mermaid
flowchart TB
    P[哲學] --> M[形上學]
    P --> E[知識論]
    M --> O[本體論<br/>何物存在]
    M --> T[特殊形上學<br/>宇宙論／心理學／自然神學]
    O --> O1[存有]
    O --> O2[範疇]
    O --> O3[共相與個別]
    O --> O4[模態]
    O --> O5[部分整體]
    E --> E1[知識的本性]
    E --> E2[證成]
    E --> E3[懷疑論]
```

---

## 7. 資訊科學中的本體論

這是常被誤解、卻極其重要的區分。

| 面向 | 哲學本體論 | 資訊／電腦科學的本體論 |
|---|---|---|
| **性質** | 一門**學科**——研究存有 | 一件**人工製品**——概念化的形式規格 |
| **對象** | 實在界整體；就存有而論的存有 | 某一特定領域 |
| **方法** | 概念分析、現象學、先驗論證、自然主義分析 | 本體論工程：以形式語言定義類別、性質、關係、公理 |
| **目標** | 理解實在界的基本結構 | 支援結構化資料儲存、自動推論、互通性、知識共享 |
| **真理判準** | 追求關於何物存在的客觀真理 | 實用取向：以「對特定應用的有用程度」評判 |
| **例子** | 亞里斯多德範疇、海德格基礎本體論 | Gene Ontology、Protein Ontology、FOAF、SUMO |

### 7.1 Gruber 的經典定義

本體論一詞於 1990 年代被引進電腦科學。**Tom Gruber**（1993）提出最廣為引用的定義：

> **「本體論是對一個概念化的明確規格。」**（An ontology is an explicit specification of a conceptualization.）

其中「概念化」（conceptualization）指「在某個關注領域中，被假定存在的物件、概念與其他實體，以及它們之間所持有的關係」；「明確規格」意謂這些概念、關係與限制被正式而無歧義地定義，通常以機器可讀的語言表達[^gruber-1993][^gruber-encyclopedia][^wiki-onto-is]。

Gruber 於 2008／2009 年的百科條目中修訂並澄清：

> 「在電腦與資訊科學的脈絡中，本體論定義了一組表徵原語（representational primitives），用以模擬某個知識或論述領域。這些表徵原語通常是類別（或集合）、屬性（或性質）與關係（或類別成員間的關聯）。」[^gruber-encyclopedia]

他也明確指出，此用法與哲學用法不同：**「在電腦與資訊科學中，本體論是一個技術術語，指稱一件為特定目的而『設計』的人工製品，其目的是讓人能模擬關於某個領域（真實的或想像的）的知識。」**[^gruber-encyclopedia]

Feilmayr 與 Wöß（2016）進一步修訂為：「本體論是對一個共享概念化的形式、明確規格，其特徵在於因應複雜度提升所需的高語意表達力。」[^wiki-onto-is]

### 7.2 本體論、分類法、索引典與知識圖譜

這些術語構成一個「語意表達力遞增」的光譜：

| 概念 | 涵義 | 最適合 | 結構 |
|---|---|---|---|
| **控制詞彙**（Controlled Vocabulary） | 經核可的術語清單 | 命名一致性 | 扁平清單 |
| **分類法**（Taxonomy） | 階層式分類 | 組織與導覽 | 樹狀（親子） |
| **索引典**（Thesaurus） | 同義詞與相關詞 | 檢索擴展 | 等價／聯想關係網絡 |
| **本體論**（Ontology） | 概念、關係與規則 | 語意意義與推論 | 具型別關係與限制的網絡 |
| **知識圖譜**（Knowledge Graph） | 依綱要填載的實際實例資料 | AI、分析、語意搜尋 | 真實實體與關係之圖 |

關鍵差別：

- **分類法**回答「這東西歸屬於何處？」，使用廣義／狹義的親子階層，但無法表達限制或等價關係。
- **索引典**加入同義與聯想關係（如「參見」），支援檢索擴展，但不進行形式推論。
- **本體論**定義事物**是什麼**、如何**關聯**，以及什麼**必然成立**（限制），因而能進行自動推論。
- **知識圖譜**是已填載的實例層——本體論填入實際資料後的結果（例如：「本體論說『產品有製造商』；知識圖譜說『這雙跑鞋 SKU 4471 的製造商是 Brooks』」）[^topquadrant][^neo4j][^ovaledge]。

```mermaid
flowchart LR
    A[控制詞彙<br/>扁平清單] --> B[分類法<br/>樹狀階層]
    B --> C[索引典<br/>同義與聯想]
    C --> D[本體論<br/>關係與公理]
    D --> E[知識圖譜<br/>實例與資料]
```

---

## 8. 本體論的構成要素

多數本體論共享下列結構性要素[^wiki-onto-is][^wiki-onto-components][^wiki-onto-eng]：

- **類別（Classes／Concepts）**：抽象的分類、集合或物件型別，例如 `Person`、`Organization`、`Product`。
- **實例（Instances／Individuals）**：隸屬於某類別的具體對象，例如 `John_Smith` 是 `Person` 的一個實例。
- **性質（Properties／Attributes）**：類別或實例可擁有的特徵或參數，例如 `hasName`、`hasAge`。
- **關係（Relations）**：類別與個體之間相互連結的方式，例如 `worksFor`、`locatedIn`、`partOf`；關係通常有型別與定義域／值域限制。
- **公理（Axioms）**：形式邏輯陳述（常以描述邏輯描述），用來約束本體論的詮釋。公理有三類：
  - **詞彙公理（TBox）**：定義類別及其關係，例如 `Man ≡ Person ⊓ Male`。
  - **斷言公理（ABox）**：關於個體的事實，例如 `John: Man`。
  - **關係公理（RBox）**：關於關係的性質，例如 `partOf` 具遞移性。

這些要素共同使自動推論成為可能——推理機（reasoner）可從明確陳述的公理與事實推導出隱含知識。

---

## 9. 本體論語言與標準

語意網（Semantic Web）堆疊定義了一組分層的 W3C 標準[^wiki-owl][^wiki-shacl][^w3c-owl2-primer][^w3c-skos][^w3c-sparql][^wiki-common-logic]：

### 9.1 RDF（Resource Description Framework）

語意網的基礎資料模型，將知識表示為**三元組**（subject, predicate, object），例如 `<John> <worksFor> <Acme>`；所有實體皆以 URI 標識。序列化格式包括 RDF/XML、Turtle、JSON-LD 與 N-Triples。

### 9.2 RDFS（RDF Schema）

RDF 的輕量綱要語言，提供 `rdfs:Class`、`rdfs:subClassOf`、`rdfs:domain`、`rdfs:range`、`rdfs:label`、`rdfs:comment` 等，能進行基本分類推論，但表達力有限。

### 9.3 OWL（Web Ontology Language）

以描述邏輯為基礎、表達力遠高於 RDFS 的本體論語言，提供類別運算式（聯集、交集、補集）、性質限制（存在、全稱、基數）、性質特徵（遞移、對稱、函數、反函數）與個體等價／不等價等構造。**OWL 2 Profiles** 是為不同計算性質而裁切的子集：

| Profile | 表達力 | 推論複雜度 | 用途 |
|---|---|---|---|
| **OWL 2 EL** | EL++ 描述邏輯 | 多項式時間 | 大型生醫本體論（如 SNOMED CT、Gene Ontology） |
| **OWL 2 QL** | DL-Lite | 對數空間（可轉 SQL 查詢） | 搭配大量實例資料；對資料庫進行查詢回答 |
| **OWL 2 RL** | OWL 2 RL 規則集 | 多項式時間（規則式） | 需可擴展推論但不想用完整 DL 推理機的應用 |
| **OWL 2 DL** | 完整 OWL 2（SROIQ(D)） | NExpTime-complete | 追求最大表達力、推論效能次要時 |

### 9.4 SKOS（Simple Knowledge Organization System）

用於在 RDF 中表示**分類法、索引典與控制詞彙**的 W3C 標準，提供 `skos:broader`、`skos:narrower`、`skos:related`、`skos:prefLabel`、`skos:altLabel` 等。表達力低於 OWL，不含形式公理。

### 9.5 SHACL（Shapes Constraint Language）

用於以「形狀」（shapes）驗證 RDF 圖的 W3C 標準。它與 OWL 推論分工不同：OWL 描述世界**必須如何**，SHACL 描述資料**必須如何**。包含 `sh:datatype`、`sh:minCount`、`sh:pattern` 等限制型別，並可透過 SPARQL 與 JavaScript 擴充。

### 9.6 SPARQL

查詢 RDF 的 W3C 標準查詢語言，支援圖形樣式比對、聚合、聯邦查詢與更新操作，是查詢 RDF 資料集與三元組儲存庫的標準端點語言。

### 9.7 Common Logic（CL，ISO 24707）

一套以一階邏輯為基礎之本體論語言家族的 ISO 標準，提供跨形式系統交換本體論的統一框架，包含 CLIF（Common Logic Interchange Format）與 CGIF（Conceptual Graph Interchange Format）。

---

## 10. 上層／基礎本體論

**上層本體論**（upper ontology／foundation ontology）是對「跨領域普遍適用的關係與物件」的模型，提供一組最高層範疇（如物件、過程、性質、性質素）以確保跨領域本體論之間的互通性[^wiki-onto-is][^bfo-wiki]。

- **BFO（Basic Formal Ontology）**：由 Barry Smith 等人發展，體積小、形式嚴謹，主要為科學與生醫領域設計。BFO 區分**持續體**（continuants，隨時間持續存在者）與**發生體**（occurrents，隨時間展開者）。它是 OBO Foundry 的頂層本體論，並獲 ISO/IEC 21838-2 標準化，已被超過 650 個本體論專案採用[^bfo-wiki][^xochitl-note]。
- **DOLCE（Descriptive Ontology for Linguistic and Cognitive Engineering）**：由 Nicola Guarino 的 LOA-CNR 團隊發展，取向偏語言與認知。頂層區分**內存體**（endurants，在其存在的任一時刻都完整在場）與**歷程體**（perdurants，以時間部分展開）。強調「描述充分性」而非「修正式形上學」[^wiki-onto-is][^dolce]。
- **SUMO（Suggested Upper Merged Ontology）**：由 Adam Pease 等人發展、屬公有領域的大型上層本體論，以 SUO-KIF 一階邏輯定義約兩萬個詞彙與約七萬條公理，並涵蓋軍事、金融、地理等領域本體論[^wiki-sumo]。
- **Cyc**：由 Douglas Lenat 於 1984 年啟動、歷史最悠久的常識知識庫專案，包含數百萬條手工撰寫的斷言（微理論），以 CycL（帶高階擴充的一階述詞邏輯）表述；OpenCyc 子集歷史上曾公開，完整 Cyc 仍為專有[^wiki-onto-is][^cyc-wiki]。
- **CIDOC CRM（Conceptual Reference Model）**：文化資產領域的 ISO 標準（ISO 21127）本體論，定義描述博物館藏品、事件、地點、行動者及其時間關係的概念與關係，在數位人文與博物館資訊學中居主導地位[^cidoc]。
- **OBO Foundry**：由 Suzanna Lewis、Barry Smith、Michael Ashburner 等人於約 2007 年創立，協調生命科學可互通參考本體論之發展，並以**原則**約束成員：開放授權（CC BY 3.0 或 CC0）、OWL/OWL 2 或 OBO 格式、術語正交無重疊、版本化、明確範圍、每條術語需有可讀的亞里斯多德式定義、共用 Relation Ontology（RO）等。核心成員包括 Gene Ontology（GO）、Foundational Model of Anatomy（FMA）、Disease Ontology（DO）、ChEBI、Protein Ontology（PRO）、Sequence Ontology（SO）、Cell Ontology（CL）、Plant Ontology（PO）、Uberon 等；工具包括命令列管理工具 ROBOT 與 GUI 編輯器 OBO-Edit[^obo-foundry]。
- **Schema.org**：2011 年由 Google、Bing、Yahoo!、Yandex 共同發起的開放共享詞彙表，讓網站以 Microdata、RDFa 或 JSON-LD 在 HTML 中嵌入結構化資料，以產生豐富搜尋結果（知識面板、商品、食譜、活動等）。型別包含 `Person`、`Organization`、`Product`、`Event`、`Movie`、`Recipe` 等，與 W3C 語意網堆疊對齊，以 CC-BY-SA 授權[^schema-org]。

---

## 11. 本體論工程方法論

- **Ontology Development 101**：Noy 與 McGuinness（2001，Stanford）提出的務實教學式方法，步驟為：（1）確定領域與範圍；（2）考慮重用既有本體論；（3）列舉重要術語；（4）定義類別與類別階層；（5）定義類別的性質（slots）；（6）定義性質的面相（值型別、基數等）；（7）建立實例。此法與 **Protégé** 編輯器緊密綁定，是最廣為傳授的入門方法[^noy-mcguinness][^wiki-onto-eng]。
- **METHONTOLOGY**：由 Asunción Gómez-Pérez、Mariano Fernández-López 與 Oscar Corcho（馬德里理工大學）發展，受軟體工程生命週期啟發，定義**開發階段**（規格、概念化、形式化、實作、維護）、**管理活動**（排程、控制、品質保證）與**支援活動**（知識獲取、文件、組態管理、評估），並提供可中介的表徵模板，適合大型專案[^gomez-perez][^wiki-onto-eng]。
- **NeOn Methodology**：發展於歐盟資助的 NeOn 專案（2006–2008），是**情境式**（scenario-based）取徑，承認本體論開發並非一體適用。它定義九種建構情境，從「從零開發」到「重用、再工程、合併既有本體論與非本體論資源」；創新點包括協作式本體論工程、動態演化與版本控制、非本體論資源（索引典、資料庫、UML 模型）之重用，以及本體論模組化與在地化[^neon][^wiki-onto-eng]。

```mermaid
flowchart LR
    S1[規格 Specification] --> S2[概念化 Conceptualization]
    S2 --> S3[形式化 Formalization]
    S3 --> S4[實作 Implementation]
    S4 --> S5[維護 Maintenance]
    S5 -.演化／版本.-> S1
```

---

## 12. 工具與推理機

- **Protégé**：由史丹佛大學生物醫學資訊研究中心（BMIR）開發的免費開源本體論編輯器，起源可追溯至 1980 年代 Mark Musen 的博士研究，是全世界最廣用的本體論編輯器，註冊使用者逾三十萬；支援 OWL 2、外掛架構與演繹分類器（推理機），曾用於開發美國國家癌症研究院詞庫（NCI Thesaurus）與 WHO 的 ICD-11。以 Java 撰寫（BSD 二條款授權）[^protege-about][^protege-wiki]。
- **WebProtégé**：Protégé 的網頁版，支援協作式本體論編輯，同樣由史丹佛開發[^xochitl-note]。
- **OWL API**（曼徹斯特大學）：用於建立、操作與序列化 OWL 2 本體論的 Java API，是 OWL 的事實標準程式介面，也是眾多工具（含 Protégé）的底層[^xochitl-note]。
- **推理機（Reasoners）**：從明確事實與公理推導邏輯後果[^wiki-reasoner]：
  - **HermiT**：以超表列（hypertableau）演算法實作的 OWL 2 DL 推理機（牛津大學）。
  - **Pellet**：OWL 2 DL 推理機（Clark & Parsia／Stardog），亦支援 SROIQ(D)。
  - **ELK**：高度可擴展的 OWL 2 EL 推理機（烏姆大學），專為輕量 profile 最佳化，廣泛用於生醫領域。
  - **FaCT++**：描述邏輯推理機（曼徹斯特大學）。
  - **Apache Jena**：內含規則式推理機。

---

## 13. 本體論評估

- **OntoClean**（Guarino & Welty, 2000–2002）：第一個形式化的本體論分析方法，辨識類別的**後設性質**（metaproperties）[^ontoclean-wiki]：
  - **同一性（+I/−I）**：該類別是否為其成員提供同一性判準（sortal 對非 sortal）。
  - **整體性（+U/−U/~U）**：其成員是否為在某統一關係下的整體。
  - **嚴格性（+R/−R/~R）**：該性質對所有成員是否本質（嚴格 rigid），抑或必然可變（反嚴格 anti-rigid）。
  - **依賴性（+D/−D）**：每個成員是否必然預設另一實體之存在。
  
  OntoClean 被視為把哲學嚴謹性帶入本體論工程的第一個取徑。Searle 之「制度性事實」（institutional facts）與社會實體（如貨幣、契約、國家）如何在該框架下處理，則是其後續爭論焦點之一。
- **OOPS!（OntOlogy Pitfall Scanner!）**（Poveda-Villalón、Suárez-Figueroa 與 Gómez-Pérez, 2014）：網頁式工具，偵測本體論中常見的缺失，例如缺少註解、命名慣例不一致、分類關係錯誤、建模反模式等；它從一致性、完整性、簡潔性與清晰性等面向評估品質，可於線上使用[^oops]。

---

## 14. 本體論學習與對齊

- **本體論學習**（ontology learning，亦稱本體論抽取、生成、獲取）：從自然語言文本自動或半自動建立本體論。典型步驟為：（1）領域術語抽取（以 TF/IDF 或 C-value/NC-value）；（2）概念發現（把同義術語群組為意義單元）；（3）概念階層推導（以非監督式階層分群或 Hearst 樣式「X 是一種 Y」取得 is-a 關係）；（4）非分類學關係學習（抽取動詞等指標，得到 works-for、located-in 等）；（5）規則／公理發現（由定義之語法分析產生）；（6）本體論填充。重要文獻包括 OntoLearn（Navigli & Velardi, 2004）、Text2Onto（Cimiano & Völker）與 Wong、Liu、Bennamoun（2012）的綜述[^onto-learning-wiki]。
- **本體論對齊／匹配**（ontology alignment／matching）：判定不同本體論之概念間對應關係的過程，對資料整合與語意網至關重要。Euzenat 與 Shvaiko（2013）區分**匹配**（matchings，相似度 s ∈ [0,1]）與**映射**（mappings，表達等價或包含的邏輯公理）。常見工具包括 COMA++、DSSim、AgreementMaker 與邏輯式的 LogMap；年度評測活動為 Ontology Alignment Evaluation Initiative（OAEI）[^onto-alignment-wiki][^euzenat]。

---

## 15. 知識圖譜與語意網的採用狀況

**知識圖譜**是以圖結構資料模型表達的知識庫（實體為節點、關係為邊）。Google 於 2012 年以其 Knowledge Graph（建基於 DBpedia、Freebase、Wikidata）推廣此詞，主要企業採用者包括 Google、Microsoft（Bing/Satori）、Facebook、LinkedIn、Amazon、Uber、Airbnb、eBay 等。知識圖譜常以本體論作為綱要層，使其能進行超越明示事實的邏輯推論；近期發展包括實體對齊與知識圖譜嵌入[^kg-wiki]。

**語意網**堆疊（W3C 標準）在本體層包含 RDF、RDFS、OWL、SPARQL、SHACL、SKOS。其採用顯著處包括：生醫（OBO Foundry、Gene Ontology）、企業資料整合、出版（Schema.org 用於數十億網頁）與政府（歐盟資料入口、美國國防部與情報體系採用 BFO）[^semantic-web-wiki][^owl-wiki]。

---

## 16. 批判與張力

### 16.1 Gruber 與實在論者之爭

Gruber 的定義把本體論視為**工程人工製品**——為某目的而設計的規格，明確不主張關於終極實在的斷言。這種務實、反實在論立場與 **Barry Smith**、**Werner Ceusters** 及 **GIEC（Good, Intentional, Exact, Certain）** 學派所倡的**本體論實在論**形成對比：Smith 等人主張本體論應表徵世界中的**真實實體**（而非概念化），且應有以科學實在論為基礎的真值製造者（truth-makers）。Smith 與 Ceusters（2010）在〈Ontological Realism as a Methodology for Coordinated Evolution of Scientific Ontologies〉（*Applied Ontology*, 5(3-4): 139–188）中闡明此立場[^smith-ceusters][^xochitl-note]。

爭議焦點在於：

- **概念論 vs. 實在論**：本體論究竟建模的是**概念化**（心靈建構），抑或**實在界本身**？
- **「過度寬泛」之批評**：Smith 與 Welty（2001）批評 Gruber「對概念化的明確規格」一說過於寬泛，以至於從簡單詞彙表到完整邏輯理論都可算作本體論。Gruber 在自己的百科條目中也坦承這一批評：「對這個定義的一個反對意見是它過於寬泛，容許從簡單詞彙表到以一階述詞邏輯表述的邏輯理論等各種規格。」他回應：「採取更務實的觀點，可以說本體論是一種工程工具與產物，因而由其用途來界定。」[^gruber-encyclopedia]

### 16.2 「Gruber 做的不是本體論」之批評

主要來自 Guarino／Smith 陣營，論點是：

1. Gruber 的「概念化之規格」實際上只是**資料建模或知識工程**，而非哲學意義上的本體論。
2. 把本體論化約為「某個領域（真實的或想像的）」的工程人工製品，等於抽空了該詞的傳統哲學內容——關於「何物存在」的研究[^gruber-encyclopedia]。
3. 所謂「本體論」用**控制詞彙、語意資料模型或概念綱要**來稱呼更恰當。

Guarino 本人的著名軼事具體呈現了這種張力：在早期的知識獲取工作坊中，他常指著自己說「**我不是一個類別！**」（"I am *not* a class!"），以此強調共相與個別之間的重要區分——即把哲學區分引入計算本體論之必要，而這正是 Gruber 工程務實主義認為不必要之處[^guarino-wiki]。

### 16.3 OWL 究竟承諾實在論還是概念論？

答案取決於建模者與目的。**OWL 本身對此中立**：它提供形式語言（類別、性質、個體、公理），卻不強加任何關於這些類別指涉什麼的哲學承諾。因而出現兩種傳統：

| 傳統 | 哲學立場 | OWL 用法 |
|---|---|---|
| **OWL 作為概念模型／知識圖譜**（Gruber 傳統） | **概念論**：類別表徵建模者或社群心中的概念；本體論是「概念化之規格」，可建模「真實或想像」的領域 | 語意網、Schema.org、企業知識圖譜，概念是為資料整合與查詢服務的有用表徵 |
| **OWL 作為實在論本體論**（Guarino／Smith 傳統） | **實在論**：類別表徵**共相**（真實存在的型別），個體表徵**個別物**；本體論應追求真理 | 生醫本體論（如 Gene Ontology、OBO Foundry 中以 BFO 為基礎者），類別被詮釋為自然界的真實種類 |

**OBO Foundry** 明確採**實在論**立場，要求成員本體論建基於 BFO 並承諾表徵實在界，而非僅止於概念——這與企業／網頁本體論中常見的務實概念論取徑形成對照[^obo-foundry][^bfo-wiki]。

### 16.4 其他批評

- **Cory Doctorow 的「Metacrap」論**：人們可能刻意置入虛假中介資料，削弱語意網本體論的可靠性[^xochitl-note]。
- **可擴展性問題**：全自動本體論學習仍相當脆弱；手工本體論工程耗時昂貴[^xochitl-note]。
- **語意異質性**：即便有本體論，同一領域仍存在不同概念化，限制互通性[^xochitl-note]。
- **「語意網的 AI 寒冬」**：Berners-Lee 等人（2001）的宏願已部分實現，但遠未全面普及；知識圖譜是更務實的後繼者[^xochitl-note]。

---

## 17. 結論

「本體論」是一個一詞雙義的詞彙，理解其雙義是理解本報告全篇的關鍵：

- 在**哲學**上，本體論是一門追問「何物存在、存在是什麼意思」的學科，從亞里斯多德的範疇、阿奎那的本質／存在區分、Wolff 的學科化、康德的先驗批判、海德格的存有問題到蒯因的本體論承諾，構成一部方法論不斷自我反思的歷史。
- 在**資訊科學**上，本體論是為特定目的而設計的知識表徵人工製品，其定義（Gruber, 1993）、構成要素、語言標準（RDF／OWL／SKOS／SHACL）、上層本體論（BFO／DOLCE／SUMO／Cyc／CIDOC CRM）、工程方法論（Ontology 101／METHONTOLOGY／NeOn）與評估技術（OntoClean／OOPS!）已發展為成熟學科。

兩者之間的張力——本體論究竟是「關於實在界的真理」還是「為用途而設計的工具」——至今仍是本體論工程的核心哲學爭議，也決定了生醫實在論本體論與企業知識圖譜兩種取徑的分野。

---

## 參考文獻

[^wiki-onto]: Wikipedia. (n.d.). Ontology. In *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Ontology

[^britannica-onto]: Encyclopaedia Britannica. (n.d.). Ontology. In *Britannica*. Retrieved 2026-11-27, from https://www.britannica.com/topic/ontology-metaphysics

[^wiki-onto-is]: Wikipedia. (n.d.). Ontology (information science). In *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Ontology_(information_science)

[^sep-wolff]: Stanford Encyclopedia of Philosophy. (n.d.). Christian Wolff. In *Stanford Encyclopedia of Philosophy*. Retrieved 2026-11-27, from https://plato.stanford.edu/entries/wolff-christian/

[^jstor-history]: JSTOR. (n.d.). On the early history of 'ontology'. Retrieved 2026-11-27, from https://www.jstor.org/stable/2104491

[^encyclopedia-history]: Encyclopedia.com. (n.d.). Ontology, history of. Retrieved 2026-11-27, from https://www.encyclopedia.com/humanities/encyclopedias-almanacs-transcripts-and-maps/ontology-history

[^sep-categories]: Stanford Encyclopedia of Philosophy. (n.d.). Categories. In *Stanford Encyclopedia of Philosophy*. Retrieved 2026-11-27, from https://plato.stanford.edu/entries/categories/

[^sep-mereology]: Stanford Encyclopedia of Philosophy. (n.d.). Mereology. In *Stanford Encyclopedia of Philosophy*. Retrieved 2026-11-27, from https://plato.stanford.edu/entries/mereology/

[^sep-aristotle]: Stanford Encyclopedia of Philosophy. (n.d.). Aristotle's metaphysics. In *Stanford Encyclopedia of Philosophy*. Retrieved 2026-11-27, from https://plato.stanford.edu/entries/aristotle-metaphysics/

[^aquinas]: Aquinas Online. (n.d.). Ontology. Retrieved 2026-11-27, from https://aquinasonline.com/ontology/

[^sep-descartes-arg]: Stanford Encyclopedia of Philosophy. (n.d.). Descartes' ontological argument. In *Stanford Encyclopedia of Philosophy*. Retrieved 2026-11-27, from https://plato.stanford.edu/archives/sum2026/entries/descartes-ontological/

[^sep-kant-meta]: Stanford Encyclopedia of Philosophy. (n.d.). Kant's metaphysics. In *Stanford Encyclopedia of Philosophy*. Retrieved 2026-11-27, from https://plato.stanford.edu/entries/kant-metaphysics/

[^wiki-fund-onto]: Wikipedia. (n.d.). Fundamental ontology. In *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Fundamental_ontology

[^sep-heidegger]: Stanford Encyclopedia of Philosophy. (n.d.). Martin Heidegger. In *Stanford Encyclopedia of Philosophy*. Retrieved 2026-11-27, from https://plato.stanford.edu/entries/heidegger/

[^sep-quine]: Stanford Encyclopedia of Philosophy. (n.d.). Willard Van Orman Quine. In *Stanford Encyclopedia of Philosophy*. Retrieved 2026-11-27, from https://plato.stanford.edu/entries/quine/

[^sep-epistemology]: Stanford Encyclopedia of Philosophy. (n.d.). Epistemology. In *Stanford Encyclopedia of Philosophy*. Retrieved 2026-11-27, from https://plato.stanford.edu/entries/epistemology/

[^gruber-1993]: Gruber, T. R. (1993). A translation approach to portable ontology specifications. *Knowledge Acquisition, 5*(2), 199-220. Retrieved 2026-11-27, from https://tomgruber.org/writing/ontolingua-kaj-1993

[^gruber-encyclopedia]: Gruber, T. R. (2009). Ontology. In L. Liu & M. T. Özsu (Eds.), *Encyclopedia of database systems*. Springer. Retrieved 2026-11-27, from https://tomgruber.org/writing/ontology-in-encyclopedia.htm

[^topquadrant]: TopQuadrant. (n.d.). Ontology vs. taxonomy vs. knowledge graph. Retrieved 2026-11-27, from https://www.topquadrant.com/blog/ontology-vs-taxonomy-vs-knowledge-graph

[^neo4j]: Neo4j. (n.d.). Taxonomy vs. ontology vs. knowledge graph: What's the difference? Retrieved 2026-11-27, from https://neo4j.com/blog/knowledge-graph/taxonomy-vs-ontology-vs-knowledge-graph/

[^ovaledge]: OvalEdge. (n.d.). Ontology vs taxonomy: Key differences. Retrieved 2026-11-27, from https://www.ovaledge.com/blog/ontology-vs-taxonomy

[^wiki-onto-components]: Wikipedia. (n.d.). Ontology components. In *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Ontology_components

[^wiki-onto-eng]: Wikipedia. (n.d.). Ontology engineering. In *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Ontology_engineering

[^wiki-owl]: Wikipedia. (n.d.). Web Ontology Language. In *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Web_Ontology_Language

[^wiki-shacl]: Wikipedia. (n.d.). SHACL. In *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/SHACL

[^w3c-owl2-primer]: W3C. (2012). *OWL 2 Web Ontology Language primer* (2nd ed.). Retrieved 2026-11-27, from https://www.w3.org/TR/owl2-primer/

[^w3c-skos]: W3C. (2009). *SKOS Simple Knowledge Organization System reference*. Retrieved 2026-11-27, from https://www.w3.org/2004/02/skos/

[^w3c-sparql]: W3C. (2013). *SPARQL 1.1 overview*. Retrieved 2026-11-27, from https://www.w3.org/TR/sparql11-overview/

[^wiki-common-logic]: Wikipedia. (n.d.). Common Logic. In *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Common_Logic

[^bfo-wiki]: Wikipedia. (n.d.). Basic Formal Ontology. In *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Basic_Formal_Ontology

[^dolce]: Laboratory for Applied Ontology. (n.d.). DOLCE. Retrieved 2026-11-27, from http://www.loa-cnr.it/DOLCE.html

[^wiki-sumo]: Wikipedia. (n.d.). Suggested Upper Merged Ontology. In *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Suggested_Upper_Merged_Ontology

[^cyc-wiki]: Wikipedia. (n.d.). Cyc. In *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Cyc

[^cidoc]: CIDOC. (n.d.). CIDOC Conceptual Reference Model. Retrieved 2026-11-27, from https://www.cidoc-crm.org/

[^obo-foundry]: OBO Foundry. (n.d.). The Open Biological and Biomedical Ontologies Foundry. Retrieved 2026-11-27, from http://obofoundry.org/

[^schema-org]: Schema.org. (n.d.). Schema.org. Retrieved 2026-11-27, from https://schema.org/

[^noy-mcguinness]: Noy, N. F., & McGuinness, D. L. (2001). *Ontology development 101: A guide to creating your first ontology*. Stanford Knowledge Systems Laboratory. Retrieved 2026-11-27, from https://protegewiki.stanford.edu/wiki/Ontology101

[^gomez-perez]: Gómez-Pérez, A., Fernández-López, M., & Corcho, O. (2004). *Ontological engineering: With examples from the areas of knowledge management, e-commerce and the Semantic Web*. Springer.

[^neon]: NeOn Project. (n.d.). NeOn methodology. Retrieved 2026-11-27, from http://www.neon-project.org/

[^protege-about]: Stanford University. (n.d.). Protégé: About. Retrieved 2026-11-27, from https://protege.stanford.edu/about

[^protege-wiki]: Wikipedia. (n.d.). Protégé (software). In *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Prot%C3%A9g%C3%A9_(software)

[^wiki-reasoner]: Wikipedia. (n.d.). Semantic reasoner. In *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Semantic_reasoner

[^ontoclean-wiki]: Wikipedia. (n.d.). OntoClean. In *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/OntoClean

[^oops]: Poveda-Villalón, M., Suárez-Figueroa, M. C., & Gómez-Pérez, A. (2014). OOPS! (OntOlogy Pitfall Scanner!): An on-line tool for ontology evaluation. Retrieved 2026-11-27, from https://oops.linkeddata.es/

[^onto-learning-wiki]: Wikipedia. (n.d.). Ontology learning. In *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Ontology_learning

[^onto-alignment-wiki]: Wikipedia. (n.d.). Ontology alignment. In *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Ontology_alignment

[^euzenat]: Euzenat, J., & Shvaiko, P. (2013). *Ontology matching* (2nd ed.). Springer. Retrieved 2026-11-27, from http://book.ontologymatching.org

[^kg-wiki]: Wikipedia. (n.d.). Knowledge graph. In *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Knowledge_graph

[^semantic-web-wiki]: Wikipedia. (n.d.). Semantic Web. In *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Semantic_Web

[^owl-wiki]: Wikipedia. (n.d.). Web Ontology Language. In *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Web_Ontology_Language

[^smith-ceusters]: Smith, B., & Ceusters, W. (2010). Ontological realism as a methodology for coordinated evolution of scientific ontologies. *Applied Ontology, 5*(3-4), 139-188. Retrieved 2026-11-27, from https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3104413

[^guarino-wiki]: Wikipedia. (n.d.). Nicola Guarino. In *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Nicola_Guarino

[^xochitl-note]: 以下以次級來源補充之編纂說明：本報告中關於 Protégé 使用者規模、知識圖譜企業採用清單、Metacrap 批評、以及 OBO Foundry／語意網採用狀況之部分細節，係彙整自 Wikipedia 相關條目與原始文獻之綜合敘述。Wikipedia. (n.d.). Applied ontology; Semantic Web; Knowledge graph. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Applied_ontology
