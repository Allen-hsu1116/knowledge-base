---
title: "icm-architect"
slug: RinDig-icm-architect
created: 2026-12-07
updated: 2026-12-07
stars: 7318
language: zh-TW
topics: ["AI-Skills", "context-engineering-basics", "Context-Database", "harness-engineering"]
---

# icm-architect

> ⭐7.3k · 把任何流程、點子或問題設計成 ICM 工作區（用資料夾結構當 Agent 架構）的 Agent Skill，也能把既有資料夾、repo 或筆記庫重構成 ICM。

## 快速導航

- 🛠 [[AI-Skills]] — 遵循開放 Agent Skills（`SKILL.md`）格式，跨 Agent 通用
- 🧠 [[context-engineering-basics|Context Engineering]] — 用資料夾階層決定 Agent 在何時讀到哪些 context
- 🗂 [[Context-Database]] — 以檔案系統範式管理 Agent 上下文
- 🧱 [[harness-engineering]] — 用「結構」取代編排程式碼的 Harness 思路

## 是什麼

icm-architect 是一個 Agent Skill，實作論文〈Interpretable Context Methodology: Folder Structure as Agent Architecture〉（Van Clief & McDermott，arXiv 2603.16021）提出的 **ICM（可解讀上下文方法論）**。ICM 的核心主張是：**用結構取代編排程式碼**——編號資料夾承載順序、階層承載 context 範圍、純 Markdown 檔承載狀態。一個 Agent 只要在對的時間讀對的檔案，就能做到多 Agent 框架的事；而人打開任何資料夾，也能一眼看出系統目前的狀態。

這個 Skill 有兩種模式：**Build** 從你描述工作的方式中抽出既有的結構（階段、檢查點、哪些是穩定的、哪些每次都變），選一種形式，搭出能承載它的最小工作區；**Restructure** 則稽核既有資料夾，把每個檔案分類為 catalog／contract／factory／product／dead，找出誰指向它，先提遷移地圖給你核准，再遷移並驗證。

產出的工作區只是普通資料夾與 Markdown，以 `AGENTS.md` 當入口（大多數 Agent 預設會讀），其他工具只要一行指標檔指向它即可，完全不綁定廠商。這跟本知識庫本身「raw → wiki → index」的結構思路很像，也和 [[OthmanAdi-planning-with-files|Planning with Files]] 用檔案保存規劃狀態的作法同源。

## 核心特色

- **三個基本元件**：sequence（編號步驟，前一步輸出是下一步輸入）、shelf（同形檔案的資料夾）、catalog（往下指的小索引檔）。
- **五種可巢狀的形式**：Pipeline、Record library、Knowledge bundle（可從逐字稿與研究建構，每句引言都對回原始來源檢查）、Context map、System map。
- **每步都有檢查點**：由人、腳本或小模型把關，避免錯誤被下一步放大。
- **Walk test 驗收**：一個沒有記憶的 Agent 必須只靠檔案就能定位、行動並回報狀態，才算合格。
- **跨 Agent 可攜**：Codex、Gemini CLI、Hermes Agent、Claude Code、Cursor、GitHub Copilot 等讀 `SKILL.md` 的 Agent 都能用；沒有 shell 的 Agent 也能直接貼 `SKILL.md`。
- **選用工具腳本**：純標準庫 Python 3，檢查連結與輸入路徑、把工作區畫成互動圖、產生索引、核對引言。

## 怎麼用

資料夾名稱必須維持 `icm-architect`（Skill 名稱需與資料夾一致）：

```bash
git clone https://github.com/RinDig/icm-architect.git
# 一份放在 ~/.agents/skills/ 可同時服務 Codex 與 Gemini CLI
mkdir -p ~/.agents/skills && cp -r icm-architect ~/.agents/skills/
# Claude Code
mkdir -p ~/.claude/skills && cp -r icm-architect ~/.claude/skills/
# Hermes Agent：放到 ~/.hermes/skills/，或在 config 的 skills.external_dirs 加入 ~/.agents/skills
```

然後對 Agent 說「ICM this」、「structure this for agents」或「build me a workspace for X」。

倉庫內容：`SKILL.md`（方法本體，先載入）、`references/`（細節，需要時才讀）、`assets/templates/`（空白範本）、`scripts/`（可複製到工作區 `_tools/` 的檢查腳本）。本頁依 README 整理，未實際執行。

## 跟其他方案的關係

| 方案 | 定位 | 與 icm-architect 的差異 |
|---|---|---|
| icm-architect | 把流程設計成資料夾工作區的 Skill | 結構即架構；單 Agent + 檔案取代多 Agent 編排 |
| [[OthmanAdi-planning-with-files\|Planning with Files]] | 以檔案保存規劃與進度的 Skill | 專注單一任務的計畫檔；ICM 設計整個工作區形狀 |
| [[agentskills-agentskills\|Agent Skills 規格]] | 開放的 `SKILL.md` 格式 | icm-architect 是遵循此規格的一個 Skill |
| [[revfactory-harness\|revfactory/harness]] | 生成 Agent 團隊與 Skill 的 Harness | 走多 Agent 角色；ICM 主張用結構減少 Agent 數量 |
| [[basicmachines-co-basic-memory\|Basic Memory]] | Markdown 知識圖譜記憶 | 都是純 Markdown；Basic Memory 偏記憶檢索，ICM 偏工作流程結構 |
| CrewAI／LangGraph 類框架 | 以程式碼編排多 Agent | ICM 把順序與 context 範圍搬到資料夾，零程式碼 |

← [[AI-Skills]] · [[context-engineering-basics]] · [[Context-Database]] · [[harness-engineering]] · [[llm-knowledge-base]]

## 來源

- GitHub：https://github.com/RinDig/icm-architect
- 論文：https://arxiv.org/abs/2603.16021（Interpretable Context Methodology: Folder Structure as Agent Architecture）
- Raw 檔案：`raw/2026-12-07-RinDig-icm-architect.md`
- API metadata：`raw/2026-12-07-RinDig-icm-architect.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/RinDig/icm-architect |
| **Stars** | ⭐7,318 |
| **License** | MIT |
| **Language** | Python（腳本）＋ Markdown |
| **收錄日期** | 2026-12-07 |
