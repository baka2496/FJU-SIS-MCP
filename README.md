# FJU-SIS-MCP（輔仁大學學生資訊平台 CLI ＆ MCP Server）

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero_(標準函式庫)-10B981)
![MCP](https://img.shields.io/badge/MCP-12_Tools-F59E0B)
![Platform](https://img.shields.io/badge/Platform-Windows_%7C_Linux_%7C_macOS-64748B)

> **讓終端機指令或 AI 助理直接存取輔仁大學學生資訊平台（[sis.fju.edu.tw](https://sis.fju.edu.tw/#/)）：查成績、看排名、下載官方 PDF 成績單與在學證明、查開課，還能安全建立請假草稿。**

![FJU-SIS-MCP 功能總覽](docs/overview.png)

## 為什麼做這個專案？

每次要查歷年成績、下載數位在學證明或確認全校通識開課，都要重新登入網頁層層點選。這個工具只用 **Python 標準函式庫（零第三方相依套件）** 封裝好常用流程，同時提供終端機指令（`fjusis`）與標準 **stdio MCP Server**（`fjusis serve`），可無縫接進 [hermes-academic-workflow](https://github.com/baka2496/hermes-academic-workflow) 等 AI 助理。

```mermaid
flowchart LR
    U["終端機使用者 / AI 助理"] -->|"fjusis CLI / MCP stdio"| S["FJU-SIS-MCP
(零外部套件 Python)"]
    S <-->|"僅存權杖、不存密碼"| C["系統認證管理員
Windows Credential Manager / 0600"]
    S <-->|"HTTPS API"| FJU["輔大校務資訊平台
sis.fju.edu.tw"]
    FJU -->|"PDF 檔案驗證 (%PDF-)"| PDF["數位成績單 / 在學證明"]
    S -.->|"只建草稿、不自動送出"| H["本人網頁確認送出假單"]
```

## 功能

- **登入管理**：使用輔大 LDAP 帳號登入，取得 `auth_token` 與 `refresh_token` 後存入系統認證管理員，**不保存明文密碼**；權杖到期時自動續期。
- **歷年成績查詢**：查詢所有學期或指定學年度／學期的各科成績與學分。
- **學期排名與平均**：查詢各學期平均成績、班級排名與系／年級排名。
- **官方數位成績單 PDF 下載**：列出所有可下載學期，並直接下載官方數位成績單 PDF（支援含排名／不含排名版本，自動檢查 `%PDF-` 檔案標頭）。
- **官方數位在學證明 PDF 下載**：下載中文版或英文版數位在學證明 PDF。
- **當學期註冊狀況與開課／通識查詢**：查詢註冊檢核狀態、全校開課與通識課程。
- **請假系統（查詢、統計與安全草稿）**：查詢請假紀錄與各科請假節數統計，並可建立請假草稿（支援上傳證明檔案，上限 2MB）；**預設只建草稿、絕不自動正式送出**，正式送出需由本人確認（於網頁按送出或執行 `fjusis leave confirm <編號> --yes`）。
- **MCP Server**：內建 stdio JSON-RPC 2.0 MCP Server（`fjusis serve`），可供 AI 代理直接呼叫。

## 安裝

需要 Python 3.10+：

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e .
```

## 登入與安全性

- **Windows**：權杖僅儲存在 Windows Credential Manager（`FJU-SIS-MCP/session`），不寫入明文檔案或設定檔。
- **Linux / macOS**：儲存在 `~/.config/fju-sis/session.json`（權限 `0600`）。
- 本工具不接受 `--password` 命令列參數，避免密碼殘留在終端機歷史紀錄。

```powershell
# 互動式輸入學號與密碼（密碼不回顯、不保存）
fjusis login

# 驗證登入狀態
fjusis whoami

# 清除本機登入狀態
fjusis logout
```

## 常用指令

```powershell
# 查詢歷年各科成績（可加 --hy 114 --ht 2 篩選，或加 --json）
fjusis grades

# 查詢各學期平均與排名
fjusis ranks

# 列出所有可下載的數位成績單
fjusis transcript list

# 下載全部學期的官方數位成績單 PDF（預設含排名）
fjusis transcript download --all --out ./transcripts

# 下載指定學期、不含排名版本
fjusis transcript download --hy 114 --ht 2 --no-ranking --out ./transcripts
```

## 作為 MCP Server 使用

```powershell
fjusis serve
```

內建 **12 個 MCP 工具**，供 AI 代理（如 Hermes Agent、Claude、Cursor 等）直接呼叫：

| 工具名稱 | 類型 | 用途說明 |
| --- | --- | --- |
| `sis_whoami` | 唯讀 | 確認目前登入狀態與學生基本資訊 |
| `sis_grades` | 唯讀 | 查詢歷年或指定學年度／學期的各科成績與學分 |
| `sis_ranks` | 唯讀 | 查詢各學期平均、班級排名與系／年級排名 |
| `sis_transcript_list` | 唯讀 | 列出所有可下載的官方數位成績單學期 |
| `sis_transcript_download` | 唯讀 | 下載官方數位成績單 PDF（可選含／不含排名） |
| `sis_enrollment_list` | 唯讀 | 列出可下載的官方數位在學證明項目 |
| `sis_enrollment_download` | 唯讀 | 下載中文版或英文版數位在學證明 PDF |
| `sis_registration` | 唯讀 | 查詢當學期註冊檢核狀態 |
| `sis_courses_search` | 唯讀 | 查詢全校開課與通識課程 |
| `sis_leave_list` | 唯讀 | 查詢請假紀錄 |
| `sis_leave_stat` | 唯讀 | 查詢各科請假節數統計 |
| `sis_leave_draft` | 安全草稿 | 建立請假草稿（**絕不自動送出**，需由本人最終確認） |

## 執行測試

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```
