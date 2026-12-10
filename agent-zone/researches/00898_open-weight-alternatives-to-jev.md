# Jev (TypeSafe AI) 的開放權重替代方案調查

## 摘要

Jev 是由 TypeSafe AI 開發的專有（proprietary）判別式（discriminative）AI 模型，屬於所謂的「System One 模型」（決策模型，decision model）類別：它不生成文字，而是接收結構化輸入（一個 state 加上一或多個 typed questions），回傳帶有校準機率（calibrated probability）的類型化答案[^jevwiki]。由於 Jev 的權重、架構與訓練細節完全未公開，且僅能透過付費 API 存取[^jevwiki]，本報告調查目前可用的開放權重（open-weight）替代方案。

調查發現，開放權重生態系在 2026 年已相當成熟，至少有 121 個開放權重決策模型被收錄於社群目錄中[^s1dir]。其中與 Jev 最直接可比、且採用寬鬆授權（Apache-2.0 或 MIT）的代表專案包括 **Laya**、**kev**、**OpenJev**、**GLiNER2.5-Decide** 與 **Jeva**。

---

## 1. 背景：Jev 是什麼

Jev 的關鍵特徵如下，這些特徵同時定義了「開放權重替代方案」需要滿足的條件：

- **判別式而非生成式**：Jev 接受一個 `state` 與一組 `questions`，回傳類型化選項上的機率分布（probability distribution）與信賴分數（confidence score），輸出供軟體消費，而非供人類閱讀[^jevwiki]。
- **三種提問型別**：`noul`（真／假）、`choice`（無序選項清單）、`score`（有序評分），v1.14 起新增實驗性的 `box` 型別用於影像邊界框[^jevwiki]。
- **零樣本（zero-shot）**：可在推論時臨時提供類別定義，無須任務專屬微調[^jevwiki]。
- **速度與成本**：TypeSafe 宣稱相較前沿 LLM 快 40–200 倍、便宜 40–400 倍，端到端延遲 70–500 毫秒[^jevwiki]。
- **純合成資料訓練**：使用名為 RLCD（Reinforcement Learning for Calibrated Decisions）的專有演算法，訓練資料全為合成資料[^jevwiki]。
- **封閉性**：授權條款為 Proprietary，未發表任何技術論文、架構或權重[^jevwiki]。

因此，「開放權重替代方案」的判準可歸納為三點：**(a)** 非生成式、單次前向傳遞即可輸出類型化答案；**(b)** 支援零樣本、於推論時定義標籤；**(c)** 具備可校準的機率輸出。

---

## 2. 主要開放權重替代方案

### 2.1 Laya（Convai Innovations）

Laya 是目前最成熟、最直接對應 Jev 的開放專案。

| 項目 | 內容 |
| --- | --- |
| 儲存庫 | `NandhaKishorM/laya`（GitHub）[^layarepo] |
| 授權 | Apache-2.0（程式碼與權重）[^layarepo] |
| 模型規模 | 0.4B（約 421M；ModernBERT-large 骨幹 + 決策頭）[^layahf] |
| 星數 | 約 36,294 顆[^layarepo] |
| 延遲 | 單次前向約 33 毫秒[^layahf] |

Laya 被描述為「非自迴歸（non-autoregressive）的 System 1 決策引擎」，支援 100 多種語言，並內建 Router 於每次請求自動選擇正確的 checkpoint[^layarepo]。它提供與 Jev 相同的三種基本型別（`choice`、`score`、`noul`），並使用相同名稱的 RLCD 技術訓練[^layahf]。其推論「從不生成文字」，因此在架構上排除了幻覺式輸出格式錯誤的可能[^layahf]。

值得注意的**限制**：基礎 checkpoint 在專門基準上的零樣本表現接近隨機（typed-decisions 僅 0.362），高準確度（0.766）來自微調；且模型出廠時過度自信，需在自己的資料上重新擬合溫度參數（temperature）[^layahf]。選項數超過 20 個時效能明顯下降[^layahf]。

### 2.2 kev（jaredpalmer）

| 項目 | 內容 |
| --- | --- |
| 儲存庫 | `jaredpalmer/kev`（GitHub）[^kevrepo] |
| 授權 | Apache-2.0[^kevrepo] |
| 說明 | 建構於 Qwen3.5/3.8 之上、可自行訓練與執行的 Jev-like 決策模型家族[^kevrepo] |
| 星數 | 約 10,667 顆[^kevrepo] |

kev 主打「LoRA + pointer readout」的輕量做法，並可作為 Jev `/v1/systemone` API 的直接替代品[^s1dir]。它以 Qwen 系列為骨幹，定位在「可自行部署與訓練」，適合不希望被綁定於特定推論框架的使用者[^kevrepo]。

### 2.3 OpenJev（Codiv / razorback16）

| 項目 | 內容 |
| --- | --- |
| 儲存庫 | `razorback16/openjev`（GitHub）[^openjev] |
| 授權 | Apache-2.0（伺服器程式碼）[^openjev] |
| 星數 | 約 816 顆[^openjev] |

OpenJev 是一個「與 Jev 相容的開放 System One 決策伺服器」，最大特色是**線路相容（wire-compatible）**：它同時實作 TypeSafe 的 Jev wire API 與 OpenAI 的 Decisions API，因此既有的 Jev SDK 無須修改即可改用[^openjev]。它可服務多個開放模型（如 pplx-decider-v1.3、DiffusionGemma 26B、d1-2B/3B、Clef、Laya、Verdict、CLM 等），並提供 Docker Compose 部署與一個免費公開實例[^openjev]。其限制是本身為「包裝器」而非單一模型，部分所服務的模型並非其自有[^openjev]。

### 2.4 Jeff 家族（Harvard / Kempner Institute）

| 項目 | 內容 |
| --- | --- |
| 儲存庫 | `j-geuter/Jeff`（GitHub）[^jeffrepo] |
| 授權 | 程式碼 Apache-2.0；權重 CC BY-NC 4.0[^jeffrepo] |
| 規模 | 4B、12B、27B、31B（以 Gemma 與 Qwen 為骨幹）[^jeffpaper] |
| 星數 | 約 36 顆[^jeffrepo] |

Jeff 是少數附有完整技術論文的專案。論文《Releasing the Inner Jev: A Simple Recipe for Open Decision Models》（arXiv:2610.17205）指出，開放權重的指令微調 LLM 只要在最後 token 位置讀取答案字母（A、B、C…）的 logits，即可在未額外訓練下達到與 Jev 相當的決策能力；再經簡單的 LoRA 監督微調後，Gemma 4 31B 於 OpenDecisions 驗證集上達 89.0 分，較 Jev 的 80.1 分高出 8.9 分[^jeffpaper]。

Jeff 家族支援全部三種基本型別，並提供選用的「推理模式」：當信賴度偏低時，模型會先寫一段簡短理由再作答[^jeffrepo]。其權重採用 **CC BY-NC 4.0（非商用）**，且大型模型需 GPU，是其相對 Laya 的主要劣勢[^jeffrepo]。

### 2.5 GLiNER2.5-Decide（Fastino）

| 項目 | 內容 |
| --- | --- |
| 儲存庫 | `fastino-ai/GLiNER2`（GitHub）[^glinerrepo] |
| 授權 | Apache-2.0[^glinerrepo] |
| 星數 | 約 2,525 顆[^glinerrepo] |

GLiNER2 是「schema 條件式（schema-conditioned）」的編碼器家族，在單一本地模型中統一支援 NER、文字分類、結構化抽取與關係抽取，且以 **CPU-first** 為設計目標，無須 GPU[^glinerrepo]。其 `GLiNER2.5-Decide` 變體支援受約束與序數（ordinal）分類，對應 Jev 的 `choice` 與 `score` 型別[^s1dir]。它早於 Jev 數年出現，生態系成熟且穩定[^s1dir]。限制在於它並非為「System One」而原生設計，而是抽取模型改作分類用途，多標籤同批呼叫時存在標籤干擾，多語言覆蓋不均[^s1dir]。

### 2.6 Jeva（NUS）

| 項目 | 內容 |
| --- | --- |
| 儲存庫 | `LiQiiiii/Jeva`（GitHub）[^jevarepo] |
| 授權 | Apache-2.0[^jevarepo] |
| 規模 | 4B[^jevarepo] |
| 星數 | 約 238 顆[^jevarepo] |

Jeva 的設計口號是「從第一原理打造 System One 模型」，主打三項架構特性：**置換對稱性**（重排候選項會對應置換機率，不受選項順序影響）、**可變候選集**（無固定標籤詞表），以及**空值感知**（explicit null awareness，可估計「無選項適用」的覆蓋率）[^jevarepo]。其論文報告在 Typed Decisions 準確率 78.30%、null 偵測 AUROC 98.66%，並可在 2,048 個候選項下運作（準確率 69.88%）[^jevarepo]。適合需要處理極大量選項、且要求選項順序穩定性的場景。

### 2.7 StartLux-Decision（StartLux Labs）

| 項目 | 內容 |
| --- | --- |
| 儲存庫 | `StartLuxLabs/StartLux-Decision`（GitHub）[^startlux] |
| 授權 | 程式碼 Apache-2.0；權重 CC BY-NC 4.0[^startlux] |
| 規模 | 0.8B–27B[^startlux] |
| 星數 | 約 1,900 顆[^startlux] |

StartLux-Decision 提供兩種形態：**Instant** 模型以單次前向、雙向注意力作答；**AutoThink** 模型在最高機率低於門檻（預設 0.6）時，才生成簡短推理軌跡後重讀，並以 RLCD² 訓練[^startlux]。其 v1.1 27B Instant 在 Decision Index 0.3.2 排行榜於 174 個模型中排名第 1（Full 分數 69.12）[^startlux]。權重同樣為非商用授權[^startlux]。

### 2.8 Clef（Cloudflare）與 d1（Liquid AI）

**Clef** 是 Cloudflare 釋出的 27B 多模態決策模型，可將 state 讀作文字、JSON、影像或影片，對每個問題的每個允許選項回傳機率，且「沒有自由文字生成、沒有輸出解析」，由 Qwen3.8-27B 後訓練而來，授權為 Apache-2.0[^clef]。

**d1** 是 Liquid AI 的開放權重決策模型家族，包含 d1-3B（3.12B，含 SigLIP2 視覺編碼器）與 d1-omni-600M，支援 `noul`、`choice`、`score` 三種型別，採 **LFM Open License v1.0**：年營收低於 1,000 萬美元者可免費商用，超過者需另行授權[^d1]。

---

## 3. 比較總表

| 專案 | 授權 | 規模 | GitHub 星數 | 相對 Jev 的定位 |
| --- | --- | --- | --- | --- |
| Laya | Apache-2.0 | 0.4B | ~36,294 | 最成熟的直接替代，API 語意相同 |
| kev | Apache-2.0 | 依骨幹 | ~10,667 | 可自行訓練、可自架 |
| GLiNER2.5-Decide | Apache-2.0 | 74M–287M | ~2,525 | CPU 可跑，抽取／分類通用 |
| StartLux-Decision | Apache-2.0（權重 CC BY-NC） | 0.8B–27B | ~1,900 | 排行榜頂尖、含推理模式 |
| OpenJev | Apache-2.0 | 服務多模型 | ~816 | 線路相容，既有 SDK 免改 |
| Jeva | Apache-2.0 | 4B | ~238 | 置換穩定、支援 2,048 選項 |
| Jeff 家族 | Apache-2.0（權重 CC BY-NC） | 4B–31B | ~36 | 準確率最高、附完整論文 |
| Clef | Apache-2.0 | 27B | — | 多模態（文字／影像／影片） |
| d1 | LFM Open License | 0.6B–3B | — | 邊緣裝置、低延遲 |

註：星數為查詢當下之數值，可能隨時間變動[^layarepo][^kevrepo][^glinerrepo][^startlux][^openjev][^jevarepo][^jeffrepo]。

---

## 4. 選擇建議

```mermaid
flowchart TD
    A["需要 Jev 的開放權重替代"] --> B{"最重視什麼?"}
    B -->|"與 Jev API 最接近、最成熟"| C["Laya (Apache-2.0)"]
    B -->|"既有 SDK 不想改"| D["OpenJev (wire-compatible)"]
    B -->|"可自行訓練 / 自架"| E["kev (Apache-2.0)"]
    B -->|"最高準確率"| F["Jeff-1.1 (權重非商用)"]
    B -->|"CPU 可跑、體積小"| G["GLiNER2.5-Decide / d1-600M"]
    B -->|"超大量選項、順序穩定"| H["Jeva (4B)"]
    B -->|"多模態（影像／影片）"| I["Clef (Apache-2.0)"]
```

- **想要最接近 Jev、且授權最寬鬆（Apache-2.0）**：優先考慮 **Laya**[^layarepo]。
- **不想更動既有 Jev SDK**：選 **OpenJev**，因其線路相容[^openjev]。
- **追求最高準確率、可接受非商用授權與 GPU 需求**：選 **Jeff 家族**[^jeffpaper]。
- **資源受限、需在 CPU 或邊緣裝置運行**：選 **GLiNER2.5-Decide** 或 **d1-omni-600M**[^glinerrepo][^d1]。
- **需要處理數百至上千個候選項、且要求順序無關**：選 **Jeva**[^jevarepo]。

---

## 5. 批判性來源反思

- **時效性**：本研究主題所處的「System One／決策模型」生態在 2026 年下半年快速膨脹，社群目錄已收錄 518 個條目、其中 121 個為開放權重模型[^s1dir]。星數、下載量與排行榜名次變動極快，本報告數值僅代表檢索當下狀態。
- **利益與偏誤**：TypeSafe 是 Jev 的開發商，Wikipedia 條目中關於「快 40–200 倍、便宜 40–400 倍」的效能宣稱來自該公司自身，屬廠商行銷數據，未經獨立第三方複現，應保守看待[^jevwiki]。同理，各開放專案 README 中的基準分數多為自評，跨專案直接比較需謹慎。
- **授權陷阱**：「開放權重」不等於「可商用」。Jeff 與 StartLux 的程式碼為 Apache-2.0，但**權重為 CC BY-NC 4.0（禁止商用）**[^jeffrepo][^startlux]；d1 採 LFM Open License，對年營收超過 1,000 萬美元者設限[^d1]。導入前務必確認權重授權，而非僅看程式碼授權。
- **可複現性差異**：Jeff 附有完整論文與公開訓練資料集（DecisionBank，261,561 筆決策），可複現性最高[^jeffpaper]；相對地，Laya 基礎 checkpoint 零樣本表現接近隨機，需自行微調與校準才實用，官方文件亦坦承此點[^layahf]，這種揭露程度值得肯定。
- **來源層級**：本報告的核心事實優先採用官方儲存庫與 GitHub API（可直接驗證星數與授權），其次為 Hugging Face 模型頁與社群策展目錄，再次為 Wikipedia。社群目錄與「awesome」清單雖便於鳥瞰全貌，但個別條目的正確性仍需回到原始儲存庫核實。

---

## 參考文獻

[^jevwiki]: Wikipedia. (n.d.). *Jev (AI model)*. Retrieved 2026-12-11, from https://en.wikipedia.org/wiki/Jev_(AI_model)

[^s1dir]: system-one-models.com. (n.d.). *System One models: A directory of decision models*. Retrieved 2026-12-11, from https://system-one-models.com

[^layarepo]: NandhaKishorM. (n.d.). *laya: Non-autoregressive System 1 decision engine* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/NandhaKishorM/laya

[^layahf]: Convai Innovations. (n.d.). *Laya* [Model card]. Hugging Face. Retrieved 2026-12-11, from https://huggingface.co/convaiinnovations/laya

[^kevrepo]: Palmers, J. (n.d.). *kev: Jev-like family of decision models built on top of Qwen3.5/3.8* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/jaredpalmer/kev

[^openjev]: razorback16. (n.d.). *OpenJev: Open, Jev-compatible System One decision server on DiffusionGemma* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/razorback16/openjev

[^jeffrepo]: Geuter, J. (n.d.). *Jeff* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/j-geuter/Jeff

[^jeffpaper]: Geuter, J., Cheng, A., & Alvarez-Melis, D. (2026). *Releasing the inner Jev: A simple recipe for open decision models* (arXiv:2610.17205). arXiv. Retrieved 2026-12-11, from https://arxiv.org/abs/2610.17205

[^glinerrepo]: Fastino AI. (n.d.). *GLiNER2: Unified schema-based information extraction* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/fastino-ai/GLiNER2

[^jevarepo]: Li, Q. (n.d.). *Jeva: System One models from first principles* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/LiQiiiii/Jeva

[^startlux]: StartLux Labs. (n.d.). *StartLux-Decision: Open decision models from 0.8B to 27B* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/StartLuxLabs/StartLux-Decision

[^clef]: Cloudflare. (n.d.). *Clef* [Model card]. Hugging Face. Retrieved 2026-12-11, from https://huggingface.co/Cloudflare/clef

[^d1]: Liquid AI. (n.d.). *Open d1: Edge decision models for text, vision, and audio*. Retrieved 2026-12-11, from https://www.liquid.ai/blog/d1-open
