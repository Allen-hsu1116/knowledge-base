---
title: Reverse API Engineer
slug: kalil0321-reverse-api-engineer
created: '2026-12-25'
updated: '2026-12-25'
stars: 10007
language: Python
topics:
- 網頁爬蟲
- AI-Agent
- Coding-Agent-CLI
- AI-Skills
- sandbox
---

# Reverse API Engineer

> ⭐10k · 「把網站變成 API」：你（或 AI Agent）操作瀏覽器，工具錄下網路流量成 HAR，再由你設定的 Coding Agent 讀流量、寫出型別完整、實際測過的 API client（Python／TS／Go／Java 等 10 種語言），可順便產生 CLI 與 MCP Server。

## 快速導航

- 🕷 [[網頁爬蟲]] — 不爬 HTML，而是直接找出網站自己在用的 JSON 端點，屬「API 逆向」路線
- 🤖 [[Coding-Agent-CLI]] — 後端可選 Claude Code、Codex、OpenCode、Cursor、Copilot、Hermes、Antigravity
- 🧩 [[AI-Skills]] — `npx skills add kalil0321/reverse-api-engineer` 讓你的 Coding Agent 學會驅動它
- 🧱 [[sandbox]] — `--sandbox` 用 Anthropic [[anthropics-sandbox-runtime\|Sandbox Runtime]] 關住 Agent
- 🌐 [[ChromeDevTools-chrome-devtools-mcp\|Chrome DevTools MCP]] · [[vercel-labs-agent-browser\|agent-browser]] — 它用來驅動瀏覽器的工具

## 是什麼

Reverse API Engineer（CLI 名稱 `rae`／`reverse-api-engineer`）解決的是爬蟲工程師最熟悉的苦工：打開 DevTools、翻 Network 分頁、複製 cURL、猜分頁參數、再手刻 client。它把流程自動化成四步——給網站和目標（例如「抓 Apple 所有職缺」）→ 瀏覽器造訪網站（你自己點或交給 Agent）→ 流量存成 HAR → 模型讀 HAR 寫出可執行的 API client，連 README 與範例一起交付。

它有三種模式（Shift+Tab 切換）：**manual** 你操作、AI 寫 client；**agent**（預設）由 AI 透過 Playwright MCP、Chrome DevTools MCP 或 Vercel agent-browser 自己去點；**engineer** 拿舊的 HAR 重新產生 client。Agent 跑完會交出結構化 report：端點、驗證方式、分頁類型、資料筆數是否完整、欄位填充率、robots.txt 狀態，以及 `ok`／`partial`／`blocked` 等結果判定。

這是一個「把 Coding Agent 當引擎」的工具：它本身不綁模型，而是驅動你已經在用的 Claude Code（預設 Sonnet 5.6）、Codex、OpenCode、Cursor、GitHub Copilot、Hermes Agent 或 Google Antigravity，並刻意隔離它們的個人設定（不載入 CLAUDE.md、hooks、MCP），避免你的個人環境影響產出。

## 核心特色

- **10 種輸出語言**：Python、JavaScript、TypeScript、Go、Java、C#、PHP、Ruby、C、PowerShell；Python／JS／TS 可再加 `generate_cli`（每個操作一個子命令）與 `generate_mcp`（每個操作一個 MCP tool，預設唯讀）。
- **三種瀏覽器 provider**：`chrome-mcp` 驅動你真正的 Chrome（保留登入 cookie）、`auto` 用 Playwright MCP 錄 HAR、`agent-browser` 用 Vercel CLI。
- **批次模式**：`batch sites.txt --parallel 4 --max-cost 0.50 --max-total-cost 10`，每站獨立程序與瀏覽器，NDJSON 輸出、可 `--resume`。
- **成本與沙箱控制**：`--max-cost` 花到上限就停；`--sandbox` 讓 Agent 只能寫自己的 run 資料夾、看不到 API key、只能連公開網站（macOS 原生，Linux 需 bubblewrap＋socat）。
- **Isolated 模式**：處理有帳號／個資的網站時，先把 HAR 縮成「結構」（方法、路由、欄位名、型別），憑證與個資全部替換，只送給本機 Ollama 模型一次請求，掃描無洩密才寫出 client。
- **可腳本化**：`agent --json`、`list`、`show`、`run` 子命令，固定 schema（`schema_version: 1`）與 exit code，方便串進 CI 或其他 Agent。

## 怎麼用

```bash
# 安裝（Python 3.11+；Intel Mac／32 位元 Windows 不支援）
uv tool install reverse-api-engineer     # 或 pip install reverse-api-engineer

# 手動模式要瀏覽器時
uv tool install "reverse-api-engineer[manual]"
playwright install chromium

# 讓 Claude Code / Codex / Cursor 學會用它
npx skills add kalil0321/reverse-api-engineer

# 互動式
reverse-api-engineer
> fetch all apple jobs from their careers page
# → ./scripts/apple_jobs_api/ (api_client.py, README.md, example_usage.py)

# 腳本化：抓公開職缺 API，輸出 JSON
reverse-api-engineer agent --prompt "capture the public jobs api" \
  --url https://example.com/jobs --json | jq

# 執行產生的 client
reverse-api-engineer run <run_id> --file api_client.py --no-interactive --auto-install
```

使用要點：

- 產生的程式碼要**先審再跑**；遇到強力反爬（bot detection）的網站可能需要人工介入。
- `chrome-mcp` 錄到的流量包含該視窗的 cookie 與 token，分享 run 資料夾前要小心。
- 逆向他人 API 仍要遵守網站服務條款與 robots.txt，report 裡的 `robots` 欄位就是提醒你看這個。

## 跟其他方案的關係

| 方案 | Stars | 路線 | 產出 | 特點 |
|------|-------|------|------|------|
| **Reverse API Engineer** | ⭐10k | 錄 HAR → Agent 寫 client | 型別化 API client＋CLI＋MCP | 一次逆向、之後直接打 API，速度快、成本低 |
| [[firecrawl-firecrawl\|Firecrawl]] | — | 爬頁面轉 Markdown | 乾淨文字／結構化資料 | 每次都要抓頁面，適合給 LLM 讀 |
| [[Crawl4AI]] | — | LLM 友善爬蟲 | Markdown／JSON | 開源自架、批次爬取 |
| [[D4Vinci-Scrapling\|Scrapling]] | ⭐102.8k | 自適應解析＋瀏覽器爬取 | 解析結果 | 選擇器會自我修復 |
| [[zhaoxuya520-reverse-skill\|Reverse Skill]] | — | 逆向分析 Skill | 分析流程 | 偏 JS 逆向知識包 |
| [[browser-use-browser-use\|Browser Use]] | — | Agent 直接操作網頁 | 任務結果 | 每次都靠 Agent 點，成本高 |

簡單說：Firecrawl、Crawl4AI 這類工具是「每次都把頁面抓下來給 LLM 讀」，Browser Use 是「每次都讓 Agent 去點」；Reverse API Engineer 則是**只讓 Agent 點一次**，把網站背後的 API 抽出來寫成程式，之後就用普通 HTTP 呼叫重複使用。對要定期抓資料（例如財經網站、職缺、商品價格）的場景特別划算。

## 相關概念

← [[網頁爬蟲]] · [[Coding-Agent-CLI]] · [[AI-Agent]] · [[AI-Skills]] · [[sandbox]] · [[MCP]]

## 來源

- GitHub: <https://github.com/kalil0321/reverse-api-engineer>
- 官網：<https://reverseapi.dev>
- 原始 README: `raw/2026-12-25-kalil0321-reverse-api-engineer.md`
- Metadata: `raw/2026-12-25-kalil0321-reverse-api-engineer.metadata.json`

---

| 項目 | 值 |
|------|-----|
| GitHub | [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) |
| Stars | ⭐10,007（2026-12-25 快照） |
| License | MIT |
| Language | Python |
| 最新版本 | v0.19.0（2026-12-23） |
| 建立日期 | 2025-12-23 |
| 收錄日期 | 2026-12-25 |
