# 軟體形式化證明與 OWL 本體論推論之關聯、相似與相異

## 摘要

軟體形式化證明（formal verification）與 OWL（Web Ontology Language）本體論推論，表面上分別處理「程式正確性」與「知識結構」，但兩者共享一階邏輯（First-Order Logic, FOL）的理論根源。OWL 2 DL 落在描述邏輯（Description Logic, DL）家族，而 DL 是一階邏輯中刻意限制表達力以求取可判定性（decidability）的片段[^dlwiki]。本文說明兩者的共同基礎、相似之處（語意、健全性、單調性、推論引擎），以及核心差異（開世界假設與閉世界假設、可判定性與完備性、靜態知識與動態行為、表達力取捨），並整理兩者實際交會的研究路線，例如將 OWL 轉譯為 Event-B、以模型檢核驗證 OWL-S 流程模型、用 PVS 形式化驗證 DL tableau 演算法、以及 SysML/OCL 模型的 OWL 一致性檢查。

## 一、名詞界定與共同理論基礎

### 1.1 軟體形式化證明

形式化證明（或形式化驗證）是指以數學方法證明或否證系統相對於某個形式規格（formal specification）的正確性[^fv]. 常見技術包括模型檢核（model checking）、定理證明（theorem proving，含 proof assistant 與 SMT 求解器）、抽象詮釋（abstract interpretation）與靜態分析[^fv][^mc]. 其共同特徵是：系統被建模為形式物件（有限狀態機、標示轉換系統、Hoare 邏輯中的程式語意等），規格被寫成邏輯公式，然後檢查「模型是否滿足規格」或「證明義務（proof obligations）是否成立」[^fv].

### 1.2 OWL 與描述邏輯

OWL 是 W3C 制定的本體論語言，其核心子語言 OWL 2 DL 的語意建立於描述邏輯 SROIQ(D) 之上[^grau2008][^dlwiki]，並以模型論語意（model-theoretic semantics）定義「詮釋（interpretation）」、「滿足（satisfaction）」、「蘊含（entailment）」與「一致性（consistency）」[^owl2overview][^owl2direct][^dlwiki]. OWL 中的 class、property、individual 分別對應一階邏輯中的一元述詞（unary predicate）、二元述詞（binary predicate）、常數（constant）[^dlwiki]. 描述邏輯本身是被設計成「可判定的一階邏輯片段」，通常落在二變量邏輯（two-variable logic）或守衛邏輯（guarded logic）之內[^dlwiki][^baader2007].

### 1.3 兩者共享的邏輯骨架

```mermaid
graph TD
    FOL["一階邏輯 (FOL)"]
    DL["描述邏輯 (DL) / OWL 2 DL<br/>SROIQ(D)"]
    EL["OWL 2 EL (EL++)"]
    QL["OWL 2 QL (DL-Lite)"]
    RL["OWL 2 RL (RL/DLP)"]
    HOL["高階邏輯 / 程式語意<br/>Coq, Isabelle/HOL"]
    TL["時序邏輯 (LTL/CTL)<br/>模型檢核"]
    SAT["命題邏輯 / SAT / SMT"]

    FOL --> DL
    FOL --> HOL
    FOL --> TL
    FOL --> SAT
    DL --> EL
    DL --> QL
    DL --> RL

    style DL fill:#d9edf7
    style HOL fill:#fce8e6
    style TL fill:#fce8e6
```

*圖一：形式化證明技術與 OWL 推論皆為一階邏輯的不同子集或延伸；箭頭表示「理論基礎或片段關係」。*

## 二、相似之處

### 2.1 皆具備模型論語意與健全／完備的概念

在形式化驗證中，健全性（soundness）指「凡可證者皆為真」（若 ⊢ φ 則 ⊨ φ），完備性（completeness）指「凡為真者皆可證」（若 ⊨ φ 則 ⊢ φ）[^soundness]. 在描述邏輯與 OWL 中，推論器（reasoner）的目標同樣是語意蘊含：給定本體論 O 與公理 α，判斷 O ⊨ α，或是判斷 O 是否可滿足（存在一個模型）[^owl2direct][^dlwiki]. 兩者都把「邏輯語意」而非「程式執行」當作正確性的最終判準。

### 2.2 皆為單調邏輯（monotonic）

形式化驗證中的古典邏輯推論與 OWL/DL 推論都具有單調性：若從前提集合 Γ 可推出 C，則對任何擴充 Γ ∪ {A} 仍可推出 C[^monotonic]. 在 OWL 中，加入新的公理不會使既有有效結論失效（雖然可能造成不一致）；這也是本體論可以逐步擴充、累積知識的基礎。

### 2.3 推理技術互通

兩者都使用表格法（tableaux）、SAT/SMT 求解、Datalog 改寫等自動推理技術。DL 推論器如 FaCT++、Pellet、HermiT 以 analytic tableaux（或其變體 hypertableau）實作[^dlwiki][^factplus][^pellet]. 而形式化驗證中的有界模型檢核（bounded model checking）與 SMT 求解也大量使用 SAT/SMT 技術[^mc]. 甚至有研究直接以描述邏輯作為模型檢核的底層邏輯，顯示兩種推理技術可以互相借用[^mcdl]。

### 2.4 皆關心「規格」與「實作」的對應

形式化驗證檢查程式是否滿足規格；本體論推論檢查知識庫（TBox 術語公理與 ABox 斷言）是否一致、概念間是否具有 subsumption 關係、個體是否屬於某概念[^dlwiki]. 兩者都在「明確寫下的形式宣告」與「其邏輯後果」之間做推理，而非仰賴測試或統計。

## 三、相異之處

### 3.1 開世界假設 vs. 閉世界假設（最關鍵差異）

OWL/DL 採用開世界假設（Open-World Assumption, OWA）：未陳述的事實是「未知」，不是「假」；DL 也不採用唯一名稱假設（UNA）[^dlwiki][^cwa]. 相對地，大多數資料庫與工程驗證（特別是模型檢核與程式驗證）採取閉世界假設（Closed-World Assumption, CWA）：未陳述者視為假[^cwa][^reiter1978].

實務後果：若本體論定義「Person ⊑ ≥2 hasParent」，而某個體只被描述有一位父母，OWL 不會判為不一致，只會假設另一位父母尚未被陳述；在閉世界下則會直接判定規格被違反。這使得 OWL 不適合用來表達「系統不得有其他行為」這類 frame 條件，而程式驗證幾乎總是需要這種條件。

### 3.2 可判定性與完備性：設計取捨不同

描述邏輯的賣點是「刻意限制表達力以保證可判定性」：核心推理問題（一致性、subsumption、instance checking）對 OWL 2 DL 是可判定的，且存在健全、完備、必停的推論器[^dlwiki][^owl2overview]. OWL Full 則是不可判定的，因此沒有能對其做完備推理的軟體[^owlwiki].

相對地，一般軟體形式化驗證常使用完整一階邏輯或高階邏輯（例如 Coq 的歸納構造演算、Isabelle/HOL）以表達算術、歸納資料型別與動態行為，這些邏輯本質上不可判定；加上 Rice 定理指出「所有非平凡的程式語意性質皆不可判定」，因此對任意程式做全自動、健全且完備的驗證是不可能的[^rice]. 實務工具只能取捨：健全但不完備（抽象詮釋）、或要求人工提供證明（proof assistant）[^fv][^rice]. 換言之，OWL 是「為可判定性犧牲表達力」，形式化驗證則常「為表達力接受不可判定性與不完備性」。

| 面向 | 軟體形式化證明 | OWL / 描述邏輯推論 |
|---|---|---|
| 世界假設 | 通常為閉世界（CWA），模型即完整系統 | 開世界（OWA），無 UNA |
| 邏輯基礎 | FOL、HOL、時序邏輯、Hoare 邏輯 | SROIQ(D) 等可判定 FOL 片段 |
| 核心任務 | 證明程式滿足規格（∀ 執行） | 一致性、蘊含、subsumption、分類 |
| 可判定性 | 一般不可判定（Rice 定理） | OWL 2 DL 可判定；OWL Full 不可判定 |
| 完備性 | 表達力高者通常不完備；靠人工證明 | 可判定片段存在健全、完備、必停推論器 |
| 動態／時序 | 支援（狀態轉換、時序性質） | 不直接支援，僅描述靜態知識 |
| 算術與歸納 | 支援 | 僅有限具體資料域（concrete domains） |
| 典型工具 | Coq/Isabelle、SPIN、CBMC、Z3 | HermiT、Pellet、ELK、FaCT++ |

### 3.3 靜態知識 vs. 動態行為

OWL 是「描述性」語言：它陳述概念與關係的靜態結構，不能直接表達狀態隨時間改變、迴圈不變量（loop invariant）、活性（liveness）與安全性（safety）[^owlwikilim]. 軟體規格往往需要 Hoare 邏輯的前後條件、時序邏輯 LTL/CTL 的性質，或歸納定義的資料結構[^fv][^hoare]. 因此 OWL 無法單獨表達完整的功能正確性規格，也不擅長處理遞迴與算術。

### 3.4 表達力與複雜度的取捨光譜不同

OWL 2 定義了三個 profile 以換取可執行性：OWL 2 EL 基於 EL++，多項式時間（PTime）；OWL 2 QL 基於 DL-Lite，資料複雜度為 AC⁰，適合本體論資料存取（OBDA）；OWL 2 RL 支援規則化 Datalog 推理，多項式時間[^owl2profiles][^dlwiki]. 完整 OWL 2 DL 的推理複雜度則高達 N2EXPTIME 等級[^complexity]. 這種「剪裁片段以保證 tractability」的策略，與形式化驗證中選擇特定可判定邏輯（如 LTL 為 PSPACE-complete、命題 SAT 為 NP-complete）來確保工具可用性的思路一致[^mc].

### 3.5 不一致（inconsistency）的意義不同

在 OWL 中，「不一致」是指不存在任何模型能同時滿足所有公理，通常表示知識庫本身有矛盾[^owl2direct]. 在程式驗證中，「規格不滿足」是指存在反例執行；而「程式有 bug」與「規格自相矛盾」是兩件不同的事。OWL 的一致性檢查是靜態的、全域的；模型檢核則會產生反例路徑（counterexample trace），具有診斷與除錯導向的語意[^mc].

## 四、兩者的實際交會與互補

理論上的差異並不代表兩者互斥；文獻中有多條整合路線：

### 4.1 將 OWL 本體轉譯為形式模型（OWL → Event-B）

Ait-Sadoune 與 Aït-Ameur 提出自動化方法，將 OWL 本體論公理轉換為 Event-B 的 context 與謂詞，以便用定理證明與 refinement 驗證由本體衍生的規格[^ait2021]. 此路線的意義是：以 OWL 負責領域知識的結構化，再以 Event-B 負責嚴格的行為驗證。

### 4.2 以形式化方法驗證 OWL 推理器本身

Hidalgo-Doblado 等人在 PVS 中形式化驗證了一套針對描述邏輯 ALC 的 tableau 可滿足性演算法，並產出經驗證的可執行推論器[^hidalgo2014]. 這代表「把形式化證明套用到 OWL 推論引擎」的反向整合：不是用 OWL 驗證程式，而是驗證 OWL 推論程式是正確的。

### 4.3 以模型檢核驗證 OWL-S 流程模型

Ankolekar 等人將 OWL-S 的 process model 轉換為保留控制流與資料流的模型，並以 SPIN 模型檢核器驗證服務互動協定[^ankolekar2005]. 這是「本體論描述 + 時序模型檢核」的典型結合：本體提供語意與服務描述，模型檢核器負責檢查動態交互性質。

### 4.4 以 OWL 推理檢查軟體模型的一致性

Lu 等人將 SysML 狀態機與 OCL 限制映射到 OWL DL，並以 Pellet、HermiT 等 OWL 推論器進行自動化的一致性檢查，用於偵測軟體模型中的不一致[^lu2023]. 此處 OWL 扮演「形式化規格的結構檢查器」，而不是取代時序模型檢核。

### 4.5 SHACL 與推論結合的驗證

SHACL 常用於知識圖譜的形狀驗證；研究顯示若驗證時不考慮 RDF/OWL 的 entailment（蘊含），結果會是單向的，因此需要將 SHACL 驗證與推論語意結合，才能檢查知識圖譜中的隱含限制[^shacl2024].

```mermaid
graph LR
    OWL["OWL 本體論<br/>(領域知識、分類、一致性)"]
    EB["Event-B / 定理證明<br/>(規格驗證)"]
    MC["SPIN / 模型檢核<br/>(動態與時序性質)"]
    SYS["SysML / OCL 軟體模型"]
    VER["已驗證的 OWL 推論器<br/>(PVS 形式化)"]

    OWL -->|轉譯公理| EB
    OWL -->|OWL-S 流程轉換| MC
    SYS -->|映射為 OWL DL| OWL
    VER -->|確保推論器健全| OWL
```

*圖二：OWL 與形式化驗證的典型整合方向。*

## 五、綜合比較與結論

整體而言，兩者的關係可概括為「同源而分流」：

1. **同源**：皆建立於一階邏輯語意之上，重視健全性、蘊含、形式規格與自動推理；OWL 2 DL 本身即是可判定的一階邏輯片段[^dlwiki][^owl2direct].
2. **相似**：兩者都以模型論語意定義正確性、都具備單調性、都使用 tableau/SAT/SMT 等推理技術，且都可以進行「規格層級」的一致性與蘊含檢查[^monotonic][^dlwiki][^mcdl].
3. **相異**：OWL 採開世界假設、缺乏動態與算術表達力、但換得可判定性與健全完備的推論器；軟體形式化驗證通常採閉世界假設、需要表達時序行為與算術、但因此面對不可判定性與不完備性[^cwa][^rice][^dlwiki].
4. **互補**：OWL 適合表達領域知識、概念分類與結構性限制；形式化驗證適合證明動態行為與功能正確性。實務上可藉由 OWL→Event-B 轉譯、OWL-S 模型檢核、SysML/OCL→OWL 一致性檢查，或形式化驗證 OWL 推論器本身，將兩者結合[^ait2021][^ankolekar2005][^lu2023][^hidalgo2014].

因此，OWL 推論並非軟體形式化證明的替代品，而是其「知識層」的互補技術：OWL 提供可判定的語意分類與一致性檢查，形式化方法則補足 OWL 無法表達的動態、時序與算術推理。

## 參考文獻

[^dlwiki]: Wikipedia contributors. (2025). Description logic. Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/Description_logic

[^fv]: Wikipedia contributors. (2025). Formal verification. Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/Formal_verification

[^mc]: Wikipedia contributors. (2025). Model checking. Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/Model_checking

[^owl2overview]: W3C OWL Working Group. (2009). OWL 2 Web Ontology Language overview (W3C Recommendation). Retrieved 2026-12-18, from https://www.w3.org/TR/owl2-overview/

[^owl2direct]: W3C OWL Working Group. (2009). OWL 2 Web Ontology Language direct semantics (W3C Recommendation). Retrieved 2026-12-18, from https://www.w3.org/TR/owl2-direct-semantics/

[^owl2profiles]: W3C OWL Working Group. (2009). OWL 2 Web Ontology Language profiles (W3C Recommendation). Retrieved 2026-12-18, from https://www.w3.org/TR/owl2-profiles/

[^owlwiki]: Wikipedia contributors. (2025). Web Ontology Language. Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/Web_Ontology_Language

[^owlwikilim]: Wikipedia contributors. (2025). Web Ontology Language: Limitations. Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/Web_Ontology_Language

[^baader2007]: Baader, F., Horrocks, I., & Sattler, U. (2007). Chapter 3: Description Logics. In Handbook of Knowledge Representation. Elsevier.

[^grau2008]: Cuenca Grau, B., Horrocks, I., Motik, B., Parsia, B., Patel-Schneider, P., & Sattler, U. (2008). OWL 2: The next step for OWL. Journal of Web Semantics, 6(4), 309-322. Retrieved 2026-12-18, from http://www.cs.ox.ac.uk/boris.motik/pubs/ghmppss08next-steps.pdf

[^cwa]: Wikipedia contributors. (2025). Closed-world assumption. Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/Closed-world_assumption

[^reiter1978]: Reiter, R. (1978). On closed world data bases. In H. Gallaire & J. Minker (Eds.), Logic and Data Bases (pp. 119-140). Plenum Press.

[^monotonic]: Wikipedia contributors. (2025). Monotonicity of entailment. Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/Monotonicity_of_entailment

[^soundness]: Wikipedia contributors. (2025). Soundness. Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/Soundness

[^hoare]: Wikipedia contributors. (2025). Hoare logic. Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/Hoare_logic

[^rice]: Wikipedia contributors. (2025). Rice's theorem. Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/Rice%27s_theorem

[^factplus]: Tsarkov, D., & Horrocks, I. (2006). FaCT++ description logic reasoner: System description. In Automated Reasoning (LNCS 4130, pp. 292-297). Springer. Retrieved 2026-12-18, from http://www.cs.ox.ac.uk/ian.horrocks/Publications/download/2006/TsHo06a.pdf

[^pellet]: Sirin, E., Parsia, B., Cuenca Grau, B., Kalyanpur, A., & Katz, Y. (2007). Pellet: A practical OWL-DL reasoner. Web Semantics, 5(2), 51-53.

[^mcdl]: Model checking using description logic. (2010). Journal of Logic and Computation, 20(1), 111-139. Retrieved 2026-12-18, from https://academic.oup.com/logcom/article/20/1/111/951970

[^complexity]: Zolin, E. (n.d.). Description Logic Complexity Navigator. University of Manchester. Retrieved 2026-12-18, from http://www.cs.man.ac.uk/~ezolin/dl/

[^ait2021]: Ait-Sadoune, I., & Aït-Ameur, Y. (2021). Formalizing ontologies for AI models validation: From OWL to Event-B. In Proceedings of the 2021 IEEE 15th International Conference on Semantic Computing (ICSC). IEEE. Retrieved 2026-12-18, from https://ieeexplore.ieee.org/document/9364578

[^hidalgo2014]: Hidalgo-Doblado, M. J., Alonso-Jiménez, J. A., Borrego-Díaz, J., Martín-Mateos, F. J., & Ruiz-Reina, J. L. (2014). Formally verified tableau-based reasoners for a description logic. Journal of Automated Reasoning, 52, 331-360. Retrieved 2026-12-18, from https://link.springer.com/article/10.1007/s10817-013-9291-8

[^ankolekar2005]: Ankolekar, A., Paolucci, M., & Sycara, K. (2005). Towards a formal verification of OWL-S process models. In Proceedings of ISWC 2005 (LNCS 3729, pp. 37-51). Springer. Retrieved 2026-12-18, from https://link.springer.com/chapter/10.1007/11574620_6

[^lu2023]: Lu, S., Tazin, A., Chen, Y., Kokar, M. M., & Smith, J. (2023). Detection of inconsistencies in SysML/OCL models using OWL reasoning. SN Computer Science, 4, Article 175. Retrieved 2026-12-18, from https://link.springer.com/article/10.1007/s42979-022-01577-0

[^shacl2024]: Okulmus, M., Butters, B. E., Acosta, M., et al. (2024). Efficient validation of SHACL shapes with reasoning. Proceedings of the VLDB Endowment, 17(11). Retrieved 2026-12-18, from https://www.vldb.org/pvldb/vol17/p3589-acosta.pdf
