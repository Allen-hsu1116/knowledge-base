---
title: Lusor
slug: lusor-ai-lusor
created: '2026-12-28'
updated: '2026-12-28'
stars: 1752
language: zh-TW
topics:
- computer-use-agent
- AI-Agent
- MCP
- AI-Skills
- 網頁爬蟲
---

# Lusor

> ⭐1.8k · 把 AI Agent 帶到手機：讓 Claude、ChatGPT、Codex、Cursor、Hermes、Pi 操作真實 iPhone／Android App，確定性 `phone.*` 腳本＋世代式 `{ ref, seq }` 快照，畫面變了再交給 Pi Agent 接手；本地 CLI 免帳號，另有雲端手機（$40／月），MIT 為主。

## 快速導航

- 📱 [[computer-use-agent]] — 行動版 Computer Use：讀 UI tree、點按、輸入、滑動，Android 與 iPhone 通吃
- 🤖 [[AI-Agent]] — 建在 [[earendil-works-pi|Pi]] Agent runtime 上，「腳本優先、Agent 備援」的分級執行
- 🔌 [[MCP]] — 遠端 MCP `https://mcp.lusor.ai/mcp`，一行接進 Claude Code／Codex／Hermes
- 🧩 [[AI-Skills]] — App Skills（各 App 操作手冊）＋ Kits（可執行任務包），`npx skills add` 安裝
- 🕷 [[網頁爬蟲]] — `scrape`／`crawl` 把 App 畫面讀成 Markdown，App 版的爬蟲

## 是什麼

Lusor 是 2026 年 10 月開源的行動裝置 Agent 平台（最新 v0.7.10，2026-12-26）。它的出發點是：iOS 模擬器只能跑你自己編譯的 App，沒有 App Store 安裝和登入後的真實使用狀態；Lusor 則讓 Agent 操作「人們真的在用的 App」——在你自己的手機上，或在 Lusor 雲端的實體手機上，做資料擷取、爬取與互動。

架構上，所有入口（Coding Agent、`@lusor/sdk`、`npx lusor-ai` CLI）都走同一個 `InteractEngine` 窄腰，底下接 Android driver（Wi-Fi `adb connect`、USB、模擬器）與 iPhone driver（Mac＋Xcode 跑 Lusor 版 WebDriverAgent、USB `iproxy`、模擬器）。流程已知時跑確定性的 `phone.*` 程式碼；每次快照帶世代序號 `seq`，畫面變動後舊 ref 會丟 `StaleRefError` 擋下錯誤點擊；版面變化超出腳本處理範圍時，同一個 task id 直接交給 Pi Agent 以自然語言接手。

開源與商業切得很清楚：CLI、SDK（TS／Python）、本地 driver、Agent runner、Kits、Skills 都是 MIT（Android engine／app 為 AGPL-3.0，iOS WDA fork 為 BSD-3），本地模式自帶模型金鑰（預設 `deepseek/deepseek-flash`）、不需 Lusor 帳號；雲端則提供託管手機群、Vault／1Password 密碼直填（不進模型 context）、真實 SIM 簡訊號碼、Agent Mail、按國家／城市／ASN 的出口 IP、GPS 控制與花費上限。官方宣稱 2026-11-09 的生產版在 AndroidWorld 拿到 116/116（Mobilerun grader），但也明講開源 CLI 本身未經 benchmark。

## 核心特色

- **真機而非模擬器**：Android 透過 adb、iPhone 透過 WDA tunnel；iOS 27 可用 TestFlight App 免電腦 Wi-Fi 配對（需帳號）。
- **分級執行（Graduated execution）**：確定性 `phone.snapshot()`／`tap()`／`type()`／`back()` 腳本先跑，失敗時同一 session 交給 Pi Agent，用 JSON Schema 回傳結構化結果。
- **世代式快照 ref**：`{ ref, seq }` 搭配 `StaleRefError`，避免畫面已變卻點到舊座標，這點優於多數用座標點擊的方案。
- **App 資料擷取**：`scrape app://settings --formats markdown` 把畫面轉成 Markdown，`crawl` 多頁走訪，`--formats video` 錄 TikTok 等影片並交給視覺模型＋Whisper 轉錄。
- **Kits 與 App Skills**：Kits 是含腳本、Agent 備援、能力宣告（read／act／transact）、暫停閘門、輸出 Schema 與真機樣本的任務包（Amazon 比價、Airbnb 找房、TikTok 研究、帶人工核准的購買）；Skills 是各 App 的導航手冊。
- **安全閘門**：`authenticated-purchase` 下單前進入 `awaiting_human` 等人工核准並驗證金額上限；密碼與 OTP 直接打進手機欄位不經模型；遇到解鎖碼／Face ID 一律拒絕。
- **廣泛整合**：遠端 MCP、Pi extension `@lusor/pi-phone-use`、Playwright 經 CDP 操作 Android Chrome（`lusor browser`）、Raycast、Herdr、Rex 面板，另有 Rust 原生 CLI 與 crates。

## 怎麼用

```bash
# 本地模式：需 Node 22.19+（或 Bun）、adb；iPhone 需 Mac + Xcode
npx lusor-ai devices                                   # 列出連線的手機
npx lusor-ai scrape app://settings --formats markdown  # 讀畫面成 Markdown，不需模型金鑰

# 互動：取得快照 ref 後點擊
ID=$(npx lusor-ai interact app://settings --direct '[{"type":"state"}]' | jq -r .id)
npx lusor-ai interact --id "$ID" --direct '{"type":"tap","ref":"e2","seq":1}' --formats markdown
npx lusor-ai interact --id "$ID" --stop

# Agent 任務（自帶金鑰），--record 只在本機存 recording.mp4 + steps.json
export DEEPSEEK_API_KEY="sk-..."
npx lusor-ai run "Open Settings and tell me which Android version this phone runs." --record

# 安裝 Kits / App Skills 到 Coding Agent
npx skills add lusor-ai/lusor

# 接到 Hermes / Claude Code（雲端 MCP，OAuth 登入）
hermes mcp add --url https://mcp.lusor.ai/mcp --auth oauth lusor
claude mcp add --transport http lusor https://mcp.lusor.ai/mcp
```

使用要點：

- 本地模式畫面內容會送到你設定的模型供應商（截圖、UI tree、影片幀），敏感 App 要注意。
- 只能用在自己有權使用的帳號與 App，並遵守各 App 條款；官方不收繞過 App 安全機制或速率限制的 Skills。
- 雲端手機與 MCP 需要 Lusor 帳號與付費方案，`maxCredits` 可限制 AI、手機分鐘與錄影的總花費。

## 跟其他方案的關係

| 方案 | Stars | 平台 | 操作方式 | 特點 |
|------|-------|------|----------|------|
| **Lusor** | ⭐1.8k | 真實 iPhone＋Android（本地／雲端） | 確定性腳本＋世代 ref＋Pi Agent 備援 | App 資料擷取、Kits、雲端 SIM／IP／Vault |
| [[Lakr233-vphone-cli\|vphone-cli]] | ⭐13.3k | 虛擬 iPhone（研究用） | control socket 截圖、觸控 | 提供可操控環境，不自帶 LLM |
| [[ccch1mneyyy-dsh-Go\|DSH Go]] | — | Android 本機 | 無障礙服務讀螢幕與點按 | DeepSeek Harness 的手機端 |
| [[tester-army-e2e\|e2e（TesterArmy）]] | — | Web＋行動端 | 自然語言操作＋斷言＋重播 | 偏 QA 測試 |
| [[browser-use-browser-use\|Browser Use]] | ⭐98.3k | 瀏覽器 | DOM／CDP Agent | 網頁版的同類需求 |
| [[vercel-labs-agent-browser\|agent-browser]] | ⭐45.9k | 瀏覽器 | 無障礙樹 snapshot refs | ref 設計與 Lusor 相近，但只管網頁 |
| Mobilerun／Midscene.js／mobile-mcp | — | Android／iOS | Python Agent、視覺式、MCP 橋接 | README 自比對象：偏通用 Agent、E2E 測試或極簡 MCP |

Lusor 跟網頁 Agent（Browser Use、agent-browser）是同一個問題在行動端的版本，而 snapshot ref＋失效檢查的設計直接借鏡了 agent-browser 這類工具。相較 vphone-cli 只提供環境，Lusor 把環境、Agent、Skills 與雲端基礎設施包成一套；它也是 [[earendil-works-pi|Pi]] Agent runtime 被拿去做垂直產品的代表案例。

← [[computer-use-agent]] · [[AI-Agent]] · [[MCP]] · [[AI-Skills]] · [[網頁爬蟲]] · [[earendil-works-pi]] · [[Lakr233-vphone-cli]]

## 來源

- GitHub: <https://github.com/lusor-ai/lusor>
- 文件：<https://docs.lusor.ai>
- 架構文章 Built on Pi：<https://lusor.ai/blog/built-on-pi>
- AndroidWorld 結果：<https://lusor.ai/benchmarks/androidworld>
- 原始 README: `raw/2026-12-28-lusor-ai-lusor.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | [lusor-ai/lusor](https://github.com/lusor-ai/lusor) |
| Stars | ⭐1,752（2026-12-28 快照） |
| License | MIT（`apps/android-*` 為 AGPL-3.0-only，`apps/ios-wda` 為 BSD-3-Clause） |
| Language | TypeScript（另有 Rust crates） |
| 版本 | v0.7.10（2026-12-26 release） |
| 收錄日期 | 2026-12-28 |
