# OpenSandbox 對 Podman 的支援情況

## 結論

**OpenSandbox 並未正式支援 Podman 作為執行階段後端（runtime backend）。** 官方設定僅接受 `docker` 與 `kubernetes` 兩種 `runtime.type`[^config]。雖然社群曾提出功能請求與完整實作 PR，但維護者已明確拒絕（not planned）；目前僅有多個針對 Podman 相容性的 bug 修正被合併，透過 Podman 的 Docker 相容 API 進行非官方繞道「可能可用」，但不受官方支援[^issue425][^pr626]。

## 專案概況

OpenSandbox 是 Apache 2.0 授權的專案，截至本次檢索，GitHub 上約有 18.5k 顆星、1.9k 個 fork，最新版本為 `1.3.1`（2026-11-30 發布）[^repo]。其執行階段分為 Docker（本機開發）、Kubernetes（可擴展的正式環境部署），以及基於 Kubernetes 的 Firecracker/OverlayBD、Kata Containers、PeerPods 等隔離執行階段[^repo]。

## 官方設定中的執行階段選項

官方設定文件中的 `[runtime]` 區塊為必填，其中 `type` 欄位僅允許下列值：

> **`type`** `string` — **`docker`** 或 **`kubernetes`**[^config]

文件中未出現任何 `podman` 選項。此外，環境變數 `DOCKER_HOST` 可指定自訂的 Docker daemon socket 或 TCP 位址[^config]，這讓使用者可將「Docker 執行階段」指向 Podman 提供的 Docker 相容 socket，但此作法未被官方文件提及或保證。

## Podman 功能請求：Issue #425

| 日期 | 事件 | 出處 |
|------|------|------|
| 2026-03-11 | 使用者 `zxyao145` 開啟 Issue #425「runtime type supports podman」，標籤為 `Feature` 與 `help wanted` | [^issue425] |
| 2026-06-08 | 維護者 `Pangjiping` 以「not planned」關閉 | [^issue425] |

提案理由為：Docker Desktop 商業使用需付費訂閱、Podman 原生支援 rootless 容器、Podman 無 daemon 且更安全[^issue425]。維護者關閉時的留言為：

> "Closed — not planned. Podman runtime support 暂无计划。"[^issue425]

（中譯：目前沒有 Podman 執行階段支援的計畫。）

## 完整實作 PR #626

使用者 `Mercccccc` 於 2026-04-02 開啟 PR #626「feat(service): add podman runtime support」，嘗試關閉 Issue #425[^pr626]。該 PR 新增 `PodmanSandboxService`，繼承既有的 `DockerSandboxService`，重用約 2200 行透過 Docker 相容 API 的程式碼，並包含 21 個新單元測試與 Windows Podman 5.8.1 整合測試[^pr626]。

該 PR 於 2026-09-07 被以「not planned」關閉，未合併[^pr626]。維護者 `Pangjiping` 當時表示：

> "However, at this stage we have no plans to support any other single-host runtime besides Docker (docker + kubernetes remain the two supported runtimes), so we won't be merging this. If you still need it, a maintained fork or a thin external wrapper reusing the Docker-compatible API would be a viable path."[^pr626]

## 已合併的 Podman 相容性修正

儘管不提供正式 Podman 執行階段，專案仍合併了下列與 Podman 環境相關的修正，主要改善「以 Podman 執行 OpenSandbox server」或「透過 Docker 相容 API 使用 Podman」時的相容性：

| PR | 合併日期 | 內容 |
|----|----------|------|
| #1806 | 2026-09-11 | 修正容器偵測邏輯：原本僅檢查 `/.dockerenv`，新增 Podman 的 `/run/.containerenv` 標記檔與 `container`／`CONTAINER` 環境變數偵測，避免 Podman 容器內執行的 server 被誤判為裸機，導致含 `networkPolicy` 的沙箱因 egress sidecar 健康檢查失敗[^pr1806] |
| #2203 | 2026-10-13 | 將 Podman 的網路模式 `pasta`、`slirp4netns`、`none` 視為執行階段直接支援的網路模式，而非必須預先建立的使用者自訂 Docker 網路；同時禁止在這些模式下使用 `networkPolicy`，並修正相關的 execd 快取容器與端點解析行為[^pr2203] |

## 非官方繞道作法

若確實需要在 Podman 上使用 OpenSandbox，理論上可將 `runtime.type` 設為 `docker`，並透過 `DOCKER_HOST` 指向 Podman 的 Docker 相容 socket（例如 `unix:///run/user/<uid>/podman/podman.sock`），但因 Podman 的相容層存在差異（缺少 `/.dockerenv`、標籤行為不同、網路模式不同等），此作法屬於非官方、未受支援的繞道，可能遇到相容性問題[^config][^pr626][^pr1806]。

## 來源評析

- 本報告主要依據 GitHub 上的官方設定文件、Issue #425、PR #626、PR #1806 與 PR #2203，以及官方專案首頁。Issue 與 PR 的狀態、日期與留言屬第一手且可交叉驗證。
- GitHub 星數與 fork 數為動態變動值，僅代表 2026-12-18 檢索時的數字[^repo]。
- 部分 AI 摘要工具曾指出 PR #626 的測試細節與維護者留言，本報告已透過直接檢索該 PR 頁面核對，兩次結果一致。
- 「可透過 `DOCKER_HOST` 指向 Podman socket」是基於設定文件支援 `DOCKER_HOST` 與 Podman 提供 Docker 相容 API 的推論，並非官方文件明文保證，已標示為非官方作法。

## 參考文獻

[^config]: OpenSandbox. (n.d.). Configuration. Retrieved 2026-12-18, from https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/getting-started/configuration.md

[^issue425]: zxyao145. (2026, March 11). runtime type supports podman (Issue #425). Retrieved 2026-12-18, from https://github.com/opensandbox-group/OpenSandbox/issues/425

[^pr626]: Mercccccc. (2026, April 2). feat(service): add podman runtime support (Pull Request #626). Retrieved 2026-12-18, from https://github.com/opensandbox-group/OpenSandbox/pull/626

[^pr1806]: L4XB. (2026, September 10). fix(server): detect Podman containers when resolving the Docker host IP (Pull Request #1806). Retrieved 2026-12-18, from https://github.com/opensandbox-group/OpenSandbox/pull/1806

[^pr2203]: zw11591-sketch. (2026, October 13). fix(server): treat pasta/slirp4netns/none as runtime network modes (Pull Request #2203). Retrieved 2026-12-18, from https://github.com/opensandbox-group/OpenSandbox/pull/2203

[^repo]: OpenSandbox. (n.d.). OpenSandbox: A secure, fast, and scalable sandbox platform for AI applications. Retrieved 2026-12-18, from https://github.com/opensandbox-group/OpenSandbox
