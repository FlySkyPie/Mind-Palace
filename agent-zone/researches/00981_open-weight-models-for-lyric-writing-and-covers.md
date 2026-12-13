# 可處理「填詞」與「翻唱」的開放權重模型調查

## 摘要

本報告調查截至 2026 年底，可用於兩類音樂／歌唱任務的**開放權重（open-weight）**模型：一是**填詞**（以中文、粵語創作歌詞，即歌詞生成），二是**翻唱**（把一首歌轉換成另一位歌手的音色，包含歌聲轉換與全曲重製）。報告將任務拆為三個層次：(1) 用大型語言模型（LLM）寫詞、(2) 用歌唱聲音轉換（SVC）模型替換音色、(3) 用全曲生成（lyrics-to-song）模型從歌詞直接產生帶人聲的完整歌曲。每一節均附模型名稱、授權條款、參數量與 GitHub 星數，並在文末給出可實際落地的組合流程。

> 名詞說明：**填詞**指為既有旋律撰寫或改寫歌詞；**翻唱**在 AI 語境下通常指「歌唱聲音轉換（Singing Voice Conversion, SVC）」，即保留原曲的旋律、歌詞與節奏，只把演唱者的音色換成目標歌手。

---

## 1. 任務拆解

```mermaid
graph LR
    A["已有歌詞文字"] -->|填詞任務| B["LLM 歌詞生成"]
    C["既有歌曲音訊"] -->|翻唱任務| D["SVC 歌唱聲音轉換"]
    B --> E["完整歌曲"]
    D --> E
    F["風格提示 + 歌詞"] -->|全曲生成| E
```

三個子任務對應三類不同的模型，實務上經常串接使用（見第 5 節）。

---

## 2. 填詞：適合中文歌詞創作的大型語言模型

### 2.1 評測基準現況

目前**並不存在**專門針對「現代流行歌詞」的標準化公開評測。最接近的是「知音（Zhiyin）」中文寫作評測，其中第 14 項任務即為**歌詞創作**，題目要求模型以「思念家鄉」為主題寫出 4 至 6 行主歌，強調畫面感而非嚴格押韻[^zhiyin]。此外，古典詩詞對句、格律基準也被視為可遷移到歌詞寫作的技能[^poetry]。

知音評測以 GPT-4.1 為基準（基準分 5.0），由 O3 裁判就六個維度評分；其中「風格（Style）」與「創意（Creativity）」兩個維度最貼近填詞需求[^zhiyin]。

### 2.2 模型比較

下表整理在中文寫作／歌詞相關評測中表現較佳的**開放權重**模型：

| 模型 | 參數 | 授權 | 知音總分 | 風格 | 創意 | 備註 |
|---|---|---|---|---|---|---|
| DeepSeek-R1-0528 | 671B MoE（啟動 37B） | 開放權重（MIT 類） | 7.14 | 7.09 | 7.60 | 開放模型中總分最高[^zhiyin] |
| GLM-5 | 未公開 | 開放權重 | 7.04 | 7.11 | 7.19 | 工具呼叫與結構化輸出穩定[^zhiyin] |
| Qwen3-235B-Thinking | 235B | Apache 2.0 | 6.52 | 7.22 | 7.75 | 風格與創意單項最高[^zhiyin] |
| Qwen3-32B-Thinking | 32B | Apache 2.0 | 6.55 | 7.13 | 7.52 | 消費級硬體可跑（量化後）[^zhiyin] |
| DeepSeek-V3-0324 | 671B MoE | 開放權重（MIT 類） | 6.46 | 6.83 | 7.14 | 通用表現均衡[^zhiyin] |
| Qwen3-30B-A3B-Thinking | 30B MoE（啟動 3B） | Apache 2.0 | 6.01 | 6.52 | 6.84 | 效率型 MoE[^zhiyin] |
| Qwen3-8B | 8B | Apache 2.0 | 4.56 | 4.55 | 4.71 | 輕量、易部署[^zhiyin] |

在古典詩詞基準（70 題，含對句、補句、辨識）上，DeepSeek 的 deepseek-chat 以 32.86% 正確率居首，其次為 01.AI 的 yi-lightning（31.43%），皆高於 GPT-4o 的 22.86%[^poetry]。

### 2.3 觀察與限制

- **「Thinking」變體明顯優於基礎變體**：在創意寫作上，推理型變體的風格分數普遍高出同家族基礎模型約 1 至 2 分[^zhiyin]。
- **學術面**：LyriCo 提出以控制符號（段落結構、行數、行長、韻腳）微調解碼器模型，是少見直接針對中文歌詞結構約束的研究，方法與模型無關，可套用於任何開放權重 LLM[^lyrico]。
- **批判反思**：上述評測多由第三方排行榜或單一研究室產出，樣本量小、更新頻繁，且部分模型（如 Kimi 大型版本、GLM-5 系列）的「開放權重」程度與實際授權細節未完全透明[^zhiyin][^bestllm]。實際選型建議以自身語料做小規模人工盲測。

---

## 3. 翻唱：歌唱聲音轉換（SVC）模型

### 3.1 模型比較

| 模型 | 星數 | 授權 | 零樣本 VC | 語言 | 狀態 |
|---|---|---|---|---|---|
| RVC（Retrieval-based Voice Conversion） | 39.6k | MIT | 否（需約 10 分鐘資料訓練） | 語言無關（保留內容語言） | 活躍[^rvc] |
| GPT-SoVITS | 64.2k | MIT | 是（5 秒參考做 TTS；1 分鐘做少樣本） | 中、英、日、韓、粵語 | 活躍（已至 v5）[^gptsovits] |
| SoulX-Singer / SoulX-Singer-SVC | 1.1k | Apache 2.0 | 是（真正零樣本 SVC） | 普通話、英語、粵語 | 2026-02 發布，SVC 於 2026-03 追加[^soulx] |
| Seed-VC | 3.9k | GPL-3.0 | 是（1–30 秒參考） | 語言無關 | 2025-11 已封存[^seedvc] |
| so-vits-svc | 28.0k | AGPL-3.0 | 否 | 中／日為主 | 2023-11 已封存[^sovits] |
| DDSP-SVC | 2.7k | MIT | 否 | 語言無關 | 活躍，硬體門檻最低[^ddsp] |
| HQ-SVC | 130 | 未指定 | 是 | 語言無關（中英訓練） | AAAI 2026，極新[^hqsvc] |
| DiffSinger（OpenVPI） | 3.3k | Apache 2.0 | 不適用（屬 SVS） | 中、日、英 | 活躍[^diffsinger] |
| OpenUtau | 4.7k | MIT | 不適用（屬編輯器） | 中、日、英、韓、俄 | 活躍[^openutau] |

### 3.2 關鍵區別

- **SVC（聲音轉換）**：輸入一段既有歌聲，輸出「同一首歌、不同音色」。RVC、Seed-VC、DDSP-SVC、SoulX-Singer-SVC 屬此類，是「翻唱」最直接的工具。
- **SVS（歌聲合成）**：從樂譜（MIDI）與歌詞合成歌聲，DiffSinger、SoulX-Singer（主模型）屬此類，適合原創而非翻唱。
- **編輯器**：OpenUtau 是 UTAU/Vocaloid 類的合成編輯器，可掛載 DiffSinger 等引擎，適合以 MIDI 手工製作翻唱[^openutau]。

### 3.3 翻唱工作流建議

對多數使用者，最成熟的路線是 **人聲分離 → 以 RVC 或 GPT-SoVITS 做音色轉換**；追求零樣本、免訓練者，則可考慮 2026 年的 **SoulX-Singer-SVC**（Apache 2.0，支援粵語，且不需歌詞或 MIDI 轉錄）[^soulx]。

---

## 4. 全曲生成：從歌詞直接產生帶人聲的完整歌曲

此類模型（lyrics-to-song）輸入「歌詞 ＋ 風格提示」，輸出含人聲與伴奏的完整歌曲，適合「原創填詞＋演唱」一次到位。

| 模型 | 星數 | 授權 | 支援人聲／歌詞 | 中文／粵語 | 參考音訊／翻唱 | 備註 |
|---|---|---|---|---|---|---|
| ACE-Step 1.5 | 15.9k | MIT | 是（50+ 語言） | 是 | 是（cover、參考音訊、repaint） | <2 秒／首（A100），<4GB VRAM 可跑[^acestep] |
| YuE2 | 14.0k | 程式碼 Apache 2.0／權重 CC BY-NC 4.0 | 是 | 是 | 是（零樣本翻唱，經 SheetSage2 轉譜） | 2026-09 發布，品質對標 Suno v5/v6[^yue] |
| DiffRhythm | 2.4k | Apache 2.0 | 是（LRC 歌詞） | 是（中文團隊開發） | 是（參考 WAV） | 首個開源擴散式全曲生成，4m45s 約 10 秒[^diffrhythm] |
| SongGeneration / LeVo 2 | 少於 100 | 自訂（僅學術研究） | 是 | 是（v2 多語） | 是（提示音訊） | 騰訊 AI Lab，4B，歌詞準確度佳[^levo] |
| SongGen | 321 | Apache 2.0 | 是 | 否（僅英文） | 是（3 秒聲音克隆） | ICML 2025，僅 30 秒、英文[^songgen] |
| JAM / Jamify | 175 | 自訂＋Stability（非商用） | 是（詞／音素級對齊） | 否（英文） | 是（需參考音訊） | TangoFlux 後續作，530M[^jam] |
| TangoFlux | 890 | Stability 社群授權（非商用） | **否** | 否 | 否 | 純文字轉音訊（音效、loop）[^tangoflux] |
| Stable Audio Open | 3.9k（工具庫） | Stability 社群授權 | **否** | 否 | 否 | 官方明言「無法產生真實人聲」[^saopen] |
| MusicGen（AudioCraft） | 24.0k | 程式碼 MIT／權重 CC BY-NC 4.0 | **否** | 否 | 旋律條件（非翻唱） | 訓練資料已移除人聲[^musicgen] |

### 觀察與批判反思

- **真正「開放且可商用」的全曲生成模型很少**。ACE-Step 1.5（MIT）與 DiffRhythm（Apache 2.0）是目前授權最寬鬆者；YuE2 權重為非商用；TangoFlux、Stable Audio Open、MusicGen 皆不支援人聲或不支援商用[^acestep][^diffrhythm][^yue]。
- **常見誤解**：MusicGen、Stable Audio Open、TangoFlux 常被誤列為「歌曲生成」，但官方文件明確指出不產生真實人聲或訓練時已移除人聲，實際上僅能做器樂或音效[^saopen][^musicgen]。
- **MOSS-Music** 亦常被誤認：它是「音樂**理解**」模型（歌詞轉錄、調性分析、音樂問答），並非生成模型[^mossmusic]。
- **時效性風險**：本領域 2026 年迭代極快，多個模型（SoulX-Singer、YuE2、ACE-Step 1.5、DiffRhythm 2）皆為近期發布，星數與授權日後可能變動，採用前應再次確認官方倉庫現況[^soulx][^yue][^acestep]。

---

## 5. 建議組合流程

若目標是「自己填詞、並產出翻唱成品」，可串接如下：

```mermaid
graph TD
    A["主題／動機"] --> B["LLM 填詞<br/>DeepSeek-R1 或 Qwen3-32B-Thinking"]
    B --> C["既有伴奏音訊"]
    C --> D["人聲分離<br/>（取原唱或參考人聲）"]
    D --> E["SVC 音色轉換<br/>RVC / GPT-SoVITS / SoulX-Singer-SVC"]
    E --> F["混音輸出"]
    B --> G["或：全曲生成<br/>ACE-Step 1.5 / YuE2"]
    G --> F
```

- **寫詞**：優先 **DeepSeek-R1** 或 **Qwen3-32B-Thinking**（Apache 2.0，可在本地或自架服務執行）[^zhiyin]。
- **翻唱（音色轉換）**：成熟選 **RVC** 或 **GPT-SoVITS**；要零樣本、免訓練且需粵語，選 **SoulX-Singer-SVC**[^rvc][^gptsovits][^soulx]。
- **一站式原創**：**ACE-Step 1.5**（MIT、支援 50+ 語言與粵語、硬體需求低）為目前最實用的開放權重選擇[^acestep]。

---

## 6. 結論

1. **填詞**：沒有專用基準，但 **DeepSeek-R1** 與 **Qwen3-32B-Thinking** 在中文寫作評測中領先，且皆為寬鬆授權的開放權重模型[^zhiyin]。
2. **翻唱**：**RVC**（39.6k⭐, MIT）與 **GPT-SoVITS**（64.2k⭐, MIT）是社群最成熟的音色轉換方案；**SoulX-Singer-SVC**（Apache 2.0）是 2026 年最新的零樣本、粵語支援選項[^rvc][^gptsovits][^soulx]。
3. **全曲生成**：真正開放且可商用的選擇有限，**ACE-Step 1.5**（MIT）與 **DiffRhythm**（Apache 2.0）最實用；**YuE2** 品質高但權重非商用[^acestep][^diffrhythm][^yue]。
4. 採用前務必以官方倉庫確認識權、星數與發佈狀態，因該領域變化極快。

---

## 參考文獻

[^zhiyin]: zake7749. (n.d.). *Zhiyin: Chinese LLM writing benchmark* [電腦軟體]. Retrieved 2026-12-13, from https://github.com/zake7749/Chinese-Writing-Bench

[^poetry]: happyme531. (n.d.). *Classical Chinese poetry benchmark 70* [資料集]. Retrieved 2026-12-13, from https://huggingface.co/datasets/happyme531/classical-chinese-poetry-benchmark-70

[^lyrico]: LyriCo: Controllable Chinese lyric generation with large language models. (n.d.). Retrieved 2026-12-13, from https://openreview.net/forum?id=hMN2wevLFA

[^bestllm]: bestllmmodels.com. (n.d.). *Best LLM for writing*. Retrieved 2026-12-13, from https://bestllmmodels.com/zh-hans/best-llm-for-writing

[^rvc]: RVC-Project. (2023). *Retrieval-based voice conversion WebUI* [電腦軟體]. Retrieved 2026-12-13, from https://github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI

[^gptsovits]: RVC-Boss. (2024). *GPT-SoVITS* [電腦軟體]. Retrieved 2026-12-13, from https://github.com/RVC-Boss/GPT-SoVITS

[^soulx]: Soul-AILab. (2026). *SoulX-Singer: Towards high-quality zero-shot singing voice synthesis* [電腦軟體]. Retrieved 2026-12-13, from https://github.com/Soul-AILab/SoulX-Singer

[^seedvc]: Plachtaa. (2024). *Seed-VC* [電腦軟體]. Retrieved 2026-12-13, from https://github.com/Plachtaa/seed-vc

[^sovits]: svc-develop-team. (2022). *SoftVC VITS singing voice conversion* [電腦軟體]. Retrieved 2026-12-13, from https://github.com/svc-develop-team/so-vits-svc

[^ddsp]: yxlllc. (2022). *DDSP-SVC* [電腦軟體]. Retrieved 2026-12-13, from https://github.com/yxlllc/DDSP-SVC

[^hqsvc]: ShawnPi233. (2025). *HQ-SVC* [電腦軟體]. Retrieved 2026-12-13, from https://github.com/ShawnPi233/HQ-SVC

[^diffsinger]: openvpi. (2021). *DiffSinger* [電腦軟體]. Retrieved 2026-12-13, from https://github.com/openvpi/DiffSinger

[^openutau]: OpenUtau. (2021). *OpenUtau* [電腦軟體]. Retrieved 2026-12-13, from https://github.com/openutau/OpenUtau

[^acestep]: ACE-Music. (2026). *ACE-Step 1.5* [電腦軟體]. Retrieved 2026-12-13, from https://github.com/ace-step/ACE-Step-1.5

[^yue]: multimodal-art-projection. (2026). *YuE* [電腦軟體]. Retrieved 2026-12-13, from https://github.com/multimodal-art-projection/YuE

[^diffrhythm]: ASLP-lab. (2025). *DiffRhythm* [電腦軟體]. Retrieved 2026-12-13, from https://github.com/ASLP-lab/DiffRhythm

[^levo]: Tencent AI Lab. (2025). *SongGeneration / LeVo* [電腦軟體]. Retrieved 2026-12-13, from https://github.com/AMAImedia/SongGeneration2-LeVo2

[^songgen]: LiuZH-19. (2025). *SongGen* [電腦軟體]. Retrieved 2026-12-13, from https://github.com/LiuZH-19/SongGen

[^jam]: declare-lab. (2025). *JAM / Jamify* [電腦軟體]. Retrieved 2026-12-13, from https://github.com/declare-lab/jamify

[^tangoflux]: declare-lab. (2024). *TangoFlux* [電腦軟體]. Retrieved 2026-12-13, from https://github.com/declare-lab/TangoFlux

[^saopen]: Stability AI. (2024). *Stable audio open 1.0* [電腦軟體]. Retrieved 2026-12-13, from https://huggingface.co/stabilityai/stable-audio-open-1.0

[^musicgen]: Meta AI. (2023). *AudioCraft: MusicGen* [電腦軟體]. Retrieved 2026-12-13, from https://github.com/facebookresearch/audiocraft

[^mossmusic]: OpenMOSS. (2026). *MOSS-Music* [電腦軟體]. Retrieved 2026-12-13, from https://github.com/OpenMOSS/MOSS-Music
