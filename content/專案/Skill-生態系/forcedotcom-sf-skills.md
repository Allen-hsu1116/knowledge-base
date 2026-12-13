---
title: Salesforce Skills（sf-skills）
slug: forcedotcom-sf-skills
created: 2026-12-11
updated: 2026-12-13
stars: 1345
language: Python
topics:
  - agent-skills
  - salesforce
  - claude-code-plugin
  - codex
  - mcp
---

# Salesforce Skills（sf-skills）

> ⭐1.3k · Salesforce 官方的 Agent Skills＋Plugins 函式庫：讓 Claude Code、Codex、Cursor、OpenCode 等直接產生並部署 Apex、Flow、LWC、Agentforce Agent 與 Lightning App。

## 快速導航

- 🔗 [[AI-Skills]]
- 🔗 [[agentskills-agentskills]]
- 🔗 [[anthropics-skills]]
- 🔗 [[MCP]]
- 🔗 [[Coding-Agent-CLI]]

## 是什麼

sf-skills 是 Salesforce（forcedotcom）維護的官方技能庫，依照開放的 Agent Skills 規格（agentskills.io）把 Salesforce 平台開發的常見工作流——建立自訂物件與欄位、寫 Apex、SOQL、Flow、Lightning Web Components、UI bundle、權限集、Agentforce Agent——包成一個個帶 `SKILL.md`、腳本與參考文件的資料夾，讓任何支援 Skills 的 Coding Agent 能照著做。

在 Skills 之上還有「builder plugins」：把技能和 Agent、Hooks、指令、MCP server 設定綁成一個外掛，由各客戶端依外掛 manifest 載入支援的部分。主力是 Salesforce Development plugin，提供建置、測試、部署到 Salesforce Platform 的共用工作流；官方示範用 Claude Code 與 Codex CLI 從一句自然語言需求一路做到 Lightning App 部署上線（各約 30 秒的加速剪輯）。

它針對 Salesforce 自家的 Agentforce Vibes 最佳化（自動安裝、自動更新），但也明確支援其他工具。官方提醒此庫變動頻繁，技能可能改名、重組或移除，不享有 GA 平台 API 的穩定性保證。這是很典型的「SaaS 大廠用 Skills 把自家平台知識餵給 Coding Agent」案例。

## 核心特色

- **涵蓋 Salesforce 全端開發**：Agentforce Agent、Lightning App、Flow、Apex、SOQL、LWC、UI bundle、物件／欄位、權限集等技能，例如 `platform-apex-generate`、`automation-flow-generate`。
- **符合開放 Agent Skills 規格**：每個技能是資料夾，含必要的 `SKILL.md`（YAML front matter＋指示），選用 `scripts/`、`references/`、`assets/`。
- **Builder Plugins**：`.claude-plugin/marketplace.json` 作為 Salesforce 外掛市集目錄，外掛打包技能＋Agent＋Hooks＋指令＋MCP 設定。
- **跨客戶端**：Agentforce Vibes 自動安裝；Claude Code、Codex（需 CLI 0.145.0+）可裝完整外掛；Cursor、OpenCode 等可用獨立技能。
- **範例 App 同步**：`samples/` 透過 GitHub Actions 每晚同步 npm 上的範例（如 React B2E 樣板），版本變動自動開 PR。
- **快速迭代**：外掛已到 Salesforce Development 2.5.0、repo release 1.74.0，更新頻率高。

## 怎麼用

### 獨立技能（任何支援 Skills 的工具）

```bash
npx skills add forcedotcom/sf-skills
```

### Claude Code／Codex 完整外掛

依官方文件安裝 Salesforce Development plugin：

- Claude Code：<https://developer.salesforce.com/docs/platform/salesforce-skills-plugins/guide/install-salesforce-development.html>
- Codex：見 `plugins/builder/salesforce-development/README.md` 的 Codex lifecycle support（需 Codex CLI 0.145.0+）

### 本地同步範例 App

```bash
git clone https://github.com/forcedotcom/sf-skills.git
cd sf-skills
npm install
npm run sync-react-b2e-sample
```

> 本頁指令依官方 README 整理，收錄時未在本機實際執行。實際部署需要可用的 Salesforce org 與 Salesforce CLI 環境。

## 跟其他方案的關係

| 方案 | Stars | 類型 | 範圍 | 特色 |
|------|-------|------|------|------|
| **sf-skills** | ⭐1.3k | 廠商官方技能＋外掛庫 | Salesforce 平台 | Apex／Flow／LWC／Agentforce，含 MCP 外掛 |
| [[anthropics-skills\|Anthropic Skills]] | ⭐179.1k | 官方技能範例庫 | 通用 | Skills 格式的發源參考 |
| [[agentskills-agentskills\|Agent Skills 規格]] | ⭐21.6k | 開放規格 | 通用 | sf-skills 遵循的格式 |
| [[google-skills\|Google Skills]] | ⭐9.6k | 廠商官方技能庫 | Google 生態 | 同屬大廠把平台知識包成 Skills |
| [[expo-skills\|Expo Skills]] | ⭐2.0k | 廠商官方技能庫 | Expo／React Native | 同類型的框架官方技能 |

此比較為依各專案 README 定位整理的編輯分析，非實測。

← [[AI-Skills]] · [[agentskills-agentskills]] · [[MCP]] · [[Coding-Agent-CLI]]

## 來源

- GitHub: <https://github.com/forcedotcom/sf-skills>
- 官方文件：<https://developer.salesforce.com/docs/platform/salesforce-skills-plugins/guide/salesforce-development-overview.html>
- 原始 README: `raw/2026-12-11-forcedotcom-sf-skills.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills) |
| Stars | ⭐1,345（2026-12-11 快照） |
| License | Apache-2.0 |
| Language | Python |
| 最新版本 | 1.74.0（2026-12-09） |
| 收錄日期 | 2026-12-11 |
