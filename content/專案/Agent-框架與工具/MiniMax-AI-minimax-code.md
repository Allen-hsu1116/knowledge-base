---
title: MiniMax Code
slug: MiniMax-AI-minimax-code
created: 2026-12-11
updated: 2026-12-13
stars: 2992
language: TypeScript
topics:
  - coding-agents
  - harness
  - context-engineering
  - acp
  - minimax
---

# MiniMax Code

> ⭐3.0k · MiniMax 開源的 Coding Agent harness 與本地 runtime（`mcode`）：終端 TUI、headless CLI、TS／Python SDK、ACP server，主打「同品質下比 Claude Code 少用 57% token」。

## 快速導航

- 🔗 [[Coding-Agent-CLI]]
- 🔗 [[harness-engineering]]
- 🔗 [[context-engineering-basics]]
- 🔗 [[anthropics-claude-code]]
- 🔗 [[MCP]]

## 是什麼

MiniMax Code（指令 `mcode`，收錄時 v0.8.5）是 MiniMax 官方開源的終端 Coding Agent，同時把底層的 agentic runtime 一起放出來：同一個本地 runtime 與 session store 可以被互動式 TUI、CI 用的 `mcode exec`、程式碼審查用的 `mcode exec review`、TypeScript／Python SDK，以及 Agent Client Protocol（ACP）編輯器（Zed、JetBrains、Neovim 等）共同驅動。模型可以用 MiniMax 帳號／Token Plan，也可以 BYOK 接 OpenAI Completions、OpenAI Responses、Anthropic Messages、Gemini 四種協議的任意端點。

這個 repo 的重點其實是它的技術報告《MiniMax Code: Harness Engineering for Agent Efficiency》（arXiv:2612.13801）。團隊用同一個 M4 模型 checkpoint 跑 8 個主流 coding harness、230 個任務，發現頂尖分數相近，但每題 token 成本差了將近 3 倍——證明 harness 不是「薄薄一層包裝」。他們提出「整體系統效率」：在品質不劣化的前提下，每單位稀缺資源（token 與人的注意力）能產出多少被接受的工作，並拆成 Token 效率、注意力效率、槓桿效率三層。

依官方報告，MiniMax Code 在 Pareto 前緣上：品質追平 Claude Code，token 少用 57%。這是官方自測數字，非第三方驗證。另外 0.8.5 也開源了長時程協調 Agent「Bunny」（AI Chief），但正式版目前受帳號灰度控制，原始碼建置可自行開啟。桌面 App 的 UI 原始碼不在此 repo 內。

## 核心特色

- **Programmatic Tool Calling（PTC，預設開啟）**：Agent 不是一輪呼叫一個工具，而是在嵌入的 QuickJS WebAssembly 沙箱寫 JavaScript，一次批次平行呼叫 `read`／`grep`／`glob`／`web_fetch`，在本地過濾大輸出後只把精簡結果送回 context；可用 `--no-ptc` 關閉。
- **快取友善的 Context Engineering**：依 token 預算自動壓縮（可指定專用壓縮模型、重用 prompt cache 前綴），摘要時保留可直接複製的指令與「已排除的死路」；`/context`、`/compact`、`/fork`、`/rewind` 隨時檢查與重塑歷史。
- **多 Agent 與長時程任務**：內建 `explore`／`worker`／`verifier` 子 Agent，背景 shell 最長 24 小時；`/btw` 在長任務執行中問旁支問題而不污染主對話；Plan Mode、`/goal` 有 token 預算的自主目標模式、`/advisor` 第二模型架構審查。
- **Bunny 協調器（Preview）**：SQLite 工作狀態帳本＋分段壓縮，用 Spaces 管理平行工作線、Assignments 委派背景任務、`/library` 瀏覽交付物。
- **多介面同一 runtime**：TUI、headless CLI（支援 `--output-schema` 結構化輸出）、零依賴 TS SDK、Python SDK（async／sync）、ACP server。
- **MCP 與擴充**：遠端 MCP OAuth、超過 64 個 MCP 工具時改用 `tool_search` 按需載入 schema；Plugin V1 規格、Hooks、受控 headless Chrome `run_script`、可還原的刪除保護與 OS 層沙箱。
- **韌性**：統一重試預算（尊重 `Retry-After`）、串流中斷恢復、重複迴圈偵測、推理耗盡輸出預算時自動重試。

## 怎麼用

### 安裝

```bash
# macOS / Linux / WSL（官方安裝腳本，不需 sudo）
curl -fsSL https://filecdn.minimax.chat/public/install.sh | bash

# 或用 npm（需 Node.js 22.19+ / 24.2+ / 25 / 26）
npm install -g @minimax-ai/code@latest --registry=https://registry.npmjs.org/ \
  --ignore-scripts=false --include=optional --allow-scripts=@minimax-ai/code,better-sqlite3

mcode --version
```

### 登入或 BYOK

```bash
mcode login                  # 中國區帳號
mcode login --region global  # 國際帳號

# 或自帶 API key（不需 MiniMax 帳號）
mcode provider add --name my-provider --base-url https://example.com/v1 \
  --api-format anthropic-messages --model my-model \
  --api-key-env MCODE_PROVIDER_API_KEY --use
```

### 日常使用

```bash
cd /path/to/project
mcode init .                                     # 產生 AGENTS.md
mcode "找出失敗的測試並修好"                       # 互動式 TUI
mcode exec --permission smart --output-format stream-json "Fix lint errors"  # CI
mcode exec review -o review-report.md            # 審查未提交變更
npx -y @minimax-ai/code-acp@latest acp           # 給 ACP 編輯器用
```

> 本頁指令依官方 README 整理，收錄時未在本機實際執行。使用 Token Plan 需要帳號有額度；BYOK 模型呼叫會產生費用。

## 跟其他方案的關係

| 方案 | Stars | 類型 | 模型 | 特色 |
|------|-------|------|------|------|
| **MiniMax Code** | ⭐3.0k | 開源 harness＋runtime | MiniMax／4 協議 BYOK | PTC、token 效率、Bunny 協調器、ACP |
| [[anthropics-claude-code\|Claude Code]] | ⭐127.9k | 官方終端 Coding Agent | Claude | 報告中的品質對照基準 |
| [[anomalyco-opencode\|OpenCode]] | ⭐174.1k | 開源終端 Coding Agent | 多供應商 | 社群生態大 |
| [[MoonshotAI-kimi-cli\|Kimi CLI]] | ⭐9.5k | 模型廠商官方 CLI | Kimi 為主 | 同屬中國模型廠自家 harness |
| [[QwenLM-qwen-code\|qwen-code]] | ⭐29.8k | 多協議開源 Coding Agent | Qwen 為主 | 終端＋SDK＋daemon |
| [[deepseek-ai-deepseek-harness\|DeepSeek Harness]] | ⭐190.8k | 模型廠 harness | DeepSeek | 同樣把 harness 當一級工程 |

「少 57% token」與 Pareto 前緣為 MiniMax 技術報告的自測結果；表格定位為依各專案 README 整理的編輯分析，非實測。

← [[Coding-Agent-CLI]] · [[harness-engineering]] · [[context-engineering-basics]] · [[MCP]] · [[AI-Agent]]

## 來源

- GitHub: <https://github.com/MiniMax-AI/minimax-code>
- 技術報告：<https://arxiv.org/abs/2612.13801>
- 官網下載：<https://code.minimax.io/about>
- 原始 README: `raw/2026-12-11-MiniMax-AI-minimax-code.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | [MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code) |
| Stars | ⭐2,992（2026-12-11 快照） |
| License | MIT（第一方程式碼；個別檔案／套件授權另計） |
| Language | TypeScript |
| 最新版本 | v0.8.5（2026-12-07） |
| 收錄日期 | 2026-12-11 |
