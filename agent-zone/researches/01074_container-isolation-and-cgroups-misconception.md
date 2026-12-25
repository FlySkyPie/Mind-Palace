# 為什麼資安專家會說「Container 根本沒有隔離安全性，它只是 cgroups 而已」？

## 摘要

這句話是資安社群常見的**反直覺警語**，不是嚴格的技術定義。字面上把它理解成「容器只由 cgroups 組成」並不正確：Linux 容器是由 namespaces、cgroups、capabilities、seccomp、Linux Security Modules（AppArmor/SELinux）等多種核心機制共同「拼裝」出來的[^ns][^cgroup2][^cap][^seccomp][^docker-sec]。但它想傳達的核心風險觀念是正確的：**cgroups 與 namespaces 主要是資源控制與視野隔離機制，不是像虛擬機（VM）那樣由硬體虛擬化建立的強安全邊界；容器與宿主共用同一個 Linux 核心，因此不能把容器當成隔離惡意程式的萬能沙箱**[^google][^redhat-container][^walsh]。

換句話說，那句話的誇飾版是「Container 根本沒有隔離安全性，它只是 cgroups 而已」；較精確的版本應是：**「容器有隔離功能，但這些功能主要是資源與視野隔離，不是強安全邊界；其中 cgroups 只負責資源限制，並不負責防止容器互相存取。」**

---

## 1. 先拆解那句話：cgroups 到底負責什麼？

Linux 核心文件將 cgroup（control group）定義為「以階層方式組織行程，並沿著階層以受控、可設定的方式分配系統資源」的機制[^cgroup2]。實務上，cgroups 控制的是 CPU、記憶體、區塊 I/O、行程數（pids）等資源，避免某個容器耗盡宿主資源，造成阻斷服務（DoS）[^cgroup2][^docker-sec]。

Docker 官方安全文件對 cgroups 的定位說得很直接：

> “So while they do not play a role in preventing one container from accessing or affecting the data and processes of another container, they are essential to fend off some denial-of-service attacks.”[^docker-sec]

也就是說，**cgroups 不負責防止容器 A 去存取或影響容器 B 的資料與行程**；它負責的是「不要讓容器 A 把整台主機的 CPU、記憶體或 I/O 吃光」。如果有人說「容器只是 cgroups」，那他可能把「資源限制」誤當成「安全隔離」，或把 namespaces 與 cgroups 混為一談。

真正提供「視野隔離」的是 namespaces。Linux man-pages 的定義是：

> “A namespace wraps a global system resource in an abstraction that makes it appear to the processes within the namespace that they have their own isolated instance of the global resource.”[^ns]

Linux 目前有 8 種 namespace，各自隔離不同的系統資源[^ns]：

| Namespace | 隔離的資源 |
| :--- | :--- |
| Mount namespace | 掛載點與檔案系統視野 |
| PID namespace | 行程 ID |
| Network namespace | 網路裝置、堆疊、port |
| IPC namespace | System V IPC、POSIX message queue |
| UTS namespace | hostname 與 NIS domain name |
| User namespace | user ID 與 group ID |
| Cgroup namespace | cgroup 根目錄視野 |
| Time namespace | boot time 與 monotonic clock |

因此，「容器 = cgroups」這句話在技術上省略了 namespaces 這個關鍵角色。更準確地說，**namespaces 讓容器內的行程「看不到」外面的世界；cgroups 則讓容器內的行程「用不到」超過配額的資源**。兩者一起構成容器體驗的基礎，但都不是硬體層級的安全邊界[^ns][^cgroup2][^docker-sec]。

---

## 2. 容器不只是 cgroups：實際的組成堆疊

一個容器行程通常同時受到以下機制約束：

```mermaid
flowchart TB
    App["容器內的應用程式行程"]
    App --> NS["Namespaces<br/>視野隔離：PID、Mount、Network、IPC、UTS、User、Cgroup、Time"]
    App --> CG["cgroups<br/>資源限制與計量：CPU、記憶體、I/O、pids"]
    App --> CAP["Capabilities<br/>把 root 權限切分成可獨立開關的單位"]
    App --> SC["seccomp<br/>過濾可用的系統呼叫"]
    App --> LSM["AppArmor / SELinux<br/>強制存取控制（MAC）"]
    NS --> K["宿主 Linux 核心（所有容器共用）"]
    CG --> K
    CAP --> K
    SC --> K
    LSM --> K
    K --> HW["宿主硬體"]
```

這些機制的分工如下：

- **Capabilities**：Linux 從 2.2 版起，把傳統上屬於 superuser 的權限拆成一個個可獨立啟用或停用的單位，稱為 capabilities[^cap]。容器預設會丟棄許多危險的 capability（例如 `CAP_SYS_ADMIN`、`CAP_SYS_MODULE`、`CAP_NET_ADMIN`），只保留必要權限[^docker-sec]。但這只是「降低權限」，不是「建立獨立核心」。
- **seccomp**：用來限制行程可以呼叫哪些系統呼叫，藉此縮小暴露給應用程式的核心表面[^seccomp]。不過核心文件自己就明講：「System call filtering isn't a sandbox. It provides a clearly defined mechanism for minimizing the exposed kernel surface.」[^seccomp] 它是一種縮小攻擊面的工具，不是完整沙箱。
- **AppArmor / SELinux**：提供強制存取控制（MAC），用設定檔或安全標籤限制行程能存取哪些路徑與物件[^docker-apparmor]。Docker 預設的 `docker-default` AppArmor profile 被官方描述為「moderately protective while providing wide application compatibility」[^docker-apparmor]；它是額外防線，但也不是虛擬化邊界。
- **User namespace 與 rootless 模式**：可以讓容器內的 root 映射到宿主上的非特權使用者；Docker rootless 模式讓 daemon 與容器都跑在 user namespace 內，以降低 daemon 與 runtime 漏洞的影響[^docker-rootless]。這能改善防禦深度，但不會讓容器突然擁有獨立的核心。

`docker run --privileged` 更清楚展示了這些防線的「可關閉性」：官方文件說它會啟用所有 Linux capabilities、停用預設 seccomp profile、停用預設 AppArmor profile、停用 SELinux process label、授予所有宿主裝置存取權，並讓 `/sys` 與 cgroup 掛載變成可寫；官方警告則直接說：

> “A container with `--privileged` is not a securely sandboxed process. Containers in this mode can get a root shell on the host and take control over the system.”[^docker-priv]

Kubernetes 的 Pod Security Standards 也把 Privileged policy 定義成「purposely-open, and entirely unrestricted」，並指出套用該 policy 的 Pod 可以「bypass typical container isolation mechanisms」[^k8s-pss]。因此，容器安全與否高度依賴設定；一旦把隔離層關掉，容器邊界幾乎不存在。

---

## 3. 為什麼說「沒有隔離安全性」？核心原因是共用宿主核心

### 3.1 容器是宿主核心上的普通行程

容器與 VM 最根本的差別是：**VM 透過 hypervisor 與硬體虛擬化，讓每個 guest 有自己的核心；容器則直接使用宿主的 Linux 核心**[^redhat-container][^google]。Red Hat 的定義就寫明：「Containers share the same operating system kernel and isolate the application processes from the rest of the system.」[^redhat-container]

這代表容器內的系統呼叫最終還是進入宿主核心。若宿主核心有漏洞，攻擊者可能利用該漏洞從容器跳脫到宿主；namespaces 與 cgroups 只能限制「看到什麼」與「能用多少資源」，不能阻止核心層級的記憶體破壞或權限提升[^google][^walsh]。

Google Cloud 的安全文章說得很直接：

> “A container isn't a strong security boundary… containers do not provide an impermeable security boundary, nor do they aim to.”[^google]

Google 也補充，容器確實對宿主共享資源的存取提供一些限制，但「they don't necessarily prevent a malicious attacker from circumventing these restrictions」[^google]。

Red Hat 的 Dan Walsh 在 2014 年那篇著名文章〈Are Docker containers really secure?〉中，用更強烈的說法表達同一件事：

> “Containers do not contain.”[^walsh]

他進一步指出：

> “Stop assuming that Docker and the Linux kernel protect you from malware.”[^walsh]

> “Treat root within a container as if it is root outside of the container.”[^walsh]

Walsh 列出的理由包括：SELinux、cgroups、`/sys`、`/proc/sys`、`/proc/sysrq-trigger`、`/proc/irq`、`/proc/bus` 等主要核心子系統並沒有被 namespace 化；`/dev/mem`、`/dev/sd*` 等裝置與 kernel module 也沒有被 namespace 化。他的結論是：如果特權行程能溝通或攻擊這些介面，就能控制整個系統[^walsh]。

Aqua Security 在整理「容器是否為安全邊界」時，也引用 Walsh 的「Containers do not contain」，並在結論指出：容器所需的各個安全層彼此重疊不足，最終「eliminating any real argument that containers might somehow form a security boundary」[^aqua]。

NIST 的《Application Container Security Guide》（NIST SP 800-190）同樣是為了說明使用容器時的潛在安全顧慮，並提出對應建議而發布的官方指引[^nist]。這份文件的存在本身也反映了：容器安全需要額外的風險管理與控制措施，不能只靠「它是容器」就假設安全。

### 3.2 真實的容器逃脫漏洞

「共用核心」不是抽象理論，而是實際發生過多次容器逃脫漏洞的根因。以下幾個案例足以說明問題：

| CVE | 公布時間 | 機制 | 影響 | CVSS |
| :--- | :--- | :--- | :--- | :--- |
| CVE-2019-5736 | 2019-02-11 | runc 處理檔案描述符（file descriptor）有誤，涉及 `/proc/self/exe` | 惡意容器可覆寫宿主的 runc 二進位檔，進而在宿主取得 root 權限 | 8.6 High[^cve2019] |
| CVE-2024-21626（Leaky Vessels） | 2024-01-31 | runc 1.1.11 以前的內部 file descriptor 洩漏 | 新產生的容器行程可取得宿主檔案系統的工作目錄，造成容器逃脫 | 8.6 High[^cve2024] |
| CVE-2022-0492 | 2022-03-03 | Linux 核心 cgroup v1 的 `release_agent` 機制 | 在特定條件下可提升權限並「bypass the namespace isolation」 | 7.8 High[^cve2022][^rh2022] |

CVE-2019-5736 的官方描述指出，runc 到 1.0-rc6 為止（包含 Docker 18.09.2 之前的版本）存在漏洞，攻擊者可以覆寫宿主的 runc 二進位檔，從而取得宿主 root 存取權[^cve2019]。Red Hat 的說明也指出，這是一個「break out from the container to gain root-level access on the host machine」的漏洞[^redhat2019]。由於 runc 是 Docker、containerd、CRI-O 等執行環境共同使用的底層 OCI runtime，這個漏洞影響了整個容器生態系[^cve2019][^redhat2019]。

CVE-2024-21626 的描述則指出，runc 1.1.11 以前的版本因內部 file descriptor 洩漏，攻擊者可以讓新產生的容器行程擁有宿主檔案系統命名空間中的工作目錄，藉此取得宿主檔案系統的存取權，甚至覆寫宿主 binary，造成完整的容器逃脫；runc 1.1.12 才修補此問題[^cve2024]。

CVE-2022-0492 更值得注意，因為它直接涉及 cgroups：Linux 核心的 cgroup v1 `release_agent` 功能在某些情況下可被用來提升權限並繞過 namespace 隔離[^cve2022][^rh2022]。這提醒我們：cgroups 本身是資源控制機制，不是安全隔離機制；如果容器被授予過大權限（例如 `CAP_SYS_ADMIN`）且使用 cgroup v1，連 cgroup 介面都可能成為逃脫路徑[^cve2022][^rh2022]。

### 3.3 特權容器等於幾乎沒有邊界

如果容器以 `--privileged` 執行，前面提到的 capabilities、seccomp、AppArmor、SELinux 幾乎全被關閉，容器還可存取所有宿主裝置[^docker-priv]。Docker 官方文件直接警告，這種容器不是安全沙箱，可以取得宿主 root shell 並控制整個系統[^docker-priv]。

在 Kubernetes 中，Privileged Pod Security Standard 允許特權容器、host namespaces、HostPath volumes、任意 capabilities、Unconfined seccomp 等；官方文件說這種 Pod「is able to bypass typical container isolation mechanisms」[^k8s-pss]。因此，多租戶或不受信任工作負載若使用特權容器，等於把宿主核心直接暴露給租戶。

### 3.4 多租戶與不受信任程式碼

正因為所有容器共用宿主核心，容器不適合當成「對抗惡意多租戶」的唯一邊界。Google 說容器不是強安全邊界[^google]；Red Hat 也提醒，容器化環境中的宿主 OS 是由多個容器共享，應避免單一容器被攻破後連帶影響宿主與其他容器[^redhat-sec]。若需要隔離不受信任的程式碼，通常需要更強的邊界，例如 VM、microVM，或 gVisor 這類使用者空間核心方案[^gvisor][^kata][^firecracker]。

---

## 4. 容器與虛擬機的邊界差異

```mermaid
flowchart LR
    subgraph VM["虛擬機：硬體虛擬化邊界"]
        VA["App A"] --> VK1["Guest OS 與 Kernel A"]
        VB["App B"] --> VK2["Guest OS 與 Kernel B"]
        VK1 --> HYP["Hypervisor"]
        VK2 --> HYP
        HYP --> VHW["硬體"]
    end
    subgraph CT["容器：共用宿主核心"]
        CA["App A"] --> CK["宿主 Linux 核心"]
        CB["App B"] --> CK
        CK --> CHW["硬體"]
    end
```

圖中左側的 VM 邊界由 hypervisor 與硬體虛擬化建立；右側的容器邊界則主要靠 namespaces、cgroups、capabilities、seccomp、LSM 等軟體機制，且所有容器共用宿主核心[^redhat-container][^google]。這也是為什麼容器啟動快、資源 overhead 小，但安全邊界比 VM 弱：它必須依賴宿主核心本身沒有漏洞，且設定不能出錯[^google][^walsh]。

需要強調的是，**「不是強安全邊界」不等於「完全沒有隔離」**。容器仍然提供行程、掛載點、網路、PID、IPC、UTS、user、cgroup、time 等視野隔離，以及資源限制與權限控制；對受信任的內部服務、單一團隊的部署、CI/CD 環境等，這些隔離通常已足夠，如再加上 rootless、非 root 使用者、唯讀根目錄、預設 seccomp/AppArmor、網路政策與即時修補，能大幅降低風險[^docker-sec][^docker-rootless][^docker-seccomp][^docker-apparmor][^k8s-pss]。只是不能把它當成「隔離惡意程式碼」的硬邊界。

---

## 5. 什麼時候需要更強的隔離？

選擇隔離機制應以威脅模型為準：

- **受信任的工作負載、單一租戶、內部服務**：一般容器搭配良好設定（非特權、drop capabilities、seccomp、AppArmor/SELinux、唯讀根目錄、非 root、網路政策）通常可接受；但仍需修補宿主核心與 runtime[^docker-sec][^docker-priv][^docker-seccomp][^docker-apparmor]。
- **不受信任的程式碼、跨租戶多租戶、執行外部提交的映像或 CI job**：應考慮加上硬體虛擬化或使用者空間核心邊界，例如 gVisor、Kata Containers、Firecracker microVM[^gvisor][^kata][^firecracker]。
- **需要執行 `--privileged`、掛載宿主裝置、載入 kernel module、共享 host namespace**：這已經不是一般隔離情境；Docker 官方明確警告 `--privileged` 不是安全沙箱[^docker-priv]，此時應重新設計架構，而不是假設容器會保護宿主。

三種加強隔離的方案比較如下：

| 方案 | 隔離原理 | 關鍵特性 | GitHub Stars（2026-12-25） |
| :--- | :--- | :--- | :--- |
| **gVisor** | 使用者空間應用程式核心（Sentry）攔截系統呼叫；Gofer 代理檔案存取；`runsc` 作為 OCI runtime | 不是 seccomp 過濾器、不是傳統 VM；Sentry 用 Go 撰寫，系統呼叫不直接穿透到宿主核心 | 20,402[^gh-api] |
| **Kata Containers** | 為每個 Pod/容器建立輕量 VM，使用硬體虛擬化（KVM）與專屬 guest 核心 | 在傳統 namespace 容器之上再加一層硬體虛擬化邊界；標語是「The speed of containers, the security of VMs」 | 9,400[^gh-api] |
| **Firecracker** | 以 KVM 建立 microVM，搭配最小化裝置模型、Rust 實作、seccomp 與 jailer | 專為安全多租戶、serverless 與容器型服務設計；啟動快、記憶體 overhead 小 | 38,701[^gh-api] |

gVisor 官方文件說它「provides a strong layer of isolation between running applications and the host operating system」，且 Sentry「does not pass system calls through to the host kernel」[^gvisor]。Kata Containers 則將自己描述為「lightweight Virtual Machines (VMs) that feel and perform like containers, but provide the workload isolation and security advantages of VMs」，並在架構文件中說明它「creates a second layer of isolation on top of traditional namespace-based containers using hardware virtualization」[^kata]。Firecracker 官方則說它是「purpose-built for creating and managing secure, multi-tenant container and function-based services」，其 microVM「combine the security and isolation properties provided by hardware virtualization technology with the speed and flexibility of containers」[^firecracker-site]。

作為對照，一般的 OCI runtime **runc** 是「CLI tool for spawning and running containers according to the OCI specification」[^runc-repo]，它正是前述多個容器逃脫漏洞的所在元件之一；這也說明容器安全必須同時關注 runtime 與宿主核心的修補[^cve2019][^cve2024]。

---

## 6. 結論：那句話該怎麼正確理解？

1. **字面上不精確**：容器不是「只有 cgroups」。cgroups 只負責資源限制與計量；namespaces 才提供視野隔離；capabilities 控制權限；seccomp 過濾系統呼叫；AppArmor/SELinux 提供強制存取控制[^ns][^cgroup2][^cap][^seccomp][^docker-apparmor]。
2. **風險觀念正確**：這些機制主要是資源與視野隔離，不是硬體虛擬化等級的安全邊界；容器與宿主共用核心，核心漏洞或 runtime 漏洞可能導致容器逃脫[^google][^walsh][^cve2019][^cve2024]。
3. **不要誇大成「完全沒有隔離」**：容器仍有實用的隔離與防禦深度，對受信任工作負載通常足夠；但它不應被當成隔離惡意程式的萬能沙箱[^docker-sec][^google]。
4. **實務原則**：不要把容器當成唯一的安全邊界；對不受信任程式碼或多租戶，使用 VM、microVM 或 gVisor 等更強隔離；對一般容器，則嚴格避免 `--privileged`、最小化 capabilities、啟用 seccomp 與 LSM、使用非 root/rootless、持續修補宿主核心與 runtime[^docker-priv][^docker-rootless][^k8s-pss][^gvisor][^kata][^firecracker]。

所以，那句「Container 根本沒有隔離安全性，它只是 cgroups 而已」比較像是資安專家的**誇飾警語**：用來提醒大家「cgroups/namespaces 不等於安全沙箱，容器也不是 VM」。若把它當成字面事實，會忽略 namespaces 等其他機制；但若忽略它背後的警告，則可能把容器當成不該信任的安全邊界，這才是真正的危險。

---

[^ns]: Linux man-pages project. (2026-02-08). *namespaces(7)*. https://man7.org/linux/man-pages/man7/namespaces.7.html
[^cgroup2]: Heo, T. (2015-10). *Control Group v2*. The Linux Kernel documentation. https://docs.kernel.org/admin-guide/cgroup-v2.html
[^cap]: Linux man-pages project. (2026). *capabilities(7)*. https://man7.org/linux/man-pages/man7/capabilities.7.html
[^seccomp]: The Linux Kernel documentation. (n.d.). *Seccomp BPF (SECure COMPuting with filters)*. Retrieved 2026-12-25, from https://www.kernel.org/doc/html/latest/userspace-api/seccomp_filter.html
[^docker-sec]: Docker Inc. (n.d.). *Docker Engine security*. Retrieved 2026-12-25, from https://docs.docker.com/engine/security/security/
[^docker-seccomp]: Docker Inc. (n.d.). *Seccomp security profiles for Docker*. Retrieved 2026-12-25, from https://docs.docker.com/engine/security/seccomp/
[^docker-apparmor]: Docker Inc. (n.d.). *AppArmor security profiles for Docker*. Retrieved 2026-12-25, from https://docs.docker.com/engine/security/apparmor/
[^docker-rootless]: Docker Inc. (n.d.). *Rootless mode*. Retrieved 2026-12-25, from https://docs.docker.com/engine/security/rootless/
[^docker-priv]: Docker Inc. (n.d.). *docker container run*. Retrieved 2026-12-25, from https://docs.docker.com/reference/cli/docker/container/run/
[^k8s-pss]: Kubernetes. (2026-10-06). *Pod Security Standards*. https://kubernetes.io/docs/concepts/security/pod-security-standards/
[^google]: Kaczorowski, M. (2018-03-30). *Exploring container security: An overview*. Google Cloud Blog. https://cloud.google.com/blog/products/gcp/exploring-container-security-an-overview
[^aqua]: Tweedie-Yates, S. (2021-07-15). *Container isolation: Is a container a security boundary?*. Aqua Security. https://www.aquasec.com/blog/container-isolation/
[^walsh]: Walsh, D. J. (2014-07). *Are Docker containers really secure?*. Opensource.com. https://opensource.com/business/14/7/docker-security-selinux （文章頁面未明載日期；依 URL 路徑與文中提及 DockerCon 2014 推估為 2014-07）
[^nist]: Souppaya, M., Morello, J., & Scarfone, K. (2017-09). *Application container security guide* (NIST Special Publication 800-190). National Institute of Standards and Technology. https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-190.pdf
[^cve2019]: National Vulnerability Database. (2019-02-11). *CVE-2019-5736 detail*. https://nvd.nist.gov/vuln/detail/CVE-2019-5736
[^redhat2019]: Red Hat. (2019-02-11). *CVE-2019-5736*. https://access.redhat.com/security/cve/cve-2019-5736
[^cve2024]: National Vulnerability Database. (2024-01-31). *CVE-2024-21626 detail*. https://nvd.nist.gov/vuln/detail/CVE-2024-21626
[^cve2022]: National Vulnerability Database. (2022-03-03). *CVE-2022-0492 detail*. https://nvd.nist.gov/vuln/detail/CVE-2022-0492
[^rh2022]: Red Hat. (2022). *CVE-2022-0492*. https://access.redhat.com/security/cve/cve-2022-0492
[^redhat-container]: Red Hat. (2026-02-10). *What is a Linux container?*. https://www.redhat.com/en/topics/containers/whats-a-linux-container
[^redhat-sec]: Red Hat. (2023-04-13). *What is container security?*. https://www.redhat.com/en/topics/security/container-security
[^gvisor]: gVisor. (n.d.). *What is gVisor?*. Retrieved 2026-12-25, from https://gvisor.dev/docs/
[^gvisor-sec]: gVisor. (n.d.). *Security model*. Retrieved 2026-12-25, from https://gvisor.dev/docs/architecture_guide/security/
[^kata]: Kata Containers. (n.d.). *Architecture*. GitHub. Retrieved 2026-12-25, from https://github.com/kata-containers/kata-containers/blob/main/docs/design/architecture/README.md
[^kata-repo]: Kata Containers. (n.d.). *kata-containers* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/kata-containers/kata-containers
[^firecracker]: Firecracker. (n.d.). *Firecracker design*. GitHub. Retrieved 2026-12-25, from https://github.com/firecracker-microvm/firecracker/blob/main/docs/design.md
[^firecracker-site]: Firecracker. (n.d.). *Firecracker*. Retrieved 2026-12-25, from https://firecracker-microvm.github.io/
[^runc-repo]: opencontainers. (n.d.). *runc* [Computer software]. GitHub. Retrieved 2026-12-25, from https://github.com/opencontainers/runc
[^gh-api]: GitHub. (n.d.). *Repository metadata for gVisor, Kata Containers, Firecracker, and runc* [Data set]. Retrieved 2026-12-25, from https://api.github.com/repos/google/gvisor; https://api.github.com/repos/kata-containers/kata-containers; https://api.github.com/repos/firecracker-microvm/firecracker; https://api.github.com/repos/opencontainers/runc
