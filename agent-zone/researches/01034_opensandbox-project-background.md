# OpenSandbox 專案背景調查：歷史、公司、創投、團隊、社群與資金

本報告調查 GitHub 專案 `opensandbox-group/OpenSandbox`（原始倉庫 `alibaba/OpenSandbox`）的背景，涵蓋其產品定位、專案歷史、背後的組織與治理結構、核心團隊成員、社群規模與經營狀況，以及可公開查證的資金與商業模式資訊。除特別註明外，所有事實均附註腳，檢索日期為 2026-12-18。

## 摘要

OpenSandbox 是一套為 AI 應用與 AI 代理（agent）設計的開源通用沙箱平台，提供隔離的執行環境以執行程式碼、指令、檔案操作，以及瀏覽器或桌面自動化，採用 Apache 2.0 授權[^repo]。它並非一家新創公司或創投投資的商業實體，而是由 **Alibaba** 內部開發、於 2026 年 3 月公開開源、並於 2026 年 10 月捐贈給 **Agentic AI Foundation（AAIF，Linux Foundation 旗下的定向基金）** 的開源專案，是 AAIF「Sandbox 階段」的首個專案[^lf_press][^aaif_breakout]。因此本案**沒有創投、沒有獨立公司、沒有商業實體**；資金來源是 AAIF 的會員分級會費制度；專案目前約有 18,500 顆星、1,900 個 fork、數百位貢獻者，並由 4 位專案維護者與 8 位元件維護者治理[^repo_api][^aaif_page][^maintainers]。

## 一、專案定位與功能

OpenSandbox 自我定位為「Secure, Fast, and Extensible Sandbox runtime for AI agents.」（安全、快速且可擴充的 AI 代理沙箱執行環境）[^repo]。其核心是一個 sandbox protocol，定義了管理沙箱生命週期與在沙箱內執行工作的 API，讓開發者以一致的介面操作，而底層基礎設施可替換[^aaif_page]。

主要用途涵蓋 coding agents（程式開發代理）、GUI agents（圖形介面代理）、程式碼執行與 RL 訓練等情境[^lf_press][^marktechpost]。架構上以 FastAPI 伺服器管理沙箱生命週期，本機開發使用 Docker、正式環境使用 Kubernetes[^marktechpost]。SDK 支援 Python、Java/Kotlin、TypeScript/JavaScript、C#/.NET 與 Go[^repo]。

## 二、專案歷史與時間線

| 日期 | 事件 |
|---|---|
| 2025-11-13 | 專案首次提交（first commit）[^aaif_page] |
| 2025-12-17 | GitHub 倉庫建立[^repo_api] |
| 2026-03-03 | Alibaba 公開發布 OpenSandbox 為 Apache 2.0 開源專案，當時提供 Python、TypeScript、Java/Kotlin SDK[^marktechpost] |
| 2026-09 | AAIF 為新興專案設立「Sandbox 階段」[^aaif_breakout] |
| 2026-10-20 | 技術章程（Technical Charter）通過[^charter] |
| 2026-10-22 | Alibaba 於 AGNTCon + MCPCon North America 宣布將 OpenSandbox 捐贈給 AAIF，成為 AAIF 首個 Sandbox 專案[^lf_press] |
| 2026-11 | 成為 AAIF 專案後第一個完整月份，錄得 10,044 次貢獻，為史上最繁忙月份[^aaif_breakout] |
| 2026-12-14 | 最新穩定版本 release-1.3.1[^repo_api] |
| 2026-12-15 | AAIF 發布回顧文「OpenSandbox's Breakout Year」[^aaif_breakout] |

值得注意的是，專案從 2025 年 11 月首次提交起即在 Alibaba 內部開發，2026 年 3 月才以開源形式對外發布[^marktechpost]，2026 年 10 月才轉入中立基金會治理[^lf_press]。

## 三、背後的組織與治理

### 原始貢獻者：Alibaba

OpenSandbox 由 Alibaba 內部開發並貢獻[^lf_press]。多項間接證據顯示其 Alibaba 血統：SDK 套件命名空間使用 `com.alibaba.opensandbox`（Java/Kotlin）、`@alibaba-group/opensandbox`（JavaScript）、`Alibaba.OpenSandbox`（C#/.NET）[^repo]；容器映像發布於阿里雲容器鏡像服務[^repo]。Alibaba 開發基礎設施負責人 Xiaobin Xu 在捐贈聲明中表示：「While OpenSandbox was created at Alibaba, we don't want its future to be defined by a single company.」[^lf_press]

### 現行託管：Agentic AI Foundation（AAIF）

OpenSandbox 現由 **Agentic AI Foundation（AAIF）** 託管，AAIF 是 **The Linux Foundation** 旗下的定向基金（directed fund）[^aaif_about]。AAIF 於 2025-12-09 由 Linux Foundation 正式宣布成立，首批創始專案為 Anthropic 的 Model Context Protocol（MCP）、Block 的 goose、OpenAI 的 AGENTS.md[^aaif_founding]。OpenSandbox 於 2026-10-22 與 Anthropic 的 Agent Skills、OpenAI 的 Open Responses、Hugging Face 的 OpenEnv 同批加入 AAIF，使 AAIF 專案數達到 10 個[^lf_press]。其法律形式為「OpenSandbox a Series of LF Projects, LLC」[^charter]。

### 治理架構

- **Technical Steering Committee（TSC）**：由專案維護者組成，負責技術監督，TSC 主席是專案與 AAIF 之間的主要聯絡人[^charter]。
- **Governing Board（AAIF）**：由白金會員代表組成，主席為 AWS 的 David Nalley，財務為 Google 的 April Kyle Nassi，成員包含 Microsoft、OpenAI、Cloudflare、Anthropic、Bloomberg、Block、Shopify 與 Gates Foundation 的代表[^aaif_about]。
- **Technical Committee（AAIF）**：主席為 Anthropic 的 David Soria Parra（MCP 共同創建者）[^aaif_about]。
- **治理文件**：`CHARTER.md`（2026-10-20 通過）、`GOVERNANCE.md`、`MAINTAINERS.md` 均公開於倉庫[^charter][^maintainers]。

## 四、團隊與維護者

依 `MAINTAINERS.md`，專案維護者與 TSC 成員共 4 人[^maintainers]：

| GitHub 帳號 | 角色 |
|---|---|
| @jwx0925 | 專案維護者暨 TSC 成員 |
| @hittyt | 專案維護者暨 TSC 成員 |
| @Pangjiping | 專案維護者暨 TSC 成員 |
| @ninan-nn | 專案維護者暨 TSC 成員 |

元件維護者另有 8 人：@Generalwin、@Spground、@Yeaury、@comqx、@fengcone、@hpliStartAgain、@jianpingpei、@kevinlynx[^maintainers]。

GitHub 組織 `opensandbox-group` 未公開成員名單，因此除維護者清單與提交歷史外，無法從公開資訊確認完整團隊；依命名慣例與專案來源判斷，核心維護團隊以 Alibaba 工程師為主[^maintainers][^repo]。

AAIF 方面，與 OpenSandbox 相關的公開人物包括[^aaif_breakout][^aaif_page]：

- **Xiaobin Xu**：Alibaba 開發基礎設施負責人，捐贈聲明的發言人[^lf_press]。其在 OpenSandbox 開源倉庫中未被列為維護者，公開可查的個人背景資料亦極為有限：僅有 LinkedIn 檔案（需登入才能檢視）與幾乎無活動的 GitHub 帳號，外部媒體未見對其生平的詳細報導[^xiaobin]。因此本報告僅能確認其為 Alibaba 開發基礎設施團隊負責人、並在捐贈 AAIF 時代表 Alibaba 發言，其餘職涯細節無法從公開來源查證。
- **Angie Jones**：AAIF 副總裁（VP of the Agentic AI Foundation），撰寫「OpenSandbox's Breakout Year」[^aaif_breakout]。
- **Vikram Vaswani**：OpenSandbox 與 Goose 大使，撰寫 OpenSandbox 與 MCP 整合文章[^aaif_page]。
- 治理層另有 AAIF 執行董事 Mazin Gilbert、CTO 暨共同創辦人 Manik Surtani[^aaif_about]。

## 五、資金與商業模式

### 無創投、無獨立公司

在檢索範圍內**沒有發現任何創業投資（VC）、加速器或獨立公司實體**。OpenSandbox 是基金會旗下的純開源專案，Apache 2.0 授權，沒有託管雲服務或商業付費方案[^repo][^lf_press][^aaif_about]。

### 資金來源：AAIF 會員會費

AAIF 的資金模式為 Linux Foundation 常見的**多層級會員會費制度**[^aaif_about][^aaif_founding]：

- **白金會員（Platinum）**：AWS、Anthropic、Block、Bloomberg、Cloudflare、Google、Microsoft、OpenAI 等 8 家[^aaif_founding]。
- **黃金會員（Gold）**：含 Alibaba、Visa、Wells Fargo、Stripe、Ant Group、Gates Foundation、MongoDB、Vercel 等[^aaif_news]。
- **白銀會員（Silver）** 與 **準會員（Associate）**：數量眾多，涵蓋企業、非營利、學術與政府機構[^aaif_about]。
- 另有會議（AGNTCon + MCPCon 等）與認證（MCPA）收入[^aaif_about]。

AAIF 會員數於 2026-10-22 已達 305 個組織，一年內從 3 個創始專案成長至 10 個專案[^lf_press][^aaif_news]。OpenSandbox 專案的無形「軟體價值」依 LFX Insights 估計為 4,240 萬美元[^aaif_page]。

## 六、社群規模與管道

### 量化指標

| 指標 | 數值 | 日期／來源 |
|---|---|---|
| GitHub 星數 | 18,532 | 2026-12-18[^repo_api] |
| GitHub fork | 1,863 | 2026-12-18[^repo_api] |
| 訂閱（watchers） | 65 | 2026-12-18[^repo_api] |
| 未結議題 | 360 | 2026-12-18[^repo_api] |
| 透過 API 列出的貢獻者 | 238 | 2026-12-18[^repo_api] |
| 累計貢獻者（AAIF） | 671 | 2026-12[^aaif_page] |
| 2026 年程式碼貢獻者 | 432 | 2026[^aaif_breakout] |
| 2026 年首次貢獻者 | 422 | 2026[^aaif_breakout] |
| 參與貢獻組織數 | 125 | 2026-12[^aaif_page] |
| 健康度分數 | 88（Excellent） | 2026-12[^aaif_page] |
| 一年內星數成長 | +41,160% | 2026-12[^aaif_page] |

注：GitHub REST API 貢獻者清單僅計入通過貢獻者端點判定者（238 位），而 AAIF 引用的 LFX Insights 累計貢獻者為 671 位，兩者口徑不同，數字有差異[^repo_api][^aaif_page]。AAIF 指出，OpenSandbox 轉入 AAIF 後有 13 個新組織參與貢獻，包括 Google、BMW Group、Fortinet、Accenture、Zendesk、TikTok[^aaif_breakout]。

### 社群管道與生態

- **官方網站**：`https://open-sandbox.ai`，頁面標示「An Agentic AI Foundation (AAIF) Project」[^site]。
- **GitHub Discussions**：已啟用，包含中文技術提問與社群 Show & Tell[^repo_api][^discussions]。
- **Discord**：官方社群頻道[^site]。
- **DingTalk**：中文社群群組，顯示對中文開發者社群的經營[^discussions]。
- **MCP 整合**：提供 MCP server，可與 Claude Code、Cursor 等支援 MCP 的客戶端整合[^repo]。
- **第三方整合**：社群有 LangChain Deep Agents 整合，Cloud Foundry Agentic Runtime Working Group 也在評估實作 OpenSandbox 協定[^aaif_breakout]。
- **Hacker News**：相關提交互動度極低（多為 1–2 分、0 留言），顯示早期以中文與 GitHub 社群為主要擴散管道，而非英語社群媒體[^hn1][^hn2][^hn3]。

### 初版反響

2026 年 3 月開源發布時，媒體報導主要聚焦於其技術架構與 Alibaba 內部基礎設施背景[^marktechpost]。相較於開源初期的低調，專案在 2026 年 10 月轉入 AAIF 後才出現爆量成長，2026 年 11 月單月即占全年活動近四分之一[^aaif_breakout]。

## 七、關係結構圖

```mermaid
graph TD
    LF["The Linux Foundation<br/>非營利母組織"] --> AAIF["Agentic AI Foundation (AAIF)<br/>2025-12-09 成立<br/>Linux Foundation 定向基金"]
    AAIF --> OB["OpenSandbox<br/>Apache 2.0 開源專案<br/>約 18,500 stars"]
    ALI["Alibaba<br/>原始開發者"] -->|"2026-03-03 開源"| OB
    ALI -->|"2026-10-22 捐贈"| AAIF
    AAIF --> BOARD["Governing Board<br/>AWS、Google、Microsoft、OpenAI、<br/>Cloudflare、Anthropic、Bloomberg、Block"]
    AAIF --> TC["Technical Committee<br/>主席：David Soria Parra (Anthropic)"]
    AAIF --> MEMBERS["會員會費<br/>白金／黃金／白銀／準會員"]
    OB --> TSC["TSC / 專案維護者<br/>@jwx0925、@hittyt、<br/>@Pangjiping、@ninan-nn"]
    OB --> COMP["元件維護者 8 人"]
    OB --> COMM["社群<br/>Discord、GitHub Discussions、<br/>DingTalk、MCP 整合"]
    OB --> ECO["生態整合<br/>LangChain Deep Agents、<br/>Cloud Foundry"]
    style OB fill:#d4e8ff
    style AAIF fill:#ffe6cc
```

## 八、綜合評估與判讀

1. **專案性質**：OpenSandbox 是大型企業（Alibaba）開源、再捐贈給中立基金會的基礎設施專案，並非新創產品或商業公司[^lf_press]。其捐贈動機由 Alibaba 代表明言為「不希望其未來由單一公司定義」[^lf_press]。

2. **公司與資金**：沒有獨立公司、沒有創投。資金透過 AAIF（Linux Foundation）的會員分級會費與會議／認證收入支持[^aaif_about]。若讀者尋找「新創公司／融資」資訊，答案是否定的；唯一相關的財務量級是 LFX 估計的 4,240 萬美元無形軟體價值[^aaif_page]。

3. **團隊規模**：核心由 4 位專案維護者（TSC）與 8 位元件維護者組成，整體貢獻者達數百人，來自 125 個組織[^maintainers][^aaif_page]。治理透明，章程與治理文件公開[^charter]。

4. **社群成熟度**：高。約 18,500 顆星、1,900 個 fork、671 位累計貢獻者、健康度 88 分[^repo_api][^aaif_page]。成長曲線在轉入 AAIF 後明顯加速，並獲得 Google、BMW、Accenture、TikTok 等大型組織貢獻[^aaif_breakout]。

5. **資料可信度提醒**：本報告量化數據主要來自 GitHub API 與 AAIF／LFX Insights，屬即時快照，日期後可能變動；不同來源的貢獻者統計口徑不一致（GitHub API 238 位 vs. LFX 671 位），已於文中標明[^repo_api][^aaif_page]。部分媒體報導（如 MarkTechPost）為科技媒體轉述，非一手官方文件，但與 Linux Foundation 新聞稿及倉庫資料相互佐證。

## 參考資料

[^repo]: OpenSandbox. (n.d.). *OpenSandbox: Secure, Fast, and Extensible Sandbox runtime for AI agents* [Source code repository]. Retrieved 2026-12-18, from https://github.com/opensandbox-group/OpenSandbox

[^repo_api]: GitHub. (n.d.). *REST API: repository data for opensandbox-group/OpenSandbox*. Retrieved 2026-12-18, from https://api.github.com/repos/opensandbox-group/OpenSandbox

[^aaif_page]: Agentic AI Foundation. (n.d.). *OpenSandbox*. Retrieved 2026-12-18, from https://aaif.io/projects/opensandbox

[^aaif_about]: Agentic AI Foundation. (n.d.). *About*. Retrieved 2026-12-18, from https://aaif.io/about

[^aaif_breakout]: Jones, A. (2026-12-15). *OpenSandbox's Breakout Year*. Agentic AI Foundation. Retrieved 2026-12-18, from https://aaif.io/blog/opensandbox-s-breakout-year

[^aaif_founding]: The Linux Foundation. (2025-12-09). *Linux Foundation Announces the Formation of the Agentic AI Foundation*. Retrieved 2026-12-18, from https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation

[^lf_press]: The Linux Foundation. (2026-10-22). *Agentic AI Foundation Announces Four New Projects: Agent Skills, Open Responses, OpenEnv, and OpenSandbox*. Retrieved 2026-12-18, from https://www.linuxfoundation.org/press/agentic-ai-foundation-announces-four-new-projects-agent-skills-open-responses-openenv-and-opensandbox

[^aaif_news]: The Linux Foundation. (2026-10-22). *Agentic AI Foundation Surpasses 300 Members in Less Than One Year*. Retrieved 2026-12-18, from https://www.linuxfoundation.org/press/agentic-ai-foundation-surpasses-300-members-in-less-than-one-year

[^marktechpost]: Razzaq, A. (2026-03-03). *Alibaba Releases OpenSandbox to Provide Software Developers with a Unified Secure and Scalable API for Autonomous AI Agent Execution*. MarkTechPost. Retrieved 2026-12-18, from https://www.marktechpost.com/2026/03/03/alibaba-releases-opensandbox-to-provide-software-developers-with-a-unified-secure-and-scalable-api-for-autonomous-ai-agent-execution/

[^maintainers]: OpenSandbox. (n.d.). *MAINTAINERS.md*. Retrieved 2026-12-18, from https://github.com/opensandbox-group/OpenSandbox/blob/main/MAINTAINERS.md

[^charter]: OpenSandbox. (2026-10-20). *Technical Charter (CHARTER.md)*. Retrieved 2026-12-18, from https://github.com/opensandbox-group/OpenSandbox/blob/main/CHARTER.md

[^site]: OpenSandbox. (n.d.). *OpenSandbox*. Retrieved 2026-12-18, from https://open-sandbox.ai/

[^discussions]: OpenSandbox. (n.d.). *Discussions*. Retrieved 2026-12-18, from https://github.com/opensandbox-group/OpenSandbox/discussions

[^hn1]: nileshtrivedi. (2026-03-01). *Alibaba/OpenSandbox* [Link submission]. Hacker News. Retrieved 2026-12-18, from https://news.ycombinator.com/item?id=47203397

[^hn2]: hek2sch. (2026-07-11). *OpenSandbox Universal Sandbox Infrastructure for AI Applications* [Link submission]. Hacker News. Retrieved 2026-12-18, from https://news.ycombinator.com/item?id=48874053

[^hn3]: wicket. (2026-10-27). *AAIF project page: OpenSandbox* [Link submission]. Hacker News. Retrieved 2026-12-18, from https://news.ycombinator.com/item?id=50266830

[^xiaobin]: Web search conducted 2026-12-18 across Google, LinkedIn, GitHub, and major tech media for "Xiaobin Xu Alibaba OpenSandbox" and "Alibaba Head of Development Infrastructure". Only the Linux Foundation press release quote and a LinkedIn profile (login required) were found; no biography or in-depth coverage was available.
