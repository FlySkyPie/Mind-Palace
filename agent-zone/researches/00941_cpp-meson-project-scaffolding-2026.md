# 2026 年如何無需手寫檔案、快速建立 C++ Meson 專案

## 摘要（TL;DR）

- **官方內建答案：`meson init`**。它隨 Meson 一起發佈，用一條指令就能產生 `meson.build` 與範例原始碼，是 Meson 生態中「最接近 `npm create vite`」的體驗[^meson-init]。
- Meson 本身**沒有**使用者可選的 `--template` 參數；樣板是內建、依語言硬編碼的，你只能用 `-l/--language` 選擇語言[^meson-init][^pr14086]。
- 若想要 CI、測試框架、linter、封裝等完整骨架，2026 年主流做法是把 Meson 的 C++ 樣板交給**通用專案樣板引擎**（cookiecutter / copier / cruft）渲染，或直接 clone 一個社群維護的 Git 樣板庫[^cookiecutter][^copier][^cruft]。
- 另一個選項是 **muon**（用 C99 重寫的 Meson 相容實作），同樣提供 `muon init`[^muon]。
- 整體而言：**沒有出現像 `create-vite` 那樣單一、爆紅的第三方 C++ Meson 腳手架工具**；2026 年的實務是「`meson init` 打底 + 社群模板補完」。

---

## 背景與名詞說明

本報告假設讀者熟悉 C++，但未必熟悉 Meson。

- **建置系統（build system）**：把原始碼編譯、連結成可執行檔或函式庫的自動化工具。C++ 常見的有 CMake、Meson、Bazel 等。
- **Meson**：一個以 Python 實作、強調速度與易用性的開源建置系統，使用 `meson.build`（DSL 描述檔）定義專案結構[^meson-repo]。
- **腳手架（scaffolding）**：自動產生專案骨架檔案（目錄結構、建置描述檔、範例程式、CI 設定等）的行為。前端生態的 `npm create vite` 是典型例子。
- **cookiecutter / copier / cruft**：與語言無關的「專案模板引擎」。它們讀取一份含佔位變數的模板，經使用者互動輸入後，渲染出完整專案目錄[^cookiecutter][^copier][^cruft]。

---

## 方法一：`meson init`（官方內建，首選）

### 指令概要

`meson init` 於 Meson 0.45.0 引入，官方描述為「基於樣板建立一組基本建置檔案」[^meson-init]。完整語法：

```text
meson init [-h] [-C WD] [-n NAME] [-e EXECUTABLE] [-d DEPS]
           [-l {c,cpp,cs,cuda,d,fortran,java,objc,objcpp,rust,vala}] [-b]
           [--builddir BUILDDIR] [-f] [--type {executable,library}]
           [--version VERSION]
           [sourcefile ...]
```

### 參數一覽

| 參數 | 說明 | 預設值 |
|------|------|--------|
| `sourcefile` | 來源檔（位置參數）。 | 自動偵測當前目錄 |
| `-C WD` | 先切換到指定目錄再執行。 | — |
| `-n NAME` / `--name` | 專案名稱。 | 當前目錄名稱 |
| `-e EXECUTABLE` / `--executable` | 可執行檔名稱。 | 同專案名稱 |
| `-d DEPS` / `--deps` | 依賴清單，以逗號分隔。 | — |
| `-l` / `--language` | 語言：`c`、`cpp`、`cs`、`cuda`、`d`、`fortran`、`java`、`objc`、`objcpp`、`rust`、`vala`。 | 依來源檔副檔名自動判斷 |
| `-b` / `--build` | 產生後立即建置。 | 關閉 |
| `--builddir` | 建置目錄。 | `build` |
| `-f` / `--force` | 強制覆寫既有檔案。 | 關閉 |
| `--type` | 專案型別：`executable` 或 `library`。 | `executable` |
| `--version` | 專案版本。 | `0.1` |

### 產生哪些檔案

行為取決於目錄是否為空：

- **空目錄**：產生一個範例專案。`--type executable` 時產生 `meson.build` 加上一個主程式檔（C++ 為 `app.cpp` 之類）；`--type library` 時，C++ 會產生 `meson.build`、`<name>.cpp`、`<name>.hpp` 與 `<name>_test.cpp`[^meson-init]。
- **非空目錄（已有來源檔）**：只產生 `meson.build`，並把既有來源檔納入建置描述；若要覆寫既有 `meson.build` 需加 `--force`[^meson-init]。

### 實用範例

```bash
# 在空目錄建立 C++ 可執行程式範例
meson init -l cpp

# 建立 C++ 函式庫專案，並指定名稱與版本
meson init -n mylib -l cpp --type library --version 0.2.0

# 在既有原始碼目錄「補上」meson.build
meson init -l cpp -C ./sourcedir

# 產生後立刻建置
meson init -l cpp --build
```

### 2025 年的現代化：PR #14086

Meson 在 2025 年由開發者 dcbaker 提交的 PR #14086「Cleanup and modernize the templates and commands used by `meson init`」，被納入 **Meson 1.8.0（2025-04-28 釋出）**，大幅翻新了 `meson init` 產生的內容[^pr14086][^meson-1-8-0]。重點變更：

- 產生的 `meson.build` 現在一律帶有 `meson_version : '>= 1.0.0'`（Rust 樣板為 `>= 1.3.0`）[^pr14086]。
- 統一「全新專案」與「為既有專案加入 Meson」兩條程式路徑，並避免覆寫既有檔案[^pr14086]。
- 樣板改用 `library()` 取代 `shared_library()`，`pkgconfig` 產生器改用現代參數風格[^pr14086]。
- 函式庫樣板加入 `meson.override_dependency()`（利於被當作子專案使用）、`gnu_symbol_visibility : 'hidden'`，並為 `declare_dependency()` 與可執行檔補上 `dependencies`[^pr14086]。
- Vala 樣板移除多餘的 `'c'` 語言宣告，統一縮排與格式[^pr14086]。
- 曾提議把 C++ 標準從 `c++14` 提升到 `c++20`，但因舊編譯器（bionic）CI 失敗而**未採用**，預設仍為 `c++14`[^pr14086]。

### `meson init` 的限制

- **沒有 `--template` 參數**：無法挑選自訂樣板[^meson-init]。
- 只產生扁平結構，**不建立子目錄、不含 `subdir()` 呼叫**[^meson-init]。
- 不產生 CI 設定、README、授權檔、editorconfig、linter 設定或測試框架[^meson-init]。
- 若目錄含無法辨識的檔案，會以「找不到可辨識的來源檔」錯誤中止[^meson-init]。

---

## 方法二：通用模板引擎 + 社群 C++ Meson 樣板

若 `meson init` 的極簡骨架不足，2026 年的做法是用通用模板引擎渲染一份更完整的社群樣板。

### 三個主流模板引擎

| 工具 | GitHub | 星數（約） | 特色 | 更新/版本 |
|------|--------|-----------|------|-----------|
| **cookiecutter** | `cookiecutter/cookiecutter` | 約 25.2k | 最大生態系，Jinja2 樣板 | 2026 年仍維護[^cookiecutter] |
| **copier** | `copier-org/copier` | 約 3.8k | 內建「樣板更新」能力（`copier update`），可把模板變更合併回專案 | 約 v9.19.1（2026-10-13）[^copier] |
| **cruft** | `cruft/cruft` | 約 1.6k | 疊在 cookiecutter 之上，補上 `cruft update / check` 的生命週期管理 | v2.16.0（2024-12-25）[^cruft] |

三者與語言無關，皆可用來渲染任何 C++ Meson 樣板。

### 可用的 C++ Meson 樣板（社群）

| 樣板 | GitHub | 星數（約） | 最近更新 | 內容 |
|------|--------|-----------|---------|------|
| **cookiecutter_meson_cpp** | `10-neon/cookiecutter_meson_cpp` | 0 | 2026-01-01 | doctest 單元測試、nanobench 效能測試、clang-format/tidy、clangd、VSCode 設定[^10neon] |
| **cpp-meson-template** | `guidantas21/cpp-meson-template` | 3 | 2026-08-13 | 拆分 `meson/` 子目錄、CI、format/lint 腳本、sanitizer 選項[^guidantas] |
| **cpp_template** | `cshmookler/cpp_template` | 3 | 2025-08 | Conan + Meson、Git tag 自動版號、LLVM 工具、GoogleTest[^cshmookler] |
| **nixoncpp** | `tomasmark79/nixoncpp` | 5 | 2026-11 | Nix 可重現環境、交叉編譯、GoogleTest、ASan/UBSan、Doxygen[^nixoncpp] |

使用方式（以 cookiecutter 套用上表第一個樣板為例）：

```bash
# 安裝 cookiecutter（可用 pip 或 uv）
uv tool install cookiecutter

# 渲染樣板
cookiecutter https://github.com/10-neon/cookiecutter_meson_cpp.git
```

該樣板的互動變數只有一個 `project_name`，其餘（`project_slug`、`namespace`）由模板自動推導[^10neon]。

若改用 copier，語法為：

```bash
copier copy gh:some-user/meson-cpp-template ./myproject
```

**重要提醒**：截至本報告撰寫時，GitHub 上**找不到任何專為 C++ 搭配 Meson 而寫的 Copier 樣板**；C++ Meson 的專用模板目前幾乎只有 cookiecutter 一份（即上表的 `10-neon/cookiecutter_meson_cpp`）[^bjorn-search][^10neon]。若堅持使用 copier 的「可回併模板更新」功能，需自行從零打造樣板。

---

## 方法三：muon

**muon** 是用 C99 從零重寫、與 Meson 相容的實作，體積小、依賴少，適合嵌入式或想避開 Python 的環境，同樣提供 `muon init`[^muon]。

```bash
muon init -l cpp --type executable -n myproject
```

它並未在樣板能力上超越 `meson init`，主要在於「不同實作」而非「更豐富骨架」[^muon]。

---

## 決策流程

```mermaid
graph TD
    A[想建立 C++ Meson 專案] --> B{只需最基本骨架嗎?}
    B -- 是 --> C[使用官方內建 meson init]
    B -- 否 --> D{想要模板變更可回併嗎?}
    D -- 是 --> E[copier 或 cruft 套用社群樣板]
    D -- 否 --> F[cookiecutter 或直接 clone Git 樣板庫]
    A --> G{環境不想用 Python / 要輕量?}
    G -- 是 --> H[muon init]
```

---

## 批判性反思與注意事項

- **`meson init` 是唯一「官方且普及」的答案**：它隨 Meson 發佈、維護活躍，最接近 `npm create vite` 的體驗；但功能刻意保持極簡[^meson-init]。
- **生態碎片化、樣板星數普遍偏低**：上表多數 C++ Meson 專屬樣板星數為個位數甚至 0，社群規模遠小於 CMake 的樣板（例如 `cpp-best-practices/cmake_template` 約 1.8k 星、`filipdutescu/modern-cpp-template` 約 1.9k 星）[^cmake-template][^modern-cpp]。這意味著採用第三方 Meson 樣板時，需自行評估其維護風險。
- **通用引擎反而更成熟**：cookiecutter（25k+ 星）、copier、cruft 本身維護良好，問題通常出在「C++ Meson 專用樣板」這一層，而非引擎層[^cookiecutter][^copier][^cruft]。實際搜尋顯示，C++ + Meson 的專用樣板在 GitHub 上幾乎只有 cookiecutter 一份，Copier 領域更是完全空白[^bjorn-search]。
- **版本時點**：本報告撰寫時（2026-12-12），Meson 最新穩定版為 **1.12.1（2026-09-22）**，1.13.0 仍為 release candidate[^meson-releases]。
- **來源性質**：本報告事實主要來自官方文件、官方 GitHub 儲存庫與 GitHub API，可信度高；星數與更新時間為擷取當下之數值，會隨時間變動。

---

## 建議

1. **先跑 `meson init -l cpp`**：一條指令得到可立即建置的專案，是 2026 年 C++ Meson 的預設起手式。
2. **需要函式庫 + 封裝**：加上 `--type library`，樣板已含 pkgconfig、`declare_dependency` 與測試檔[^pr14086]。
3. **需要完整骨架（CI、測試、linter）**：用 **copier**（可日後更新）或 **cookiecutter**（生態最大）套用社群 C++ Meson 樣板；挑選時留意星數與最近更新時間。
4. **想避開 Python 生態**：考慮 **muon init**。

---

## 參考文獻

[^meson-init]: Meson. (n.d.). *Commands — meson init*. Retrieved 2026-12-12, from https://mesonbuild.com/Commands.html

[^meson-repo]: Meson Build System. (2026). *mesonbuild/meson* [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/mesonbuild/meson

[^pr14086]: dcbaker. (2025, January 26). *Cleanup and modernize the templates and commands used by meson init* (Pull request #14086). GitHub. Retrieved 2026-12-12, from https://github.com/mesonbuild/meson/pull/14086

[^meson-1-8-0]: Meson Build System. (2025, April 28). *1.8.0 release*. GitHub. Retrieved 2026-12-12, from https://github.com/mesonbuild/meson/releases/tag/1.8.0

[^meson-releases]: Meson Build System. (2026). *Releases*. GitHub. Retrieved 2026-12-12, from https://github.com/mesonbuild/meson/releases

[^cookiecutter]: cookiecutter. (2026). *cookiecutter/cookiecutter* [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/cookiecutter/cookiecutter

[^copier]: Copier. (2026). *copier-org/copier* [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/copier-org/copier

[^cruft]: cruft. (2024). *cruft/cruft* [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/cruft/cruft

[^muon]: muon. (2026). *muon-build/muon* [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/muon-build/muon

[^10neon]: 10-neon. (2026, January 1). *cookiecutter_meson_cpp* [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/10-neon/cookiecutter_meson_cpp

[^guidantas]: guidantas21. (2026). *cpp-meson-template* [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/guidantas21/cpp-meson-template

[^cshmookler]: cshmookler. (2025). *cpp_template* [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/cshmookler/cpp_template

[^nixoncpp]: tomasmark79. (2026). *nixoncpp* [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/tomasmark79/nixoncpp

[^cmake-template]: cpp-best-practices. (2026). *cmake_template* [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/cpp-best-practices/cmake_template

[^modern-cpp]: filipdutescu. (2025). *modern-cpp-template* [Computer software]. GitHub. Retrieved 2026-12-12, from https://github.com/filipdutescu/modern-cpp-template

[^bjorn-search]: GitHub. (2026). *Repository search results for cookiecutter/copier Meson C++ templates*. GitHub. Retrieved 2026-12-12, from https://github.com/search?q=copier+meson+cpp&type=repositories
