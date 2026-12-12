# C++ 程式設計用的 SKILL.md 整理

## 摘要

「SKILL.md」是 Anthropic 於 Claude Code / Claude.ai 生態系中推行的一種「Agent Skill」規格：每個技能放在獨立資料夾，內含一份 `SKILL.md`，由上方的 YAML frontmatter（`name`、`description` 等）與下方的 Markdown 指示所組成，讓 AI 代理在符合觸發條件時載入該技能[^skills-format]。截至 2026 年底，社群已出現多個專門針對 **C / C++ 程式設計** 的 SKILL.md，涵蓋現代 C++ 標準、Unreal Engine C++、併發、效能最佳化、測試與程式碼審查等面向。本報告整理目前可公開取得、以 C++ 為核心的 SKILL.md 專案，並附上星數與評估。

## 什麼是 SKILL.md

一個技能就是一個包含 `SKILL.md` 的資料夾。該檔案的結構為：

```text
my-skill/
├── SKILL.md        # 必要：YAML frontmatter + Markdown 指示
├── references/     # 選用：按需載入的細節文件
├── scripts/        # 選用：可執行的輔助程式
└── assets/         # 選用：輸出用的模板、圖示、字型
```

- **frontmatter**：`name`（技能名稱）、`description`（何時觸發、做什麼）為主要欄位；Claude 主要依 `description` 判斷是否載入技能，因此描述需同時寫清楚「做什麼」與「何時用」[^skills-format]。
- **body**：技能被觸發時才載入的 Markdown 指示，官方建議控制在 500 行以內，細節移到 `references/`[^skills-format]。
- **安裝位置**（Claude Code）：個人層級為 `~/.claude/skills/<name>/SKILL.md`，專案層級為 `.claude/skills/<name>/SKILL.md`[^skills-format]。

## C++ SKILL.md 專案一覽

| 專案 | 重點 | 星數 | 授權 |
|---|---|---|---|
| CHSZLab/AgenticAlgorithmEngineering | C/C++ 系統／HPC 程式自動最佳化 | ⭐ 187 | MIT |
| wedsamuel1230/embedded-engineering-skills | 嵌入式 C/C++ 韌體（Zephyr、STM32、Pico SDK） | ⭐ 37 | MIT |
| Sophriel/Claude-Code-Skill-for-Unreal-Engine | Unreal Engine 5.x C++ 開發 | ⭐ 20 | 未標示 |
| maciejszulia/book-skills | 5 個依 C++ 專書拆分的技能 | ⭐ 0 | 有 LICENSE |
| Premchand006/AI-assistant-skills | 現代 C++ 標準／測試／低延遲系統 | ⭐ 0 | MIT |
| spdrman/agent-skills | C 系統程式設計（另有 cpp-pro 相關技能） | ⭐ 1 | MIT |
| prdai-archive/coding-standards-agent-skills | C/C++ 採用 LLVM 編碼風格 | ⭐ 1 | 未標示 |
| easyzoom/proofreader-skill | C++ 以 CBMC 做形式驗證 | ⭐ 3 | 未標示 |
| EvitanRelta/doctest-cmake | C++ 專案的 doctest + CMake 測試設定 | ⭐ 0 | 未標示 |

## 各專案詳述

### 1. Unreal Engine C++（Sophriel）

`Sophriel/Claude-Code-Skill-for-Unreal-Engine` 是目前搜尋到星數最高的 C++ 專用技能（⭐ 20），為 `DSTN2000/claude-unreal-engine-skill` 的分支[^ue]。其 `SKILL.md` 以「路由決策樹」將問題導向 8 份參考文件：

- `unreal_cpp_best_practice.md`：GC 安全（`UPROPERTY`）、反射系統、前置宣告、`TSoftObjectPtr`、Cast 鏈的 early return。
- `gameplay_ability_system.md`：ASC 擺放、AttributeSet、GameplayTags、自訂 AbilityTask、網路執行策略。
- `plugin_development.md`、`plugin_guidance.md`：Runtime/Editor 模組、`.uplugin`、Build.cs 依賴。
- `data_driven_design.md`、`debugging.md`、`common_pitfalls.md`。

它並訂有「Pre-Flight Discovery Protocol」：先找出 `.uproject`、讀取引擎版本與既有類別，才提出程式碼；以及「Zero Assumptions」原則，不擅自生成 UCLASS/USTRUCT 樣板[^ue]。

### 2. 依 C++ 專書拆分的技能（maciejszulia/book-skills）

`maciejszulia/book-skills` 把五本經典 C++ 書籍各自轉成一個技能，每本一個資料夾、內含單一 `SKILL.md`[^books]：

| 技能 | 對應書籍 | 主題 |
|---|---|---|
| `cpp-software-design` | *C++ Software Design*（Klaus Iglberger, 2022） | SOLID、值語意、型別抹除、Pimpl、CRTP |
| `cpp-core-guidelines` | *Beautiful C++*（Davidson & Gregory, 2021） | 30 條 Core Guidelines、RAII、const、concepts |
| `efficient-programs` | *The Art of Writing Efficient Programs*（Fedor Pikus, 2021） | 量測優先的效能調校、記憶體存取、分支 |
| `cpp-concurrency` | *C++ Concurrency in Action* 2nd ed.（Anthony Williams, 2019） | 執行緒、mutex、atomic、記憶體順序、lock-free |
| `cpp17-features` | *C++17 in Detail*（Bartłomiej Filipek, 2019） | 結構化綁定、`if constexpr`、`std::optional/variant/string_view` |

此專案的架構文件（ADR）特別註明「以改寫而非複製書籍內容」的方式撰寫，以降低著作權風險[^books]。

### 3. 現代 C++ 標準、測試與低延遲（Premchand006/AI-assistant-skills）

此專案在 `skills/` 底下提供三個 C++ 技能，皆為 `SKILL.md` + `references/` + `evals/` 結構[^prem]：

- `cpp-coding-standards`：依 ISO C++ Core Guidelines，涵蓋 C++17/20/23、RAII、資源所有權、const 正確性、Rule of Zero/Five、智慧指標選擇、concepts、避免 UB。
- `cpp-testing`：GoogleTest／GoogleMock／CMake CTest，含 fixture 生命週期、fake vs mock、參數化測試，以及 ASan／UBSan／TSan 設定。
- `latency-critical-systems`：低延遲 C++ 模式，如 cache-line 對齊、lock-free 佇列、零配置熱路徑、`std::chrono::steady_clock`，並以 p50/p95/p99 延遲分佈驗證。

### 4. C 系統程式設計（spdrman/agent-skills）

`spdrman/agent-skills` 的 `c-programming-language` 技能雖以 C 為主，但設計哲學可借鏡至 C++：它要求代理在寫碼前先確立「契約（contract）、不變式（invariants）、失敗模型、複雜度」四件事，並以 `references/` 提供 4 份深文件（correcness、verification、performance-portability、review-checklists），共約 2,400 行與 112 個範例[^spdrman]。此專案亦列出 `cpp-pro` 作為相關技能。

### 5. 系統／HPC 程式自動最佳化（CHSZLab/AgenticAlgorithmEngineering）

`CHSZLab/AgenticAlgorithmEngineering`（⭐ 187，MIT）提供名為 `aae` 的技能，以「可證偽假設 → 基準測試 → 保留／丟棄」的循環自動調校程式效能[^aae]。此技能本身與語言無關，但其公開成果集中在 **C/C++ 的 HPC／圖演算法程式碼**（如 VieCut、KaHIP、pseudoflow 等最小割／最大流求解器），宣稱可達最高 8.9 倍加速[^aae]。其頂層 `SKILL.md` 僅為一行符號連結，實際定義置於 `AAE.md`[^aae]。這是目前所見星數最高的 C/C++ 相關效能類技能。

### 6. 嵌入式 C/C++ 韌體（wedsamuel1230/embedded-engineering-skills）

`wedsamuel1230/embedded-engineering-skills`（⭐ 37，MIT）包含 27 個技能，其中 5 個為平台專屬的 C/C++ 韌體技能[^embedded]：

| 技能 | 工具鏈 |
|---|---|
| `arduino-cli-skill` | `arduino-cli`：板子探索、編譯、上傳、序列埠除錯 |
| `zephyr-development` | Zephyr `west`、devicetree、Kconfig |
| `stm32-development` | STM32Cube HAL/LL、CMake、CubeIDE、PlatformIO |
| `pico-sdk-development` | Raspberry Pi Pico SDK（RP2040/RP2350、PIO、SWD） |
| `micropython-development` | MicroPython、`mpremote`、REPL、frozen modules |

其餘 22 個技能涵蓋類比前端、電源軌、訊號完整性、EMC、安全、產線測試等；所有 SKILL.md 遵循同一份契約（`docs/arduino-skill-contract.md`），要求明確輸出區段與實體驗證階段[^embedded]。

### 7. 其他

- `prdai-archive/coding-standards-agent-skills`：以 SKILL.md 強制語言風格，C/C++ 採 LLVM Coding Standards[^search]。
- `easyzoom/proofreader-skill`：以 CBMC 對 C++ 做有界模型檢查（bounded model checking），含 `references/cpp-cbmc.md`[^search]。
- `EvitanRelta/doctest-cmake`：示範最小化 doctest + CMake 測試設定，附 SKILL.md 供代理學習[^search]。

## 如何選用

```mermaid
flowchart TD
    A[需要 C++ 的 SKILL.md] --> B{使用場景}
    B -->|遊戲開發| C[Unreal Engine C++ 技能]
    B -->|一般現代 C++ 撰寫與審查| D[cpp-coding-standards]
    B -->|依書籍系統學習| E[book-skills 五書技能]
    B -->|多執行緒| F[cpp-concurrency]
    B -->|效能調校| G[efficient-programs 或 latency-critical-systems]
    B -->|系統／HPC 自動最佳化| K[aae 技能]
    B -->|嵌入式韌體| L[embedded-engineering-skills]
    B -->|測試| H[cpp-testing]
    B -->|形式驗證| I[proofreader-skill CBMC]
    C --> J[複製資料夾至 ~/.claude/skills/ 或 .claude/skills/]
    D --> J
    K --> J
    L --> J
```

安裝方式通常為把技能資料夾複製或符號連結到 `~/.claude/skills/<name>/`（個人）或 `.claude/skills/<name>/`（專案），Claude Code 便會在符合 `description` 情境時自動載入[^skills-format]。

## 批判性反思

以來源品質而言，需注意以下幾點：

1. **星數落差極大**：`AgenticAlgorithmEngineering`（⭐ 187）、`embedded-engineering-skills`（⭐ 37）與 Unreal Engine 技能（⭐ 20）具一定採用度；但其餘多為 0–3 星，代表採用度尚淺、維護風險相對高，採用前應自行審閱 `SKILL.md` 內容[^search]。
2. **部分為個人實驗專案**：`book-skills`、`AI-assistant-skills` 皆為 2026 年新建立、單一作者維護，其內容正確性未經廣泛驗證；`AI-assistant-skills` 的 README 甚至自承部分技能「較薄」、eval 尚未執行[^prem]。
3. **著作權與原創性**：以專書為基礎的技能需留意是否僅為書籍內容的改寫；`book-skills` 已明確表示採改寫而非複製策略，是較負責的做法[^books]。
4. **領域專屬性 vs 通用性**：Unreal Engine 技能高度綁定特定引擎與版本，通用價值有限；`cpp-coding-standards`、`cpp-concurrency`、`embedded-engineering-skills` 等則可跨專案使用。
5. **排名的意義**：`AgenticAlgorithmEngineering` 星數最高並非因其為「C++ 教學技能」，而是因其為一套通用的自動最佳化方法論；解讀排名時須區分「語言專屬技能」與「恰好常用於 C/C++ 的通用技能」[^aae]。
6. **官方格式領先社群內容**：SKILL.md 格式本身由 Anthropic 官方文件定義且持續演進，選用第三方技能時應對照官方文件確認 frontmatter 欄位相容性[^skills-format]。

由於此主題相對新穎，公開專案數量有限，上述低星專案在此脈絡下仍具參考價值，惟建議讀者以「學習其結構與提示工程手法」為主，而非直接視為品質保證。

## 參考文獻

[^skills-format]: Anthropic. (n.d.). *Agent Skills*. Retrieved 2026-12-11, from https://docs.claude.com/en/docs/claude-code/skills

[^ue]: Sophriel. (2026). *Claude-Code-Skill-for-Unreal-Engine* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/Sophriel/Claude-Code-Skill-for-Unreal-Engine

[^books]: Szulia, M. (2026). *book-skills* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/maciejszulia/book-skills

[^prem]: Premchand006. (2026). *AI-assistant-skills* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/Premchand006/AI-assistant-skills

[^spdrman]: spdrman. (2026). *agent-skills* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/spdrman/agent-skills

[^search]: GitHub. (n.d.). *Repository search results for "SKILL.md C++"*. Retrieved 2026-12-11, from https://github.com/search?q=SKILL.md+c%2B%2B&type=repositories

[^aae]: CHSZLab. (2026). *AgenticAlgorithmEngineering* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/CHSZLab/AgenticAlgorithmEngineering

[^embedded]: wedsamuel1230. (2026). *embedded-engineering-skills* [Computer software]. GitHub. Retrieved 2026-12-11, from https://github.com/wedsamuel1230/embedded-engineering-skills
