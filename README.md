# 中文

## group-judge-web — 前端

小判官的網頁後台，給管理員看名單、改版規與訊息、管理成員。這份文件分成兩個獨立的部分，請依需求閱讀：

- **[專案報告](#專案報告)**：前端的結構，以及幾個關鍵設計為什麼長這樣
- **[架設 SOP](#架設-sop)**：在本機開起來，以及部署要填的設定

這兩部分刻意分開，不要交叉閱讀；報告是背景知識，SOP 是操作手冊。整個系統在做什麼、上線步驟，寫在外層 [group-judge](../README.md) 的 README。

---

## 專案報告

### 這是什麼

一個純靜態網站：原生 ES modules，沒有框架、沒有 build step，改完存檔重新整理就生效。用 Google 帳號登入後，所有資料都向後端 API 拿。另外有中文與英文兩個示範版（`demo/`、`demo-en/`），用假資料，不連後端。

### 系統架構

```
group-judge/                 外層 repo，只用 submodule 把兩邊掛在一起
├── group-judge-backend/     LINE webhook ＋ 後台 API，部署到 Render
└── group-judge-web/         ← 這個 repo：網頁後台，部署到 GitHub Pages
```

### 桌面版與行動版是兩套畫面，規則只有一份

同一個網址，`js/main.js` 載入時判斷裝置（規則在 `js/device.js`），只下載其中一套。兩套各寫各的版面：桌面版是上方頁籤與表格，行動版是底部頁籤、卡片與從底部滑上來的面板。「按下去會發生什麼」只有一份，放在共用的 `js/logic/`。

所以要改某個功能的**規則**（例如什麼情況要先警告），改 `js/logic/`，兩邊一起生效；要改它**長什麼樣子**，桌面版與行動版各改各的。

### DOM 一律用 `el()` 建，不用 `innerHTML`

成員的 LINE 名稱、版規、訊息內容都是別人可以自由輸入的字。全部用 createElement 與 textContent 建（包在 `el()` 裡），這些字就不會被當成 HTML 執行。

### 所有請求都走 `js/api.js`

登入失效時重新登入、沒有權限時的處理都在那裡。自己另外 fetch 就會漏掉這些處理。

### CSP 只放行列出來的來源

三個頁面（`index.html`、`demo/index.html`、`demo-en/index.html`）開頭都有一行 Content-Security-Policy，只准載入列出的來源。所以頁面裡不能寫一般的 `<script>`：正式版的設定放在 `config.js`，示範版開頭要先執行的放在 `boot.js`。import map 只能寫在頁面裡，CSP 靠它內容的 sha256 放行，雜湊由產生工具填。

### 檔案網址帶內容雜湊

GitHub Pages 讓瀏覽器把每個檔案快取十分鐘，而後台畫面的程式是登入後才動態載入的，連強制重新整理都不一定會重抓。所以 `tools/stamp.py` 把每個檔案內容的雜湊寫進 `index.html`（js 用 import map，css 用 `?v=`）：檔案一改，網址就不同，重新整理一次就是新版。

### 站在子路徑底下

網站在 `/group-judge-web/` 這個子路徑下，所以所有路徑都寫成相對的（`css/base.css`，不是 `/css/base.css`）。寫成絕對路徑在本機看不出問題，上線才會找不到檔案。

### 檔案結構

| 位置 | 內容 |
|---|---|
| `index.html`、`config.js` | 正式版的頁面與設定（後端網址、Google Client ID） |
| `js/main.js` | 進入點：確認登入 → 判斷裝置 → 載入對應的外殼 |
| `js/api.js`、`js/auth.js` | 唯一的 fetch 出口、Google 登入與登入狀態 |
| `js/ui.js`、`js/widgets.js`、`js/format.js` | 兩邊共用的零件：按鈕、對話框、可編輯的文字、日期格式 |
| `js/logic/` | 兩邊共用的行為：頁籤、名單的選取與標記、成員的修改、操作紀錄的分頁 |
| `js/desktop/`、`css/desktop.css` | 桌面版 |
| `js/mobile/`、`css/mobile.css` | 行動版 |
| `css/base.css` | 兩邊共用的顏色與元件 |
| `demo/` | 中文示範版：沿用正式版的程式，只把 `api.js`、`auth.js` 換成假資料 |
| `demo-en/` | 英文示範版：由 `demo-en/tools/build.py` 從正式版翻譯產生 |
| `tools/stamp.py` | 把檔案雜湊與 CSP 雜湊填進頁面 |
| `dev_server.py` | 本機開發用的伺服器（不讓瀏覽器快取） |
| `.nojekyll` | 告訴 GitHub Pages 不要用 Jekyll 處理這些檔案，不能刪 |

### 已知限制

- 同一個 GitHub 帳號或組織底下所有 github.io 的站共用同一個來源，瀏覽器裡的登入資料（localStorage）彼此讀得到。現在這個組織底下只有這個站（和同 repo 的示範版），在同一個組織開新的 Pages 站之前要想到這一點。
- repo 裡的每個檔案都會被公開（免費方案的 Pages 也要求 repo 是公開的），不能放任何不能給人看的東西。
- 改了 `js/` 或 `css/` 卻沒跑 `tools/stamp.py` 的話不會壞，只是管理員最多會看到舊十分鐘的版本。

---

# 架設 SOP / Setup Guide

`config.js` 要填後端網址，後端與 Google 登入又要填這個站的網址，所以完整的上線步驟寫在外層 [group-judge](../README.md) 的「上線 SOP」。這裡只寫本機開發與這個 repo 自己的設定。

## Part A. 在本機開起來

### 1. 啟動本機伺服器

需要 Python 3（只用標準函式庫，不用裝套件）。在這個 repo 的根目錄：

```bash
python3 dev_server.py
```

然後開 http://localhost:5173 。示範版在 http://localhost:5173/demo/ 與 http://localhost:5173/demo-en/ 。

要用 `dev_server.py`，不要用 `python3 -m http.server`：後者會讓瀏覽器快取檔案，改了程式畫面卻還是舊的。

### 2. 連本機後端

在 localhost 開的時候，前端預設找 `http://localhost:5002` 的後端（本機後端怎麼跑見 `group-judge-backend` 的 README）。要換成別的位置，在網址後面加 `?apiBase=…`；這個參數只在 localhost 有效。

### 3. 改了檔案之後

改了 `js/` 或 `css/`，commit 之前更新檔案網址上的雜湊：

```bash
python3 tools/stamp.py
```

加 `--check` 可以檢查有沒有漏跑。

## Part B. 部署

GitHub Pages 從 `main` 分支的根目錄發佈：repo 的 Settings → Pages，Source 選「Deploy from a branch」，分支 `main`、資料夾 `/ (root)`。push 到 `main` 之後大約一分鐘生效。

## Part C. 設定總覽

| 位置 | 必填 | 說明 |
|---|---|---|
| `config.js` 的 `__GROUP_JUDGE_API_HOST__` | 是 | 後端網址 |
| `config.js` 的 `__GOOGLE_CLIENT_ID__` | 是 | Google OAuth 用戶端 ID，和後端的 `GOOGLE_CLIENT_ID` 同一個 |
| `index.html` CSP 的 `connect-src` | 是 | 要包含後端網址，否則瀏覽器會擋下對後端的請求 |

---

# English

## group-judge-web — Frontend

The Group Judge web dashboard, where admins review the removal list, edit the rules and messages, and manage members. This document has two separate parts; read whichever you need:

- **[Project Report](#project-report)**: how the frontend is structured and why its key designs look the way they do
- **[Setup Guide](#setup-guide)**: running it locally, and the settings a deployment needs

The two parts are deliberately separate; the report is background, the guide is a manual. What the whole system does and the go-live steps are in the README of the outer [group-judge](../README.md) repo.

---

## Project Report

### What This Is

A plain static site: native ES modules, no framework, no build step; save a file and reload. After Google sign-in, all data comes from the backend API. There are also Chinese and English demos (`demo/`, `demo-en/`) that use fake data and never contact the backend.

### System Architecture

```
group-judge/                 outer repo; ties the two parts together with submodules
├── group-judge-backend/     LINE webhook + dashboard API, deployed to Render
└── group-judge-web/         ← this repo: web dashboard, deployed to GitHub Pages
```

### Two Layouts for Desktop and Mobile, One Set of Rules

At the same address, `js/main.js` detects the device on load (the rules are in `js/device.js`) and downloads only one of the two layouts. Each layout has its own views: the desktop has top tabs and tables, the mobile has bottom tabs, cards, and panels that slide up from the bottom. "What happens when you press this" exists only once, in the shared `js/logic/`.

So to change a feature's **rules** (for example, when to warn first), edit `js/logic/` and both layouts follow; to change how it **looks**, edit the desktop and mobile views separately.

### Build the DOM With `el()`, Never `innerHTML`

Members' LINE names, the rules, and message content are all text that other people can type freely. Everything is built with createElement and textContent (wrapped in `el()`), so that text is never run as HTML.

### Every Request Goes Through `js/api.js`

Re-signing in when a session expires and handling missing permissions both live there. A separate fetch would skip that handling.

### The CSP Only Allows Listed Sources

All three pages (`index.html`, `demo/index.html`, `demo-en/index.html`) start with a Content-Security-Policy that only allows the listed sources. So pages cannot contain ordinary `<script>` blocks: the production settings are in `config.js`, and what the demos must run first is in `boot.js`. An import map can only be written inside the page, so the CSP allows it by the sha256 of its content, which the generator tools fill in.

### File Addresses Carry Content Hashes

GitHub Pages lets browsers cache every file for ten minutes, and the dashboard code is loaded dynamically after sign-in, so even a hard reload may not fetch it again. `tools/stamp.py` writes each file's content hash into `index.html` (through the import map for js and `?v=` for css): once a file changes, its address changes, and one reload shows the new version.

### Served Under a Sub-path

The site lives under the `/group-judge-web/` sub-path, so every path is relative (`css/base.css`, not `/css/base.css`). An absolute path looks fine locally and only breaks once deployed.

### File Structure

| Location | Contents |
|---|---|
| `index.html`, `config.js` | The production page and its settings (backend address, Google Client ID) |
| `js/main.js` | Entry point: check sign-in → detect the device → load the matching shell |
| `js/api.js`, `js/auth.js` | The single fetch exit, Google sign-in, and sign-in state |
| `js/ui.js`, `js/widgets.js`, `js/format.js` | Shared parts: buttons, dialogs, editable text, date formats |
| `js/logic/` | Shared behaviour: tabs, list selection and marking, member edits, activity-log paging |
| `js/desktop/`, `css/desktop.css` | Desktop layout |
| `js/mobile/`, `css/mobile.css` | Mobile layout |
| `css/base.css` | Shared colours and components |
| `demo/` | Chinese demo: reuses the production code and swaps only `api.js` and `auth.js` for fake data |
| `demo-en/` | English demo: generated from the production code by `demo-en/tools/build.py` |
| `tools/stamp.py` | Fills file hashes and the CSP hash into the pages |
| `dev_server.py` | Local development server (stops browser caching) |
| `.nojekyll` | Tells GitHub Pages not to run Jekyll on these files; do not delete it |

### Known Limitations

- Every github.io site under the same GitHub account or organization shares one origin, so they can read each other's sign-in data in the browser (localStorage). This organization currently hosts only this site (and its demos in the same repo); keep that in mind before opening another Pages site under it.
- Every file in the repo is public (Pages on the free plan also requires a public repo), so nothing private may be committed.
- Changing `js/` or `css/` without running `tools/stamp.py` breaks nothing, but admins may see a version up to ten minutes old.

---

# Setup Guide

`config.js` needs the backend address, and the backend and Google sign-in need this site's address, so the full go-live steps are in the "Setup Guide" of the outer [group-judge](../README.md) README. This guide covers local development and this repo's own settings only.

## Part A. Run It Locally

### 1. Start the Local Server

You need Python 3 (standard library only, nothing to install). From the root of this repo:

```bash
python3 dev_server.py
```

Then open http://localhost:5173 . The demos are at http://localhost:5173/demo/ and http://localhost:5173/demo-en/ .

Use `dev_server.py`, not `python3 -m http.server`: the latter lets the browser cache files, so the page stays old after you change the code.

### 2. Connect to a Local Backend

When opened on localhost, the frontend looks for a backend at `http://localhost:5002` by default (how to run the backend locally is in the `group-judge-backend` README). To use another address, add `?apiBase=…` to the URL; this parameter only works on localhost.

### 3. After Changing Files

After changing `js/` or `css/`, update the hashes in the file addresses before committing:

```bash
python3 tools/stamp.py
```

Add `--check` to see whether you forgot.

## Part B. Deploy

GitHub Pages publishes from the root of the `main` branch: in the repo's Settings → Pages, set Source to "Deploy from a branch", branch `main`, folder `/ (root)`. A push to `main` goes live in about a minute.

## Part C. Settings

| Location | Required | Description |
|---|---|---|
| `__GROUP_JUDGE_API_HOST__` in `config.js` | Yes | Backend address |
| `__GOOGLE_CLIENT_ID__` in `config.js` | Yes | Google OAuth client ID, the same one as the backend's `GOOGLE_CLIENT_ID` |
| `connect-src` in the `index.html` CSP | Yes | Must include the backend address, or the browser blocks requests to it |
