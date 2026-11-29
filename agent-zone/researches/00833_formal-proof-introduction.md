# 形式化證明入門：從希爾伯特計畫到 Lean 與 mathlib

## 摘要

本報告介紹「形式化證明」(formal proof) 的定義、構成要素、歷史脈絡、工具生態與實際應用。形式化證明是將數學論證書寫成嚴格形式語言中的有限符號序列，使每一步都能由機器逐行檢驗。報告依序說明：(1) 形式化證明的定義與形式系統的五個構成要素；(2) 它與日常數學證明的差異；(3) 從 Frege 到 Gödel、Gentzen 與 Curry-Howard 對應的歷史發展；(4) 互動式與自動化工具的分工，以及 de Bruijn 準則所強調的「小型可信核心」；(5) 作業系統、編譯器、密碼學、處理器與純數學的實際案例；(6) 成本、可信基礎與社會面向的批評。全報告為獨立文件，所有背景知識均收錄於本文內。

---

## 1. 什麼是形式化證明

### 1.1 定義

在邏輯與數學中，**形式化證明 (formal proof)**，又稱**推導 (derivation)**，是一個**有限的語句序列**（在以形式語言表達時稱為「合式公式」），序列中的每一項必須是下列三者之一：一條公理、一個假設，或是由序列中較早的語句依**推理規則**推導而得。它與自然語言論證的差異在於：形式化證明是嚴格的、無歧義的，並且可以機械化驗證[^wp-formal-proof]。若假設集合為空，則序列的最後一條語句稱為該形式系統的**定理 (theorem)**。

換句話說，形式化證明把「證明」這個動作本身變成一個可被檢驗的**數學物件**。這正是希爾伯特式洞見的核心：把數學化約為符號操作的遊戲之後，證明就能像其他數學物件一樣被研究，這個層次稱為**元數學 (metamathematics)**[^sep-proof-theory]。

### 1.2 形式系統的五個構成要素

一個形式化證明必須寄生在一個**形式系統 (formal system)**（又稱邏輯演算）之上。形式系統由「形式語言」加上「演繹裝置」組成；演繹裝置可以是轉換規則（推理規則）的集合，或公理的集合，或兩者兼具[^wp-formal-system]。其構成要素可拆解如下：

| 要素 | 說明 |
| --- | --- |
| **形式語言 (formal language)** | 在固定字母表上，由有限符號序列（字串）構成的集合，其定義完全不需涉及語意[^wp-formal-language] |
| **語法／形成規則 (formation rules)** | 精確定義哪些字串是「合式公式」(well-formed formula, wff) |
| **公理 (axioms)** | 系統中被選定為起點的特殊合式公式，在系統內不經證明即被接受 |
| **推理規則 (inference rules)** | 規定如何從既有公式導出新公式，經典例子是肯定前件律 (modus ponens)：由 $A$ 與 $A \to B$ 推出 $B$ |
| **推導 (derivation)** | 一連串合式公式，每一項為公理、假設，或由推理規則作用於先前項目的結果 |

### 1.3 形式化證明與日常數學證明的差異

日常數學證明是**語意**論證：它訴諸概念的意義、讀者的數學成熟度，以及「顯而易見」而省略的步驟。形式化證明則是**純語法**物件：一串依規則操作的符號，完全不指涉意義。兩者差異可整理如下：

| 面向 | 日常（非形式）數學證明 | 形式化證明 |
| --- | --- | --- |
| 語言 | 自然語言加上數學記號 | 語法精確定義的形式語言 |
| 推理 | 依賴直覺、理解與隱含背景知識 | 每一步都由明示的推理規則支持 |
| 歧義 | 可能存在 | 無歧義，完全嚴格 |
| 驗證方式 | 由人類同儕審查，可能有爭議 | 可機械化驗證（由電腦檢查） |
| 長度 | 精簡，使用引理、縮寫與高階推理 | 通常極長，每個原子步驟都需明示 |
| 完備性 | 可省略「顯然」的步驟 | 從公理到結論的完整軌跡 |

值得強調的是：**檢查**一份形式化證明通常很簡單，**尋找**一份形式化證明則往往在計算上不可行。這個不對稱性是整個形式化證明產業的基礎[^wp-formal-proof]。

---

## 2. 歷史發展

形式化證明的歷史，是「把數學的基礎安置在嚴格形式之上」這個企圖的興衰史。

```mermaid
timeline
    title 形式化證明關鍵里程碑
    1879 : Frege《概念文字》 : 第一個謂詞演算形式系統
    1893 : Frege《算術基礎》 : 邏輯主義計畫
    1910 : Whitehead 與 Russell《數學原理》 : 型別論避開悖論
    1920 : Hilbert 計畫 : 以有限方法證明數學一致性
    1931 : Gödel 不完備定理 : 有限方法無法證明自身一致性
    1934 : Gentzen 自然演繹 : 子證明的概念
    1935 : Gentzen 序列演算與切消定理
    1969 : Howard 觀察 : 自然演繹對應型別 lambda 演算
    1970 : Lambek : 笛閉範疇加入對應
    2005 : Gonthier 在 Coq 完成四色定理形式化
    2012 : 奇階定理在 Coq 完成形式化
    2017 : Flyspeck 完成 Kepler 猜想形式化
    2023 : PFR 猜想在 Lean 中三週完成形式化
```

### 2.1 Frege：第一個形式系統 (1879)

Gottlob Frege 於 1879 年出版《概念文字》(Begriffsschrift)，建構了實質上第一個**謂詞演算 (predicate calculus)** 的形式系統。根據《史丹佛哲學百科》(Stanford Encyclopedia of Philosophy, SEP) 的記述，Frege 在此形式系統中發展了對量化語句的分析，並以至今仍被接受的術語形式化了「證明」的概念[^sep-frege]。Frege 的兩卷本《算術基礎》(Grundgesetze der Arithmetik, 1893/1903) 試圖僅從邏輯推導出算術，這個企圖稱為**邏輯主義 (logicism)**，但最終因羅素悖論而崩解[^sep-frege]。

### 2.2 Russell 與 Whitehead：《數學原理》(1910–1913)

Alfred North Whitehead 與 Bertrand Russell 於 1910、1912、1913 年分三卷出版《數學原理》(Principia Mathematica)，1925/1927 年推出第二版。此書為邏輯主義辯護，對現代數理邏輯的發展與普及具關鍵作用，也成為二十世紀數學基礎研究的重大推力[^sep-pm]。為避開「所有不屬於自身的集合所構成的集合」這個悖論，該書引入了**分支型別論 (ramified theory of types)**[^sep-pm]。

### 2.3 Hilbert 計畫 (1920 年代)

David Hilbert 提出一個企圖：把所有數學以公理形式形式化，並以僅限**有限方法 (finitary methods)** 證明這套形式化本身是**一致的 (consistent)**[^sep-hilbert]。該計畫包含五個目標：(1) 以精確形式語言表述全部數學；(2) **完備性**，所有真語句皆可證；(3) **一致性**，推導不出矛盾；(4) **保守性**，理想物件不會帶來新的實物件真理；(5) **可判定性**，存在演算法判定任何語句的真假[^sep-hilbert]。Hilbert 在 1917 年的演講《公理化思維》中寫道，要攻克基礎問題，「我們必須把『數學證明』這個概念本身變成研究的對象，正如天文學家考慮自身的運動、物理學家研究其儀器的理論、哲學家批判理性本身」[^sep-hilbert]。

### 2.4 Gödel 不完備定理 (1931)

Kurt Gödel 於 1931 年發表不完備定理，擊碎了 Hilbert 計畫。**第一不完備定理**指出：任何一致且足以進行一定量算術的形式系統 $F$，其語言中存在既不能在 $F$ 中證明、也不能被否證的語句。**第二不完備定理**指出：這類形式系統無法證明自身的一致性（假設它確實一致）[^sep-goedel]。這意味著 Hilbert 的假設，即一個有限主義系統能證明自身一致性，是不可能的[^wp-hilbert]。

### 2.5 Gentzen：自然演繹與序列演算 (1934–1935)

Gerhard Gentzen (1909–1945) 做出兩項重大貢獻。其一是 **1934 年的自然演繹 (natural deduction)**：一種刻意模仿實際數學推理的證明系統，為每個邏輯連接詞提供引入規則與消去規則，其最關鍵特徵是**子證明 (subproof)** 的概念，也就是「為了論證而暫時假設」的區塊[^sep-natural-deduction]。其二是 **1935 年的序列演算 (sequent calculus)**：一套更對稱的系統（$LK$ 與 $LJ$），操作形如 $\Gamma \vdash \Delta$ 的**序列 (sequent)**，左側為假設、右側為結論。Gentzen 證明了**切消定理 (cut-elimination theorem, Hauptsatz)**：任何使用切規則的證明都可轉換為無切證明，這是證明論的基石。他並在 1936 年以達到序數 $\varepsilon_0$ 的超限歸納，給出 Peano 算術的第一個一致性證明，開啟了**序數證明論**[^wp-gentzen]。

### 2.6 Curry-Howard 對應

**Curry-Howard 對應**（又稱「證明即程式」「公式即型別」）是形式證明系統與具型別計算演算之間的直接關聯[^wp-curry-howard]。三個關鍵步驟為：1934 年 Haskell Curry 注意到組合子邏輯中型別與直覺蘊含邏輯的公理格式對應；1958 年 Curry 證明 Hilbert 式演繹系統與具型別組合子邏輯在一個片段上重合；1969 年 William Alvin Howard 觀察到**自然演繹證明**直接對應**具型別 lambda 演算項**[^wp-curry-howard]。

其核心對應可整理如下表：

| 邏輯（證明）側 | 程式側 |
| --- | --- |
| 命題（公式） | 型別 |
| 證明 | 程式（項、$\lambda$ 表達式） |
| 蘊含 $A \to B$ | 函數型別 $A \to B$ |
| 合取 $A \land B$ | 積型別（tuple） |
| 析取 $A \lor B$ | 和型別（tagged union） |
| 真 $\top$ | unit 型別 |
| 假 $\bot$ | 空型別 |
| 全稱量詞 $\forall x$ | 依賴積型別（$\Pi$-型別） |
| 存在量詞 $\exists x$ | 依賴和型別（$\Sigma$-型別） |
| 蘊含引入 | lambda 抽象 |
| 蘊含消去（肯定前件律） | 函數應用 |
| 假設 | 變數 |
| 正規證明（無繞道） | 正規形式（$\beta$-歸約後） |

若抽離兩種形式系統的特殊性，可得到一句通則：**證明就是程式，而它所證明的公式就是該程式的型別**[^wp-curry-howard]。這個對應後來擴展為 **Curry-Howard-Lambek 對應**，把直覺邏輯、具型別 lambda 演算與**笛閉範疇 (cartesian closed category)** 三者連結起來（Joachim Lambek，1970 年代初）[^wp-curry-howard]。其實際影響巨大：Coq（今 Rocq）、Agda、Lean、Isabelle/HOL 等證明助理都建立在此對應之上，使用者所寫的程式同時就是形式化證明[^wp-curry-howard]。

---

## 3. 三種「證明」工作與 de Bruijn 準則

在進入工具生態之前，必須先釐清三種常被混為一談的活動[^wp-proof-assistant]：

- **自動定理證明 (automated theorem proving, ATP)**：試圖由機器**發現**新證明。
- **互動式定理證明 (interactive theorem proving, ITP)／證明助理 (proof assistant)**：由人類與機器協作，人類引導證明搜尋，機器檢查每一步；其定義為「協助發展形式化證明的軟體工具，透過人機協作進行，涉及某種互動式證明編輯器或介面」[^wp-proof-assistant]。
- **自動證明檢查 (automated proof checking)**：僅機械化檢驗既有證明是否正確。此工作比 ATP 簡單得多，因此檢查軟體可以遠比證明搜尋軟體簡單[^wp-proof-assistant]。

### 3.1 de Bruijn 準則

能被小型程式檢查的證明，被描述為滿足 **de Bruijn 準則 (de Bruijn criterion)**[^wp-proof-assistant]。由於核心極小，某些自動證明檢查系統的核心程式碼不到一千行，因而既可人工審閱，也可被自動化軟體驗證；Mizar、HOL Light 與 Metamath 都是這類系統的例子[^wp-proof-assistant]。

此準則直接關乎**健全性 (soundness)**。允許假語句被宣稱已證明的檢查器錯誤，稱為**健全性錯誤 (soundness bug)**，是證明檢查器最嚴重的錯誤類型。應對方式包括：把檢查器做到盡可能小以縮減攻擊面、公開原始碼供審查、依「瑞士乳酪原則」使用多個獨立撰寫的檢查器，以及對檢查器本身進行形式化證明[^wp-proof-assistant]。

換句話說，形式化證明的信任鏈是**分層**的：

```mermaid
flowchart TD
    A["複雜、可能出錯的證明搜尋器<br/>(SAT/SMT/ATP/Sledgehammer)"] -->|"產生證明憑證"| B["證明憑證格式<br/>(DRAT / LRAT / Alethe / TSTP)"]
    B -->|"翻譯"| C["小型可信核心 (kernel)<br/>型別檢查或推論規則檢查"]
    C -->|"通過"| D["定理成立"]
    C -->|"失敗"| E["拒絕，回到搜尋階段"]
```

圖中「複雜、可能出錯的證明搜尋器」即使有 bug，也不會破壞整體正確性，因為它必須產出核心能接受的憑證；反之，核心極小，可被人類審閱，因而可信[^wp-proof-assistant]。

---

## 4. 工具生態

### 4.1 證明助理：依底層邏輯分類

證明助理依其底層邏輯可大致分為三大類。以下表格中的 GitHub 星數為撰寫時的近似值，會隨時間變動[^gh-rocq][^gh-lean4][^gh-mathlib4][^gh-agda][^gh-hollight][^gh-hol4][^gh-idris2][^gh-fstar][^gh-pvs][^gh-acl2][^gh-metamath-exe][^gh-setmm][^gh-twelf][^gh-dafny][^gh-tlaplus][^gh-alloy][^gh-key]。

**（甲）依賴型別論 (dependent type theory) 系**

| 系統 | 底層邏輯 | 授權 | GitHub 星數 |
| --- | --- | --- | --- |
| Rocq（前稱 Coq） | 歸納建構演算 (CIC) | LGPL-2.1 | 約 5,700[^gh-rocq] |
| Lean 4 | 歸納建構演算 (CIC) | Apache-2.0 | 約 10,500[^gh-lean4] |
| mathlib4（Lean 數學庫） | 同上 | Apache-2.0 | 約 4,700[^gh-mathlib4] |
| Agda | 依賴型別論（含立方型別論） | BSD-3-Clause | 約 3,000[^gh-agda] |
| Idris 2 | 依賴型別論（線性型別） | BSD-3-Clause | 約 3,100[^gh-idris2] |
| F★ | 依賴型別論 + SMT 後端 | Apache-2.0 | 約 3,200[^gh-fstar] |
| Matita | 歸納建構演算 (CIC) | GPL-2.0 | 社群較小 |
| Twelf | LF 邏輯框架 | BSD 類 | 約 162[^gh-twelf] |
| Nuprl | 計算型別論 (CTT) | 學術開源 | 未集中於 GitHub |

**（乙）高階邏輯 (higher-order logic, HOL) 系**

| 系統 | 底層邏輯 | 授權 | GitHub 星數 |
| --- | --- | --- | --- |
| Isabelle/HOL | 高階邏輯（邏輯框架，可編碼其他邏輯） | BSD 類 | 官方以 Mercurial 維護，GitHub 鏡像約 106 |
| HOL Light | 古典高階邏輯，核心約 600 行 OCaml | BSD 類 | 約 579[^gh-hollight] |
| HOL4 | 古典高階邏輯（含多型型別） | BSD 類 | 約 776[^gh-hol4] |
| PVS | 高階邏輯 + 依賴型別 | BSD-3-Clause | 約 193[^gh-pvs] |

**（丙）一階邏輯／集合論系**

| 系統 | 底層邏輯 | 授權 | GitHub 星數 |
| --- | --- | --- | --- |
| ACL2 | 一階邏輯 + 遞迴與歸納 | BSD 類 | 約 460[^gh-acl2] |
| Mizar | Tarski-Grothendieck 集合論 | GPL | 未集中於 GitHub |
| Metamath（驗證器） | 邏輯不可知，set.mm 用 ZFC | GPL-2.0 | 約 113[^gh-metamath-exe] |
| set.mm（資料庫） | ZFC 集合論 | 公有領域／GPL | 約 340[^gh-setmm] |

**（丁）程式驗證與規格語言**

| 系統 | 底層邏輯 | 授權 | GitHub 星數 |
| --- | --- | --- | --- |
| Dafny | 一階邏輯，經 Boogie 交 Z3 求解 | MIT | 約 3,700[^gh-dafny] |
| TLA⁺ | 動作時態邏輯 + 集合論 | MIT | 約 3,300[^gh-tlaplus] |
| Alloy | 一階關聯邏輯，經 SAT 求解 | MIT | 約 894[^gh-alloy] |
| KeY | Java 動態邏輯 | GPL-2.0 | 約 95[^gh-key] |
| Event-B / Rodin | 集合論 + 精化演算 | Eclipse Public License | 約 80 至 100 |
| Why3 | 一階邏輯 + 多型型別 | LGPL-2.1 | 官方託管於 GitLab |

值得注意的是，Lean 4 的官方說明指出它「既是一套互動式定理證明器，也是一套函數式、依賴型別的程式語言，基於具有非累積宇宙的歸納建構演算」[^wp-proof-assistant]。而 Isabelle 是一套**邏輯框架**，其他系統可被編碼其中，Isabelle/HOL 是其最受歡迎的實例[^wp-proof-assistant]。

### 4.2 自動化推理引擎

互動式系統負責「檢查」，自動化引擎負責「搜尋」。以下為主要類別[^gh-z3][^gh-cvc5][^gh-vampire][^gh-eprover][^gh-cadical][^gh-kissat][^gh-minisat][^gh-glucose][^gh-dedukti][^gh-gapt][^gh-leo3][^gh-opensmt]。

**SAT 求解器（布林可滿足性）**

| 工具 | 授權 | GitHub 星數 | 說明 |
| --- | --- | --- | --- |
| MiniSat | MIT | 約 1,200[^gh-minisat] | 幾乎所有現代 CDCL 求解器的參考源頭 |
| CaDiCaL | MIT | 約 643[^gh-cadical] | 以「易讀易改」為設計目標的 CDCL 求解器 |
| Kissat | MIT | 約 694[^gh-kissat] | CaDiCaL 的 C 語言移植版，多項競賽獲獎 |
| Glucose | MIT | 約 158[^gh-glucose] | 基於 MiniSat 2.2，支援認證式 UNSAT 證明 |

**SMT 求解器（模理論可滿足性）**

| 工具 | 授權 | GitHub 星數 | 說明 |
| --- | --- | --- | --- |
| Z3 | MIT | 約 13,000[^gh-z3] | 微軟研究院出品，最廣泛使用的 SMT 求解器 |
| CVC5 | BSD-3-Clause | 約 1,400[^gh-cvc5] | 支援 Alethe 證明輸出，Isabelle Sledgehammer 使用 |
| OpenSMT2 | MIT | 約 98[^gh-opensmt] | 支援插值，偏研究取向 |
| veriT | BSD 類 | 無現行公開倉庫 | 專攻無量詞一階邏輯，輸出 Alethe 證明 |

**一階自動定理證明器 (ATP)**

| 工具 | 授權 | GitHub 星數 | 說明 |
| --- | --- | --- | --- |
| Vampire | BSD-3-Clause | 約 454[^gh-vampire] | 以疊加演算為核心，CASC 競賽常勝軍 |
| E prover | GPL-2.0 | 約 175[^gh-eprover] | 專攻帶等號的一階邏輯，輸出 PCL2／TPTP-3 |
| SPASS | FreeBSD | 無現行公開倉庫 | 帶排序的疊加演算，現重構為工具工作台 |
| Leo-III | BSD-3-Clause | 約 59[^gh-leo3] | 古典高階邏輯（Henkin 語意）ATP，Scala 撰寫 |
| iProver | 學術專案 | 無公開倉庫 | 基於 Inst-Gen 演算的實例化式證明器 |

**證明檢查器與中介系統**

| 工具 | 授權 | GitHub 星數 | 說明 |
| --- | --- | --- | --- |
| Dedukti | CeCILL-B | 約 240[^gh-dedukti] | $\lambda\Pi$-模重寫演算的型別檢查器，通用證明檢查器 |
| GAPT | GPL-3.0 | 約 112[^gh-gapt] | 證明論框架，處理證明轉換、切消、壓縮 |
| Metamath | 公有領域 | 見上 | 核心極小的證明語言 |

### 4.3 證明憑證格式

當自動化工具宣稱「不可滿足」或「已找到反駁」時，若要讓結果可信，必須輸出可獨立檢查的**證明憑證 (proof certificate)**：

| 格式 | 用途 |
| --- | --- |
| **DRAT**（Delete Resolution Asymmetric Tautology） | SAT 求解器 UNSAT 證明的標準格式，由 DRAT-trim 等參考檢查器檢驗 |
| **LRAT** | DRAT 的逐行檢查變體，每個新增子句附帶解析鏈，可在 $O(n)$ 時間檢查 |
| **Alethe** | SMT 求解器的證明格式，CVC5 與 veriT 皆可輸出 |
| **TSTP** | ATP 證明的通用語法，附 SZS 本體描述證明狀態 |

此架構的關鍵在於：**尋找證明很難**，需要複雜的啟發式；**檢查證明很容易**，可由小型核心完成。這正是 de Bruijn 準則威力的來源[^wp-proof-assistant]。

### 4.4 自動化橋接：Sledgehammer 與策略

互動式系統若要兼具自動化的效率與核心的可靠性，常見作法是使用「鐵鎚 (hammer)」：在當前目標上呼叫外部 ATP，再將找到的證明**重構**回系統核心。Isabelle 的 **Sledgehammer** 即是此設計，它呼叫 Vampire、E、SPASS、Z3、CVC5 等外部工具，再以 Isabelle 核心重建證明，因而維持 de Bruijn 準則[^gh-cvc5]。Lean 與 Rocq 則提供豐富的策略 (tactics)，例如 Lean 的 `simp`、`omega`（Presburger 算術）、`nlinarith`、`aesop`、`ring`，以及 Rocq 的 `auto`、`lia`、`psatz`、`Ltac`／`Ltac2`、SSReflect 等；這些策略產生的證明項最終仍由核心重新檢查。

---

## 5. 實際應用

### 5.1 作業系統核心

**seL4** 是世上保證程度最高的作業系統核心，擁有在 Isabelle/HOL 中完成的**完整形式化證明**，證明其 C 實作與規格完全一致，涵蓋功能正確性、安全性（隔離性）與完整性保證[^sel4]。seL4 已獲 ACM 軟體系統獎、ACM 名人堂獎與 DARPA Game Changer 獎，部署於車用、航太、物聯網、軍事與情報系統；其基金會成員包含 Apple、RTX、NIO、NCSC、蘇黎世聯邦理工學院與慕尼黑工業大學[^sel4]。另一案例是耶魯大學的 **CertiKOS**，由 Zhong Shao 領導，提供首個針對具中斷、核心搶佔與多核支援的通用作業系統核心、並一路證明到組合語言層級的功能正確性機器檢查證明[^certikos]。

### 5.2 編譯器

**CompCert** 是一套在 Coq 中證明正確的形式化最佳化 C 編譯器（ISO C 2011），可為 ARM、PowerPC、RISC-V 與 x86/x86-64 產生高效率程式碼；其證明保證生成的可執行碼行為完全符合原始 C 程式的語意，排除編譯器引入的錯誤[^compcert]。CompCert 獲 2021 年 ACM 軟體系統獎，自 2014 年起由 AbsInt 提供商業支援[^compcert]。2026 年 3 月，CompCert 通過 ATR 42/72 客機 MFC_NG 系統的認證資格，首次能就編譯器使用在 DO-178C、DO-333 與 DO-330 下主張認證信用，該工作由 AbsInt 主導並在 Airbus 指導下完成[^absint-2026]。

### 5.3 密碼學

**HACL★** 是以 F★ 撰寫、編譯為 C 的形式化密碼學函式庫，每個原語都證明具備記憶體安全、功能正確性與「執行時間不依賴機密」等性質，涵蓋 AEAD（ChaCha20-Poly1305）、雜湊（SHA-2／SHA-3）、ECDH（X25519）、簽章（Ed25519）等現代演算法[^hacl-star]。它已部署於 Mozilla Firefox（NSS 函式庫，自 Firefox 57 起）、Linux 核心、mbedTLS、Tezos 區塊鏈、ElectionGuard 電子投票 SDK 與 WireGuard VPN[^project-everest]。**Vale** 提供經驗證的高效能組合語言密碼學程式碼（x86、x64、ARM），**EverCrypt** 則把 HACL★ 與 ValeCrypt 打包成可自動選擇最快實作的跨平台密碼學供應者[^project-everest]。這些成果出自 **Project Everest**（2016–2021），該計畫由微軟研究院、CMU 與 INRIA 合作，旨在以 F★ 建構可證明安全的 HTTPS 生態系，產出經驗證的 TLS-1.3 記錄層、miTLS、QUIC 記錄層（2 GB/s 吞吐量，距未經驗證基準 21% 以內）、Signal★ 與 DICE★ 等實作[^project-everest]。其程式碼部署於 Windows 核心、Hyper-V、Linux、Firefox、Python 等服務數十億人的生產系統中[^project-everest]。

### 5.4 分散式系統與檔案系統

**IronFleet**（微軟研究院）是一套驗證分散式系統安全性與活性性質的框架，以 Dafny 實作、以類 TLA 規格描述，並展示經驗證的鍵值儲存與複製狀態機實作[^ironfleet]。**FSCQ**（File System in Coq）則是以 Coq 撰寫並證明正確的檔案系統，主分支為 DFSCQ（SOSP 2017），另有加入 DiskSec 密封區塊框架的安全版本 SFSCQ（OSDI 2018）[^fscq]。

### 5.5 航太與處理器

NASA Langley 形式化方法團隊大量使用 SRI International 開發的 **PVS** 於安全關鍵航太應用，並維護 NASA PVS 函式庫，內容涵蓋空中交通管理系統驗證、無人機系統（well-clear 邊界、偵測與避讓）、容錯協定驗證、緊湊位置回報演算法 (CPRA) 形式分析、浮點捨入誤差分析 (PRECiSA 4.0)、自主無人機的執行期保證框架、路權規則形式化等[^nasa-pvs]。PVS 曾獲 2012 年 CAV 獎，並在電影《絕地救援》中亮相[^nasa-pvs]。

處理器方面，1994 年的 **Pentium FDIV 錯誤**源於 SRT 除法查找表中五個缺失的條目，導致 Intel 花費 4.75 億美元更換處理器，此事件催生了半導體產業對形式化驗證的採用[^pentium]。此後 Intel 開發了專門針對 SRT 除法演算法的字級模型檢查；Pentium 4 開發期間使用符號軌跡評估與定理證明，找出了可能導致類似召回的問題；2008 年的 **Nehalem 微架構**則是首個把形式化驗證當作執行引擎邏輯**主要驗證方法**的 Intel 設計[^pentium]。**ACL2** 則被 AMD、Centaur Technology 等業者用於工業驗證，例如 x86 機器碼與浮點設計的驗證[^acl2]。

IEEE 754 浮點標準亦被廣泛形式化：John Harrison 在 HOL Light 中形式化了 IEEE 754 浮點算術，包含 IA-64 除法、平方根與超越函數演算法的驗證；CompCert 則透過 Flocq 函式庫（4.1 版）納入完整的浮點算術形式化與證明[^ieee754]。此外，ARM 已發布**架構規格語言 (ASL)**，作為其架構的可機器讀取、可執行形式規格，涵蓋 ARMv8-A 至 ARMv9-A，使硬體實作得以對規格進行形式化驗證，這是對傳統散文式架構手冊的重大突破[^arm-asl]。

### 5.6 安全標準

形式化方法已被納入多項安全標準：

- **DO-178C**（2012）是商用航太軟體的主要認證標準，其**形式化方法補充文件 DO-333** 明確承認形式化方法可作為測試的補充，並規定何時可以形式化驗證取代結構覆蓋分析 (MC/DC)[^do178c]。前述 CompCert 於 2026 年通過 ATR 42/72 認證即為實例[^absint-2026]。
- **IEC 61508** 是電氣／電子／可程式電子安全相關系統功能安全的國際標準，定義 SIL 1 至 4 的安全完整性等級，並在第 3 部建議以形式化方法達成較高等級；其產業特化版本包括汽車的 ISO 26262、鐵路的 IEC 62279／EN 50128、製程工業的 IEC 61511 與核電的 IEC 61513[^iec61508]。
- **Common Criteria (ISO/IEC 15408)** 是電腦安全認證的國際標準，其中 **EAL7** 要求對安全目標進行形式化驗證並建立安全政策的形式模型；EAL5 至 EAL7 愈高階愈要求形式化方法[^cc]。
- **CENELEC EN 50128** 是鐵路控制與保護系統軟體的標準，對最高安全完整性等級（SIL 3 至 4）建議採用形式化方法[^iec61508]。

### 5.7 數學形式化

```mermaid
flowchart LR
    subgraph MATH["數學形式化里程碑"]
        direction TB
        M1["四色定理 (2005, Coq)"]
        M2["奇階定理 (2012, Coq)"]
        M3["Kepler 猜想 (2017, HOL Light + Isabelle)"]
        M4["液態張量實驗 (2021-2023, Lean)"]
        M5["球面外翻 (Lean)"]
        M6["PFR 猜想 (2023, Lean, 約三週)"]
    end
```

- **四色定理 (2004/2005, Coq)**：Georges Gonthier 在 Coq 中形式化四色定理的證明，包含圖縮減演算法與 633 個可約構形，是首個以證明助理驗證的重大數學定理[^fourcolor]。
- **奇階定理／Feit-Thompson 定理 (2012, Coq)**：Gonthier 與微軟研究院、INRIA 的研究者宣布在 Coq 中完成 255 頁原始證明的完整形式化，即「每個奇階有限群皆可解」，使用 Mathematical Components 函式庫[^feit-thompson]。
- **Kepler 猜想／Flyspeck 計畫 (2014 完成，2017 發表)**：Thomas Hales 與 21 位合作者以 HOL Light 與 Isabelle 完成三維球體堆積最優性的形式化證明，並結合區間算術與線性規劃驗證，2017 年發表於《Forum of Mathematics, Pi》[^kepler]。
- **液態張量實驗 (2021–2023, Lean)**：Peter Scholze 提出、由 Lean 社群形式化關於液態向量空間的主定理，該物件在 Clausen 與 Scholze 的凝縮數學框架中至關重要，是檢驗證明助理能否處理前沿數學的重大測試[^liquid]。
- **球面外翻 (Lean)**：由 Patrick Massot、Oliver Nash 與 Floris van Doorn 領導，形式化 Stephen Smale 的球面外翻定理，顯示證明助理能處理微分拓撲，而不僅是代數數學[^sphere-eversion]。
- **Fermat 大定理形式化 (Lean)**：Kevin Buzzard 與帝國學院 Xena 計畫正推動在 Lean 中形式化 Fermat 大定理，其中「正規質數情形的 FLT」已完成[^flt-regular]。
- **多項式 Freiman-Ruzsa (PFR) 猜想 (2023, Lean)**：此加性組合學猜想（Marton 猜想）的證明由 Terence Tao 等人領導的大型協作計畫在 Lean 4 中形式化，約三週完成；其命題為：若 $A \subseteq \mathbb{F}_2^n$ 滿足 $|A+A| \le K|A|$，則 $A$ 可被至多 $2K^{12}$ 個某子空間 $H$ 的陪集覆蓋，且 $|H| \le |A|$[^pfr]。這是快速協作形式化的里程碑[^pfr]。
- **mathlib 函式庫 (Lean)**：社群驅動的統一形式化數學函式庫，涵蓋代數、數論、分析、拓撲、幾何、範疇論、機率、測度論、組合學等；截至 2026 年有約 4,700 顆 GitHub 星、1,900 餘次 fork，並有數百位固定貢獻者[^gh-mathlib4]。Isabelle 的 **Archive of Formal Proofs (AFP)** 則是另一個大型形式化數學庫[^gh-cvc5]。

### 5.8 分類總覽

下圖整理前述工具在「尋找」與「檢查」兩側的分工：

```mermaid
flowchart TB
    subgraph FIND["搜尋側（複雜、可能出錯）"]
        SAT["SAT 求解器<br/>MiniSat / CaDiCaL / Kissat"]
        SMT["SMT 求解器<br/>Z3 / CVC5"]
        ATP["一階 ATP<br/>Vampire / E / SPASS / Leo-III"]
        HAMMER["鐵鎚<br/>Sledgehammer / Lean 策略"]
    end
    subgraph CERT["憑證格式"]
        DRAT["DRAT / LRAT"]
        ALETHE["Alethe"]
        TSTP["TSTP"]
    end
    subgraph CHECK["檢查側（小型可信核心）"]
        KERNEL["核心型別檢查<br/>Rocq / Lean / Isabelle / HOL"]
        INDEP["獨立檢查器<br/>Dedukti / Metamath / DRAT-trim"]
    end
    SAT --> DRAT
    SMT --> ALETHE
    ATP --> TSTP
    HAMMER --> KERNEL
    DRAT --> INDEP
    ALETHE --> INDEP
    TSTP --> INDEP
    INDEP --> KERNEL
```

---

## 6. 挑戰與批評

形式化證明並非萬靈丹，其限制與批評值得並列呈現。

**成本高昂**：形式化一份證明的成本遠高於撰寫非形式證明。奇階定理的形式化動用多位研究者與數年時間；Kepler 猜想形式化耗時十餘年、動員 21 位合作者[^feit-thompson][^kepler]。這使得形式化在大規模數學上的推廣仍受限。

**可信基礎問題**：整體可信度受限於最小核心加上作業系統、硬體與編譯器。即使核心僅約數千行，仍有健全性錯誤的風險，因此學界主張縮小攻擊面、公開原始碼、使用多個獨立檢查器，甚至對檢查器本身進行形式化證明[^wp-proof-assistant]。此外，某些系統依賴額外公理（例如 Lean 的命題外延性、選擇公理，或 Lean 4 本身以 C++ 實作），這些假設的性質需要個別評估。

**自動化的極限**：Gödel 不完備定理意味著不存在能證明所有真理的完備形式系統；而尋找證明在計算上通常不可行，這是為何「檢查容易、尋找困難」的不對稱性長期存在[^wp-formal-proof][^sep-goedel]。SAT 求解器雖在實務上極為有效，但最壞情況仍是指數時間。

**社會與知識論面向**：形式化證明改變了數學知識的社會結構。傳統上，數學定理的接受依賴社群審查與聲望；形式化證明則把接受條件轉移到機器檢查上。這帶來新的問題：核心的規格是否忠實反映了原意？形式化過程中是否無意間弱化了命題？這些問題無法僅靠機器檢查回答，仍需要人類的數學判斷。

**教育與可及性**：形式化證明需要學習證明助理的語言、策略與函式庫，學習曲線陡峭。社群為此發展了數學函式庫（mathlib、AFP、Mathematical Components）與教學資源，但門檻仍高於傳統數學寫作。

---

## 7. 結語

形式化證明把「證明」從說服人類的修辭，轉化為可由機器逐行檢驗的符號物件。它由形式語言、語法、公理與推理規則構成，奠基於 Frege、Russell 與 Whitehead、Hilbert、Gödel 與 Gentzen 的工作，並透過 Curry-Howard 對應與程式語言理論緊密結合。今日的工具生態分為「尋找」與「檢查」兩側：SAT／SMT／ATP 求解器負責搜尋，證明助理與獨立檢查器負責檢驗，de Bruijn 準則確保信任鏈收斂到小型核心。在實務上，形式化證明已守護作業系統核心 (seL4)、編譯器 (CompCert)、密碼學函式庫 (HACL★)、航太軟體與處理器設計，並被納入 DO-178C／DO-333、IEC 61508 與 Common Criteria 等安全標準。在數學上，四色定理、奇階定理、Kepler 猜想、液態張量實驗與 PFR 猜想等形式化成果，逐步把證明助理推向主流數學的前沿。其代價是高昂的人力成本與對可信核心的持續關注，但其價值在於提供了一種在原則上不受人類疏失影響的正確性保證。

---

## 參考文獻

[^wp-formal-proof]: Wikimedia Foundation. (2026). Formal proof. *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Formal_proof

[^wp-formal-system]: Wikimedia Foundation. (2026). Formal system. *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Formal_system

[^wp-formal-language]: Wikimedia Foundation. (2026). Formal language. *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Formal_language

[^sep-proof-theory]: Stanford Encyclopedia of Philosophy. (2024). Proof theory. Retrieved 2026-11-27, from https://plato.stanford.edu/entries/proof-theory/

[^sep-hilbert]: Stanford Encyclopedia of Philosophy. (2023). Hilbert's program. Retrieved 2026-11-27, from https://plato.stanford.edu/entries/hilbert-program/

[^wp-hilbert]: Wikimedia Foundation. (2026). Hilbert's program. *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Hilbert%27s_program

[^sep-goedel]: Stanford Encyclopedia of Philosophy. (2025). Gödel's incompleteness theorems. Retrieved 2026-11-27, from https://plato.stanford.edu/entries/goedel-incompleteness/

[^sep-frege]: Stanford Encyclopedia of Philosophy. (2026). Gottlob Frege. Retrieved 2026-11-27, from https://plato.stanford.edu/entries/frege/

[^sep-pm]: Stanford Encyclopedia of Philosophy. (2026). Principia Mathematica. Retrieved 2026-11-27, from https://plato.stanford.edu/entries/principia-mathematica/

[^sep-natural-deduction]: Stanford Encyclopedia of Philosophy. (2026). Natural deduction systems in logic. Retrieved 2026-11-27, from https://plato.stanford.edu/entries/natural-deduction/

[^wp-gentzen]: Wikimedia Foundation. (2026). Gerhard Gentzen. *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Gerhard_Gentzen

[^wp-curry-howard]: Wikimedia Foundation. (2026). Curry–Howard correspondence. *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Curry%E2%80%93Howard_correspondence

[^wp-proof-assistant]: Wikimedia Foundation. (2026). Proof assistant. *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Proof_assistant

[^gh-rocq]: Rocq Prover. (2026). Rocq Prover official site. Retrieved 2026-11-27, from https://rocq-prover.org/ ; repository at https://github.com/rocq-prover/rocq

[^gh-lean4]: Lean Prover. (2026). Lean 4. Retrieved 2026-11-27, from https://github.com/leanprover/lean4

[^gh-mathlib4]: Lean Community. (2026). mathlib4. Retrieved 2026-11-27, from https://github.com/leanprover-community/mathlib4

[^gh-agda]: Agda. (2026). Agda. Retrieved 2026-11-27, from https://github.com/agda/agda

[^gh-hollight]: Harrison, J. (2026). HOL Light. Retrieved 2026-11-27, from https://github.com/jrh13/hol-light

[^gh-hol4]: HOL Theorem Prover. (2026). HOL4. Retrieved 2026-11-27, from https://github.com/HOL-Theorem-Prover/HOL

[^gh-idris2]: Idris. (2026). Idris 2. Retrieved 2026-11-27, from https://github.com/idris-lang/Idris2

[^gh-fstar]: F★. (2026). F Star. Retrieved 2026-11-27, from https://github.com/FStarLang/FStar

[^gh-pvs]: SRI International. (2026). PVS. Retrieved 2026-11-27, from https://github.com/SRI-CSL/PVS

[^gh-acl2]: ACL2. (2026). ACL2. Retrieved 2026-11-27, from https://github.com/acl2/acl2

[^gh-metamath-exe]: Metamath. (2026). Metamath verifier. Retrieved 2026-11-27, from https://github.com/metamath/metamath-exe

[^gh-setmm]: Metamath. (2026). set.mm database. Retrieved 2026-11-27, from https://github.com/metamath/set.mm

[^gh-twelf]: Twelf. (2026). Twelf. Retrieved 2026-11-27, from https://github.com/standardml/twelf

[^gh-dafny]: Dafny. (2026). Dafny. Retrieved 2026-11-27, from https://github.com/dafny-lang/dafny

[^gh-tlaplus]: TLA⁺. (2026). TLA⁺. Retrieved 2026-11-27, from https://github.com/tlaplus/tlaplus

[^gh-alloy]: Alloy Tools. (2026). Alloy. Retrieved 2026-11-27, from https://github.com/AlloyTools/org.alloytools.alloy

[^gh-key]: KeY Project. (2026). KeY. Retrieved 2026-11-27, from https://github.com/KeYProject/key

[^gh-z3]: Microsoft Research. (2026). Z3. Retrieved 2026-11-27, from https://github.com/Z3Prover/z3

[^gh-cvc5]: cvc5. (2026). cvc5. Retrieved 2026-11-27, from https://github.com/cvc5/cvc5

[^gh-vampire]: Vampire. (2026). Vampire theorem prover. Retrieved 2026-11-27, from https://github.com/vprover/vampire

[^gh-eprover]: Schulz, S. (2026). E prover. Retrieved 2026-11-27, from https://github.com/eprover/eprover

[^gh-cadical]: Biere, A. (2026). CaDiCaL. Retrieved 2026-11-27, from https://github.com/arminbiere/cadical

[^gh-kissat]: Biere, A. (2026). Kissat. Retrieved 2026-11-27, from https://github.com/arminbiere/kissat

[^gh-minisat]: Eén, N., & Sörensson, N. (2026). MiniSat. Retrieved 2026-11-27, from https://github.com/niklasso/minisat

[^gh-glucose]: Audemard, G., & Simon, L. (2026). Glucose. Retrieved 2026-11-27, from https://github.com/audemard/glucose

[^gh-dedukti]: Deducteam. (2026). Dedukti. Retrieved 2026-11-27, from https://github.com/Deducteam/dedukti

[^gh-gapt]: GAPT. (2026). GAPT. Retrieved 2026-11-27, from https://github.com/gapt/gapt

[^gh-leo3]: Leo-III. (2026). Leo-III. Retrieved 2026-11-27, from https://github.com/leoprover/Leo-III

[^gh-opensmt]: USI Verification and Security. (2026). OpenSMT2. Retrieved 2026-11-27, from https://github.com/usi-verification-and-security/opensmt

[^sel4]: seL4 Foundation. (2026). seL4 microkernel. Retrieved 2026-11-27, from https://sel4.systems/ ; documentation at https://docs.sel4.systems

[^certikos]: Yale FLINT Group. (2026). CertiKOS: A certified kernel. Retrieved 2026-11-27, from https://flint.cs.yale.edu/certikos/

[^compcert]: CompCert. (2026). CompCert. Retrieved 2026-11-27, from https://compcert.org/ ; overview at https://en.wikipedia.org/wiki/CompCert

[^absint-2026]: AbsInt. (2026, March 20). CompCert qualified for ATR 42/72 aircraft. Retrieved 2026-11-27, from https://www.absint.com/releases/260320.htm

[^hacl-star]: Project Everest. (2026). HACL★. Retrieved 2026-11-27, from https://hacl-star.github.io/ ; repository at https://github.com/project-everest/hacl-star

[^project-everest]: Project Everest. (2026). Project Everest. Retrieved 2026-11-27, from https://project-everest.github.io/

[^ironfleet]: Microsoft Research. (2026). IronFleet. Retrieved 2026-11-27, from https://www.microsoft.com/en-us/research/project/ironfleet/

[^fscq]: MIT PDOS. (2026). FSCQ. Retrieved 2026-11-27, from https://github.com/mit-pdos/fscq

[^nasa-pvs]: NASA Langley Formal Methods. (2026). PVS. Retrieved 2026-11-27, from https://shemesh.larc.nasa.gov/fm/pvs/ ; research overview at https://shemesh.larc.nasa.gov/fm/fm-main-research.html

[^pentium]: Wikimedia Foundation. (2026). Pentium FDIV bug. *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Pentium_FDIV_bug

[^ieee754]: Wikimedia Foundation. (2026). IEEE 754-2008 revision. *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/IEEE_754-2008_revision

[^arm-asl]: Arm. (2026). Architectures. Retrieved 2026-11-27, from https://developer.arm.com/architectures

[^do178c]: Wikimedia Foundation. (2026). DO-178C. *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/DO-178C

[^iec61508]: Wikimedia Foundation. (2026). IEC 61508. *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/IEC_61508

[^cc]: Wikimedia Foundation. (2026). Common Criteria. *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Common_Criteria

[^fourcolor]: Wikimedia Foundation. (2026). Four color theorem. *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Four_color_theorem

[^feit-thompson]: Wikimedia Foundation. (2026). Feit–Thompson theorem. *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Feit%E2%80%93Thompson_theorem

[^kepler]: Wikimedia Foundation. (2026). Kepler conjecture. *Wikipedia*. Retrieved 2026-11-27, from https://en.wikipedia.org/wiki/Kepler_conjecture

[^liquid]: Lean Community. (2026). Liquid Tensor Experiment. Retrieved 2026-11-27, from https://leanprover-community.github.io/liquid/

[^sphere-eversion]: Lean Community. (2026). Sphere eversion. Retrieved 2026-11-27, from https://leanprover-community.github.io/sphere-eversion/ ; overview at https://en.wikipedia.org/wiki/Sphere_eversion

[^flt-regular]: Lean Community. (2026). FLT for regular primes. Retrieved 2026-11-27, from https://leanprover-community.github.io/flt-regular/blueprint/

[^pfr]: Tao, T., et al. (2023). Polynomial Freiman-Ruzsa conjecture formalization. Retrieved 2026-11-27, from https://teorth.github.io/pfr/ ; original proof at https://arxiv.org/abs/2311.05762
