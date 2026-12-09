---
title: Prettier
slug: prettier-prettier
created: 2026-12-09
updated: 2026-12-09
stars: 52673
language: zh-TW
topics: ["code-formatter", "developer-tools", "coding-agent"]
---

# Prettier

> ⭐52.7k · 主觀式（opinionated）程式碼格式化工具，解析後依固定規則重新輸出，統一 JS/TS/CSS/HTML/Markdown/YAML 等風格；非 LLM 專用工具。

## 快速導航

- 🛠 [[Coding-Agent-CLI]] — Coding Agent 改完檔案後常以 Prettier 作為確定性的格式收尾步驟。
- 🧹 [[astral-sh-ruff]] — Python 生態的 lint／formatter，定位與 Prettier 在 JS 生態相近。
- 🏠 [[self-hosted]] — 在本機、pre-commit 與 CI 中執行，不依賴雲端服務。

## 是什麼

Prettier 是一個「主觀式」的程式碼格式化工具。它不是在原始碼上做局部修補，而是先把程式碼解析成語法樹，再依自己的規則（並考量最大行寬）整份重新列印，必要時自動換行。結果是：同一份程式碼不論誰寫、怎麼縮排，輸出都一致。

官方支援 JavaScript、TypeScript、Flow、JSX、JSON、CSS／SCSS／Less、HTML、Vue、Angular、GraphQL、Markdown 與 YAML，其他語言可透過 plugin 擴充。README 強調可在編輯器存檔時、pre-commit hook，或 CI（`--list-different`／`--check`）中執行，讓 code review 不再需要討論排版細節。

對 LLM／Agent 工作流而言，Prettier 的價值在於「確定性」：模型產生的程式碼排版常不穩定，交給 Prettier 統一後，diff 更小、更好審閱，也讓 Agent 的 hook（例如 Claude Code 的 PostToolUse）有一個可靠的格式化步驟。它本身不做語意檢查，也不會修正邏輯錯誤。

## 核心特色

### 1. 解析後重新列印

以 AST 重建輸出，而非逐行調整，因此可以處理任意混亂的輸入並產生一致結果。

### 2. 行寬感知換行

依 `printWidth` 自動決定是否拆行，例如長函式呼叫會被拆成每參數一行並補上尾逗號。

### 3. 多語言支援 + plugin

內建前端主流語言與資料格式，其他語言（如 PHP、Java、XML 等）可用社群 plugin。

### 4. 刻意少量選項

只提供少數設定（引號、分號、tab 寬度等），避免團隊在風格設定上無止盡爭論。

### 5. 多種整合點

編輯器存檔格式化、pre-commit、CLI 檢查、Node API 皆可使用，方便放進 CI 與 Agent hook。

## 怎麼用

### 安裝

```bash
# 專案內安裝並鎖定精確版本（官方建議）
npm install --save-dev --save-exact prettier
node --eval "fs.writeFileSync('.prettierrc','{}\n')"
```

### 格式化與檢查

```bash
npx prettier . --write   # 直接改寫檔案
npx prettier . --check   # CI 中只檢查，不改檔
```

### 搭配 Agent

可在 Coding Agent 的檔案編輯後 hook 中呼叫 `npx prettier --write <file>`，讓產出的程式碼自動符合專案風格；同時保留 ESLint 等 linter 處理語意規則。

> 本頁指令依官方文件整理，收錄時未在本機實際安裝執行。

## 跟其他方案的關係

| 方案 | 定位 | 關係 |
|---|---|---|
| Prettier | 多語言主觀式格式化器 | 本頁收錄專案 |
| ESLint | JS/TS 語意與風格 linter | 互補：Prettier 管排版、ESLint 管程式規則 |
| [[astral-sh-ruff\|Ruff]] | Python lint + formatter | 不同語言生態的同類工具 |
| Biome | Rust 實作的 JS/TS formatter + linter | 競品，強調速度與一體化 |

此比較為依專案定位整理的編輯分析，不是效能測試或採用率排名。

## 相關概念

← [[Coding-Agent-CLI]] · [[astral-sh-ruff]] · [[self-hosted]]

## 來源

- [GitHub](https://github.com/prettier/prettier)
- [官方文件](https://prettier.io/docs/)
- README 快照：`raw/2026-12-09-prettier-prettier.md`
- Metadata 快照：`raw/2026-12-09-prettier-prettier.metadata.json`

---

| 欄位 | 資料 |
|---|---|
| GitHub | https://github.com/prettier/prettier |
| Stars | 52,673（2026-12-09 快照） |
| License | MIT |
| Language | JavaScript |
| 最新版本 | 3.10.2 |
| 收錄日期 | 2026-12-09 |
