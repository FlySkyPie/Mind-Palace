# OverlayFS 入門：Hello World 環境建置指南

## 摘要

OverlayFS 是 Linux 核心內建的「聯合掛載 (union mount)」檔案系統，能把多個底層目錄疊合成單一 Directory 檢視[^what]。本報告提供一份最小可用的「Hello World」建置流程：從了解 `lowerdir`、`upperdir`、`workdir`、`merged` 四個角色開始，逐步建立目錄、掛載、觀察 copy-up (寫入時複製) 與 whiteout (白化) 行為，最後卸載清理。所有步驟在 Ubuntu 22.04/24.04 或 Debian 11/12 上皆可直接執行，無需額外安裝套件。

---

## 一、OverlayFS 是什麼

OverlayFS 是一種聯合掛載檔案系統實作，它把多個不同的底層掛載點合併成單一目錄結構，該結構包含來自所有來源的檔案與子目錄[^what]。最常見的應用是把一個可讀寫的分割區疊在一個唯讀分割區之上，例如 LiveCD、寫入次數受限的 IoT 裝置，以及容器系統 (如 Docker)[^what]。

OverlayFS 由 Miklos Szeredi 開發，最初的 RFC 修補集 (patchset) 於 2010 年提交；它於 2014 年被合併進 Linux 核心主線，核心版本為 3.18，並在 4.0 版獲得進一步改良，以滿足 Docker 的 overlay2 儲存驅動需求[^wiki]。這意味著目前所有主流 Linux 發行版的核心都已內建支援，**不需要安裝任何套件**[^bael]。

與其他聯合檔案系統實作不同，OverlayFS 在檔案被開啟之後，所有操作都直接指向底層的檔案系統 (lower 或 upper)，這簡化了實作並帶來接近原生效能的表現[^what]。

---

## 二、四個核心角色

OverlayFS 運作在「目錄樹」之上 (它們不必是各自獨立的檔案系統)。以下四個目錄是理解與操作的關鍵[^what]：

| 角色 | 說明 |
|------|------|
| `lowerdir` | 基底、唯讀的目錄樹。可以用冒號 (`:`) 分隔多層，左邊為最上層、右邊為最底層。 |
| `upperdir` | 可寫的最上層。所有修改 (新增、刪除、編輯) 都寫入這裡。 |
| `workdir` | OverlayFS 內部使用的空目錄，**必須與 `upperdir` 位於同一個檔案系統**，用於在層與層之間切換檔案時的暫存準備。 |
| `merged` | 掛載點，也就是呈現給使用者的合併檢視。 |

下圖說明各層與合併檢視的關係：

```mermaid
graph TD
    M["merged<br/>(合併檢視, 使用者看到的)"]
    U["upperdir<br/>(可讀寫, 修改存放處)"]
    L1["lowerdir1 (上層)"]
    L2["lowerdir2 (中層)"]
    L3["lowerdir3 (下層)"]
    W["workdir<br/>(內部暫存, 與 upperdir 同檔案系統)"]

    M --> U
    M --> L1
    L1 --> L2
    L2 --> L3
    U -.原子 rename 暫存.-> W
```

### 為什麼 `workdir` 必須與 `upperdir` 同檔案系統

核心文件明確指出：「`workdir` 必須是與 `upperdir` 同一個檔案系統上的目錄」[^what]。原因是 `workdir` 在 copy-up 過程中作為暫存區：OverlayFS 先在 `workdir` 建立新檔案，再以原子性的 `rename(2)` 系統呼叫把它移入 `upperdir`。由於 `rename` 只有在同一個檔案系統內才具原子性，若兩者位於不同檔案系統，該操作會退化為「複製 + 刪除」，破壞原子性保證[^arch]。

---

## 三、掛載語法

標準掛載指令如下[^what]：

```bash
mount -t overlay overlay \
  -o lowerdir=/lower,upperdir=/upper,workdir=/work \
  /merged
```

- `-t overlay`：指定檔案系統類型為 overlay
- 緊接的第一個 `overlay`：裝置名稱 (這是虛擬檔案系統，名稱可任意，慣例上用 `overlay`)
- `-o lowerdir=...`：唯讀基底層
- `-o upperdir=...`：修改存放層
- `-o workdir=...`：內部暫存目錄
- 最後的參數：掛載點 (`merged`)

### 唯讀掛載

當省略 `upperdir=` 與 `workdir=` 時，OverlayFS 會自動以**唯讀**方式掛載[^what]：

```bash
mount -t overlay overlay -olowerdir=/lower1:/lower2:/lower3 /merged
```

此範例中 `lower1` 為最上層、`lower2` 為中層、`lower3` 為最底層，層疊方向是由最右邊往左堆疊[^what]。唯讀模式下不需要 `upper` 與 `work` 目錄[^arch]。

### `/etc/fstab` 寫法

若要開機後仍需保留設定，可寫入 `/etc/fstab`[^arch]：

```
overlay /merged overlay noauto,x-systemd.automount,lowerdir=/lower,upperdir=/upper,workdir=/work 0 0
```

其中 `noauto` 與 `x-systemd.automount` 是必要的，用來避免 systemd 因為掛載失敗而在開機時卡住[^arch]。

---

## 四、Hello World 實作步驟

以下流程以 `/tmp` 為工作區，可完整觀察 OverlayFS 的核心行為。前提為具備 `sudo` 權限，且核心版本高於 3.18 (Ubuntu 22.04/24.04、Debian 11/12 皆符合)[^wiki]。

### 步驟 1：建立目錄結構

```bash
mkdir -p /tmp/overlay-demo/{lower,upper,work,merged}

echo "Hello from the LOWER layer!" > /tmp/overlay-demo/lower/hello.txt
echo "I am a READ-ONLY file in lower" > /tmp/overlay-demo/lower/readme.txt
```

此時目錄樹如下：

```
/tmp/overlay-demo/
├── lower/
│   ├── hello.txt     ← "Hello from the LOWER layer!"
│   └── readme.txt    ← "I am a READ-ONLY file in lower"
├── upper/            ← 空，將存放所有變更
├── work/             ← 空，內部暫存
└── merged/           ← 空，掛載點
```

### 步驟 2：掛載

```bash
sudo mount -t overlay overlay \
  -o lowerdir=/tmp/overlay-demo/lower,upperdir=/tmp/overlay-demo/upper,workdir=/tmp/overlay-demo/work \
  /tmp/overlay-demo/merged
```

### 步驟 3：觀察合併檢視

```bash
ls -l /tmp/overlay-demo/merged
cat /tmp/overlay-demo/merged/hello.txt
# 輸出: Hello from the LOWER layer!
```

`merged/` 中會同時出現 lower 層的兩個檔案。

### 步驟 4：寫入新檔案

```bash
echo "I was written to the OVERLAY!" | sudo tee /tmp/overlay-demo/merged/newfile.txt
ls /tmp/overlay-demo/upper/
```

`newfile.txt` 只會出現在 `upper/` 與 `merged/`，`lower/` 完全不受影響。

### 步驟 5：修改既有檔案 (copy-up / 寫入時複製)

當一個位於 lower 層的檔案被開啟以進行寫入時，OverlayFS 會先把該檔案 (含擁有者、權限、mtime、擴充屬性等中介資料) 複製到 `upperdir`，之後所有操作都直接作用於 upper 的副本，這個過程稱為 **copy-up**[^what]。

```bash
echo "Appended via overlay!" | sudo tee -a /tmp/overlay-demo/merged/hello.txt

cat /tmp/overlay-demo/merged/hello.txt
# 輸出:
#   Hello from the LOWER layer!
#   Appended via overlay!

cat /tmp/overlay-demo/lower/hello.txt
# 輸出仍是: Hello from the LOWER layer!  ← 原始 lower 檔案不變
```

### 步驟 6：刪除 lower 層檔案 (whiteout)

由於 lower 層是唯讀的，無法真正刪除其中的檔案。OverlayFS 改在 upper 層放置一個 **whiteout** 來遮蓋它。核心文件的定義是：「whiteout 被建立為一個裝置編號為 0/0 的字元裝置，或是一個帶有擴充屬性 `trusted.overlay.whiteout` 的零大小一般檔案。」當 whiteout 出現在合併目錄的 upper 層時，lower 層中任何同名項目都會被忽略，且 whiteout 自身也會被隱藏[^what]。

```bash
sudo rm /tmp/overlay-demo/merged/readme.txt
ls -l /tmp/overlay-demo/upper/
# 會看到一個 'c---------' 字元裝置 (0/0) 標記著 whiteout
ls /tmp/overlay-demo/lower/
# readme.txt 仍然存在於 lower
```

### 步驟 7：驗證掛載狀態

```bash
mount | grep overlay
```

應可看到類似下列輸出：

```
overlay on /tmp/overlay-demo/merged type overlay (rw,relatime,lowerdir=/tmp/overlay-demo/lower,upperdir=/tmp/overlay-demo/upper,workdir=/tmp/overlay-demo/work)
```

### 步驟 8：卸載與清理

```bash
sudo umount /tmp/overlay-demo/merged
rm -rf /tmp/overlay-demo
```

卸載後，`merged/` 會恢復為空目錄，而 `lower/` 與 `upper/` 各自保有原有內容。

---

## 五、行為觀察總表

| 動作 | 你執行的操作 | 你觀察到的結果 |
|------|-------------|---------------|
| 掛載前 | 列出 `merged/` | 空目錄 |
| 掛載後 | 列出 `merged/` | lower 層的檔案出現 (合併) |
| 寫入新檔 | `echo ... > merged/newfile.txt` | 出現在 `merged/` 與 `upper/`，**不**出現在 `lower/` |
| 編輯 lower 檔 | `echo ... >> merged/hello.txt` | `merged/` 內容改變；`lower/` 原檔**不變**；副本落在 `upper/` (copy-up) |
| 刪除 lower 檔 | `rm merged/readme.txt` | 從 `merged/` 消失；`upper/` 出現 whiteout；`lower/` 仍保有該檔 |
| 卸載 | `umount merged/` | `merged/` 恢復為空；`lower/`、`upper/` 內容保留 |

---

## 六、進階概念：Opaque Directory (不透明目錄)

當一個目錄同時存在於 lower 與 upper 層時，OverlayFS 預設會**合併**兩者內容。若要完全遮蔽 lower 層的同名目錄 (即不進行合併)，可在 upper 目錄上設定擴充屬性，使其成為「不透明目錄」[^what]：

```bash
setfattr -n "trusted.overlay.opaque" -v "y" <upper-dir>
```

核心文件的說明是：「目錄可透過設定擴充屬性 `trusted.overlay.opaque` 為 `y` 來變成不透明。當 upper 檔案系統包含一個不透明目錄時，lower 檔案系統中任何同名目錄都會被忽略。」此外，若合併目錄中含有帶 `trusted.overlay.whiteout` 擴充屬性的一般檔案，應額外把該合併目錄本身的 `trusted.overlay.opaque` 設為 `x`，以避免在 `readdir` 時逐一檢查所有項目的額外開銷[^what]。

---

## 七、已知限制 (非標準行為)

核心文件指出，目前的 OverlayFS 大致上可作為一個符合 POSIX 的檔案系統，但仍有下列情況未被處理[^what]：

1. **atime 不更新**：POSIX 要求讀取時更新 `st_atime`，但當檔案位於 lower 層時目前不會更新。
2. **MAP_SHARED 對應不反映後續變更**：若 lower 層的檔案以唯讀開啟後再以 `MAP_SHARED` 記憶體對應，之後對檔案的變更不會反映到記憶體對應中。
3. **執行中的檔案未擋寫入**：若 lower 層的檔案正在被執行，對它開啟寫入或截斷時不會像一般檔案系統那樣回傳 `ETXTBSY` 錯誤。

此外，核心文件也警告：「在 OverlayFS 掛載期間，不允許對底層檔案系統做變更。若底層檔案系統被改變，overlay 的行為未定義，雖然不會導致崩潰或死鎖。」[^what]

---

## 八、關鍵規則速記

1. `workdir` 必須是與 `upperdir` 同一個檔案系統上的**空目錄**[^arch]。
2. `lowerdir` 可為唯讀；這也是最常見的使用情境[^arch]。
3. 多個 lower 目錄可用冒號分隔 (`lowerdir=/dir1:/dir2:/dir3`)，**最右邊為最底層**，層疊方向由右往左[^what]。
4. 省略 `upperdir` 與 `workdir` 即為唯讀掛載[^what]。
5. `overlay` 核心模組會在掛載指令下達時自動載入，無需手動 `modprobe`[^arch]。

---

## 參考文獻

[^what]: Kernel.org. (n.d.). *Overlay Filesystem*. Retrieved 2026-12-12, from https://www.kernel.org/doc/html/latest/filesystems/overlayfs.html

[^wiki]: Wikipedia contributors. (n.d.). *OverlayFS*. Retrieved 2026-12-12, from https://en.wikipedia.org/wiki/OverlayFS

[^arch]: ArchWiki contributors. (n.d.). *Overlay filesystem*. Retrieved 2026-12-12, from https://wiki.archlinux.org/title/Overlay_filesystem

[^bael]: Baeldung. (n.d.). *How to Use OverlayFS?* Retrieved 2026-12-12, from https://www.baeldung.com/linux/overlayfs-usage
