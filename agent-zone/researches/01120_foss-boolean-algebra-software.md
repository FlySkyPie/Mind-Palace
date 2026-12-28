# 複雜布林代數與布林函數計算的自由開源軟體解決方案調查

本報告整理目前（2026 年）可用於處理複雜布林代數（Boolean algebra）與布林函數（Boolean function）的自由開源軟體（Free and Open-Source Software, FOSS）生態，涵蓋符號計算、布林函數操作程式庫、邏輯化簡、SAT/SMT 求解、邏輯合成與模擬驗證等面向。本報告為獨立文件，所有名詞與背景均於文內說明。

---

## 1. 問題背景與分類架構

布林函數是將若干布林變數（0 或 1）映射到布林輸出的函數；對其進行「複雜計算」通常包含以下幾類任務[^bg-01]：

- **表示法轉換**：真值表（truth table）、積之和（Sum-of-Products, SOP）、和之積（Product-of-Sums, POS）、合取／析取正規式（CNF/DNF）、代數正規式（Algebraic Normal Form, ANF）等。
- **化簡（minimization）**：以啟發式方法（Espresso）或精確演算法（Quine–McCluskey）求得較少項數／字面數的等價表示。
- **決策圖表示**：二元決策圖（BDD）、簡約有序二元決策圖（ROBDD）、零抑制 BDD（ZDD）、句子決策圖（SDD），用於等價性檢查、計數與符號操作。
- **可滿足性判定**：布林可滿足性（SAT）與可滿足性模理論（SMT），用於求出一組滿足約束的賦值或證明無解。
- **邏輯合成與驗證**：將布林函數對應到閘級網路，並進行等價性檢查、最優化與模擬。

下圖為本報告的分類架構：

```mermaid
flowchart TD
    A["複雜布林代數／布林函數計算"] --> B["符號計算與表達式操作"]
    A --> C["布林函數表示與操作程式庫"]
    A --> D["邏輯化簡"]
    A --> E["SAT / SMT 求解器"]
    A --> F["邏輯合成與硬體驗證"]
    A --> G["模擬與覆蓋率分析"]

    B --> B1["SymPy"]
    B --> B2["SageMath"]
    B --> B3["Mathics3 / SymEngine"]

    C --> C1["PyEDA"]
    C --> C2["PySAT"]
    C --> C3["dd / PySDD / omega"]

    D --> D1["Espresso（各種分支）"]
    D --> D2["Berkeley ABC"]
    D --> D3["logicmin / minbool"]

    E --> E1["MiniSat / CaDiCaL / Kissat"]
    E --> E2["Z3 / cvc5 / Yices 2 / Bitwuzla"]

    F --> F1["Yosys"]
    F --> F2["Icarus Verilog"]

    G --> G1["Verilator"]
```

---

## 2. 符號計算與布林表達式操作

### 2.1 SymPy

SymPy 是目前最活躍的純 Python 符號計算程式庫，授權為 New BSD[^sympy-01]。其 `sympy.logic` 模組提供完整的布林代數操作[^sympy-02]：

- 布林類別：`And`、`Or`、`Not`、`Xor`、`Nand`、`Nor`、`Xnor`、`Implies`、`Equivalent`、`ITE`（if-then-else／多工器）。
- `SOPform`／`POSform`：由最小項（minterms）與無關項（don't cares）建構 SOP 或 POS，採 Quine–McCluskey 演算法。
- `simplify_logic()`：將布林表達式化簡為最小 SOP 或 POS，預設限制 8 個變數，可用 `force=True` 放寬。
- `to_cnf()`／`to_dnf()`／`to_nnf()`：正規式轉換。
- `ANFform`／`to_anf()`／`anf_coeffs()`：代數正規式（Zhegalkin 多項式）轉換。
- `truth_table()`、`satisfiable()`（可枚舉所有模型）、`bool_map()`（尋找兩表達式的變數對應）、`gateinputcount()`（計算閘輸入數）。

SymPy 適合以 Python 快速操作布林表達式與教學用途；其 Quine–McCluskey 精確化簡預設不適合很大的變數數。

### 2.2 SageMath

SageMath 是整合多種數學軟體的開源電腦代數系統，授權為 GPLv2+[^sage-01]。其 `sage.logic` 模組提供命題邏輯能力[^sage-02]：以字串建構公式（`&`、`|`、`~`、`^`、`->`、`<->`），支援真值表、CNF 轉換（`convert_cnf_table()`、`convert_cnf_recur()`）、可滿足性（`is_satisfiable()`）、恆真／矛盾判定、等價性檢查（`equivalent()`）、邏輯蘊含（`is_consequence()`）與 DIMACS CNF 輸出。

相較於 SymPy，SageMath 的布林模組較偏向命題邏輯教學，未內建 SOP/POS 最小化、ANF 或 Quine–McCluskey 化簡，功能較有限[^sage-02]。

### 2.3 Mathics3 與 SymEngine

- **Mathics3**（`mathics-core`，GPLv3，約 1.2k 星）是開源的 Mathematica／Wolfram Language 核心實作，底層使用 SymPy 作為符號引擎，支援 `BooleanFunction`、`BooleanConvert`、`BooleanMinimize`、`SatisfiableQ`、`TautologyQ` 等 Wolfram 風格布林函數[^mathics-01]。
- **SymEngine**（MIT，約 1.4k 星）是快取的 C++ 符號計算核心，提供 Python 綁定，可與 SymPy 及 SageMath 搭配[^symengine-01]。

此外，Maxima（GPLv2+）與 Yacas（GPLv2）等傳統電腦代數系統亦提供基本的布林代數化簡能力，但生態與功能不如上述活躍[^cas-others]。

---

## 3. 布林函數表示與操作程式庫

### 3.1 PyEDA

PyEDA（BSD-2-Clause，約 344 星）是專門為電子設計自動化（EDA）設計的 Python 布林代數程式庫，提供多種表示法[^pyeda-01][^pyeda-02]：

- **邏輯表達式**（符號布林代數，支援 `~`、`|`、`&`、`^`、`>>` 運算子）。
- **真值表**（三態：0、1、無關項）。
- **ROBDD**（簡約有序二元決策圖），可用於等價性檢查與圖形化。
- **化簡與轉換**：`to_dnf()`、`to_cnf()`、`to_nnf()`、`expand()`（Shannon 展開）、`compose()`、`restrict()`。
- **SAT 求解**：內建回溯求解器與 PicoSAT C 擴充。
- **Espresso 邏輯最小化** C 擴充：`espresso_exprs()` 可同時化簡多個表達式。
- **DIMACS CNF/SAT** 解析與輸出、多維位元向量（`exprvars()`）與高階運算子（`OneHot`、`Majority` 等）。

需注意 PyEDA 作者已聲明不再維護（最後版本 0.28.0，2018 年 12 月），雖仍可從 PyPI 安裝，但可能與較新的 Python 版本有相容性問題[^pyeda-01]。

### 3.2 PySAT（`python-sat`）

PySAT（MIT，約 469 星，PyPI 套件名為 `python-sat`）是 Python 的 SAT 求解工具包[^pysat-01]。它包裝多個原生 SAT 求解器，包括 CaDiCaL、Glucose、Kissat、Lingeling、Maple 系列、MiniSat 等，並提供基數編碼（pairwise、bitwise、sequential counters、sorting networks、totalizer 等）、透過 Pindakaas 的偽布林編碼（BDD、加法器網路、watchdog 等）、Tseitin 子句化與 IPASIR-UP 使用者傳播器支援[^pysat-01]。專案維護活躍，支援 Python 3.9–3.15 並提供 wheel[^pysat-01]。

若任務是「把布林公式轉為 CNF 並求解」，PySAT 是 Python 生態中最完整的整合入口。

### 3.3 決策圖程式庫：dd、PySDD、omega

- **dd**（BSD-3-Clause，約 223 星）提供純 Python BDD 實作（`dd.autoref`／`dd.bdd`），並以 Cython 綁定 CUDD、Sylvan（多核）與 BuDDy；支援 BDD、MDD（多值決策圖）、ZDD、動態變數重排序、量化布林表達式解析（TLA+ 與 Promela 語法）、前像／後像計算、JSON/pickle 匯入匯出與 DOT 圖輸出[^dd-01]。最新穩定版 0.6.0 於 2023 年 12 月發布，維護屬中等[^dd-01]。
- **PySDD**（Apache-2.0，約 76 星）是 UCLA SDD（句子決策圖）C 程式庫的 Python/Cython 封裝，支援 SDD 建構、操作、vtree 管理、加權模型計數與 DOT 視覺化，維護活躍[^pysdd-01]。
- **omega**（BSD-3-Clause，約 54 星）由 Caltech tulip-control 團隊維護，基於 `dd` 的 BDD 實作符號化時序邏輯綜合（GR(1)、Streett(1)、Rabin(1)），並提供最小覆蓋（最小化 DNF）等功能[^omega-01]。

### 3.4 C／C++ 決策圖基礎程式庫

`dd` 所綁定的底層 C 程式庫包括 **CUDD**（Colorado 大學開發的 BDD 套件，含 CUDD、DDDMP 等）、**BuDDy** 與 **Sylvan**（多執行緒平行 BDD）[^dd-01]。若需要 C/C++ 原生高效能 BDD，可直接使用這些底層程式庫；若偏好 Python 介面，則 `dd` 提供了統一封裝。

### 3.5 boolean.py

`boolean.py`（BSD-2-Clause，約 85 星）是輕量且專注的 Python 布林代數程式庫，支援從字串解析表達式、化簡與等價性檢查，並可自訂布林代數定義；API 簡潔，2025 年 4 月發布 v5.0，維護活躍[^booleanpy-01]。其限制是不原生支援 XOR/NAND（可用其他運算模擬）[^booleanpy-01]。

---

## 4. 邏輯化簡工具

### 4.1 Espresso

Espresso 是加州大學柏克萊分校開發的經典啟發式兩階層邏輯最小化器。目前有多個 FOSS 分支[^espresso-01][^espresso-02]：

| 分支 | 星數 | 授權 | 狀態 | 備註 |
| --- | --- | --- | --- | --- |
| `hadipourh/espresso` | ~35 | GPLv3（源自柏克萊程式碼） | 活躍維護 | 將 K&R C 現代化為 ANSI C、消除編譯警告、跨平台（CMake）、支援精確模式 `-Dexact` 與 Nix[^espresso-modern] |
| `chipsalliance/espresso` | ~46 | BSD 風格 | 低活動 | CHIPS Alliance（Linux Foundation）維護，被 Chisel 的 `EspressoMinimizer` 採用[^espresso-chips] |
| `classabbyamp/espresso-logic` | ~175 | MIT | 已封存（2021-09） | 曾是最流行的重打包版本[^espresso-old] |

### 4.2 Berkeley ABC

ABC（約 1.3k 星，柏克萊授權）是工業級邏輯合成與形式驗證系統，由 Alan Mishchenko 維護、持續活躍開發[^abc-01]。功能包括：AIG 重寫、技術映射、SAT 求解、模型檢查、等價性檢查、兩階層最小化（內含 Espresso 指令），並可獨立執行或編譯為靜態程式庫 `libabc.a`，是學術 EDA 研究的實質標準[^abc-01][^abc-02]。

### 4.3 Python／C++ 的 Quine–McCluskey 實作

- **logicmin**（MIT，約 26 星）：純 Python 的 Quine–McCluskey 實作，支援多輸出真值表、無關項與有限狀態機最小化（含 D 正反器合成），可輸出 Verilog 與 VHDL[^logicmin-01]。
- **tpircher-zz/quine-mccluskey**（MIT，約 54 星）：快速 Python 實作，支援 XOR/XNOR 運算子以獲得更精簡結果，但已多年未維護[^qmc-py-01]。
- **madmann91/minbool**（MIT，約 27 星）：C++ header-only 的 Quine–McCluskey 實作，無外部依賴，使用啟發式化簡 implicant 圖表[^minbool-01]。

---

## 5. SAT 與 SMT 求解器

### 5.1 SAT 求解器

SAT 求解器處理命題邏輯（CNF）的可滿足性，是所有布林公式求解的核心引擎：

| 工具 | 星數 | 授權 | 語言 | 特點 |
| --- | --- | --- | --- | --- |
| **MiniSat** | ~1.2k | MIT | C++ | 現代 CDCL 求解器的開創者，精簡且文件良好，適合作為研究基線與嵌入式求解[^minisat-01] |
| **CaDiCaL** | ~664 | MIT | C++ | 活躍維護的 CDCL 求解器，以易讀、可修改著稱，並提供增量 SAT 的 C++ API[^cadical-01] |
| **Kissat** | ~704 | MIT | C | 「keep it simple and clean」的裸機求解器，SAT Competition 2020 主賽道冠軍，速度最佳但增量支援有限[^kissat-01] |

### 5.2 SMT 求解器

SMT 求解器在布林邏輯之上加入位元向量、算術、陣列等理論：

| 工具 | 星數 | 授權 | 語言 | 特點 |
| --- | --- | --- | --- | --- |
| **Z3** | ~13.2k | MIT | C++（多語言綁定） | Microsoft Research 開發，支援位元向量、陣列、未詮釋函數、線性／非線性算術、字串、資料型別、量詞、浮點數等，生態最大[^z3-01] |
| **cvc5** | ~1.4k | BSD-3-Clause | C++（Python／Java 綁定） | 支援廣泛理論與證明產生（proof production），適合形式驗證與研究平台[^cvc5-01] |
| **Yices 2** | ~498 | BSD-3-Clause | C（多語言綁定） | SRI International 開發，輕量且快速，尤其擅長位元向量與算術[^yices-01] |
| **Bitwuzla** | ~435 | MIT | C++（C／Python API） | Boolector 的後繼者，支援位元向量、浮點數、陣列與未詮釋函數，CAV 2023 發表[^bitwuzla-01] |
| **Boolector** | ~361 | MIT | C（C／Python API） | 專長位元向量與陣列；已於 2024-08-23 封存，由 Bitwuzla 接替[^boolector-01] |

---

## 6. 邏輯合成與硬體驗證

### 6.1 Yosys

Yosys（ISC 授權，約 5.0k 星）是開源的 RTL 邏輯合成框架，以 C++ 撰寫，支援 Verilog-2005 與（透過 sv-elab、slang）SystemVerilog[^yosys-01]。其布林函數相關能力包括[^yosys-02][^yosys-03][^yosys-04]：

- **`abc`／`abc9` 指令**：將組合邏輯交給 Berkeley ABC 進行多階層最佳化與技術映射（`abc9` 支援一般化延遲模型）。
- **`sat` 指令**：在電路上直接解 SAT，支援時序問題（`-seq N`）與時序歸納證明（`-tempinduct`），可輸出 DIMACS CNF。
- **`opt` 系列**：常數傳遞（`opt_expr`）、多工器樹最佳化（`opt_muxtree`）、減少邏輯（`opt_reduce`）、資源共享（`opt_merge`）等。
- **`equiv` 系列**：等價性檢查（`equiv_make`、`equiv_simple`、`equiv_induct`、`equiv_opt`、`equiv_status` 等）。

### 6.2 Icarus Verilog 與 Verilator

- **Icarus Verilog**（GPL-2.0，約 3.8k 星）是 Verilog／部分 SystemVerilog 的編譯器與模擬器，提供 basic 最佳化（常數傳遞、組合邏輯化簡、死碼消除），可作為布林函數實作的模擬驗證後端，但不具備 SAT、等價性檢查或 ABC 整合[^iverilog-01]。
- **Verilator**（LGPL-3.0 或 Artistic-2.0 雙授權，約 4.2k 星）是將 HDL 編譯為最佳化 C++／SystemC 的高速模擬器；其 `--coverage`／`--coverage-expr` 可針對表達式的每個布林真值表可能性做覆蓋率分析，並可輸出設計的 JSON 表示供外部工具分析，但本身不含合成或等價性檢查[^verilator-01]。

---

## 7. 依使用情境的選擇建議

```mermaid
flowchart LR
    Q["你要做什麼？"] --> A["Python 快速操作布林表達式"]
    Q --> B["把布林公式轉為 CNF 求解"]
    Q --> C["兩階層邏輯最小化（SOP/POS）"]
    Q --> D["多階層邏輯合成與等價性檢查"]
    Q --> E["含有位元向量／算術的約束求解"]
    Q --> F["符號化模型檢查或計數（BDD/SDD）"]

    A --> A1["SymPy（活躍）或 PyEDA（功能最完整但停止維護）"]
    B --> B1["PySAT（包裝 CaDiCaL/Kissat 等）"]
    C --> C1["Espresso（hadipourh 分支）或 logicmin"]
    D --> D1["Berkeley ABC + Yosys"]
    E --> E1["Z3（生態最大）或 cvc5 / Bitwuzla"]
    F --> F1["dd（含 CUDD/Sylvan/BuDDy 綁定）或 PySDD"]
```

| 需求 | 推薦首選 | 備選 |
| --- | --- | --- |
| Python 符號布林代數與化簡 | SymPy | PyEDA（注意已停止維護） |
| 布林公式 SAT 求解 | PySAT | MiniSat／CaDiCaL／Kissat 原生執行檔 |
| 精確 SOP/POS 最小化（小規模） | SymPy `SOPform`／`logicmin` | minbool、Quine–McCluskey 實作 |
| 大規模啟發式兩階層化簡 | Espresso（`hadipourh/espresso`） | ABC 內建 `espresso` |
| 多階層邏輯合成與等價性驗證 | Berkeley ABC、Yosys | Icarus Verilog（僅模擬驗證） |
| 含理論的約束求解 | Z3 | cvc5、Yices 2、Bitwuzla |
| 決策圖（BDD/ZDD/SDD）符號操作 | dd | PySDD、omega（基於 dd） |
| Wolfram 風格布林函數語法 | Mathics3 | SymEngine（符號核心） |

---

## 8. 來源評估與限制

- **星數與維護狀態**：本報告所引用的 GitHub 星數為擷取日期（2026-12-25）之快照，會隨時間變動；各專案授權與活躍度以官方倉庫為準。
- **專案活躍度差異**：PyEDA 功能最完整但已停止維護[^pyeda-01]；Boolector 已封存[^boolector-01]；`classabbyamp/espresso-logic` 已封存[^espresso-old]，新專案宜優先評估 `hadipourh/espresso`、`chipsalliance/espresso` 或 ABC[^espresso-modern][^espresso-chips][^abc-01]。
- **低星數專案**：`logicmin`、`minbool`、`quine-mccluskey` 等 Quine–McCluskey 實作星數偏低，但其領域（精確布林化簡）本身即屬小眾，若需要精確演算法仍具參考價值，建議評估程式碼品質與測試覆蓋後再採用。
- **功能範圍限制**：SageMath 的邏輯模組偏命題邏輯教學用途，缺少 SOP/POS 最小化與 ANF 支援[^sage-02]；Icarus Verilog 與 Verilator 僅提供模擬與覆蓋率分析，不具備合成或等價性檢查能力[^iverilog-01][^verilator-01]。

---

## 參考文獻

[^bg-01]: 本段為布林代數與布林函數計算任務的一般性分類整理，係綜合本報告所引用之各工具官方文件與維基百科條目歸納而成；各任務對應工具見後續章節與註腳。

[^sympy-01]: SymPy Development Team. (2026). *SymPy* (Version 1.14.0) [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/sympy/sympy

[^sympy-02]: SymPy Development Team. (n.d.). *Logic — SymPy documentation*. Retrieved 2026-12-25, from https://docs.sympy.org/latest/modules/logic.html

[^sage-01]: SageMath Developers. (2026). *SageMath* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/sagemath/sage

[^sage-02]: SageMath Developers. (n.d.). *Logic — SageMath documentation*. Retrieved 2026-12-25, from https://doc.sagemath.org/html/en/reference/logic/index.html

[^mathics-01]: Mathics3 Contributors. (2026). *Mathics3: mathics-core* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/Mathics3/mathics-core

[^symengine-01]: SymEngine Contributors. (2026). *SymEngine* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/symengine/symengine

[^cas-others]: Yacas Contributors. (2026). *Yacas* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/grzegorzmazur/yacas ; Maxima Contributors. (n.d.). *Maxima, a Computer Algebra System* [Computer software]. SourceForge. Retrieved 2026-12-25, from https://sourceforge.net/projects/maxima/

[^pyeda-01]: Drake, C. (n.d.). *PyEDA* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/cjdrake/pyeda

[^pyeda-02]: Drake, C. (n.d.). *Python EDA Documentation*. Retrieved 2026-12-25, from https://pyeda.readthedocs.io/en/latest/

[^pysat-01]: PySAT Developers. (n.d.). *PySAT: SAT in Python* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/pysathq/pysat

[^dd-01]: Tulip Control Developers. (n.d.). *dd: Binary Decision Diagrams in Python* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/tulip-control/dd

[^pysdd-01]: Meert, W., & Choi, A. (n.d.). *PySDD: Python Sentential Decision Diagrams* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/ML-KULeuven/PySDD

[^omega-01]: Tulip Control Developers. (n.d.). *omega: Symbolic synthesis for temporal logic* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/tulip-control/omega

[^booleanpy-01]: Projdev. (n.d.). *boolean.py: A Python library for boolean algebra* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/bastikr/boolean.py

[^espresso-01]: Wikipedia contributors. (n.d.). *Espresso heuristic logic minimizer*. In *Wikipedia*. Retrieved 2026-12-25, from https://en.wikipedia.org/wiki/Espresso_heuristic_logic_minimizer

[^espresso-02]: Hadipour, H. (n.d.). *logic-minimization: A collection of off-the-shelf logic minimization programs* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/hadipourh/logic-minimization

[^espresso-modern]: Hadipour, H. (n.d.). *espresso: A modernized Espresso logic minimizer* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/hadipourh/espresso

[^espresso-chips]: CHIPS Alliance. (n.d.). *espresso* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/chipsalliance/espresso

[^espresso-old]: Classabbyamp. (n.d.). *espresso-logic* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/classabbyamp/espresso-logic

[^abc-01]: Mishchenko, A., et al. (n.d.). *Berkeley ABC: A System for Sequential Synthesis and Verification* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/berkeley-abc/abc

[^abc-02]: YosysHQ. (n.d.). *ABC — Yosys documentation*. Retrieved 2026-12-25, from https://yosyshq.readthedocs.io/projects/yosys/en/stable/using_yosys/synthesis/abc.html

[^logicmin-01]: Dreylago. (n.d.). *logicmin: A Python Quine–McCluskey logic minimizer* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/dreylago/logicmin

[^qmc-py-01]: Tpircher. (n.d.). *quine-mccluskey* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/tpircher-zz/quine-mccluskey

[^minbool-01]: Madmann91. (n.d.). *minbool: A header-only C++ Quine–McCluskey logic minimizer* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/madmann91/minbool

[^minisat-01]: Eén, N., & Sörensson, N. (n.d.). *MiniSat* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/niklasso/minisat

[^cadical-01]: Biere, A., et al. (n.d.). *CaDiCaL* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/arminbiere/cadical

[^kissat-01]: Biere, A., et al. (n.d.). *Kissat* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/arminbiere/kissat

[^z3-01]: Microsoft Research. (n.d.). *Z3: The Z3 Theorem Prover* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/Z3Prover/z3

[^cvc5-01]: cvc5 Developers. (n.d.). *cvc5* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/cvc5/cvc5

[^yices-01]: SRI International. (n.d.). *Yices 2* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/SRI-CSL/yices2

[^bitwuzla-01]: Niemetz, A., & Preiner, M. (n.d.). *Bitwuzla* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/bitwuzla/bitwuzla

[^boolector-01]: Niemetz, A., Preiner, M., & Biere, A. (n.d.). *Boolector* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/Boolector/boolector

[^yosys-01]: YosysHQ. (n.d.). *Yosys Open SYnthesis Suite* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/YosysHQ/yosys

[^yosys-02]: YosysHQ. (n.d.). *sat — Yosys documentation*. Retrieved 2026-12-25, from https://yosys.readthedocs.io/en/0.40/cmd/sat.html

[^yosys-03]: YosysHQ. (n.d.). *equiv — Yosys documentation*. Retrieved 2026-12-25, from https://yosyshq.readthedocs.io/projects/yosys/en/stable/cmd/index_passes_equiv.html

[^yosys-04]: YosysHQ. (n.d.). *Optimize — Yosys documentation*. Retrieved 2026-12-25, from https://blog.eowyn.net/yosys/CHAPTER_Optimize.html

[^iverilog-01]: Icarus Verilog Developers. (n.d.). *Icarus Verilog* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/steveicarus/iverilog

[^verilator-01]: Verilator Developers. (n.d.). *Verilator* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/verilator/verilator
