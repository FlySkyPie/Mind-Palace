# 形式化證明之後：軟體實務如何確保實作符合「被證明過的那個版本」

## 0. 問題的起點

形式化驗證（formal verification）聽起來像是「用電腦做數學證明」，而它確實是在處理數學領域的問題：證明某個**模型**（model）具備某種性質。但軟體開發實務關心的是另一件事：手上的**執行檔**（executable）到底是不是那個被證明過的模型？如果形式化證明的對象是「規格」，那麼誰來保證「程式碼」等於「規格」？這個落差（gap）不是學術枝節，而是所有形式化方法的成敗關鍵[^gap]。

**通俗比喻**：證明「這張建築設計圖在力學上絕對安全」，並不等於「這棟蓋好的房子就是那張圖」。要嘛你逐道工序監督施工，要嘛你在完工後重新量測建築物並驗算一次，要嘛你要求施工者每做一步都附上可檢查的計算書。軟體業界對應的正是這三種策略。

本文整理實務上真正被使用的作法，並說明每一種作法「把信任放在哪裡」。

## 1. 先看清「證明鏈」：從規格到矽晶片之間有幾層

任何「我證明了我的程式正確」的說法，都必須指出它證到哪一層。以目前最完整的案例（seL4 微核心）為例，證明鏈是階梯狀的[^sel4proofs]：

```mermaid
flowchart TD
    A["抽象規格<br/>（數學描述：這個系統該做什麼）"] -->|"精煉證明 Step 1"| B["可執行規格<br/>（monadic specification，仍是 HOL 裡的數學物件）"]
    B -->|"C 精煉證明 Step 2<br/>（C 解析器 + AutoCorres）"| C["C 原始碼"]
    C -->|"二元驗證<br/>（反編譯器 + 翻譯器 + SMT 求解器）"| D["機器碼"]
    D -->|"假設：硬體照 ISA 手冊執行"| E["實際硬體"]
```

每一條箭頭都是一個「精煉」（refinement）關係：下層的每一種可觀察行為，都必須是上層規格允許的行為[^refinement]。鏈條上任何一層沒有被覆蓋，那個縫隙就是信任缺口。

**通俗比喻**：這像翻譯一本書。抽象規格是原文，可執行規格是第一版譯稿，C 程式是第二版譯稿，機器碼是最終排版印刷本。形式化證明只證明「第一版譯稿忠於原文」以及「第二版譯稿忠於第一版」，並不自動證明「印刷本沒有被排版工人改動」。

## 2. 作法一：把編譯器也一起證明（CompCert）

最直觀的堵漏方法，是把「高階語言 → 機器碼」這一段也納入證明。CompCert 是一套經過機器 checked 證明的 C 編譯器，其核心定理是**語意保存**（semantic preservation）：

> 對任何原始程式 S 與編譯器產出的程式碼 C，若編譯器對 S 執行的結果是 C 且沒有回報編譯錯誤，則 C 的所有可觀察行為，都是 S 所允許行為的「改良」（improvement）[^compcert]。

CompCert 用 Rocq/Coq 證明助理寫成，把編譯流程切成 8 個中介語言與 15 個編譯階段，每個階段各自證明一條「鎖步模擬」（lock-step simulation）關係，再用組合方式串成整體定理[^compcert]。它的意義在於：**編譯器不再是信任基礎的一部分**（在受證明覆蓋的範圍內）。

但要注意它「沒有」證明什麼：

- 可觀察行為**不包含**執行時間與記憶體消耗[^compcert]。
- 若原始程式有未定義行為（undefined behavior），定理只保證產出的程式碼「不比原本差」。
- **前置處理器（cpp）、組譯器、連結器、作業系統、標準函式庫、硬體**全部仍在信任基礎內；前端有大約 10% 的 elaboration 未被證明[^compcert]。

**通俗比喻**：你訓練出一位“絕對不會翻錯”的翻譯員，但送去印刷廠、裝訂廠、快遞公司的那些環節，仍然可能出錯。

## 3. 作法二：不證明編譯器，改成每次翻譯後當場驗算（translation validation）

如果不想（或不可能）重寫整個編譯器，還有另一條路：**每次編譯完，就對「這一次」的輸入與輸出做等價性檢查**。這個想法由 Pnueli、Siegel、Singerman 於 1998 年提出，稱為翻譯驗證（translation validation）[^tv1998]。

它與「驗證編譯器本身」的差別是關鍵：

| | 驗證編譯器（CompCert） | 翻譯驗證（Alive2 等） |
|---|---|---|
| 證明對象 | 編譯器對**所有**輸入都正確 | **單一次**編譯的輸出正確 |
| 成本 | 極高，需要重建編譯器 | 較低，可掛在現有編譯器旁 |
| 對編譯器改版的容錯 | 改版就要重證 | 改版後重跑驗證器即可 |
| 失敗模式 | 編譯器 bug 不會被發現（證明裡已排除） | 找得到 bug，但只保證「找到的那一次」 |

seL4 的**二元驗證**（binary verification）就是這個思路的工業級實例：它用一個受證明的反編譯器把機器碼抬升到共同中介語言，用受證明的翻譯器把 C 抬升到同一個中介語言，再用 SMT 求解器（Z3、SONOLAR）驗證兩邊等價[^sel4binary]。成功之後，**編譯器就從信任基礎中被移除**[^sel4assumptions]。目前支援 ARM AArch32 與 RISC-V 64，AArch64 與 x64 尚未完成[^sel4config]。

在一般編譯器生態中，LLVM 的 **Alive2** 是最知名的翻譯驗證工具（PLDI 2021）：它以有界（bounded）方式展開迴圈，用 Z3 檢查最佳化前後的 IR 是否構成精煉關係，因此「可能漏抓 bug，但不會誤報」[^alive2]。GCC 也有對應的翻譯驗證外掛（pysmtgcc），並已找出多個 GCC 的錯誤編譯案例[^pysmtgcc]。Necula 更早（PLDI 2000）就為 GCC 做過同類工具，並隔離出 GCC 2.7.2.2 的已知 bug[^necula2000]。

**通俗比喻**：與其找一位保證不犯錯的翻譯員，不如每次都請另一位校對員當場比對原文和譯稿；校對員也可能漏看，但至少它會抓到大部分的錯，而且可以一直換新的編譯器。

## 4. 作法三：讓程式自己帶著證明（proof-carrying code）

如果連「檢查」都不想信任中央權威，可以反過來：要求程式作者把證明附在程式碼旁邊。這就是**證明攜帶程式碼**（proof-carrying code, PCC），由 Necula 與 Lee 於 1996 年提出[^pcc]。

流程是這樣的：

```mermaid
flowchart LR
    P["程式生產者<br/>（可用任意工具、定理證明器）"] -->|"產出 機器碼 + 證明"| T["程式碼＋證明包"]
    T --> C["消費端：小型證明檢查器<br/>（信任基礎，刻意寫得極小）"]
    C -->|"通過"| R["直接執行，不需執行期檢查"]
    C -->|"不通過"| X["拒絕載入"]
```

它的不對稱性正是賣點：**產生證明的成本可以很高，但檢查證明的成本很低**；而且生產者端的編譯器、定理證明器都可以不信任——它們出錯只會導致對方拒收，不會導致錯誤接受[^pcc]。不過 PCC 保證的是**安全性質**（例如記憶體不會越界），不是功能正確性[^pcc]。

**通俗比喻**：海關不檢查你行李裡的每一件物品是怎麼做的，只要你的報關證明能通過一個簡單、公開、可審計的驗算程序，就放行。

## 5. 作法四：從規格「推導」出程式，而不是寫完再比對（refinement）

最徹底的堵漏方式是讓實作不是「另外寫的」，而是由規格**逐步轉換**而來。這種稱為程式精煉（program refinement）：每一步轉換都被要求保持規格性質，最後得到的具體程式就自動滿足原規格[^refinement]。

- **資料精煉**：把抽象的集合換成可實作的陣列，並證明兩者行為等價。
- **操作精煉**：把抽象的操作規格換成具體程序。
- 工業實例：B-Method 被 Alstom、Siemens 用於鐵路號誌系統；seL4 的 C 精煉證明本身就是「抽象規格的可執行版本」與「C 實作」之間的模擬關係[^refinement]。
- 工具會提供 C 解析器、AutoCorres（把低階 C 語意抬升為 HOL 函式的自動化程度），以及精煉框架，讓證明是逐函式建立的[^sel4proofs]。

**通俗比喻**：不是先畫好圖、再叫工人自由發揮蓋房子，而是要求每改一次設計圖就當場驗算一次，最後的施工圖本身就是被證明過的那張圖的延伸。

## 6. 作法五：在規格與實作之間架設「測試與監控」的網子

以上都是把「規格→實作」變成證明；實務上更常見（也更便宜）的是各種檢查手段。它們的共同點是：**不能證明沒有 bug，但可以抓出 bug**。

| 手法 | 它做什麼 | 相對規格的關係 |
|---|---|---|
| **模型化測試**（MBT） | 從規格模型（狀態機、Z/Alloy、代數規格）自動產生測試案例去跑實作[^mbt] | 規格是產測資的來源；需再處理抽象到具體的對應問題 |
| **符合性測試**（conformance testing） | 依標準規格檢查實作是否忠實，常用於協定、編譯器、認證情境[^conformance] | 規格是判準，需定義「實作符合規格」的精確關係（如 ioco） |
| **基於性質的測試**（PBT） | 把規格條款寫成可執行性質，隨機產生大量輸入，找到反例就縮小成最小案例[^pbt] | 性質來自規格；通過只代表「沒找到反例」，不是證明 |
| **執行期驗證**（runtime verification） | 從形式規格合成監視器，在程式跑的時候即時檢查[^rv] | 在生產環境中也許能抓出部署現場的違規 |
| **差分測試**（differential testing） | 把同一輸入丟給多個依同一規格實作的程式，比對輸出[^difftest] | 規格是隱含的仲裁者；差異即嫌疑 |

基於性質的測試（QuickCheck 1999、Hypothesis、PropEr）特別值得一提：它把形式規格「變成可以執行的斷言」，是規格與實作之間最輕量的橋樑[^pbt]。但它的限制同樣清楚：**通過的測試是一次失敗的反例搜尋，不是一個證明**[^pbt]。

**通俗比喻**：施工完後找驗屋師傅做抽檢、做耐震試驗、找另一家廠商做對照估價——都很有效，但你永遠不能宣稱「所以這棟房子在所有地震下都安全」。

## 7. 無論怎麼做，都還會剩下來的假設（信任基礎）

任何驗證方案都有一份「未證明的清單」。以 seL4 為例，官方明確列出以下假設[^sel4assumptions]：

- **組合語言膠水碼**：約 340 行 ARM 組語（進入/離開核心、直接硬體存取），未涵蓋在 C 語意內。
- **開機碼**：約 1,200 行；證明只覆蓋開機完成後的運作。
- **硬體**：假設處理器照 ISA 手冊正確執行、未被竄改、在正常條件下運作。
- **硬體管理**：快取一致性、TLB 管理由組語實作，證明假設它們不影響核心行為。
- **DMA**：假設 CPU 與 MMU 是唯一直接存取記憶體的裝置；DMA 周邊必須不惡意破壞核心記憶體。
- **資訊側通道**：機密性證明假設硬體模型捕捉了所有相關資訊通道；**時序通道未被涵蓋**。
- **證明工具本身**：假設 Isabelle/HOL 的公理一致且其檢查程序正確；二元驗證用的 SMT 求解器（Z3、SONOLAR）保證等級不如 Isabelle/HOL。
- **二元驗證工具鏈**：受證明的反編譯器／翻譯器與 SMT 求解器的組合，仍是信任的一環。

CompCert 的信任基礎同樣存在：前置處理器、組譯器、連結器、作業系統、標準函式庫、硬體，以及 Coq 核心與 OCaml 執行期[^compcert]。此外還有一個更根本的問題：**規格本身是否寫對了**——形式規格只描述「該做什麼」，而它是否正確捕捉了真實世界的需求，無法用形式證明回答[^gap]。

**通俗比喻**：所有的驗證都在說「如果這些器材、這張圖、這種地質條件都如假設，那麼這棟房子安全」。世界不會因為你證明了就照你的假設運作。

## 8. 實務上該怎麼組合

把上述內容整理成一份決策地圖：

```mermaid
flowchart TD
    Q["我有一個被形式化證明的規格"] --> A{"想證明到哪一層？"}
    A -->|"只到模型/演算法"| B["用精煉或模型化測試<br/>建立實作與規格的對應"]
    A -->|"到原始碼"| C["精煉證明（如 seL4 C 精煉）<br/>或驗證過的編譯器（CompCert）"]
    A -->|"到機器碼"| D{"能否重建工具鏈？"}
    D -->|"能"| E["驗證過的編譯器<br/>（CompCert）"]
    D -->|"不能"| F["翻譯驗證／二元驗證<br/>（Alive2、seL4 binary verification）"]
    B --> G["再補上 PBT、符合性測試、<br/>執行期驗證、差分測試"]
    C --> G
    E --> H["清點剩餘信任基礎：<br/>硬體、開機碼、組語、DMA、規格正確性"]
    F --> H
    G --> H
```

實務建議可以歸納成四句話：

1. **說清楚證到哪一層**。「我證明了規格」和「我證明了執行檔」是兩件完全不同強度的事。
2. **優先用翻譯驗證**。它對現有工具鏈侵入最小，回報高（Alive2、pysmtgcc 都證明了這點）[^alive2][^pysmtgcc]。
3. **把剩餘信任基礎寫下來**。像 seL4 那樣明列假設清單，是工程誠實，也是讓別人評估風險的前提[^sel4assumptions]。
4. **用測試補洞，但不要用測試假裝證明**。PBT 與模型化測試可以抓出精煉證明沒涵蓋到的實作／環境問題（例如 C 語意未涵蓋的組語膠水、硬體行為），但它們無法取代證明[^pbt]。

## 9. 一句話總結

形式化證明的對象是**模型**；要讓**實作**符合那個模型，靠的是「證明鏈」：要嘛把編譯器與工具鏈一起證明（CompCert）、要嘛每次翻譯都驗算（translation validation）、要嘛讓程式帶著證明（PCC）、要嘛由規格逐步精煉出程式（refinement）、要嘛用測試與執行期監控補洞。**沒有任何一種方法能消滅信任基礎**——最後總會剩下硬體、開機碼、工具核心，以及規格本身是否寫對這幾件事。

---

## 參考文獻

[^gap]: "Formal specification." *Wikipedia*. Retrieved 2027-01-01, from https://en.wikipedia.org/wiki/Formal_specification

[^refinement]: "Program refinement." *Wikipedia*. Retrieved 2027-01-01, from https://en.wikipedia.org/wiki/Program_refinement

[^sel4proofs]: seL4 Project. (n.d.). *Proofs*. Retrieved 2027-01-01, from https://sel4.systems/Verification/proofs.html

[^sel4assumptions]: seL4 Project. (n.d.). *Assumptions*. Retrieved 2027-01-01, from https://sel4.systems/Verification/assumptions.html

[^sel4binary]: seL4 Project. (n.d.). *Binary verification*. Retrieved 2027-01-01, from https://docs.sel4.systems/projects/sel4/verified-configurations.html

[^sel4config]: seL4 Project. (n.d.). *Verified configurations*. Retrieved 2027-01-01, from https://docs.sel4.systems/projects/sel4/verified-configurations.html

[^compcert]: CompCert Project. (n.d.). *CompCert user's manual* (Chapter 1: Introduction). Retrieved 2027-01-01, from https://compcert.org/man/manual001.html

[^tv1998]: Pnueli, A., Siegel, M., & Singerman, E. (1998). Translation validation. In *Tools and Algorithms for the Construction and Analysis of Systems (TACAS '98)* (pp. 151–166). Springer. https://doi.org/10.1007/BFb0054170

[^necula2000]: Necula, G. C. (2000). Translation validation for an optimizing compiler. In *Proceedings of the ACM SIGPLAN 2000 Conference on Programming Language Design and Implementation (PLDI '00)* (pp. 83–94). ACM. https://doi.org/10.1145/349299.349314

[^alive2]: Lopes, N. P., Lee, J., Hur, C.-K., & Regehr, J. (2021). Alive2: Bounded translation validation for LLVM. In *Proceedings of the 42nd ACM SIGPLAN International Conference on Programming Language Design and Implementation (PLDI '21)*. ACM. https://doi.org/10.1145/3453483.3454030

[^pysmtgcc]: Walfridsson, K. (2022-09-13). *GCC translation validation*. Retrieved 2027-01-01, from https://kristerw.github.io/2022/09/13/translation-validation/

[^pcc]: "Proof-carrying code." *Wikipedia*. Retrieved 2027-01-01, from https://en.wikipedia.org/wiki/Proof-carrying_code

[^mbt]: "Model-based testing." *Wikipedia*. Retrieved 2027-01-01, from https://en.wikipedia.org/wiki/Model-based_testing

[^conformance]: National Institute of Standards and Technology. (n.d.). *Conformance testing*. Retrieved 2027-01-01, from https://www.nist.gov/itl/voting/conformance-testing-101

[^pbt]: "QuickCheck." *Wikipedia*. Retrieved 2027-01-01, from https://en.wikipedia.org/wiki/QuickCheck

[^rv]: "Runtime verification." *Wikipedia*. Retrieved 2027-01-01, from https://en.wikipedia.org/wiki/Runtime_verification

[^difftest]: "Differential testing." *Wikipedia*. Retrieved 2027-01-01, from https://en.wikipedia.org/wiki/Differential_testing
