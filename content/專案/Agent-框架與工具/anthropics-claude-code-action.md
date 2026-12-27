---
title: "Claude Code Action"
slug: anthropics-claude-code-action
created: 2026-12-27
updated: 2026-12-27
stars: 11021
language: TypeScript
topics: ["Coding-Agent-CLI", "workflow-automation", "AI-Agent", "GitHub Actions", "code-review"]
---

# Claude Code Action

> ⭐11k · Anthropic 官方 GitHub Action：在 PR／Issue 留言 `@claude`、指派或貼標籤就喚醒 Claude Code，在你自己的 GitHub runner 上回答問題、做 Code Review、直接改程式開分支；也能用 `prompt` 跑排程或自動化工作流，支援 Anthropic API、Bedrock、Vertex AI、Microsoft Foundry。

## 快速導航

- 💻 [[Coding-Agent-CLI]] — 底層就是 Claude Code CLI，`claude_args` 直接透傳 CLI 參數
- 🤖 [[anthropics-claude-code\|Claude Code]] — 本地 CLI 版本；本 Action 是它的 CI／協作入口
- ⚙️ [[workflow-automation]] — 排程維護、Issue 分類、文件同步等自動化工作流
- 🧰 [[actions-checkout\|actions/checkout]] — 典型 workflow 的前置步驟
- 🔐 [[prompt-security\|Prompt 安全]] — 公開 repo 的外部留言可能夾帶 Prompt Injection

## 是什麼

Claude Code Action 是 Anthropic 維護的通用型 GitHub Action，把 [[anthropics-claude-code\|Claude Code]] 搬進 GitHub 的 PR 與 Issue 流程。安裝後，團隊成員只要在留言裡 `@claude`、把 Issue 指派給設定的帳號、或貼上指定標籤，Action 就會在 GitHub Actions runner 上啟動 Claude Code：讀 repo、回答架構問題、審查 PR 差異、甚至直接實作修正並推到 `claude/` 開頭的分支，最後在留言中以勾選清單即時回報進度。

它的特色是「**智慧模式偵測**」：同一個 Action 會依 workflow 觸發情境自己判斷要進入互動模式（回應 @ 提及）還是自動化模式（有明確 `prompt`，例如排程 job 或 PR 開啟時自動審查），不需要額外設定。v1.0 把設定簡化成兩個主要輸入：`prompt` 與 `claude_args`，後者直接對應 Claude Code CLI 參數（如 `--max-turns`、`--model`），與 Claude Code SDK 保持一致。

執行完全發生在**你自己的 runner**，程式碼不會送到 Anthropic 以外的第三方；模型呼叫則走你選的供應商：Anthropic 直連（API key、Claude Code OAuth token，或 GitHub OIDC 的 Workload Identity Federation）、Amazon Bedrock、Google Vertex AI、Microsoft Foundry。最簡單的安裝方式是在本地 `claude` 裡執行 `/install-github-app`，它會引導安裝 GitHub App 並設好 secrets。

## 核心特色

- **多種觸發方式**：`trigger_phrase`（預設 `@claude`）、`assignee_trigger`、`label_trigger`，以及 `issues`／`pull_request_review` 等事件；也可用 `allowed_bots` 允許 Dependabot／Renovate 觸發。
- **互動＋自動化雙模式**：沒有 `prompt` 時回應留言；有 `prompt` 時變成自動化任務（自動 PR Review、排程健康檢查、Issue 分類貼標、文件同步、OWASP 取向的資安審查）。
- **Code Review 與實作**：分析 PR diff、行內留言建議，附「Fix this」連結可一鍵在 Claude Code 開啟修正；能實作小修、重構、甚至新功能並開分支。
- **進度追蹤與 Sticky Comment**：勾選清單隨任務進行即時更新；`use_sticky_comment` 讓 PR 只保留一則總結留言。
- **結構化輸出**：可要求驗證過的 JSON 結果，自動變成 GitHub Action outputs，串接後續 job。
- **行內留言分類**：`classify_inline_comments` 預設以 Haiku 把子 Agent 的測試性留言濾掉，只發真正的 review。
- **Plugins 與 MCP**：`plugin_marketplaces`／`plugins` 安裝 Claude Code plugins，可設定 MCP servers、權限、環境變數，`settings` 注入 Claude Code 設定。
- **安全選項**：`use_commit_signing` 透過 GitHub API 簽章 commit、`additional_permissions` 僅開放 `actions: read`、`base_branch` 控制哪些檔案從 base branch 讀取。

## 怎麼用

最快：在本地 Claude Code 執行（需 repo admin、Anthropic 直連用戶）：

```bash
claude
# 在 Claude Code 裡輸入
/install-github-app
```

手動：新增 `.github/workflows/claude.yml`：

```yaml
name: Claude Assistant
on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]
  issues:
    types: [opened, assigned, labeled]
  pull_request_review:
    types: [submitted]

jobs:
  claude-response:
    runs-on: ubuntu-latest
    steps:
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          # claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
          # prompt: "Review this PR for security issues"
          # claude_args: |
          #   --max-turns 10
```

之後在 PR 或 Issue 留言 `@claude 幫我看這段為什麼會 race condition` 即可。v0.x 使用者請照官方 Migration Guide 升級；Bedrock／Vertex／Foundry 設定見 `docs/cloud-providers.md`。⚠️ 公開 repo 要注意誰能觸發（外部貢獻者留言可能含 Prompt Injection），並限制 runner 權限與 secrets。本頁依 README 與 docs/usage.md 整理，未實機測試。

## 跟其他方案的關係

| 方案 | 定位 | 與 Claude Code Action 的差異 |
|---|---|---|
| Claude Code Action | GitHub PR／Issue 內的 Claude Code | 跑在自己的 runner，@ 提及／指派／標籤／排程觸發 |
| [[anthropics-claude-code\|Claude Code]] | 本地終端機 Coding Agent | 互動式開發；Action 是同一引擎的 CI 協作入口 |
| [[openai-codex-security\|Codex Security]] | OpenAI 的程式碼資安掃描 | 專注弱點；Claude Code Action 是通用助手，可透過 prompt 做資安審查 |
| [[promptfoo-promptfoo\|Promptfoo]] | LLM 評測與紅隊，也常放 CI | 測的是 LLM 應用本身；本 Action 是用 LLM 改你的程式 |
| [[github-copilot-sdk\|GitHub Copilot SDK]] | GitHub 官方 Agent 嵌入 SDK | Copilot 生態；本 Action 是 Anthropic 生態、可選雲端供應商 |
| [[actions-runner-images\|Runner Images]] | GitHub hosted runner 映像 | 本 Action 實際執行的環境 |

← [[Coding-Agent-CLI]] · [[anthropics-claude-code]] · [[workflow-automation]] · [[AI-Agent]] · [[prompt-security]]

## 來源

- GitHub：https://github.com/anthropics/claude-code-action
- Usage 文件：https://github.com/anthropics/claude-code-action/blob/main/docs/usage.md
- Solutions Guide：https://github.com/anthropics/claude-code-action/blob/main/docs/solutions.md
- Raw 檔案：`raw/2026-12-27-anthropics-claude-code-action.md`（含 README 與 docs/usage.md）
- API metadata：`raw/2026-12-27-anthropics-claude-code-action.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/anthropics/claude-code-action |
| **Stars** | ⭐11,021 |
| **License** | MIT |
| **Language** | TypeScript |
| **最新版本** | v1（2025-08-26 起的 v1 系列） |
| **收錄日期** | 2026-12-27 |
