# 讓 Docker Compose 容器取得獨立 IP：macvlan 網路完整指南

## 摘要

本報告探討如何讓運行於 Docker Compose 的容器擁有獨立的 IP 位址（甚至獨立的 MAC 位址），使其在**上游路由器／DHCP 伺服器的視角**中，看起來像是一台直接接在實體網路上的獨立裝置，而非隱藏於主機 NAT 之後的附屬程序。核心解法是 Docker 的 **macvlan** 網路驅動；本報告同時涵蓋純靜態 IPAM 配置、以第三方外掛取得真實 DHCP 租約、以及 **ipvlan** 的對照方案，並整理主機與容器無法直接通訊的限制與其繞道方法。

---

## 1. 問題定義與背景

Docker 預設的 `bridge` 網路會在容器與外界之間做 NAT（網路位址轉譯）。容器拿到的是一個私有位址（例如 `172.17.0.x`），對外一律以主機的 IP 與 MAC 出現，因此上游的路由器、DHCP 伺服器與交換器**看不到容器本身**。若要讓容器在第二層（L2）與第三層（L3）都像是獨立裝置，就必須繞過 NAT 與主機的網路命名空間。

Docker 提供兩種用於此目的的驅動：**macvlan** 與 **ipvlan**[^docker-networking]。兩者皆能讓容器直接接上實體網路區段，但差異在於 MAC 位址的處理方式，這會直接影響上游設備是否「認得」容器。

| 特性 | macvlan | ipvlan (L2) |
|---|---|---|
| 每個容器獨立 MAC | 是 | 否（共用母介面 MAC） |
| 上游設備視角 | 每容器為獨立裝置 | 僅 IP 不同、MAC 相同 |
| 交換器 MAC 表壓力 | 高（每容器一筆） | 低 |
| 需要混雜模式（promiscuous） | 是 | 否 |

macvlan 為每個容器的虛擬網路介面指派一個**唯一的 MAC 位址**，使其「看起來像是直接連接到實體網路的實體網路介面」[^macvlan-docs]。這正是本報告要達成的「上游 DHCP 眼中獨立於主機」之目標。

---

## 2. 環境需求與前置條件

在動手前必須確認以下條件，否則 macvlan 會靜默失效（封包送得出去、回不來）：

- **僅限 Linux 主機**：macvlan 不支援 Docker Desktop for macOS／Windows，也不支援 Windows 上的 Docker Engine[^macvlan-docs]。
- **核心版本 ≥ 3.9**（建議 4.0 以上）[^macvlan-docs]。
- **不支援 rootless 模式**[^macvlan-docs]。
- **網路設備需支援混雜模式**：一個實體介面可被指派多個 MAC 位址[^macvlan-docs]。
- **不適用於多數雲端業者**：雲端 hypervisor 通常會過濾來源 MAC 與 vNIC 不符的封包，導致 macvlan 在 AWS、GCP、Azure 等環境失效[^oneuptime-assign]。

> **重要限制**：macvlan 在**無線介面（wlan0）上通常無法運作**。這是 802.11 協定的本質限制——無線基地台（AP）以 MAC 位址追蹤關聯（association），不會轉送來自未關聯之次要 MAC 的訊框[^cni-macvlan]。若主機僅有 Wi-Fi，實務上應改用有線網卡，或改用其他的網路策略。

---

## 3. 方案一：macvlan + 靜態 IPAM（不需額外軟體）

### 3.1 CLI 建立網路

最基本的建立語法如下，其中 `parent` 必須指向主機的**實體**網路介面（例如 `eth0`、`enp3s0`）[^macvlan-docs]：

```bash
docker network create -d macvlan \
  --subnet=192.168.1.0/24 \
  --gateway=192.168.1.1 \
  -o parent=eth0 \
  my-macvlan-net
```

| 參數 | 用途 |
|---|---|
| `-d macvlan` | 使用 macvlan 網路驅動 |
| `--subnet` | 與實體 LAN 相符的 CIDR 網段 |
| `--gateway` | 實體 LAN 的路由器／閘道位址 |
| `-o parent=eth0` | 承載流量的實體主機介面 |
| `--ip-range` | 限制容器配發範圍（子網段） |
| `--aux-address` | 保留特定 IP 不被 Docker IPAM 配發 |

### 3.2 帶 IP 範圍與保留位址的進階語法

為避免與上游 DHCP 伺服器的配發池衝突，實務上應以 `--ip-range` 限縮 Docker 的配發範圍，並以 `--aux-address` 排除已使用的位址[^macvlan-docs]：

```bash
docker network create -d macvlan \
  --subnet=192.168.32.0/24 \
  --ip-range=192.168.32.128/25 \
  --gateway=192.168.32.254 \
  --aux-address="my-router=192.168.32.129" \
  -o parent=eth0 \
  macnet32
```

### 3.3 802.1Q Trunk（VLAN）模式

若在 `parent` 介面名稱後加上點與 VLAN ID（例如 `eth0.50`），Docker 會自動建立 VLAN 子介面，並以 802.1Q 標籤傳送流量[^macvlan-docs][^macvlan-compose]：

```bash
docker network create -d macvlan \
  --subnet=192.168.50.0/24 \
  --gateway=192.168.50.1 \
  -o parent=eth0.50 \
  macvlan50
```

此模式下，鏈路上的每一跳都必須正確設定：路由器需有對應的 VLAN 介面、交換器連接埠需設為允許該 VLAN 的 trunk 埠、主機的 VLAN 子介面需為 up 狀態。任一環節設定錯誤都會造成容器「看似運行、實則不可達」[^oneuptime-assign]。

---

## 4. 方案二：Docker Compose 完整配置

### 4.1 對應關係

Compose 的 YAML 與 CLI 參數一一對應[^compose-networks]：

| CLI（`docker network create`） | Compose YAML 等價寫法 |
|---|---|
| `-d macvlan` | `driver: macvlan` |
| `-o parent=eth0` | `driver_opts: { parent: eth0 }` |
| `-o macvlan_mode=bridge` | `driver_opts: { macvlan_mode: bridge }` |
| `--subnet=192.168.50.0/24` | `ipam.config[0].subnet` |
| `--ip-range=192.168.50.128/25` | `ipam.config[0].ip_range` |
| `--gateway=192.168.50.1` | `ipam.config[0].gateway` |
| `--aux-address="router=192.168.50.1"` | `ipam.config[0].aux_addresses: { router: 192.168.50.1 }` |

`ipam` 物件支援的子欄位包括 `driver`、`config`（陣列）與 `options`（鍵值對應）；每個 `config` 元素則可含 `subnet`、`ip_range`、`gateway`、`aux_addresses`[^compose-networks]。

### 4.2 完整 `docker-compose.yml` 範例

以下範例讓 `web` 服務取得固定的靜態位址，`db` 服務則由 Docker 從配發池動態取得位址[^compose-networks][^compose-container-spec]：

```yaml
services:
  web:
    image: nginx:alpine
    container_name: nginx-macvlan
    networks:
      macvlan_net:
        ipv4_address: "192.168.50.10"
        mac_address: "02:00:00:00:01:f1"
    # 不需要 ports：容器已直接位於實體網路上

  db:
    image: postgres:16
    container_name: postgres-macvlan
    environment:
      POSTGRES_PASSWORD: examplepass
    networks:
      macvlan_net:

networks:
  macvlan_net:
    driver: macvlan
    driver_opts:
      parent: eth0
      macvlan_mode: bridge
    ipam:
      driver: default
      config:
        - subnet: "192.168.50.0/24"
          ip_range: "192.168.50.128/25"
          gateway: "192.168.50.1"
          aux_addresses:
            existing_router: "192.168.50.1"
            dhcp_server: "192.168.50.2"
```

### 4.3 靜態 IP 的關鍵規則

在服務的 `networks` 區塊中指定 `ipv4_address` 時，**必須使用雜湊（物件）語法而非陣列語法**。此外，上層 `networks` 的 `ipam.config` **必須包含涵蓋該靜態位址的 `subnet`**，否則 Compose 會直接報錯[^compose-container-spec]。

```yaml
services:
  myservice:
    networks:
      macvlan_net:
        ipv4_address: "192.168.50.10"
```

### 4.4 固定 MAC 位址以避免上游裝置清單膨脹

Docker Engine 28.0 之後預設會**隨機化容器 MAC 位址**，這會使上游路由器在每次重建容器時視為一台「新裝置」，累積大量過期的 DHCP 用戶端清單[^oneuptime-assign]。建議以 `networks.<name>.mac_address` 釘選固定 MAC：

```yaml
services:
  pihole:
    networks:
      lan:
        ipv4_address: 192.168.1.225
        mac_address: "02:00:00:00:01:f1"
```

此欄位在 Compose 容器規格中有正式文件支援，用以設定服務容器連接該特定網路時所使用的 MAC 位址[^compose-container-spec]。建議使用區域管理（locally administered）的單播位址（開頭為 `02:`）。

---

## 5. 方案三：讓容器取得「真實」DHCP 租約

上述方案皆由 **Docker 內建的 IPAM** 配發位址，只是「碰巧」與 LAN 同網段，並非真正向上游 DHCP 伺服器索取租約。若需求是**讓容器的 IP 由上游路由器／DHCP 伺服器實際配發**（真正的 DHCP DORA 交換），Docker 官方目前**沒有**內建支援。

### 5.1 Docker 內建 `dhcp` IPAM 驅動的歷史（已廢棄）

約在 2015 至 2016 年間，曾有開發者在 libnetwork 分支中實作過 `dhcp` IPAM 驅動，其設計意圖是讓 Docker 的位址管理整合既有的 DHCP 策略[^nerdalert-gist]。當時的用法預期如下：

```bash
docker network create -d macvlan \
  --ipam-driver=dhcp \
  -o parent=eth0 \
  --ipam-opt dhcp_interface=eth0 mcv0
```

然而，此驅動**從未被合併進上游 Docker**，需要自行編譯包含修補的 Docker 引擎二進位檔才能使用。在現行任何官方 Docker 版本中，嘗試使用都會得到 `plugin "dhcp" not found` 的錯誤，該分支早已停止維護[^nerdalert-gist]。

### 5.2 第三方外掛：docker-net-dhcp

目前社群實務上多改用第三方**網路驅動外掛** `docker-net-dhcp`。這類外掛實作 Docker 的網路驅動介面，在容器啟動時於容器的網路命名空間內執行真正的 DHCP 用戶端（或以自有 Go 引擎執行 DORA 交換），再把取得的租約回報給 Docker[^claymore][^devplayer0]。

有兩個主要版本，差異如下：

| 專案 | 類型 | macvlan 支援 | IPv6 | 狀態 | GitHub 星星 |
|---|---|---|---|---|---|
| `devplayer0/docker-net-dhcp` | 網路驅動外掛 | 否（僅 bridge） | 基本 | 2024-02 起停止更新 | 239 |
| `claymore666/docker-net-dhcp` | 網路驅動外掛 | 是 | 完整（DHCPv6 + SLAAC） | 活躍維護中（v2.8.0，2026-12） | 19 |

原版 `devplayer0/docker-net-dhcp` 是此類外掛的開創者，僅支援 bridge 模式，且自 2024 年 2 月起已無程式碼更新[^devplayer0]。其後繼者 `claymore666/docker-net-dhcp` 自 2.0 版起改用自有的 Go DHCP 引擎（`dhcp-golib`），**原生支援 bridge、macvlan 與 ipvlan 三種模式**，並處理租約續期、rebind、NAK 與到期[^claymore]。由於星星數偏低（19），此專案屬於利基型工具，採用前應自行評估維護風險。

### 5.3 使用 claymore666/docker-net-dhcp 的步驟

```bash
# 一次性狀態目錄
sudo mkdir -p /var/lib/net-dhcp

# 安裝外掛（amd64）
docker plugin install ghcr.io/claymore666/docker-net-dhcp:v2.8.1

# 建立使用該外掛的 macvlan 網路
docker network create -d ghcr.io/claymore666/docker-net-dhcp:v2.8.1 \
  --ipam-driver null -o mode=macvlan -o parent=eth0 lan-dhcp

# 啟動容器，取得來自路由器的真實 DHCP 租約
docker run --rm -ti --network lan-dhcp alpine ip address show
```

`--ipam-driver null` 是**必要**參數，用以阻止 Docker 另行配發靜態位址而造成衝突[^claymore]。

### 5.4 Compose 整合

外掛本身可先以 CLI 建立，再於 Compose 中以外部網路引用[^claymore]：

```yaml
services:
  app:
    image: nginx
    networks: [lan-dhcp]

networks:
  lan-dhcp:
    external: true
```

或者直接在 Compose 中定義[^claymore]：

```yaml
services:
  app:
    image: nginx
    networks:
      - lan-dhcp

networks:
  lan-dhcp:
    driver: ghcr.io/claymore666/docker-net-dhcp:v2.8.1
    driver_opts:
      mode: macvlan
      parent: eth0
    ipam:
      driver: null
```

外掛會維持容器身分（相同 MAC 對應相同租約），並支援 VLAN 標籤（`-o vlan=10`）、MTU 設定、macvlan_mode 選擇，以及 APIPA／link-local 回退（`-o link_local_fallback=true`）[^claymore]。

> **注意**：另有一個純 IPAM 驅動外掛 `ZhiSanA/docker-dhcp-ipam-plugin`，可搭配標準 macvlan 驅動使用，但目前為極早期專案（0 星星），測試有限，不建議在正式環境採用[^zhisana]。

---

## 6. 主機與容器無法直接通訊的限制

### 6.1 限制本身

這是一個**Linux 核心層級**的限制，不是 Docker 的錯誤：連接到 macvlan 網路的容器**無法與主機直接通訊**[^macvlan-docs]。主機無法觸及容器的 macvlan 位址，容器也無法觸及主機（除非經由實體 LAN「繞一圈」，也就是出去到路由器再回來）。

值得注意的是，**ipvlan L2 有完全相同的限制**。Docker 文件明確指出，容器無法 ping 到底層主機介面，因為 Linux 為了額外的隔離性而刻意過濾了這些流量[^ipvlan-docs]。

### 6.2 繞道方法一：雙網路（bridge + macvlan）

讓容器同時連接 bridge 網路（供主機通訊）與 macvlan 網路（供 LAN 可見性）[^macvlan-docs]：

```yaml
services:
  app:
    image: nginx
    networks:
      - internal
      - macvlan_net

networks:
  internal:
    driver: bridge
  macvlan_net:
    driver: macvlan
    driver_opts:
      parent: eth0
    ipam:
      config:
        - subnet: "192.168.1.0/24"
          gateway: "192.168.1.1"
```

### 6.3 繞道方法二：在主機上建立 macvlan shim 介面

在主機上額外建立一個 macvlan 介面，與容器共用同一 parent 與子網段，藉此讓主機取得一個可路由到容器的位址[^macvlan-docs][^venishjoe]：

```bash
sudo ip link add link eth0 name macvlan-shim type macvlan mode bridge
sudo ip addr add 192.168.1.219/32 dev macvlan-shim
sudo ip link set macvlan-shim up
sudo ip route add 192.168.1.192/27 dev macvlan-shim
```

---

## 7. 網路拓樸示意

```mermaid
graph TB
    subgraph LAN["實體 LAN 192.168.1.0/24"]
        Router["路由器 / 上游 DHCP 伺服器<br/>192.168.1.1"]
        Switch["交換器<br/>（需支援混雜模式）"]
    end

    subgraph Host["Docker 主機（Linux）"]
        Eth0["實體網卡 eth0<br/>192.168.1.10<br/>MAC: AA:AA:AA:AA:AA:AA"]
        Shim["macvlan-shim<br/>192.168.1.219<br/>（可選：繞道用）"]
        subgraph Containers["macvlan 容器"]
            C1["容器 web<br/>192.168.1.225<br/>MAC: 02:00:00:00:01:F1"]
            C2["容器 db<br/>192.168.1.226<br/>MAC: 02:00:00:00:01:F2"]
        end
    end

    Router --- Switch
    Switch --- Eth0
    Eth0 -. macvlan .-> C1
    Eth0 -. macvlan .-> C2
    Eth0 -. shim .-> Shim
    Router -. ARP 表中可見 3 筆獨立 MAC .-> C1
    Router -. ARP 表中可見 3 筆獨立 MAC .-> C2

    style Router fill:#f9f,stroke:#333
    style C1 fill:#bbf,stroke:#333
    style C2 fill:#bbf,stroke:#333
```

上游路由器與交換器會在 ARP／MAC 表中看到**多個獨立項目**（主機的 MAC 加上每個容器的 MAC），全部對應到同一個實體連接埠[^oneuptime-assign]。

---

## 8. 與上游 DHCP 共存的最佳實踐

Docker 的 IPAM **並不知道**路由器 DHCP 伺服器的配發狀態。若建立 macvlan 網路時只給 `--subnet` 而未給 `--ip-range`，Docker 可能配發到路由器也在發放的位址，造成**重複 IP 衝突**[^oneuptime-assign]。

Docker 官方對此提出警告：可能因位址耗盡或「VLAN 擴散」（網路中出現不當大量的唯一 MAC 位址）而**無意間降低網路效能**[^macvlan-docs]。

建議遵循以下原則：

1. **為容器保留專屬 IP 範圍**，並從路由器 DHCP 池中排除。例如：路由器 DHCP 池為 `192.168.1.10`–`192.168.1.199`，容器保留 `192.168.1.220`–`192.168.1.254`。
2. **使用 `--ip-range`（Compose 的 `ip_range`）限縮 Docker 配發器**：
   ```bash
   docker network create -d macvlan \
     --subnet=192.168.1.0/24 \
     --gateway=192.168.1.1 \
     --ip-range=192.168.1.224/28 \
     -o parent=eth0 \
     lan-containers
   ```
   這會把 Docker 限制在 `.224`–`.239` 之間配發，而非整個 /24。
3. **以 `--aux-address` 排除已知位址**（路由器、靜態裝置、shim 介面）：
   ```bash
   --aux-address="router=192.168.1.1" \
   --aux-address="shim=192.168.1.223"
   ```
4. **為需要穩定位址的容器釘選靜態 IP**（`ipv4_address`）與固定 MAC（`mac_address`）。
5. **確認 IPAM 的 `gateway` 設定**：自 Docker Engine 29.0 起，macvlan／ipvlan L2 網路若未在 IPAM 指定閘道，將**不會有預設閘道**，容器僅能觸及 LAN 而無法連上網際網路[^oneuptime-assign]。
6. **監控 ARP 與 DHCP 表**：重建容器產生的過期項目會累積，釘選 MAC 可避免此類擾動。

### 8.1 上游是否會看到並登記容器的 MAC？

**會**。每個 macvlan 容器都會產生帶有獨立 MAC 位址（通常以 `02:` 開頭）的虛擬網路介面。當容器發出 ARP 請求或 DHCP Discover 封包時，上游路由器與交換器會學習到該容器的 MAC，並將其與配發的 IP 建立關聯[^oneuptime-assign]。

從交換器角度來看，該實體連接埠現在承載多個 MAC 位址的流量。這需要交換器支援「混雜模式」——即單一實體介面可被指派多個 MAC 位址[^macvlan-docs]。

**失敗的典型徵狀**是不對稱可達性：容器能送出封包（交換器在出口看到來源 MAC），但回覆永遠回不來（交換器不會轉送針對該容器 MAC 的 ARP 回應）。這常見於啟用了連接埠安全（port security）的受管交換器，或雲端 VM 環境[^oneuptime-assign]。

---

## 9. 方案比較總表

| 特性 | macvlan | ipvlan L2 | ipvlan L3 | 預設 bridge |
|---|---|---|---|---|
| 每容器獨立 MAC | 是 | 否（共用母介面） | 否 | 否 |
| 可自 LAN 直接觸及 | 是 | 是 | 僅路由 | 否（需埠映射） |
| 需要混雜模式 | 是 | 否 | 否 | 否 |
| 可在 Wi-Fi（wlan0）運作 | 否 | 否 | 否 | 是 |
| 可在雲端 VM 運作 | 通常不行 | 通常可以 | 可以 | 是 |
| 主機對容器通訊 | 預設不行 | 預設不行 | 可以（路由） | 可以 |
| 需與 DHCP 池協調 | 關鍵 | 關鍵 | 較不關鍵 | 不需 |
| 可省略 parent 介面 | 否（必須指定） | 是（建立 dummy，成為隔離網路） | 是 | 不適用 |

ipvlan 的核心設計動機，正是為了解決某些交換器「每個連接埠僅允許一個 MAC」的政策，以及避免 NIC 進入混雜模式而導致的效能降級[^kernel-ipvlan]。Linux 核心文件明確指出，若你的使用情境符合以下任一條件，就應該選擇 ipvlan：主機所連接的外部交換器／路由器設有「每埠僅允許一個 MAC」的政策；或是在 master 上建立的虛擬裝置數量將超出 MAC 容量，而 NIC 進入混雜模式後效能降級是你所關切的問題[^kernel-ipvlan]。

**選擇建議**：
- 若需要每個容器擁有**真正唯一的 MAC**（例如依 MAC 的授權、防火牆規則、或裝置模擬），選 **macvlan**。
- 若網路**限制每埠僅一個 MAC**，或有大量容器而不希望耗盡上游交換器的 MAC 表，選 **ipvlan L2**。

---

## 10. 結論

要在 Docker Compose 中讓容器取得獨立 IP、並讓上游 DHCP 視其為獨立裝置，**macvlan** 是最直接的路徑。若僅需容器位於實體網段、可透過 IPAM 靜態配發位址，只需在 Compose 的 `networks` 中使用 `driver: macvlan` 加上 `driver_opts.parent` 與 `ipam.config` 即可，無需任何額外軟體。若需求是取得**真正來自上游 DHCP 伺服器的租約**，則須採用第三方外掛（目前以 `claymore666/docker-net-dhcp` 為活躍選擇），並以 `--ipam-driver null` 避免衝突。

無論採用何種方案，都必須留意三項關鍵限制：（1）macvlan 與 ipvlan L2 皆**無法與主機直接通訊**，需以雙網路或 shim 介面繞道；（2）macvlan **不適用於無線介面與多數雲端環境**；（3）必須以 `ip_range`、`aux_address` 與固定 MAC **主動協調與上游 DHCP 伺服器的配發範圍**，否則將產生重複 IP 衝突與 MAC 表膨脹。

---

## 參考文獻

[^docker-networking]: Docker Inc. (n.d.). *Networking overview*. Docker Documentation. Retrieved 2026-11-12, from https://docs.docker.com/network/

[^macvlan-docs]: Docker Inc. (n.d.). *Macvlan network driver*. Docker Documentation. Retrieved 2026-11-12, from https://docs.docker.com/engine/network/drivers/macvlan/

[^ipvlan-docs]: Docker Inc. (n.d.). *IPvlan network driver*. Docker Documentation. Retrieved 2026-11-12, from https://docs.docker.com/engine/network/drivers/ipvlan/

[^compose-networks]: Docker Inc. (n.d.). *Networks*. Compose file reference. Retrieved 2026-11-12, from https://docs.docker.com/reference/compose-file/networks/

[^compose-container-spec]: Docker Inc. (n.d.). *Container specification*. Compose file reference. Retrieved 2026-11-12, from https://docs.docker.com/reference/compose-file/container-spec/

[^macvlan-compose]: Docker Inc. (n.d.). *Docker macvlan network in Compose*. Retrieved 2026-11-12, from https://dockerhomelab.com/posts/docker-macvlan-network-compose/

[^oneuptime-assign]: OneUptime. (2026, March 20). *Assign IPv4 LAN addresses to Docker containers with macvlan*. Retrieved 2026-11-12, from https://oneuptime.com/blog/post/2026-03-20-assign-ipv4-lan-docker-containers-macvlan/view

[^venishjoe]: Venish Joe. (n.d.). *Docker macvlan host communication shim*. Retrieved 2026-11-12, from https://venishjoe.net/posts/docker-macvlan-host-communication-shim/

[^cni-macvlan]: CNI. (n.d.). *Macvlan plugin*. CNI Plugins Documentation. Retrieved 2026-11-12, from https://www.cni.dev/plugins/current/main/macvlan/

[^kernel-ipvlan]: The Linux Kernel Organization. (n.d.). *IPvlan*. Linux Kernel Documentation. Retrieved 2026-11-12, from https://docs.kernel.org/networking/ipvlan.html

[^nerdalert-gist]: Salisbury, B. (n.d.). *Docker libnetwork DHCP IPAM driver* [Gist]. GitHub. Retrieved 2026-11-12, from https://gist.github.com/nerdalert/3d2b891d41e0fa8d688c

[^devplayer0]: devplayer0. (n.d.). *docker-net-dhcp* [Computer software]. GitHub. Retrieved 2026-11-12, from https://github.com/devplayer0/docker-net-dhcp

[^claymore]: claymore666. (2026). *docker-net-dhcp* (Version 2.8.0) [Computer software]. GitHub. Retrieved 2026-11-12, from https://github.com/claymore666/docker-net-dhcp

[^zhisana]: ZhiSanA. (n.d.). *docker-dhcp-ipam-plugin* [Computer software]. GitHub. Retrieved 2026-11-12, from https://github.com/ZhiSanA/docker-dhcp-ipam-plugin
