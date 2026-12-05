---
title: "OpenWorker"
slug: andrewyng-openworker
created: 2026-12-05
updated: 2026-12-05
stars: 20416
language: zh-TW
topics: ["AI-Agent", "harness-engineering", "sandbox", "MCP"]
---

# OpenWorker

> ⭐20.4k · Andrew Ng 團隊的本機優先 AI 同事桌面 App，加上可嵌入自家產品的 Harness SDK。

## 快速導航

- 🤖 [[AI-Agent]] — 桌面上的「AI 同事」型 Agent，可研究、寫作、審 PR 與跨工具執行任務
- 🧰 [[harness-engineering]] — Harness SDK 處理 agent loop、工具呼叫、核准、串流與持久 session
- 🔒 [[sandbox]] — 指令與檔案工具可在 NVIDIA OpenShell 或 macOS／Windows 平台沙箱中執行
- 🔌 [[MCP]] — 透過 MCP 擴充工具，並內建 25+ connectors
- 🧱 [[andrewyng-aisuite]] — 桌面 App 的 Python 引擎建構在 aisuite 之上

## 是什麼

OpenWorker 由兩部分組成：一是 **OpenWorker Desktop App**，一個在你電腦上執行的「AI 同事」，能把會議筆記整理成簡報、整理資料夾、掃描程式碼與相依套件的安全風險、審查 Pull Request，或從 Slack `@OpenWorker` 交派任務；二是 **OpenWorker Harness SDK**，讓開發者把同一套 agent loop、工具呼叫、核准、串流與持久 session 嵌入自己的桌面或 Web App。

這個專案原本在 [[andrewyng-aisuite]] 儲存庫內以 OpenCoworker 名稱開發，後來獨立成新 repo。桌面 App 的後端是 Python 本機 agent server（建構在 aisuite 上），前端是 React + Tauri；SDK 則另有 Rust 引擎，並提供 TypeScript（npm）與 Rust 兩種嵌入方式。

它的核心賣點是「治理即架構」：危險且不可逆的操作永遠需要人類核准、核准可以逐步升級成常駐規則、每次工具呼叫都留下包含核准來源的稽核紀錄，再加上可選的沙箱隔離。模型方面採 BYOK，可接 OpenAI、Anthropic、Gemini、OpenRouter，或透過 Ollama、LM Studio、llama.cpp、vLLM 跑本地模型。

## 核心特色

- **本機優先**：agent loop、對話、connector token 與模型金鑰都存在本機安全儲存區；唯一雲端元件是協助 connector OAuth 握手的小服務，也可完全不登入改用手動憑證。
- **四層治理設計**：(1) 硬性底線——危險操作一律交給人類；(2) 逐步取得的自主權——單次核准 → 常駐規則 → 設定 allowlist，皆可撤銷；(3) 稽核軌跡——記錄自動核准／使用者核准／拒絕及 reviewer 理由；(4) 沙箱隔離。
- **Auto-approve 審查模型**：自動模式由 reviewer model 放行例行動作、升級不確定動作；連續拒絕會觸發斷路器，把控制權交回人類。無人值守執行的請求只會停在 inbox 等待人類回覆。
- **沙箱選項**：每個 Agent 一個 NVIDIA OpenShell Linux 容器，只放 session 資料夾與網路 allowlist，模型金鑰與 connectors 留在牆外；macOS 可用內建沙箱、Windows 用隱藏本機帳號隔離。
- **跨工具工作**：GitHub、Slack、Email、行事曆等 25+ connectors，並可透過 MCP 增加工具；支援排程（晨報、週報）與語音輸入（Rust STT sidecar）。
- **Harness SDK**：`@openworkerai/harness-sdk` 由一個 Agent 起步，再擴充 sub-agents、teams、OpenShell 沙箱與可觀測性；另提供讓 Claude Code、Codex、Cursor 等 coding agent 協助開發的 app-building skill。
- **專職同事（Specialist coworkers）**：附特定工具與指示的角色，首批為安全類同事；提出的程式碼修補會重新掃描並經審查後才核准。

## 怎麼用

### 桌面 App

直接下載安裝檔（macOS Apple Silicon 已簽章公證；Windows 版尚未程式碼簽章，SmartScreen 會警告），開啟後在 **Settings → Models & Keys** 連接模型供應商或 Ollama，再指定工作資料夾開始第一個任務。

### Harness SDK

```bash
npm install @openworkerai/harness-sdk
```

### 從原始碼執行桌面 App

```bash
git clone https://github.com/andrewyng/openworker
cd openworker
bash packaging/setup_dev_env.sh            # 建立 .venv
.venv/bin/python -m coworker.server.run --cwd ~/some/project --port 8765
# 另開終端機
cd surfaces/gui && npm install && npm run dev   # 或 npm run tauri dev
```

需要 Python 3.10+、Node 20+ 與 Rust toolchain。獨立 server 會在 state 目錄產生每次啟動的 token 檔，直接呼叫 API 需帶 `X-OpenWorker-Token` header。

本頁依 README 整理，未在本機安裝或實測；目前為 open beta。

## 跟其他方案的關係

| 方案 | 定位 | 與 OpenWorker 的差異 |
|---|---|---|
| OpenWorker | 本機 AI 同事 App + Harness SDK | 治理（核准階梯、稽核、沙箱）內建於架構 |
| [[andrewyng-aisuite\|aisuite]] | 多供應商 LLM 統一介面與輕量 agents 層 | OpenWorker 的底層；想自己做 harness 從這裡開始 |
| [[NVIDIA-OpenShell\|OpenShell]] | Agent runtime 政策與沙箱 | OpenWorker 可選用它作為指令執行隔離層 |
| Claude Cowork／類似桌面 Agent | 商業桌面 AI 同事 | OpenWorker 開源、BYOK、可接本地模型 |
| [[Coding-Agent-CLI\|Coding Agent CLI]] | 終端機中的寫程式 Agent | OpenWorker 偏一般知識工作與跨工具任務 |

## 相關概念

← [[AI-Agent]] · [[harness-engineering]] · [[sandbox]] · [[MCP]] · [[self-hosted]]

## 來源

- GitHub：https://github.com/andrewyng/openworker
- Harness SDK 文件：https://github.com/andrewyng/openworker/blob/main/harness/README.md
- 官方網站：https://openworker.com
- Raw 檔案：`raw/2026-12-05-andrewyng-openworker.md`
- API metadata：`raw/2026-12-05-andrewyng-openworker.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/andrewyng/openworker |
| **Stars** | ⭐20,416 |
| **License** | MIT |
| **Language** | Python（另含 Rust／TypeScript） |
| **收錄日期** | 2026-12-05 |
