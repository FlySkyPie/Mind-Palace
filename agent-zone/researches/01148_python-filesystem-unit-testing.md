# Python 檔案系統讀寫功能的單元測試方法研究

## 摘要

本報告探討在 Python 中為檔案系統讀寫功能撰寫單元測試的實務方法，涵蓋四種主流策略：使用 pytest 內建 `tmp_path` 建立真實暫存目錄、以 `monkeypatch` 控制環境與工作目錄、透過 `unittest.mock` 模擬 `open()`／`pathlib` 呼叫，以及使用 `pyfakefs` 建立記憶體內的假檔案系統。報告並比較各策略的適用情境、整理常見陷阱（競態條件、權限、編碼與換行、符號連結、清理與跨平台路徑），最後提出選擇建議。

---

## 1. 問題背景與策略光譜

檔案系統讀寫程式碼的測試難點在於：它依賴外部狀態（磁碟、權限、路徑分隔符、作業系統行為），若直接操作真實檔案，測試可能互相污染、殘留檔案或在不同平台上失敗。實務上可依「隔離程度」將測試策略排列成光譜[^spectrum]：

- **真實檔案系統**：使用 pytest 的 `tmp_path` 或標準庫 `tempfile`，執行真實 I/O，最接近正式環境。
- **部分模擬**：以 `monkeypatch` 改寫環境變數、工作目錄，或針對個別函式做 patch。
- **完全模擬**：以 `unittest.mock` 的 `mock_open` 取代 `open()`，或使用 `pyfakefs` 提供整座假檔案系統。

選擇時的核心原則是：**優先測試行為而非實作細節**，能用真實暫存目錄驗證的邏輯，通常比層層 mock 更穩定[^tmp_path]。

---

## 2. 方法一：pytest `tmp_path`（真實檔案系統）

### 2.1 基本用法

pytest 內建的 `tmp_path` fixture 會為每個測試函式建立一個唯一的暫存目錄，並回傳 `pathlib.Path` 物件；目錄路徑位於系統暫存區下，格式類似 `{temproot}/pytest-of-{user}/pytest-{num}/{testname}/`[^tmp_path]。

```python
CONTENT = "content"

def test_create_file(tmp_path):
    d = tmp_path / "sub"
    d.mkdir()
    p = d / "hello.txt"
    p.write_text(CONTENT, encoding="utf-8")
    assert p.read_text(encoding="utf-8") == CONTENT
    assert len(list(tmp_path.iterdir())) == 1
```

此範例直接展示檔案寫入與讀回驗證，且每個測試都取得乾淨目錄[^tmp_path]。

### 2.2 共享昂貴的測試資料：`tmp_path_factory`

若多個測試需要共用一份耗時產生的檔案，可改用 session 範圍的 `tmp_path_factory`，並在 `conftest.py` 定義 fixture[^tmp_path]：

```python
import pytest

@pytest.fixture(scope="session")
def image_file(tmp_path_factory):
    img = compute_expensive_image()
    fn = tmp_path_factory.mktemp("data") / "img.png"
    img.save(fn)
    return fn
```

`TempPathFactory` 提供 `mktemp(basename, numbered=True)` 與 `getbasetemp()` 兩個方法[^tmp_path]。

### 2.3 清理與保留策略

`tmp_path` 預設**不會**在測試結束後立即刪除目錄，而是保留最近 3 次 session 的目錄；可透過 `pytest.ini`／`pyproject.toml` 設定 `tmp_path_retention_count` 與 `tmp_path_retention_policy`（`all`、`failed`、`none`）調整保留行為[^tmp_path_retention]。若以 `--basetemp` 指定基礎目錄，pytest 會在每次執行前直接清空該目錄，須謹慎使用[^tmp_path]。

### 2.4 標準庫替代方案：`tempfile`

若不使用 pytest，標準庫 `tempfile.TemporaryDirectory` 可作為 context manager 使用，離開區塊時自動清理；Python 3.10 起支援 `ignore_cleanup_errors`，3.12 起支援 `delete` 參數[^tempfile]。應避免使用 `tempfile.mktemp`，因其在名稱產生與實際建立檔案之間存在競態窗口，官方文件明確標示其可能造成安全漏洞[^tempfile]。

---

## 3. 方法二：`monkeypatch` 控制環境與工作目錄

pytest 的 `monkeypatch` fixture 可在測試期間安全地改寫環境變數、工作目錄與屬性，並在測試結束後自動還原[^monkeypatch]。

### 3.1 切換工作目錄

當受測程式使用相對路徑時，可先切換到 `tmp_path` 再執行[^monkeypatch]：

```python
def test_relative_path(tmp_path, monkeypatch):
    monkeypatch.chdir(tmp_path)
    # 受測程式在此以相對路徑讀寫
```

### 3.2 設定環境變數

```python
def test_config_via_env(monkeypatch, tmp_path):
    monkeypatch.setenv("APP_DATA_DIR", str(tmp_path))
    monkeypatch.setenv("PATH", "/my/bin", prepend=os.pathsep)
    monkeypatch.delenv("USER", raising=False)
```

`setenv` 支援 `prepend` 參數以特定分隔符附加在既有值之前；`delenv` 則可在變數不存在時以 `raising=False` 避免例外[^monkeypatch]。

### 3.3 屬性改寫與 `context()`

`monkeypatch.setattr(obj, name, value)` 可改寫物件屬性，亦支援以點號字串指定匯入路徑，例如 `monkeypatch.setattr("os.getcwd", lambda: "/")`[^monkeypatch]。若只需在局部區塊內生效，可使用 `monkeypatch.context()`[^monkeypatch]：

```python
def test_partial(monkeypatch):
    with monkeypatch.context() as m:
        m.setattr(functools, "partial", 3)
        assert functools.partial == 3
    # 離開區塊後自動還原
```

**重要原則**：patch 的目標應是「受測程式查詢該名稱的位置」，而非該名稱的定義位置。若受測模組使用 `from os import getcwd`，應 patch `mymodule.getcwd`，而非 `os.getcwd`[^monkeypatch]。

---

## 4. 方法三：`unittest.mock` 模擬檔案呼叫

標準庫 `unittest.mock` 適合在不允許真實 I/O 或需模擬錯誤路徑（如 `PermissionError`、`FileNotFoundError`）時使用[^unittest_mock]。

### 4.1 `mock_open`

`mock_open(mock=None, read_data='')` 會建立一個可作為 context manager 的 mock，用以取代 `open()`。`read_data` 會由 `.read()`、`.readline()`、`.readlines()` 回傳；Python 3.8 起亦支援迭代檔案物件[^unittest_mock]。

```python
from unittest.mock import patch, mock_open

def test_read_config():
    fake = "key=value\n"
    with patch("pathlib.Path.open", mock_open(read_data=fake)):
        # 受測程式透過 Path.open() 讀取
        ...
```

`mock_open` 亦會記錄完整呼叫序列，例如 `call('foo', 'w')`、`call().write('some stuff')` 等，可用於驗證寫入行為[^unittest_mock]。

### 4.2 何時不要 patch `builtins.open`

pytest 官方明確警告：**不建議 patch `open`、`compile` 等內建函式**，因為可能破壞 pytest 自身的內部運作。若確實需要，建議改用 `tmp_path` 搭配真實檔案，或將程式重構為接受 file-like 物件；並可使用 `monkeypatch.context()` 限制 patch 的作用範圍[^monkeypatch]。

此外，`pathlib.Path.open` 內部會委派至 `io.open`，因此 patch `builtins.open` 未必能攔截 `Path.open()` 的呼叫，這也是官方較推薦真實暫存檔測試的原因之一[^monkeypatch]。

### 4.3 `side_effect` 與 `spec`

`side_effect` 可為例外、可呼叫物件或可迭代序列，用以模擬多次呼叫的不同結果或錯誤[^unittest_mock]：

```python
mock_exists.side_effect = [True, False, FileNotFoundError]
```

為避免 mock 與真實 API 漂移，建議使用 `spec`、`spec_set` 或 `autospec=True`，讓 mock 在呼叫不存在的方法或參數不符時直接報錯[^unittest_mock]。

---

## 5. 方法四：`pyfakefs`（記憶體假檔案系統）

### 5.1 專案概況

`pyfakefs` 是一個在記憶體中實作假檔案系統的套件，會自動 monkey-patch `os`、`os.path`、`pathlib`、`shutil`、`io`、`open()` 等標準檔案系統模組，使受測程式無需修改即可在虛擬檔案系統上執行[^pyfakefs_repo][^pyfakefs_docs]。該專案最初由 Google 的 Mike Bland 於 2006 年開發，現由 pytest-dev 維護；截至 2027-01-01，GitHub 星標約 760 顆，最新版本為 6.3.2（2026-11-03 發布），支援 CPython 3.10+ 與 PyPy3，涵蓋 Linux、Windows、macOS[^pyfakefs_repo][^pyfakefs_pypi]。

### 5.2 與 pytest 整合

`pyfakefs` 提供 `fs` fixture，每個測試開始時都有一座乾淨的空檔案系統[^pyfakefs_docs]：

```python
import os

def test_fakefs(fs):
    fs.create_file("/var/data/xx1.txt", contents="hello")
    assert os.path.exists("/var/data/xx1.txt")
```

另有 `fs_class`、`fs_module`、`fs_session` 等不同 scope 的 fixture[^pyfakefs_docs]。

### 5.3 與 unittest 整合

```python
import os
from pyfakefs.fake_filesystem_unittest import TestCase

class ExampleTestCase(TestCase):
    def setUp(self):
        self.setUpPyfakefs()

    def test_create_file(self):
        file_path = "/test/file.txt"
        self.assertFalse(os.path.exists(file_path))
        self.fs.create_file(file_path)
        self.assertTrue(os.path.exists(file_path))
```

也可使用 `Patcher` context manager 或 `@patchfs` 裝飾器[^pyfakefs_docs]。

### 5.4 進階能力與限制

`pyfakefs` 支援將真實檔案映射進假檔案系統（`add_real_file`）、設定檔案系統容量、暫停／恢復 patch、跨作業系統模擬（`fs.os = OSType.WINDOWS`）、符號連結（`create_symlink`）以及非 root 使用者模擬（`allow_root_user=False`）[^pyfakefs_docs][^pyfakefs_convenience]。

其主要限制包括：無法攔截透過 C 函式庫存取檔案的行為（如部分 `pandas`、`numpy`、`sqlite3`、`Pillow` 操作）、多執行緒下不保證正確、與 `unittest.mock.patch` 併用時可能衝突、不支援 `behave`，且僅測試於 CPython 與 PyPy3[^pyfakefs_docs][^pyfakefs_troubleshoot]。

---

## 6. 策略比較

| 策略 | 隔離程度 | 速度 | 適用情境 | 主要限制 |
| :--- | :--- | :--- | :--- | :--- |
| `tmp_path` | 真實檔案系統 | 中 | 整合測試、需真實 OS 行為、C 函式庫 I/O | 會寫入磁碟、需清理設定 |
| `monkeypatch` | 部分模擬 | 快 | 環境變數、工作目錄、單一屬性改寫 | 需注意 patch 目標位置 |
| `unittest.mock` | 完全模擬 | 快 | 錯誤路徑、無法觸及真實檔案時 | 易與實作耦合、patch 內建函式有風險 |
| `pyfakefs` | 完全模擬（記憶體） | 快 | 純單元測試、跨 OS 模擬、權限與容量模擬 | 不支援 C 層 I/O、多執行緒不保證 |

上表彙整自各來源文件的適用性說明[^tmp_path][^monkeypatch][^unittest_mock][^pyfakefs_docs][^pyfakefs_troubleshoot]。

---

## 7. 常見陷阱與注意事項

### 7.1 競態條件（TOCTOU）

不應先檢查檔案是否存在再開啟，因為在檢查與使用之間存在競態窗口；正確做法是直接嘗試開啟並捕捉例外[^tempfile]。此外，多個 pytest 程序同時執行時，`tmp_path` 可能在不同程序間發生路徑碰撞，pytest 官方 issue #11790 記錄了此問題，建議為每個並行執行設定獨立的 `basetemp`（`pytest-xdist` 會自動處理）[^tmp_path_issue]。

### 7.2 權限

在 Docker 容器中以 root 身分執行測試時，`pyfakefs` 預設會模擬 root 行為，可能讓權限測試在容器內通過、卻在真實非 root 環境失敗；應以 `allow_root_user=False` 停用[^pyfakefs_customize]。Windows 上 `chmod` 行為受限，`pyfakefs` 提供 `force_unix_mode=True` 以模擬 POSIX 權限[^pyfakefs_convenience]。

### 7.3 編碼與換行

文字模式預設會進行換行轉換（`\n` 與 `\r\n` 依平台互轉），若以位元組逐位比較，可能在跨平台測試失敗。建議在測試與正式程式碼中一律顯式指定 `encoding="utf-8"`，並在需要精確控制時使用 `newline=''` 或二進位模式[^tmp_path]。

### 7.4 符號連結

POSIX 上可用 `Path.symlink_to()` 建立連結，但 Windows 可能需要系統管理員權限或開發者模式。`pyfakefs` 支援 `create_symlink()`，惟注意其參數順序與 `os.symlink()` 相反；另在 Windows 上 `os.path.realpath` 解析符號連結存在已知問題（issue #1296）[^pyfakefs_convenience][^pyfakefs_issue_1296]。清理暫存目錄時亦須留意符號連結可能導致刪除樹狀目錄外的檔案[^tempfile]。

### 7.5 清理與狀態外洩

`tmp_path` 預設保留最近數次 session 的目錄，長期執行可能累積磁碟用量，可調整保留策略[^tmp_path_retention]。`pyfakefs` 雖無磁碟殘留，但若使用 `fs_module`、`fs_session` 等共享 scope，狀態會延續至後續測試；此外大量檔案會佔用真實記憶體，建議善用 `create_file` 的 `st_size` 選項或呼叫 `gc.collect()`[^pyfakefs_troubleshoot]。

### 7.6 跨平台路徑

應使用 `pathlib` 的 `/` 運算子與 `.joinpath()` 組合路徑，避免字串拼接，以確保 Windows 與 POSIX 皆正確。`pyfakefs` 可設定 `fs.os = OSType.WINDOWS` 在 Linux 上模擬 Windows 路徑行為，但僅模擬不依賴底層 OS 功能的部分[^pyfakefs_convenience]。

---

## 8. 建議流程

```mermaid
flowchart TD
    A[開始：要測試檔案讀寫功能] --> B{程式碼是否呼叫 C 函式庫<br/>或需真實 OS 行為？}
    B -- 是 --> C[使用 tmp_path 真實暫存目錄]
    B -- 否 --> D{是否需要模擬<br/>其他 OS、權限或容量？}
    D -- 是 --> E[使用 pyfakefs]
    D -- 否 --> F{只需要驗證<br/>單一錯誤路徑？}
    F -- 是 --> G[使用 monkeypatch 或 unittest.mock]
    F -- 否 --> C
    C --> H[以 encoding=utf-8 顯式讀寫<br/>並於測試後驗證內容]
    E --> H
    G --> H
```

實務建議如下：

1. **預設首選 `tmp_path`**：結構單純、貼近真實 I/O，且 pytest 官方文件即以它作為檔案測試範例[^tmp_path]。
2. **需要極致隔離或跨 OS 模擬時採用 `pyfakefs`**，但先確認受測程式未透過 C 函式庫存取檔案[^pyfakefs_troubleshoot]。
3. **只在必要時使用 mock**，並避免 patch `builtins.open`[^monkeypatch]。
4. **所有文字讀寫都顯式指定編碼**，並以 `pathlib` 處理路徑[^tmp_path]。

---

## 參考文獻

[^spectrum]: 本節策略分類為本報告綜合各工具文件後之整理，詳見後續各節引用。

[^tmp_path]: pytest-dev. (n.d.). *How to use temporary directories and files in tests*. pytest documentation. Retrieved 2027-01-01, from https://docs.pytest.org/en/stable/how-to/tmp_path.html

[^tmp_path_retention]: pytest-dev. (n.d.). *tmp_path_retention_count and tmp_path_retention_policy*. pytest API reference. Retrieved 2027-01-01, from https://docs.pytest.org/en/stable/reference/reference.html#tmp-path-retention-policy

[^monkeypatch]: pytest-dev. (n.d.). *How to monkeypatch/mock modules and environments*. pytest documentation. Retrieved 2027-01-01, from https://docs.pytest.org/en/stable/how-to/monkeypatch.html

[^tempfile]: Python Software Foundation. (n.d.). *tempfile — Generate temporary files and directories*. Python documentation. Retrieved 2027-01-01, from https://docs.python.org/3/library/tempfile.html

[^unittest_mock]: Python Software Foundation. (n.d.). *unittest.mock — mock object library*. Python documentation. Retrieved 2027-01-01, from https://docs.python.org/3/library/unittest.mock.html

[^pyfakefs_repo]: pytest-dev. (n.d.). *pyfakefs* [Computer software]. GitHub. Retrieved 2027-01-01, from https://github.com/pytest-dev/pyfakefs

[^pyfakefs_pypi]: pytest-dev. (2026-11-03). *pyfakefs* (Version 6.3.2) [Computer software]. PyPI. https://pypi.org/project/pyfakefs/

[^pyfakefs_docs]: pytest-dev. (n.d.). *pyfakefs documentation*. Retrieved 2027-01-01, from https://pytest-pyfakefs.readthedocs.io/en/stable/

[^pyfakefs_convenience]: pytest-dev. (n.d.). *Convenience methods*. pyfakefs documentation. Retrieved 2027-01-01, from https://pytest-pyfakefs.readthedocs.io/en/latest/convenience.html

[^pyfakefs_troubleshoot]: pytest-dev. (n.d.). *Troubleshooting*. pyfakefs documentation. Retrieved 2027-01-01, from https://pytest-pyfakefs.readthedocs.io/en/latest/troubleshooting.html

[^pyfakefs_customize]: pytest-dev. (n.d.). *Customizing patching*. pyfakefs documentation. Retrieved 2027-01-01, from https://pytest-pyfakefs.readthedocs.io/en/latest/customize.html

[^tmp_path_issue]: pytest-dev. (2024-01). *tmp_path concurrent invocation documentation gap* (Issue #11790). GitHub. Retrieved 2027-01-01, from https://github.com/pytest-dev/pytest/issues/11790

[^pyfakefs_issue_1296]: pytest-dev. (n.d.). *os.path.realpath symlink resolution on Windows* (Issue #1296). GitHub. Retrieved 2027-01-01, from https://github.com/pytest-dev/pyfakefs/issues/1296
