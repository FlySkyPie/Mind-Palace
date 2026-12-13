# 信用分配問題 (Credit Assignment Problem) 導論

## 摘要

**信用分配問題 (credit assignment problem)** 是人工智慧、機器學習與神經科學中的一個核心難題：當一個學習系統只接收到最終的成敗訊號（單一獎勵或單一誤差）時，它該如何判斷自己內部眾多的決策、參數或元件之中，究竟是哪一些造成了這個結果？[^minsky] 這個問題之所以困難，在於「原因」與「結果」之間往往存在時間上的延遲、結構上的層級，或是多個主體之間的交互作用。本報告將依序介紹此問題的起源與定義、三種主要型態、機器學習與深度學習的解法、注意力機制與現代大型語言模型訓練中的角色，以及它在神經科學與多智能體學習中的對應。

---

## 一、什麼是信用分配問題

信用分配問題問的是：**當一個系統（大腦、動物或 AI 代理）在一連串行動或事件之後收到獎勵（或誤差訊號）時，究竟是哪些具體的行動、神經連結或狀態，應該為這個結果負責？**[^rlwiki]

舉例來說：

- 一位西洋棋棋手走了 40 步，直到第 40 步才知道自己是贏是輸。這 40 步中，哪幾步是關鍵好棋？哪幾步其實是敗著？[^minsky]
- 一個多層神經網路的輸出發生誤差，這個誤差是源自哪一層、哪些權重？
- 一支機器人隊伍合力搬起重物，若任務成功，哪一台機器人貢獻最多？

這些問題表面各異，但都共享同一個底層結構：**因果與結果之間存在落差，因此系統需要某種記憶（trace／tag）與某種教學訊號（error／advantage），才能正確地把功過歸還給真正負責的事件。**[^rlwiki]

> 補充說明：英文文獻中，此問題有時也被稱為 **blame assignment problem**（歸咎分配問題）、**distal reward problem**（遠端獎勵問題），在強化學習脈絡下最常見的名稱則是 **temporal credit assignment**（時間信用分配）。[^hull][^sutton1984]

---

## 二、歷史起源

### 2.1 Marvin Minsky 與 1961 年的命名

「信用分配問題」一詞最著名地可追溯至 **Marvin Minsky** 於 1961 年發表的論文 *"Steps Toward Artificial Intelligence"*，刊於 *Proceedings of the IRE*（後來的 IEEE），第 49 卷，第 8–30 頁。[^minsky]

Minsky 以**下棋**與**撰寫程式**為例說明此問題：一個學習系統若只能看到一長串策略最後是「贏」還是「輸」，它要如何把這個單一的成敗訊號分配給產生該結果的眾多內部決策？這篇論文被廣泛認為是此術語與概念的起源，也是 Sutton & Barto 的經典教科書 *Reinforcement Learning: An Introduction* 所引用的源頭之一。[^minsky][^suttonbarto]

### 2.2 更早的根源

雖然 Minsky 是第一個明確「命名」此問題的人，但相關概念在更早的文獻中已隱約存在：

- **行為心理學**：Thorndike 的「效果律」(law of effect, 1898) 與 Pavlovian 制約，早已觸及「結果如何回頭強化行為」的問題。[^rlwiki]
- **控制理論**：1950 年代 Pontryagin 的最大值原理 (maximum principle) 與伴隨狀態法 (adjoint state method)，在數學上提供了連續時間下的類似架構。[^backpropwiki]
- **Clark Hull (1943)**：在 *Principles of Behavior* 一書中，Hull 明確指出「強化」通常發生在行為序列的**末端**，距離促成它的最初刺激與反應很遠；他稱此為遠端強化 (remote／delayed reinforcement) 的問題，並提出「部分預期目標反應」(fractional anticipatory goal response) 作為橋接時間落差的機制。[^hull]

---

## 三、三種主要型態

信用分配問題並非單一問題，而是可以依「落差的來源」分成三個主要型態。[^rlwiki][^backpropwiki]

```mermaid
graph TD
    CAP["信用分配問題<br/>(Credit Assignment Problem)"]
    CAP --> T["時間信用分配<br/>(Temporal)"]
    CAP --> S["結構信用分配<br/>(Structural)"]
    CAP --> M["多主體信用分配<br/>(Multi-agent)"]
    T --> T1["問題：獎勵延遲</br>跨越時間步"]
    T --> T2["解法：TD 學習、</br>適格度軌跡、獎勵塑形"]
    S --> S1["問題：誤差歸因</br>於哪一層/哪個權重"]
    S --> S2["解法：反向傳播</br>(連鎖律)"]
    M --> M1["問題：團隊獎勵</br>如何歸功於個別代理"]
    M --> M2["解法：反事實基線 (COMA)、</br>值函數分解 (QMIX)"]
```

### 3.1 時間信用分配 (Temporal Credit Assignment)

**定義**：當獎勵只在序列的末端出現時，如何把功過分配給不同時間點所採取的行動。[^sutton1988]

這是最經典的強化學習 (Reinforcement Learning, RL) 形式。代理可能在收到任何獎勵之前採取了數百、數千個行動，問題是：哪些行動才是真正有用的？這正是 Minsky 下棋例子所描述的困境。[^minsky]

### 3.2 結構信用分配 (Structural Credit Assignment)

**定義**：在一個分層或分散式的架構中，如何把功過分配給不同的層、神經元、參數或元件。[^backpropwiki]

在多層神經網路中，最終的輸出誤差是所有層所有權重的複雜函數；究竟哪一條連結、哪一個權重貢獻了多少誤差、該往哪個方向調整，這就是結構信用分配問題。[^backpropwiki]

### 3.3 多主體／多元件信用分配 (Multi-agent Credit Assignment)

**定義**：在多個合作或競爭的代理系統中，如何把團隊的共同結果歸功（或歸咎）於個別代理。[^marlwiki]

當多個代理互動時，結果取決於**聯合行動 (joint action)**。若團隊獲勝，哪個代理貢獻最大？這與反事實推理 (counterfactual reasoning，即「若換成另一個代理採取不同行動，結果會如何」) 密切相關。[^coma]

---

## 四、機器學習如何解決時間信用分配

強化學習提供了數種互補的機制來處理時間信用分配問題。

### 4.1 時序差分學習 (Temporal Difference Learning, TD)

**提出者**：Richard S. Sutton。他 1984 年的博士論文即以 *"Temporal Credit Assignment in Reinforcement Learning"* 為題，並在 1988 年的論文 *"Learning to Predict by the Methods of Temporal Differences"* 中正式化。[^sutton1988][^sutton1984]

**核心機制**：TD 學習不等待最終結果，而是利用相鄰兩次預測之間的差異（即 **TD 誤差**）來更新價值估計，使功過能夠**逐步向時間軸的較早一端回傳**。[^tdwiki]

其更新式為：

```
V(S_t) ← V(S_t) + α [ R_{t+1} + γ V(S_{t+1}) − V(S_t) ]
```

其中 `δ_t = R_{t+1} + γ V(S_{t+1}) − V(S_t)` 稱為 **TD 誤差 (TD error)** 或**預測誤差 (prediction error)**。

**為何有效**：TD 學習使用「下一狀態的估計價值」作為代理訊號（此即 bootstrapping，自助式估計），因而能在每一步即時回傳信用，無需等待序列結束。[^tdwiki]

### 4.2 適格度軌跡 (Eligibility Traces)

**機制**：適格度軌跡維護一份「哪些狀態—行動配對最近被造訪過」的短期記憶。當獎勵或 TD 誤差出現時，信用不只分配給緊鄰的前一個狀態，而是分配給**所有近期造訪過的狀態**，並以衰減參數 λ (0 ≤ λ ≤ 1) 加權。[^tdwiki][^sutton1988]

因此產生 **TD(λ)** 演算法家族：

- λ = 0：只有緊鄰的前一狀態獲得信用（純 TD，即 TD(0)）。
- λ = 1：整段情節 (episode) 內所有狀態獲得同等信用（等同於蒙地卡羅方法）。
- 中間的 λ 值：在偏差 (bias) 與變異數 (variance) 之間取得平滑取捨。[^tdwiki]

### 4.3 獎勵塑形 (Reward Shaping)

**機制**：藉由提供中間的「塑形獎勵 (shaped reward)」引導代理朝向最終目標，可以大幅簡化時間信用分配問題，因為代理收到的回饋訊號變得更頻繁。

**關鍵洞見**：Ng, Harada & Russell (1999) 證明，若塑形函數為**基於位能的塑形函數 (potential-based shaping function)**，即 `F = Φ(s') − Φ(s)`，則塑形不會改變最佳策略，亦即保持最優策略一致性。[^rlwiki]

### 4.4 策略梯度方法 (Policy Gradient)

REINFORCE 與 actor-critic 方法（包括 PPO、A2C）使用**優勢函數 (advantage function)** `A(s,a) = Q(s,a) − V(s)` 來判斷某個行動是否優於平均水準。優勢函數直接處理信用分配，因為它把行動的實際報酬與一個基線 (baseline) 相比較。[^ppo]

### 4.5 Q 學習與 SARSA

此類方法學習行動價值 `Q(s,a)`，透過貝爾曼方程式 (Bellman equation) 將價值資訊向後傳播，隱式地解決時間信用分配問題。[^rlwiki]

---

## 五、深度學習如何解決結構信用分配：反向傳播

**機制**：**反向傳播 (backpropagation)** 利用微積分的**連鎖律 (chain rule)** 計算損失函數對網路中每一個權重的梯度，藉此解決多層神經網路的結構信用分配問題。[^backpropwiki]

### 5.1 運作流程

```mermaid
flowchart LR
    I["輸入"] --> F1["前向傳遞<br/>逐層計算"]
    F1 --> O["輸出"]
    O --> L["計算損失<br/>(與目標比較)"]
    L --> B["反向傳遞<br/>連鎖律求梯度"]
    B --> U["更新權重<br/>(SGD / Adam)"]
    U -.-> F1
```

1. **前向傳遞 (forward pass)**：輸入逐層向前傳播，產生輸出。
2. **計算損失 (loss)**：輸出與目標相比，得出損失。
3. **反向傳遞 (backward pass)**：用連鎖律計算損失對每個權重的梯度，把誤差訊號**從輸出層往輸入層方向**傳回。
4. **更新權重**：最佳化器（如 SGD、Adam）依梯度調整權重。[^backpropwiki]

### 5.2 歷史脈絡

- **先驅**：最優控制理論（Pontryagin，1950 年代；Bryson，1961 年 "A gradient method for optimizing multi-stage allocation processes"）。[^backpropwiki]
- **首度發表**：Seppo Linnainmaa (1970/1976) 提出自動微分 (automatic differentiation) 的反向模式。[^backpropwiki]
- **應用於神經網路**：Paul Werbos (1982) 將反向傳播以標準方式應用於多層感知器。[^backpropwiki]
- **普及化**：Rumelhart, Hinton & Williams (1986) 的 *Nature* 論文 *"Learning representations by back-propagating errors"*。[^backpropwiki]
- **術語**：Frank Rosenblatt (1962) 曾提出 "back-propagating error correction" 一詞。[^backpropwiki]

**為何能解決信用分配**：反向傳播提供了一種**有效率且精確**的方法，確定每一個權重對最終誤差貢獻了多少、以及該往哪個方向調整。[^backpropwiki]

### 5.3 與時間信用分配的關係

時間信用分配與結構信用分配是深度相關的。在深度強化學習（如 DQN、策略梯度方法）中，兩者必須同時解決：**時間上**要分配延遲獎勵；**結構上**要依產生的誤差訊號調整神經網路權重。[^rlwiki]

---

## 六、注意力機制：可微分的信用分配

**核心洞見**：Transformer 架構中的**注意力機制 (attention mechanism)** 可以理解為一種**可微分的信用分配機制**。[^attention]

在 Vaswani 等人 (2017) 的 *"Attention Is All You Need"* 中，注意力計算為值的加權和：

```
Attention(Q, K, V) = softmax( Q Kᵀ / √d_k ) V
```

注意力權重 `softmax(Q Kᵀ / √d_k)` 決定了**每個 token 對其他每個 token 的表示貢獻了多少**。這是一種**動態信用分配**——模型學習到「輸入的哪些部分對哪些計算是相關的」。[^attention]

其重要意義包括：

- **注意力權重即信用分配權重**：softmax 的輸出明確決定了哪些 token 對某個 token 的表示有影響。
- **可微分**：由於注意力完全可微分，梯度能流經注意力權重，使模型能學習哪些關係重要。
- **長距離信用分配**：注意力允許序列中相距遙遠的位置直接連結，避開早期 RNN 的梯度消失問題，使得**任意長距離的直接信用分配**成為可能。[^attention]
- **多頭注意力 (multi-head attention)** 讓模型能同時在多個表示子空間中進行信用分配。[^attention]

研究者也指出注意力與 RL 信用分配之間的關聯：在 RL 中，注意力機制可協助代理聚焦於與任務相關的特徵，有效把更多「信用」分配給觀察中的重要部分；而 Transformer 注意力的**回顧性 (retrospective)** 特質（所有位置互相關注）也與 TD(λ) 向後分配信用的方式相呼應。[^attention]

---

## 七、神經科學中的信用分配

信用分配問題在神經科學中是一個核心問題：**大腦如何根據結果來調整突觸權重？**[^tdwiki]

### 7.1 多巴胺與報酬預測誤差

將信用分配問題與神經迴路連結的突破，來自 **Wolfram Schultz、Peter Dayan 與 Read Montague (1997)** 的經典 *Science* 論文 *"A Neural Substrate of Prediction and Reward"*。他們證明**腹側被蓋區 (VTA) 與黑質緻密部 (SNc) 的多巴胺神經元所編碼的報酬預測誤差 (reward prediction error, RPE)，與強化學習理論中的 TD 誤差高度吻合**。[^schultz]

**實驗**：猴子被訓練成理解某個視覺刺激（制約刺激，CS）可預測果汁獎勵（非制約刺激，US）。實驗結果為：

1. **意外獎勵**出現時，多巴胺神經元**高於基線**放電（正預測誤差）。
2. **完全被預測到的獎勵**出現時，多巴胺神經元**在基線**放電（零預測誤差）。
3. **預期獎勵被省略**時，多巴胺神經元**低於基線**放電（負預測誤差）。[^schultz]

隨著猴子學會把刺激與獎勵連結，多巴胺反應會**從獎勵時間點向前回傳**到最早可預測的刺激時間點——這正是 TD 學習所預測的行為。[^schultz][^tdwiki]

更早的奠基工作包括 **Montague, Dayan & Sejnowski (1996)**，他們提出了「基於預測性 Hebbian 學習的中腦多巴胺系統框架」，正式化多巴胺作為全域教學訊號的角色。[^montague]

### 7.2 Rescorla-Wagner 模型

**Rescorla-Wagner 模型 (1972)** 是 TD 學習在古典制約上的先驅，它把學習形式化為由**驚訝程度 (surprise)** 驅動——即預測與實際發生之間的差異：

```
ΔV_X = α_X β ( λ − V_tot )
```

其中 `(λ − V_tot)` 即為預測誤差。此模型能解釋**遮蔽效應 (blocking)** 等現象（先前對某一線索的制約會阻擋對新線索的學習）。其核心洞見——學習取決於預測誤差——直接預示了多巴胺 RPE 的故事。[^rescorla]

### 7.3 突觸標記與三因子學習律

**突觸標記 (synaptic tagging)** 是適格度軌跡在生物上的對應物。此假說認為，突觸活動會在最近活躍的突觸上留下**短命的分子標記**（例如 CaMKII 活化、AMPA 受體磷酸化）。若全域神經調控訊號（如多巴胺）在標記仍存在時抵達，該被標記的突觸就會產生長期增強 (LTP) 或長期抑制 (LTD)；若標記在訊號抵達前已衰減，則不發生修改。[^hebbian]

這導出了**三因子學習律 (three-factor learning rules)**：

```
Δw_ij = η · ( pre_i · post_j ) · ( neuromodulator )
```

三個因子為：

1. **突觸前活動**（輸入神經元的放電）
2. **突觸後活動**（輸出神經元的放電，或鈣離子軌跡）——與 (1) 合起來構成經典的 **Hebbian 巧合偵測器**
3. **全域神經調控訊號**（例如編碼報酬預測誤差的多巴胺）——作為「第三因子」，決定可塑性是否真正發生。[^hebbian]

此即所謂 **調變式 Hebbian 學習 (modulated Hebbian learning)**。它優雅地解決了信用分配問題：只有同時「局部活躍」又「接收到全域教學訊號」的突觸才會被修改。[^hebbian]

### 7.4 大腦如何解決時間信用分配

| 難題 | 解法 |
|------|------|
| 結果延遲 | 適格度軌跡／突觸標記保存近期活動的衰減記憶 |
| 哪些行動有貢獻？ | 三因子可塑性：只有既活躍又接收到多巴胺的突觸被修改 |
| 獎勵是意外的（或缺席） | 多巴胺神經元編碼預測誤差（TD 誤差） |
| 學習必須有效率 | TD 學習自助式估計：較早的預測依較晚的預測更新，無需等待最終結果 |

### 7.5 大腦是否使用反向傳播？

大腦是否實作反向傳播仍有爭議：

- **神經反向傳播假說**：部分研究者（如 Hinton, 2007）提出大腦可能利用回饋連結傳遞誤差訊號。
- **替代方案**：權重擾動、節點擾動、Hebbian 學習、三因子學習律，以及 **forward-forward 演算法** (Hinton, 2022) 等，皆被提出作為生物上可行的替代機制。[^backpropwiki]

---

## 八、現代大型語言模型訓練中的信用分配

### 8.1 核心問題：稀疏且延遲的獎勵

在 RLHF (Reinforcement Learning from Human Feedback) 中，大型語言模型 (LLM) 生成一串 token 序列（一個回應），然後由人類或自動化獎勵模型給出**單一個純量獎勵**——對整個回應的判斷。信用分配問題於是變成：**這段生成序列中，究竟哪些具體的 token 或推理步驟，造成了最終的結果？** 若最終答案是錯的，是第一步錯？最後一步錯？還是某種組合？RL 演算法必須把功過分配到數百、數千個自迴歸 (autoregressive) 的 token 決策上，卻只收到每個完整回應一個回饋訊號。[^instructgpt][^rlhfwiki][^ppo]

### 8.2 結果獎勵模型 (ORM) 與過程獎勵模型 (PRM)

- **結果獎勵模型 (Outcome Reward Model, ORM)**：訓練來預測**完整解答**是否正確，對整個軌跡給出單一分數。這是標準 RLHF 做法（如 InstructGPT、Anthropic 的 HH-RLHF）。[^instructgpt][^anthropic]
- **過程獎勵模型 (Process Reward Model, PRM)**：訓練來預測**思維鏈 (chain-of-thought) 中每一個中間步驟**是否正確，提供逐步的稠密回饋——每一步推理一個獎勵。[^lightman]

| 比較項目 | ORM | PRM |
|----------|-----|-----|
| 監督訊號 | 每個回應一個標籤 | 每個推理步驟一個標籤 |
| 信用分配 | 由 RL 演算法（如 GAE）推斷 | 明確：每個步驟的貢獻被標記 |
| 對齊效益 | 可能獎勵「過程錯誤但答案正確」 | 直接訓練模型遵循人類認可的過程 |
| 標註成本 | 便宜（只需最終答案） | 昂貴（需要步驟級人工標註） |
| 效能 (MATH) | 約 72% 解題率 | 約 78% 解題率（OpenAI, 2023） |

**關鍵發現**（OpenAI, 2023-05，*"Let's Verify Step by Step"*, arXiv:2305.20050）：PRM 在 MATH 資料集上顯著優於 ORM，且當每個問題考慮越多解答時，差距越大。PRM 甚至帶來**負對齊稅 (negative alignment tax)**——既更對齊又更高效能。[^lightman]

**更早的工作**（Uesato et al., 2022-11，*"Solving math word problems with process- and outcome-based feedback"*, arXiv:2211.14275）發現：純結果式監督以較少的標註量即可達到相近的最終答案錯誤率，但若要得到**正確的推理步驟**，則必須使用過程式監督或模擬過程回饋的學習式獎勵模型。他們把「答案正確但推理錯誤」的比例從 14.0% 降到 3.4%。[^uesato]

### 8.3 為何 token 級的信用分配如此困難

在自迴歸 LLM 中，每個 token 都是從以先前所有 token 為條件的機率分布中取樣。生成過程是一個**序列決策過程**，具有以下特性：[^ppo]

- **長時程**：回應可長達 1k 至 32k+ token。
- **延遲獎勵**：獎勵訊號只在結尾出現。
- **複雜相依性**：後面的 token 依賴前面的 token；第 5 步的錯誤會透過第 6 至第 100 步持續累積。
- **探索與利用的取捨**：策略必須在探索新 token 序列與利用已知良好序列之間取得平衡。
- **ORM 的稀疏監督**：整條軌跡只有一個純量。

標準 RL 技巧（如帶基線的策略梯度）會嘗試解決此問題，但在動輒上百上千 token、且只有一個獎勵的情況下，梯度估計的變異數極高，個別 token 決策的訊噪比很差。[^ppo]

### 8.4 PPO 的優勢估計作為時間信用分配

PPO (Schulman et al., 2017, arXiv:1707.06347) 使用**廣義優勢估計 (Generalized Advantage Estimation, GAE)** 來執行時間信用分配：[^ppo][^gae]

```
Â_t = δ_t + (γλ) δ_{t+1} + (γλ)² δ_{t+2} + ...
其中 δ_t = r_t + γ V(s_{t+1}) − V(s_t)  為 TD 誤差
```

在 RLHF 脈絡中，獎勵通常是稀疏的（只有最終獎勵 `r_T` 非零）。GAE 把這個最終獎勵**沿時間軸向後傳播**——較早的 token 獲得最終優勢的折扣份額。價值函數 `V(s_t)` 學習預測從每個狀態（即生成序列的每個前綴）出發的期望未來報酬，而每一步的 TD 誤差告訴策略：在該步所選的 token 是優於還是劣於預期。[^ppo][^gae]

**但這只是近似**：GAE 假設馬可夫結構與平滑的價值函數。在 LLM 生成中，「狀態」是整個 token 前綴，是高維且非馬可夫的；價值函數是學習而得的近似，自助式估計會引入偏差。這正是 PPO 在 RLHF 中 token 級信用分配既嘈雜又樣本效率低的原因。[^ppo]

### 8.5 GRPO：群組相對策略最佳化

**GRPO (Group Relative Policy Optimization)** 由 **DeepSeekMath** 論文（Shao et al., 2024-02, arXiv:2402.03300）提出，是 PPO 的變體，其特色是**完全移除價值函數**，改以群組式基線 (group-based baseline) 取代。[^grpo]

**GRPO 如何做信用分配**：

1. 對給定提示 `q`，模型生成一**群** `G` 個回應 `{o_1, ..., o_G}`。
2. 每個回應由獎勵模型（或規則式獎勵）評分。
3. 每個回應 `o_i` 的**優勢**相對群組計算：

```
Â_i = ( r_i − μ_group ) / σ_group
```

其中 `μ_group` 與 `σ_group` 為群組內獎勵的平均值與標準差。

4. GRPO 的目標函數：

```
J_GRPO(θ) = E[ (1/G) Σ_i min( (π_θ(o_i|q) / π_θ_old(o_i|q)) Â_i , clip(...) ) ]
```

**對信用分配的關鍵創新**：GRPO 不學習價值函數 `V(s)`（那需要額外訓練一個 critic 網路），而是用**群組平均**作為基線。這是一種**蒙地卡羅基線**——藉由實際取樣多個回應並平均其獎勵，估計給定提示的期望報酬。[^grpo]

**優點**：無價值函數，因而無自助式估計偏差、無須訓練 critic、記憶體更省；群組基線不偏（是經驗平均而非學習估計）；天然適用於可驗證獎勵（如數學答案正確性）。

**缺點**：每個提示需生成多個回應（G 通常為 8–64），增加計算量；只在回應之間互相比較，而非絕對尺度；仍不提供 per-token 的信用分配（每個**回應**仍只有一個優勢值）。[^grpo]

GRPO 被用於 **DeepSeek-R1-Zero 與 DeepSeek-R1** (2025) 進行純 RL 式的推理能力提升，並由 HuggingFace 的 **Open-R1** 專案 (2025) 重現。[^deepseekr1][^openr1]

### 8.6 2022–2025 年 LLM 信用分配研究一覽

| 論文 | 年份 | 關鍵想法 |
|------|------|----------|
| *"Let's Verify Step by Step"* (OpenAI) | 2023 | PRM > ORM：步驟級監督在標註階段就解決信用分配 |
| *"Solving math word problems with process- and outcome-based feedback"* (Uesato et al.) | 2022 | 正確推理需要過程式監督，而非只有正確答案 |
| *"DeepSeekMath"*（提出 **GRPO**） | 2024 | 群組式基線取代價值函數，避免自助式估計 |
| *"Direct Preference Optimization" (DPO)* (Rafailov et al.) | 2023 | 完全移除 RL——無需信用分配，直接以閉式解做偏好最佳化 |
| *"DeepSeek-R1 / R1-Zero"* | 2025 | GRPO + 規則式可驗證獎勵；展現群組相對信用分配下的湧現推理行為 |
| **Open-R1** (HuggingFace) | 2025 | DeepSeek-R1 的開放重現；實作 GRPO 與可驗證獎勵以進行細粒度信用分配 |

**2024–2025 年的關鍵趨勢**：領域正從「學習式價值函數 (critic)」轉向——

- **群組相對基線**（GRPO）——取樣回應的經驗平均
- **過程獎勵模型**——稠密的步驟級監督
- **偏好式方法**（DPO、KTO）——完全避開 RL
- **可驗證獎勵**（程式執行、數學答案檢查）——為信用分配提供真值訊號[^dpo][^grpo][^deepseekr1]

---

## 九、多智能體強化學習中的信用分配

當**多個代理**在共享環境中互動時，信用分配問題變得更加複雜。核心問題是：當團隊收到**全域獎勵**（例如贏得遊戲）時，**哪個代理的行動應該負責**？此即**多智能體信用分配問題 (multi-agent credit assignment problem)**。[^marlwiki]

### 9.1 核心挑戰

在多智能體設定中：

- **聯合行動**決定結果，但個別代理需要**個別獎勵訊號**才能學習。
- 若天真地給每個代理相同的全域獎勵，會導致**偷懶代理 (lazy agents)**（搭便車）或**相對過度泛化 (relative overgeneralization)**（代理無法區分自身貢獻，學到次優策略）。
- 從任何單一代理的觀點來看，環境是**非平穩 (non-stationary)** 的（其他代理也在學習、策略也在改變），違反馬可夫性質，破壞獨立學習者的收斂保證。[^marlwiki]

### 9.2 反事實多智能體策略梯度 (COMA)

**COMA (Counterfactual Multi-Agent policy gradients)** 由 **Foerster 等人 (2018)** 在 *"Counterfactual Multi-Agent Policy Gradients"* 中提出，採用**集中訓練、分散執行 (CTDE)** 框架，並以**反事實基線 (counterfactual baseline)** 處理信用分配。[^coma]

其關鍵想法是：COMA 使用一個**集中式 critic**（訓練時可存取所有代理的觀察與行動）來估計聯合行動的 Q 函數。對每個代理 `i`，COMA 計算**優勢函數**：

```
A_i(s, a) = Q(s, a) − Σ_{a'_i} π_i(a'_i | s) · Q(s, (a_{−i}, a'_i))
```

這就是**反事實基線**：它問的是「相較於代理 `i` 採取平均行動，團隊因為代理 `i` 採取行動 `a_i` 而表現得更好（或更差）多少？」藉由減去此基線，COMA 隔離出每個代理對團隊獎勵的**個別貢獻**。[^coma]

COMA 的主要特點：

- **集中式 critic**：可存取全域狀態與所有代理的行動。
- **反事實優勢**：把信用分配給個別代理。
- **有效率**：為所有代理的行動計算基線只需 critic 網路一次前向傳遞。
- 使用代理間的**參數共享 (parameter sharing)** 加速學習。[^coma]

### 9.3 QMIX

**QMIX** 由 **Rashid 等人 (2018)** 在 *"QMIX: Monotonic Value Function Factorisation for Deep Multi-Agent Reinforcement Learning"* 中提出，採取不同路線：**值函數分解 (value function factorization)**。[^qmix]

其想法是：QMIX 學習一個**聯合行動價值函數** `Q_tot(s, a)`，它是個別代理 Q 函數 `Q_i(s, a_i)` 的**單調混合 (monotonic mixing)**：

```
Q_tot(s, a) = f( s, Q_1, Q_2, ..., Q_n )
```

其中 `f` 被約束為對每個 `Q_i` **單調遞增**（即 `∂Q_tot/∂Q_i ≥ 0`）。此單調性保證：

```
argmax_a Q_tot(s, a) = ( argmax_{a_1} Q_1(s, a_1), ..., argmax_{a_n} Q_n(s, a_n) )
```

換言之，每個代理可以貪婪地最大化自己的 Q 函數，而產生的聯合行動，與直接最大化聯合 Q 函數所得的結果相同。這使得**分散式執行**與**從聯合獎勵學習**得以並存。[^qmix]

QMIX 藉由**分解全域值函數**為個別成分，讓每個代理獲得反映其對團隊結果貢獻的「個人化」Q 值。混合網路（通常是一個以狀態為條件的超網路，hypernetwork）學習如何動態地權衡每個代理的貢獻。[^qmix]

### 9.4 方法比較

| 方法 | 做法 | 關鍵特徵 |
|------|------|----------|
| **VDN** (Value-Decomposition Networks) | 加總個別 Q 值 | `Q_tot = Σ Q_i` |
| **QMIX** | Q 值的單調混合 | `Q_tot = f(Q_i)`，且 `∂Q_tot/∂Q_i ≥ 0` |
| **COMA** | actor-critic 中的反事實優勢 | `A_i = Q(s,a) − E_{a'_i}[Q(s, (a_{−i}, a'_i))]` |

- **VDN** 適用於簡單任務，但因聯合 Q 函數只是簡單加總，無法表達代理之間的複雜互動。
- **QMIX** 比 VDN 更具表達力（混合網路可表達非線性關係），同時透過單調性保證分散式執行。
- **COMA** 使用策略梯度（非 Q 學習），透過反事實推理直接估計個別優勢，彈性較高但計算成本也較大。[^marlwiki][^coma][^qmix]

---

## 十、統整視角

信用分配問題在多個層次上展現，但共享相同的基本結構：

```mermaid
graph LR
    A["行為層<br/>Hull (1943)"] --> B["計算層<br/>Sutton (1988)"]
    B --> C["神經層<br/>Schultz, Dayan,<br/>Montague (1997)"]
    C --> D["多主體層<br/>Foerster / Rashid<br/>(2018)"]
    A --- A1["延遲獎勵如何強化<br/>最初的正確反應？"]
    B --- B1["TD(λ) 與適格度軌跡<br/>如何跨時間分配信用？"]
    C --- C1["多巴胺如何編碼預測誤差，<br/>並經突觸標記修改正確突觸？"]
    D --- D1["只收到全域獎勵的團隊，<br/>如何學習哪個代理負責？"]
```

所有層次共享同樣的結構：**因果與結果之間存在時間落差，因此需要某種記憶（trace／tag）與某種教學訊號（error／advantage），才能正確地把信用歸還給真正負責的事件。**[^rlwiki][^tdwiki]

在深度學習與現代 LLM 訓練中，這個問題則進一步分化為：**時間上**如何把延遲獎勵分配給每個 token（TD／GAE、PRM、GRPO），以及**結構上**如何把誤差歸因於每個權重（反向傳播、注意力）。[^ppo][^grpo][^backpropwiki][^attention]

---

## 十一、來源反思

撰寫本報告時，使用了多個來源，並對其性質做以下反思：

- **一級文獻 vs. 百科條目**：Minsky (1961)、Sutton (1988)、Schultz 等人 (1997)、Foerster 等人 (2018)、Rashid 等人 (2018) 等為一級文獻；Wikipedia 條目則為二級彙整。本報告的核心主張均以可追溯至原始論文者為優先，百科條目主要用於交叉印證與補充背景。
- **Minsky 1961 的原文取得限制**：原始 PDF（`web.mit.edu` 與 IEEE 連結）在本次檢索中未能完整取得全文，部分內容是依據大量二手引用（含哈佛 cs249r 教材與 Sutton & Barto 教科書）交叉驗證。「Minsky 命名此問題」此一事實有高度一致的來源支持，但其**確切措辭**未能直接引證。
- **時效性**：第八節所引的 LLM 訓練研究（GRPO、DeepSeek-R1、Open-R1）為 2024–2025 年的快速演進領域，結論可能隨新研究而變動；本報告已標註各來源年份供讀者判斷。
- **領域偏誤**：多數英文文獻以強化學習與神經科學為主軸，本報告已刻意納入結構信用分配（反向傳播）與多智能體觀點，以避免單一視角。
- **未經發明**：所有引用皆對應真實可查的來源；凡未能取得直接來源者，均於文中明確標示。

---

## 參考文獻

[^minsky]: Minsky, M. (1961). Steps toward artificial intelligence. *Proceedings of the IRE, 49*(1), 8-30. Retrieved 2026-11-12, from https://web.mit.edu/6.803/pdf/steps.pdf

[^suttonbarto]: Sutton, R. S., & Barto, A. G. (2018). *Reinforcement learning: An introduction* (2nd ed.). MIT Press. Retrieved 2026-11-12, from http://www.incompleteideas.net/book/the-book.html

[^sutton1988]: Sutton, R. S. (1988). Learning to predict by the methods of temporal differences. *Machine Learning, 3*(1), 9-44. Retrieved 2026-11-12, from https://link.springer.com/article/10.1007/BF00115009

[^sutton1984]: Sutton, R. S. (1984). *Temporal credit assignment in reinforcement learning* (Doctoral dissertation). University of Massachusetts, Amherst. Retrieved 2026-11-12, from https://scholarworks.umass.edu/dissertations/AAI8419448/

[^rlwiki]: Reinforcement learning. (n.d.). In *Wikipedia*. Retrieved 2026-11-12, from https://en.wikipedia.org/wiki/Reinforcement_learning

[^tdwiki]: Temporal difference learning. (n.d.). In *Wikipedia*. Retrieved 2026-11-12, from https://en.wikipedia.org/wiki/Temporal_difference_learning

[^backpropwiki]: Backpropagation. (n.d.). In *Wikipedia*. Retrieved 2026-11-12, from https://en.wikipedia.org/wiki/Backpropagation

[^hull]: Hull, C. L. (1943). *Principles of behavior: An introduction to behavior theory*. New York, NY: Appleton-Century-Crofts. Retrieved 2026-11-12, from https://archive.org/details/principlesofbeha0000hull

[^rescorla]: Rescorla-Wagner model. (n.d.). In *Wikipedia*. Retrieved 2026-11-12, from https://en.wikipedia.org/wiki/Rescorla%E2%80%93Wagner_model

[^schultz]: Schultz, W., Dayan, P., & Montague, P. R. (1997). A neural substrate of prediction and reward. *Science, 275*(5306), 1593-1599. Retrieved 2026-11-12, from https://www.science.org/doi/10.1126/science.275.5306.1593

[^montague]: Montague, P. R., Dayan, P., & Sejnowski, T. J. (1996). A framework for mesencephalic dopamine systems based on predictive Hebbian learning. *Journal of Neuroscience, 16*(5), 1936-1947. Retrieved 2026-11-12, from https://www.jneurosci.org/content/16/5/1936

[^hebbian]: Hebbian theory. (n.d.). In *Wikipedia*. Retrieved 2026-11-12, from https://en.wikipedia.org/wiki/Hebbian_theory

[^attention]: Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., Kaiser, L., & Polosukhin, I. (2017). Attention is all you need. *Advances in Neural Information Processing Systems, 30*. Retrieved 2026-11-12, from https://arxiv.org/abs/1706.03762

[^ppo]: Schulman, J., Wolski, F., Dhariwal, P., Radford, A., & Klimov, O. (2017). Proximal policy optimization algorithms. *arXiv preprint arXiv:1707.06347*. Retrieved 2026-11-12, from https://arxiv.org/abs/1707.06347

[^gae]: Schulman, J., Moritz, P., Levine, S., Jordan, M., & Abbeel, P. (2016). High-dimensional continuous control using generalized advantage estimation. *arXiv preprint arXiv:1506.02438*. Retrieved 2026-11-12, from https://arxiv.org/abs/1506.02438

[^instructgpt]: Ouyang, L., Wu, J., Jiang, X., Almeida, D., Wainwright, C., Mishkin, P., ... & Lowe, R. (2022). Training language models to follow instructions with human feedback. *arXiv preprint arXiv:2203.02155*. Retrieved 2026-11-12, from https://arxiv.org/abs/2203.02155

[^anthropic]: Bai, Y., Jones, A., Ndousse, K., Askell, A., Chen, A., DasSarma, N., ... & Kaplan, J. (2022). Training a helpful and harmless assistant with reinforcement learning from human feedback. *arXiv preprint arXiv:2204.05862*. Retrieved 2026-11-12, from https://arxiv.org/abs/2204.05862

[^rlhfwiki]: Reinforcement learning from human feedback. (n.d.). In *Wikipedia*. Retrieved 2026-11-12, from https://en.wikipedia.org/wiki/Reinforcement_learning_from_human_feedback

[^lightman]: Lightman, H., Kosaraju, V., Burda, Y., Edwards, H., Baker, B., Lee, T., ... & Cobbe, K. (2023). Let's verify step by step. *arXiv preprint arXiv:2305.20050*. Retrieved 2026-11-12, from https://arxiv.org/abs/2305.20050

[^uesato]: Uesato, J., Kushman, N., Kumar, R., Song, F., Siegel, N., Wang, L., ... & Irving, G. (2022). Solving math word problems with process- and outcome-based feedback. *arXiv preprint arXiv:2211.14275*. Retrieved 2026-11-12, from https://arxiv.org/abs/2211.14275

[^grpo]: Shao, Z., Wang, P., Zhu, Q., Xu, R., Song, J., Bi, X., ... & Guo, D. (2024). DeepSeekMath: Pushing the limits of mathematical reasoning in open language models. *arXiv preprint arXiv:2402.03300*. Retrieved 2026-11-12, from https://arxiv.org/abs/2402.03300

[^deepseekr1]: DeepSeek-AI. (2025). DeepSeek-R1: Incentivizing reasoning capability in LLMs via reinforcement learning. *arXiv preprint arXiv:2501.12948*. Retrieved 2026-11-12, from https://arxiv.org/abs/2501.12948

[^dpo]: Rafailov, R., Sharma, A., Mitchell, E., Ermon, S., Manning, C. D., & Finn, C. (2023). Direct preference optimization: Your language model is secretly a reward model. *arXiv preprint arXiv:2305.18290*. Retrieved 2026-11-12, from https://arxiv.org/abs/2305.18290

[^openr1]: Hugging Face. (2025). *Open R1: A fully open reproduction of DeepSeek-R1*. Retrieved 2026-11-12, from https://github.com/huggingface/open-r1

[^coma]: Foerster, J. N., Farquhar, G., Afouras, T., Nardelli, N., & Whiteson, S. (2018). Counterfactual multi-agent policy gradients. *Proceedings of the 35th International Conference on Machine Learning (PMLR 80)*, 2974-2983. Retrieved 2026-11-12, from https://proceedings.mlr.press/v80/foerster18a.html

[^qmix]: Rashid, T., Samvelyan, M., de Witt, C. S., Farquhar, G., Foerster, J., & Whiteson, S. (2018). QMIX: Monotonic value function factorisation for deep multi-agent reinforcement learning. *arXiv preprint arXiv:1803.11485*. Retrieved 2026-11-12, from https://arxiv.org/abs/1803.11485

[^marlwiki]: Multi-agent reinforcement learning. (n.d.). In *Wikipedia*. Retrieved 2026-11-12, from https://en.wikipedia.org/wiki/Multi-agent_reinforcement_learning

[^perceptrons]: Minsky, M., & Papert, S. (1969). *Perceptrons: An introduction to computational geometry*. Cambridge, MA: MIT Press. Retrieved 2026-11-12, from https://mitpress.mit.edu/9780262534772/perceptrons/
