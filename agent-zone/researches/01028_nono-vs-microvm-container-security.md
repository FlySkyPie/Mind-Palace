# nono 與 microVM、container 的安全性比較：能力沙盒是否必然較薄弱？

## 摘要

不必然，但必須區分「保護什麼」。若威脅模型是**惡意程式碼逃逸到宿主機**，nono 單獨使用時沒有獨立的 guest kernel 或硬體虛擬化邊界，因此比 microVM 薄弱；其官方文件也明確承認「不是 VM、microVM、hypervisor，也不提供獨立 kernel」[^nono-sec]。但若威脅模型是**限制 AI agent 的檔案、網路、命令與憑證權限**，nono 這種以 Landlock、seccomp、Seatbelt 實作的細粒度能力沙盒，反而可能比預設 Docker container 提供更精細的最小權限控制[^nono-sec][^nono-containers]。container 本身也只是共享宿主 kernel 的隔離，並非等同 microVM[^fly][^nist]。正確定位是：nono 與 container、microVM 屬於不同層次的防禦，nono 官方建議在執行敵意程式碼、多租戶服務或需要強 guest/host 邊界時，把 nono 放進 container 或 microVM 內層層疊加[^nono-containers]。

## 問題背景：三種隔離模型

### Container

Container 是執行在宿主 kernel 上的行程，利用 Linux namespaces、cgroups 等機制塑造隔離外觀；同一主機上的 container 共享同一個 Linux kernel[^fly]。因此隔離邊界本質上是「核心的系統呼叫介面」，攻擊面涵蓋數百個 syscalls[^nist][^fly]。一旦 kernel 出現可由 container 觸發的漏洞，影響範圍可能跨越 container 邊界[^nist]。

### MicroVM

MicroVM 以 KVM 等硬體虛擬化延伸提供隔離，每個 microVM 有自己的 guest kernel，guest 的 syscall 進入 guest kernel，而不是宿主 kernel；宿主 kernel 不會直接看到 workload 的 syscall[^firecracker][^fly]。以 Firecracker 為例，它只模擬少量 virtio 裝置，沒有 BIOS、USB、舊式裝置模型，並以 Rust 撰寫 VMM，再以 jailer、chroot、cgroup、seccomp 限制 VMM 本身[^firecracker]。這使「逃出 microVM」通常需要突破 KVM 硬體邊界或 VMM 的記憶體安全漏洞[^firecracker][^firecracker-paper]。但 microVM 並非萬能：硬體側通道（如 Spectre、MDS）仍超出其威脅模型，Firecracker 官方要求使用者自行處理主機硬體與微碼緩解[^firecracker]，學術研究也指出 Firecracker 對部分微架構攻擊提供有限保護[^weissman]。

### 能力沙盒（nono）

nono 是 Rust 撰寫、Apache 2.0 授權的 AI agent 執行期安全工具，GitHub 上約 5.5k stars[^nono-github]。它不使用 container、microVM、hypervisor 或獨立的 guest/host 邊界[^nono-sec][^nono-github]。在 Linux 上，nono 以 Landlock 限制檔案系統與網路能力，並以 seccomp 攔截特定 syscall；在 macOS 上使用 Seatbelt[^nono-sec]。其核心模型是「能力控制」：對每一次工具呼叫建立新的沙盒，明確授予檔案路徑、網路、命令與憑證能力，未授予者不可存取[^nono-sec][^nono-github]。Landlock 的限制對行程與其子行程具有不可逆性，子行程會繼承限制，且只能再叠加更嚴格政策，不能自行放寬[^nono-sec][^landlock]。

## 為何不能只說「nono 比較薄弱」

### 面向一： kernel 逃逸與敵意程式碼

若把安全性定義為「抵禦具備本地漏洞利用能力的敵意程式碼」，則 nono 單獨使用確實較弱。nono 的官方文件明確列出它不防禦「kernel 漏洞」與「side-channel 攻擊」，也承認其設計結果「不是一座防逃逸的沙盒」，並指出當威脅模型包含「敵意程式碼逃離同使用者、共享核心邊界」時，應使用 container 或 microVM[^nono-sec][^nono-containers]。相對地，microVM 讓攻擊者必須先攻破 guest kernel，再面對 KVM 與 VMM 的硬體及軟體邊界[^firecracker][^fly]。從這個維度看，microVM 的保證層級確實高於 nono 單獨部署。

### 面向二： 最小權限與 agent 誤用

但 AI agent 的主要風險往往不是「kernel 0-day 逃逸」，而是 agent 被提示注入、幻覺或供應鏈攻擊誘導，去讀取 `~/.ssh`、外洩 API key、執行危險命令、連線到未授權網域[^nono-sec]。nono 針對這類風險提供細到單一檔案或網域的能力控制，並把 API 憑證留在 supervisor 記憶體中，透過代理注入，不進入被沙盒化的子行程位址空間[^nono-sec]。它也提供命令政策、DNS rebinding 防護、常數時間比較的 session token，以及 fail-closed 行為[^nono-sec]。相比之下，標準 container 的檔案與網路政策通常是較粗的 mount 與 network namespace 粒度[^nono-containers]。因此，對於「降低 agent 的環境權限」而言，nono 不是較弱，而是補上 container 難以提供的細粒度控制。

### 面向三： container 也不是 microVM

把「基於 container」當成安全基準會產生誤解。標準 container 與宿主共享 kernel，隔離強度低於 microVM[^fly][^nist]。NIST SP 800-190 也將共享 kernel 列為 container 安全的重要風險[^nist]。所以「不用 container，所以比 container 薄弱」的推論並不成立：nono 的威脅模型與 container 不同，兩者不是同一條比較軸上的替代品[^nono-containers]。

## 正確的比較方式：安全屬性而非單一「強弱」

可以用下列 Mermaid 圖理解三者的防禦位置：

```mermaid
flowchart TB
    W[AI agent 或不受信任工作負載]
    subgraph OUTER[外層邊界]
        C[Container: namespace/cgroup，共享宿主 kernel]
        M[MicroVM: 獨立 guest kernel 與硬體虛擬化]
    end
    subgraph INNER[內層能力控制]
        N[nono: Landlock/seccomp/Seatbelt，逐命令逐路徑授權]
    end
    H[宿主 kernel 與硬體]
    W --> N
    N --> C
    N --> M
    C --> H
    M --> H
```

- **nono 單獨在宿主上執行**：外層是共享宿主 kernel 與同一使用者權限，內層是細粒度能力政策；適合本地開發與 CI 降低 agent 環境權限[^nono-containers]。
- **container 單獨執行**：有 namespace/cgroup 外層邊界，但共享宿主 kernel；對 kernel 漏洞的抵抗力有限[^fly][^nist]。
- **microVM 單獨執行**：有獨立 guest kernel 與硬體虛擬化邊界；對 kernel 層級的跨租戶風險較強，但裝置模擬與硬體側通道仍存在[^firecracker][^weissman]。
- **nono 放在 container 或 microVM 內**：外層提供較強邊界，內層提供細粒度命令與憑證控制，這是 nono 官方建議的防禦深度組合[^nono-containers]。

## nono 自述的限制與風險

評估 nono 時應同時考慮其明確限制，而非只讀行銷標語：

- **不是防逃逸沙盒**：沒有獨立 kernel 或硬體邊界，kernel exploit 可繞過 Landlock/seccomp[^nono-sec]。
- **資訊洩漏**：`stat`、`access` 未被攔截，子行程可列舉檔案結構與權限；官方認為這對合作型 agent 可接受，對敵意程式碼則是偵察面[^nono-sec][^landlock]。
- **專案成熟度**：官方 SECURITY 文件指出安全性保證尚未穩定，且目前不建議用於正式生產環境[^nono-github]。
- **執行檔雜湊 TOCTOU**：執行檔雜湊在 `exec` 前計算，而非從最終載入的 fd 計算，若攻擊者能寫入該路徑，存在競態窗口[^nono-sec]。
- **不限制 CPU 與 I/O**：官方建議需要資源限制時改用 container[^nono-sec]。
- **共享 PID namespace**：沙盒化行程仍可看到宿主其他行程的存在[^nono-sec]。
- **不防提示注入與社交工程**：官方明確表示這兩者不在其防護範圍[^nono-sec]。

這些限制說明 nono 的定位是「能力最小化」，不是「隔離邊界取代品」。把 nono 當成 microVM 的替代品會錯置威脅模型；把 nono 當成 container 的互補層則符合其設計意圖[^nono-containers]。

## 實務建議

1. **只執行可信程式碼、且重點是限制 agent 權限**：可在宿主使用 nono，以細粒度檔案、網路、命令與憑證政策降低誤用與外洩風險[^nono-containers]。
2. **執行程式碼可能具備敵意、或需要多租戶隔離**：使用 microVM 作為外層邊界，再於其中使用 nono 做內層能力控制[^nono-containers]。
3. **需要 Kubernetes 原生且無法使用 KVM**：可評估 gVisor 這類使用者空間 kernel 方案；它在中間層級縮小宿主 syscall 攻擊面，但仍不是硬體虛擬化邊界，且不防硬體側通道[^gvisor]。
4. **需要資源上限與行程隔離**：container 的 cgroups 與 namespace 仍有其價值，不應因 nono 而完全取代[^nono-sec]。

## 結論

「nono 不使用 container 或 microVM，所以安全性遠比它們薄弱」這個命題只在**單一維度**成立：面對敵意程式碼的 kernel 逃逸與跨租戶隔離，nono 單獨使用確實缺乏 microVM 的硬體與獨立 kernel 邊界，其官方文件也主動承認這一點[^nono-sec][^nono-containers]。但在**限制 agent 權限、保護憑證、逐命令最小授權**這些實際 AI agent 威脅上，nono 提供的能力控制比預設 container 更細緻，並非全面較弱[^nono-containers]。container 本身也非 microVM 等級隔離[^fly][^nist]。因此正確結論是：nono 不能取代 microVM 或 container 作為敵意程式碼的外層隔離，但能與它們構成互補的防禦深度；是否「薄弱」取決於威脅模型，而非是否使用容器[^nono-containers]。

## 參考文獻

[^nono-github]: Nolabs AI. (n.d.). nono. GitHub. Retrieved 2026-12-18, from https://github.com/nolabs-ai/nono
[^nono-sec]: Nolabs AI. (n.d.). Security model. nono. Retrieved 2026-12-18, from https://nono.sh/docs/cli/internals/security-model
[^nono-containers]: Nolabs AI. (n.d.). nono and containers. nono. Retrieved 2026-12-18, from https://nono.sh/docs/cli/internals/containers
[^firecracker]: Firecracker contributors. (n.d.). Firecracker design. GitHub. Retrieved 2026-12-18, from https://github.com/firecracker-microvm/firecracker/blob/main/docs/design.md
[^firecracker-paper]: Agache, A., Brooker, M., Florescu, A., Edelman, A., & Graf, A. (2020). Firecracker: Lightweight virtualization for serverless applications. In Proceedings of the 17th USENIX Symposium on Networked Systems Design and Implementation (NSDI '20). Retrieved 2026-12-18, from https://www.usenix.org/conference/nsdi20/presentation/agache
[^fly]: Fly.io. (n.d.). MicroVM vs container: How the kernel boundary changes everything. Retrieved 2026-12-18, from https://fly.io/learn/microvm-vs-container/
[^nist]: National Institute of Standards and Technology. (2017, September). Application container security guide (NIST Special Publication 800-190). Retrieved 2026-12-18, from https://csrc.nist.gov/pubs/sp/800/190/final
[^gvisor]: Google. (n.d.). Security model. gVisor. Retrieved 2026-12-18, from https://gvisor.dev/docs/architecture_guide/security/
[^landlock]: Landlock contributors. (2026, November). Landlock: Unprivileged access control. Retrieved 2026-12-18, from https://landlock.io/
[^weissman]: Weissman, Z., et al. (2023, November). Microarchitectural security of AWS Firecracker VMM for serverless cloud platforms. arXiv. Retrieved 2026-12-18, from https://arxiv.org/abs/2311.15999
