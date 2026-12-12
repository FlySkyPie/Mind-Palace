# MOS 專案的 `mos-releases` 儲存庫是否包含原始碼？

## 摘要

`mos-nas/mos-releases` 這個 GitHub 儲存庫**並非作業系統的原始碼本體**，它只包含「組裝與建置發布產物（release artifacts）」所需的腳本、CI 工作流程與文件。真正的作業系統原始碼（核心設定、rootfs 建置、前端 Web UI、REST API 等）分散在 `mos-nas` 組織的其他儲存庫中。因此答案是：**有程式碼，但不是 MOS 作業系統的完整原始碼；OS 原始碼另存於同一組織的其他 repo。**

## 背景：MOS 是什麼

MOS 是一套以 Devuan 為基礎、針對小型節能家用伺服器（homelab）設計的模組化作業系統。官方描述為 "A Modular Operating System for Servers and Homelabs"[^gh-repo]。其官網說明它「基於 Devuan、開源、無 telemetry」，並可透過單一網頁介面管理磁碟、儲存池、Docker、LXC 與虛擬機[^site-en]。

`mos-releases` 本身的 README 明確寫道，這個儲存庫「負責組裝與建置 MOS 的發布產物，將 MOS 核心、rootfs 與驅動程式組合成可開機映像檔與 ZIP 壓縮檔」[^gh-repo]。

## `mos-releases` 內實際有什麼

以 GitHub API 取得 `master` 分支的完整檔案樹（recursive），全部只有 19 個項目，扣掉目錄後真正的檔案如下[^gh-tree]：

| 路徑 | 類型 | 說明 |
|---|---|---|
| `README.md` / `SECURITY.md` / `THIRD_PARTY.md` | 文件 | 說明、安全政策、第三方授權清單 |
| `LICENSE` | 授權 | GPL-3.0 |
| `.github/workflows/create_release.yml` | CI 工作流程 | 建置發布產物 |
| `.github/workflows/create_release_arm.yml` | CI 工作流程 | ARM 版建置 |
| `.github/FUNDING.yml` | 設定 | 贊助設定 |
| `runner-mos_releases` | 腳本 | 建置用 runner 腳本 |
| `runner-setup.sh` | Shell 腳本 | runner 環境設定 |
| `images/*.png`, `images/*.svg` | 圖片 | 標誌與截圖 |

換言之，這個 repo 的程式碼全部是**建置與自動化腳本**（Shell 與 GitHub Actions YAML），並不包含作業系統的核心、系統套件或應用程式原始碼。它的主要用途是作為專案的門面與發布通道，並在 Releases 頁面提供可開機映像檔（`mos_X.Y.Z-stable_amd64.zip`、`mos_X.Y.Z-stable_arm64.zip`、`mos_amd64.img.xz`）[^gh-repo]。

```mermaid
graph TD
    A["mos-nas/mos-releases<br/>(建置/發布腳本 + 映像檔)"]
    B["mos-kernel<br/>(核心設定/建置)"]
    C["mos-rootfs<br/>(rootfs 建置)"]
    D["mos-frontend<br/>(Vue Web UI)"]
    E["mos-api<br/>(REST API)"]
    F["mos-moby / mos-lxc / mos-qemu<br/>(容器與虛擬化整合)"]
    B --> A
    C --> A
    F --> A
    D -.-> A
    E -.-> A
```

## 真正的原始碼在哪裡

`mos-nas` 組織共有 26 個公開儲存庫[^gh-org]，其中與作業系統原始碼直接相關者包括：

| 儲存庫 | 語言 | 星數 | 授權 | 角色 |
|---|---|---|---|---|
| `mos-releases` | Shell | 701 | GPL-3.0 | 建置/發布（本報告主題）[^gh-repo] |
| `mos-docs` | JavaScript | 69 | GPL-3.0 | 官方文件[^gh-docs] |
| `mos-frontend` | Vue | 11 | AGPL-3.0 | 網頁前端 UI[^gh-frontend] |
| `mos-api` | JavaScript | 7 | AGPL-3.0 | REST API 後端[^gh-api] |
| `mos-rootfs` | Shell | 5 | GPL-3.0 | 根檔案系統建置[^gh-rootfs] |
| `mos-kernel` | Shell | 5 | GPL-3.0 | 核心設定與建置[^gh-kernel] |
| `mos-page` | HTML | 2 | 無 | 官網頁面[^gh-page] |

其餘還有多個驅動／整合用 repo（如 `mos-moby`、`mos-lxc`、`mos-qemu`、`mos-snapraid`、`mos-mergerfs`、`mos-addon-drivers`、`mos-notify`、`mos-image-sha` 等），共同構成整套系統[^gh-org]。

## 開源狀態與授權

官方網站的 FAQ 直接回答「Is MOS Open Source?」為「Yes, MOS is fully open source under the GNU AGPLv3 and works without telemetry.」[^site-en]。`mos-releases` 的 README 亦聲明「MOS is and will always remain fully open source」，並強調「No data is collected. There is no telemetry, no tracking, and no usage reporting of any kind.」[^gh-repo]。

授權採用雙軌：系統層（建置系統、核心、rootfs）為 **GPL-3.0**，前端與 API 為 **AGPL-3.0**[^gh-repo][^gh-frontend][^gh-api]。值得注意的是，官網「Open Source」區塊的授權連結指向 `github.com/ich777/mos-frontend` 這個路徑[^site-en]，與組織內實際的 `mos-nas/mos-frontend` 不同，可能是官網連結未同步更新，建議以組織頁面為準。

## 對來源的批判性反思

- **一手來源為主**：本報告的核心事實（檔案樹、星數、授權、時間戳）皆來自 GitHub 官方 API，屬第一手且可重現的資料，可信度高[^gh-repo][^gh-tree][^gh-org]。
- **官方自述的偏誤**：README 與官網屬於專案方自我描述，對於「完全開源」的宣稱宜抱持保留態度——不過本報告已用 API 檔案樹交叉驗證，確認各元件 repo 確實公開且包含程式碼，因此該宣稱大致可被佐證。
- **活躍度**：`mos-releases` 建立於 2025-09-01，最新推送時間為 2026-12-05，`mos-frontend` 至 2026-12-11 仍有推送[^gh-repo][^gh-frontend]，顯示專案仍在積極維護。近期發布版本為 `0.6.4-stable`（2026-12-05，核心 6.18.66）[^gh-repo]。
- **不確定處**：`mos-api` 與 `mos-frontend` 是否為完整可自行建置的原始碼，或僅為部分釋出，本報告未逐一比對，僅能確認 repo 公開且含程式碼。此外官網與組織間的授權連結不一致，尚未找到官方說明。

## 結論

- `mos-nas/mos-releases` **有程式碼，但僅限建置與發布自動化腳本**（Shell、GitHub Actions、文件），**不是 MOS 作業系統的原始碼本體**[^gh-tree]。
- MOS 的作業系統原始碼分散於 `mos-nas` 組織的其他公開 repo，例如 `mos-kernel`、`mos-rootfs`、`mos-frontend`、`mos-api` 等[^gh-org]。
- 整個專案對外宣稱為開源（GPL-3.0 / AGPL-3.0），就公開可見的儲存庫而言此說法可被佐證[^site-en][^gh-repo]。

[^gh-repo]: mos-nas. (n.d.). mos-nas/mos-releases. Retrieved 2026-12-11, from https://github.com/mos-nas/mos-releases
[^gh-tree]: GitHub REST API. (2026). Get a tree — mos-nas/mos-releases (master, recursive). Retrieved 2026-12-11, from https://api.github.com/repos/mos-nas/mos-releases/git/trees/master?recursive=1
[^gh-org]: GitHub REST API. (2026). List organization repositories — mos-nas. Retrieved 2026-12-11, from https://api.github.com/orgs/mos-nas/repos?per_page=100
[^gh-frontend]: mos-nas. (n.d.). mos-nas/mos-frontend. Retrieved 2026-12-11, from https://github.com/mos-nas/mos-frontend
[^gh-api]: mos-nas. (n.d.). mos-nas/mos-api. Retrieved 2026-12-11, from https://github.com/mos-nas/mos-api
[^gh-rootfs]: mos-nas. (n.d.). mos-nas/mos-rootfs. Retrieved 2026-12-11, from https://github.com/mos-nas/mos-rootfs
[^gh-kernel]: mos-nas. (n.d.). mos-nas/mos-kernel. Retrieved 2026-12-11, from https://github.com/mos-nas/mos-kernel
[^gh-docs]: mos-nas. (n.d.). mos-nas/mos-docs. Retrieved 2026-12-11, from https://github.com/mos-nas/mos-docs
[^gh-page]: mos-nas. (n.d.). mos-nas/mos-page. Retrieved 2026-12-11, from https://github.com/mos-nas/mos-page
[^site-en]: MOS. (n.d.). MOS — A Modular Operating System for Servers and Homelabs. Retrieved 2026-12-11, from https://mos-official.net/en/
