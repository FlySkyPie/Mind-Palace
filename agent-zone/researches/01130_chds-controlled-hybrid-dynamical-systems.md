# CHDS（Controlled Hybrid Dynamical Systems）調查報告

## 摘要

「CHDS」若指 **Controlled Hybrid Dynamical Systems（受控混合動力系統）**，在目前的控制理論與混合系統文獻中**並不是一個既有、標準化的專有名詞或縮寫**。經由 arXiv、CrossRef、Springer、IEEE Xplore 與網頁搜尋交叉查證，沒有任何已發表論文、專書或技術報告將大寫縮寫「CHDS」定義為 Controlled Hybrid Dynamical Systems[^nosuch][^nosuch2]。

文獻中實際存在的相關概念有三個，容易與本詞混淆：

1. **Hybrid Dynamical Systems（HDS，混合動力系統）**——以及「對其進行控制」（Control of Hybrid Dynamical Systems）的標準說法，屬 Goebel–Sanfelice–Teel（GST）框架。
2. **cHDS（保守混合動力系統，conservative hybrid dynamical systems）**——小寫 c 的縮寫，定義於 Raff 與 Remy（2025）的論文，語意完全不同[^chds]。
3. **Hybrid Automata（混合自動機）**——電腦科學端的驗證導向形式化模型[^ha]。

以下分別說明。

---

## 1. 術語考據：為什麼 CHDS 不是標準名詞

### 1.1 搜尋結果

以精確片語「controlled hybrid dynamical systems」對 CrossRef、arXiv 與網頁搜尋，**沒有**任何條目把 CHDS 作為縮寫定義。相關但不同的片語包括：

- 「Hybrid dynamical systems with controlled discrete transitions」（Bentsman、Miller、Rubinovich 與 Zheng，2007，*Nonlinear Analysis: Hybrid Systems*）——標題使用「controlled discrete transitions」，但未定義 CHDS[^bentsman]。
- 「Model Predictive Control of Hybrid Dynamical Systems」（Sanfelice 與 Altin，2026，*IEEE Transactions on Automatic Control*）——使用動名詞「controlling hybrid dynamical systems」，而非名詞片語「controlled hybrid dynamical systems」[^mpc]。

### 1.2 語言習慣

控制理論的文獻習慣以「Control of Hybrid Dynamical Systems」或「Feedback Control of Hybrid Dynamical Systems」表達「針對混合系統設計控制器」這件事[^encyc][^book2021]，而非把系統本身形容為「controlled」。因此即使概念存在，「CHDS」這個縮寫也未被社群採用。

> 注意：以上為**否定性結論**。網路搜尋無法窮盡所有非公開或非英語文獻；若 CHDS 出自特定課程講義、專案內部文件或非英語來源，仍可能未被索引。

---

## 2. 該概念實際所指：受控的混合動力系統

若提問者想了解的是「帶控制輸入的混合動力系統」，其標準理論框架如下。

### 2.1 混合方程（hybrid equations）

GST 框架以「混合方程」描述系統[^book2012]：

$$
\dot{x} \in F(x, u), \quad (x, u) \in C
$$
$$
x^+ \in G(x, u), \quad (x, u) \in D
$$

其中 $x$ 為狀態、$u$ 為控制輸入；$F$ 與 $G$ 為（可為集值）流映射與跳躍映射；$C$ 與 $D$ 為流集與跳躍集。加入 $u$ 後，控制輸入可同時影響**連續演化**與**離散跳躍**——這正是「受控」混合系統的特性。

### 2.2 概念關係圖

```mermaid
flowchart TD
    HDS["Hybrid Dynamical Systems (HDS)<br/>混合動力系統"]
    HDS --> GST["Goebel–Sanfelice–Teel 框架<br/>hybrid equations (flow/jump)"]
    HDS --> HA["Hybrid Automata 混合自動機<br/>Alur–Henzinger"]
    HDS --> cHDS["cHDS 保守混合動力系統<br/>Raff & Remy (2025)"]
    GST --> CTRL["Control of HDS / Feedback Control<br/>（俗稱的『受控混合動力系統』）"]
    GST --> MPC["Model Predictive Control of HDS<br/>Sanfelice & Altin (2026)"]
    HA --> VERIF["模型檢驗與可達性驗證"]
    CTRL --> APP["機器人、航太、電力、CPS 應用"]
    MPC --> APP
```

### 2.3 主要學者與代表文獻

| 學者 | 機構 | 主要貢獻 |
|---|---|---|
| Ricardo G. Sanfelice | 加州大學聖塔克魯茲分校（UCSC） | 混合回授控制、混合 MPC、GST 框架共同作者 |
| Andrew R. Teel | 加州大學聖塔芭芭拉分校（UCSB） | 混合內含（hybrid inclusions）、強健穩定性 |
| Rafal Goebel | 芝加哥洛約拉大學 | 混合系統 Lyapunov 理論、專書共同作者 |

代表性出版品：

- Goebel、Sanfelice 與 Teel（2012），*Hybrid Dynamical Systems: Modeling, Stability, and Robustness*，普林斯頓大學出版社——本領域的奠基專書[^book2012]。
- Sanfelice（2021），*Hybrid Feedback Control*，普林斯頓大學出版社——受控混合系統的系統化處理，涵蓋事件觸發控制、監督控制、CLF 控制、時序邏輯等[^book2021]。
- Goebel、Sanfelice 與 Teel（2009），〈Hybrid dynamical systems: Robust stability and control〉，*IEEE Control Systems Magazine*，29(2)，28–93[^mag]。
- Sanfelice 與 Altin（2026），〈Model Predictive Control of Hybrid Dynamical Systems〉，*IEEE Transactions on Automatic Control*，71(8)，5112–5127[^mpc]。
- Sanfelice，〈Feedback Control of Hybrid Dynamical Systems〉，收錄於 *Encyclopedia of Systems and Control*[^encyc]。

### 2.4 與混合自動機（Hybrid Automata）的差異

| 面向 | GST 混合方程 | Hybrid Automata |
|---|---|---|
| 起源 | 控制理論 | 電腦科學 / 形式化方法 |
| 核心目的 | 控制器**設計**（穩定性、強健性） | 系統**驗證**（模型檢驗、可達性） |
| 代表文獻 | Goebel 等（2012） | Henzinger（1996）[^henzinger] |
| 可判定性 | 分析導向 | 多數可達性問題不可判定[^undecidable] |

---

## 3. 容易混淆的 cHDS（保守混合動力系統）

小寫 **cHDS** 是文獻中唯一有正式定義的近似縮寫，指 **conservative hybrid dynamical systems**（保守混合動力系統），由 Raff 與 Remy 在《Nonlinear Dynamics》提出[^chds]：

- 定義核心：系統存在「混合第一積分」（hybrid first integral），用於週期軌跡的延續分析。
- 應用：具脈衝動力學的機械系統。
- 與「受控」無關：「conservative」指守恆性質，不是控制。

---

## 4. 其他可能的 CHDS 展開

在無法確認提問語境的情況下，CHDS 在其他領域最常見的展開是 **Congenital Heart Disease(s)（先天性心臟病）** 的醫學用法，與控制理論無關。

---

## 5. 結論

- **術語層面**：大寫 CHDS 並非控制理論公認縮寫；正確說法是「Control of Hybrid Dynamical Systems」或「Hybrid Feedback Control」。
- **概念層面**：所謂「受控混合動力系統」即帶控制輸入的混合動力系統，其標準模型為 GST 混合方程（flow/jump maps 加上輸入 $u$），主流方法包括混合回授控制與混合模型預測控制。
- **最接近的正式縮寫**：小寫 **cHDS＝conservative hybrid dynamical systems**，語意不同，勿混用。

---

## 註腳

[^nosuch]: 以 CrossRef API 查詢精確片語「controlled hybrid dynamical systems」未獲任何相符的縮寫定義條目；arXiv 與網頁搜尋同樣查無。此為否定性搜尋結果，搜尋日期 2027-01-01。
[^nosuch2]: 同一結論亦見於對 arXiv、Springer 與 IEEE Xplore 的交叉搜尋；未發現任何論文以 CHDS 表示 Controlled Hybrid Dynamical Systems。搜尋日期 2027-01-01。
[^chds]: Raff, M., & Remy, C. D. (2025). Continuation of periodic orbits in conservative hybrid dynamical systems and its application to mechanical systems with impulsive dynamics. *Nonlinear Dynamics*. https://doi.org/10.1007/s11071-024-10565-3
[^bentsman]: Bentsman, J., Miller, B. M., Rubinovich, E. Y., & Zheng, K. (2007). Hybrid dynamical systems with controlled discrete transitions. *Nonlinear Analysis: Hybrid Systems*, *1*(4), 466–481. https://doi.org/10.1016/j.nahs.2006.09.004
[^mpc]: Sanfelice, R. G., & Altin, B. (2026). Model predictive control of hybrid dynamical systems. *IEEE Transactions on Automatic Control*, *71*(8), 5112–5127. https://arxiv.org/abs/2604.21989
[^encyc]: Sanfelice, R. G. (2015). Feedback control of hybrid dynamical systems. In *Encyclopedia of Systems and Control*. Springer. https://doi.org/10.1007/978-1-4471-5102-9_7-1
[^book2021]: Sanfelice, R. G. (2021). *Hybrid feedback control*. Princeton University Press. https://press.princeton.edu/books/hardcover/9780691180229/hybrid-feedback-control
[^book2012]: Goebel, R., Sanfelice, R. G., & Teel, A. R. (2012). *Hybrid dynamical systems: Modeling, stability, and robustness*. Princeton University Press. https://press.princeton.edu/books/hardcover/9780691152966/hybrid-dynamical-systems
[^mag]: Goebel, R., Sanfelice, R. G., & Teel, A. R. (2009). Hybrid dynamical systems: Robust stability and control. *IEEE Control Systems Magazine*, *29*(2), 28–93. https://doi.org/10.1109/MCS.2008.931718
[^henzinger]: Henzinger, T. A. (1996). The theory of hybrid automata. In *Proceedings of the 11th Annual IEEE Symposium on Logic in Computer Science* (pp. 278–292). https://doi.org/10.1109/LICS.1996.561342
[^undecidable]: Henzinger, T. A., Kopke, P. W., Puri, A., & Varaiya, P. (1998). What's decidable about hybrid automata? *Journal of Computer and System Sciences*, *57*(1), 94–124. https://doi.org/10.1006/jcss.1998.1581
[^ha]: Wikipedia. (n.d.). *Hybrid automaton*. Retrieved 2027-01-01, from https://en.wikipedia.org/wiki/Hybrid_automaton
