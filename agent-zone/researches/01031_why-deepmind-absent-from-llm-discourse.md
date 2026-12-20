# 為何 AlphaGo 與 DeepMind 在當代 LLM 主流論述中「缺席」？

## 摘要

2016 年 3 月，DeepMind 的 AlphaGo 以 4 比 1 擊敗南韓九段棋王李世石，這場對局被視為人工智慧史上的指標性事件；李開復在《AI Superpowers》中回憶，AlphaGo 的勝利成為中國的「史普尼克時刻」（Sputnik moment），促使北京當局大幅增加 AI 投資，他並引述該系列賽在中國吸引超過 2.8 億名觀眾（Hassabis 則稱全球觀眾逾一億人）[^ag-lee][^sputnik][^viewers]。然而到了 2022 年 ChatGPT 問世之後，主流公共論述中的「AI」幾乎等同於大型語言模型（LLM）與聊天機器人，領頭羊也變成 OpenAI、Anthropic 等公司，DeepMind 與 AlphaGo 似乎退居幕後。

本報告主張：「缺席」是一種**可見度與產品化**的缺席，而非技術或組織上的缺席。原因可歸納為四層：（一）AlphaGo 並非第三波 AI 熱潮的起點，而是其中的里程碑；（二）DeepMind 押注的是深度強化學習與搜尋，OpenAI 押注的是 Transformer 與規模化預訓練，後者更通用、更容易產品化；（三）DeepMind 長期是 Google 內部的純研究實驗室，缺乏面向消費者的產品與獨立營收，且與 Google Brain 的組織內耗延誤了反應時機；（四）媒體、資本與大眾注意力集中在「AGI 競賽」與「安全」敘事，而 LLM 以自然語言介面成為人人可用的產品，AlphaGo 則是一項無法直接販售的垂直領域展示。DeepMind 的技術血脈其實被吸納進 LLM 堆疊（RLHF、推理模型、AlphaProof 等），只是不再以「DeepMind」之名出現在前台。

---

## 1. 先校正前提：AlphaGo 是「第一槍」嗎？

### 1.1 第三波 AI 熱潮的起點是 2012 年，不是 2016 年

人工智慧的發展常被描述為「熱潮—寒冬」的循環：1956 年達特茅斯會議揭開第一波，歷經 1970 年代的第一次 AI 寒冬；1980 年代專家系統帶來第二波，又在 1987 年前後因 LISP 機器市場崩潰而進入第二次寒冬；2006 年深度信念網路帶動深度學習復甦，2012 年 AlexNet 在 ImageNet 競賽中以大幅差距奪冠，才正式點燃延續至今的第三波熱潮[^ai-winter][^history-ai]。

AlphaGo 是在 2012 年之後四年才出現的事件。AlphaGo 於 2015 年 10 月先以 5 比 0 擊敗歐洲冠軍樊麾，2016 年 3 月才以 4 比 1 擊敗李世石；2017 年 5 月又以 3 比 0 擊敗當時世界排名第一的柯潔，隨後 DeepMind 宣布 AlphaGo 退出競技比賽[^ag][^ag-kejie]。若把「第 n 次 AI 浪潮」理解為第三波，那麼第一槍是 2012 年的 AlexNet；若理解為 2022 年開始的生成式 AI 大眾化階段，那麼點燃大眾市場的是 ChatGPT。AlphaGo 更準確的定位是**第三波中段的超級里程碑**，而不是整波浪潮的起點[^report-ai][^ai-boom]。

### 1.2 DeepMind 並沒有真的「消失」

DeepMind 於 2010 年 11 月 15 日在倫敦成立，2014 年 1 月被 Google 收購；2023 年 4 月，Alphabet 將 DeepMind 與 Google Brain 合併為 Google DeepMind，由 Demis Hassabis 出任執行長[^gdm][^cnbc-merge]。此後它仍是 Google 旗下 AI 的核心研發單位，Gemini 系列模型即出自這個組織[^gdm]。此外，DeepMind 的 AlphaFold 2 在 2020 年解決蛋白質摺疊問題，Hassabis 與 John Jumper 因此獲得 2024 年諾貝爾化學獎[^alphafold][^nobel]；DeepMind 也把深度強化學習用來控制核融合電漿、開發天氣預測模型 GraphCast、發現材料與演算法（AlphaTensor、AlphaDev）等[^fusion][^deepmind-science]。

因此，技術上 DeepMind 從未退出；退場的是「DeepMind 作為獨立品牌站在消費性 AI 舞台中央」這個形象。

---

## 2. 技術路線的分岔：強化學習與搜尋 vs. 自迴歸預訓練

### 2.1 AlphaGo 的強項，也是它的邊界

AlphaGo 的核心是蒙地卡羅樹搜尋（MCTS）搭配兩個深度神經網路：策略網路負責建議值得探索的落點，價值網路負責評估盤面勝率；它先從約 3,000 萬步人類棋譜進行監督式學習，再透過自我對弈的強化學習持續精進[^ag]。這套方法在圍棋這個分支因子約 250、遠高於西洋棋的領域取得了超人表現，但它有三個結構性限制：

1. **需要明確的環境與獎勵**：圍棋的規則、勝負判定、可無限重來的模擬環境都是現成的。
2. **垂直而封閉**：所學的知識高度綁定棋盤，難以直接遷移到一般任務。
3. **難以成為日常生產力工具**：它的輸出是「下一步棋」，而不是一個可以回答任何問題的介面。

DeepMind 自己把強化學習視為核心技術認同，從 Atari 的 DQN、AlphaGo、AlphaZero、MuZero 到 AlphaStar 都是這條路線的代表作[^deepmind-science]。

### 2.2 Transformer 與規模化：另一條更通用的路

2017 年 6 月，Google Brain 的研究團隊發表論文〈Attention Is All You Need〉，提出 Transformer 架構[^transformer]。這項架構誕生於 Google，但率先將其押注在「解碼器形式的生成式預訓練」上的是 OpenAI：2018 年 GPT-1（1.17 億參數）、2019 年 GPT-2（15 億參數）、2020 年 GPT-3（1,750 億參數），並在 2022 年以 GPT-3.5 加上人類回饋強化學習（RLHF）推出 ChatGPT[^gpt1][^gpt3][^chatgpt]。

這條路線的關鍵優勢在於：**它以網際網路文本為訓練資料、以「預測下一個 token」為單一且可自動產生的訓練目標，不需要為每個任務設計模擬器或獎勵函數**。當規模擴大時，能力會可預測地提升，這種「規模假設」使模型愈大、資料愈多就愈強，進而形成可持續的投資循環[^scaling]。知名的「苦澀教訓」（The Bitter Lesson）指出，七十年 AI 研究最大的教訓是：**能利用大量算力的通用方法，長期而言必定勝過把人類領域知識硬編進系統的方法**；Sutton 舉的例子正是圍棋——投入人類棋譜知識的努力卡關二十年，最後由搜尋加上自我對弈突破[^bitter]。LLM 正是這種「通用方法」的極致體現，而 AlphaGo 則是「通用方法在單一領域的巔峰展示」。

《經濟學人》在 2026 年的一篇人物報導中直接點出：「DeepMind 在強化學習上的成功，幾乎成了它的敗因。2017 年，它的對手 OpenAI 押注在另一種模型——Transformer 上。」[^economist] 評論者 Alex Baron 在 2022 年的〈DeepMind has a prison of reinforcement learning〉一文中更直言，DeepMind 的組織認同被遊戲對局與強化學習綁定，形成一座「策略監獄」：遊戲基準獎勵的是封閉環境中的漸進式 RL 改進，而非押注網路規模的預訓練[^prison]。這句話精準概括了路線分岔的代價。

《Wired》由 Steven Levy 撰寫的長篇追蹤報導進一步指出，Transformer 原始論文的八位作者全都來自 Google，後來全數離職，其中多人轉往 OpenAI；報導引述 Sam Altman 的說法：「當 Transformer 論文發表時，我不認為 Google 有任何人意識到它的意義。」Google 研究者 Jakob Uszkoreit 則自問：「重點不是他們有沒有看到，而是為什麼我們看到之後卻沒有動作？」[^wired] 這說明問題不只是技術本身，還包括組織如何把技術轉成產品。

```mermaid
timeline
    title 從 AlphaGo 到 ChatGPT 的關鍵時序
    2012 : AlexNet 奪得 ImageNet 冠軍，第三波深度學習熱潮成形
    2016 : AlphaGo 4-1 擊敗李世石
    2017 : Google Brain 發表 Transformer；AlphaGo Zero 與 AlphaZero 問世
    2018-2020 : GPT-1、GPT-2、GPT-3 驗證規模化預訓練路線
    2022 : ChatGPT 於 11 月 30 日推出，兩個月內用戶破億
    2023 : DeepMind 與 Google Brain 合併為 Google DeepMind
    2024 : AlphaFold 團隊獲諾貝爾化學獎
```

---

## 3. 組織、產品與資本：研究實驗室為何追不上新創節奏

### 3.1 研究優先的文化與「產品真空」

DeepMind 從創立起就以「先解決智慧本身」為宗旨，設定 10 到 20 年的長線目標，用遊戲對局、頂級期刊論文等「可被理解的科學里程碑」向母公司證明價值，長期維持研究組織優先於產品組織的樣態[^rework]。它的年度營收長期是與 Alphabet 內部公司之間的研發服務收入，而非面向外部客戶的產品銷售：2018 年媒體報導其虧損約 5.71 億美元、累積對母公司的債務約 14 億美元[^aim-2019]；到 2020 年才因內部研發服務收入大增而首度獲利[^bdt-2020]。

相對地，OpenAI 在 2015 年 12 月成立，2019 年改組出可獲利的有限合夥架構，微軟先投資 10 億美元、後續累計超過 130 億美元[^openai]。2017 年時，DeepMind 的總支出約 4.42 億美元，而 OpenAI 全年的雲端運算支出僅約 790 萬美元[^gdm-fin]；但到了 2025 年，OpenAI 單年營運虧損已達約 209.2 億美元（2024 年約 87.8 億美元）[^openai][^fortune]，資本規模的傾斜在產品化之後反轉。ChatGPT 在 2022 年 11 月 30 日推出後，五天內就有 100 萬用戶、兩個月內突破 1 億用戶，成為史上成長最快的消費性軟體；至 2025 年 8 月，OpenAI 宣稱 ChatGPT 已有 7 億週活躍用戶[^chatgpt][^cnbc-700m]。這種直接觸及數億人的**產品與通路**，是 DeepMind 在 2022 年完全不具備的。

### 3.2 組織內耗與反應延遲

DeepMind 被收購後在英國保有高度研究自主權，與加州、更貼近 Google 產品體系的 Google Brain 形成兩個平行 AI 實驗室，長期在算力、人才與話語權上競爭，而非共用單一產品路線圖[^aim-2019][^rework]。ChatGPT 推出後，Alphabet 於 2023 年 4 月才將兩者合併，並把 Gemini 作為統一的產品回應[^cnbc-merge]。Hassabis 事後受訪時承認，組織必須「回到近乎新創的根源，變得更精實、更快、更快出貨」，並形容競爭「非常凶猛」[^tnw]。這說明延誤並非技術不足，而是研究型組織在產品競速中的結構性劣勢。

### 3.3 商業模式與敘事的差異

OpenAI 與 Anthropic 之所以成為「台面上的兩張臉」，還因為它們是**獨立的 AI 純公司**，能直接向市場募集資金、發行產品、經營品牌。Anthropic 於 2021 年 1 月由多名前 OpenAI 員工創立，主打安全導向與 Constitutional AI，並獲得亞馬遜、Google 等巨額投資[^anthropic]。OpenAI 與 Anthropic 的競爭被包裝成「加速主義 vs. 安全優先」的敘事，容易吸引媒體、政策制定者與資本市場的注意力。反觀 DeepMind 是 Alphabet 的子公司，其價值體現在 Google Search、Cloud、Workspace 等母公司的產品與財報中，沒有一個獨立的「DeepMind 獲利故事」可供外界討論，自然也較難成為公共論述的主角[^gdm]。

此外，Google 在生成式 AI 上的初期態度被普遍認為較為謹慎，與其品牌聲譽風險、以及 DeepMind Health 與英國國民保健署資料分享的隱私爭議所留下的包袱有關[^gdm-suleyman]。這種謹慎讓 OpenAI 在 2022 年底取得了先手。

---

## 4. 「AI」一詞的語意收窄：為何大眾只看到 LLM？

### 4.1 介面的勝利

AlphaGo 的成果無法被一般人「使用」，只能被觀看；LLM 則以對話框的形式直接嵌入瀏覽器與辦公軟體，任何人都能立刻用它寫信、翻譯、寫程式。公共論述中的「AI」於是從「一個研究領域」收窄為「一類可立即消費的產品」。當媒體以「AI 教父」、「AI 巨頭」、「AI 競賽」指稱從業者時，所指的幾乎都是 LLM 產業鏈上的公司與人物。

語言學家 Emily Bender 在 2026 年的訪談中批評，「人工智慧」一詞把彼此迥異的技術綁在一起並誇大其能力，一般人說「我用它做某件事」時，往往分不清聊天機器人與 AlphaFold 之類的系統有何差別[^bender]。評論者 Steve Hargadon 也指出，把 ChatGPT 當成 AI 的轉折點，會把寫作、編碼、分類預測、監控、科學發現等至少十多種互不相同的領域壓平成單一故事，而「聊天機器人是每個人都看得到的舞台，於是它的優缺點被投射到所有掛著 AI 標籤的東西上」[^hargadon]。這種「可見度偏差」正是 DeepMind 被誤認為缺席的認知機制。

### 4.2 DeepMind 的研發其實被 LLM 吸收，只是匿名了

被認為「缺席」的 DeepMind 技術，其實大量存在於當代 LLM 堆疊之中：

- **RLHF**：以人類回饋進行強化學習，是 ChatGPT 能聽懂指令的關鍵步驟，其思想與 DeepMind 長年耕耘的強化學習一脈相承[^chatgpt][^bitter]。
- **推理模型**：近年 LLM 的「推理」能力大量依賴強化學習與搜尋式解題，並出現以 Gemini 搭配 AlphaZero 思維的 AlphaProof、以及進化式程式代理 AlphaEvolve 等系統[^deepmind-science]。
- **AlphaFold 與科學 AI**：2024 年諾貝爾化學獎頒給 AlphaFold 團隊，說明 DeepMind 的影響力早已超越聊天機器人，只是這類成果不容易進入以「AI 產品」為中心的公共敘事[^alphafold][^nobel]。

換句話說，DeepMind 不是被淘汰，而是**被介面化、被母公司化、被敘事化**：它的方法論融入 Google 的模型，它的品牌退到 Google 之後，它的科學成果則被歸類為「科學」而非「AI 浪潮」。

---

## 5. 結論

AlphaGo 證明的是「在規則明確、環境可模擬的封閉領域裡，深度強化學習加上搜尋可以超越人類頂尖直覺」；LLM 證明的是「在開放、無特定任務的語言世界裡，規模化預訓練加上人類回饋可以長出一個通用介面」。前者是 AI 能力的垂直突破，後者是 AI 產品與商業模式的水平擴張。

當代主流論述只剩 OpenAI、Anthropic，並非因為 DeepMind 沒有技術，而是因為：

1. **時間點被誤記**：第三波浪潮起於 2012 年，AlphaGo 是其中的高峰，而非第一槍；2022 年 ChatGPT 才是生成式 AI 大眾化的引爆點[^ai-winter][^report-ai]。
2. **路線差異**：Transformer 加規模化的通用路線比 RL 的垂直路線更容易產品化與規模化[^transformer][^bitter][^economist]。
3. **組織與產品**：DeepMind 是研究實驗室，長期沒有自有消費產品與外部營收；OpenAI 與 Anthropic 則是獨立公司，能快速出貨、募資與經營品牌[^aim-2019][^openai][^anthropic]。
4. **敘事集中**：大眾把「AI」等同於可互動的聊天機器人，DeepMind 的 RL 血脈被吸收進 LLM 技術棧、科學成果被歸入其他領域，於是看起來「缺席」[^deepmind-science][^nobel]。

因此，更準確的說法是：DeepMind 從未在 AI 的技術前沿缺席，只是在「以消費者產品為中心的 LLM 論述」中，它選擇了——或者說被組織結構與商業模式迫使——站在 Google 的幕後。

---

## 參考文獻

[^ag-lee]: AlphaGo versus Lee Sedol. (n.d.). In Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/AlphaGo_versus_Lee_Sedol
[^ai-winter]: AI winter. (n.d.). In Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/AI_winter
[^history-ai]: History of artificial intelligence. (n.d.). In Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/History_of_artificial_intelligence
[^ag]: AlphaGo. (n.d.). In Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/AlphaGo
[^ag-kejie]: AlphaGo versus Ke Jie. (n.d.). In Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/AlphaGo_versus_Ke_Jie
[^report-ai]: Report AI. (n.d.). How AI developed, 1950-2026. Retrieved 2026-12-18, from https://report-ai.org/reports/how-ai-developed-1950-2026/
[^ai-boom]: AI boom. (n.d.). In Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/AI_boom
[^gdm]: Google DeepMind. (n.d.). In Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/Google_DeepMind
[^cnbc-merge]: CNBC. (2023, April 20). Alphabet merges AI-focused groups DeepMind and Google Research. Retrieved 2026-12-18, from https://www.cnbc.com/2023/04/20/alphabet-merges-ai-focused-groups-deepmind-and-google-research.html
[^alphafold]: AlphaFold. (n.d.). In Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/AlphaFold
[^nobel]: The Nobel Prize. (2024). The Nobel Prize in Chemistry 2024. Retrieved 2026-12-18, from https://www.nobelprize.org/prizes/chemistry/2024/summary/
[^fusion]: DeepMind. (2022, February 9). Accelerating fusion science through learned plasma control. Retrieved 2026-12-18, from https://deepmind.google/discover/blog/accelerating-fusion-science-through-learned-plasma-control/
[^deepmind-science]: Google DeepMind. (n.d.). Research. Retrieved 2026-12-18, from https://deepmind.google/research/
[^transformer]: Attention Is All You Need. (n.d.). In Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/Attention_Is_All_You_Need
[^gpt1]: GPT-1. (n.d.). In Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/GPT-1
[^gpt3]: GPT-3. (n.d.). In Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/GPT-3
[^chatgpt]: ChatGPT. (n.d.). In Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/ChatGPT
[^scaling]: Kaplan, J., McCandlish, S., Henighan, T., Brown, T. B., Chess, B., Child, R., Gray, S., Radford, A., Wu, J., & Amodei, D. (2020). Scaling laws for neural language models. arXiv. Retrieved 2026-12-18, from https://arxiv.org/abs/2001.08361
[^bitter]: Sutton, R. S. (2019, March 13). The Bitter Lesson. Retrieved 2026-12-18, from http://www.incompleteideas.net/IncIdeas/BitterLesson.html
[^economist]: The Economist. (2026, April 1). Who is Demis Hassabis, the man behind Google DeepMind? Retrieved 2026-12-18, from https://www.economist.com/culture/2026/04/01/who-is-demis-hassabis-the-man-behind-google-deepmind
[^rework]: Rework. (n.d.). Demis Hassabis leadership. Retrieved 2026-12-18, from https://resources.rework.com/libraries/leadership-legends/demis-hassabis-leadership
[^aim-2019]: Analytics India Magazine. (2019, December). DeepMind vs Google: The inner feud between two tech behemoths. Retrieved 2026-12-18, from https://analyticsindiamag.com/deep-tech/deepmind-vs-google-the-inner-feud-between-two-tech-behemoths
[^bdt-2020]: BD Tech Talks. (2020, December 21). DeepMind's annual report: Why it's hard to run a commercial AI lab. Retrieved 2026-12-18, from https://bdtechtalks.com/2020/12/21/deepminds-annual-report-why-its-hard-to-run-a-commercial-ai-lab/
[^openai]: OpenAI. (n.d.). In Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/OpenAI
[^cnbc-700m]: CNBC. (2025, August 4). OpenAI says ChatGPT has 700 million weekly users. Retrieved 2026-12-18, from https://www.cnbc.com/2025/08/04/openai-chatgpt-700-million-users.html
[^tnw]: The Next Web. (2026, April). Google DeepMind's Hassabis says lab must return to startup pace. Retrieved 2026-12-18, from https://thenextweb.com/news/google-deepmind-hassabis-startup-pace
[^anthropic]: Anthropic. (n.d.). In Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/Anthropic
[^gdm-suleyman]: Mustafa Suleyman. (n.d.). In Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/Mustafa_Suleyman
[^wired]: Levy, S. (2024, March 20). 8 Google employees invented modern AI. Here's the inside story. Wired. Retrieved 2026-12-18, from https://www.wired.com/story/eight-google-employees-invented-modern-ai-transformers-paper/
[^prison]: Baron, A. (2022, September 7). DeepMind has a prison of reinforcement learning. LessWrong. Retrieved 2026-12-18, from https://www.lesswrong.com/posts/Bn2PHeRpqPm8t4Szq/deepmind-has-a-prison-of-reinforcement-learning
[^gdm-fin]: Google DeepMind. (n.d.). In Wikipedia. Retrieved 2026-12-18, from https://en.wikipedia.org/wiki/Google_DeepMind
[^fortune]: Fortune. (2026, June 16). OpenAI's financials leaked: Losses, revenue, profit. Retrieved 2026-12-18, from https://fortune.com/2026/06/16/openai-financials-leaked-losses-revenue-profit/
[^bender]: IEEE Spectrum. (2026, June 30). Emily Bender sets the record straight on 'stochastic parrots'. Retrieved 2026-12-18, from https://spectrum.ieee.org/stochastic-parrot
[^hargadon]: Hargadon, S. (2026, July 10). What we're calling AI is not just one thing. Retrieved 2026-12-18, from https://www.stevehargadon.com/2026/07/what-were-calling-ai-is-not-just-one.html
[^sputnik]: Asia Society. (n.d.). China's Sputnik moment and the Sino-American battle for AI supremacy. Retrieved 2026-12-18, from https://asiasociety.org/magazine/article/chinas-sputnik-moment-and-sino-american-battle-ai-supremacy
[^viewers]: The New York Times. (2016, March 16). AlphaGo vs. Lee Sedol: Google's AI wins the Go match. Retrieved 2026-12-18, from https://www.nytimes.com/2016/03/16/world/asia/korea-alphago-vs-lee-sedol-go.html
