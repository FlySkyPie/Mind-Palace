# 形式化證明與單元測試可以同時應用在同一個軟體專案上嗎？

## 摘要

可以，而且現代軟體工程實務普遍認為兩者不是互斥的替代方案，而是互補的驗證手段。形式化證明以數學方式證明「在所有符合規格的前提下，實作滿足特定屬性」；單元測試則以可執行的案例檢查「特定輸入下的實際行為是否符合預期」。兩者結合，能同時取得形式化方法在核心邏輯上的深度保證，以及測試在整合、效能、未驗證程式碼與需求確認上的廣度覆蓋[^complementary][^cacm-contracts]。本文說明兩者的理論基礎、工業實例、互補分工方式，以及在同一專案中並用的實務建議。

## 一、什么是形式化證明與單元測試

### 1.1 形式化證明

形式化證明（formal proof）是運用數學邏輯，證明或反駁系統相對於形式化規格（formal specification）是否正確的方法[^formal-verification]。其核心工作是先以邏輯或數學語言描述系統應有的行為，再以證明輔助工具（如 Isabelle/HOL、Coq）產生可由機器檢查的證明。由於證明涵蓋規格所描述的所有可能輸入與執行路徑，它提供的是全稱（universal）的保證，而非抽樣檢查[^formal-verification]。

形式化證明的理論基礎可追溯至 Hoare 於 1969 年提出的公理系統（Hoare logic），該系統以前置條件、程式、後置條件的三元組，形式化描述程式片段的正確性[^hoare]。

### 1.2 單元測試

單元測試（unit testing）是針對程式中的最小可測試單元（例如函式或方法），以特定輸入執行並比對實際輸出與預期輸出的測試方法。單元測試的優點是成本低、執行快、可自動化，能快速定位缺陷；其限制在於只能驗證「被寫成案例的輸入」與「被觀察到的行為」，無法窮舉所有可能輸入。

Dijkstra 對此有經典論述：程式測試可以用來有效顯示錯誤的存在，但對於顯示錯誤的不存在則是完全無能為力的[^dijkstra-ewd249][^dijkstra-humble]。他更進一步指出，只要機制被視為黑箱，就不可能提出令人信服的正確性論證[^dijkstra-ewd249]。這個觀察點出了單元測試本質上的限制，也是形式化證明存在的理由。

## 二、为何两者可以互补

### 2.1 理论与实务的共识

研究界與產業界已逐漸擺脫「測試對抗證明」的傳統對立，轉向將兩者視為互補技術。Hierons、Bowen 與 Harman 編纂的 FORTEST 論文集，即系統性整理形式化方法與測試結合的各個面向，包括基於模型的測試、測試覆蓋準則的形式化定義、規格驅動的測試生成等[^fortest]。Communications of the ACM 的研究文章亦指出，當代軟體驗證研究已將測試與證明視為互補，並以合約（contracts）作為連結動態測試與靜態證明的共同媒介[^cacm-contracts]。技術文獻也明確指出，測試與形式化驗證是驗證功能性的兩種互補技術：測試能揭露少數程式行為，但任何被揭露的錯誤行為都是真實錯誤（沒有假警報）；形式化驗證則能證明特定屬性在所有行為下成立[^embedded-complementary]。

### 2.2 分工的邏輯

兩者互補的原因可歸納如下：

- **全稱與抽樣**：形式化證明涵蓋規格內的所有可能輸入與路徑；單元測試只涵蓋被撰寫的案例[^formal-verification][^dijkstra-ewd249]。
- **靜態與動態**：形式化驗證在靜態分析層次證明屬性；測試在動態執行層次觀察實際行為，能捕捉模型與真實執行環境之間的落差[^complementary]。
- **核心與周邊**：形式化證明通常聚焦於核心邏輯或安全關鍵屬性；測試則覆蓋證明假設之外的程式碼、未驗證的配置、整合行為與效能表現[^sel4-proofs][^regehr]。
- **規格與意圖**：形式化證明證明「實作符合規格」；測試可以幫助確認「規格是否符合開發者的真正意圖」[^sel4-proofs]。

RegEhr 亦指出，測試與形式化驗證兩者都需要：測試是讓系統能正常工作的方式，而形式化驗證能降低測試量，但前提是驗證工具可信、規格可信、規格涵蓋所有關注的屬性，且未驗證層（如編譯器、作業系統）可信[^regehr]。

## 三、工业实例

以下案例均在同一專案中同時使用形式化證明與傳統測試，且兩者各自負責不同的驗證目標。

### 3.1 seL4 微核心

seL4 是以 Isabelle/HOL 進行形式化驗證的作業系統微核心，其 C 程式碼具有完整的功能正確性證明，證明程式碼的行為完全符合其形式化規格，且在 ARM 與 RISC-V 平台上進一步證明二進位機器碼是 C 程式碼的正確翻譯，因此不需要信任編譯器[^sel4-proofs][^sel4-factsheet]。seL4 團隊指出，自 2009 年功能正確性證明完成以來，已驗證程式碼中未發現任何功能正確性缺陷[^sel4-factsheet][^sel4-proofs]。

儘管如此，seL4 專案仍持續維護並執行測試：

- **sel4test** 功能測試套件：用於測試未被驗證覆蓋的程式碼，例如機器介面（快取與 TLB 管理等）、約 1,200 行的開機程式碼、未驗證的配置（如多核 SMP、x64 VT-x 擴充），並確認 API 符合開發者意圖以及整合測試[^sel4-proofs][^sel4test]。
- **sel4bench** 效能測試套件：涵蓋 IPC、IRQ、排程器、訊號與 SMP 等效能基準，用以量測形式化證明無法觸及的效能屬性[^sel4-bench]。

seL4 官方文件也明確指出，未驗證配置中仍曾發現缺陷，而證明假設中的程式碼亦仰賴測試，這正是形式化證明與測試互補的實證[^sel4-proofs]。

### 3.2 CompCert 驗證編譯器

CompCert 是以 Coq 證明輔助工具開發的 C 編譯器，其核心編譯流程（從 CompCert C 到組合語言 AST，包含所有最佳化與程式碼生成）附有語意保存（semantic preservation）證明：若編譯器成功將原始程式 S 編譯為 C 且無錯誤，則 C 的可觀察行為是 S 的可能可觀察行為之一[^compcert-motivations][^compcert-arch]。約九成的編譯器演算法已在 Coq 中證明正確，但前端語法分析、型別檢查、預簡化，以及組譯與連結等部分並未驗證[^compcert-arch]。

因此 CompCert 專案同時使用多種測試與驗證互補手段：

- **測試套件與回歸測試**：涵蓋未驗證的前端與整合行為；Monniaux 等人即專門探討如何結合測試與形式證明來測試這個已驗證編譯器[^monniaux]。
- **隨機差分測試**：Yang 等人以 Csmith 對多個 C 編譯器進行隨機差分測試，發現 325 個以上先前未知的錯誤；CompCert 是當時唯一未被 Csmith 找出錯誤程式碼（wrong-code）錯誤的編譯器，且該研究投入約 6 CPU-years 的測試[^yang][^compcert-motivations]。
- **翻譯驗證（translation validation）**：對於部分進階最佳化（如指令排程、lazy code motion、暫存器分配），由未驗證的 OCaml 程式執行，再由已驗證的驗證器事後檢查其輸出正確性[^compcert-research]。

### 3.3 AWS 的安全驗證與服務測試

AWS 的自動化推理（Automated Reasoning）團隊將形式化方法應用於多項服務，例如以 S3 Block Public Access 確保物件不會有公開存取、以 IAM Access Analyzer 分析公有與跨帳戶存取路徑、以 VPC Reachability Analyzer 檢查網路可達性，以及以 Cedar 策略語言進行授權策略的形式化驗證[^aws-provable]。這些形式化工具聚焦於特定安全屬性的數學證明；至於服務的其他功能、錯誤處理、效能與使用介面等面向，仍由標準的單元測試、整合測試、回歸測試與端到端測試覆蓋[^aws-provable]。

AWS 的 s2n-tls 是另一個例子：其密碼學實作使用 SAW（Software Analysis Workbench）等形式化工具驗證，但專案同時包含正面與負面的單元測試、端到端測試、模糊測試、靜態分析與滲透測試，形成多層防禦[^s2n]。

### 3.4 IronFleet 分散式系統

微軟研究院的 IronFleet 專案使用 Dafny 對以 Paxos 為基礎的複製狀態機與分片鍵值儲存進行端到端形式化驗證，證明其滿足安全規範與關鍵活性要求，其目標是将分散式系統的標準從「經過測試」提升到「經過證明正確」[^ironfleet]。然而，IronFleet 仍透過端到端整合測試來驗證實際行為與效能，因為形式化證明不涉及效能，也無法保證實作在真實硬體上的表現完全符合抽象模型[^ironfleet]。測試在此用來填補模型與現實之間的差距。

## 四、典型的分工模式

在同一專案中，形式化證明與單元測試可依下列方式分工：

- **形式化證明負責**：核心演算法、安全關鍵邏輯、協定狀態機、密碼學常數時間屬性、記憶體安全或存取控制等可被精確形式化描述的屬性[^sel4-proofs][^compcert-motivations][^aws-provable]。
- **單元測試負責**：未驗證的前端或膠水程式碼、未驗證的配置、機器介面與開機程式碼、整合與端到端行為、效能基準、錯誤處理，以及確認規格是否符合使用者意圖[^sel4-proofs][^compcert-arch][^regehr]。
- **合約與基於模型的測試作為橋樑**：以 Design by Contract 的前置條件、後置條件與不變量，同時作為執行時測試的判斷依據與靜態證明的目標，可減少重複測試並提升成本效益[^cacm-contracts][^fortest]。
- **形式化方法輔助測試生成**：如 Klee、SAGE 等符號執行工具可用於自動生成邊界測試案例，Regehr 亦將此列為形式化方法與測試結合的實務方式之一[^regehr]。

以下以 Mermaid 流程圖示意同一個軟體專案中兩類驗證活動的互補關係：

```mermaid
flowchart TD
    A[軟體需求與形式化規格] --> B{屬性是否可精確形式化?}
    B -- 是 --> C[形式化證明<br/>Isabelle/HOL、Coq、Dafny]
    B -- 否 --> D[單元測試與整合測試]
    C --> E[核心邏輯獲得全稱保證]
    D --> F[驗證實際執行行為與未覆蓋部分]
    E --> G[合約／規格作為共同介面]
    F --> G
    G --> H[持續整合：每次變更執行測試<br/>並在必要時更新證明]
    H --> I[高可信度軟體]
```

## 五、實務建議與限制

### 5.1 建議做法

- **先界定要證明的屬性**：形式化證明適合「所有輸入下皆成立」的屬性，例如安全性、功能正確性、資訊流不洩漏；不適合用來證明效能、使用者體驗或需求本身的正確性[^sel4-proofs][^regehr]。
- **採用分層策略**：對核心與安全關鍵函式使用形式化證明，對一般業務邏輯與整合層使用單元測試與合約；以較便宜且確定的測試作為第一道防線，再以形式化方法補強關鍵路徑[^regehr][^cacm-contracts]。
- **將證明與測試納入持續整合**：seL4 專案在每次程式碼變更時執行數百項測試，並在必要時更新證明，這種自動化流程是維持長期可信度的關鍵[^sel4-proofs]。
- **明確記錄證明的假設**：形式化證明的效力受限於其假設，例如硬體正常、開機程式碼正確、未驗證的組合語言正確等；這些假設所涉及的程式碼必須以測試加強覆蓋[^sel4-assumptions]。
- **以測試確認規格意圖**：即使實作通過形式化證明，仍應以測試確認形式化規格符合開發者與使用者的意圖，避免「證明了錯誤的規格」[^sel4-proofs]。

### 5.2 限制與成本

- 形式化證明的初始成本高、需要專業技能，且規格本身可能有誤；測試雖成本較低，但無法窮舉所有輸入[^dijkstra-ewd249][^regehr]。
- 形式化方法無法涵蓋所有屬性，例如效能、使用者介面行為與第三方元件的實際行為；這些仍需依賴測試[^regehr][^ironfleet]。
- 測試本身的品質取決於案例設計與覆蓋率，若測試案例未涵蓋關鍵路徑，仍可能遺漏缺陷；形式化證明與測試的組合能降低此風險，但不能保證絕對沒有缺陷，因為證明仍依賴其假設與工具鏈的可信度[^sel4-assumptions][^regehr]。

## 六、結論

形式化證明與單元測試不僅可以同時應用在同一個軟體專案上，而且在現代高可信度軟體開發中已是常見且被推薦的組合。seL4、CompCert、AWS 的安全驗證服務與 IronFleet 等工業實例都顯示：形式化證明在核心邏輯上提供測試無法達到的全稱保證，而單元測試與整合測試則在未驗證程式碼、未驗證配置、效能、整合行為與需求確認上提供必要的安全網[^sel4-proofs][^compcert-arch][^aws-provable][^ironfleet]。兩者的結合不是「用證明取代測試」或「用測試取代證明」，而是依屬性與風險分層配置驗證資源，以達到更高的整體可信度[^cacm-contracts][^regehr]。

## 參考資料

[^formal-verification]: Wikipedia. (n.d.). Formal verification. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/Formal_verification

[^hoare]: Hoare, C. A. R. (1969). An axiomatic basis for computer programming. Communications of the ACM, 12(10), 576-583. Retrieved 2026-12-18, from https://doi.org/10.1145/363235.363259

[^dijkstra-ewd249]: Dijkstra, E. W. (1970). Notes on structured programming (EWD249). Retrieved 2026-12-18, from http://www.cs.utexas.edu/users/EWD/ewd02xx/EWD249.PDF

[^dijkstra-humble]: Dijkstra, E. W. (1972). The humble programmer (EWD340). Communications of the ACM, 15(10), 859-866. Retrieved 2026-12-18, from http://www.cs.utexas.edu/users/EWD/transcriptions/EWD03xx/EWD340.html

[^fortest]: Hierons, R. M., Bowen, J. P., & Harman, M. (Eds.). (2008). Formal methods and testing: An outcome of the FORTEST network. Lecture Notes in Computer Science, 4949. Retrieved 2026-12-18, from https://link.springer.com/book/10.1007/978-3-540-78917-8

[^cacm-contracts]: Meyer, B., et al. (n.d.). Combining tests and proofs with contracts for better software verification. Communications of the ACM. Retrieved 2026-12-18, from https://cacm.acm.org/research/combining-tests-and-proofs-with-contracts-for-better-software-verification/

[^embedded-complementary]: Embedded.com. (n.d.). Verifying embedded software functionality: Combining formal verification with testing. Retrieved 2026-12-18, from https://www.embedded.com/verifying-embedded-software-functionality-combining-formal-verification-with-testing/

[^complementary]: Wikipedia. (n.d.). Software verification. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/Software_verification

[^regehr]: Regehr, J. (2012, December 16). How does formal verification affect software testing? Embedded in Academia. Retrieved 2026-12-18, from https://blog.regehr.org/archives/742

[^sel4-proofs]: seL4. (n.d.). Proofs. Retrieved 2026-12-18, from https://sel4.systems/Verification/proofs.html

[^sel4-factsheet]: seL4. (n.d.). About seL4 fact sheet. Retrieved 2026-12-18, from https://sel4.systems/About/fact-sheet.html

[^sel4-assumptions]: seL4. (n.d.). Assumptions. Retrieved 2026-12-18, from https://sel4.systems/Verification/assumptions.html

[^sel4test]: seL4. (n.d.). sel4test. GitHub. Retrieved 2026-12-18, from https://github.com/seL4/sel4test

[^sel4-bench]: seL4. (n.d.). sel4bench. GitHub. Retrieved 2026-12-18, from https://github.com/seL4/sel4bench

[^compcert-motivations]: CompCert. (n.d.). Motivations. Retrieved 2026-12-18, from https://compcert.org/motivations.html

[^compcert-arch]: CompCert. (n.d.). CompCert C compiler. Retrieved 2026-12-18, from https://compcert.org/compcert-C.html

[^compcert-research]: CompCert. (n.d.). Research. Retrieved 2026-12-18, from https://compcert.org/research.html

[^monniaux]: Monniaux, D., Gourdin, L., Boulmé, S., & Lebeltel, O. (2023). Testing a formally verified compiler. In Tests and Proofs (TAP 2023). Retrieved 2026-12-18, from https://link.springer.com/chapter/10.1007/978-3-031-38828-6_3

[^yang]: Yang, X., Chen, Y., Eide, E., & Regehr, J. (2011). Finding and understanding bugs in C compilers. In Proceedings of PLDI 2011. Retrieved 2026-12-18, from https://doi.org/10.1145/1993498.1993532

[^aws-provable]: Amazon Web Services. (n.d.). Provable security. Retrieved 2026-12-18, from https://aws.amazon.com/security/provable-security/

[^s2n]: Amazon Web Services. (n.d.). s2n-tls. GitHub. Retrieved 2026-12-18, from https://github.com/aws/s2n-tls

[^ironfleet]: Hawblitzel, C., et al. (2015). IronFleet: Proving practical distributed systems correct. In Proceedings of SOSP 2015. Retrieved 2026-12-18, from https://www.microsoft.com/en-us/research/publication/ironfleet-proving-practical-distributed-systems-correct/
