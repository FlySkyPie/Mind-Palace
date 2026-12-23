# Docker 巢狀掛載：母資料夾可寫、子資料夾唯讀的可行性

## 結論

**可以。** Docker 允許同時把母資料夾掛載為可讀寫（read-write），再把母資料夾底下的子資料夾單獨掛載為唯讀（read-only）；容器內對子資料夾的寫入會被拒絕，而母資料夾其他位置仍可寫入。這個結果不依賴命令列參數的排列順序，因為 Docker 在建立容器掛載前會先把所有掛載點依「目的路徑深度」排序，確保母路徑先掛載、子路徑後掛載，子掛載因此能覆蓋在母掛載之上[^sort][^issue19120]。

但需注意幾項實務限制：若母掛載本身是唯讀的，在它底下再掛載子路徑可能因為無法建立掛載點而失敗[^issue39587]；此外，在母掛載底下建立子掛載點時，該掛載點目錄可能被建在**宿主機**的母目錄裡[^issue26051]，常見的 `node_modules` 匿名卷模式就會遇到這種現象[^issue38564]。

## 實際用法

### CLI

```bash
docker run --rm \
  -v /home/user/project:/app:rw \
  -v /home/user/project/config:/app/config:ro \
  alpine:latest
```

### 以 `--mount` 指定

```bash
docker run --rm \
  --mount type=bind,source=/home/user/project,target=/app \
  --mount type=bind,source=/home/user/project/config,target=/app/config,readonly \
  alpine:latest
```

`readonly`（或 `ro`）是 Docker 官方文件列出的唯讀選項；`-v` 與 `--mount` 都支援[^docs-bind]。

### Docker Compose（長語法）

```yaml
services:
  app:
    image: myapp
    volumes:
      - type: bind
        source: ./project
        target: /app
        read_only: false
      - type: bind
        source: ./project/config
        target: /app/config
        read_only: true
```

Compose 的長語法以 `read_only: true` 表達唯讀綁定掛載；官方文件提供了相同形式的範例[^docs-compose]。

## 為什麼可行：Docker 的掛載排序機制

Docker Engine 在 moby 專案的 `daemon/container/mounts.go` 中提供 `SortMounts`，依目的路徑的「路徑分隔符數量」由少到多排序；同一深度的掛載再依字典序排列，以確保結果穩定。原始碼註解明確指出 `/etc` 必須先於 `/etc/resolv.conf` 掛載[^sort]。

`SortMounts` 在 `daemon/volumes_unix.go` 的 `setupMounts` 與 `daemon/oci_linux.go` 的 `withMounts` 中被呼叫，因此 bind mount、volume、tmpfs 等所有掛載類型會一起排序[^sort][^issue19120]。早期維護者也在 issue 中說明 Docker 依路徑順序掛載，讓巢狀掛載能依正確順序套用[^issue19120]。

```mermaid
flowchart TD
    A["解析所有掛載設定"] --> B["依目的路徑深度排序（母路徑在前）"]
    B --> C["先掛載 /app（rw）"]
    C --> D["再掛載 /app/config（ro）"]
    D --> E["容器內：/app 可寫；/app/config 唯讀"]
```

由於子路徑是另一個獨立的掛載系統呼叫，子掛載的唯讀旗標不會被母掛載的可寫設定覆蓋；Linux 掛載語意上後掛載的掛載點會疊在先前掛載之上。這也意味著即使命令列先把 `/app/config:ro` 寫在前面，Docker 重新排序後仍會先套用母掛載[^sort][^issue19120]。

## 注意事項與邊界情況

1. **母掛載唯讀時，子掛載可能失敗**：若先以唯讀方式掛載 `/root/testing`，再嘗試把宿主機檔案掛載到 `/root/testing/test2.txt` 或 `/root/testing/subdir/test.txt`，OCI runtime 會嘗試在唯讀檔案系統中建立目標檔案或父目錄，因而回報 `read-only file system` 錯誤；目錄形式的子掛載則可成功[^issue39587]。因此「母可寫、子唯讀」是較穩妥的組合；若母層也需唯讀，需另行評估。
2. **掛載點目錄會留在宿主機**：在已綁定掛載的母目錄底下建立子掛載點時，該空目錄會被建立在宿主機對應的母目錄中。例如把 `/tmp/foo` 掛到 `/foo`、再把 `/tmp/bar` 掛到 `/foo/bar`，宿主機 `/tmp/foo` 會出現空目錄 `bar`[^issue26051]。這也是 Docker Compose 常見的 `/opt/app/node_modules` 匿名卷模式會在宿主機建立 `node_modules` 目錄的原因[^issue38564]。
3. **遞迴唯讀（recursive read-only）是另一個選項**：若需求是「整個母掛載連同其下所有子掛載都唯讀」，Docker 的 `--mount` 提供 `bind-recursive` 選項；唯讀掛載預設會盡力把子掛載也設為唯讀，但需要 Linux kernel 5.12 以上，且此選項不支援 `-v`／`--volume` 語法[^docs-bind]。這與本文「母可寫、指定子目錄唯讀」是不同層次的設定，不應混淆。
4. **工具相容性**：Docker 本身長年支援巢狀掛載，但其他容器執行環境未必支援同樣的掛載疊加行為；若使用非 Docker 的相容執行環境，需個別驗證[^apple1890]。

## 參考文獻

[^sort]: Moby. (n.d.). *daemon/container/mounts.go* [Source code]. GitHub. Retrieved 2026-12-23, from https://github.com/moby/moby/blob/master/daemon/container/mounts.go

[^issue19120]: cpuguy83. (2016-01-06). *Comment on "Volume mounts should be sorted by length" [Issue #19120]*. GitHub. https://github.com/moby/moby/issues/19120#issuecomment-169330570

[^docs-bind]: Docker. (n.d.). *Bind mounts*. Docker Docs. Retrieved 2026-12-23, from https://docs.docker.com/engine/storage/bind-mounts/

[^docs-compose]: Docker. (n.d.). *Services top-level element: volumes*. Docker Docs. Retrieved 2026-12-23, from https://docs.docker.com/reference/compose-file/services/

[^issue26051]: jordanlewis. (2016-08-26). *Nested bind mounts create empty directory on the host [Issue #26051]*. GitHub. https://github.com/moby/moby/issues/26051

[^issue38564]: thaJeztah. (2021-07-22). *Comment on "Mounting subdirectories of a host volume as named or anonymous volumes still mounts them as host volumes [Issue #38564]"*. GitHub. https://github.com/moby/moby/issues/38564#issuecomment-885250470

[^issue39587]: achimnol. (2019-07-21). *Bind-mounting with subdirectories inside read-only mounted volume gives unexpected error [Issue #39587]*. GitHub. https://github.com/moby/moby/issues/39587

[^apple1890]: apple. (2026-07-04). *Nested bind mounts [Issue #1890]*. GitHub. https://github.com/apple/container/issues/1890
