---
title: Khazix Skills（卡茲克 AI Skills 合集）
slug: KKKKhazix-khazix-skills
created: 2026-12-12
updated: 2026-12-13
stars: 23459
language: Python
topics:
  - agent-skills
  - claude-code
  - codex
  - multi-model
  - vibe-coding
---

# Khazix Skills（卡茲克 AI Skills 合集）

> ⭐23.5k · 中文 AI 自媒體「數字生命卡茲克」開源的 7 個日用 Agent Skills：多模型協作（agent-cast）、長程目標任務書（leader）、磁碟清理、AI 日報、文件／記憶收尾（neat-freak）、橫縱分析研究報告與個人寫作風格。

## 快速導航

- 🔗 [[AI-Skills]]
- 🔗 [[agentskills-agentskills]]
- 🔗 [[harness-engineering]]
- 🔗 [[Coding-Agent-CLI]]
- 🔗 [[llm-knowledge-base]]

## 是什麼

khazix-skills 是中文 AI 圈知名作者「數字生命卡茲克」把自己每天實際在用、已在專案裡跑過一段時間的 Skills 開源出來的合集。每個 Skill 都是遵循 [[agentskills-agentskills|Agent Skills 開放標準]] 的資料夾（`SKILL.md`＋腳本＋參考資料），Claude Code、Codex、Cursor、Qoder、Kimi Code、CodeBuddy 等 40+ 支援該標準的 Agent 都能直接載入。

跟大廠的「平台知識包」型 Skills 不同，這套偏向「個人工作流的方法論封裝」：怎麼讓不同模型互相審查（agent-cast）、怎麼替 `/goal` 長程模式寫一份不會跑偏的目標任務書（leader）、怎麼在任務收尾時把文件／CLAUDE.md／Agent 記憶對齊避免「記憶腦腐」（neat-freak）。它也是少數把「反作弊、地界、取捨」這類 Harness 思維直接寫成可執行 Skill 的中文專案。

整個 repo 以 `.claude-plugin/marketplace.json` 打包成一個 plugin，可在 Claude Code 與 Codex 以 marketplace 方式安裝並跟版本更新；PR 都會在 Ubuntu／macOS／Windows 三端跑 validate 測試，只有安裝內容改變才發 release。

## 核心特色

- **agent-cast（多模型協作）**：讓目前的主助手隨時叫本機其他 CLI Agent（Codex、Claude Code、Gemini CLI、OpenCode、Hermes Agent、Qwen Code、Kimi Code、MiniMax Code、DeepSeek Harness 等 15 種，含 ACP 接入）來獨立出方案、挑毛病、在獨立副本裡實作或審查未提交改動；主助手保留最終決定權。純 Python 3.9+、零依賴，設定存在 `~/.config/agent-cast/`，不存密鑰。
- **leader（目標任務書）**：把模糊想法轉成可貼進 `/goal` 模式、讓 AI 獨立跑數小時的任務書。核心是「目標七問」：目的、完成態、證據、反作弊、地界、取捨、未知，外加「第零問」先實地跑一遍 codebase 驗證文件。強調「Goal 指方向，Harness 規定哪些路不能走」。
- **neat-freak（/neat 收尾）**：任務結束時把本次改動同步到 CLAUDE.md／AGENTS.md、docs／README、Agent 記憶三層，並審計規則是否真的被執行；預設不亂刪，未經同意只列清單。
- **hv-analysis（橫縱分析法）**：縱向追研究對象從誕生到現在的演變、橫向比較同期競品，交叉產出 1–3 萬字 PDF＋Markdown 研究報告，每個關鍵事實標註來源與信源等級。
- **storage-analyzer**：整機磁碟掃描並產生互動 HTML 報告，🟢🟡🔴 三色分級決定可刪／移垃圾桶／禁動；本機隨機埠＋一次性口令，閒置 30 分鐘自動退出。
- **aihot**：免 API Key 查 aihot.news 的 AI 日報、熱點事件來龍去脈、Codex／Claude 額度重置動態。
- **khazix-writer**：作者本人的公眾號寫作風格規則＋四層自檢＋禁用詞（「賦能、抓手、閉環」等），且不替使用者捏造親身經歷。

## 怎麼用

### 在 Agent 裡用自然語言安裝單一 Skill

```text
帮我安装这个 skill：https://github.com/KKKKhazix/khazix-skills/tree/main/agent-cast
```

### 手動安裝（整個資料夾一起放，別只複製 SKILL.md）

```bash
git clone https://github.com/KKKKhazix/khazix-skills.git
cp -r khazix-skills/leader ~/.claude/skills/        # Claude Code 全域
cp -r khazix-skills/neat-freak ~/.agents/skills/    # Codex / Gemini CLI / Copilot 等
```

### 以 plugin 形式安裝全部 7 個

```text
# Claude Code
/plugin marketplace add KKKKhazix/khazix-skills
/plugin install khazix-skills@khazix-skills
```

```bash
# Codex
codex plugin marketplace add KKKKhazix/khazix-skills
codex plugin add khazix-skills@khazix-skills
```

plugin 安裝的 Skill 會帶 `khazix-skills:` 前綴（如 `khazix-skills:leader`）；plugin 與手動擇一，避免重複。

> 本頁指令依官方 README 整理，收錄時未在本機實際執行。agent-cast 的「唯讀」只靠提示約束＋事後比對目錄，不是系統級隔離，官方明確提醒別拿來審查來路不明的 repo。

## 跟其他方案的關係

| 方案 | Stars | 類型 | 定位 | 差異 |
|------|-------|------|------|------|
| **khazix-skills** | ⭐23.5k | 個人日用 Skills 合集 | 多模型協作、長程目標、收尾、研究、寫作 | 中文方法論導向，附 plugin marketplace |
| [[mattpocock-skills\|Matt Pocock Skills]] | ⭐89.4k | 個人工程 Skills | 工程實踐、對齊、架構 | 同屬「個人方法論封裝」，偏 TS 工程 |
| [[anthropics-skills\|Anthropic Skills]] | ⭐179.1k | 官方範例庫 | 通用 | Skills 格式的參考實作 |
| [[ComposioHQ-awesome-claude-skills\|Awesome Claude Skills]] | ⭐64.6k | 策展列表 | 1000+ Skills 索引 | 列表而非可直接安裝的單一合集 |
| [[forcedotcom-sf-skills\|Salesforce Skills]] | ⭐1.3k | 廠商官方 Skills | Salesforce 平台開發 | 平台知識包，非個人工作流 |

此比較為依各專案 README 定位整理的編輯分析，非實測。leader 的「目標七問」可視為 [[harness-engineering]] 在「任務定義」層的實作；neat-freak 則對應 [[llm-knowledge-base]] 與 Agent 記憶的維護問題。

← [[AI-Skills]] · [[agentskills-agentskills]] · [[harness-engineering]] · [[Coding-Agent-CLI]]

## 來源

- GitHub: <https://github.com/KKKKhazix/khazix-skills>
- 原始 README: `raw/2026-12-12-KKKKhazix-khazix-skills.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) |
| Stars | ⭐23,459（2026-12-12 快照） |
| License | MIT |
| Language | Python |
| 建立日期 | 2026-04-06 |
| 收錄日期 | 2026-12-12 |
