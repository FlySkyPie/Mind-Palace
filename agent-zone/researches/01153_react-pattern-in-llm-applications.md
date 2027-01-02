# ReAct 模式在大型語言模型應用中的介紹

## 摘要

ReAct（Reasoning + Acting）是一種用於大型語言模型（LLM）應用的提示與代理架構模式，由 Yao 等人於 2022 年提出，並發表於 ICLR 2023。其核心思想是讓語言模型交錯產生「推理軌跡（reasoning trace）」與「任務動作（task-specific action）」，使推理能引導行動、行動所得的觀察再回饋給推理，形成「思考—行動—觀察」的迭代循環[^react-paper]。本報告說明 ReAct 的起源、運作機制、實驗證據、在現代 LLM 應用框架中的實現方式、優勢與限制，以及與其他代理模式的比較，並對引用來源進行批判性反思。

---

## 1. 背景與起源

在 ReAct 之前，LLM 的「推理」能力（例如思維鏈提示，Chain-of-Thought prompting）與「行動」能力（例如動作計畫生成、工具呼叫）大多被當作彼此獨立的研究主題[^react-paper]。思維鏈讓模型在內部產生逐步推理，但無法與外部環境互動；純行動取向的代理則能呼叫工具或環境，但缺乏明確的推理來規劃與修正策略。

ReAct 提出將兩者結合：讓模型在生成動作之前先產生自然語言推理，並在動作之後接收環境回饋，再據此更新推理。原始論文作者為 Shunyu Yao、Jeffrey Zhao、Dian Yu、Nan Du、Izhak Shafran、Karthik Narasimhan 與 Yuan Cao，論文於 2022 年 10 月 6 日首次提交至 arXiv，2023 年 3 月 10 日更新為 Camera-ready 版本，並於 ICLR 2023 以口頭報告（Oral）形式發表[^react-paper]。Google Research 亦於 2022 年 11 月 8 日發布部落格文章介紹此工作[^google-blog]。

---

## 2. 核心機制：思考—行動—觀察循環

### 2.1 三要素

ReAct 的執行循環包含三種由模型或環境產生的元素[^react-paper][^google-blog]：

| 元素 | 產生者 | 說明 |
| :--- | :--- | :--- |
| **Thought（思考）** | 語言模型 | 自由形式的推理軌跡，例如「我需要先查詢某個實體的出生年，才能回答比較問題」。思考只影響模型的內部狀態，不會直接改變外部環境。 |
| **Action（行動）** | 語言模型 | 領域特定的動作，例如 `search[query]`、`look`、`go to shelf`，會與外部環境（知識庫、搜尋引擎、具身環境）互動。 |
| **Observation（觀察）** | 環境 | 動作執行後環境回傳的回饋，例如搜尋結果、房間描述、網頁內容，會被附加到上下文之中。 |

循環順序為：Thought → Action → Observation → Thought → Action → Observation → …，直到模型判斷任務完成並給出最終答案[^react-paper]。

```mermaid
sequenceDiagram
    participant U as 使用者
    participant M as 語言模型
    participant E as 外部環境／工具
    U->>M: 輸入問題
    loop 直到任務完成
        M->>M: Thought：推理與規劃
        M->>E: Action：呼叫工具／動作
        E-->>M: Observation：環境回饋
    end
    M->>U: 最終答案
```

### 2.2 兩種提示策略

原始論文依任務性質採用兩種提示策略[^react-paper]：

- **密集推理（Dense reasoning）**：適用於問答與事實查證任務，模型在每一步都交錯產生思考與行動。
- **稀疏推理（Sparse reasoning）**：適用於需要長程決策的任務（如 ALFWorld、WebShop），模型只在關鍵位置產生思考，由其自行決定何時「思考」、何時「行動」。

### 2.3 協同效果

論文指出，推理軌跡能幫助模型誘導、追蹤與更新行動計畫，並處理例外狀況；行動則讓模型能與外部來源（如知識庫或環境）介面，以取得額外資訊[^react-paper]。Google Research 的部落格進一步將其描述為雙向的「reason to act」與「act to reason」：推理用來建立與調整高階行動計畫，而與外部環境互動所得的資訊則被納入後續推理[^google-blog]。

---

## 3. 實驗證據

原始論文在四類任務上評估 ReAct，並與純推理（CoT）、純行動（Act-only）以及監督式微調等方法比較。以下數據以 PaLM-540B 模型、少樣本提示為基準[^react-paper]：

### 3.1 多跳問答（HotpotQA）

| 方法 | Exact Match |
| :--- | :--- |
| Standard | 28.7 |
| Reason-only（CoT） | 29.4 |
| Act-only | 25.7 |
| ReAct | 27.4 |
| ReAct + CoT 組合 | **35.1** |

ReAct 單獨使用時略遜於 CoT，但兩者結合後顯著超越任一單獨方法，顯示內部知識與外部證據的互補性[^react-paper]。

### 3.2 事實查證（FEVER）

| 方法 | Accuracy |
| :--- | :--- |
| Standard | 57.1 |
| Reason-only（CoT） | 56.3 |
| Act-only | 58.9 |
| ReAct | 60.9 |
| ReAct + CoT 組合 | **64.6** |

### 3.3 具身決策與網頁導航（ALFWorld、WebShop）

- **ALFWorld**：ReAct 成功率 71%，純行動方法為 45%，模仿學習（約 10 萬筆樣本）為 37%，僅使用 2 個上下文範例即達成約 34 個百分點的絕對提升[^react-paper]。
- **WebShop**：ReAct 成功率 40%，純行動方法為 30.1%，模仿學習為 29.1%，僅使用 1 個上下文範例[^react-paper]。

### 3.4 微調結果

論文亦用 PaLM-540B 產生的 ReAct 軌跡微調較小模型（PaLM-8B/62B），發現 ReAct 格式是最佳的微調格式，且經 ReAct 微調的小模型可超越以提示驅動的較大模型[^react-paper]。

---

## 4. 在現代 LLM 應用框架中的實現

ReAct 已成為 LLM 代理系統中最具代表性的單代理模式之一，並被主流框架直接支援。以 LangChain／LangGraph 為例，其預建函式 `create_react_agent` 即建立一個「反覆呼叫工具直到滿足停止條件」的代理圖[^langgraph-ref]：

- **agent 節點**：以訊息列表呼叫語言模型；若回應中的 `AIMessage` 含 `tool_calls`，則路由至工具節點。
- **tools 節點**：逐一執行工具呼叫，並將結果以 `ToolMessage` 附加至訊息列表。
- **條件路由**：`tools_condition` 實作標準 ReAct 邏輯——若最後一則 `AIMessage` 含工具呼叫則前往工具節點，否則結束工作流程。
- 工具執行完成後再回到 agent 節點，形成循環，直到模型不再要求呼叫工具為止[^langgraph-ref]。

```mermaid
flowchart LR
    S([開始]) --> A[agent 節點<br/>呼叫 LLM]
    A -->|含 tool_calls| T[tools 節點<br/>執行工具]
    T --> A
    A -->|不含 tool_calls| E([結束])
```

LangChain 在其 2026 年的「What is an AI agent?」文章中，將代理循環定義為「感知、推理、行動、觀察、更新（perceive, reason, act, observe, update）」，並明確將 ReAct 列為此循環模式的代表之一；文章亦指出，在工作流程（workflow）與代理（agent）之間的選擇，取決於控制流程是由程式預先固定，還是由模型在執行時動態決定[^langchain-blog]。

在學術分類上，Wang 等人（2024）的自主代理綜述將 ReAct 歸類於「具回饋的規劃（Planning with Feedback）」：它透過 Thought–Act–Observation 三元組，根據環境回饋迭代修正規劃[^wang-survey]。Masterman 等人（2024）的代理架構綜述則將 ReAct 視為單代理架構中的基礎模式，後續的 RAISE、Reflexion、LATS 等方法皆在其上擴展[^masterman-survey]。Xu（2026）的綜述進一步將 ReAct 風格的控制迴圈視為代理系統的核心協調模式之一，並強調其可審計與可重播的價值[^xu-survey]。

---

## 5. 優勢

綜合原始論文與後續綜述，ReAct 的主要優勢包括[^react-paper][^masterman-survey][^xu-survey]：

1. **可觀察性與可除錯性**：推理軌跡以自然語言呈現，使失敗原因（例如錯誤的思考）容易被人工檢查與修正。
2. **外部證據接地**：透過工具取得外部資訊，可降低純內部推理的幻覺；原始論文在 HotpotQA 上觀察到 ReAct 的幻覺比例（約 6%）低於 CoT（約 14%）[^masterman-survey]。
3. **實作簡單**：僅需提示設計與工具介面即可運作，不需大量監督資料，適合少樣本情境。
4. **與思維鏈互補**：在多跳問答與事實查證中，ReAct 與 CoT 結合可顯著優於單獨使用任一方[^react-paper]。
5. **格式便於人類對齊**：專案頁面指出，ReAct 格式讓人類可透過修改少量模型思考來修正行為，是一種新穎的人類對齊途徑[^react-project]。

---

## 6. 限制與挑戰

### 6.1 重複循環與退出困難

Masterman 等人指出，模型可能重複產生相同的思考與行動，無法產生新的思考來促成任務結束並跳出 ReAct 循環[^masterman-survey]。

### 6.2 錯誤傳播與承諾偏誤

一旦早期步驟（例如第一次搜尋）因查詢模糊而得到錯誤結果，後續推理可能將錯誤當成既定事實並層層累積；模型傾向接受先前軌跡為正確，使早期失誤難以挽回[^masterman-survey]。Xu（2026）亦指出，驗證與防護機制是降低複合性失敗（compounding failures）所必需，而 ReAct 僅為緩解而非消除[^xu-survey]。

### 6.3 上下文成長與成本

每次迭代都會把思考、行動與觀察附加到上下文，造成上下文長度線性成長；當工具呼叫次數增多時，token 成本與延遲隨之上升[^xu-survey][^wang-survey]。Wang 等人亦指出，代理每次行動都可能多次查詢 LLM，其效率深受模型推論速度影響[^wang-survey]。

### 6.4 缺乏前瞻規劃

ReAct 本質上是反應式的：每個思考主要回應最近的觀察，沒有機制能向前規劃多步。對於具有複雜相依結構的任務，純反應式策略可能效率不佳，這也促成了樹狀搜尋（Tree of Thoughts）與 MCTS 規劃器等後續方法[^masterman-survey]。

### 6.5 動作空間僵化與工具品質依賴

模型只能呼叫提示中明確提供的工具，無法即時創造新工具或組合出未預期的新能力；同時，ReAct 的接地效果取決於工具品質，若搜尋工具回傳雜訊或過時資訊，推理也會建立在不穩的基礎上[^xu-survey][^wang-survey]。

### 6.6 提示敏感性

如同所有少樣本提示方法，ReAct 的表現依賴範例的設計與品質；Wang 等人亦指出代理的提示框架較為脆弱，細微改動可能導致顯著不同的結果[^wang-survey]。

---

## 7. 與其他代理模式的比較

| 模式 | 核心循環 | 特點 | 相對 ReAct 的差異 |
| :--- | :--- | :--- | :--- |
| **ReAct** | Thought → Action → Observation | 反應式、逐步接地、簡單易實作 | 基準模式，缺乏前瞻規劃 |
| **CoT（思維鏈）** | Thought → Thought → … | 純內部推理，無外部互動 | 無法取得外部證據，幻覺較高 |
| **Reflexion** | ReAct + 自我反思與記憶 | 在失敗後產生反思並據此改進 | 降低幻覺、提升後續嘗試品質 |
| **Plan-and-Execute** | 先規劃完整步驟，再逐步執行 | 強調事前規劃與分解 | 較適合結構化長程任務 |
| **Tree of Thoughts** | 樹狀搜尋多條推理路徑 | 具前瞻性搜尋與回溯 | 適合需要探索的推理任務 |
| **RAISE** | ReAct + 記憶模組 | 強化狀態記憶與檢索 | 擴展 ReAct 的記憶能力 |

上述分類參考 Masterman 等人（2024）對單代理架構的整理[^masterman-survey]，以及 Wang 等人（2024）與 Xu（2026）的綜述[^wang-survey][^xu-survey]。

---

## 8. 應用場景

ReAct 特別適合下列 LLM 應用[^react-paper][^langchain-blog]：

- **需要外部檢索的問答與事實查證**：例如多跳問答，模型必須先查詢再綜合。
- **工具呼叫型代理**：例如搜尋引擎、計算機、資料庫查詢、程式執行等。
- **互動式決策環境**：例如文字冒險、網頁導航、具身任務。
- **需要可解釋軌跡的場景**：由於思考與行動皆以自然語言記錄，便於審計與除錯[^xu-survey]。

LangChain 的實務建議亦提醒：應先從單一代理與良好的提示工程開始，先增加工具再考慮增加代理，僅在控制流程必須於執行時由模型決定時才採用代理模式[^langchain-blog]。

---

## 9. 批判性來源反思

- **原始論文與 Google 部落格屬作者自述**：兩者均由同一個研究團隊發布，對方法優勢的陳述可能帶有正面偏誤；本報告已儘量以論文中可查證的實驗數據與後續獨立綜述交叉印證[^react-paper][^google-blog][^masterman-survey]。
- **基準測試的時代性**：論文採用 PaLM-540B 與 2022 年的任務設定，其絕對數值未必能直接外推到今日更大的模型或真實生產環境；因此本報告著重其模式與趨勢，而非將特定數字視為現況[^react-paper]。
- **框架文件具時效性**：LangChain／LangGraph 的 API 已歷經更名與遷移（例如 `create_react_agent` 已標示為棄用，改由 `create_agent` 取代），引用時已標註擷取日期，讀者應以最新官方文件為準[^langgraph-ref]。
- **綜述文獻的二手性**：Wang 等人、Masterman 等人與 Xu 的綜述提供了分類與批評，但部分批評（如幻覺比例、循環失敗）轉引自其他研究或實務觀察，本報告已標明其為綜述觀點而非原始實驗數據[^wang-survey][^masterman-survey][^xu-survey]。
- **專案頁面與程式碼庫**：專案頁面與 GitHub 儲存庫（約 4.3k 星、MIT 授權）屬動態來源，已依規範加上擷取日期[^react-project][^react-repo]。

---

## 10. 結論

ReAct 以「思考—行動—觀察」的交錯循環，將 LLM 的內部推理與外部環境互動結合，成為 LLM 代理應用的基礎模式。其原始實驗顯示，ReAct 在具身決策與網頁導航上以極少範例即大幅超越模仿學習，且在問答與事實查證上與思維鏈互補[^react-paper]。時至 2026 年，ReAct 仍被視為單代理架構的主流模式，並被 LangChain／LangGraph 等框架直接實作[^langgraph-ref][^xu-survey]。然而，其反應式本質、錯誤傳播、上下文成本與工具依賴等限制，也促使 Reflexion、Plan-and-Execute、Tree of Thoughts 等延伸模式出現。實務上，應將 ReAct 視為簡單、可審計的起點，並依任務的規劃深度、可靠性需求與成本預算，決定是否採用更複雜的代理架構。

---

## 參考文獻

[^react-paper]: Yao, S., Zhao, J., Yu, D., Du, N., Shafran, I., Narasimhan, K., & Cao, Y. (2023). ReAct: Synergizing reasoning and acting in language models. In *International Conference on Learning Representations (ICLR 2023)*. https://arxiv.org/abs/2210.03629
[^google-blog]: Yao, S., & Cao, Y. (2022-11-08). *ReAct: Synergizing reasoning and acting in language models*. Google Research Blog. https://research.google/blog/react-synergizing-reasoning-and-acting-in-language-models/
[^react-project]: Yao, S. (n.d.). *ReAct: Synergizing reasoning and acting in language models* [Project page]. Retrieved 2027-01-01, from https://react-lm.github.io/
[^react-repo]: ysymyth. (n.d.). *ReAct* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/ysymyth/ReAct
[^wang-survey]: Wang, L., Ma, C., Feng, X., Zhang, Z., Yang, H., Zhang, J., Chen, Z.-Y., Tang, J., Chen, X., Lin, Y., Zhao, W. X., Wei, Z., & Wen, J.-R. (2024). A survey on large language model based autonomous agents. *Frontiers of Computer Science*, *18*, Article 186345. https://doi.org/10.1007/s11704-024-40231-1
[^masterman-survey]: Masterman, T., Besen, S., Sawtell, M., & Chao, A. (2024). *The landscape of emerging AI agent architectures for reasoning, planning, and tool calling: A survey*. arXiv. https://arxiv.org/abs/2404.11584
[^xu-survey]: Xu, B. (2026). *AI agent systems: Architectures, applications, and evaluation*. arXiv. https://arxiv.org/abs/2601.01743
[^langgraph-ref]: LangChain. (n.d.). *create_react_agent | langgraph.prebuilt | LangChain Reference*. Retrieved 2027-01-01, from https://reference.langchain.com/python/langgraph.prebuilt/chat_agent_executor/create_react_agent
[^langchain-blog]: Ou, J. (2026-07-31). *What is an AI agent?*. LangChain Blog. https://blog.langchain.com/what-is-an-agent/
