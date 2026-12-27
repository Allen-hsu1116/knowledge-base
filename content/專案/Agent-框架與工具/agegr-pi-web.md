---
title: "Pi Web"
slug: agegr-pi-web
created: 2026-12-27
updated: 2026-12-27
stars: 9304
language: TypeScript
topics: ["Coding-Agent-CLI", "AI-Agent", "self-hosted", "web-ui", "pi"]
---

# Pi Web

> ⭐9.3k · pi coding agent 的本地瀏覽器 UI：與 pi CLI 共用 `~/.pi/agent` 設定與 session 檔，可瀏覽／續聊／分支對話、看 Git diff 與專案檔案、管理模型與 skills；npm 一行啟動或下載 Mac／Windows 桌面版，MIT。

## 快速導航

- 🛠 [[earendil-works-pi\|Pi Agent Harness]] — Pi Web 包的就是這個 coding agent
- 💻 [[Coding-Agent-CLI]] — 把終端機 Agent 的 session 搬到瀏覽器操作
- 🖥 [[vastsa-PI-Desktop\|PI-Desktop]] — 同樣以 pi 為核心的桌面 Coding Agent
- 🌐 [[open-webui-open-webui\|Open WebUI]] — 通用 LLM 聊天 Web UI，對照組
- 🏠 [[self-hosted\|自架]] — 預設只綁 127.0.0.1，可加密碼開放遠端

## 是什麼

Pi Web 是 [[earendil-works-pi\|pi coding agent]] 的本地瀏覽器介面。它不是另一個 Agent，而是直接讀寫 pi 的 `~/.pi/agent`（或 `PI_CODING_AGENT_DIR`）目錄，所以 session、模型、設定與登入狀態都和 pi CLI 完全一致：你在終端機開的對話可以在瀏覽器續聊，反之亦然。它用 Next.js 寫成，啟動後在 `http://127.0.0.1:30141` 提供 UI。

介面以「專案」分組顯示所有對話，看得到執行狀態、context 用量、花費與壓縮（compaction）細節；可以從任一歷史訊息分支（開新 session 或在原 session 內「Edit from here」），在輸入框打 `#` 引用另一段對話的節錄當歷史 context。側欄還有專案檔案瀏覽、上傳、Git diff 檢視、原始碼／Markdown／圖片／音訊／PDF／DOCX 預覽，以及 Git worktree 切換。

除了 npm 版，作者也發布 macOS（Apple silicon／Intel）與 Windows（x64／Arm64）桌面 App 及 `ghcr.io/agegr/pi-web` Docker 映像。pi CLI 的 plugin 可直接沿用，extension 還能透過整合 hook 把工具呼叫畫成網頁卡片（例如讓 Agent 出選擇題給你點）。

## 核心特色

- **Session 工作區**：依專案分組瀏覽、續聊、改名、匯出、刪除，顯示執行中狀態、context 用量、成本、壓縮紀錄。
- **兩種分支**：New session 從過去訊息另起獨立 session 檔；Edit from here 在當前 session 內建分支。
- **跨對話引用**：輸入 `#` 選另一段對話，把有長度上限的節錄當作歷史 context 帶入。
- **專案檔案工具**：檔案瀏覽／上傳、Git diff、多格式預覽並自動刷新；只顯示 Pi Web 已知的專案資料夾，不開放整顆硬碟。
- **Git worktrees**：側欄切換 checkout，同 repo 的 sessions 仍歸在一起。
- **網頁化設定**：供應商登入與 API key、模型與模型測試、plugin 套件、skills 都在 UI 內管理。
- **Web 卡片擴充**：pi extension 可在聊天或側邊分頁渲染卡片（`pi-ask-user`、`pi-tic-tac-toe` 範例），TUI 仍留在 CLI。
- **多語系**：英文、簡中、**繁中**、韓文、俄文、阿拉伯文 UI。

## 怎麼用

需求 Node.js 22.19.0+：

```bash
npx @agegr/pi-web@latest
# 或全域安裝
npm install -g @agegr/pi-web@latest
pi-web                  # 開在 http://127.0.0.1:30141
pi-web status           # 列出執行中的 server
pi-web stop [--port N]
pi-web update [--check]
```

常用選項：

```bash
pi-web -p 8080 --no-open
PI_WEB_APP_NAME='Work Pi' pi-web
# 遠端存取（務必用長隨機密碼，且只在信任網路；外網請走 HTTPS 反代或 VPN）
PI_WEB_PASSWORD='a-long-random-password' pi-web --hostname 0.0.0.0
```

其他：`PI_WEB_IDLE_TIMEOUT_MS`（閒置 session 關閉，預設 10 分鐘）、`PI_WEB_ALLOWED_HOSTS`（反向代理 hostname）、`HTTP(S)_PROXY`（模型請求走代理）。⚠️ 能連到 Pi Web 的人就能透過 Agent 在你電腦上執行指令，密碼也不會加密連線。本頁依 README 整理，未實機測試。

## 跟其他方案的關係

| 方案 | 定位 | 與 Pi Web 的差異 |
|---|---|---|
| Pi Web | pi 的本地瀏覽器 UI | 共用 pi session／設定，重點在 session 管理、分支、檔案與 diff |
| [[earendil-works-pi\|Pi Agent Harness]] | pi 本體（CLI＋SDK＋TUI） | Pi Web 依附其上，不取代 CLI |
| [[vastsa-PI-Desktop\|PI-Desktop]] | Electron＋Rust 桌面 Coding Agent，底層 pi | 自成一套產品；Pi Web 只是 pi 的另一個前端 |
| [[can1357-oh-my-pi\|oh-my-pi]] | pi 的強化版 fork（LSP、記憶） | 改 Agent 能力；Pi Web 改操作介面 |
| [[nesquena-hermes-webui\|Hermes WebUI]] | Hermes Agent 的 Web 介面 | 同類「Agent 專屬 Web UI」，服務不同 Agent |
| [[open-webui-open-webui\|Open WebUI]] | 通用自架 LLM 聊天平台 | 以聊天／RAG 為主，不是 Coding Agent session 前端 |

← [[earendil-works-pi]] · [[Coding-Agent-CLI]] · [[AI-Agent]] · [[self-hosted]] · [[vastsa-PI-Desktop]]

## 來源

- GitHub：https://github.com/agegr/pi-web
- 官網／Demo：https://agegr.github.io/pi-web/
- pi 本體：https://github.com/earendil-works/pi
- Raw 檔案：`raw/2026-12-27-agegr-pi-web.md`
- API metadata：`raw/2026-12-27-agegr-pi-web.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/agegr/pi-web |
| **Stars** | ⭐9,304 |
| **License** | MIT |
| **Language** | TypeScript |
| **最新版本** | v0.25.0（2026-12-24） |
| **收錄日期** | 2026-12-27 |
