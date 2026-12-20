# OpenSandbox 支援的沙箱後端與切換設定方式

## 摘要

OpenSandbox（GitHub 專案 `opensandbox-group/OpenSandbox`）是一套開源的沙箱執行平台，提供統一的 API 來建立與管理沙箱。它主要支援 **兩種基礎執行後端**：`docker` 與 `kubernetes`；在 Kubernetes 之上，還包含以 Firecracker microVM 為底的 **Fast Sandbox** 模式，以及透過 `[secure_runtime]` 設定的強隔離執行環境（gVisor、Kata、Firecracker）[^readme][^arch]。截至擷取日期，該專案約有 18.5k 顆星、1.9k 個 fork[^readme]。

> 注意：Fast Sandbox 並非獨立的 `runtime.type` 值，而是當 `runtime.type = "kubernetes"` 時，在建立沙箱請求中提供 `templateId`（或以 `fsb-` 開頭的沙箱 ID）即會由 `CompositeSandboxService` 自動路由到 `FastSandboxService`[^config][^fastsandbox]。

## 支援的沙箱後端一覽

### 基礎執行後端（由 `[runtime].type` 決定）

| 後端 | `runtime.type` | 類型 | 說明 |
|---|---|---|---|
| Docker | `"docker"` | 容器 | 單機開發與測試，透過 Docker Engine API 建立容器[^arch][^config] |
| Kubernetes | `"kubernetes"` | 容器（Pod） | 叢集規模的容器沙箱，使用 `BatchSandbox`（預設）或 `agent-sandbox` 工作負載提供者[^config] |
| Fast Sandbox | `"kubernetes"` + `templateId` | Firecracker microVM | 基於預熱 Fastlet pod 的模板化 microVM，宣稱可達 100ms 以下的建立延遲，透過 FastPath gRPC 進行排程[^fastsandbox][^config] |

### 強隔離執行環境（由 `[secure_runtime].type` 決定）

`[secure_runtime]` 區段可為 Docker 與 Kubernetes 容器沙箱提供 OCI 層級的隔離，其 `type` 可為空字串（預設 `runc`）、`"gvisor"`、`"kata"` 或 `"firecracker"`[^secure][^config]。

| `type` | 說明 | 可用環境 |
|---|---|---|
| `""`（預設） | 標準 `runc`，透過 cgroups 與 namespaces 共享宿主核心[^secure] | Docker、Kubernetes |
| `"gvisor"` | gVisor（`runsc`），使用者空間系統呼叫核心，系統呼叫相容性為部分支援[^secure] | Docker、Kubernetes |
| `"kata"` | Kata Containers（QEMU/Cloud Hypervisor），硬體虛擬化的輕量 VM[^secure] | Docker、Kubernetes |
| `"firecracker"` | Firecracker microVM，需設定 Kubernetes RuntimeClass[^secure][^config] | 僅 Kubernetes（Docker 會被拒絕） |

`[secure_runtime]` 的設定鍵包含 `type`、`docker_runtime`（例如 `"runsc"`、`"kata"`）與 `k8s_runtime_class`（例如 `"kata-qemu"`）。驗證規則為：`type` 為空時兩個 runtime 欄位必須省略；`firecracker` 必須提供 `k8s_runtime_class`；`gvisor`/`kata` 則至少需提供其中一項[^config]。

```mermaid
flowchart TD
    A[OpenSandbox Server] --> B{runtime.type}
    B -->|docker| C[Docker Engine<br/>容器沙箱]
    B -->|kubernetes| D{建立請求內容}
    D -->|image / snapshotId| E[Kubernetes 容器<br/>BatchSandbox 或 agent-sandbox]
    D -->|templateId / fsb- ID| F[Fast Sandbox<br/>Firecracker microVM]
    C -.-> G{secure_runtime.type}
    E -.-> G
    G -->|空字串| H[runc]
    G -->|gvisor| I[runsc]
    G -->|kata| J[Kata Containers]
    G -->|firecracker| K[K8s RuntimeClass]
```

## 設定檔位置與載入方式

- 伺服器設定檔預設路徑為 `~/.sandbox.toml`，格式為 TOML；可用環境變數 `SANDBOX_CONFIG_PATH` 或命令列參數 `--config /path/to/sandbox.toml` 覆寫[^config]。
- CLI 設定檔預設為 `~/.opensandbox/config.toml`，可透過 `osb config init` 產生[^cli]。
- 專案在 `server/opensandbox_server/examples/` 提供範例設定：`example.config.toml`（Docker）與 `example.config.k8s.toml`（Kubernetes）[^config]。
- 設定結構的原始定義在 `server/opensandbox_server/config.py` 的 Pydantic `AppConfig`[^config]。

## 如何切換後端

### 1. 切換 Docker 與 Kubernetes

在 `~/.sandbox.toml` 中設定 `[runtime].type`，例如 Docker：

```toml
[runtime]
type = "docker"
execd_image = "opensandbox/execd:latest"
```

或 Kubernetes：

```toml
[runtime]
type = "kubernetes"
execd_image = "opensandbox/execd:latest"

[kubernetes]
namespace = "opensandbox"
workload_provider = "batchsandbox"
```

也可用伺服器內建的初始化指令產生起始設定檔[^config]：

```bash
opensandbox-server init-config ~/.sandbox.toml --example docker
opensandbox-server init-config ~/.sandbox.toml --example k8s
```

修改設定後重新啟動伺服器即可切換，SDK 與 CLI 的呼叫方式不需變更[^config]。

### 2. 啟用 Fast Sandbox（Firecracker microVM）

仍設定 `runtime.type = "kubernetes"`，並在 `[kubernetes]` 下設定 FastPath 相關鍵[^config]：

```toml
[runtime]
type = "kubernetes"
execd_image = "opensandbox/execd:latest"

[kubernetes]
namespace = "opensandbox"
fastpath_endpoint = "fast-sandbox-fastpath.opensandbox.svc:9090"
fastpath_auth_enabled = false
fastpath_timeout_seconds = 30.0
fastpath_resource_pool = "default-pool"
```

建立沙箱時，以 `templateId`（或以 `fsb-` 為前綴的沙箱 ID）而非 `image` 指定，即可路由到 Fast Sandbox 後端[^config][^fastsandbox]：

```bash
osb sandbox create --template <template-id> --timeout 30m
osb sandbox create --image python:3.12
```

### 3. 啟用強隔離執行環境（gVisor / Kata / Firecracker）

以 Docker + gVisor 為例[^secure]：

```toml
[runtime]
type = "docker"
execd_image = "opensandbox/execd:latest"

[secure_runtime]
type = "gvisor"
docker_runtime = "runsc"

[docker]
network_mode = "bridge"
```

以 Kubernetes + Kata 為例[^secure]：

```toml
[runtime]
type = "kubernetes"
execd_image = "opensandbox/execd:latest"

[secure_runtime]
type = "kata"
k8s_runtime_class = "kata-qemu"

[kubernetes]
namespace = "opensandbox"
workload_provider = "batchsandbox"
```

## 重要環境變數與命令列參數

| 項目 | 用途 |
|---|---|
| `SANDBOX_CONFIG_PATH` | 覆寫伺服器設定檔路徑[^config] |
| `OPENSANDBOX_SERVER_API_KEY` | 覆寫 `server.api_key`[^config] |
| `OPENSANDBOX_INSECURE_SERVER=YES` | 在非互動環境中允許不設定 API key 執行[^config] |
| `OPENSANDBOX_STORE_POSTGRESQL_DSN` | 覆寫 `store.postgresql.dsn`[^config] |
| `DOCKER_HOST` | 指定 Docker daemon 位址[^config] |
| `OPEN_SANDBOX_API_KEY` / `OPEN_SANDBOX_DOMAIN` | 客戶端（SDK/CLI）使用的 API key 與連線網域[^cli] |
| `osb config set connection.domain localhost:8080` | 設定 CLI 連線網域[^cli] |
| `osb --config /tmp/dev.toml config init` | 使用非預設的 CLI 設定檔[^cli] |

## 相容性注意事項

依官方 `secure-container` 指南的相容性矩陣[^secure]：

| 能力 | `runc` | gVisor | Kata（QEMU/CLH） | Kata（Firecracker） |
|---|---|---|---|---|
| 隔離方式 | namespaces + cgroups | 使用者空間核心 | 專屬客體 Linux VM | 專屬 microVM |
| 系統呼叫相容性 | 完整 | 部分 | 完整 | 有限 |
| Egress sidecar（networkPolicy） | 支援 | 不支援（回傳 400） | 支援 | 支援 |
| K8s 暫停/恢復 | 支援 | 不支援（回傳 409） | 支援 | 支援 |
| Docker snapshot | 支援 | 需 `--overlay2=none` | 支援 | 不支援（Docker） |
| GPU passthrough | 支援 | 支援（nvproxy） | 支援 | 不支援 |

## 來源批判與限制

- 本報告的主要事實來自 OpenSandbox 官方 GitHub 儲存庫與官方文件網站，屬於第一手來源，可信度高[^readme][^config][^arch][^fastsandbox][^secure][^cli]。
- 專案仍在快速演進（Roadmap 與 OSEP 機制持續更新），設定鍵與支援矩陣可能隨版本變動。實際部署前應對照所用版本的 `server/configuration.md` 與 `server/opensandbox_server/config.py` 確認[^config]。
- 專案星數（約 18.5k）為擷取當下的觀察值，並非固定不變的數據[^readme]。

## 參考文獻

[^readme]: opensandbox-group. (n.d.). OpenSandbox. GitHub. Retrieved 2026-12-18, from https://github.com/opensandbox-group/OpenSandbox
[^config]: opensandbox-group. (n.d.). Server configuration. OpenSandbox Documentation. Retrieved 2026-12-18, from https://github.com/opensandbox-group/OpenSandbox/blob/main/server/configuration.md
[^arch]: opensandbox-group. (n.d.). Architecture. OpenSandbox Documentation. Retrieved 2026-12-18, from https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/architecture/index.md
[^fastsandbox]: opensandbox-group. (n.d.). Fast Sandbox architecture. OpenSandbox Documentation. Retrieved 2026-12-18, from https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/architecture/fast-sandbox/index.md
[^secure]: opensandbox-group. (n.d.). Secure container (gVisor/Kata). OpenSandbox Documentation. Retrieved 2026-12-18, from https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/guides/secure-container.md
[^cli]: opensandbox-group. (n.d.). OpenSandbox CLI. GitHub. Retrieved 2026-12-18, from https://github.com/opensandbox-group/OpenSandbox/blob/main/cli/README.md
