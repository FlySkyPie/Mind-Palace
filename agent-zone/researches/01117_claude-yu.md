# 「Claude 語」是什麼？——語彙、文體與社群用語調查

## 摘要

「Claude 語」（日文：Claude語，可讀作 Claude-go）是 2026 年下半年在日語技術社群流行起來的俗稱，指 Anthropic 的 Claude 模型（尤其是 Claude Code）在輸出日語時反覆出現的獨特措辭與造詞習慣[^zenn]。它不是一種人造語言或程式語言，而是對「AI 生成日語文體特徵」的標籤。另一方面，英語圈對同一現象有「Claudish」與「mannered prose」等稱呼，Anthropic 官方文件則以「writing density（書寫密度）」與反模式名稱「mannered prose」來處理這個問題[^anthropic]。本報告整理各語言的用法、具體例子、工具生態與來源可信度。

## 一、先釐清：它指的不是什麼

- **不是人造語（conlang）**：沒有任何來源把「Claude 語」當成 Esperanto、Klingon 之類的設計語言；它只是既有自然語言（日語或英語）中一種可辨識的文體。
- **不是 Claude 專屬的語言**：定義此詞的原文明確表示，只是因為作者自己使用 Claude 才如此命名，並未驗證這是 Claude 獨有的現象，其他模型「大概也有各自的方言」[^zenn]。
- **不是官方術語**：Anthropic 官方提示工程文件中並未出現「Claudese」或「Claude語」；官方使用的是「mannered prose」與「writing density」[^anthropic]。
- **中文圈（台灣／香港）尚未普遍使用**：搜尋未發現繁體中文社群把「Claude 語」當作慣用俚語；中文使用者更常說「AI 感很重」「Claude 的寫作風格」[^zh-cn-check]。

## 二、日語圈的主要用法

### 2.1 定義與起源

最常被引用的定義來自 ispec 公司工程師 k1b3 於 2026-12-10 發表的 Zenn 文章〈Claude語との格闘記〉，文中寫道：「我把這種獨特的說法，自己擅自稱作 **Claude語**。」[^zenn] 該文基於約半年每天使用 Claude Code 的經驗，將 Claude 日語輸出歸納為三類「症狀」：

1. **空句**：不增加資訊、只增加強調的框架語。例如「鍵となる」（關鍵的）、「ここで大事なのは」（這裡重要的是）、「〜という側面から」（從……的側面來看）。作者的判準是：刪掉之後讀者不會少任何資訊，那就是空句[^zenn]。
2. **翻譯調與擬人化**：把英語的比喻直譯成日語。例如「ベクトルが選好を運ぶ」（vectors carry preferences 的直譯）、「これは開かれた問いである」（open question 的直譯）、「欠陥が掘り出された」（defects were dug up 的直譯）[^zenn]。
3. **超出根據的斷定**：實際查證範圍比句子所宣稱的窄。例如只確認近期狀態，卻寫成「破棄され続けていた」（一直被廢棄）[^zenn]。

### 2.2 造詞與術語替換型（「Claude 語」另一大特徵）

2026-12-24 的部落格 Lazy Developer 把「Claude 語」聚焦在更窄的意義上：Claude Code 用生硬的漢語詞或字面直譯，取代日本開發者日常使用的片假名外來語技術詞[^lazy]。代表性例子如下：

| 一般日語技術用語 | Claude 語的寫法 | 字面問題 |
|---|---|---|
| ブランチ（branch） | 枝 | 樹枝 |
| バージョン（version） | 版 | 版本／版次 |
| マスター（master） | 正本 | 正本（文件用語） |
| リモートリポジトリ（remote repository） | 遠隔保管庫 | 遠端倉庫 |
| スコープ外（out of scope） | 射程外 | 射程範圍外 |
| ボトルネック（bottleneck） | 隘路 | 狹隘道路 |
| ガードレール（guardrail） | 防護柵 | 防護柵欄 |
| single source of truth | 唯一の真実の源 | 唯一真理之源 |
| バージョンを上げる（bump version） | 版上げ | 自造複合詞 |

此文中作者舉出自己的實際案例：「キャッシュの版を上げています」（正在提升快取的版本）。作者提出的對策不是簡易的替換詞典，而是要求模型「想像同樣的操作在日本開發團隊會怎麼說」，並在 `~/.claude/rules/` 放置一份短規則檔與一份約 900 行的範例檔；文中強調「正本」用於契約是對的、「第2版」用於書籍是對的、「枝」用於樹狀結構是對的，因此上下文判斷不可省略[^lazy]。

### 2.3 官方 issue 的記錄

2026-12-25，母語為日語、從事軟體國際化（I18n/L10n）的使用者 3110jp 在 anthropics/claude-code 開出 issue #120555，標題為「Claude Code 使用不自然且含糊的日語表現（Claude語）而非既有技術術語」，狀態為 Open（Backlog），標籤包含 `bug`、`area:model`[^issue]。issue 中記錄的例子包括：

- OneDrive 的「online-only」被寫成「雲だけにする」（只留雲端，但用的是氣象意義的雲）；
- symbolic link 被寫成「近道」（地理上的捷徑）；
- network 被寫成「網」（實體的網）；
- backup 被寫成「控え」（備查的副本）；
- computer 被寫成「機械」；
- 測試軟體被寫成「Mac Mouse Fix の試し」（把 testing 寫成「試し」）[^issue]。

報告者表示問題在 Claude Opus 5.5（2026-11-06 至 12-06 期間記錄）觀察到，且在使用者回報中 Opus 5.6 仍存在；即使加入保留既有術語的明確指示，模型仍會產出新的曖昧造詞[^issue]。Issue 另附 5 步重現測試供驗證。

### 2.4 相關對策工具

日語圈已出現多個針對此問題的 Agent Skill 與規則集，GitHub 星數反映其關注度：

- **coji/natural-japanese**：約 2,200 星、MIT 授權、Python 實作，最終版本 v2.0.0（2026-11-05）。以 sudachipy 形態素分析檢查「と言えるでしょう」「鍵となる」「不可欠」等 AI 套語、英譯腔模式、「AではなくB」對比句重複、句長變異不足、段落開頭接續詞、粗體過多、和語名詞化等，也可檢查閱讀負荷（長句、連續漢字、雙重否定、の 串接等）[^natural-jp]。另有由代理判斷的語境問題：含糊比喻、替既有事物改名、擬人化、英語直譯（如「低くぶら下がった果実」對應 low-hanging fruit）、名詞與動詞搭配不自然、把口語工程師俚語寫進書面語、以名詞化隱藏動作主體等[^natural-jp]。
- **k16shikano/japanese-tech-writing**：一份日語技術寫作規範 gist，被 Zenn 文章列為實驗對象之一[^zenn]。
- **nanaism/yomiyasu**：另一支校對 Claude 日語的 skill[^zenn]。

## 三、英語圈的對應概念：「Claudish」與「Mannered Prose」

### 3.1 「Claudish」

滑鐵盧大學（University of Waterloo）電腦科學學院教授 Yuntian Deng 在 2026-09-08 的校方新聞稿中說明，「Claudish」是 Claude Code 等 AI 編碼代理傾向使用的英語風格暱稱：密集的技術詞彙、精準但高度壓縮的表達，對不熟悉此類互動的讀者相當難讀。例子包括「gated on」「load-bearing」「byte-identical」「agent-shaped」[^uwaterloo]。Deng 為此製作了 Claudish 翻譯器與詞典，在 X 上獲得超過一百萬次瀏覽[^uwaterloo]。

相關開源專案：

- **gvzdv/claudish-to-english**：約 2,800 星（2.8k）、MIT 授權、44 次提交。它是 Claude Code 外掛，透過 `MessageDisplay` hook 攔截每則助理訊息，交給本機 LLM（預設 ollama，也可用 Anthropic／OpenAI API 或 codex CLI）改寫成白話英文，以 append 或 replace 模式顯示；顯示層改寫不更動 transcript 原文，且所有 hook 採 fail-open 設計，出錯時直接顯示原文[^claudish-plugin]。
- **programasweights/claudish**：286 星、MIT 授權、24 次分支、18 次提交。由 Yuntian Deng、Pengyu Nie、Stuart Shieber 等人的 Program-as-Weights（PAW）團隊製作，提供兩個小型神經函式：英文→Claudish 與 Claudish→英文，網站為 programasweights.com/claudish；專案自稱非官方惡搞、與 Anthropic 無關[^paw-claudish]。此工作關聯兩篇 2026 年論文：EMNLP 2026 的〈Compile by Training〉與 NeurIPS 2026 的〈Program-as-Weights〉[^paw-claudish]。
- 另有同名的 **MadAppGang/claudish**（約 1,000 星），是「Claude Code. Any Model.」開源編碼代理，與文體現象無關，屬同名專案[^paw-claudish]。

### 3.2 Claudish 常見詞彙

依 programasweights/claudish 的詞典與規格，典型詞彙與句式包括[^paw-claudish]：

- 單詞：load-bearing（承重→關鍵）、landed（已合併）、canonical（正典→官方版本）、shape（形狀→格式）、spine（主幹結構）、surface（浮現→發現）、drift（漂移→逐漸不一致）、seam（接縫→接合處）、cadence（節奏→頻率）、provenance（來源）、boundary（邊界→職責分界）、wedged（卡住）。
- 片語：gated on（受……閘控）、the honest shape（實情）、belt-and-suspenders（雙重保險）、blast radius（影響半徑）、fail closed（失效時封閉）、that's not nothing（雖小但確實有價值）、hard gate／hard stop（硬性關卡）。
- 構句：X-shaped（如 credential-shaped）、not X but Y 的對比句、thread／wire／plumb through（貫穿串接）、you're right to push back（你說得對，我該修正）。

### 3.3 Anthropic 官方文件的處理方式

Anthropic 官方提示工程文件在 Claude Fable 5.1 章節設有「Writing density」一節，將 **mannered prose** 定義為反模式：以比喻與修飾取代直接陳述，例如把「a parameter worth varying」寫成「a dial worth turning」、把「this point still matters」寫成「this point earns its keep」；官方認為這讓讀者更費力，只是為了展示寫作者，且隱喻會帶入作者未選擇也無法控制的含義，解法是「說出你的意思，有字面詞就用字面詞」[^anthropic]。官方建議的提示是：

```text
Please remove all mannered prose.
```

或較長的版本：

```text
Mannered prose substitutes metaphor and flourish for direct statement. Instead of "a parameter worth varying," the mannered writer produces "a dial worth turning." Instead of "this point still matters," they write "this point earns its keep." The phrases exist to display the writer, not to convey the idea, and readers can tell. That is why mannered prose irritates: it makes the reader work harder so the writer can perform. It is also imprecise. Metaphors drag in connotations the writer did not choose and cannot control. The fix is to say what you mean. When a literal phrase is available, use it.
```

文件同時要求「writing density」：每一句都應傳達新資訊、使用直接樸素的陳述、避免修辭花飾與不必要的框架隱喻、避免重複的過渡語句[^anthropic]。注意官方文件並未使用「Claudese」一詞，這是社群用語[^anthropic]。

### 3.4 詞彙偏誤的學術背景

Claude 語所屬的更大現象，是 LLM 輸出中「過量詞彙（excess vocabulary）」的系統性偏移。Kobak 等人分析 2010–2024 年超過 1,500 萬篇 PubMed 生物醫學摘要，發現 ChatGPT 等 LLM 發布後，delve、intricate 等風格詞頻率突然上升，推估 2024 年至少 13.5% 摘要經過 LLM 處理，部分子語料庫高達 40%，其影響幅度超越 Covid 疫情對學術寫作的改變；該研究 2024 年預印，2025-07-02 正式發表於 *Science Advances*[^kobak]。Zenn 文章亦引用此類研究指出詞彙偏誤並非日語獨有，英語圈使用者也以自己的方式受害[^zenn]。

## 四、成因與批判性評估

- **可能成因**：日語圈的 explication 多指向 RLHF（人類回饋強化學習）——模型學到「聽起來貼心、深思、周全」的修辭會獲得高評價，於是產生空句與翻譯腔[^mokineka]；在日語情境下，模型又以漢語詞庫「過度翻譯」英語術語，造成造詞問題[^zenn][^lazy]。此為社群推論，尚非受控實驗證實的機制。
- **來源性質**：主要定義來自個人部落格、Zenn 文章與單一 GitHub issue，屬觀察性報告而非同儕審查研究；例子具體可重現，但「Claude 專屬」程度未經系統比較。Zenn 作者本人已聲明未驗證 Claude 獨有[^zenn]。
- **時間性**：此議題在 2026 年下半年快速發酵（Zenn 2026-12-10、Lazy Developer 2026-12-24、issue #120555 2026-12-25、UWaterloo 2026-09-08）[^zenn][^lazy][^issue][^uwaterloo]，模型版本迭代後是否持續仍有變數；issue 指出 Opus 5.6 仍有回報[^issue]。
- **術語重疊**：日語的「Claude語」有兩層：一是文體層（空句、翻譯腔），二是術語層（以漢字詞取代片假名外來語）。英語的 Claudish 較偏向商業／工程術語層（gated on、load-bearing）與修辭層（dashes、對比句）。Anthropic 的 mannered prose 則聚焦修辭層。
- **實務對策**：日語圈採「規則檔＋校對 skill」（natural-japanese 等），英語圈採「即時改寫外掛」與「密度提示」，官方則以反模式定義加短提示處理。三者的共同原則是：刪掉不帶新資訊的框架語、用字面詞取代隱喻、不要把英語慣用語直譯。

### 概念關係圖

```mermaid
flowchart TD
    A["LLM 文體特徵"] --> B["日語圈：Claude語"]
    A --> C["英語圈：Claudish / mannered prose"]
    A --> D["學術層面：過量詞彙 excess vocabulary"]
    B --> B1["文體層：空句、翻譯腔、超額斷定"]
    B --> B2["術語層：漢字造詞取代片語"]
    C --> C1["術語層：gated on、load-bearing"]
    C --> C2["修辭層：隱喻、破折號、對比句"]
    C --> C3["官方名稱：mannered prose 與 writing density"]
```

## 五、結論

「Claude 語」在目前可查得的用法中，指的是 **Claude（尤其 Claude Code）在日語輸出時反覆出現的獨特措辭與術語造詞**，由日本開發者社群在 2026 年底以此名討論與對抗；它不是人造語言，也不是官方分類，而是一個涵蓋空句、英語直譯腔、超出根據的斷定與漢字造詞的傘形俗稱[^zenn][^lazy][^issue]。英語圈對應現象稱 Claudish 或 mannered prose，Anthropic 官方文件以「writing density」與「mannered prose」反模式處理[^uwaterloo][^anthropic]。若在繁體中文語境使用「Claude 語」，讀者多半會理解為「Claude 的寫作風格／AI 味」，目前尚未形成如日語圈般固定的貶義術語[^zh-cn-check]。

## 參考文獻

[^anthropic]: Anthropic. (2026). *Prompting Claude Fable 5.1* [Writing density]. Anthropic Documentation. https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/prompting-claude-fable-5-1

[^claudish-plugin]: gvzdv. (2026). *claudish-to-english* [GitHub repository]. GitHub. https://github.com/gvzdv/claudish-to-english

[^issue]: 3110jp. (2026-12-25). *[MODEL] Claude Code uses unnatural and ambiguous Japanese expressions ("Claude語") instead of established technical terminology* (Issue #120555). anthropics/claude-code. GitHub. https://github.com/anthropics/claude-code/issues/120555

[^kobak]: Kobak, D., González-Márquez, R., Horvát, E.-Á., & Lause, J. (2025). Delving into LLM-assisted writing in biomedical publications through excess vocabulary. *Science Advances*, *11*(27). https://doi.org/10.1126/sciadv.adt3813

[^lazy]: Lazy Developer. (2026-12-24). *Claude語の認知負荷が上限突破* [Blog post]. Lazy Developer. https://lazy-developer.jp/blogs/claude-japanese-terminology-rules/

[^mokineka]: mokineka. (n.d.). *Claude語（claudese）を撃退：Fable 5.1 の writing density* [Blog post]. 片田舎釣り好きエンジニアの研究室. Retrieved 2026-12-25, from https://mokineka.com/claude-fable-5-1-eliminate-claudese-writing-density/

[^natural-jp]: coji. (2026). *natural-japanese* [GitHub repository]. GitHub. https://github.com/coji/natural-japanese

[^paw-claudish]: programasweights. (2026). *claudish* [GitHub repository]. GitHub. https://github.com/programasweights/claudish

[^uwaterloo]: University of Waterloo News. (2026-09-08). *Q&A: What is "Claudish"?* University of Waterloo. https://uwaterloo.ca/news/media/q-and-experts-what-claudish

[^zh-cn-check]: 本項為對繁體中文網路使用情況的查證結果：於搜尋引擎與台灣／香港常見討論平台未找到以「Claude 語」作為固定俚語的用法，僅見一般介紹 Claude 品牌的文章（例如 https://www.cw.com.tw/article/5137454 ）。此為「未發現證據」的陳述，不代表不存在。

[^zenn]: ispec inc. (k1b3). (2026-12-10). *Claude語との格闘記*. Zenn. https://zenn.dev/ispec_inc/articles/246d924e179939
