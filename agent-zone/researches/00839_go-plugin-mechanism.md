# Go 語言的 Plugin 機制

本報告介紹 Go 語言中「外掛（plugin）」機制的各種實作方式。內容涵蓋官方標準函式庫 `plugin` 套件的設計、能力與限制，並比較社群在實務上採用的替代方案（程序外 RPC、直譯器、WebAssembly、編譯期外掛），最後整理選型建議。所有事實均標註引用來源。

## 1. 什麼是 Plugin 機制

外掛機制指的是一種軟體架構：主程式（host）在執行期或編譯期，載入由第三方獨立開發的擴充模組，並呼叫其提供的功能，而不需要修改主程式原始碼。理想的外掛系統能讓主程式「可被擴充」，同時隔離外掛的錯誤與安全風險。

Go 語言在設計哲學上偏向靜態連結（static linking）與單一執行檔，因此「外掛」並非其原生強項。Go 提供了一種官方機制（`plugin` 套件），但官方文件本身即列出多項重大缺點，社群因而發展出多種替代路線。

## 2. 官方標準函式庫：`plugin` 套件

### 2.1 歷史與平台支援

Go 於 **Go 1.8** 版本首次提供外掛支援，當時的 release notes 寫道：

> Go now provides early support for plugins with a "`plugin`" build mode for generating plugins written in Go, and a new `plugin` package for loading such plugins at run time. Plugin support is currently only available on Linux. Please report any issues.[^go18]

也就是說，官方以「早期支援（early support）」的定位推出此功能，且最初僅支援 Linux。時至今日，支援的平台擴充為 **Linux、FreeBSD 與 macOS**，官方文件明確指出這使得外掛「不適合用於預期要跨平台移植的應用程式」：

> Plugins are currently supported only on Linux, FreeBSD, and macOS, making them unsuitable for applications intended to be portable.[^pluginpkg]

值得注意的是，**Windows 至今不支援** `plugin` 套件，這是它在跨平台工具（如伺服器軟體）中難以普及的關鍵原因之一。

### 2.2 核心 API

`plugin` 套件的公開介面極小，只有兩個函式與兩個型別[^pluginpkg]：

| 名稱 | 簽章 | 說明 |
| --- | --- | --- |
| `Open` | `func Open(path string) (*Plugin, error)` | 開啟一個 Go plugin。若同一路徑已被開啟，會回傳既有的 `*Plugin`。可安全地被多個 goroutine 並行呼叫。 |
| `Lookup` | `func (p *Plugin) Lookup(symName string) (Symbol, error)` | 在 plugin `p` 中尋找名為 `symName` 的符號。符號可以是任何**已匯出（exported）**的變數或函式。找不到時回報錯誤。可安全並行使用。 |
| `Plugin` | `type Plugin struct { ... }` | 代表一個已載入的 Go plugin。 |
| `Symbol` | `type Symbol any` | 代表一個指向變數或函式的指標。 |

使用方式相當直接：外掛本身是一個以 `-buildmode=plugin` 建置的 Go `main` package，其中以匯出的變數或函式作為進入點；主程式開啟 `.so` 檔後，透過 `Lookup` 取得 `Symbol`，再以型別斷言（type assertion）轉成可呼叫的函式。

```go
// 外掛端（plugin 端）
package main

var V int = 7

func F() { /* ... */ }
```

```go
// 主程式端（host 端）
p, err := plugin.Open("plugin_path.so")
if err != nil {
    log.Fatal(err)
}
v, err := p.Lookup("V")   // *int
f, err := p.Lookup("F")   // func()
*v.(*int) = 8
f.(func())()
```

### 2.3 建置方式

外掛以特殊的 build mode 建置[^pluginpkg]：

```sh
go build -buildmode=plugin
```

`-buildmode=plugin` 會產生一個共享物件檔（在 Linux 上為 `.so`），其中包含了 `main` package 及其所有相依套件。

### 2.4 初始化語意

官方文件對初始化行為的說明如下[^pluginpkg]：

> When a plugin is first opened, the init functions of all packages not already part of the program are called. The main function is not run. A plugin is only initialized once, and cannot be closed.

意即：外掛首次被開啟時，所有尚未被載入的套件之 `init()` 會被執行；外掛的 `main()` 不會執行；外掛只會被初始化一次，且**無法關閉（cannot be closed）**。

## 3. 官方機制的限制

官方文件以「Warnings」一節列出多項重大缺點，並建議設計時審慎考慮[^pluginpkg]：

1. **平台受限**：僅 Linux、FreeBSD、macOS，不適合可攜性需求。
2. **競態偵測器支援不佳**：`Plugins are poorly supported by the Go race detector. Even simple race conditions may not be automatically detected.`
3. **部署複雜**：應用程式可能需要謹慎配置，確保各部分檔案位於正確位置（含容器映像檔）。
4. **初始化難以推理**：某些套件可能要到程式啟動後很久才被初始化，使程式初始化流程更難理解。
5. **安全風險**：`Bugs in applications that load plugins could be exploited by an attacker to load dangerous or untrusted libraries.`
6. **工具鏈版本必須完全一致**：`Runtime crashes are likely to occur unless all parts of the program (the application and all its plugins) are compiled using exactly the same version of the toolchain, the same build tags, and the same values of certain flags and environment variables.`
7. **共享相依套件原始碼必須完全一致**：`Similar crashing problems are likely to arise unless all common dependencies of the application and its plugins are built from exactly the same source code.`
8. **實務上必須由同一人／同一元件一起建置**：`Together, these restrictions mean that, in practice, the application and its plugins must all be built together by a single person or component of a system.`
9. **無法卸載**：外掛只初始化一次且無法關閉。

### 3.1 最常見的踩雷：版本不符崩潰

實務上最常見的失敗，是呼叫 `plugin.Open()` 時出現類似下列的 panic[^go27751][^go26759]：

```
plugin.Open("./plugin"): plugin was built with a different version of package <package_name>
```

其成因是：Go 編譯器會把每個套件的相依資訊雜湊（hash／fingerprint）嵌入外掛的 `.so` 檔，執行期載入時會與主程式二進位的雜湊比對；只要主程式與外掛對任何一個共享套件解析到不同的內容，就會觸發此錯誤。常見觸發情境包括[^go26759][^go28983][^go61150]：

- 兩台機器建置時的 `GOPATH` 不同。Go 團隊成員指出該版本檢查使用了匯出資訊的雜湊，而其中含有完整路徑，因此「兩個其他方面完全相同的外掛套件」也會因路徑不同而被判定為不同版本。
- 主程式與外掛在不同 module context 中建置，導致共享相依套件被解析到不同版本。
- 使用不同 Go 版本建置（即使只是 patch 版本差異，例如 `go1.20.6` 與 `go1.20.8`，也可能因內部套件差異而失敗）。
- 建置快取（`$HOME/.cache/go-build`）內容不一致。

社群與 Go 團隊建議的因應方式包括[^go26759][^go28983][^go61150]：

- **由同一個 main module 一起建置所有外掛**，並以 `replace` 指令指向外掛原始碼，讓主程式與外掛共用同一份相依版本。這是被認為最可靠的做法。
- **一致地使用 `-trimpath`**，把檔案路徑從編譯產物中去除，避免 `GOPATH` 差異影響雜湊。Go 團隊成員表示：「I believe the answer is to consistently use `-trimpath`.」
- **確保使用完全相同的 Go 工具鏈版本**。
- **清除建置快取**（`go clean -cache`）後重新建置。

需要特別注意的是，在 Go modules 模式下，vendor 不會改寫 import path（`import paths are preserved`），因此「各自 vendor 一份」的舊式做法無法解決 module 模式下的版本歧異[^go28983]。

### 3.2 官方自己建議的替代方案

在列出上述缺點後，官方文件甚至直接建議兩種替代路線[^pluginpkg]：

- 產生 Go 原始碼檔，以空白匯入（blank-import）所需的外掛集合，然後照常編譯成靜態執行檔。
- 採用傳統的行程間通訊（IPC）機制，例如 socket、pipe、RPC、共享記憶體映射或檔案系統操作，即使有額外效能開銷，可能仍更合適。

## 4. 替代方案一：編譯期外掛（Compile-time plugins）

這是最貼近 Go 哲學的路線：外掛不是執行期動態載入，而是在**編譯期**以 Go module 相依 + 空白匯入的方式「編進」主程式。其運作模式為：

1. 定義一個外掛註冊介面（如 `Register()`）。
2. 外掛套件在 `init()` 中自我註冊。
3. 主程式以 `_ "path/to/plugin"` 空白匯入該套件。
4. 使用工具自動產生主程式檔案，或直接手動加入 import 後 `go build`。

### 4.1 Caddy 的實例

Caddy（79.7k stars，Apache-2.0）[^caddyrepo] 是此路線最具代表性的專案。官方文件描述：

> A Caddy module is any named type that registers itself as a Caddy module when its package is imported. Crucially, a module always implements the `caddy.Module` interface, which provides its name and a constructor function.[^caddydocs]

模組以 `caddy.RegisterModule()` 於 `init()` 中註冊：

```go
package mymodule

import "github.com/caddyserver/caddy/v2"

func init() {
    caddy.RegisterModule(Gizmo{})
}

type Gizmo struct{}

func (Gizmo) CaddyModule() caddy.ModuleInfo {
    return caddy.ModuleInfo{
        ID:  "foo.gizmo",
        New: func() caddy.Module { return new(Gizmo) },
    }
}
```

Caddy 提供 `xcaddy`（1,582 stars，Apache-2.0）[^xcaddyrepo] 作為自訂建置工具，它「實際上只是建立一個新的 Go module，同時 require Caddy 與你的外掛（並用 `replace` 指向本地開發版本），再加入一行 import 以確保被編譯進去」[^caddydocs]：

```bash
xcaddy build --with github.com/caddyserver/ntlm-transport
```

### 4.2 Caddy 為何不用官方 `plugin` 套件

Caddy 作者 Matthew Holt 在一則被標記為 declined 的 issue 中，直接引用官方 `plugin` 套件的警告並總結：

> In the end, even the package docs recommend just going back to what we're doing.[^caddyissue]

他並表示 Caddy 專案（及多數 Go 專案）的理念是「簡單的編譯與部署流程，以及極度可靠、穩定的生產環境」，而 Go 的 `plugin` 套件「與這些價值相衝突」[^caddyforum]。

### 4.3 優缺點

| 面向 | 說明 |
| --- | --- |
| 優點 | 單一靜態執行檔、零執行期相依、跨平台、型別安全、效能與原生程式相同 |
| 缺點 | 使用者無法自行安裝外掛，必須重新編譯整個主程式；無法在不重啟的情況下動態增減外掛 |

## 5. 替代方案二：程序外 RPC（Out-of-process plugins）

此路線把外掛放在**獨立行程**中，透過 RPC（`net/rpc` 或 gRPC）與主程式通訊。因為外掛是獨立行程，語言不限、崩潰隔離、可用 TLS 加密。

### 5.1 hashicorp/go-plugin

`hashicorp/go-plugin`（6,134 stars，MPL-2.0）[^gopluginrepo] 是此路線的代表，README 開頭即說明：

> `go-plugin` is a Go (golang) plugin system over RPC. It is the plugin system that has been in use by HashiCorp tooling for over 4 years.[^gopluginrepo]

其運作機制為[^gopluginrepo]：

- 主程式以外掛二進位檔啟動**子行程**，雙方透過 RPC 通訊。
- 使用 `net/rpc` 時以 Yamux 進行連線多工；使用 gRPC 時則由 HTTP/2 處理多工。
- 外掛作者在 `main` 中呼叫 `plugin.Serve`，主程式端使用 `plugin.Client` 啟動子行程並取得介面實作。
- 內建「protocol version」機制，可遞增版本以拒絕過舊的外掛，並顯示人類可讀的錯誤訊息。
- 支援以預期 checksum 驗證外掛、以 TLS 加密通訊。
- 支援雙向通訊、stdout/stderr 轉送、以及 reattach（主程式升級時外掛不需重啟）。

其核心優勢在於[^gopluginrepo]：

> Plugins can't crash your host process: A panic in a plugin doesn't panic the plugin user.

以及跨語言能力：「Cross-language support. Plugins can be written (and consumed) by almost every major language.」[^gopluginrepo]

此系統被 HashiCorp 的多個旗艦工具採用，包含 Packer、Terraform、Nomad、Vault、Boundary、Waypoint，README 聲稱「has been used on millions of machines across many different projects and has proven to be battle hardened and ready for production use」[^gopluginrepo]。其中 Vault 之所以採用程序外架構，理由是「We use this plugin system in Vault where dynamic library loading is not acceptable for security reasons.」[^gopluginrepo]

| 面向 | 說明 |
| --- | --- |
| 優點 | 跨語言、崩潰隔離、安全（TLS／checksum／行程邊界）、可獨立更新、跨平台 |
| 缺點 | 有序列化與 IPC 效能開銷、需要管理子行程生命週期、除錯較複雜 |

## 6. 替代方案三：直譯器（Interpreter）

此路線在主程式中嵌入一個 Go 直譯器，於執行期直接求值 Go 原始碼，藉此達到「熱插拔」的效果，且不需要 cgo。

### 6.1 traefik/yaegi

`traefik/yaegi`（8,485 stars，Apache-2.0）[^yaegirepo] 是一套以純 Go 撰寫、只用標準函式庫實作的 Go 直譯器，其 README 自述：

> It powers executable Go scripts and plugins, in embedded interpreters or interactive shells, on top of the Go runtime.[^yaegirepo]

它提供三種使用情境[^yaegirepo]：

| 情境 | 說明 |
| --- | --- |
| 嵌入式直譯器（Embedded interpreter） | 以 `New()`、`Use(stdlib.Symbols)`、`Eval()` 在 Go 應用中嵌入 Go 腳本 |
| 動態擴充框架（Dynamic extension framework） | 執行期載入並呼叫被直譯的 Go 函式，效果「as if it was compiled」 |
| 命令列直譯器（REPL） | 互動式 shell，可執行 `.go` 檔或作為 shebang 直譯器 |

作為動態擴充框架時，典型流程為：以 `i.Eval(src)` 求值腳本，再以 `v, err := i.Eval("foo.Bar")` 取得符號（型別為 `reflect.Value`），最後透過 `.Interface()` 與型別斷言轉為可呼叫的 Go 函式[^yaegirepo]。

README 亦列出數項「not planned to be addressed soon」的限制[^yaegirepo]：

- 不支援組譯檔（`.s`）。
- 不支援呼叫 C 程式碼（無虛擬 `C` package）。
- 不支援編譯器／連結器指令，也不支援嵌入檔案。
- 「Interfaces to be used from the pre-compiled code can not be added dynamically, as it is required to pre-compile interface wrappers.」
- 以 `reflect` 表示的型別與 `%T` 的輸出，可能與編譯模式不同。
- 「Interpreting computation intensive code is likely to remain significantly slower than in compiled mode.」
- 「Go modules are not supported yet.」

就版本支援而言，`master`（v0）分支的 README 寫明支援「the latest 2 major releases of Go (Go 1.21 and Go 1.22)」，`go.mod` 的 go 指令為 `go 1.21`；此外另有實驗性的 `github.com/traefik/yaegi/v2` 模組，其架構改為委由官方工具（`go/types`、`golang.org/x/tools/go/ssa`）負責解析、型別檢查與泛型處理[^yaegireadme][^yaegiv2]。泛型方面，v0 提供 `stdlib/generic` 套件支援 `cmp`、`maps`、`slices` 等泛型標準函式庫，並以「Complete support of Go specification」為目標[^yaegireadme]。

| 面向 | 說明 |
| --- | --- |
| 優點 | 不需 cgo、可執行期熱插拔、跨平台、可直接執行使用者提供的 Go 碼 |
| 缺點 | 效能顯著低於編譯模式、不支援 Go modules 與 cgo、部分語言特性受限 |

## 7. 替代方案四：WebAssembly

此路線將外掛編譯為 WebAssembly（Wasm）模組，由主程式中的 Wasm runtime 執行。由於 Wasm 具備沙箱（sandbox）與線性記憶體隔離，特別適合執行**不受信任**的第三方程式碼；又因 Wasm 可由多種語言編譯而來，天然具備跨語言能力。

### 7.1 wazero

`wazero`（6,492 stars，Apache-2.0）[^wazerorepo] 是純 Go 實作的 WebAssembly runtime，其 README 自述：

> wazero is a WebAssembly Core Specification 1.0 and 2.0 compliant runtime written in Go. It has zero dependencies, and doesn't rely on CGO.[^wazerorepo]

「zero dependencies」與「no CGO」意味著它可以像一般 Go 套件一樣直接 `go get` 並交叉編譯，不需要 C 工具鏈。其主要定位即為外掛系統：

> Import wazero and extend your Go application with code written in any language![^wazerorepo]

運作核心概念為[^wazerorepo]：

- **Wasm 模組即外掛**：以任何可編譯為 Wasm 的語言（Rust、C/C++、TinyGo、Zig 等）撰寫，產出 `.wasm` 檔後由 Go 載入。
- **Host Functions**：Wasm 模組可回呼（call back）Go 程式碼，這是實作外掛系統與系統整合的核心機制；透過 `r.NewHostModuleBuilder("env")` 匯出 Go 函式給 Wasm import。
- **沙箱執行**：每個模組實例擁有自己的線性記憶體；檔案系統、環境變數、命令列參數與逾時皆由 `ModuleConfig` 控制。

```go
import "github.com/tetratelabs/wazero"

r := wazero.NewRuntime(ctx)
defer r.Close(ctx)
mod, _ := r.Instantiate(ctx, wasmAdd)
res, _ := mod.ExportedFunction("add").Call(ctx, 1, 2)
```

runtime 有兩種模式：直譯器（Interpreter，全平台可用）與編譯器（Compiler，AOT，僅 amd64 與 arm64），官方稱編譯器「faster than Interpreter, often by order of magnitude (10x) or more」[^wazerorepo]。已知限制之一是「it doesn't implement the Text Format, e.g. compiling `.wat` files」[^wazerospecs]。版本政策方面，wazero 遵循 Go 的「支援兩個版本」政策，`go.mod` 中的 go 指令為 `go 1.25.0`[^wazerorepo]。

### 7.2 Extism

`extism/extism`（5,847 stars，BSD-3-Clause）[^extismrepo] 是建構於 Wasm 之上的「通用外掛框架」，其 Go SDK 為 `extism/go-sdk`（187 stars，BSD-3-Clause）[^extismgosdk]，底層即採用 wazero，因此同樣不需要 cgo[^extismgosdk]。README 自述：

> Extism is a lightweight framework for building with WebAssembly (Wasm). It supports running Wasm code on servers, the edge, CLIs, IoT, browsers and everything in between. Extism is designed to be "universal" in that it supports a common interface, no matter where it runs.[^extismrepo]

其設計分為兩側[^extismrepo][^extismpdk][^extismhostfn]：

- **Host SDK**：嵌入 Extism 的主程式端（如 Go SDK）。
- **PDK（Plug-in Development Kit）**：外掛開發套件，讓外掛可用任何可編譯為 Wasm 的語言撰寫（Rust、Go、JS、Python、C、Zig、.NET、Haskell、AssemblyScript 等），由 PDK 處理記憶體管理並提供各語言慣用的 API。
- **Host Functions**：「a custom function that your host 'injects' into a plug-in and appears to the plug-in a WebAssembly 'import' or an `extern` function declaration.」藉此達成雙向溝通。

相較於純 Wasm，Extism 額外提供模組層級持久變數、受主程式控制的 HTTP（不需 WASI）、執行期限制器與計時器，以及更簡化的 host function 連結[^extismrepo]。其主要使用情境為「building extensible software & plugins」，特別是執行來自使用者、不受信任的程式碼[^extismrepo]。

| 面向 | 說明 |
| --- | --- |
| 優點 | 沙箱隔離、跨語言、可熱插拔、跨平台、可執行不受信任程式碼 |
| 缺點 | 需要額外的 Wasm 工具鏈、跨邊界呼叫與資料傳遞有開銷、部分語言生態尚未成熟 |

## 8. 各方案比較

```mermaid
graph TD
    A["Go 外掛機制"] --> B["官方 plugin 套件<br/>buildmode=plugin"]
    A --> C["編譯期外掛<br/>blank import"]
    A --> D["程序外 RPC<br/>hashicorp/go-plugin"]
    A --> E["直譯器<br/>traefik/yaegi"]
    A --> F["WebAssembly<br/>wazero / Extism"]

    B --> B1["優點：原生、效能高、介面極簡"]
    B --> B2["缺點：僅 Linux/FreeBSD/macOS<br/>工具鏈與相依必須完全一致<br/>無法卸載、安全風險"]

    C --> C1["優點：單一靜態執行檔、跨平台、型別安全"]
    C --> C2["缺點：需重新編譯、無法動態增減"]

    D --> D1["優點：跨語言、崩潰隔離、TLS 安全"]
    D --> D2["缺點：IPC 開銷、需管理子行程"]

    E --> E1["優點：純 Go、免 cgo、可熱插拔"]
    E --> E2["缺點：效能低、不支援 modules/cgo"]

    F --> F1["優點：沙箱、跨語言、可執行不受信任碼"]
    F --> F2["缺點：需 Wasm 工具鏈、跨界開銷"]
```

| 方案 | 載入時機 | 跨平台 | 跨語言 | 崩潰隔離 | 熱插拔 | 安全性 | 效能 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 官方 `plugin` | 執行期 | 否（無 Windows） | 否（僅 Go） | 否 | 部分（無法卸載） | 低 | 最高 |
| 編譯期外掛 | 編譯期 | 是 | 否（僅 Go） | 否 | 否 | 高 | 最高 |
| 程序外 RPC | 執行期 | 是 | 是 | 是 | 是 | 高（可 TLS） | 中（IPC 開銷） |
| 直譯器 | 執行期 | 是 | 否（僅 Go） | 否 | 是 | 中 | 低 |
| WebAssembly | 執行期 | 是 | 是 | 是（沙箱） | 是 | 高 | 中高 |

## 9. 選型建議

- **若外掛由你自己或同一團隊維護，且可以一起編譯**：採**編譯期外掛**（如 Caddy + xcaddy）。它避開了官方 `plugin` 的所有部署與相容性問題，同時保留完整效能與型別安全。
- **若外掛需要獨立部署、跨語言，或需要崩潰隔離與安全邊界**：採**程序外 RPC**（如 hashicorp/go-plugin），這是 HashiCorp 在生產環境驗證過的路線。
- **若需要在執行期執行使用者提供的 Go 碼，且可接受效能折損**：考慮**直譯器**（yaegi），但須留意其不支援 Go modules 與 cgo 的限制。
- **若外掛來自不受信任的第三方，或需支援多種語言撰寫**：採 **WebAssembly**（wazero 或 Extism），沙箱與跨語言能力最強。
- **若堅持使用官方 `plugin` 套件**：務必確保主程式與所有外掛由同一個 main module、同一個工具鏈、同一組 flags 一起建置，並一致使用 `-trimpath`；同時接受「無 Windows 支援、無法卸載」等結構性限制。

一個值得注意的訊號是：官方文件本身在列出缺點後，建議「產生 Go 原始碼檔並空白匯入外掛，然後靜態編譯」，或改用傳統 IPC[^pluginpkg]。這與 Caddy 等大型專案的最終選擇一致，也說明在 Go 生態中，「編譯期外掛」與「程序外/沙箱隔離」才是主流實務路線，而非執行期動態函式庫載入。

## 10. 參考文獻

[^go18]: The Go Authors. (2017). Go 1.8 Release Notes. Retrieved 2026-11-27, from https://go.dev/doc/go1.8

[^pluginpkg]: The Go Authors. (n.d.). plugin package - plugin - Go Packages. Retrieved 2026-11-27, from https://pkg.go.dev/plugin

[^go27751]: The Go Authors. (n.d.). plugin: panic: plugin was built with a different version of package (Issue #27751). GitHub. Retrieved 2026-11-27, from https://github.com/golang/go/issues/27751

[^go26759]: The Go Authors. (n.d.). plugin: loading on machine with different GOPATH fails (Issue #26759). GitHub. Retrieved 2026-11-27, from https://github.com/golang/go/issues/26759

[^go28983]: The Go Authors. (n.d.). cmd/go: import paths of plugin dependencies redefined using modules (Issue #28983). GitHub. Retrieved 2026-11-27, from https://github.com/golang/go/issues/28983

[^go61150]: The Go Authors. (n.d.). plugin: plugin was built with a different version of package internal/goarch (Issue #61150). GitHub. Retrieved 2026-11-27, from https://github.com/golang/go/issues/61150

[^caddyrepo]: Caddy Server. (n.d.). caddyserver/caddy. GitHub. Retrieved 2026-11-27, from https://github.com/caddyserver/caddy

[^caddydocs]: Caddy Server. (n.d.). Extending Caddy. Retrieved 2026-11-27, from https://caddyserver.com/docs/extending-caddy

[^caddyissue]: Caddy Server. (n.d.). Support for Go plugins (Issue #5183). GitHub. Retrieved 2026-11-27, from https://github.com/caddyserver/caddy/issues/5183

[^caddyforum]: Caddy Community. (n.d.). Support for Go plugins. Retrieved 2026-11-27, from https://caddy.community/t/support-for-go-plugins/16724

[^xcaddyrepo]: Caddy Server. (n.d.). caddyserver/xcaddy. GitHub. Retrieved 2026-11-27, from https://github.com/caddyserver/xcaddy

[^gopluginrepo]: HashiCorp. (n.d.). hashicorp/go-plugin. GitHub. Retrieved 2026-11-27, from https://github.com/hashicorp/go-plugin

[^yaegirepo]: Traefik Labs. (n.d.). traefik/yaegi. GitHub. Retrieved 2026-11-27, from https://github.com/traefik/yaegi

[^yaegireadme]: Traefik Labs. (n.d.). yaegi README (master branch). GitHub. Retrieved 2026-11-27, from https://raw.githubusercontent.com/traefik/yaegi/master/README.md

[^yaegiv2]: Traefik Labs. (n.d.). yaegi/v2 package - Go Packages. Retrieved 2026-11-27, from https://pkg.go.dev/github.com/traefik/yaegi/v2

[^wazerorepo]: Wazero. (n.d.). wazero/wazero. GitHub. Retrieved 2026-11-27, from https://github.com/wazero/wazero

[^wazerospecs]: Wazero. (n.d.). Specifications. Retrieved 2026-11-27, from https://wazero.io/specs/

[^extismrepo]: Extism. (n.d.). extism/extism. GitHub. Retrieved 2026-11-27, from https://github.com/extism/extism

[^extismgosdk]: Extism. (n.d.). extism/go-sdk. GitHub. Retrieved 2026-11-27, from https://github.com/extism/go-sdk

[^extismpdk]: Extism. (n.d.). PDK. Retrieved 2026-11-27, from https://extism.org/docs/concepts/pdk

[^extismhostfn]: Extism. (n.d.). Host Functions. Retrieved 2026-11-27, from https://extism.org/docs/concepts/host-functions
