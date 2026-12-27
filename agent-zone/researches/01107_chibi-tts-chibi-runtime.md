# chibi-tts 與 chibi-runtime 調查報告

## 摘要

**chibi-tts** 是一個總參數僅約 4.5M 的日文語音合成（Text-to-Speech, TTS）模型，取輸入文字後輸出 24 kHz 語音，內建 `yamato` 與 `mio` 兩個聲音[^fts]。它本身不直接內含讀音規則，需搭配同團隊的文字前端模型 **chibi-yomi**（10.3M 參數）處理日文讀音與音高重音（pitch accent）[^fyomi]。而 **chibi-runtime** 不是模型，而是用 Rust 編寫、可在瀏覽器以 WebAssembly 執行的推論執行環境，提供 ASR、TTS、yomi、LLM 等 chibi 系列模型共用核心[^frt]。

換句話說：`chibi-runtime` 是「跑模型的 WASM runtime」，`chibi-tts` 是「被跑的日文 TTS 模型」；兩者常一起出現，但並非同義詞。整體生態由 Simulacra Inc. 釋出，程式碼與權重採 Apache License 2.0[^frt][^fts]。

## 定位與生態系

Simulacra Inc. 的 GitHub 組織與 Hugging Face 帳號下有一組「chibi」日文語音與語言模型，訴求是極小權重、可在瀏覽器端離線執行、不將資料送往伺服器[^forg][^frt]：

| 專案 | 類型 | 參數 | 權重（int4/int8） | GitHub stars |
|---|---|---|---|---|
| chibi-tts | 日文 TTS 模型 | 4.5M | 3.1 MB / 5.1 MB | 198 |
| chibi-runtime | WASM 推論 runtime | — | npm 套件約 1.9 MB | 61 |
| chibi-yomi | 日文讀音與重音模型 | 10.3M | 6.8 MB / 11.2 MB | 35 |
| chibi-asr | 日文語音辨識模型 | 27.7M | 18.0 MB / 30.0 MB | 27 |
| chibi-llm | 日文角色對話 LLM | 66.7M | 71.3 MB（int8） | 3 |

star 數為 2026-12-25 自 GitHub 頁面所見[^frt][^ftts][^fyomi][^fasr][^fllm]。chibi-runtime 的 star 數低於 100，但主題屬於小眾的瀏覽器端日文語音／語音模型領域，且 chibi-tts 在 Hugging Face 有約 4 萬次/月下載量級、npm 套件亦已發佈[^fnpm][^fts]，故仍具調查價值。

## chibi-tts 模型架構

### 管線

chibi-tts 的推論管線如下[^fttsr]：

```mermaid
flowchart LR
    A["輸入日文文字"] --> B["句子切分"]
    B --> C["chibi-yomi<br/>讀音與音高重音<br/>（含母音無聲化規則）"]
    C --> D["Voice model（4.5M 參數）"]
    D --> E["24 kHz 語音"]
    subgraph D1["Voice model 內部"]
        F["Transformer<br/>文字編碼器"] --> G["時長預測器<br/>每 token 對應 256-sample 影格"]
        G --> H["韻律 Transformer<br/>預測每影格音高、有聲/無聲、能量"]
        H --> I["聲學 Transformer"]
        I --> J["Source-filter vocoder<br/>脈衝列 + 噪音 經兩組濾波器"]
    end
    D -.-> D1
```

- chibi-yomi 會把每個音素標上 0 至 3 的音高值，並以固定規則標記無聲化母音[^fttsr]。
- 文字編碼器先用 Transformer 讀取 token；時長預測器為每個 token 決定由多少個 256-sample 影格組成；韻律 Transformer 再逐影格預測音高、有聲程度與能量；聲學 Transformer 產生聲學特徵；最後由 **source-filter vocoder** 以預測音高生成脈衝列並整形噪音，兩者相加成為語音[^fttsr]。
- 聲音的 embedding 會同時加入 token 與影格表徵中[^fttsr]。
- 三個 Transformer 使用同一種區塊堆疊：具旋轉位置嵌入（rotary positions）的 self-attention、depthwise convolution、feed-forward layer[^fttsr]。
- 此架構並非 Kokoro、StyleTTS 或 VITS；原始程式碼源自開源專案 tiny-voca（Apache-2.0，作者 Muhammed Nazeem）[^fts]。

### 訓練來源與蒸餾方式

chibi-tts 並非直接以真人錄音訓練，而是向較大的教師模型學習[^fts][^firodori]：

- 教師模型為 **Irodori-TTS v4.1-Small**（作者 Chihiro Arata / Aratako），約 0.8B 參數、Flow Matching（RF-DiT）架構、採 ModernBERT-ja-310M 文字編碼器與 DACVAE，授權 MIT，僅支援日文[^firodori]。
- 訓練語句由 LLM 產生（CC0 1.0），語音為 Irodori-TTS v4.1-Small 合成結果，並使用其編碼器 **Semantic-DACVAE-Japanese-32dim**[^fts]。
- 資料檢查與對齊使用日文 HuBERT 音素 CTC 模型、torchfcpe 音高追蹤、Qwen3-ASR-1.7B 二次檢查誤讀；讀音與重音由 Haqumei 0.12.4 提供[^fts]。
- 最終模型由 16,144 段、兩個聲音的語料訓練，約 100,000 步，在單張 L40S GPU 上耗時約 3.8 小時[^ftts]。

### 聲音與客製化

- 內建兩個聲音：`yamato`（男聲）與 `mio`（女聲）[^fts]。
- 官方提供 `chibi-tts add-voice`，可從 10 至 30 秒的說話者錄音新增聲音[^ftts]；Hugging Face 上也可見多個社群以同方式微調出的衍生聲音模型[^fhfsearch]。
- 可針對單句提供自訂詞典與重音標記（以 `'` 標示重音下墜位置）[^frt]。

## chibi-runtime 執行環境

- 以 Rust 撰寫，編譯為 WebAssembly，每個模型是獨立 WASM 模組，約 178–302 KB[^frt]。
- 共用核心 **chibi-core** 負責讀取 GGUF 格式權重（支援 f32、f16、int8、int4）與矩陣乘法[^frt]。
- 使用 SIMD，並在瀏覽器支援時使用 relaxed SIMD；所有模型在單一執行緒上運行[^frt]。
- 模型檔自 Hugging Face 或其他自架來源下載，以 SHA-256 與檔案大小驗證完整性，並以 Web Worker 保持頁面回應[^frt]。
- 支援瀏覽器與 Node.js 22 以上版本；npm 安裝方式為 `npm install chibi-runtime`[^frt][^fnpm]。
- chibi-tts 的 GGUF 檔僅能被 chibi-runtime 使用；若要換用其他讀音前端（如 Google Mecari、LexiBit-Yomi），可透過 `reader` 介面替換[^frt][^fts]。

## 效能 benchmark

官方 README 與模型卡提供的數據（測試環境為 Apple M5、Chrome、單執行緒，使用 int4 權重）[^frt][^fts]：

| 指標 | 數值 |
|---|---|
| 速度（relaxed SIMD，yamato） | 即時速度的 103.2 倍 |
| 速度（relaxed SIMD，mio） | 即時速度的 105.4 倍 |
| 速度（一般 SIMD，yamato / mio） | 47.2 倍 / 48.7 倍 |
| chibi-tts WASM 記憶體 | 10.3 MB |
| chibi-tts int4 權重 | 3.1 MB |
| chibi-yomi int4 權重 | 6.8 MB |
| WASM 模組大小 | 178 KB |
| 音素錯誤率（yamato / mio） | 0.43% / 0.73% |
| 教師模型音素錯誤率（yamato / mio） | 0.67% / 1.29% |

對照其他 chibi 模型：chibi-asr（int8）約 29.7 倍即時速度、30 MB 權重、302 KB 模組；chibi-yomi（int4）約 4.4 ms/句、11.1 MB 記憶體；chibi-llm（int8）約 16.1 ms/token、88.9 MB 記憶體[^frt]。

## 使用方式

瀏覽器端（JavaScript）[^frt][^fts]：

```js
import { load } from "chibi-runtime/tts";

const speaker = await load("chibi-tts");
const { audio, sampleRate } = speaker.speak("今日はいい天気ですね。", { voice: "mio" });
```

Python 端需另外安裝 chibi-tts 與 chibi-yomi 的 GitHub 套件並下載權重[^fts]：

```python
import soundfile, chibi_tts
from chibi_tts.text import reader

model = chibi_tts.load("chibi-tts")
yomi = reader("chibi-yomi", "chibi-yomi/words.tsv")
wave, utterances = chibi_tts.speak(model, yomi, "今日はいい天気ですね。", "yamato")
soundfile.write("hello.wav", wave.numpy(), 24000)
```

其他功能包含：`durations` callback 控制每個音素時長、`speed` 調整語速、`words` 傳入自訂讀音、以 `base` 選項自架模型檔案等[^frt]。

## 限制與注意事項

- **僅支援日文**：chibi-tts 是日文 TTS，chibi-yomi 處理日文讀音（另含約 8,834 個英文詞彙詞典以處理日文中的外來語），不支援中文（含台灣華語）[^fts][^fyomi]。
- 必須搭配 chibi-yomi 的權重與英語詞典才能處理文字，單獨 chibi-tts 權重不足[^fts]。
- GGUF 檔僅供 chibi-runtime 使用；若要在其他框架推論需使用 safetensors 權重[^fts]。
- 教師模型 Irodori-TTS 的官方輸出帶有 SilentCipher 浮水印，chibi-tts 係蒸餾其合成語音[^fts][^firodori]。
- 官方 benchmark 與音素錯誤率屬專案自行量測，未見第三方獨立驗證；本報告亦未找到獨立的效能評測文獻。

## 同類定位比較

| 面向 | chibi-tts | chibi-runtime |
|---|---|---|
| 本質 | 模型權重與推論程式 | WASM 推論引擎 |
| 參數規模 | 4.5M（int4 約 3.1 MB） | 不適用（各模型模組 178–302 KB） |
| 語言 | 日文 | 通用執行環境（chibi 系列模型） |
| 授權 | Apache-2.0 | Apache-2.0 |
| 主要使用場景 | 瀏覽器／CPU 端日文語音合成 | 在瀏覽器或 Node.js 載入並執行 chibi 模型 |

## 結論

chibi-tts 是一個以蒸餾方式從 Irodori-TTS v4.1-Small 學得、參數僅 4.5M 的日文 TTS 模型，透過 chibi-yomi 取得讀音與音高重音，再經文字編碼器、時長預測、韻律與聲學 Transformer 及 source-filter vocoder 產生 24 kHz 語音[^fts][^fttsr]。chibi-runtime 則是將這些模型以 Rust 編譯成 WebAssembly、靠 GGUF 權重與 chibi-core 在瀏覽器單執行緒執行的推論環境，官方數據稱 chibi-tts 在 Apple M5 上可達約 103–105 倍即時速度[^frt][^fts]。其特色是極小體積、可離線於瀏覽器執行且支援用短錄音新增聲音，但目前僅限日文，並未提供台灣華語或中文語音能力[^fts]。

## 參考文獻

[^fts]: Simulacra Inc. (n.d.). *chibi-tts* [Model]. Hugging Face. Retrieved 2026-12-25, from https://huggingface.co/simulacra-inc/chibi-tts
[^frt]: Simulacra Inc. (n.d.). *chibi-runtime* [GitHub repository]. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-runtime
[^fttsr]: Simulacra Inc. (n.d.). *README.md* [Source code]. GitHub. Retrieved 2026-12-25, from https://raw.githubusercontent.com/simulacra-inc/chibi-runtime/main/README.md
[^ftts]: Simulacra Inc. (n.d.). *chibi-tts* [GitHub repository]. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-tts
[^fyomi]: Simulacra Inc. (n.d.). *chibi-yomi* [Model]. Hugging Face. Retrieved 2026-12-25, from https://huggingface.co/simulacra-inc/chibi-yomi
[^fasr]: Simulacra Inc. (n.d.). *chibi-asr* [GitHub repository]. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-asr
[^fllm]: Simulacra Inc. (n.d.). *chibi-llm* [GitHub repository]. Retrieved 2026-12-25, from https://github.com/simulacra-inc/chibi-llm
[^forg]: Simulacra Inc. (n.d.). *simulacra-inc* [GitHub organization]. Retrieved 2026-12-25, from https://github.com/simulacra-inc
[^firodori]: Arata, C. (n.d.). *Irodori-TTS-v4.1-Small* [Model]. Hugging Face. Retrieved 2026-12-25, from https://huggingface.co/Aratako/Irodori-TTS-v4.1-Small
[^fnpm]: npm. (n.d.). *chibi-runtime*. Retrieved 2026-12-25, from https://www.npmjs.com/package/chibi-runtime
[^fhfsearch]: Hugging Face. (n.d.). *Models containing "chibi-tts"*. Retrieved 2026-12-25, from https://huggingface.co/models?search=chibi-tts
