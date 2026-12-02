# 安裝 SnowyOwl（Windows / macOS）

請在目前專案目錄實際完成以下步驟。已符合要求的項目直接沿用。
使用正體中文回報關鍵輸出；不要顯示帳密或刪除既有檔案。遇到錯誤先診斷並修復，再繼續。

## 1. Python 與虛擬環境

需要 Python 3.10～3.13。

- 已有 `.venv`：確認 Python 版本及 `python -m pip --version` 都正常。
- 沒有 `.venv`：檢查本機 Python，選最高支援版本執行 `-m venv .venv`。
- 沒有支援版本：Windows 用 winget 安裝 `Python.Python.3.13`；macOS 已有 Homebrew 則安裝 `python@3.13`，否則使用 python.org 官方安裝程式。
- 既有 `.venv` 版本不符或損壞：先詢問如何保留舊環境，不直接覆寫。

Windows PowerShell：

```powershell
py -0p
py -3.13 -m venv .venv
& '.venv/Scripts/python.exe' --version
& '.venv/Scripts/python.exe' -m pip --version
```

macOS（將 `python3.13` 換成實際找到的支援版本）：

```sh
python3.13 -m venv .venv
./.venv/bin/python --version
./.venv/bin/python -m pip --version
```

若建立環境失敗，但 `.venv` 的 Python 可執行，先用它執行：

```text
python -m ensurepip --upgrade --default-pip
```

若仍失敗，依完整錯誤修復。必要時從 `https://bootstrap.pypa.io/get-pip.py` 下載官方腳本，用 `.venv` 的 Python 執行，再確認 pip 可用。不要只因 `.venv` 存在就跳過，也不要僅憑中文亂碼判斷失敗原因。

以下 `python` 一律使用 `.venv` 內的執行檔：
Windows 為 `.venv/Scripts/python.exe`；macOS 為 `.venv/bin/python`。

## 2. 安裝套件

依序執行，確認成功才繼續：

```text
python -m pip install --upgrade pip
python -m pip show snowyowl
```

若有舊套件 `snowyowl`，先移除：

```text
python -m pip uninstall -y snowyowl
```

再安裝及驗證：

```text
python -m pip install --upgrade SnowyOwlStrategy python-dotenv
python -m pip show SnowyOwlStrategy
python -c "import snowyowl; print(snowyowl.__file__)"
```

## 3. 帳密

檢查專案根目錄 `.env`。已有值就沿用，缺少的欄位才補上，不顯示內容：

```dotenv
SNOWYOWL_PERSON_ID=
SNOWYOWL_PERSON_PWD=
SNOWYOWL_LOGIN_TYPE=account
```

確認 `.gitignore` 有 `.env`。帳密空白時，請使用者在本機填寫；可先完成下一步及準備腳本，填好後才登入。

## 4. 官方文件

下載到專案根目錄；已有檔案先備份，再更新：

- `https://snowyowlstrategy.github.io/llms.txt` → `llms.txt`
- `https://snowyowlstrategy.github.io/llms-full.txt` → `llms-full.txt`

確認下載成功。讀取 `llms.txt`，用三到五行說明 Data、MSMP、bt 的用途，以及查事實、組選股條件、驗規則各用哪個。完整文件只搜尋需要的段落。

## 5. 登入與價量資料測試

建立 `scripts/test_login.py`；若已有不同內容，先備份。腳本需：

1. 從專案根目錄 `.env` 讀取帳密，以 `account` 登入；欄位空白就停止並提醒填寫。
2. 印出可用命名空間，不輸出整個 `api` 物件。
3. 依官方文件的 `日K/技術指標/價量資料-單檔股票多個區間` 呼叫方式，查詢 2330 近兩週資料；參數及回傳格式以文件為準。
4. 確認資料非空並印出結果，作為登入與資料權限驗證。

在專案根目錄執行。

Windows PowerShell：

```powershell
$env:PYTHONIOENCODING = 'utf-8'
& '.venv/Scripts/python.exe' -u 'scripts/test_login.py'
```

macOS：

```sh
PYTHONIOENCODING=utf-8 ./.venv/bin/python -u scripts/test_login.py
```

首次登入會下載 MSMP 快取，約 3～5 分鐘，放到背景等待完成。

- `4011 帳號或密碼錯誤`：請使用者在本機修正帳密。
- `PermissionError: 權限不足`：請使用者聯絡星系開通。
- `INFO - Fetching table`：正常查詢日誌。
- 其他錯誤：依官方文件診斷修正，不輸出整個 `api` 物件。

完成後回報 Python、套件版本及驗證結果，貼上「日K/技術指標/價量資料-單檔股票多個區間」的實際查詢結果。

