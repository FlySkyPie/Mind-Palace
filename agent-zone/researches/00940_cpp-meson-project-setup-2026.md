# 2026 年 C++ Meson 專案的最佳設置方式

本報告探討在 2026 年使用 Meson 建置系統（build system）建立 C++ 專案的現代最佳實務。內容涵蓋 Meson 版本現況、專案結構、編譯標準、相依性管理、安裝與匯出、測試整合、靜態分析、IDE 整合，以及與 CMake Presets 的比較。所有事實均以網路搜尋與擷取工具的結果為依據，並以註腳標示來源。

## 摘要

截至 2026 年底，Meson 的最新穩定版本為 1.12.1（2026-09-22 發布），而 1.13.0 正在開發中[^relnotes][^ghrel]。2026 年設置 C++ Meson 專案的核心建議為：於 `project()` 中明確聲明 `meson_version` 與 `cpp_std`、以 out-of-source 方式建置、使用 wrap 檔案與 `dependency()` 的 fallback 機制管理相依性、利用 Meson 內建的 sanitizer／LTO／PCH／unity 選項，以及透過 `compile_commands.json` 整合 clangd 與 clang-tidy。

## 1. Meson 版本現況（2024–2026）

Meson 採用類似語意化版本（semver）的編號方式，分為 major、minor、patch（俗稱 nano）三層。穩定分支會持續收到僅含錯誤修正的 patch 版本[^relnotes]。

| 版本 | 發布日期 | 類型 |
|------|----------|------|
| 1.13.0 | 開發中（rc2: 2026-11-30） | 次一主要版本 |
| **1.12.1** | **2026-09-22** | **目前最新穩定版** |
| 1.12.0 | 2026-08-10 | 主要版本 |
| 1.11.2 | 2026-07-11 | 修補 |
| 1.11.1 | 2026-04-21 | 修補 |
| 1.11.0 | 2026-04-13 | 主要版本 |
| 1.10.2 | 2026-03-15 | 修補 |
| 1.10.1 | 2026-01-18 | 修補 |
| 1.10.0 | 2025-12-08 | 主要版本 |
| 1.9.0 | 2025-08-24 | 主要版本 |
| 1.8.0 | 2025-04-28 | 主要版本 |
| 1.7.0 | 2025-01-26 | 主要版本 |
| 1.6.0 | 2024-10-20 | 主要版本 |

[^relnotes]: Meson. (n.d.). Release notes. Retrieved 2026-12-12, from https://mesonbuild.com/Release-notes.html
[^ghrel]: Meson Build. (n.d.). Releases. GitHub. Retrieved 2026-12-12, from https://github.com/mesonbuild/meson/releases

### 1.1 近期版本重點

**Meson 1.8.0（2025-04-28）** 將 `b_sanitize` 由 combo 選項改為自由形式的陣列，新型 sanitizer 不再寫死，而是透過編譯器檢查驗證，允許先前不支援的組合[^rn180]。同時新增 C 標準 `c2y`／`gnu2y`（Clang 19+、GCC 15+）、`i18n.xgettext()`、`meson test --slice i/n` 等[^rn180]。

**Meson 1.9.0（2025-08-24）** 修正了 `clang-tidy` 自動產生目標的來源檔選擇邏輯，先前的版本會對「每一個」C 類來源檔執行 clang-tidy，新版本僅對實際參與建置目標的來源檔執行[^rn190]。

**Meson 1.10.0（2025-12-08）** 引入實驗性的 `cpp_importstd` 選項，支援 C++ 的 `import std` 模組化標準函式庫[^rn1100]。

**Meson 1.11.0（2026-04-13）** 以 `expected_fail`／`expected_exitcode` 取代已棄用的 `should_fail`，並支援 MSVC 的 LTO／PGO 以及 `link_early_args`[^rn1110]。

**Meson 1.12.0（2026-08-10）** 新增 `meson test --exclude`、`default()` 函式、`werror=true` 現在也會套用於連結器（linker）、`subproject()` 的 `native` 關鍵字參數，並停止支援 Python 3.7／3.8／3.9[^rn1120]。

**Meson 1.13.0（開發中）** 新增 `b_freestanding` 基礎選項、BuildCache 支援、C23／C++26 `#embed` 的 `embed_directories` 參數、`meson format` 抑制指令，以及 QNX、SDCC 支援[^rn1130]。

[^rn180]: Meson. (2025-04-28). Release notes for 1.8.0. Retrieved 2026-12-12, from https://mesonbuild.com/Release-notes-for-1-8-0.html
[^rn190]: Meson. (2025-08-24). Release notes for 1.9.0. Retrieved 2026-12-12, from https://mesonbuild.com/Release-notes-for-1-9-0.html
[^rn1100]: Meson. (2025-12-08). Release notes for 1.10.0. Retrieved 2026-12-12, from https://mesonbuild.com/Release-notes-for-1-10-0.html
[^rn1110]: Meson. (2026-04-13). Release notes for 1.11.0. Retrieved 2026-12-12, from https://mesonbuild.com/Release-notes-for-1-11-0.html
[^rn1120]: Meson. (2026-08-10). Release notes for 1.12.0. Retrieved 2026-12-12, from https://mesonbuild.com/Release-notes-for-1-12-0.html
[^rn1130]: Meson. (n.d.). Release notes for 1.13.0. Retrieved 2026-12-12, from https://mesonbuild.com/Release-notes-for-1-13-0.html

## 2. 建議的專案結構

Meson 僅支援 out-of-source 建置，原始碼樹（source tree）永遠不會被寫入，建置產物一律置於獨立的建置目錄中[^running]。典型結構如下[^sample][^style]：

```mermaid
graph TD
    A[myproject/] --> B[meson.build 頂層定義]
    A --> C[meson.options 專案選項]
    A --> D[src/ 原始碼與子目錄 meson.build]
    A --> E[include/ 公開標頭]
    A --> F[tests/ 測試與 meson.build]
    A --> G[subprojects/ wrap 相依]
    A --> H[.clang-format 與 .clang-format-include]
    D --> D1[pch/ 預編譯標頭]
```

[^running]: Meson. (n.d.). Running Meson. Retrieved 2026-12-12, from https://mesonbuild.com/Running-Meson.html
[^sample]: Meson. (n.d.). A sample Meson project. Retrieved 2026-12-12, from https://mesonbuild.com/Meson-sample.html
[^style]: Meson. (n.d.). Style guide. Retrieved 2026-12-12, from https://mesonbuild.com/Style-guide.html

### 2.1 頂層 `meson.build` 範例

```meson
project('myproject', ['cpp', 'c'],
  version        : '1.0.0',
  license        : 'MIT',
  meson_version  : '>=1.12.0',
  default_options: [
    'cpp_std=c++23',            # 或 c++26（Meson 1.13+）
    'warning_level=3',
    'werror=true',
    'buildtype=debugoptimized',
  ])

inc_dir = include_directories('include')

sources = files(
  'src/main.cpp',
  'src/utils.cpp',
  'src/engine.cpp',
)

myapp_exe = executable('myapp',
  sources,
  include_directories : inc_dir,
  install             : true,
  install_dir         : get_option('bindir'),
)

summary({
  'Install prefix': get_option('prefix'),
  'C++ compiler'  : meson.get_compiler('cpp').get_id(),
  'Build type'    : get_option('buildtype'),
}, bool_yn: true)

subdir('tests')
```

### 2.2 風格建議

依 Meson 官方風格指南，建議使用兩個空白縮排、變數採用 snake_case、處處使用尾隨逗號；相依性優先使用 `dependency()` 而非手動 `subproject()`；使用 `add_project_arguments()` 而非 `add_global_arguments()`（後者會限制子專案使用）；跨編譯參數應放在 cross 檔案而非 build 檔案內[^style]。

## 3. C++ 標準與編譯器支援

Meson 的 `cpp_std` 選項可接受 `none, c++98, c++03, c++11, c++14, c++17, c++20, c++23, c++26, c++latest` 以及對應的 GNU 變體[^builtin]。自 Meson 1.3.0 起，`cpp_std` 支援優先順序清單，例如 `'cpp_std=c++23,c++20'`，會在有 C++23 時使用，否則退回 C++20[^builtin]。

- **C++23（`cpp_std=c++23`）**：Clang 18+ 提供完整的 `-std=c++23` 模式；GCC 自 14（2024-05 發布）起支援；MSVC 提供 `/std:cpp23`[^clangstd]。
- **C++26（`cpp_std=c++26`）**：Clang 支援 `-std=c++2c`，包含 placeholder `_` 變數、pack indexing、`= delete("reason")`、`constexpr` placement new、`#embed` 等功能；GCC 14–15 已實作多項功能；MSVC 透過 `cpp_std=c++latest` 追蹤[^clangstd]。

[^builtin]: Meson. (n.d.). Built-in options. Retrieved 2026-12-12, from https://mesonbuild.com/Builtin-options.html
[^clangstd]: LLVM Project. (n.d.). C++ status. Clang. Retrieved 2026-12-12, from https://clang.llvm.org/cxx_status.html

## 4. C++ 模組與 `import std`

Meson 自 1.10.0 起以 `cpp_importstd` 選項支援 C++ 的 `import std`（模組化標準函式庫），預設為 `false`，可全域或逐目標（透過 `override_options`）啟用[^rn1100]。

```meson
project('myapp', 'cpp', default_options: 'cpp_importstd=true')
# 或逐目標：
executable('myexe', 'main.cpp', override_options: 'cpp_importstd=true')
```

已知限制包括：所有目標共用同一個模組檔案，無法混用不同的 C++ 標準版本；僅適用於 Ninja 後端；且可能遇到工具鏈問題[^rn1100]。Meson 1.13.0 進一步為 MSVC 的 `import std` 加入逐目標參數處理，並停止透過編譯器快取建置該模組[^rn1130]。

## 5. 相依性管理

Meson 提供分層的相依性查找機制，預設依序為 pkg-config、CMake、OSX frameworks 與自訂查找邏輯[^deps]。

### 5.1 pkg-config（預設）

```meson
zlib_dep = dependency('zlib', version: '>=1.2.8')
```

### 5.2 CMake 後備

```meson
cmake_dep = dependency('ZLIB', method: 'cmake', modules: ['ZLIB::ZLIB'])
```

### 5.3 Wrap 檔案與 fallback（子專案）

`dependency()` 的 `fallback` 機制可在系統找不到時改由子專案建置[^wrap]：

```meson
foo_dep = dependency('foo', version: '>=2.0',
  fallback       : ['foo', 'foo_dep'],
  default_options: ['default_library=static'])
```

對應的 `subprojects/foo.wrap`：

```ini
[wrap-git]
url = https://github.com/example/foo.git
revision = v2.0.0
depth = 1

[provide]
dependency_names = foo-2.0
```

`[provide]` 區段（自 0.55.0 起）可讓 `dependency('glib-2.0')` 之類的查找自動路由至子專案，無須顯式 `fallback:` 參數[^wrap]。Wrap 檔案支援 `wrap-file`、`wrap-git`、`wrap-hg`、`wrap-svn` 等類型，自 1.3.0 起亦支援 `method = cmake` 與實驗性的 `method = cargo`[^wrap]。WrapDB v1 已停用多年，Meson 1.9.0 會對 v1 URL 印出棄用警告[^wrap]。

### 5.4 內建相依性查找

```meson
thread_dep = dependency('threads')                                  # -lpthread
boost_dep  = dependency('boost', modules: ['thread', 'utility'])
qt6_dep    = dependency('qt6', modules: ['Core', 'Gui', 'Widgets'])
```

[^deps]: Meson. (n.d.). Dependencies. Retrieved 2026-12-12, from https://mesonbuild.com/Dependencies.html
[^wrap]: Meson. (n.d.). Wrap dependency system manual. Retrieved 2026-12-12, from https://mesonbuild.com/Wrap-dependency-system-manual.html

## 6. 安裝與匯出

將建置目標標記為可安裝，並產生 pkg-config 檔案[^install]：

```meson
executable('prog', sources, install: true)
shared_library('mylib', sources, install: true)
install_headers('include/foo.h', subdir: 'myapp')
install_data('data/icon.svg', install_dir: get_option('datadir') / 'myapp')
install_man('doc/myapp.1')

pkg = import('pkgconfig')
pkg.generate(mylib_lib,
  name        : 'mylib',
  description : 'My C++ Library',
  version     : '1.0.0',
  requires    : ['zlib >= 1.2.8'],
  install_dir : get_option('libdir') / 'pkgconfig',
)
```

自 0.63.0 起，`pkgconfig.relocatable` 選項可讓安裝路徑改為相對路徑，便於可重定位安裝[^install]。安裝指令支援 `DESTDIR` 分階段安裝與 `--tags` 僅安裝特定類型檔案[^install]。

[^install]: Meson. (n.d.). Installing. Retrieved 2026-12-12, from https://mesonbuild.com/Installing.html

## 7. 單元測試整合

Meson 的 `test()` 函式用於註冊測試[^tests]：

```meson
test('utils', test_utils_exe, suite: 'unit', timeout: 30)
test('engine', test_engine_exe, suite: 'unit', is_parallel: false)
test('integration', test_integration_exe,
  env     : ['DATADIR=' + meson.source_root() / 'tests/data'],
  suite   : 'integration',
  protocol: 'tap',
)

# 預期失敗（自 1.11.0 起）
test('known-bug', exe, expected_fail: true)
test('exit-code-test', exe, expected_exitcode: 1)
```

執行測試的常用指令[^tests]：

```bash
meson test -C builddir                        # 全部測試
meson test -C builddir --suite unit           # 依 suite 執行
meson test -C builddir --repeat=10            # 偵測不穩定測試
meson test -C builddir --exclude buggy        # 跳過測試（自 1.12.0 起）
meson test -C builddir --slice 1/4            # CI 分批（自 1.8.0 起）
```

Meson 會自動設定 `MALLOC_PERTURB_` 與 `ASAN_OPTIONS`；測試結果記錄於 `meson-logs/testlog.json` 與 `testlog.junit.xml`[^tests]。自 1.11.0 起，`expected_fail`／`expected_exitcode` 取代了已棄用的 `should_fail`[^rn1110]。`benchmark()` 函式用法相同，但以較高優先權執行[^tests]。

[^tests]: Meson. (n.d.). Unit tests. Retrieved 2026-12-12, from https://mesonbuild.com/Unit-tests.html

## 8. 靜態分析（clang-tidy）與程式碼格式（clang-format）

Meson 對 **clang-format** 提供內建支援：自 0.50.0 起，若專案根目錄存在 `.clang-format`，Meson 會自動產生 `ninja clang-format` 與 `ninja clang-format-check` 目標；自 0.58.0 起新增 CI 檢查目標，且未提供 `.clang-format-include` 時會使用 git 追蹤的檔案[^format]。

對 **clang-tidy**，Meson 沒有專屬的內建目標，標準做法是搭配 `compile_commands.json` 執行[^format]：

```meson
run_target('clang-tidy',
  command: ['run-clang-tidy', '-p', meson.project_build_root()])
```

之後執行 `meson compile -C builddir clang-tidy`。Meson 1.9.0 已修正 clang-tidy 自動產生目標的來源檔選擇，只會對實際參與建置目標的來源檔執行[^rn190]。

[^format]: Meson. (n.d.). Code formatting. Retrieved 2026-12-12, from https://mesonbuild.com/Code-formatting.html

## 9. IDE 整合與 `compile_commands.json`

使用 Ninja 後端時，Meson 會自動在建置目錄產生 `compile_commands.json`，可供 clangd、IDE 與 linter 使用[^ide]。建置目錄中的 `meson-info/` 目錄包含結構化的 JSON 內省資訊，例如 `intro-targets.json`、`intro-tests.json`、`intro-dependencies.json`[^ide]。

命令列內省：

```bash
meson introspect --targets builddir
meson introspect --buildoptions builddir
meson introspect --projectinfo builddir
meson introspect --scan-dependencies meson.build
```

主要 IDE 支援情形[^ide]：

| IDE／編輯器 | 支援方式 |
|-------------|----------|
| VS Code | vscode-meson 擴充套件 |
| CLion | 原生支援 |
| Qt Creator | 內建支援 |
| KDevelop | 內建支援 |
| Eclipse CDT | 內建支援 |
| Visual Studio | `meson setup --backend=vs2022`／`--genvslite vs2022` |

[^ide]: Meson. (n.d.). IDE integration. Retrieved 2026-12-12, from https://mesonbuild.com/IDE-integration.html

## 10. 現代 C++ 功能的 Meson 內建選項

Meson 將多項現代 C++ 工作流程功能內建為基礎選項，可透過 `-D` 旗標啟用[^builtin]。

### 10.1 預編譯標頭（PCH）

透過 `b_pch`（預設 `true`）與逐目標的 `cpp_pch` 關鍵字參數啟用；PCH 檔案必須置於獨立子目錄，來源檔不得顯式 include 該標頭[^pch]。

```meson
executable('myexe', sources: sourcelist, cpp_pch: 'pch/myexe_pch.h')
# MSVC：
executable('myexe', sources: sourcelist,
           cpp_pch: ['pch/myexe_pch.h', 'pch/myexe_pch.cpp'])
```

### 10.2 Sanitizers

自 1.8.0 起，`b_sanitize` 為自由形式陣列，支援任意組合[^rn180]：

```bash
meson setup builddir -Db_sanitize=address,undefined -Db_lundef=false
```

Clang 使用者可能需設定 `-Db_lundef=false`，因為 Meson 預設會傳遞 `-Wl,--no-undefined`，與 Clang 共享函式庫的 address sanitizer 不相容[^howtox]。

### 10.3 LTO（連結時最佳化）

```bash
meson setup builddir -Db_lto=true -Db_lto_mode=thin
```

相關選項包含 `b_lto_mode`（`default`／`thin`）、`b_lto_threads`、`b_thinlto_cache`。自 1.11.0 起，MSVC 亦支援 `-Db_lto`（使用 `/LTCG`）與 `-Db_pgo`[^builtin]。

### 10.4 PIC

`b_staticpic`（預設 `true`）會將靜態函式庫以 `-fPIC` 建置；`b_pie`（預設 `false`，自 0.49.0 起）用於建置位置無關的可執行檔。共享函式庫一律啟用 PIC，`b_staticpic` 僅影響靜態函式庫[^builtin]。

### 10.5 Unity Builds

```bash
meson setup builddir -Dunity=on -Dunity_size=4
```

Unity 建置將多個來源檔串接為單一編譯單元，完整建置可獲超過 50% 的編譯加速，但增量建置則與完整重建同速[^unity]。`unity=subprojects` 只對子專案使用 unity[^unity]。

[^pch]: Meson. (n.d.). Precompiled headers. Retrieved 2026-12-12, from https://mesonbuild.com/Precompiled-headers.html
[^howtox]: Meson. (n.d.). How do I do X in Meson? Retrieved 2026-12-12, from https://mesonbuild.com/howtox.html
[^unity]: Meson. (n.d.). Unity builds. Retrieved 2026-12-12, from https://mesonbuild.com/Unity-builds.html

## 11. 與套件管理員的整合（vcpkg 與 Conan）

### 11.1 vcpkg

截至 2026 年底，vcpkg 沒有專屬的 Meson 建置輔助工具，建議透過 pkg-config 整合路徑使用[^vcpkg]：

```bash
export PKG_CONFIG_PATH=$VCPKG_ROOT/installed/$VCPKG_TARGET_TRIPLET/lib/pkgconfig
meson setup builddir
```

### 11.2 Conan 2.x

Conan 2.x 透過 `conan.tools.meson.MesonToolchain` 提供第一級 Meson 支援，會產生 `conan_meson_native.ini`／`conan_meson_cross.ini` 機器檔案（machine files），並自動偵測 `buildtype`、`default_library`、C++ 標準、`b_vscrt`、`b_staticpic` 等[^conan]。相依性解析使用 `PkgConfigDeps`[^conan]。

```python
from conan import ConanFile
from conan.tools.meson import MesonToolchain

class App(ConanFile):
    settings = "os", "arch", "compiler", "build_type"
    requires = "hello/0.1"

    def generate(self):
        tc = MesonToolchain(self)
        tc.generate()
```

```bash
conan install . --output-folder=builddir/conan
meson setup builddir --native-file builddir/conan/conan_meson_native.ini
```

[^vcpkg]: Microsoft. (n.d.). vcpkg: Build system integration. Retrieved 2026-12-12, from https://learn.microsoft.com/en-us/vcpkg/users/buildsystems
[^conan]: Conan. (n.d.). Meson integration. Retrieved 2026-12-12, from https://docs.conan.io/2/integrations/meson.html

## 12. 與 CMake Presets 的比較

CMake Presets 將所有組態集中於 JSON 檔案，而 Meson 將組態保留在 `meson.build`（宣告式 DSL）中，並以獨立的建置目錄處理不同組態[^running][^ide]。兩者概念對照如下：

| 概念 | CMake Presets | Meson 對應做法 |
|------|---------------|----------------|
| 建置組態 | `CMakePresets.json` | 依慣例使用多個獨立建置目錄 |
| 多組態建置 | `configurePresets` + `buildPresets` | `meson setup --genvslite vs2022` |
| 工具鏈選擇 | `toolchainFile` | Native／Cross 檔案（`.ini` 格式） |
| 選項繼承 | `inherits` | `default_options` 串接（父→子→機器檔→CLI） |
| 條件選項 | `condition` | `meson.build` 中的原生 `if`／`else` |
| 安裝／測試 | `installPresets`／`testPresets` | 直接使用 `meson install --tags`、`meson test --suite` |

Meson 的 DSL 非圖靈完備（non-Turing-complete）且刻意設計為簡潔，而 CMake 是完整的腳本語言，Presets 則是在其上用來馴服複雜度的層[^ide]。Meson 另提供 `meson format` 對 `meson.build` 進行制式化格式（自 1.5.0 起，1.10.0 起支援 `--check-diff` 供 CI 使用，1.13.0 起支援 `# meson-format off`／`on` 抑制指令）[^format][^rn1130]。

## 13. 建議的啟動流程

綜合以上，2026 年建立 C++ Meson 專案的建議流程如下：

```bash
# 1. 建立專案結構
mkdir myapp && cd myapp
mkdir -p src include tests subprojects

# 2. 撰寫 meson.build（見第 2 節）

# 3. 開發用建置（含 sanitizer 與嚴格警告）
meson setup builddir/debug \
  --buildtype=debugoptimized \
  -Dcpp_std=c++23 \
  -Db_sanitize=address,undefined \
  -Db_lundef=false \
  -Dwarning_level=3 \
  -Dwerror=true

# 4. 發布用建置（含 LTO 與 strip）
meson setup builddir/release \
  --buildtype=release \
  -Dcpp_std=c++23 \
  -Db_lto=true -Db_lto_mode=thin \
  -Dstrip=true

# 5. 建置、測試與安裝
meson compile -C builddir/debug
meson test -C builddir/debug --suite unit --print-errorlogs
DESTDIR=/tmp/staging meson install -C builddir/release
```

## 14. 來源品質的批判性反思

本報告綜合三組獨立的網路擷取結果，來源以 Meson 官方文件（mesonbuild.com）為主，屬第一手且權威性高，並以官方 GitHub Releases 與 PyPI 頁面交叉驗證版本與日期[^relnotes][^ghrel]。

須留意的事項：

- **版本時效性**：本報告的版本資訊以 2026-12-12 擷取時的狀態為準；1.13.0 尚在開發中，其功能可能變動[^rn1130]。
- **實驗性功能**：`cpp_importstd`（C++ `import std`）與 Cargo 子專案在官方文件中標示為實驗性，可能遇到工具鏈問題，不建議用於正式生產環境[^rn1100]。
- **第三方整合文件**：Conan 與 vcpkg 的整合說明來自各自官方文件，其對 Meson 支援的成熟度可能與 Meson 本身版本演進不同步，實際使用時應以各工具的最新版本為準[^conan][^vcpkg]。
- **編譯器標準支援**：C++23／C++26 的具體功能支援情形來自 Clang 官方狀態頁，GCC 與 MSVC 的細節可能略有差異，實務上應以各編譯器官方文件確認[^clangstd]。

## 參考文獻

Conan. (n.d.). Meson integration. Retrieved 2026-12-12, from https://docs.conan.io/2/integrations/meson.html

LLVM Project. (n.d.). C++ status. Clang. Retrieved 2026-12-12, from https://clang.llvm.org/cxx_status.html

Meson. (2025-04-28). Release notes for 1.8.0. Retrieved 2026-12-12, from https://mesonbuild.com/Release-notes-for-1-8-0.html

Meson. (2025-08-24). Release notes for 1.9.0. Retrieved 2026-12-12, from https://mesonbuild.com/Release-notes-for-1-9-0.html

Meson. (2025-12-08). Release notes for 1.10.0. Retrieved 2026-12-12, from https://mesonbuild.com/Release-notes-for-1-10-0.html

Meson. (2026-04-13). Release notes for 1.11.0. Retrieved 2026-12-12, from https://mesonbuild.com/Release-notes-for-1-11-0.html

Meson. (2026-08-10). Release notes for 1.12.0. Retrieved 2026-12-12, from https://mesonbuild.com/Release-notes-for-1-12-0.html

Meson. (n.d.). A sample Meson project. Retrieved 2026-12-12, from https://mesonbuild.com/Meson-sample.html

Meson. (n.d.). Built-in options. Retrieved 2026-12-12, from https://mesonbuild.com/Builtin-options.html

Meson. (n.d.). Code formatting. Retrieved 2026-12-12, from https://mesonbuild.com/Code-formatting.html

Meson. (n.d.). Dependencies. Retrieved 2026-12-12, from https://mesonbuild.com/Dependencies.html

Meson. (n.d.). How do I do X in Meson? Retrieved 2026-12-12, from https://mesonbuild.com/howtox.html

Meson. (n.d.). IDE integration. Retrieved 2026-12-12, from https://mesonbuild.com/IDE-integration.html

Meson. (n.d.). Installing. Retrieved 2026-12-12, from https://mesonbuild.com/Installing.html

Meson. (n.d.). Precompiled headers. Retrieved 2026-12-12, from https://mesonbuild.com/Precompiled-headers.html

Meson. (n.d.). Release notes. Retrieved 2026-12-12, from https://mesonbuild.com/Release-notes.html

Meson. (n.d.). Release notes for 1.13.0. Retrieved 2026-12-12, from https://mesonbuild.com/Release-notes-for-1-13-0.html

Meson. (n.d.). Running Meson. Retrieved 2026-12-12, from https://mesonbuild.com/Running-Meson.html

Meson. (n.d.). Style guide. Retrieved 2026-12-12, from https://mesonbuild.com/Style-guide.html

Meson. (n.d.). Unit tests. Retrieved 2026-12-12, from https://mesonbuild.com/Unit-tests.html

Meson. (n.d.). Unity builds. Retrieved 2026-12-12, from https://mesonbuild.com/Unity-builds.html

Meson. (n.d.). Wrap dependency system manual. Retrieved 2026-12-12, from https://mesonbuild.com/Wrap-dependency-system-manual.html

Meson Build. (n.d.). Releases. GitHub. Retrieved 2026-12-12, from https://github.com/mesonbuild/meson/releases

Microsoft. (n.d.). vcpkg: Build system integration. Retrieved 2026-12-12, from https://learn.microsoft.com/en-us/vcpkg/users/buildsystems
