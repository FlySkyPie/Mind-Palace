# 評估「複製或移植 chibi-tts 方法，建構台灣華語版本」的可行性

## 摘要

`chibi-tts` 是一個 4.5M 參數的小型日語 TTS：文字經 `chibi-yomi` 轉成帶音高值的 phoneme 後，由 Transformer encoder、duration predictor、prosody Transformer、acoustic Transformer 與 source-filter vocoder 合成 24 kHz 語音；訓練資料則由較大的教師模型 `Irodori-TTS v4.1-Small` 合成，再以多階段音素驗證、對齊與頻譜損失訓練學生模型[^repo][^hf][^readme]。其模型權重可量化為 int4 GGUF（約 3.1 MB），並透過 Rust/WebAssembly 的 `chibi-runtime` 在瀏覽器單執行緒執行[^hf][^runtime]。

把這個方法移植到台灣華語（zh-TW）**在技術上可行，但不是「換一個前端字典」即可完成，而是需要「重訓模型」**。可重用的部分是 Transformer block、source-filter vocoder、duration／prosody／acoustic 分解、訓練配方、損失函數與 `chibi-runtime` 的動態維度讀取機制[^model][^train][^runtime]；不可直接重用或必須重做的就是日語專用的 `chibi-yomi` 前端、日語 phoneme 集合與 devoice 規則、日語教師模型、日語 HuBERT 對齊器與日語評測流程[^yomi][^text][^agents]。台灣華語另有聲調（含輕聲與變調）、破音字、台灣讀音差異、中英夾雜與文字正規化等需求，必須重新設計前端表徵與訓練資料[^twmandarin][^wikipedia-tones][^paddlespeech]。

教師模型方面，原專案的 `Irodori-TTS` 是日語專用，不能直接產生華語訓練語料[^irodori41]；但 2025–2026 年已有數個可作為台灣華語教師或基線的開源模型：`BreezyVoice`（MediaTek Research，Apache-2.0，台灣華語適配，支援注音控制與 zero-shot cloning）[^breezy][^breezyhf]、`BlueMagpie-TTS`（OpenFormosa，Apache-2.0 權重，台灣華語與中英夾雜，但內附 speaker vectors 僅限研究）[^bluemagpie][^bluemagpiehf]、`CosyVoice 3`（Apache-2.0，0.5B，華語與多方言，需再適配台灣腔）[^cosyvoice][^cosyvoice3]、`Spark-TTS`（Apache-2.0，0.5B，中英雙語）等[^spark]。另有 `Common Voice 25 zh-TW` 經口音篩選後的 117.9 小時、126,273 clips、2,156 位說話者、CC0 的台灣華語資料集，可用於教師適配、評估或聲線參考[^cvtw]。

綜合評估：**技術可行性高、工程工作量中高、法務與品質風險中等**。若目標是重現「4.5M 參數、可在瀏覽器或邊緣裝置執行的台灣華語 TTS」，建議走「以現有台灣華語 TTS 為教師 → 重訓 chibi-tts 風格學生模型 → 再移植前端與 runtime」的路線；若目標只是短期內取得可用的台灣華語 TTS，直接使用 `BreezyVoice` 或 `BlueMagpie-TTS` 會比從零移植更快[^breezy][^bluemagpie]。

## 一、chibi-tts 方法論重點

### 1.1 系統與模型規格

`chibi-tts` 的定位是「文字進、24 kHz 語音出」的小型日語語音合成器，模型約 4.5M 參數；float32 checkpoint 約 18.2 MB，int8 GGUF 約 5.1 MB，int4 GGUF 約 3.1 MB[^repo][^hf]。其推論流程如下[^readme][^model]：

```mermaid
flowchart TD
    A[日語文字] --> B[句子切分]
    B --> C[chibi-yomi<br/>讀音與音高重音]
    C --> D[phoneme symbols<br/>pitch 0-3<br/>devoiced vowel 規則]
    D --> E[Transformer Text Encoder<br/>4 layers]
    E --> F[Duration Predictor]
    F --> G[Frame Expansion<br/>hop 256 samples]
    G --> H[Prosody Transformer<br/>2 layers]
    H --> I[Acoustic Transformer<br/>5 layers]
    I --> J[Source-Filter Vocoder]
    J --> K[24 kHz 波形]
```

核心設定包括：hidden size 192、4 個 attention heads、FFN 640、depthwise conv kernel 7、encoder／prosody／acoustic 層數 4／2／5、dropout 0.1；vocoder 的 harmonic 分支使用 FFT 512／hop 128、noise 分支使用 FFT 256／hop 64，causal／anticausal／noise cepstrum 分別為 80／16／32 維[^config][^model]。音高輸入使用 0 到 3 的類別（0 為非 phone、1 為低、2 為高、3 為帶下降），文字符號表共 37 個，包含日語 phoneme、`<bos>`、`<eos>`、`<sp>`、`<unk>`、`?`、`!` 等[^text][^model]。模型以 source-filter vocoder 取代常見的神經 vocoder：harmonic 分支以最小相位與最大相位 cepstral filter 濾週期脈衝列，noise 分支以最小相位 filter 濾白噪音，兩者相加形成語音[^model][^readme]。

### 1.2 訓練配方

已發布模型使用 16,144 個 clips、兩個聲線（yamato 與 mio）訓練，訓練 100,000 steps，約在單張 L40S GPU 上 3.8 小時[^readme][^hf]。資料由教師模型 `Irodori-TTS v4.1-Small` 合成，並以 HuBERT phoneme CTC 模型檢查音素、以 `Qwen3-ASR-1.7B` 二次檢查誤讀、以 `torchfcpe` 追蹤 F0；對齊後再抽取 log-mel、F0、voicing 與 energy 特徵[^hf][^agents]。訓練損失包含 duration MSE／pause BCE、pitch MAE、pitch spread MAE、voicing BCE、energy MAE、mel MAE、multi-resolution STFT loss、log-mel distance，以及從第 8,000 step 開始的 GAN 對抗損失；GAN 使用 5 個 period discriminator 與 3 個 spectrogram discriminator[^train][^losses]。這種配方把「音素長度、frame 級韻律、mel 表徵、波形頻譜」同時納入監督[^train]。

### 1.3 哪些部分是語言無關，哪些是日語專用

`chibi-tts` 的 Transformer block、duration／prosody／acoustic 分解、source-filter vocoder、訓練損失與 `chibi-runtime` 的 GGUF 讀取大致是語言無關的：`chibi-runtime` 會從 GGUF metadata 動態讀取 channels、layers、symbols、pitch_values、voices 等設定，權重形狀也依設定驗證[^runtime]。但以下部分明確是日語專用：

- **前端 `chibi-yomi`**：以 Transformer encoder＋CTC reading head＋accent head 預測日語 kana 讀音與音高重音，訓練資料是日語 Wikipedia 3,100 萬句與 LLM 合成資料[^yomi][^yomihf]。它的輸出格式、音高類別與字典都是日語設計。
- **文字處理**：`text.py` 的 37 個符號、`devoice-v2` 規則、句子切分規則與 input layout `ja-l1-1` 都是日語專用[^text][^agents]。
- **教師模型**：`Irodori-TTS` 是日語專用的 RF-DiT，不能直接合成華語[^irodori41][^irodori4]。
- **對齊與評估**：日語 HuBERT phoneme CTC 模型、日語 phoneme 對齊與 PER 評估都無法直接用於華語[^agents][^evaluate]。
- **Runtime 固定檢查**：`chibi-runtime` 對 TTS 要求 `input.layout = "ja-l1-1"`、`input.devoice = "devoice-v2"`，且對 `NOT_PHONES`、`VOWELS`、`EDGES` 等符號分類有程式內清單；移植時需要新增 zh-TW layout 與分類[^runtime]。

## 二、台灣華語的技術需求

### 2.1 音韻與聲調

台灣華語與北京普通話在語音上有可觀差異。Wikipedia 整理指出，約 18% 的 7,000 個常用字在國語與普通話標準讀音不同[^twmandarin]；例如「垃圾」在台灣讀 lèsè、普通話讀 lājī，「企業」的「企」台灣讀 qì、普通話讀 qǐ，「期」台灣讀 qí、普通話讀 qī，「識」台灣讀 shì、普通話讀 shí，「微」台灣讀 wéi、普通話讀 wēi，「和」作連詞時台灣可讀 hàn[^twmandarin]。聲調方面，台灣華語的第二聲調形較低、第三聲不上升、整體音高範圍較窄；台灣華語的輕聲使用頻率較普通話低，兒化音少見，且許多台灣說話者會把 zh／ch／sh 與 z／c／s 合流[^twmandarin][^wikipedia-tones]。這些差異會直接影響 G2P 字典、音高目標與聽感評測。

### 2.2 標音、變調與破音字

台灣華語的標準標音可使用注音符號（Bopomofo／Zhuyin），其音節由聲母、韻母與聲調組成；普通話則常用拼音。兩者音素清單相近，但符號系統與教學慣例不同[^bopomofo]。對 TTS 而言，輸入表徵最好直接採用「聲母／韻母／聲調」或等價的 phoneme＋tone 序列，而不是只給漢字或拼音字母，這樣才能把台灣讀音與變調明確傳給聲學模型[^pypinyin][^g2pw]。

台灣華語的聲調變化至少包含：

- **第三聲變調**：兩個第三聲相連時，前一個變第二聲，例如「你好」由 nǐ hǎo 變 ní hǎo；三個第三聲依结构不同有不同變調[^paddlespeech][^sandhi]。
- **「一」與「不」變調**：「一」在第四聲前變第二聲、在第一／二／三聲前變第四聲；「不」在第四聲前變第二聲[^paddlespeech][^sandhi]。
- **輕聲與台灣習慣**：台灣華語的輕聲分布與普通話不同，部分在普通話中輕讀的詞在台灣仍保留本調[^twmandarin]。

破音字（多音字）是另一個核心問題。台灣華語的破音字在不同語境有不同讀音，例如「和」在連詞與「和平」中讀音不同，「質量」在台灣多指 mass 而非 quality[^twmandarin]。現有開源工具中，`pypinyin` 提供詞組字典、變調選項與注音輸出，`g2pW` 以 BERT 進行上下文破音字消歧並支援繁體中文與注音，`OpenCC` 可做簡繁與台灣詞彙轉換[^pypinyin][^g2pw][^opencc]。但這些工具多數以普通話標準為預設，台灣讀音需要額外字典覆寫與測試[^pypinyin][^moedict]。教育部《重編國語辭典》經 g0v 轉成 JSON／SQLite，是台灣讀音的重要參考，但其授權為 CC BY-ND 3.0，能否作為訓練資料需法務確認[^moedict]。

### 2.3 文字正規化、中英夾雜與台灣詞彙

台灣華語 TTS 還必須處理：

- **數字、日期、單位與符號**：例如「2026年12月25日」「3,000元」「1/2」「第3名」「電話 02-1234-5678」等，需轉成華語讀法；台灣習慣的「二」與「兩」、「一」的變調也需處理。
- **中英夾雜**：台灣華語常見「這個 feature 明天上線」「幫我 check 一下」等句內混用英文詞[^bluemagpie]。`chibi-yomi` 原有英文詞字典約 8,834 詞與 64 個片語，可作為設計參考，但需重建台灣華語發音的英文詞典[^yomihf]。
- **台灣詞彙與簡繁轉換**：如「網路／網路」「軟體／軟件」「便當／盒飯」「公車」「土豆」等詞彙差異會影響前端詞典與語言模型[^twmandarin]；若輸入可能是簡體，需先以 OpenCC 的 `s2twp` 之類設定正規化，但需注意專有名詞與地名被誤轉的風險[^opencc]。

## 三、移植方案設計

### 3.1 建議架構

建議把「chibi-tts 方法」拆成四個可獨立驗證的模組：台灣華語前端、教師資料生成、學生聲學模型、瀏覽器 runtime。如下圖：

```mermaid
flowchart TD
    A[台灣華語文字] --> B[文字正規化<br/>數字、日期、單位、簡繁]
    B --> C[zh-TW G2P<br/>破音字、台灣讀音、變調]
    C --> D[phoneme + tone + pause 邊界]
    D --> E[學生模型<br/>Transformer encoder + duration + prosody + acoustic]
    E --> F[Source-Filter Vocoder]
    F --> G[24 kHz 語音]

    H[LLM 生成台灣華語語料] --> I[教師模型<br/>BreezyVoice / BlueMagpie / CosyVoice3]
    I --> J[ASR／音素驗證與強制對齊]
    J --> K[特徵抽取<br/>mel、F0、voicing、energy]
    K --> L[訓練學生模型]
    L --> E
```

### 3.2 前端方案

前端有兩條路線，建議先做規則／字典版，再視需要訓練神經前端：

1. **規則＋字典＋ML 破音字版（較快）**：以 `OpenCC` 正規化簡繁與台灣詞彙，`pypinyin` 產生拼音／注音候選，`g2pW` 做上下文破音字消歧，再用自建台灣讀音字典覆寫（例如「垃圾」「企業」「期」「識」「微」「和」等）[^opencc][^pypinyin][^g2pw][^twmandarin]。聲調序列在送出前套用變調規則，並輸出聲母、韻母、聲調與停頓邊界[^paddlespeech][^sandhi]。這條路線可在 Python 端快速驗證，但 `g2pW` 需要 BERT 推論，不太適合瀏覽器。
2. **小型神經前端（chibi-yomi 的華語類比）**：保留 `chibi-yomi` 的「Transformer encoder＋CTC reading head＋accent／tone head」架構，但改用台灣華語的聲母／韻母／聲調標籤與台灣讀音字典訓練[^yomi]。訓練語料可用 LLM 生成的台灣華語句子，搭配 `g2pW`、`pypinyin` 與人工校正的台灣讀音標籤；推論時輸出 phoneme、tone 與停頓邊界，模型大小可控制在 10M 參數左右，適合與學生模型一起放進瀏覽器[^yomi][^runtime]。這條路線工作量較大，但能維持 chibi-tts 的「前端小模型＋後端小模型」邊緣部署優勢。

無論哪條路線，都需要新增台灣華語的 **text normalization** 與 **英文詞典**：前者處理數字、日期、單位、電話、版本號與符號；後者處理中英夾雜詞彙的華語讀法。`chibi-yomi` 的英文詞字典可作為格式參考，但不能直接沿用其日語片假名讀法[^yomihf]。

### 3.3 聲調表徵與模型調整

`chibi-tts` 目前以 0–3 的 pitch value 作為 stress embedding；對台灣華語，建議把 tone 明確編碼為離散類別，例如「0＝非音節、1＝第一聲、2＝第二聲、3＝第三聲、4＝第四聲、5＝輕聲」，並在送入模型前套用變調，讓模型看到的是實際要發出的表面聲調[^text][^model]。這需要：

- 把 Python 模型中的 pitch class 數由 4 改為 6（或至少 5，端看是否保留 0 作為 non-phone），重新初始化 stress embedding 並訓練[^model]。
- 把 tone 標籤放在音節的韻母或整個音節的 phoneme 上；可先做實驗比較「只標韻母」與「標整個音節」的效果。
- 保留 prosody Transformer 預測連續 F0、voicing、energy 的設計；聲調是輸入條件，F0 是輸出目標，兩者不衝突[^model]。
- 視需要調整 `pitch_reference_hz`（原為 200 Hz）、`f0_min`／`f0_max`、`max_tokens`／`max_frames` 與 batch frame 預算；台灣華語的聲調音高範圍與句長分布可能與日語不同[^config]。

`chibi-runtime` 的 Rust 端會從 GGUF metadata 讀取 `pitch_values`、`symbols` 與 `voices`，因此模型維度與類別數可動態調整；但 `require_fixed()` 目前會檢查 `ja-l1-1` 與 `devoice-v2`，且 `VOWELS`／`EDGES` 等分類是程式內清單，因此需要新增 `zh-tw-l1-1` layout、移除或替換 devoice 規則，並補上華語的韻母與邊界符號分類[^runtime]。

### 3.4 教師模型選擇

原專案的教師 `Irodori-TTS v4.1-Small` 是日語專用，不能直接用於華語[^irodori41]。可考慮的華語教師如下：

| 候選 | 授權 | 規模／特性 | 台灣華語支援 | 作為教師的評價 |
|---|---|---|---|---|
| **BreezyVoice**（MediaTek Research） | Apache-2.0 | 約 1.9B；CosyVoice 系架構＋g2pW＋注音增強；zero-shot cloning | 明確為台灣華語適配；TCMD PER 0.8%、speaker similarity 92.29% | **首選之一**；支援注音控制，可降低多音字誤讀；無串流、推論較重[^breezy][^breezyhf][^breezypaper] |
| **BlueMagpie-TTS**（OpenFormosa） | 程式與權重 Apache-2.0；內附 speaker vectors 僅研究 | Barbet 1.1B＋VoxCPM 聲學模組；約 8 GB；48 kHz；中英夾雜與 voice cloning | 明確為台灣華語與中英夾雜設計；內部 CER 7.44%／WER 8.57% | **首選之一**；台灣腔與 code-switching 強，但模型較大、訓練資料未公開、bundled speakers 不可商用[^bluemagpie][^bluemagpiehf] |
| **CosyVoice 3**（FunAudioLLM／QwenAudio） | Apache-2.0 | 0.5B 級；LLM＋flow matching；支援多方言、zero-shot、instruct；test-zh CER 約 0.81%（RL） | 未明確列 zh-TW；有閩南語等多方言，但以普通話為主 | **可作為通用教師或蒸餾基線**；需以台灣語料微調或聲音克隆才能穩定台灣腔[^cosyvoice][^cosyvoice3] |
| **Spark-TTS** | Apache-2.0 | 0.5B；基於 Qwen2.5；中英雙語；可控聲線與 zero-shot | 未明確 zh-TW | 可作備選；品質與台灣腔需實測[^spark] |
| **F5-TTS** | 程式 MIT；權重 CC-BY-NC | 約 0.3B；Emilia 中英資料訓練 | 未明確 zh-TW | 品質可用，但非商業授權不適合商業產品[^f5tts] |
| **Fish Speech** | 自訂授權／部分權重 NC | 4B 級以上；中文 WER 很低 | 未明確 zh-TW | 品質強，但授權不適合直接商用[^fish] |
| **Irodori-TTS** | MIT | 0.8B 級；日語專用 | 無 | **不可用於華語教師**[^irodori41] |

若以「與 chibi-tts 相同的蒸餾方法」為目標，最合理的是以 **BreezyVoice** 或 **BlueMagpie-TTS** 作為台灣華語教師，並以 **CosyVoice 3** 作為可微調的備援或對照組。BreezyVoice 的注音控制特別有價值：訓練資料需要正確的台灣讀音，若教師本身可接受注音校正，能減少多音字誤讀與後續對齊失敗[^breezypaper]。BlueMagpie 則在台灣腔與中英夾雜上更貼近目標，但需自行提供有授權的參考聲線，不能使用其研究限定 speaker vectors[^bluemagpiehf]。

### 3.5 訓練資料與資料管線

原 chibi-tts 的資料管線可拆成「教師合成 → 音素驗證 → 強制對齊 → 特徵抽取 → annotation → 訓練」[^agents]。華語版需要逐段替換：

| 原日語管線 | 華語版調整 |
|---|---|
| 教師 `Irodori-TTS v4.1-Small` | 改用 BreezyVoice／BlueMagpie／CosyVoice 3；輸出重採樣至 24 kHz[^irodori41][^breezy][^bluemagpie] |
| 日語 HuBERT phoneme CTC 驗證 | 改用華語 ASR（如 Whisper large-v3-turbo、Breeze-ASR、SenseVoice 等）與華語音素／字 CTC 對齊；檢查 CER 與缺字、錯讀[^agents] |
| 日語 phoneme forced alignment | 建立華語聲母／韻母（或拼音／注音）CTC forced alignment；用 `torchaudio.functional.forced_align` 或 Montreal Forced Aligner 類工具[^agents] |
| `chibi-yomi` 讀音與 pitch | 改用 zh-TW G2P（`g2pW`＋`pypinyin`＋台灣字典）輸出 phoneme、tone、pause 邊界[^g2pw][^pypinyin] |
| 日語 `devoice-v2` | 移除或替換為華語前端規則；台灣華語不需要日語式的 devoiced vowel 規則[^text] |
| 日語 PER 評估 | 改用華語 CER、聲調正確率、破音字正確率、中英夾雜正確率與聽測 MOS[^agents][^evaluate] |

資料規模可先對齊原專案：**2 個台灣華語聲線、約 16,000 個 clips、100,000 steps**；若品質不足，再增加到 4–8 個聲線或 3–5 萬 clips。原模型以 4.5M 參數在 16k clips 上可收斂，華語版至少應以相近規模做第一輪驗證[^readme][^hf]。訓練成本方面，原日語模型在單張 L40S 上約 3.8 小時；華語版因音節、聲調與較長句可能略增，但仍在「單卡數小時至數十小時」的量級[^hf]。教師合成 16k clips 的時間取決於教師模型大小與批次，會是資料準備的主要成本。

教師資料的品質閘門建議包括：

- **文字與讀音一致**：以華語 ASR 轉錄教師音訊，與預期文字或注音標籤比對；CER 過高、缺音素、連續錯讀者拒絕[^agents]。
- **對齊品質**：檢查 CTC 對齊機率、音素長度、靜音與停頓分布；過弱對齊或異常語速者拒絕[^agents]。
- **發音與口音**：可用口音分類器（如 `accent-detective`）過濾非台灣腔或發音不清楚的樣本[^cvtw][^accentdetective]；但需注意分類器偏差與誤殺，最後仍應人工抽查。
- **音高與 voiced 檢查**：沿用 FCPE 追蹤 F0、檢查母音是否 voiced、標記 octave error；華語聲調的 F0 變化較大，需調整「可信音高」與「內插」規則[^agents]。

此外，建議建立一份**台灣華語測試集**，覆蓋：台灣特有讀音（垃圾、企業、期、識、微、和）、破音字、數字與日期、中英夾雜、長句、疑問句、感嘆句、輕聲與變調、以及常見台灣詞彙。可參考 BreezyVoice 的 TCMD／TCCSD 評測設計與 BlueMagpie 的內部評測，但必須使用自己的 held-out 資料，不能直接比較不同資料集上的 CER[^breezypaper][^bluemagpie]。Common Voice 25 zh-TW 台灣腔子集有 117.9 小時、2,156 位說話者，可作為評估集或教師微調資料，但其為群眾募資錄音、品質參差，需再過濾[^cvtw]。Formosa Speech in the Wild（FSW）計畫涵蓋台灣華語、台語與客語；其中 NER（National Education Radio）語料約 3,200 小時台灣華語，TAT 系列為台語，HAT 為客語。但 FSW 語料採「Non-Commercial Use Only」授權，需簽署保密／授權同意書並經申請才能取得，且各語料授權與可用範圍不同，因此不能直接視為可自由用於商業 TTS 訓練的公開資料；若要用於研究或非商業原型，需先向主辦單位確認授權與使用範圍[^fsw]。

### 3.6 Runtime 與瀏覽器移植

`chibi-runtime` 以 Rust 撰寫、編譯成 WebAssembly，包含共用的 `chibi-core`（讀 GGUF、矩陣乘法）與 `chibi-tts`、`chibi-yomi` 等模組；TTS 模組約 178 KB，支援 float32／float16／int8／int4，並在載入時驗證 SHA-256 與檔案大小[^runtime]。其 TTS forward pass 會依 GGUF metadata 動態建立 tensor 清單與維度，因此只要新的華語模型遵循相同 layout 慣例，理論上只需少量 Rust 修改即可載入[^runtime]。

需要修改的地方包括：

1. **Layout 與固定檢查**：新增 `zh-tw-l1-1`（或類似名稱）取代 `ja-l1-1`，移除 `devoice-v2` 檢查或改成華語前端規則[^runtime]。
2. **符號分類**：在 `config.rs` 的 `NOT_PHONES`、`VOWELS`、`EDGES` 等清單加入華語韻母、聲母與邊界符號；若使用注音符號，需定義其類別[^runtime]。
3. **GGUF 轉換**：更新 Python 的 checkpoint→GGUF 轉換器，寫入新的 `symbols`、`pitch_values`、`voices`、`phase_noise` 與 layout metadata[^runtime]。
4. **前端整合**：若採神經前端，需新增一個 `chibi-yomi` 華語類比模組；若採 JS 規則前端，則在瀏覽器端執行 G2P 與字典查詢，並把 phoneme／tone 傳給 TTS 模組[^runtime][^yomi]。
5. **量化與速度驗證**：重新量測 int4／int8 的 CER、記憶體與即時倍率；原日語模型在 Chrome／Apple M5 單執行緒、relaxed SIMD 下可達 103.2×–105.4× 即時速度，華語模型因序列較長、韻母較多，速度可能略低，但仍應在數十倍即時範圍[^hf][^runtime]。

若不要求瀏覽器部署，先以 Python 套件與 CLI 驗證學生模型，可大幅降低第一階段風險；等聲學模型與前端穩定後，再移植 Rust runtime[^repo][^runtime]。

## 四、可行性評估

### 4.1 技術可行性矩陣

| 面向 | 可行性 | 理由與主要障礙 |
|---|---|---|
| 學生模型架構重用 | **高** | Transformer block、duration／prosody／acoustic 分解、source-filter vocoder 與訓練損失大致語言無關；只需改 symbol／pitch class／config 並重訓[^model][^train] |
| 教師模型取得 | **高** | 已有 BreezyVoice、BlueMagpie、CosyVoice 3 等台灣華語或華語教師候選；但需確認授權、輸出條款與聲音同意[^breezy][^bluemagpie][^cosyvoice] |
| 台灣華語前端 | **中高** | 有 pypinyin、g2pW、OpenCC 與台灣字典可用；但台灣讀音、變調、輕聲、破音字與中英夾雜需大量校正與測試[^pypinyin][^g2pw][^opencc][^twmandarin] |
| 華語對齊與品質閘門 | **中** | 需把日語 HuBERT 換成華語 ASR／CTC 對齊器；工具存在但需重新調參、建立華語音素集合與品質門檻[^agents] |
| 訓練資料規模與成本 | **高** | 2 聲線、約 16k clips 即可做第一輪；原模型 100k steps 約 3.8 小時 L40S；教師合成另計但可批次化[^readme][^hf] |
| Runtime 移植 | **中高** | Rust runtime 動態讀取 GGUF metadata、可支援新 pitch_values／symbols；但 layout／devoice 固定檢查與符號分類需修改[^runtime] |
| 品質達到商用等級 | **中** | 4.5M 模型對華語聲調、韻律與破音字可能容量不足；教師偏差、聲調變調與台灣腔自然度需實測，可能需要放大模型或增加資料[^hf][^breezy] |
| 法務與授權 | **中** | 教師權重多為 Apache-2.0，但合成資料條款、聲音克隆同意、BlueMagpie 研究限定 speaker vectors、MOE 字典 CC BY-ND、Wikipedia CC BY-SA 都需審查[^bluemagpiehf][^moedict][^breezy] |
| 與現有方案比較 | **中** | BreezyVoice／BlueMagpie 已有台灣華語能力且品質較高；chibi-tts 的優勢是模型極小、可在瀏覽器執行，需明確以「邊緣部署」為目標才有投資價值[^breezy][^bluemagpie][^hf] |

### 4.2 成本與時程估計

以 1–2 名具語音處理與 PyTorch 經驗的工程師估算：

- **原型階段（2–4 個月）**：完成台灣華語語料與 TN、G2P 標註、教師選型與 5k–10k clips 合成、華語對齊管線、4.5M 學生模型第一版訓練、CER／聽測基準。
- **完整階段（6–12 個月）**：建立台灣華語測試集、神經前端、runtime 移植、int4 量化、瀏覽器速度量測、add-voice 流程、法務審查與盲聽 MOS 評估。

GPU 成本主要在教師合成與學生訓練；原專案的學生訓練只需單張 L40S 數小時，教師合成 16k clips 若採 0.5B–2B 模型，需數天至數週的單卡時間，但可平行化[^hf]。真正的成本會落在**台灣華語前端與評測資料的人工校正**，以及**法務與聲音授權**，而不是模型訓練本身。

### 4.3 法務與倫理風險

- **教師權重與輸出**：BreezyVoice、BlueMagpie、CosyVoice 3、Spark-TTS 的權重多採 Apache-2.0，但 Apache-2.0 是否涵蓋「以模型輸出訓練新模型」、是否需要保留 NOTICE、以及教師訓練資料的授權，需逐案確認[^breezy][^bluemagpie][^cosyvoice][^spark]。BlueMagpie 的 bundled speaker vectors 明確標示僅限研究，不可用於商業模型；商用需自行抽取聲線向量[^bluemagpiehf]。
- **聲音同意**：無論是教師合成或學生 add-voice，都應使用有明確同意的配音員或授權聲音；不應克隆真實人物聲音。原 chibi-tts 的教師 Irodori 輸出帶有 SilentCipher watermark，華語教師是否帶 watermark 或使用條款限制也需確認[^hf][^irodori4]。
- **字典與語料**：教育部辭典為 CC BY-ND 3.0，可能有「禁止改作」限制；Wikipedia 為 CC BY-SA 4.0，若用於訓練前端或語料需注意姓名標示與相同方式分享的解釋[^moedict][^yomi]。可用 LLM 生成語料（CC0）與 Common Voice CC0 降低風險，但 Wikipedia 派生資料需法務評估[^cvtw]。
- **評測與揭露**：合成語音應揭露為 AI 生成，避免冒充真人；若產品面向公眾，需處理 deepfake、詐騙與聲音濫用風險，參考 BreezyVoice 與 Irodori 的倫理條款[^breezy][^irodori41]。

### 4.4 主要風險與緩解

| 風險 | 影響 | 緩解方式 |
|---|---|---|
| 4.5M 模型容量不足，華語聲調／韻律不自然 | 高 | 先做 4.5M 基線；若 CER／MOS 不佳，放大到 8–15M 或增加 channels／layers；保留 24 kHz 與 vocoder 設計[^config] |
| 前端破音字、變調、台灣讀音錯誤 | 高 | 以 g2pW＋台灣字典建立 golden test；對高風險詞（垃圾、企業、期、識、微、和）做規則覆寫與人工抽查[^twmandarin][^g2pw] |
| 教師模型台灣腔不足或誤讀 | 高 | 優先 BreezyVoice／BlueMagpie；使用注音控制或人工校正；以 ASR＋口音分類器與人工抽查過濾[^breezypaper][^cvtw] |
| 教師合成資料有系統性偏差 | 中 | 混合多教師（BreezyVoice＋BlueMagpie＋CosyVoice）或加入真人錄音；建立多樣化測試集；避免只蒸餾單一教師[^breezy][^bluemagpie][^cosyvoice] |
| Runtime 改動造成模型不相容 | 中 | 先以 Python 驗證模型與 GGUF metadata；再新增 zh-TW layout 與符號分類；撰寫載入測試[^runtime] |
| 授權或聲音同意爭議 | 中高 | 優先 Apache-2.0 且訓練資料透明者；使用自錄或有授權配音員；保留資料來源與同意書；必要時取得法務意見[^breezy][^bluemagpie] |
| 老師模型與學生模型評測不可比 | 中 | 建立自有 held-out 測試集，同時報告 CER、聲調正確率、破音字、中英夾雜、MOS、speaker similarity；不要直接比較不同資料集的 PER／CER[^breezypaper][^bluemagpie] |

## 五、建議路線與 Go／No-Go

### 5.1 建議路線

1. **第 0 階段（1–2 週）— 基準與法務**：以 BreezyVoice、BlueMagpie-TTS、CosyVoice 3 對同一組台灣華語測試句做 CER 與聽測，確認教師選擇；同步審查權重、輸出、字典與聲音授權[^breezy][^bluemagpie][^cosyvoice]。
2. **第 1 階段（2–4 週）— 台灣華語前端與語料**：建立 TN、台灣讀音字典、破音字／變調測試集；以 LLM 生成台灣華語語料（含數字、日期、中英夾雜、台灣詞彙），以 G2P 產生 phoneme＋tone 標註[^pypinyin][^g2pw][^twmandarin]。
3. **第 2 階段（4–8 週）— 教師資料與訓練**：以選定教師合成 2 個授權聲線、約 10k–16k clips；以華語 ASR 與 CTC 對齊做品質閘門；抽取 mel、F0、voicing、energy；重訓 4.5M 學生模型[^agents][^hf]。
4. **第 3 階段（4–8 週）— 前端神經化與 runtime**：若規則前端品質不足，訓練 10M 級華語 `chibi-yomi` 類比模型；將 checkpoint 轉為 GGUF、新增 zh-TW layout 與符號分類、移植 `chibi-runtime`[^yomi][^runtime]。
5. **第 4 階段（2–4 週）— 評估與 add-voice**：量測 CER、聲調正確率、破音字、中英夾雜、MOS、speaker similarity、瀏覽器記憶體與即時倍率；驗證 10–30 秒錄音的 add-voice 流程[^agents][^hf][^runtime]。

### 5.2 Go／No-Go 判準

**建議 Go**，如果：

- 目標是「4.5M 級、可在瀏覽器或邊緣裝置執行的台灣華語 TTS」，且願意投入 1–2 名工程師與 6–12 個月；
- 可接受以合成教師資料蒸餾，並能取得有授權的台灣華語聲線；
- 法務確認教師權重與輸出、字典與聲音同意可用；
- 團隊能建立台灣華語測試集與盲聽評估。

**建議暫緩或改用現有方案**，如果：

- 目標只是快速取得可用的台灣華語 TTS：直接使用 BreezyVoice／BlueMagpie 更有效率[^breezy][^bluemagpie]；
- 需要 48 kHz、串流、情感控制或商用級自然度：現有 4.5M chibi-tts 風格模型可能需要放大與更多資料，投資回收較慢[^bluemagpie][^cosyvoice]；
- 法務無法接受合成資料蒸餾、聲音克隆或字典授權風險[^moedict][^bluemagpiehf]；
- 團隊缺乏台灣華語語音與前端標註經驗，無法建立可信的評測與品質閘門[^twmandarin]。

## 六、結論

`chibi-tts` 的方法論核心是「小型學生模型＋教師蒸餾＋前端讀音模組＋source-filter vocoder＋瀏覽器 runtime」；這個方法**可以移植到台灣華語**，因為其聲學模型與訓練配方大致語言無關，且 `chibi-runtime` 對模型維度、symbols、pitch values 與 voices 採動態讀取[^model][^train][^runtime]。但移植的關鍵不是翻譯日語前端，而是：

1. 重新設計台灣華語前端，處理台灣讀音、破音字、變調、輕聲、中英夾雜與文字正規化[^twmandarin][^pypinyin][^g2pw]；
2. 以台灣華語教師（BreezyVoice／BlueMagpie／CosyVoice 3）重新生成訓練資料，並建立華語對齊與品質閘門[^breezy][^bluemagpie][^cosyvoice]；
3. 重新訓練學生模型與前端模型，不能直接微調原日語權重[^yomi][^irodori41]；
4. 修改 runtime 的 layout、devoice 檢查與華語符號分類[^runtime]；
5. 建立台灣華語評測與法務流程，避免把日語 PER 或不同資料集的 CER 直接比較[^breezypaper][^bluemagpie]。

整體而言，這是一個**技術上可完成、但需要跨語音前端、對齊、訓練、runtime 與法務的整合型專案**。若以「邊緣／瀏覽器台灣華語 TTS」為目標，且能接受合成教師資料與相應授權審查，值得進行原型驗證；若只是要一個可用的台灣華語 TTS，則應先評估直接採用 BreezyVoice 或 BlueMagpie-TTS，將 chibi-tts 移植作為長期成本與部署優勢的選項[^breezy][^bluemagpie][^hf]。

[^repo]: Simulacra Inc. (n.d.). *chibi-tts* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-tts

[^hf]: Simulacra Inc. (n.d.). *chibi-tts* [Model card]. Hugging Face. Retrieved 2026-12-25, from https://huggingface.co/simulacra-inc/chibi-tts

[^readme]: Simulacra Inc. (n.d.). *README.md: chibi-tts*. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-tts/blob/main/README.md

[^agents]: Simulacra Inc. (n.d.). *AGENTS.md: chibi-tts developer documentation*. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-tts/blob/main/AGENTS.md

[^config]: Simulacra Inc. (n.d.). *config.py: chibi-tts configuration*. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-tts/blob/main/src/chibi_tts/config.py

[^model]: Simulacra Inc. (n.d.). *model.py: chibi-tts network definition*. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-tts/blob/main/src/chibi_tts/model.py

[^train]: Simulacra Inc. (n.d.). *train.py: chibi-tts training loop*. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-tts/blob/main/src/chibi_tts/train.py

[^losses]: Simulacra Inc. (n.d.). *losses.py: chibi-tts loss functions*. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-tts/blob/main/src/chibi_tts/losses.py

[^text]: Simulacra Inc. (n.d.). *text.py: chibi-tts text processing*. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-tts/blob/main/src/chibi_tts/text.py

[^evaluate]: Simulacra Inc. (n.d.). *evaluate.py: chibi-tts evaluation*. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-tts/blob/main/src/chibi_tts/evaluate.py

[^yomi]: Simulacra Inc. (n.d.). *chibi-yomi* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-yomi

[^yomihf]: Simulacra Inc. (n.d.). *chibi-yomi* [Model card]. Hugging Face. Retrieved 2026-12-25, from https://huggingface.co/simulacra-inc/chibi-yomi

[^runtime]: Simulacra Inc. (n.d.). *chibi-runtime* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-runtime

[^irodori41]: Arata, C. (n.d.). *Irodori-TTS-v4.1-Small* [Model card]. Hugging Face. Retrieved 2026-12-25, from https://huggingface.co/Aratako/Irodori-TTS-v4.1-Small

[^irodori4]: Arata, C. (n.d.). *Irodori-TTS-v4-Small* [Model card]. Hugging Face. Retrieved 2026-12-25, from https://huggingface.co/Aratako/Irodori-TTS-v4-Small

[^breezy]: MediaTek Research. (n.d.). *BreezyVoice* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/mtkresearch/BreezyVoice

[^breezyhf]: MediaTek Research. (n.d.). *BreezyVoice* [Model card]. Hugging Face. Retrieved 2026-12-25, from https://huggingface.co/MediaTek-Research/BreezyVoice

[^breezypaper]: BreezyVoice: Adapting TTS for Taiwanese Mandarin with enhanced polyphone disambiguation. (2025). arXiv. https://arxiv.org/abs/2501.17790

[^bluemagpie]: OpenFormosa. (n.d.). *BlueMagpie-TTS* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/OpenFormosa/BlueMagpie-TTS

[^bluemagpiehf]: OpenFormosa. (n.d.). *BlueMagpie-TTS* [Model card]. Hugging Face. Retrieved 2026-12-25, from https://huggingface.co/OpenFormosa/BlueMagpie-TTS

[^cosyvoice]: FunAudioLLM. (n.d.). *CosyVoice* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/FunAudioLLM/CosyVoice

[^cosyvoice3]: FunAudioLLM. (n.d.). *Fun-CosyVoice3*. Retrieved 2026-12-25, from https://funaudiollm.github.io/cosyvoice3/

[^spark]: SparkAudio. (n.d.). *Spark-TTS* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/SparkAudio/Spark-TTS

[^f5tts]: SWivid. (n.d.). *F5-TTS* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/SWivid/F5-TTS

[^fish]: fishaudio. (n.d.). *fish-speech* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/fishaudio/fish-speech

[^cvtw]: JacobLinCool. (n.d.). *common_voice_25_zh-TW_taiwan_accent* [Data set]. Hugging Face. Retrieved 2026-12-25, from https://huggingface.co/datasets/JacobLinCool/common_voice_25_zh-TW_taiwan_accent

[^accentdetective]: JacobLinCool. (n.d.). *accent-detective* [Model card]. Hugging Face. Retrieved 2026-12-25, from https://huggingface.co/JacobLinCool/accent-detective

[^moedict]: g0v. (n.d.). *moedict-data* [Data set]. GitHub. Retrieved 2026-12-25, from https://github.com/g0v/moedict-data

[^opencc]: BYVoid. (n.d.). *OpenCC* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/BYVoid/OpenCC

[^pypinyin]: mozillazg. (n.d.). *python-pinyin* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/mozillazg/python-pinyin

[^g2pw]: GitYCC. (n.d.). *g2pW* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/GitYCC/g2pW

[^twmandarin]: Wikipedia contributors. (n.d.). *Taiwanese Mandarin*. Wikipedia. Retrieved 2026-12-25, from https://en.wikipedia.org/wiki/Taiwanese_Mandarin

[^wikipedia-tones]: Wikipedia contributors. (n.d.). *Standard Chinese phonology*. Wikipedia. Retrieved 2026-12-25, from https://en.wikipedia.org/wiki/Standard_Chinese_phonology

[^bopomofo]: Wikipedia contributors. (n.d.). *Bopomofo*. Wikipedia. Retrieved 2026-12-25, from https://en.wikipedia.org/wiki/Bopomofo

[^paddlespeech]: PaddleSpeech Developers. (n.d.). *Chinese text frontend*. PaddleSpeech documentation. Retrieved 2026-12-25, from https://paddlespeech.readthedocs.io/en/latest/tts/zh_text_frontend.html

[^sandhi]: Zhong Chinese. (n.d.). *Mandarin tone sandhi guide: Taiwan*. Retrieved 2026-12-25, from https://zhongchinese.com/articles/guides/mandarin-tone-sandhi-taiwan/

[^fsw]: Liao, Y.-F., et al. (n.d.). *Formosa Speech in the Wild*. Retrieved 2026-12-25, from https://sites.google.com/nycu.edu.tw/fsw/home
