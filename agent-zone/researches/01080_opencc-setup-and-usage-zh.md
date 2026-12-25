# OpenCC（Open Chinese Convert）安裝與使用指南

本報告說明如何安裝、設定與使用開源中文異體字轉換工具 **OpenCC（Open Chinese Convert）**，涵蓋命令列工具、Python 與 Node.js 綁定、自訂字典與自訂轉換設定，以及從原始碼編譯的方式。內容以官方倉庫 `BYVoid/OpenCC` 的 README、文件與 `data/config` 定義為主要依據。

## 1. 專案概觀

OpenCC 是一套以字典驅動（deterministic）方式進行中文簡繁、地區詞彙與異體字轉換的開源函式庫與工具，主要核心以 **C++** 實作，並提供 Python、Node.js、純 JavaScript、WebAssembly 等多種綁定或移植版本。其轉換完全離線、規則固定、結果可重現，不依賴語言模型 [^readme][^repo]。

| 項目 | 內容 |
|---|---|
| 倉庫 | https://github.com/BYVoid/OpenCC [^repo] |
| 授權 | Apache License 2.0 [^repo] |
| 主要語言 | C++（核心）；另有 Python、Node.js、JS、WASM 綁定 [^readme] |
| 最新正式版本 | 1.4.2，發佈於 2026-08-22 [^release] |
| GitHub 星數 | 約 10.2k（2026-12-25 查閱）[^repo] |
| 建置系統 | CMake（主要）、Bazel（替代）；未支援 Meson [^readme][^cmake] |

OpenCC 的核心設計強調兩點：嚴格區分「簡繁轉換」與「異體字轉換」的對應關係，並支援中國大陸、台灣、香港三個地區的用字與詞彙差異，且字典解耦（decoupled）而可自行擴充 [^readme][^repo]。

```mermaid
flowchart LR
    A[輸入文字 UTF-8] --> B[前處理 normalization<br/>例如 CJK 相容表意文字正規化]
    B --> C[斷詞 segmentation<br/>預設 mmseg]
    C --> D[轉換鏈 conversion_chain<br/>stage 1]
    D --> E[stage 2 ...]
    E --> F[輸出文字 UTF-8]
    subgraph 每個 stage
      G[group 字典<br/>short_circuit / union] --> H[inline 內嵌字典]
      G --> I[text 文字字典]
      G --> J[ocd / ocd2 二進位字典]
    end
    D -.-> G
```

上圖說明 OpenCC 的轉換流程：輸入經前處理與斷詞後，依 `conversion_chain` 中的階段依序套用字典群組（group），每個群組可含多個內嵌（inline）、文字（text）或二進位（ocd/ocd2）字典 [^schema][^wiki]。

## 2. 安裝方式

### 2.1 套件管理器與預編譯檔

| 平台 | 安裝方式 | 備註 |
|---|---|---|
| macOS | `brew install opencc` | 安裝原生 CLI 與函式庫 [^readme] |
| Windows | `winget install opencc` | 另有 x64 可攜版 zip [^readme][^release] |
| Node.js（全域 CLI） | `npm install -g opencc` | 需 Node.js >= 20.17 [^readme] |
| Python | `pip install opencc` | 含 Python API 與基本 CLI [^readme] |
| Debian / Ubuntu | `apt install opencc`（另提供 `opencc-jieba`、`libopencc*`） | 另有官方 deb 預編譯檔 [^readme][^release] |
| Fedora / Arch | 分別透過 `dnf` / `pacman` | [^readme] |

官方於 1.4.2 版本提供十個發佈檔案，包括 Windows x64 可攜版、Debian/Ubuntu amd64 與 arm64 的 deb 壓縮包、原始碼壓縮包（CMake 版與 Bazel 版）、文件 zip、以及資源 zip（字典與設定檔），每個檔案皆附 SHA256 校驗檔 [^release]。

### 2.2 以 CMake 從原始碼編譯

需求：C++ 編譯器（g++ 4.6+、clang 3.2+ 或 MSVC）與 CMake 3.12 以上。marisa-trie、darts-clone、RapidJSON、TCLAP 等相依套件已內附於 `deps/`，也可改用系統版本（如 `-DUSE_SYSTEM_MARISA=ON`）[^cmake][^readme]。

```bash
git clone https://github.com/BYVoid/OpenCC.git
cd OpenCC
mkdir -p build/rel && cd build/rel
cmake -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_INSTALL_PREFIX=/usr/local \
      -DENABLE_GTEST=OFF \
      -DENABLE_BENCHMARK=OFF \
      ../..
make -j"$(nproc)"
sudo make install
```

Linux 與 macOS 也可直接執行倉庫根目錄的 `make` 與 `sudo make install`（預設前綴為 `/usr`）；Windows 則執行 `build.cmd`，其內容等同 `cmake -S. -Bbuild -DCMAKE_INSTALL_PREFIX:PATH=.` 後建置 `install` 目標 [^cmake][^readme]。

常用的 CMake 選項包括 [^cmake][^readme]：

- `ENABLE_GTEST=ON`：啟用 Google Test 測試（`ctest --verbose`）。
- `ENABLE_BENCHMARK=ON`：啟用 Google Benchmark 效能測試。
- `BUILD_PYTHON=ON`：建置 Python 綁定（需 pybind11）。
- `BUILD_OPENCC_JIEBA_PLUGIN=ON`：啟用實驗性的 jieba 斷詞外掛；macOS 頂層建置預設開啟，其餘平台與子專案建置預設關閉。
- `USE_SYSTEM_MARISA`、`USE_SYSTEM_RAPIDJSON`、`USE_SYSTEM_TCLAP`：改用系統相依套件。
- `OPENCC_INSTALL_SHELL_COMPLETIONS=OFF/ON`：控制是否安裝 bash/zsh/fish 補全腳本。

Bazel 使用者可執行 `bazel build //:opencc`，並以 `bazel test --test_output=all //src/... //data/... //python/... //test/...` 執行測試 [^readme]。

### 2.3 安裝結果與檔案位置

安裝佈局遵循 GNUInstallDirs，以 `/usr/local` 為例 [^cmake]：

| 元件 | 路徑 |
|---|---|
| 共享函式庫 | `lib/libopencc.so`（SONAME 為 `libopencc.so.1.4`） |
| 靜態函式庫 | `lib/libopencc.a` |
| 標頭檔 | `include/opencc/`（`opencc.h`、`SimpleConverter.hpp` 等） |
| 設定檔與字典 | `share/opencc/`（如 `s2t.json`、`*.ocd2`） |
| pkg-config | `lib/pkgconfig/opencc.pc` |
| CMake 套件 | `lib/cmake/opencc/OpenCCConfig.cmake` |
| 命令列工具 | `bin/opencc`、`bin/opencc_dict` |
| 外掛 | `lib/opencc/plugins/`（Windows 為 `bin/plugins/`） |

## 3. 內建轉換設定

`-c` 或 `OpenCC(...)` 所接受的設定名稱對應 `share/opencc/` 下的 JSON 檔 [^readme]：

| 設定 | 方向 |
|---|---|
| `s2t` | 簡體 → 繁體（OpenCC 標準） |
| `t2s` | 繁體（OpenCC 標準）→ 簡體 |
| `s2tw` | 簡體 → 台灣正體 |
| `tw2s` | 台灣正體 → 簡體 |
| `s2twp` | 簡體 → 台灣正體（含台灣常用詞彙，如「滑鼠」「資料庫」） |
| `tw2sp` | 台灣正體 → 簡體（含中國大陸常用詞彙） |
| `s2hk` | 簡體 → 香港繁體 |
| `hk2s` | 香港繁體 → 簡體 |
| `t2tw` / `tw2t` | OpenCC 標準繁體 ↔ 台灣正體 |
| `t2hk` / `hk2t` | OpenCC 標準繁體 ↔ 香港繁體 |
| `s2hkp` / `hk2sp` | 含香港／大陸詞彙，仍在開發中 |
| `t2jp` / `jp2t` | 日文舊字體 ↔ 新字體（探索性） |
| `t2seal` / `s2seal` / `seal2t` | 繁體／簡體 ↔ 小篆（Unicode 18.0 篆書區塊，探索性） |

此外，1.4.1 起 macOS 頂層建置預設附帶 `opencc-jieba` 外掛，提供 `s2t_jieba.json`、`s2tw_jieba.json`、`s2hk_jieba.json`、`s2twp_jieba.json`、`tw2sp_jieba.json` 等外掛版設定 [^readme]。

## 4. 命令列使用

### 4.1 基本轉換

```bash
# 檔案轉檔
opencc -c s2t.json -i input.txt -o output.txt

# 標準輸入／輸出
echo "汉字" | opencc -c s2twp.json

# 指定自訂資料目錄（設定檔與字典的搜尋路徑）
OPENCC_DATA_DIR=/path/to/your/config/dir opencc -c myconfig.json -i in.txt -o out.txt
```

原生 CLI 選項 [^readme]：

| 選項 | 說明 |
|---|---|
| `-c, --config <file>` | 指定設定檔，例如 `s2t.json` |
| `-i, --input <file>` | 輸入檔（預設標準輸入） |
| `-o, --output <file>` | 輸出檔（預設標準輸出） |
| `--segmentation` | 只輸出斷詞結果（JSON） |
| `--inspect` | 輸出完整檢視結果（斷詞、各階段轉換、最終輸出，JSON） |
| `--ambiguities` | 以一對多字典對應標記輸出片段，輸出為 JSONL |
| `--include-tofu-risk-dictionaries` | 是否包含可能輸出缺字（tofu）的字典（Python 與 npm CLI 支援） |
| `--resource-zip <file>` | 從資源 zip 載入設定與字典（僅 Python CLI 支援） |

`--segmentation`、`--inspect`、`--ambiguities` 三者互斥，且僅原生 C++ CLI 支援；Python 與 npm 的 CLI 僅支援基本的檔案／標準輸入轉換 [^readme]。

### 4.2 診斷模式範例

```bash
echo "他只看了几行日志，就一叶知秋" | opencc -c s2twp.json --segmentation
# {"input":"...","segments":["他","只看","了几行","日志","，就","一叶知秋"]}

echo "他只看了几行日志，就一叶知秋" | opencc -c s2twp.json --inspect
# 含 segments、stages（各階段轉換結果）與 output

printf '大战文丑的时候，他的头发很干燥' | opencc -c s2t.json --ambiguities
# {"def":"文丑"} / {"amb":{"t":"文丑","s":0}} ...
```

`--inspect` 很適合用來除錯自訂轉換鏈：可看出每個 `conversion_chain` 階段實際做了什麼轉換 [^readme]。

### 4.3 1.4.2 效能改善

1.4.2 在轉換熱路徑上略過不可能匹配的字元片段，官方稱純文字語料整體轉換時間最低可降至原本的約 1/7（例如 22 MB 繁體語料執行 `t2s` 由 3.40 秒降至 0.52 秒）；同時修正 `s2twp` 貪婪匹配、`tw2t`/`tw2s` 對簡體「么」的破壞性轉換、以及 `.ocd` 在 big-endian 平台載入空字典的問題 [^release]。

## 5. 程式庫綁定

### 5.1 Python

```bash
pip install opencc
```

```python
import opencc

converter = opencc.OpenCC('s2twp')          # 或 's2twp.json'
print(converter.convert('鼠标'))             # 滑鼠
print(opencc.CONFIGS)                        # 可用的設定檔清單
print(opencc.__version__)
```

Python 封裝提供 `opencc.OpenCC(config, include_tofu_risk_dictionaries=True, resource_zip=None)` 建構子與 `convert(text)` 方法；`convert` 僅處理字串，檔案轉換需自行讀寫檔案或改用 CLI 的 `-i`/`-o` [^readme][^pypi]。`config` 可傳入設定名稱或完整路徑，未帶副檔名時會自動補上 `.json` [^pypi]。

### 5.2 Node.js

```bash
npm install opencc
```

```ts
import { OpenCC } from 'opencc';

const converter = new OpenCC('s2t.json');
console.log(await converter.convertPromise('汉字'));   // 漢字

// 內嵌設定（不需外部設定檔）
const inline = OpenCC.fromConfig({
  name: 'Demo Inline Config',
  conversion_chain: [{ dict: { type: 'inline', entries: { '鼠标': '滑鼠' } } }],
});
console.log(inline.convertSync('鼠标'));              // 滑鼠
```

npm 套件要求 Node.js >= 20.17，透過 `@opencc/opencc-<platform>-<arch>` 預編譯套件支援 macOS（x64/arm64）、Linux（x64/arm64）與 Windows（x64）；無預編譯檔的平台會在安裝時以 Bazel 從原始碼編譯並重新產生字典，需要 C++ 工具鏈與網路。Bun 與 Deno 可透過 npm 相容性使用 [^readme]。

### 5.3 C / C++

```cpp
#include "SimpleConverter.hpp"
const opencc::SimpleConverter converter("s2t.json");
std::string out = converter.Convert("汉字");   // 漢字
```

```cpp
#include "opencc.h"
opencc_t od = opencc_open("s2t.json");
char* out = opencc_convert_utf8(od, input, strlen(input));
/* ... 使用 out ... */
opencc_convert_utf8_free(out);
opencc_close(od);
```

以 pkg-config 編譯：`g++ -std=c++17 example.cpp $(pkg-config --cflags --libs opencc) -o example`；CMake 專案則用 `find_package(OpenCC REQUIRED)` 與 `target_link_libraries(app OpenCC::OpenCC)` [^cmake]。若需指定字典與外掛搜尋目錄，可傳入 `FilesystemResourceProvider` 建構 `SimpleConverter` [^cmake]。

其他社群移植版本包括 Swift（SwiftyOpenCC）、Java（opencc4j）、Android、PHP、Go、Dart 等 [^readme]。

## 6. 自訂字典與設定檔

### 6.1 文字字典格式

OpenCC 的原始字典是 UTF-8 文字檔，每行以**定位字元（Tab）**分隔來源與目標，`#` 開頭為註解，空行忽略；一對多對應時目標以空白分隔 [^wiki]：

```text
# 簡體 → 繁體（範例）
鼠标	滑鼠
网络	網絡
丑	醜 丑
```

將文字字典編譯為二進位檔需使用 `opencc_dict` [^wiki]：

```bash
# text -> ocd2（現代預設格式）
opencc_dict -f text -t ocd2 -i mydict.txt -o mydict.ocd2

# 合併多個文字字典
opencc_dict -f text -t ocd2 -i dict1.txt dict2.txt -o merged.ocd2

# ocd2 轉回文字以便檢視
opencc_dict -f ocd2 -t text -i mydict.ocd2 -o mydict_export.txt
```

`opencc_dict` 的輸入格式可為 `text`、`text_space`、`ocd2`、`ocd`、`cppjieba_utf8`，輸出格式可為 `text`、`ocd2`、`ocd` [^wiki]。`.ocd2` 是 marisa-trie 為基礎的二進位字典，**不具跨平台可攜性**（同時相依於位元組序與 32/64 位元字寬）；舊版 `.ocd`（Darts 為基礎）自 1.4.1 起字寬無關，但仍相依於位元組序 [^wiki]。

### 6.2 設定檔結構

設定檔為 JSON，必填欄位為 `name` 與 `conversion_chain`，可選 `normalization`（前處理）與 `segmentation`（斷詞，預設 `mmseg`）；每一層都禁止未知欄位。1.3.2 起支援有限 JSONC（`//`、`/* */` 註解與尾隨逗號）[^schema][^readme]。

```json
{
  "name": "簡體轉台灣正體（自訂詞）",
  "conversion_chain": [
    {
      "dict": {
        "type": "group",
        "match_policy": "short_circuit",
        "dicts": [
          { "type": "inline", "entries": { "麦旋风": "冰炫風" } },
          { "type": "ocd2", "file": "STPhrases.ocd2" },
          { "type": "ocd2", "file": "STCharacters.ocd2" }
        ]
      }
    }
  ]
}
```

字典型別有三種 [^schema][^readme]：

| 型別 | 欄位 | 說明 |
|---|---|---|
| 檔案字典 | `type`: `text` / `ocd` / `ocd2`，`file` | 外部字典檔，可加 `may_output_tofu` |
| 內嵌字典 | `type`: `inline`，`entries` | 直接寫在設定檔的鍵值對；鍵不可重複，值須為非空字串，不做 trim、大小寫或 Unicode 正規化 |
| 群組字典 | `type`: `group`，`match_policy`，`dicts` | 可遞迴巢狀；`short_circuit` 依序嘗試、遇到首個匹配即停（常用於覆寫優先）；`union` 視所有子字典為聯集，取最長前綴，同長度再依順序決勝 |

內嵌字典的優先順序由其所在 `group.dicts` 的順序決定；`entries` 的輸出仍會通過後續的 `conversion_chain` 階段 [^schema]。官方 `examples/config/` 目錄另提供含自訂斷詞字典與標點符號覆寫的範例設定，適合學習自訂設定 [^readme]。

若只想在既有設定上「補幾個詞」，最簡單的做法是把內嵌字典放在 `group` 的第一位並使用 `short_circuit`；若要合成自己的字典檔，則先用 `opencc_dict` 轉成 `.ocd2` 或直接引用 `text` 型別（可省去編譯步驟，但檔案較大且載入較慢）[^schema][^wiki]。

## 7. 常見注意事項

- **選對設定**：單純簡繁用 `s2t`／`t2s`；要台灣用語（滑鼠、資料庫）用 `s2twp`；要香港用字則用 `s2hk`／`s2hkp` [^readme]。
- **字典搜尋路徑**：原生 CLI 以 `OPENCC_DATA_DIR` 覆寫；C++ 可傳入 `ResourceProvider`；自訂設定中引用的字典檔路徑會相對於設定檔或搜尋路徑解析 [^readme][^cmake]。
- **`.ocd2` 不可跨架構共用**：在 64 位元環境建置的 `.ocd2` 拿到 32 位元環境可能被默默讀錯，arm64／x86-64 也應分別建置 [^wiki]。
- **Python／npm CLI 功能較少**：`--inspect`、`--segmentation`、`--ambiguities` 需要原生 C++ CLI；只有原生 CLI 支援外掛式斷詞與 jieba 外掛 [^readme]。
- **版本差異**：1.4.2 與 1.4.1 的 C++ ABI 相同（SOVERSION 1.4），從 1.4.0／1.4.1 升級的 C++ 程式不需重新連結；Windows 二進位自 1.4.2 起具 Authenticode 簽章 [^release]。

## 參考資料

[^repo]: BYVoid. (n.d.). *BYVoid/OpenCC: Open Chinese Convert*. GitHub. Retrieved 2026-12-25, from https://github.com/BYVoid/OpenCC

[^readme]: BYVoid. (2026). *OpenCC README.md* [Source code documentation]. GitHub. https://raw.githubusercontent.com/BYVoid/OpenCC/master/README.md

[^release]: BYVoid. (2026-08-22). *OpenCC ver.1.4.2* [Release notes]. GitHub. https://github.com/BYVoid/OpenCC/releases/tag/ver.1.4.2

[^cmake]: BYVoid. (2026). *OpenCC 建置與安裝文件（doc/README.md、CMakeLists.txt、opencc.pc.in）* [Source code documentation]. GitHub. https://github.com/BYVoid/OpenCC/tree/master/doc

[^pypi]: BYVoid. (2026). *OpenCC Python 套件原始碼（python/opencc/__init__.py、python/opencc/cli.py）* [Source code]. GitHub. https://github.com/BYVoid/OpenCC/tree/master/python/opencc

[^schema]: BYVoid. (2026). *opencc_config.schema.json* [JSON Schema]. GitHub. https://raw.githubusercontent.com/BYVoid/OpenCC/master/data/config/opencc_config.schema.json

[^wiki]: BYVoid. (2026). *OpenCC 字典格式與設定文件（data/config、data/dictionary、src/DictConverter.cpp、src/README）* [Source code documentation]. GitHub. https://github.com/BYVoid/OpenCC/tree/master/src
