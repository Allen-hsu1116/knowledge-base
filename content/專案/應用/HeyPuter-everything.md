---
title: Everything（HeyPuter）
slug: HeyPuter-everything
created: '2026-12-28'
updated: '2026-12-28'
stars: 14515
language: zh-TW
topics:
- free-software
- open-source-business
- self-hosted
- productivity
---

# Everything（HeyPuter）

> ⭐14.5k · Puter 團隊的「把全世界軟體從零重寫並開源」計畫：單一 monorepo 收錄 50+ 個瀏覽器即用的 MIT 開源 App，從 Office、Slack、Photoshop、AutoCAD 到 CRM、會計、POS 都有對應替代品，每個 App 都能 `npm run dev` 獨立跑；非 LLM 專案。

## 快速導航

- 🆓 [[free-software]] — 以 MIT 授權逐一重建商業軟體的開源替代品，零價格＋可自由修改
- 💼 [[open-source-business]] — Puter 以「線上試用版＋開源原始碼」吸引使用者的商業打法
- 🏠 [[self-hosted]] — 每個 App 都是獨立 Node 專案，可自行部署取代 SaaS 訂閱
- ⚡ [[productivity]] — 任務、專案、Wiki、時間追蹤、問卷等生產力工具全套

## 是什麼

Everything 是 HeyPuter（瀏覽器桌面作業系統 Puter 的開發團隊）在 2026 年 10 月建立的 monorepo，口號是「The world's software. Rebuilt, and open-sourced.」。目標是替所有常見的專有軟體做一個免費、開源的替代品，目前 `src/` 底下已有約 51 個子專案，分成 Office、Collaboration、Creative Tools、Engineering、Productivity、Finance、Business、Developer Tools、Games 九大類。

每個 App 都有一個 `*.puter.com` 線上試用網址（例如 `spreadsheet.puter.com`、`ps.puter.com`、`cad.puter.com`），同時在 repo 內附完整原始碼。對照清單很直接：Spreadsheet 對 Excel／Google Sheets、Documents 對 Word、Teamchat 對 Slack、Photo Studio 對 Photoshop、Video Studio 對 CapCut／Premiere、CAD 對 AutoCAD、Parametric 對 SolidWorks、CRM 對 Salesforce、Accounting 對 QuickBooks、API Client 對 Postman；另外還有一個 AI Site Builder（對 Lovable／Replit／v0，原始碼在獨立的 `HeyPuter/builder` repo）。

需要注意的是：這是「廣度優先」的大型計畫，repo 以 JavaScript／HTML 為主（GitHub 語言統計 JS 約 3.2 億 bytes），各 App 成熟度不一，README 也標示部分 App 的 demo 連結「尚未提供」。它更像一個開源替代品的總集，而不是每一款都能直接取代商業軟體的成品；拿來研究網頁版應用怎麼寫、或挑單一 App 自架，比全面替換更實際。

## 核心特色

- **一個 repo、50+ 款 App**：Office（試算表、文件、簡報、白板、PDF、筆記、資料表）、協作（會議、聊天、Email、行事曆、電子簽章）、創作（修圖、剪片、向量、音訊、編曲、3D）、工程（CAD、參數化建模、電路、建築設計）等九大類。
- **每款都能線上試用**：`*.puter.com` 子網域直接開瀏覽器就能用，不必安裝；原始碼同步放在 `src/<app>/`。
- **獨立開發與部署**：每個 App 是獨立 Node 專案，`cd src/<app> && npm install && npm run dev` 就能本地跑，方便只挑需要的那一款。
- **一致的 MIT 授權**：整個 repo（含所有子專案）預設 MIT，可商用、可改、可再發佈；第三方函式庫另依各自授權。
- **中小企業後台全家桶**：CRM、Help Desk、合約、POS、庫存、資產、招募、排班、車隊、法務、物業管理等垂直 SaaS 替代品，是一般開源替代品清單較少涵蓋的區塊。
- **多語 README**：英文、簡中、西班牙文、日文。

## 怎麼用

```sh
# 需要 Node.js 22.12 以上
git clone https://github.com/HeyPuter/everything.git

# 進入想跑的 App（例如 spreadsheet、photo-studio、crm）
cd everything/src/spreadsheet
npm install
npm run dev
```

使用要點：

- 只想試用就直接開線上版，例如 <https://spreadsheet.puter.com/>、<https://ps.puter.com/>、<https://cad.puter.com/>。
- repo 體積很大（大量 HTML／JS 資產），只需要單一 App 時可用 `git clone --filter=blob:none --sparse` 搭配 `git sparse-checkout set src/<app>` 減少下載量。
- 打算自架進正式環境前，先看該 App 的資料儲存方式與帳號機制，各子專案成熟度不同，不要預設具備企業級權限或備份。

## 跟其他方案的關係

| 方案 | Stars | 類型 | 涵蓋範圍 | 特點 |
|------|-------|------|----------|------|
| **Everything** | ⭐14.5k | 開源替代品 monorepo | 50+ 款跨領域 App | 每款線上試用＋MIT 原始碼，廣度優先 |
| [[Axorax-awesome-free-apps\|Awesome Free Apps]] | ⭐5.3k | 策展清單 | 各領域免費軟體 | 只收集連結，不自己寫軟體 |
| [[penpot-penpot\|Penpot]] | — | 單一開源產品 | 設計（Figma 替代） | 單點深耕、成熟度高 |
| [[Kong-insomnia\|Insomnia]] | — | 單一開源產品 | API 客戶端（Postman 替代） | 對應 Everything 的 API Client |
| [[OpenCut-app-OpenCut\|OpenCut]] | — | 單一開源產品 | 影片剪輯（CapCut 替代） | 對應 Everything 的 Video Studio |
| [[dani-garcia-vaultwarden\|Vaultwarden]] | — | 自架伺服器 | 密碼管理 | 相容 Bitwarden 生態 |

Everything 的定位是「一次做完整個替代品清單」，跟 Penpot、OpenCut 這種單點深耕的專案互補：前者適合快速找到某類工具的可用開源版本，後者在單一領域的功能完整度通常更高。對知識庫來說，它也是觀察「AI 時代大量重寫軟體」趨勢的案例——一個小團隊同時維護 50 多款 App，開發速度明顯受益於 AI 輔助開發。

← [[free-software]] · [[open-source-business]] · [[self-hosted]] · [[productivity]] · [[Axorax-awesome-free-apps]]

## 來源

- GitHub: <https://github.com/HeyPuter/everything>
- 線上試用範例：<https://spreadsheet.puter.com/>
- 原始 README: `raw/2026-12-28-HeyPuter-everything.md`
- Metadata: `raw/2026-12-28-HeyPuter-everything.metadata.json`

---

| 項目 | 值 |
|------|-----|
| GitHub | [HeyPuter/everything](https://github.com/HeyPuter/everything) |
| Stars | ⭐14,515（2026-12-28 快照） |
| License | MIT |
| Language | JavaScript（另有 HTML、TypeScript、CSS、Python、Rust） |
| 建立日期 | 2026-10-13 |
| 收錄日期 | 2026-12-28 |
