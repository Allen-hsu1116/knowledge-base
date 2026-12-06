---
title: "Figma MCP Server Guide"
slug: figma-mcp-server-guide
created: 2026-12-06
updated: 2026-12-06
stars: 2396
language: zh-TW
topics: ["MCP", "AI-Skills", "frontend-design", "Coding-Agent-CLI"]
---

# Figma MCP Server Guide

> ⭐2.4k · Figma 官方的 MCP server 使用指南與外掛套件：把設計稿脈絡交給 AI Agent 產生程式碼，還能反過來寫回 Figma 畫布。

## 快速導航

- 🔌 [[MCP]] — 遠端 Streamable HTTP server `https://mcp.figma.com/mcp`，各 MCP 客戶端都能接
- 🛠 [[AI-Skills]] — repo 內附 Figma 外掛的 Agent Skills（design-to-code、Code Connect、generate-library 等）
- 🎨 [[frontend-design]] — 設計稿 → 程式碼、設計系統 token 與元件重用
- 💻 [[Coding-Agent-CLI]] — Claude Code、Cursor、VS Code Copilot、Gemini CLI 的安裝方式
- 🧩 [[Figma-Skills]] — OpenAI skills 版本的 Figma 技能，可對照

## 是什麼

這是 Figma 官方維護的 repo，說明如何把 **Figma MCP server** 接到各種 AI 編輯器與 Coding Agent。MCP server 會把 Figma 設計稿中的結構化資訊（版面、元件、變數、樣式）交給 Agent，讓它依設計稿產生程式碼；遠端版本還支援「寫入畫布」，Agent 能用你的設計系統在 Figma 檔案裡直接建立或修改 frame、元件、變數與 auto layout（beta 期間免費，官方表示之後會改為按用量付費）。

repo 本身同時是多平台外掛套件：根目錄有 `.claude-plugin`、`.cursor-plugin`、`.antigravity-plugin`、`gemini-extension.json`、`figma-power` 等設定，以及 `skills/` 目錄下約 18 個技能（如 `figma-design-to-code`、`figma-code-connect`、`figma-generate-library`、`figma-use-figjam`、`figma-use-slides`、`figma-swiftui`、`figma-implement-motion`）。另有不隨外掛發佈的 workflow skills，例如把 UI 錄影轉成 Figma 註解分鏡、把 PRD 轉成 FigJam 專案規劃板。

README 後半是「MCP 最佳實務」：怎麼整理 Figma 檔讓輸出更好、怎麼寫 prompt、何時明確指定工具，以及可直接貼進 CLAUDE.md／Cursor rules 的專案規則範本。需要注意的是使用限制：Starter 方案或 View／Collab 座位每月只有 6 次工具呼叫，Dev／Full 座位則套用 Figma REST API Tier 1 的每分鐘限制。

## 核心特色

- **設計脈絡工具**：`get_design_context` 回傳選取節點的 React + Tailwind 結構化表示，`get_variable_defs` 抽出顏色、間距、字體等變數，另有 `get_metadata`（節點地圖）與 `get_screenshot`（視覺參考）。
- **寫入畫布（僅遠端 server）**：Agent 可直接在 Figma 建立／修改原生內容，以設計系統為唯一真相來源；圖片不足時可用 `generate_image`（耗 Figma AI 點數，需告知使用者）。
- **Code Connect**：把 Figma 元件對應到 codebase 實際元件，生成的程式碼會重用你的元件而不是猜。
- **網頁 → Figma（逐步開放中）**：從 Coding Agent 擷取或轉換網頁成 Figma 設計。
- **Make 專案脈絡**：透過 MCP resources 能力，直接把 Figma Make 原型的檔案拉進 Agent，延伸成正式程式碼（需客戶端支援 resources）。
- **多客戶端外掛化**：Claude Code、Cursor 以 plugin 一次裝好 MCP 設定 + skills + rules；Gemini CLI 以 extension 安裝；其他支援 Streamable HTTP 的客戶端可手動設定。

## 怎麼用

```bash
# Claude Code：安裝官方外掛（含 MCP 設定與 Skills）
claude plugin install figma@claude-plugins-official

# 或只加 MCP server
claude mcp add --transport http figma https://mcp.figma.com/mcp

# Gemini CLI
gemini extensions install https://github.com/figma/mcp-server-guide
# 進入 gemini 後執行 /mcp auth figma
```

Cursor 在 Agent 對話輸入 `/add-plugin figma`；VS Code 用 `MCP: Add Server` → HTTP → 填入 `https://mcp.figma.com/mcp`（需 GitHub Copilot）。使用時複製 Figma frame／layer 的連結貼給 Agent，它會從網址取出 node-id 呼叫工具。

官方建議的固定流程（可寫進專案規則）：`get_design_context` →（太大時）`get_metadata` 再分段抓 → `get_screenshot` → 下載素材 → 轉成專案慣例與 token → 與 Figma 比對 1:1。大畫面要拆成元件逐一生成，避免 context 爆掉。本頁依 README 整理，未實測。

## 跟其他方案的關係

| 方案 | 定位 | 與 Figma MCP Server Guide 的差異 |
|---|---|---|
| Figma MCP Server Guide | Figma 官方 MCP + 外掛 + Skills | 官方資料來源、可寫回畫布、有座位與速率限制 |
| [[Figma-Skills\|Figma Skills]] | OpenAI skills 中的 Figma 技能 | 只是技能說明層，仍依賴 Figma MCP 提供資料 |
| [[google-labs-code-stitch-skills\|Stitch Design Skills]] | Google Stitch 設計操作技能 | 綁 Stitch 生態；Figma 版綁 Figma 檔與 Code Connect |
| [[ChromeDevTools-chrome-devtools-mcp\|Chrome DevTools MCP]] | 瀏覽器除錯 MCP | 驗證實際頁面；可與 Figma MCP 搭配做設計還原比對 |
| [[nexu-io-open-design\|Open Design]] | 開源 AI 設計工具 | 不依賴 Figma 帳號；Figma 方案勝在既有設計系統資產 |

## 相關概念

← [[MCP]] · [[AI-Skills]] · [[frontend-design]] · [[Coding-Agent-CLI]] · [[Figma-Skills]]

## 來源

- GitHub：https://github.com/figma/mcp-server-guide
- Figma MCP 開發者文件：https://developers.figma.com/docs/figma-mcp-server/
- Figma Help Center 指南：https://help.figma.com/hc/en-us/articles/32132100833559-Guide-to-the-Dev-Mode-MCP-Server
- Raw 檔案：`raw/2026-12-06-figma-mcp-server-guide.md`
- API metadata：`raw/2026-12-06-figma-mcp-server-guide.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/figma/mcp-server-guide |
| **Stars** | ⭐2,396 |
| **License** | 未標示（無 LICENSE 檔；使用需同意 Figma Developer Terms） |
| **Language** | Python（另含 JavaScript） |
| **收錄日期** | 2026-12-06 |
