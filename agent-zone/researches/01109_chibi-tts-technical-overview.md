# chibi-tts 技術與方法論研究報告

## 摘要

`chibi-tts` 是由 simulacra-inc 開發的小型日語文字轉語音（TTS）模型，模型參數量約 4.5M，輸入日語文字、輸出 24 kHz 語音，並在瀏覽器中以 WebAssembly 搭配 `chibi-runtime` 執行[^repo][^hf]。其核心策略並非直接從大量真人語音訓練大型端到端模型，而是先以較大的教師模型 `Irodori-TTS v4.1-Small` 合成訓練語料，再將教師的語音蒸餾成小型學生模型[^hf][^irodori41]。前端另由 `chibi-yomi` 模型負責日語讀音與音高重音預測[^yomi]。官方公布的 191 句 held-out 測試中，`chibi-tts` 的 phoneme error rate（PER）為 0.43%（yamato 聲線）與 0.73%（mio 聲線），低於教師模型的 0.67% 與 1.29%；在 Chrome／Apple M5 單執行緒下，int4 模型搭配 `chibi-yomi` 可達 103.2× 與 105.4× 即時速度（relaxed SIMD）[^readme][^hf]。

本報告整理其技術棧、系統架構、模型結構、訓練資料管線、訓練目標與排程、評估方法、瀏覽器部署方式，以及方法論上的限制與批判性觀察。

## 專案定位與基本資訊

`chibi-tts` 的 GitHub 倉庫成立於 2026-11-24，主要語言為 Python，採 Apache License 2.0，截至 2026-12-25 約有 198 顆星、6 個 fork，尚無 GitHub Release[^api][^repo]。模型權重與上游 `chibi-yomi` 一同發布於 Hugging Face；模型卡標示模型大小為 4.5M 參數，float32 checkpoint 約 18.2 MB，int8 GGUF 約 5.1 MB，int4 GGUF 約 3.1 MB[^hf]。專案的目標是把「文字轉 24 kHz 語音」的完整日語 TTS 流程壓縮到可在瀏覽器單執行緒執行，因此同時強調模型壓縮、量化與 WebAssembly 執行環境[^repo][^runtime]。

專案沒有獨立的學術論文或技術報告，主要技術文件是 README、Hugging Face model card、`AGENTS.md` 與原始碼[^repo][^agents][^hf]。這點在評估其方法論時需要留意：部分實作細節只能從程式碼推得，且不同文件的描述存在少數不一致。

## 整體技術棧

### 程式與執行環境

- **Python 推論與訓練**：套件以 `pyproject.toml` 管理，使用 PyTorch、safetensors、torchaudio 等函式庫，提供 `chibi-tts` CLI[^repo][^hf]。
- **前端文字分析**：`chibi-yomi` 是一個約 10.3M 參數的 Transformer 模型，輸出 kana 讀音、重音短語、音高值與 chibi-tts 所需的 phoneme symbols[^yomi][^yomihf]。
- **教師模型**：訓練資料由 `Irodori-TTS v4.1-Small` 與其音訊 codec `Semantic-DACVAE-Japanese-32dim` 產生[^hf][^irodori41]。
- **音素檢查與對齊**：使用日語 HuBERT phoneme CTC 模型 `japanese-hubert-base-phoneme-ctc-v4` 檢查音素正確性與做 CTC forced alignment[^hf][^agents]。
- **第二次 ASR 檢查**：以 `Qwen3-ASR-1.7B` 檢查是否有誤讀詞彙[^hf]。
- **音高追蹤**：使用 `torchfcpe`（FCPE）估測 F0[^hf][^agents]。
- **瀏覽器執行**：以 Rust 撰寫的 `chibi-runtime` 編譯成 WebAssembly，透過 `wasm-bindgen` 與 JavaScript 互動，直接讀取 GGUF 權重（int4／int8／float16／float32）並使用 WebAssembly SIMD 或 relaxed SIMD[^runtime]。
- **雲端訓練**：支援在 Modal 上執行訓練與資料製備，也可在本機以 `irodori-cpu`／`speech.cpp` 等工具執行[^repo][^hf]。

### 前端模型 chibi-yomi

`chibi-yomi` 的架構是「Transformer encoder＋CTC reading head＋Transformer decoder accent head」：encoder 讀入句子字元，reading head 將每個字元擴展成六個 slot 並以 CTC 輸出 kana 或 blank；accent head 讀入 mora 序列並 attend 到字元，預測重音下降位置、短語與停頓邊界、長母音等資訊[^yomi]。輸出會轉成 `chibi-tts` 的 layer 1 符號序列，每個 phoneme 帶有 0 到 3 的音高值[^yomi][^agents]。

`chibi-yomi` 的訓練分兩階段：先以日語 Wikipedia 約 3,100 萬句、由 Haqumei 0.12.4 產生讀音與重音標籤進行預訓練（單張 H100 約 2.6 小時），再以 LLM 生成的合成資料混合 Wikipedia 句子進行微調（約 9 分鐘）[^yomi]。官方公布的 JSUT、JKYB、數字與英文詞彙測試顯示，`chibi-yomi` 在數字（85.4% vs. 57.0%）與英文詞彙（83.5% vs. 57.3%）明顯優於規則式 Haqumei，但在 JSUT 句子讀音（83.5% vs. 85.3%）與 JKYB 漢字讀音（97.4% vs. 99.3%）略低[^yomi][^yomihf]。

## 系統架構

### 推論流程總覽

```mermaid
flowchart TD
    A[原始日語文字] --> B[句子切分]
    B --> C[chibi-yomi 前端]
    C --> D[phoneme symbols<br/>pitch 0-3<br/>devoiced vowel 規則]
    D --> E[Transformer Text Encoder<br/>4 layers]
    E --> F[Duration Predictor]
    F --> G[Frame Expansion<br/>每 frame 256 samples]
    G --> H[Prosody Transformer<br/>2 layers]
    H --> I[Acoustic Transformer<br/>5 layers]
    I --> J[Source-Filter Vocoder]
    J --> K[24 kHz 波形]
    K --> L[邊緣淡入淡出與 peak limiting]
```

`chibi-tts` 先把文字切成句子，由 `chibi-yomi` 轉成 phoneme 與 0 到 3 的音高值，再以固定規則標記 devoiced vowels[^readme][^agents]。核心語音模型由四個主要模組構成：Transformer text encoder、duration predictor、prosody Transformer、acoustic Transformer，最後接上 source-filter vocoder[^readme][^model]。模型亦接收 voice embedding，該 embedding 同時注入 token 序列與 frame 序列，用以切換 yamato、mio 等聲線[^readme][^model]。

### 共用 Transformer block

官方描述指出，text encoder、prosody Transformer 與 acoustic Transformer 共用同一種 block 設計：具 rotary position embeddings（RoPE）的 self-attention、depthwise convolution、feed-forward layer[^readme][^model]。從原始碼可進一步看到：

- hidden size 為 192，attention heads 為 4，FFN 中間維度為 640，depthwise conv kernel size 為 7，dropout 為 0.1[^config]。
- encoder 有 4 層、prosody 有 2 層、acoustic 有 5 層[^config]。
- block 內採 pre-LayerNorm、residual connection，attention 使用 `scaled_dot_product_attention` 與預先計算的 RoPE cos／sin table；官方註解指出 RoPE 設計可支援比訓練時更長的 utterance[^model]。
- token embedding 加上 stress embedding（pitch 0–3）與 voice embedding；文字輸入包含 `<pad>`、`<bos>`、`<eos>`、`<sp>`、`<unk>`、`_`、`?`、`!` 與日語 phoneme symbols 等 37 個符號[^model][^text]。

### Duration predictor 與 frame expansion

Duration predictor 是一個以兩層 1D convolution（kernel 3、padding 1、128 channels）搭配 LayerNorm 與 GELU 的網路，輸出每個 token 的 `log(1 + frames)` 與 pause logit[^model][^config]。推論時將預測值轉成 frame 數，並可接受 `speed` 控制語速；phoneme 與 BOS／EOS 一定會有 frame，暫停類 token 則依 pause logit 是否大於 0 決定是否分配停頓[^model]。

Frame expansion 採 `searchsorted` 重複 token hidden states，並為每個 frame 加入三維位置特徵：token 內相對位置、其對稱值 `1 - relative`、以及 `log1p(token_duration) / 4`；另外再加上 per-voice frame embedding[^model]。因此 frame 序列不是只用 mel spectrogram 預測，而是明確以 token duration 對齊的方式展開。

### Prosody 與 acoustic 模組

Prosody Transformer 接收 frame 特徵，預測三個逐 frame 的量：`log(F0 / 200 Hz)`、voicing logit、正規化 log energy[^model][^config]。推論時會強制母音為 voiced（voicing logit clamp 至少 2.0），並可調整 `pitch_shift` 與 `pitch_range`[^model][^agents]。Acoustic Transformer 則在 prosody hidden state 之外，額外注入離散化後的 prosody 特徵（pitch、voicing、energy 的 3 維向量），訓練時可用 teacher forcing 混入 ground-truth prosody，並以 `teacher_probability` 逐步退火[^model][^train]。

### Source-filter vocoder

這是 `chibi-tts` 相較於常見「mel spectrogram → HiFi-GAN vocoder」管線最特殊之處。它針對每個 frame 以兩個分支合成波形[^readme][^model]：

1. **Harmonic branch**：以線性層輸出 causal cepstrum（80 維）、anticausal cepstrum（16 維）與多個 sub-frame gain；causal cepstrum 形成 minimum-phase filter，anticausal cepstrum 形成 maximum-phase filter，兩者以 `exp(FFT(cepstrum))` 求得濾波器頻率響應，再做 sub-frame 插值。
2. **Noise branch**：以 32 維 cepstrum 建立另一組 minimum-phase filter，用來濾白噪音。

Harmonic 分支的激勵訊號是 band-limited pulse train：以封閉形式疊加高於 `harmonic_limit × sample_rate` 以下的諧波、頻率在 frame 間做對數域插值、相位以 `2^24` 週期的整數分數在 float32 中累積，避免依賴 float64[^model]。濾波時使用 STFT／ISTFT：harmonic 分支 FFT 512、hop 128；noise 分支 FFT 256、hop 64，兩者 hop 都整除 acoustic hop 256[^model][^config]。官方設計理由明確提到，Mac GPU 與 WebAssembly 不支援 float64，因此脈衝列相位要以整數分數表示；此外，純週期脈衝通過濾波器會使波形每週期重複，因此加入 per-voice phase noise，並從 500 Hz 逐漸 ramp 到 2,000 Hz，以模擬真實聲帶在高頻的非週期變化[^model][^agents]。

### 邊緣處理與其他推論細節

合成時 BOS／EOS 等 edge token 會套用 raised-cosine 淡入淡出，避免 utterance 邊界的沉默產生 click；最後再以 `limit_peak` 將峰值限制在 0.99 附近，不做硬 clipping[^model][^agents]。推論 API 也支援 `fixed_durations` 繞過 duration predictor、`seed` 決定性取樣、句子過長時先依逗號切分再對半切分等行為[^agents][^infer]。

## 訓練資料製備方法

### 合成語料與教師模型

`chibi-tts` 並未使用真人錄音作為主要訓練語料，而是以 LLM 為此專案生成的合成句子作為文字語料（CC0 1.0），再讓教師模型 `Irodori-TTS v4.1-Small` 以 yamato、mio 兩個由文字 caption 設計的聲線朗讀[^hf][^readme][^irodori41]。官方公布的模型使用 16,144 個 clips、兩個聲線訓練；其中 103 句 yamato 與 88 句 mio 被保留為最終測試句[^hf][^readme]。教師模型 Irodori-TTS v4.1-Small 是約 0.8B 參數的 Rectified Flow Diffusion Transformer（RF-DiT），以 continuous DACVAE latent 生成 48 kHz 音訊，並可透過文字描述設計聲線；其輸出帶有 SilentCipher watermark[^irodori41][^irodori4]。

### 資料管線

```mermaid
flowchart TD
    A[LLM 生成日語句子<br/>CC0 corpus] --> B[句子切分與 chibi-yomi 讀音標註]
    B --> C[教師 Irodori-TTS 合成語音]
    C --> D[HuBERT phoneme CTC 驗證與 forced alignment]
    D -->|PER 過高或音素缺失| C
    D --> E[Qwen3-ASR 二次檢查誤讀]
    E --> F[FCPE 音高追蹤與特徵抽取]
    F --> G[邊緣修剪<br/>mel / F0 / voicing / energy]
    G --> H[Annotation 與品質閘門]
    H --> I[train / validation / test split]
    I --> J[Student 訓練]
```

資料製備流程大致如下：

- **教師語音生成**：`prepare/teacher.py` 透過 JSON Lines worker protocol 呼叫教師模型，要求 text、voice、seed 並接收 PCM chunk；音訊重採樣至 24 kHz、峰值限制在 0.95[^agents]。
- **音素驗證**：以 HuBERT-based CTC phoneme recognizer 檢查 clip 是否念出對應文字，計算 recognizer 輸出與 `chibi-yomi` 讀音的 edit distance（devoiced vowels 折疊後比較）；若 PER > 0.15 或出現超過 1 個連續缺失音素，即拒絕並以不同 seed 重試一次[^agents][^hf]。
- **特徵抽取**：以 n_fft=1024、hop=256、Hann window 取 80 維 log-mel；以 FCPE 在 16 kHz 追蹤 F0；prosody 特徵為 `[log(F0/200), voiced_flag, log(RMS)]`；trim edges 會依 RMS 能量裁掉頭尾靜音，保留 `edge_lead` 0.15 秒與 `edge_trail` 0.25 秒[^agents][^config]。
- **強制對齊**：以 HuBERT CTC phone recognizer 做 CTC Viterbi alignment，取得每個 phone 的 frame 範圍；停頓分配給 pause-capable token；並以多項品質閘門拒絕弱對齊、過長 phone、母音未 voiced、語速不合理或對齊機率過低的樣本[^agents]。
- **Annotation**：文字由 `chibi-yomi`（layout `ja-l1-1`、devoice 規則 `devoice-v2`）產生標註；在此階段也會檢查 train／validation 是否有相同文字洩漏[^agents]。
- **連續音高與資料完整性**：trusted voiced frames 之間的 log pitch 以線性內插補齊；偏離局部中位數超過 0.45 的 voiced 值視為八度錯誤而標為 untrusted；母音在 prosody target 中強制 voiced；每個資料列在訓練前檢查 token／duration 長度一致、非有限值、max_tokens／max_frames 等限制[^agents]。

值得注意的是，官方文件對標註前端的描述並不完全一致：Hugging Face model card 寫訓練句子的讀音與重音由 `Haqumei 0.12.4` 提供[^hf]，而 `AGENTS.md` 描述 annotation 階段由 `chibi-yomi` 讀取文字[^agents]。可能的解釋是不同版本或不同階段使用不同前端，或文件未同步更新；但在沒有更多原始碼歷史佐證前，應視為文件層面的不確定性。

## 訓練過程與目標函數

### 訓練規模與最佳化設定

官方 README 與 model card 指出，已發布模型訓練 100,000 steps，在單張 L40S GPU 上約 3.8 小時，使用 16,144 個 clips、兩個聲線[^readme][^hf]。`train.py` 的公開 RECIPE 顯示更細的設定[^train]：

- batch 預算為 9,000 padded frames，最多 32 個 utterances；以 BucketSampler 從 256 筆候選中依長度排序並貪婪打包，再隨機洗牌[^train]。
- 最佳化器為 AdamW，betas=(0.8, 0.99)，generator weight decay 0.01、critics weight decay 0.0；learning rate 3e-4，warmup 1,000 steps，之後每 100,000 steps 減半；gradient clipping 10.0[^train]。
- Teacher forcing 前 3,000 steps 機率維持 1.0，接著以 7,000 steps 線性降為 0.0，最終 acoustic 條件完全由模型自行預測的 prosody 提供[^train]。
- GAN 訓練從第 8,000 step 才開始，`gan_ratio` 設為 0.7、ramp 3,000 steps、`gan_scale_max` 2,000；動態 scaling 會調整 GAN loss 權重，使 GAN 梯度範數約為 reconstruction 梯度的 0.7 倍[^train]。

### 損失函數

訓練目標由多個重建損失與對抗損失組成[^train][^losses]：

- **Duration loss**：對 phoneme 的 `log(1 + duration)` 做 MSE，對 pause-capable token 的 pause 存在與否做 BCE。
- **Prosody loss**：對 log F0 做 MAE（trusted pitch 權重 1.0、內插值權重 0.1）、對 utterance 內 pitch standard deviation 做 MAE、對 voicing 做 BCE、對 normalized log energy 做 MAE。
- **Acoustic / spectral loss**：對 auxiliary mel head 做 MAE；對波形做 multi-resolution STFT loss（三組解析度 (512,128)、(1024,256)、(2048,512)，含 log magnitude MAE 與 spectral convergence）；再對 log-mel distance 加權，總權重為 mel_head 2.0、stft 2.0、mel 10.0。
- **GAN loss**：使用 5 個 `PeriodDiscriminator`（period 2、3、5、7、11）與 3 個 `SpectrogramDiscriminator`（FFT 512/128、1024/256、2048/512）；critic 以 MSE 對 real/fake 訓練，generator 使用 adversarial MSE 加 feature matching L1（權重 30.0）[^train][^losses]。

整體而言，訓練同時監督「token 長度」、「frame 級 prosody」、「mel 表徵」與「波形頻譜」，並在後期加入對抗訓練，目的是讓 source-filter vocoder 的輸出更接近教師錄音，而不是僅靠 mel reconstruction 妥協相位與高頻細節[^train][^losses]。

### 訓練流程

訓練前先由 `prepare dataset` 產生 annotations；`train` 可從 scratch 建立新模型、以 `--resume` 精確續訓，或以 `--init-from` 分支增加新聲線[^agents][^repo]。新增聲線時，新 voice embedding 初始化為既有 voice embedding 的平均值，再從基礎模型的最後一步繼續訓練[^agents]。訓練中也會使用 teacher-forced 與 predicted 兩種模式做驗證，指標包含 mel、STFT、duration、pause accuracy、pitch error（半音）、pitch spread ratio 與 voicing accuracy[^train]。

### Add-voice 方法

`chibi-tts add-voice` 提供自動化聲線客製流程：只需 10–30 秒單一說話者錄音，系統會先擷取參考聲線，接著讓教師模型朗讀約 700 句語料（另有 24 句 validation 與 24 句 test），驗證合成音訊後，將新聲線 clips 與基礎模型既有聲線 clips 以 round-robin 混合，重新抽取特徵與 annotation，再進行至少 1,000 steps 的微調，最後量測每個聲線的 phase noise depth[^agents][^hf]。Phase noise depth 的量測方式是比較 student 與 teacher 在 1–2.5 kHz、2.5–5 kHz 頻帶的 period-to-period correlation，選擇讓 student 不超過 teacher 加 0.01 容差的最小 phase noise 值（0.0、0.2、…、2.0 radians）[^agents][^voice]。這種做法把「聲線克隆」拆成 teacher 資料生成、少量微調與聲學風格校正三步，而不是直接訓練 speaker encoder 或 zero-shot cloning。

## 評估方法與結果

官方評估以 191 句 held-out 測試句為對象，yamato 103 句、mio 88 句；使用 phoneme recognizer 在不看文字的情況下聆聽 `chibi-tts` 與教師的語音，再與 `chibi-yomi` 對句子的讀音比較，計算 PER[^readme][^hf]。結果為：`chibi-tts` 在 yamato 為 0.43%、mio 為 0.73%；教師 Irodori-TTS v4.1-Small 為 0.67% 與 1.29%[^readme][^hf]。速度方面，Chrome／Apple M5／單執行緒、int4 模型加上 `chibi-yomi`，relaxed SIMD 下為 103.2×（yamato）與 105.4×（mio）即時速度，標準 SIMD 下為 47.2× 與 48.7×；瀏覽器中 voice model 佔 10.3 MB WebAssembly memory、chibi-yomi 佔 11.1 MB[^readme][^hf]。

原始碼中的 `evaluate.py` 顯示更完整的評估設計：對 train／validation／test split 與每個聲線，以及 8 句 novel sentences，計算 generated PER、reference PER、duration ratio、DTW 對齊的 log-mel 距離、generated／reference pitch standard deviation 等[^evaluate][^agents]。ASR 使用 `faster-whisper large-v3-turbo`，先將 24 kHz 音訊重採樣至 16 kHz；PER 以 `chibi-yomi` 對腳本的讀音與 ASR transcript 做 edit distance；評估樣本依長度分布的 0.1、0.37、0.63、0.9 分位數決定性抽取[^agents][^evaluate]。8 句 novel sentences 涵蓋疑問句、數字、少見外來語音、重音對比、感嘆句、口語與長句等情境[^agents]。

## 瀏覽器部署與量化

`chibi-tts` 的模型 checkpoint 是包含 `model.safetensors` 與 `config.json` 的資料夾；`config.json` 記錄 format、model、資料來源、training step、input identity 與完整 Config 欄位，且輸入規格不匹配時會在載入時直接失敗，而不是默默降級[^agents][^config]。權重可轉成 GGUF，供 `chibi-runtime` 使用；`chibi-runtime` 以 Rust 寫成，包含共用的 `chibi-core`，負責讀取 GGUF 與執行 float32／float16／int8／int4 矩陣乘法[^runtime]。模型權重由 Hugging Face 以名稱載入，每次載入都驗證 SHA-256 與檔案大小[^runtime]。

`chibi-runtime` 提供 `chibi-runtime/tts` 等 ES module API，`speak(text, {voice, speed, durations, words})` 回傳 `{audio, sampleRate}`；也可載入自訂 reader 或自訂詞典[^runtime]。官方指出瀏覽器需要 WebAssembly SIMD，Node.js 端需 22 版以上；`chibi-runtime` 的 TTS 模組約 178 KB，四個 Wasm 模組合計約 1.9 MB[^runtime]。這套設計使 `chibi-tts` 不需伺服器端推論，適合在裝置端做低延遲、隱私導向的日語語音合成。

## 方法論特點與批判性觀察

### 1. 以較大教師模型蒸餾出極小 TTS

`chibi-tts` 的核心方法論是以 0.8B 等級的教師模型生成大量帶文字標籤的語音，再訓練 4.5M 參數的學生模型[^hf][^irodori41]。這種「合成資料蒸餾」降低收集真人錄音與標註的成本，也讓學生模型能專注學習教師的聲學分布與發音穩定性。不過，學生模型的天花板受教師品質影響；官方 model card 也坦承教師輸出帶有 SilentCipher watermark[^hf]，這表示訓練資料並非完全中立的自然語音。若教師對某些發音、語調或說話風格有系統性偏差，學生模型可能繼承這些偏差；雖然 PER 結果顯示學生在 given-reading 條件下優於教師，但這不能完全排除風格與自然度層面的繼承問題。

### 2. PER 比較的公平性限制

官方 PER 比較中，`chibi-tts` 是「照著 `chibi-yomi` 給定的讀音說」，教師則是「自行從原始文字讀出讀音」[^readme][^hf]。這使得學生的任務在某種程度上比教師容易：學生不必解決漢字讀音歧義與數字正規化，只需忠實合成前端給定的 phoneme 序列。因此 0.43%／0.73% 優於教師 0.67%／1.29% 的結果，應解讀為「學生能高保真地唸出前端提供的讀音」，而不是「學生整體日語朗讀能力超越教師」[^hf][^readme]。若要評估完整 TTS 系統，應把 `chibi-yomi` 的讀音錯誤也納入端到端指標。

### 3. 測試集規模與資料來源的限制

191 句 held-out 測試句與 8 句 novel sentences 的規模偏小，且皆來自專案自行生成的合成語料與兩個教師設計聲線[^readme][^agents]。官方雖以多種 ASR、phoneme recognizer 與 DTW 指標交叉檢查，但仍缺乏對真人錄音、多說話者、噪音環境、長篇段落與情感語音的系統性評估。此外，訓練資料為 LLM 生成的句子，可能偏向特定句式分布；專案也尚未提供與其他日語 TTS 模型（例如 Irodori-TTS 本身或其他開源 TTS）在相同條件下的完整基準比較。

### 4. 架構設計的工程取捨

`chibi-tts` 的創新主要在於把 TTS 管線拆成可微的「文字 encoder → duration → prosody → acoustic → source-filter vocoder」，並且以 cepstral filter、pulse train、phase noise 等訊號處理元件取代常見的神經 vocoder[^model][^readme]。這帶來幾個好處：模型極小、可在瀏覽器以 int4 執行、推論具決定性、易於做 speed／pitch 控制。但代價是模型設計高度依賴人工聲學先驗與許多超參數（FFT 大小、cepstrum 階數、phase noise ramp 頻率、harmonic limit 等），需要仔細調校；同時 source-filter vocoder 的實作細節也讓模型難以直接替換成其他前端或語言[^config][^agents]。專案目前在文件與程式碼層面都把這些限制寫得相當明確，並採取「失敗要明顯、不要默默降級」的工程原則[^agents]。

### 5. 文件與可重現性

專案以 `AGENTS.md` 詳細記錄 checkpoint 格式、資料管線、品質閘門、訓練 schedule 與發佈流程，對可重現性有幫助[^agents]。不過，合成語料 corpus 與模型權重雖公開，`chibi-yomi` 的完整微調合成資料並不公開[^yomi]，而 `chibi-tts` 的教師模型與上游工具版本也可能隨時間變動；此外 README／model card 與 `AGENTS.md` 對 annotation 前端的描述存在差異[^hf][^agents]。因此若要完全重現官方數字，仍需鎖定教師模型、前端與程式碼 commit 的具體版本。

## 結論

`chibi-tts` 是一個以「極小模型＋前端模組化＋教師蒸餾＋瀏覽器 WebAssembly 部署」為核心的日語 TTS 專案。其技術貢獻在於：以 4.5M 參數的 Transformer 與 source-filter vocoder 合成 24 kHz 語音；以 `chibi-yomi` 分離讀音／重音預測；以 `Irodori-TTS v4.1-Small` 合成 16,144 個 clips 作為訓練語料；並以多階段品質閘門、multi-resolution STFT、mel loss 與 GAN 訓練學生模型[^repo][^hf][^train]。官方結果顯示模型在給定讀音條件下具有很低的 PER 與超過 100× 即時速度（relaxed SIMD）[^readme][^hf]。不過，由於教師資料為合成語音、測試集較小、PER 比較條件不對稱，且部分文件描述不一致，對其自然度、泛化能力與方法論完整性的評價仍需保留，並期待後續有更完整的端到端評估與獨立重現。

[^repo]: Simulacra Inc. (n.d.). *chibi-tts* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-tts

[^api]: Simulacra Inc. (2026). *simulacra-inc/chibi-tts repository metadata* [Data set]. GitHub REST API. Retrieved 2026-12-25, from https://api.github.com/repos/simulacra-inc/chibi-tts

[^hf]: Simulacra Inc. (n.d.). *chibi-tts* [Model card]. Hugging Face. Retrieved 2026-12-25, from https://huggingface.co/simulacra-inc/chibi-tts

[^readme]: Simulacra Inc. (n.d.). *README.md: chibi-tts*. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-tts/blob/main/README.md

[^agents]: Simulacra Inc. (n.d.). *AGENTS.md: chibi-tts developer documentation*. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-tts/blob/main/AGENTS.md

[^config]: Simulacra Inc. (n.d.). *config.py: chibi-tts configuration*. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-tts/blob/main/src/chibi_tts/config.py

[^model]: Simulacra Inc. (n.d.). *model.py: chibi-tts network definition*. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-tts/blob/main/src/chibi_tts/model.py

[^train]: Simulacra Inc. (n.d.). *train.py: chibi-tts training loop*. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-tts/blob/main/src/chibi_tts/train.py

[^losses]: Simulacra Inc. (n.d.). *losses.py: chibi-tts loss functions*. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-tts/blob/main/src/chibi_tts/losses.py

[^text]: Simulacra Inc. (n.d.). *text.py: chibi-tts text processing*. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-tts/blob/main/src/chibi_tts/text.py

[^infer]: Simulacra Inc. (n.d.). *infer.py: chibi-tts inference pipeline*. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-tts/blob/main/src/chibi_tts/infer.py

[^evaluate]: Simulacra Inc. (n.d.). *evaluate.py: chibi-tts evaluation*. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-tts/blob/main/src/chibi_tts/evaluate.py

[^voice]: Simulacra Inc. (n.d.). *voice.py: chibi-tts add-voice logic*. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-tts/blob/main/src/chibi_tts/voice.py

[^yomi]: Simulacra Inc. (n.d.). *chibi-yomi* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-yomi

[^yomihf]: Simulacra Inc. (n.d.). *chibi-yomi* [Model card]. Hugging Face. Retrieved 2026-12-25, from https://huggingface.co/simulacra-inc/chibi-yomi

[^runtime]: Simulacra Inc. (n.d.). *chibi-runtime* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-runtime

[^irodori41]: Arata, C. (n.d.). *Irodori-TTS-v4.1-Small* [Model card]. Hugging Face. Retrieved 2026-12-25, from https://huggingface.co/Aratako/Irodori-TTS-v4.1-Small

[^irodori4]: Arata, C. (n.d.). *Irodori-TTS-v4-Small* [Model card]. Hugging Face. Retrieved 2026-12-25, from https://huggingface.co/Aratako/Irodori-TTS-v4-Small
