# 形式化證明：讓電腦替數學「對答案」的通俗介紹

## 一、什麼是形式化證明？

**形式化證明**（formal proof）又稱**形式推導**，是一種用人工精確定義的符號語言寫成的數學論證：它是一個由有限個「良好形式公式」（well-formed formula）組成的序列，其中每一條要嘛是公理、要嘛是假設、要嘛是由前面幾條依照明確的推論規則推導而來；若最後一條不依賴任何假設，它就是這個形式系統的一條定理[^fp-def]。

用白話說：**形式化證明就是把數學證明翻譯成一台笨電腦也能一步一步檢查的符號串**。一般數學家寫的證明是給人看的，預設讀者懂「顯而易見」的步驟；形式化證明則一個字都不敢省，每一步都要能由規則機械地驗證。

## 二、它和課本上的「證明」差在哪裡？

| 面向 | 傳統數學證明 | 形式化證明 |
| :--- | :--- | :--- |
| 語言 | 自然語言加上數學符號 | 語法嚴格的形式語言 |
| 嚴謹度 | 依賴讀者共同的數學直覺，可跳過「顯然」的步驟 | 每一步都必須寫出來，不能默認任何事 |
| 驗證方式 | 由數學家同行審閱 | 由電腦程式機械檢查 |
| 長度 | 通常幾頁 | 往往長上數十倍到上百倍 |
| 出錯風險 | 可能有細微漏洞而不被發現 | 只要檢查程式正確，就幾乎不會出錯 |

這種「形式證明比非形式證明肥大多少」的倍數，被荷蘭電腦證明先驅 de Bruijn 稱為**de Bruijn 係數**（de Bruijn factor），後人 Freek Wiedijk 進一步以壓縮後的體積來衡量，稱為「本質 de Bruijn 係數」[^db-factor]。換句話說，形式化目前最大的代價就是**冗長與人力**。

值得注意的是：形式化只在「證明」階段比較容易機械化——找出證明的過程仍需要創造力與洞察力；檢查很容易，發現很難。

## 三、歷史脈絡：從萊布尼茲的夢想到 Lean

```mermaid
timeline
    title 形式化證明的幾個關鍵節點
    1646 : 萊布尼茲提出「普遍符號語言」與「推理計算術」的構想
    1879 : 弗雷格《概念文字》建立第一個現代謂詞邏輯系統
    1920s : 希爾伯特提出形式主義綱領
    1931 : 哥德爾不完全性定理顯示該綱領無法全面實現
    1967 : de Bruijn 啟動 AUTOMATH，第一個實用證明檢查器
    1989 : Coq（今 Rocq）問世
    2005 : Gonthier 以 Coq 完整形式化四色定理
    2013 : de Moura 在微軟研究院開始開發 Lean
    2014 : Flyspeck 專案完成克卜勒猜想的形式化
    2021 : 液態張量實驗以 Lean 驗證 Scholze 的研究級定理
```

- **萊布尼茲（1646–1716）**：設想一套「普遍符號語言」（characteristica universalis）與「推理計算術」（calculus ratiocinator），希望爭論時只要坐下來「算一算」就能解決[^leibniz]。
- **弗雷格（1879）**：《概念文字》（Begriffsschrift）建立了第一個現代形式邏輯系統，引入量化符號並清楚區分公理與推論規則[^leibniz]。
- **希爾伯特（1860 年代–1930 年代）**：其「形式主義綱領」想把全部數學放進精確的形式語言，並用有限方法證明系統的一致性[^hilbert]。但 **1931 年哥德爾的不完全性定理**顯示，任何強到足以編碼算術且一致的理論都無法證出自己的相容性，讓該綱領的原始目標無法全面達成；不過「將我們實際使用的大部分數學形式化」仍是可行的[^hilbert]。
- **de Bruijn 與 AUTOMATH（1967）**：荷蘭數學家 Nicolaas Govert de Bruijn 造出第一個實用的證明檢查器 AUTOMATH，率先實用化「證明即程式」（Curry–Howard 對應）與依賴型別的概念[^automath]。
- **Coq／Rocq（1989–）**：由 Thierry Coquand、Gérard Huet 等人在 INRIA 開發，基於歸納構造演算（Calculus of Inductive Constructions），並於 2013 年獲得 ACM 軟體系統獎[^rocq]。
- **Lean（2013–）**：由 Leonardo de Moura 在微軟研究院（後轉至 AWS、Lean FRO）主導開發；Lean 4 於 2021 年發表，絕大部分系統用 Lean 自身重寫，僅核心保留 C++[^lean]。

## 四、幾個打響名號的里程碑

1. **四色定理（2005，Coq/Rocq）**：Georges Gonthier 與 Benjamin Werner 在 Coq 中完成四色定理的完整形式化證明，這是第一個原本高度依賴電腦計算的大型定理被整條搬進證明助理[^fourcolor]。
2. **克卜勒猜想／Flyspeck 專案（2014 完成、2017 發表）**：Thomas Hales 的球堆積證明原本因大量電腦計算只被審稿人認為「99% 確定」，Flyspeck 專案以 HOL Light 與 Isabelle 歷時十餘年完成形式化，約三萬行程式，由 21 位合作者完成[^flyspeck]。
3. **液態張量實驗（2021，Lean）**：Johan Commelin 等人與菲爾茲獎得主 Peter Scholze 合作，用 Lean 驗證了凝態數學中一條研究前沿的關鍵定理，證明形式化工具已能處理當代最尖端的數學[^lte]。
4. **費馬最後定理（2026，Lean 4）**：Anthropic 的研究團隊讓 AI 代理耗時 11 天、產出約 1300 萬行 Lean 程式與約 29,500 條中間定理，完成 Wiles 證明（依 Darmon、Diamond、Taylor 的闡述）的端到端電腦驗證，並由 Kevin Buzzard 檢核、Lean 與比較器確認結論與 Mathlib 的定理敘述一致[^flt]。

## 五、證明助理到底怎麼運作？

現代證明助理（如 Lean、Rocq、Isabelle、HOL Light）的核心是 **Curry–Howard 對應**：**一個命題就是一個型別，而證明的過程就是寫出一個屬於該型別的程式**；程式通過型別檢查，定理就被證明[^proofassistant]。

```mermaid
flowchart TD
    U["使用者：寫下定理與策略（tactics）"] --> E["闡釋器／策略引擎：解析語法、推導型別、把策略展開成證明項"]
    E --> K["可信核心（kernel）：幾千行、可人工審計的程式碼"]
    K --> R{"型別檢查通過？"}
    R -->|是| Q["定理成立"]
    R -->|否| N["證明被拒絕"]
```

關鍵在於**核心很小**：Lean 4 的核心用 C++ 寫成，其餘解析器、闡釋器、巨集展開器都以 Lean 自身實作；只要核心正確，所有被它接受的證明就都可靠[^kernel]。實務上，助理還配備自動化工具（如 Lean 的 `grind`、Rocq 的 `ring` 與 `lia`），把「顯然的部分」自動處理掉，讓人專注在真正有創意的地方[^lean]。

Lean 的社群數學庫 **mathlib** 是最龐大的形式化數學資料庫之一：截至 2027 年初官網統計，已收錄約 14.7 萬條定義、30.2 萬條定理，貢獻者約 772 人[^mathlib]。

## 六、為什麼這年頭大家都在談形式化證明？

- **可靠性**：人類審稿可能漏看細節（Wiles 的證明就曾在發表後被發現關鍵漏洞），機械檢查則能杜絕這類疏漏[^flt]。
- **可累積性**：mathlib 讓底層代數、分析、數論的結果可以被反覆重用，維護成本逐步下降[^mathlib]。
- **AI 的檢驗器**：訓練於 mathlib 的模型已能在 IMO 取得銀牌水準；MiniF2F 等基準收集了 488 道來自 AIME、AMC、IMO 的題目，成為評估神經定理證明器的標準平台[^minif2f][^lean]。
- **Freek Wiedijk 的「100 條定理」清單**：到 2026 年 10 月，僅有 Lean 完成全部 100 條的形式化[^proofassistant]。

## 七、結語

形式化證明不是要取代數學家，而是提供一個**絕對不會被「我覺得這樣差不多」蒙混過去**的最終檢查器。它的代價是冗長：同一條定理，形式證明往往是原證明的數十倍長；但它的回報是確定性——一段通過核心檢查的程式碼，就是在明確公理下無可爭辯的證明。隨著 mathlib 的擴張與 AI 自動形式化的進步，這項十九世紀的哲學夢想，正逐漸成為日常的數學工具。

---

## 參考文獻

[^fp-def]: Formal proof. （無日期）. In *Wikipedia*. 擷取日期 2027-01-01，取自 https://en.wikipedia.org/wiki/Formal_proof

[^db-factor]: De Bruijn factor. （無日期）. In *Wikipedia*. 擷取日期 2027-01-01，取自 https://en.wikipedia.org/wiki/De_Bruijn_factor

[^leibniz]: Formal proof. （無日期）. In *Wikipedia*. 擷取日期 2027-01-01，取自 https://en.wikipedia.org/wiki/Formal_proof

[^hilbert]: Hilbert's program. （無日期）. In *Wikipedia*. 擷取日期 2027-01-01，取自 https://en.wikipedia.org/wiki/Hilbert%27s_program

[^automath]: Automath. （無日期）. In *Wikipedia*. 擷取日期 2027-01-01，取自 https://en.wikipedia.org/wiki/Automath

[^rocq]: Rocq. （無日期）. In *Wikipedia*. 擷取日期 2027-01-01，取自 https://en.wikipedia.org/wiki/Rocq

[^lean]: Lean (proof assistant). （無日期）. In *Wikipedia*. 擷取日期 2027-01-01，取自 https://en.wikipedia.org/wiki/Lean_(proof_assistant)

[^fourcolor]: Gonthier, G. (2008). Formal proof — the four-color theorem. *Notices of the AMS*, *55*(11), 1382–1393. https://www.ams.org/notices/200811/tx081101382p.pdf

[^flyspeck]: Hales, T., Adams, M., Bauer, G., Dang, T. D., Harrison, J., Hoang, L. T., Kaliszyk, C., Magron, V., McLaughlin, S., Nguyen, T. T., Nguyen, T. Q., Nipkow, T., Obua, S., Pleso, J., Rute, J., Solovyev, A., Ta, A. H. T., Tran, T. N., Trieu, T. D., … Zumkeller, R. (2017). A formal proof of the Kepler conjecture. *Forum of Mathematics, Pi*, *5*, e2. https://doi.org/10.1017/fmp.2017.1

[^lte]: Klarreich, E. (2021-07-28). *A computer program confirms a mathematician's proof*. Quanta Magazine. https://www.quantamagazine.org/lean-computer-program-confirms-peter-scholze-proof-20210728/

[^flt]: Anthropic. (2026-09). *Formalizing Fermat's Last Theorem*. https://www.anthropic.com/research/formalizing-fermats-last-theorem

[^proofassistant]: Proof assistant. （無日期）. In *Wikipedia*. 擷取日期 2027-01-01，取自 https://en.wikipedia.org/wiki/Proof_assistant

[^kernel]: Carneiro, M. (2024). *Lean4Lean: Verifying a typechecker for Lean, in Lean*. arXiv. https://arxiv.org/abs/2403.14064

[^mathlib]: Leanprover Community. （無日期）. *Mathlib statistics*. Mathlib. 擷取日期 2027-01-01，取自 https://mathlib.org/mathlib_stats.html

[^minif2f]: Zheng, K., Han, J. M., & Polu, S. (2021). *MiniF2F: A cross-system benchmark for formal Olympiad-level mathematics*. arXiv. https://arxiv.org/abs/2109.00110
