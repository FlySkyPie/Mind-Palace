# DSPy 範例專案調查報告

## 摘要

本報告調查 DSPy（Declarative Self-improving Python）生態系中的範例專案與教學資源，涵蓋官方儲存庫、官方文件網站、精選清單（awesome list）以及社群維護的範例專案。DSPy 為由 Stanford NLP 團隊開發的框架，主張「以程式設計而非提示詞工程」的方式開發語言模型應用[^dspy-repo]。截至 2027-01-01，官方儲存庫 `stanfordnlp/dspy` 已累積約 39,902 顆星[^dspy-repo]。本報告整理各專案的星數、維護狀態與示範的 DSPy 功能，供讀者依需求選擇入門或進階範例。

## DSPy 簡介

DSPy 是一套用於開發與最佳化語言模型應用程式的 Python 框架，核心概念包含 Signatures（宣告式輸入輸出介面）、Modules（可組合的模組，如 `Predict`、`ChainOfThought`、`ReAct`、`ProgramOfThought`）以及 Optimizers（自動化提示詞與權重的最佳化器，如 `BootstrapFewShot`、`MIPROv2`、`GEPA` 等）[^dspy-repo][^dspy-tutorials]。DSPy 官方文件提供超過 40 個教學章節，涵蓋 RAG、Agent、分類、實體抽取、GEPA 最佳化、強化學習最佳化、部署與可觀測性等主題[^dspy-tutorials][^dspy-tutorial-dirs]。

## 官方資源

### 官方儲存庫與文件

| 資源 | 位置 | 說明 |
|---|---|---|
| 官方儲存庫 | `stanfordnlp/dspy` | 約 39,902 星；程式碼、文件與測試[^dspy-repo] |
| 官方教學網站 | dspy.ai/current/tutorials/ | 六大類、逾 40 篇教學，含完整程式碼[^dspy-tutorials] |
| 文件教學目錄 | `docs/docs/tutorials/`（儲存庫內） | 44 個子目錄與 1 個索引檔[^dspy-tutorial-dirs] |
| 精選資源清單 | `ganarajpr/awesome-dspy` | 約 594 星；整理專案、部落格、影片與論文[^awesome-dspy] |

值得注意的是，官方儲存庫的頂層已無 `examples/` 目錄；範例內容目前以文件網站教學頁與 `docs/docs/tutorials/` 目錄中的內嵌程式碼為主[^dspy-contents][^dspy-tutorial-dirs]。官方教學頁的「Real-World Examples」分類包含 6 篇教學：llms.txt 生成、電子郵件資訊抽取、結合 Mem0 的記憶型 ReAct Agent、Yahoo Finance 財務分析、從文件自動生成程式碼、以及文字型 AI 遊戲；這些教學的程式碼皆內嵌於網頁中，未連結外部儲存庫[^dspy-realworld]。

### 官方教學主題分類

官方教學頁將內容分為六大類[^dspy-tutorials]：

- **建構 AI 程式**：對話歷史管理、Agent、自訂模組、RAG、RAG as Agent、實體抽取、分類、Jev 型別決策、Multi-Hop RAG、隱私委派（Papillon）、RLM 程式碼執行、圖像生成提示迭代、音訊處理。
- **最佳化 AI 程式**：數學推理、分類微調、進階工具使用、Agent 微調。
- **GEPA 反思式提示演化**：總覽、AIME、Papillon、企業分類任務、程式碼後門分類。
- **實驗性 RL 最佳化**：總覽、隱私委派、Multi-Hop 研究。
- **工具、開發與部署**：MCP、輸出精煉、儲存與載入、快取、部署、除錯與可觀測性、最佳化器追蹤、串流、非同步。
- **真實世界範例**：共 7 篇（含總覽）[^dspy-tutorials][^dspy-realworld]。

```mermaid
graph TD
    A[DSPy 範例資源] --> B[官方儲存庫 stanfordnlp/dspy]
    A --> C[官方教學網站 dspy.ai]
    A --> D[精選清單 awesome-dspy]
    A --> E[社群範例專案]
    B --> B1[docs/docs/tutorials 44 個主題目錄]
    C --> C1[建構 AI 程式]
    C --> C2[最佳化 AI 程式]
    C --> C3[GEPA 提示演化]
    C --> C4[RL 最佳化]
    C --> C5[工具與部署]
    C --> C6[真實世界範例]
    E --> E1[dspy-examples 各類入門]
    E --> E2[RAG / FastAPI 應用]
    E --> E3[Agent 與紅隊測試]
    E --> E4[結構化抽取與分類]
```

## 社群範例專案

以下依星數與示範型態整理社群範例專案。星數皆為 2027-01-01 透過 GitHub API 取得之數值，儲存庫若無固定版號，依 APA 規範標註擷取日期[^apa]。

### 綜合入門範例集

| 專案 | 星數 | 授權 | 最後推送 | 內容概要 |
|---|---|---|---|---|
| `mbakgun/dspy-examples` | 112 | 無 | 2025-02-16 | 單一 Python 檔含 13 個範例：ChainOfThought 機率計算、QA、外部 API RAG、資料抽取、ReAct 工具呼叫、摘要、翻譯、多選題、平行處理、JSON 型別輸出、堆疊式 LLM 呼叫，以 Ollama 在本機執行[^mbakgun] |
| `ten24bytes/dspy-demo` | 10 | MIT | 2026-04-04 | 35+ 個 DSPy 3.x 範例，依學習路徑編排：基礎、核心模組、程式建構、最佳化、進階、部署、真實應用[^ten24bytes] |
| `raja-patnaik/dspy-examples` | 47 | 無 | 2026-04-06 | DSPy 與 GEPA 最佳化的使用範例[^raja] |
| `Scale3-Labs/dspy-examples` | 57 | MIT | 2024-11-20 | Langtrace 團隊維護的範例 AI 程式集，示範可觀測性整合[^scale3] |
| `intertwine/dspy-agent-skills` | 285 | MIT | 2026-09-06 | DSPy 3.2.x 的 Agent Skills 與端到端範例，涵蓋基礎、評估、GEPA、BetterTogether 與 RLM[^intertwine] |

### RAG 與應用服務

| 專案 | 星數 | 授權 | 最後推送 | 內容概要 |
|---|---|---|---|---|
| `diicellman/dspy-rag-fastapi` | 296 | MIT | 2024-03-11 | FastAPI 包裝的 DSPy RAG 應用，含 Streamlit 前端、ChromaDB 與本地 Ollama[^diicellman-fastapi] |
| `diicellman/dspy-gradio-rag` | 94 | MIT | 2024-04-11 | 以 DSPy、Gradio、FastAPI 實作的 RAG 範例[^diicellman-gradio] |

### Agent、紅隊與專門應用

| 專案 | 星數 | 授權 | 最後推送 | 內容概要 |
|---|---|---|---|---|
| `haizelabs/dspy-redteam` | 278 | 無 | 2025-02-13 | 以 DSPy 進行語言模型紅隊測試，透過深層 Attack/Refine 模組與 MIPRO 最佳化提升攻擊成功率[^redteam] |
| `KarelDO/xmc.dspy` | 452 | — | 2024-02-13 | 極端多標籤分類（≥10,000 類別）的 IReRa 程式，僅需少量標註範例[^xmc] |
| `davidberenstein1957/dspydantic` | 339 | Apache-2.0 | 2026-09-28 | 以 DSPy 自動最佳化 Pydantic 模型提示與欄位描述，支援文字、圖像、PDF 結構化抽取[^dspydantic] |

## 選用建議

- **初學者**：先讀官方教學網站的「建構 AI 程式」分類，再參考 `mbakgun/dspy-examples` 的 13 個單檔範例[^dspy-tutorials][^mbakgun]。
- **需要 RAG 服務化**：參考 `diicellman/dspy-rag-fastapi` 的 FastAPI 與向量資料庫整合架構[^diicellman-fastapi]。
- **需要最佳化研究**：官方 GEPA 與 RL 教學章節，搭配 `raja-patnaik/dspy-examples`[^dspy-tutorials][^raja]。
- **需要結構化輸出**：`davidberenstein1957/dspydantic` 提供 Pydantic 與 DSPy 的整合方案[^dspydantic]。
- **Agent 安全研究**：`haizelabs/dspy-redteam` 示範以 DSPy 最佳化對抗性提示[^redteam]。

## 結語

DSPy 的範例資源以官方文件網站與儲存庫內教學為核心，社群專案則在 RAG 服務化、結構化抽取、Agent 安全與極端分類等場域提供互補的實作範本。使用時應注意部分社群專案最後推送時間較早（2024 年至 2025 年），可能與現行 DSPy 版本 API 有差異[^diicellman-fastapi][^dspy-repo]。

---

[^dspy-repo]: stanfordnlp. (n.d.). *stanfordnlp/dspy* [Computer software]. GitHub. Retrieved 2027-01-01, from https://api.github.com/repos/stanfordnlp/dspy
[^dspy-tutorials]: DSPy. (n.d.). *Tutorials*. Retrieved 2027-01-01, from https://dspy.ai/current/tutorials/
[^dspy-tutorial-dirs]: stanfordnlp. (n.d.). *docs/docs/tutorials*. GitHub. Retrieved 2027-01-01, from https://api.github.com/repos/stanfordnlp/dspy/contents/docs/docs/tutorials
[^dspy-contents]: stanfordnlp. (n.d.). *Repository contents*. GitHub. Retrieved 2027-01-01, from https://api.github.com/repos/stanfordnlp/dspy/contents
[^dspy-realworld]: DSPy. (n.d.). *Real-World Examples*. Retrieved 2027-01-01, from https://dspy.ai/current/tutorials/real_world_examples/
[^awesome-dspy]: ganarajpr. (n.d.). *awesome-dspy* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/ganarajpr/awesome-dspy
[^mbakgun]: mbakgun. (n.d.). *dspy-examples* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/mbakgun/dspy-examples
[^ten24bytes]: ten24bytes. (n.d.). *dspy-demo* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/ten24bytes/dspy-demo
[^raja]: raja-patnaik. (n.d.). *dspy-examples* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/raja-patnaik/dspy-examples
[^scale3]: Scale3-Labs. (n.d.). *dspy-examples* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/Scale3-Labs/dspy-examples
[^intertwine]: intertwine. (n.d.). *dspy-agent-skills* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/intertwine/dspy-agent-skills
[^diicellman-fastapi]: diicellman. (n.d.). *dspy-rag-fastapi* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/diicellman/dspy-rag-fastapi
[^diicellman-gradio]: diicellman. (n.d.). *dspy-gradio-rag* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/diicellman/dspy-gradio-rag
[^redteam]: haizelabs. (n.d.). *dspy-redteam* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/haizelabs/dspy-redteam
[^xmc]: KarelDO. (n.d.). *xmc.dspy* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/KarelDO/xmc.dspy
[^dspydantic]: davidberenstein1957. (n.d.). *dspydantic* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/davidberenstein1957/dspydantic
[^apa]: American Psychological Association. (2019). *Publication manual of the American Psychological Association* (7th ed.). https://doi.org/10.1037/0000165-000
