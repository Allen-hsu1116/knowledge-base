---
title: "dsh-TUI"
slug: ccch1mneyyy-dsh-TUI
created: 2026-12-26
updated: 2026-12-26
stars: 9667
language: TypeScript
topics: ["Coding-Agent-CLI", "harness-engineering", "AI-Agent", "deepseek-harness", "tui"]
---

# dsh-TUI

> ⭐9.7k · DeepSeek Harness（DSH）官方首推的社群終端介面插件：Ink＋React 打造的分割工作區、串流思考、並排 diff 卡與 Agent Teams 側欄，一個 TUI 可切換 DSH／Claude／Codex 與多個 ACP Agent 核心，附像素鯨魚吉祥物。

## 快速導航

- 🧩 [[deepseek-ai-deepseek-harness|DeepSeek Harness]] — dsh-TUI 掛載在 DSH profile 裡的插件，預設核心就是 DSH
- 💻 [[Coding-Agent-CLI]] — 把 Claude Code、Codex、OpenCode、Gemini 等終端 Coding Agent 統一在同一個介面
- 🧱 [[harness-engineering]] — 「後端中立核心 + 各家翻譯器」的分層設計，session log 才是唯一真相
- 📱 [[ccch1mneyyy-dsh-Go|DSH Go]] — 同作者的手機版客戶端，吉祥物共用
- 🛡 [[sandbox]] — TUI 本身不提供沙箱，權限邊界來自 DSH 的 permission presets

## 是什麼

dsh-TUI 是 [[deepseek-ai-deepseek-harness|DeepSeek Harness（DSH）]] 的**社群終端 UI 插件**，作者 ccch1mneyyy 同時也做了手機版 [[ccch1mneyyy-dsh-Go|DSH Go]]。README 表示它是第一個被 DSH 官方負責人推薦、上過官方微信公眾號的社群插件，並曾登上 GitHub Trending TypeScript 日榜第 7。它以 npm 套件 `@deepseek-harness-tui/dsh-tui` 發佈，裝好後用 `dsh-tui`（或簡寫 `dst`）啟動，2026-12-25 發佈 v0.21.4。

技術上它是一個 Cordis 插件：`src/index.ts` 宣告插件契約，`dsh-adapter` 負責組裝服務、建立或恢復 Agent session、掛載 React，最後經由自家的 Ink 分支＋Yoga 排版做差分輸出到 ANSI 終端。關鍵設計是一層**後端中立的 `AgentSession` 核心**——DSH、Claude（透過 Claude Agent SDK）、Codex（驅動使用者自己的 app-server）各有翻譯器，把事件投影成同一種 `AgentEvent`，所以介面一份、核心可以 `/kernel` 隨時切換。

它也很強調「**session log 是唯一真相**」：TUI 不在 React 陣列裡另存一份對話，Claude 跟著 CLI transcript、Codex 跟著官方 `$CODEX_HOME` 的 thread／turn 存檔、DSH 跟著 `session/event` 紀錄；長對話超出視窗時舊列會折疊成預覽，需要時再從事件還原。工具結果一律用 `callId` 關聯而不是猜陣列位置，這讓 rewind、resume、fork、compact 都能正確重建。

## 核心特色

- **分割工作區**：串流思考、並排 diff 卡、`Ctrl+B` 可調寬的側欄（9 個內建面板，搭配 timeline 插件還有任務時間軸）、可點擊的時間軸、分段 context 用量條與即時 TPS 計。
- **一個介面、多個核心**：`/kernel` 在 DSH、Claude、Codex 間切換，各有品牌主題；也支援 ACP Agent：`acp-agy`（Antigravity）、`acp-opencode`、`acp-gemini`、`acp-qwen`、`acp-pi`，功能依 Agent 宣告的能力而定。
- **唯讀匯入舊對話**：`dsh-tui migrate` 可從 Claude Code、Codex、OMP、zcode、Grok Build 匯入歷史，不改動原始資料。
- **Agent Teams**：`/team` 開多 Agent 團隊並在側欄看各成員狀態。
- **終端多媒體**：渲染 Mermaid、LaTeX，支援 Kitty／Sixel 圖片協定，不支援時退回彩色半格縮圖；滑鼠互動、通知。
- **主題與插件生態**：Mist Blue／Sakura Pink 兩大主題家族（各含亮、暗、16 色 ANSI），`~/.dsh-tui/themes/` 放 JSON 自訂；`/plugin install` 可從本地路徑、git URL 或 npm 套件安裝擴充。
- **自動化與維運**：`dst -p "task"` 無頭執行、`dsh-tui update` 一鍵對齊升級、`doctor` 預檢、`safe` 救援模式。
- **權限介面**：實作工具層級的審批面板，`/permission` 切換 DSH 的 permission preset；切換失敗時會大聲報錯而不是把指令丟給模型。

## 怎麼用

CLI 安裝（Node `^24.22.3 || >=26.13.1`、pnpm ≥10）：

```bash
npm install -g @deepseek-ai/dsh @deepseek-harness-tui/dsh-tui
dsh-tui          # 或簡寫 dst
# 登入：在 TUI 內用 /auth 或 /provider，或先設定環境變數
export DEEPSEEK_API_KEY=...
```

常用操作：

```text
/model  /kernel  /resume  /team  /settings   # 模型、切換核心、session 管理、Agent Teams、設定
Ctrl+B 側欄 · Ctrl+O 展開細節 · Ctrl+R 專案歷史搜尋 · Esc×2 rewind · ? 全部快捷鍵
dsh-tui migrate claude                       # 唯讀匯入 Claude Code 歷史
dst -p "幫我把 README 翻成英文"               # 無頭自動化
/plugin install @scope/package@1.2.3         # 安裝插件
```

Windows 有離線一鍵安裝檔 `dsh-tui-setup-win-x64.exe`（內含 Node 與 DSH）。⚠️ **Windows 預設 profile 是 `danger-full-access` + `never` 審批**（因為目前沒有可用的本地沙箱後端），在含敏感憑證或不信任的 repo 前先收緊權限；非 Windows 預設是 `workspace-write` + `ask`。MCP、shell、檔案工具都應視為程式碼執行面。本頁依 README 與 architecture 文件整理，未實機測試。

## 跟其他方案的關係

| 方案 | 定位 | 與 dsh-TUI 的差異 |
|---|---|---|
| dsh-TUI | DSH 社群終端 UI 插件，多核心 | 一個 TUI 包 DSH／Claude／Codex／ACP Agent，強調 session log 為真相 |
| [[deepseek-ai-deepseek-harness\|DeepSeek Harness]] | 官方開源 Agent Harness | dsh-TUI 的底層引擎與權限來源；官方提供 Web＋Headless |
| [[ccch1mneyyy-dsh-Go\|DSH Go]] | 同作者的手機 App | 手機本機跑 DSH／遙控電腦；dsh-TUI 是桌面終端 |
| [[anthropics-claude-code\|Claude Code]] | Anthropic 官方終端 Coding Agent | dsh-TUI 可把它當核心之一（Claude Agent SDK），並唯讀匯入其歷史 |
| [[openai-codex\|Codex CLI]] | OpenAI 官方終端 Coding Agent | dsh-TUI 透過 Codex app-server 驅動，不內建 SDK |
| [[anomalyco-opencode\|OpenCode]] | 開源終端 Coding Agent | 自帶 TUI；在 dsh-TUI 裡以 `acp-opencode` 後端出現 |
| [[esengine-DeepSeek-Reasonix\|DeepSeek Reasonix]] | DeepSeek 生態 Agent 工具 | 同屬 DeepSeek 周邊；dsh-TUI 專注介面層 |

← [[deepseek-ai-deepseek-harness]] · [[Coding-Agent-CLI]] · [[harness-engineering]] · [[AI-Agent]] · [[ccch1mneyyy-dsh-Go]] · [[sandbox]]

## 來源

- GitHub：https://github.com/ccch1mneyyy/dsh-TUI
- 官網：https://tui.chimneys.ai/
- 架構文件：https://github.com/ccch1mneyyy/dsh-TUI/blob/main/docs/architecture.en.md
- npm：https://www.npmjs.com/package/@deepseek-harness-tui/dsh-tui
- Raw 檔案：`raw/2026-12-26-ccch1mneyyy-dsh-TUI.md`
- API metadata：`raw/2026-12-26-ccch1mneyyy-dsh-TUI.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/ccch1mneyyy/dsh-TUI |
| **Stars** | ⭐9,667 |
| **License** | MIT（像素鯨魚素材來自 lhh010/dsh-ui-whale，BSD-3-Clause） |
| **Language** | TypeScript（Ink＋React） |
| **最新版本** | v0.21.4（2026-12-25） |
| **收錄日期** | 2026-12-26 |
