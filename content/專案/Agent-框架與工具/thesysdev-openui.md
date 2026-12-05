---
title: "OpenUI"
slug: thesysdev-openui
created: 2026-12-05
updated: 2026-12-05
stars: 17193
language: zh-TW
topics: ["generative-AI", "frontend-design", "AI-Agent", "Token-Optimization"]
---

# OpenUI

> ⭐17.2k · 以串流優先的 OpenUI Lang 讓 LLM 直接產生可渲染 UI 的開源 Generative UI 標準與框架。

## 快速導航

- 🎨 [[frontend-design]] — 由元件庫定義模型可產生的介面，前端可控
- ✨ [[generative-AI]] — 模型輸出不只是文字，而是結構化、可互動的 UI
- 🤖 [[AI-Agent]] — 透過 AG-UI、LangChain／LangGraph 把 Agent 輸出串流成 UI
- 🪙 [[Token-Optimization]] — OpenUI Lang 官方基準比 JSON 格式少約 52% token
- 🔗 [[ag-ui-protocol-ag-ui]] — OpenUI 的 LangChain 整合透過 AG-UI 串流

## 是什麼

OpenUI 是 Thesys 開源的全端、框架無關 Generative UI 框架。它的核心是 **OpenUI Lang**：一種為「模型產生 UI」設計的精簡、串流優先語言。開發者先定義允許模型使用的元件庫（以 Zod schema 描述 props），OpenUI 從元件庫自動產生 system prompt，模型依此輸出 OpenUI Lang，前端 Renderer 在 token 抵達時就逐步解析與渲染出圖表、表單、表格等互動 UI。

它要解決的問題是：讓聊天機器人、copilot 或 Agent 的回應從純文字升級成可操作的介面，同時把輸出限制在你註冊過的元件，避免模型亂產生不可控的 HTML。框架無關的 `lang-core` 負責解析、prompt 產生與執行期評估，再分別提供 React、Vue、Svelte、Angular 執行環境；React 另有現成元件庫與聊天介面。

官方定位為「Generative UI 的開放標準」，並同時支援 Google 的 A2UI v1.0 協議（以 OpenUI Lang 作為元件 payload）。注意 README 特別聲明 OpenUI 沒有任何官方加密貨幣或代幣。

## 核心特色

- **OpenUI Lang**：精簡、可串流的 UI 描述語言；官方以 tiktoken（GPT-5 encoder）在 7 個情境測得總 token 為 4,800，相較 Vercel JSON-Render 的 10,180 少 52.8%。
- **元件庫驅動 prompt**：從允許的元件集合直接產生模型指令，型別契約先定義，渲染範圍受控。
- **串流 Renderer**：token 一到就漸進渲染，不必等完整 JSON 才能顯示。
- **多框架執行環境**：React、Vue 3、Svelte 5、Angular，以及給 CDN／iframe 用的 browser bundle。
- **Agent 整合**：`@openuidev/langchain` 透過 AG-UI 串流 LangChain／LangGraph Agent 輸出；`@openuidev/assistant-ui` 支援 assistant-ui；另有 OpenClaw OS plugin。
- **多輸出面**：聊天 UI、應用流程、React Email 生成；並有 CLI 鷹架、devtools、observability 套件。
- **附 Agent Skill**：`npx skills add thesysdev/skills --skill openui`，讓 Claude Code、Codex 等協助搭建 Generative UI App。

## 怎麼用

最快方式是用 CLI 產生範例專案：

```bash
npx @openuidev/cli@latest create --name genui-chat-app
```

依需求安裝套件：

```bash
# React 渲染 + 現成元件
npm install @openuidev/react-lang @openuidev/react-ui
# 框架無關的後端／Edge prompt 產生
npm install @openuidev/lang-core
# LangChain / LangGraph Agent 整合
npm install @openuidev/langchain @langchain/langgraph
```

流程：定義（或沿用）元件庫 → 產生 system prompt → 送給模型 → 將 OpenUI Lang 串流回前端 → Renderer 漸進渲染。可先在官方 Playground 試用。

本頁依 README 整理，未在本機實測；token 比較數字為官方基準。

## 跟其他方案的關係

| 方案 | Tokens（官方相對值） | 元件來源 | 內建聊天 UI |
|---|---|---|---|
| OpenUI | 1x | 內建庫 + 自訂 | ✅ |
| json-render（Vercel） | 約 3x | 內建庫 + 自訂 | ❌ |
| A2UI（Google） | 約 3x | 只能自訂 | ❌ |
| CopilotKit OpenGenUI | 約 4x | 無 | ✅ |
| [[ag-ui-protocol-ag-ui\|AG-UI]] | —（事件協議） | 不定義元件 | ❌ |

上表取自 OpenUI 官方比較，屬自家宣稱；AG-UI 是 Agent↔前端事件協議，和 OpenUI 屬不同層，可互補使用。

## 相關概念

← [[frontend-design]] · [[generative-AI]] · [[AI-Agent]] · [[Token-Optimization]] · [[AI-Skills]]

## 來源

- GitHub：https://github.com/thesysdev/openui
- 官方文件：https://openui.com
- OpenUI Lang 比較文件：https://www.openui.com/docs/openui-lang/comparison
- Raw 檔案：`raw/2026-12-05-thesysdev-openui.md`
- API metadata：`raw/2026-12-05-thesysdev-openui.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/thesysdev/openui |
| **Stars** | ⭐17,193 |
| **License** | MIT |
| **Language** | TypeScript |
| **收錄日期** | 2026-12-05 |
