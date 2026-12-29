---
title: Rusty Teams
slug: danieldaeschle-rusty-teams
created: 2026-12-16
updated: 2026-12-16
stars: 1876
language: Rust
topics:
  - rust
  - gpui
  - ms-teams
  - mcp
  - desktop
---

# Rusty Teams

> ⭐1.9k · 用 Rust＋GPUI 寫的非官方原生 Microsoft Teams 客戶端：聊天、頻道、通話、行事曆都有，內建預設關閉的本地 MCP server，讓 Claude Code／Codex 讀你授權的對話並「提議」回覆，送出仍由人按。

## 快速導航

- 🔗 [[MCP]]
- 🔗 [[zed-industries-gpui]]
- 🔗 [[Coding-Agent-CLI]]
- 🔗 [[privacy]]
- 🔗 [[rust-lang-rust]]

## 是什麼

Rusty Teams 是 Daniel Däschle 開發的 Microsoft Teams 桌面客戶端，以 Rust 2024 撰寫、UI 用 Zed 團隊的 [[zed-industries-gpui\|GPUI]] 直接以 GPU 繪製，支援 Windows、Linux、macOS（Apple Silicon）。它不是微軟官方產品，而是借用 Teams 網頁版同一套 Web API：在背景開一個隱藏的 Teams 網頁（Windows 用 WebView2，Linux／macOS 用 headless Chrome 系瀏覽器），透過 Chrome DevTools Protocol 從頁面的 MSAL 快取拿 token，之後所有 Graph、chat service、presence、Trouter 即時 socket 請求都由 Rust 自己送出。

功能面相當完整：聊天與頻道（釘選、資料夾、已讀、輸入中、活動動態）、訊息編輯器（Markdown 快捷鍵、排程發送、Adaptive Cards）、1:1 與群組通話和會議（libwebrtc 原生實作，含視訊、螢幕分享、背景模糊、即時字幕、主持人控制）、Outlook 行事曆並可合併 Google Calendar。啟動時先從 SQLite 快取畫出畫面再背景同步，搜尋則是本機 FTS5 全文索引，所以比官方 Electron／WebView 版本輕快很多。

收錄原因是它在 GitHub Trending，且把「人機協作的 Agent 接入」做成一等功能：內建本地 MCP server（預設關閉），可一鍵設定給 Claude Code、Codex CLI、Copilot CLI、VS Code、Cursor；Agent 只能讀你允許的聊天並提出回覆或表情建議，**真正發送永遠由使用者執行**。也能從訊息工具列把一則訊息直接丟給本機的 coding-agent CLI 處理，是「企業通訊軟體 × Coding Agent」很具體的範例。

## 核心特色

- **原生 Rust＋GPUI**：不走 Electron，GPU 直繪，啟動先吃本地 SQLite 快取再即時同步，離線也能全文搜尋（FTS5）。
- **免註冊直接登入公司帳號**：沿用 Teams 網頁版的授權，無需 Azure App 註冊；Windows 用 WebView2 走 Windows SSO，Linux 可透過 Intune broker／Himmelblau 通過裝置條件式存取。
- **不碰密碼、token 只在記憶體**：Microsoft session 留在專屬瀏覽器 profile，access token 不落地不記 log；Google Calendar refresh token 放 OS keyring。
- **完整通話與會議**：libwebrtc 原生通話、Teams 信令與 SDP 轉換、會議大廳、名單、即時字幕、主持人控制、迷你視窗。
- **本地 MCP server（人在迴圈中）**：預設關閉；Agent 只讀被允許的聊天、只能「提議」回覆或反應，不能自行送出。
- **一鍵接入 Coding Agent**：Claude Code、Codex CLI、Copilot CLI、VS Code、Cursor 一鍵設定；可把單則訊息交給 coding-agent CLI 執行 prompt（`agents` crate 管理 profile 與動作）。
- **模組化 crate 架構**：`app`、`core`（同步引擎）、`store`（SQLite）、`calling`、`graph`、`chatsvc`、`session`（CDP transport）、`mcp`、`agents` 等職責清楚，另附 `AGENTS.md` 對應各區檔案方便 Agent 協作開發。

## 怎麼用

### 直接下載

到 [Releases](https://github.com/danieldaeschle/rusty-teams/releases) 下載對應平台版本（Windows `.exe`、Linux tar.gz／AppImage／deb／rpm／Arch／Flatpak、macOS `.app` 需 macOS 14+ Apple Silicon），用公司帳號登入即可。

### 從原始碼建置

```bash
git clone https://github.com/danieldaeschle/rusty-teams.git
cd rusty-teams
cargo run --release -p app

# 不登入帳號，用假資料試玩
cargo run -p app -- --demo

# 連到自己啟動、開了 debug port 的 Chrome
cargo run -p app -- --endpoint http://127.0.0.1:9222
```

### 啟用 Agent（MCP）

1. 開啟 Settings > MCP，啟用本地 MCP server（預設關閉）。
2. 選擇要允許 Agent 讀取的聊天。
3. 用一鍵設定接到 Claude Code／Codex CLI／Copilot CLI／VS Code／Cursor。
4. Agent 產生的回覆或反應只是「提議」，由你確認後送出。

> 本頁指令依官方 README 整理，收錄時未在本機實際執行。非官方客戶端，Teams Web API 變動可能導致功能失效；公司環境使用前請確認 IT 政策。

## 跟其他方案的關係

| 方案 | 技術 | Agent 接入 | 定位 |
|------|------|-----------|------|
| **Rusty Teams** | Rust＋GPUI 原生 | 內建本地 MCP，Agent 只能提議、人工送出 | 輕快的非官方 Teams 客戶端 |
| 官方 Microsoft Teams | WebView2／Electron 系 | Copilot（雲端、需授權） | 官方完整功能，較吃資源 |
| Teams 網頁版 | 瀏覽器 | 無本地 Agent 接入 | 免安裝 |
| [[ArnasDon-wacrm\|wacrm]] | Next.js＋Supabase | 唯讀預設 MCP，寫入需 opt-in | 自架 WhatsApp CRM |
| [[langbot-app-LangBot\|LangBot]] | Python | Bot 直接以 LLM 自動回覆 | IM 機器人平台 |
| [[thisnick-agent-wechat\|Agent WeChat]] | Rust daemon＋桌面／CLI／API | OpenClaw 外掛 21 個工具，白名單預設關閉 | 非官方微信客戶端 |

此比較為依各專案公開說明整理的編輯分析，非實測。Rusty Teams 和 [[ArnasDon-wacrm\|wacrm]] 都採「MCP 預設唯讀／人工確認寫入」的保守設計，與 [[langbot-app-LangBot\|LangBot]] 這類讓 Bot 自動回話的路線相反；UI 底層則與 [[zed-industries-zed\|Zed]] 共用 [[zed-industries-gpui\|GPUI]]。

← [[MCP]] · [[zed-industries-gpui]] · [[Coding-Agent-CLI]] · [[privacy]] · [[rust-lang-rust]] · [[thisnick-agent-wechat]]

## 來源

- GitHub: <https://github.com/danieldaeschle/rusty-teams>
- 官網：<https://danieldaeschle.github.io/rusty-teams/>
- Roadmap：<https://github.com/danieldaeschle/rusty-teams/blob/main/ROADMAP.md>
- 原始 README: `raw/2026-12-16-danieldaeschle-rusty-teams.md`
- Metadata: `raw/2026-12-16-danieldaeschle-rusty-teams.metadata.json`

---

| 項目 | 值 |
|------|-----|
| GitHub | [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) |
| Stars | ⭐1,876（2026-12-16 快照） |
| License | MIT |
| Language | Rust |
| 平台 | Windows／Linux／macOS 14+（Apple Silicon） |
| 收錄日期 | 2026-12-16 |
