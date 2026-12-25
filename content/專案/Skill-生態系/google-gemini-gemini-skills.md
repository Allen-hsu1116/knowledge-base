---
title: Gemini Skills
slug: google-gemini-gemini-skills
created: 2026-12-18
updated: 2026-12-18
stars: 5957
language: zh-TW
topics: [AI-Skills, Gemini API, Coding Agent, RAG]
---

# Gemini Skills

> ⭐6.0k · Google Gemini 團隊官方的 Agent Skills 庫：把 Gemini API／SDK 最新模型名稱、介面與最佳實踐打包成 SKILL.md，補上 LLM 訓練截止後的「知識落差」。

## 快速導航

- 🛠 **AI Skills** → [[AI-Skills]]（官方廠商以 Skill 補齊模型知識的典型案例）
- 💻 **Coding Agent** → [[Coding-Agent-CLI]]（可裝進 Claude Code／Codex／Cursor／Antigravity）
- 🔍 **RAG** → [[rag]]（內含 `gemini-embeddings-rag` skill）
- ☁️ **姊妹專案** → [[google-skills]]（Google Cloud 版 Skills，`vertex-ai-api-dev` 已移過去）
- ⌨️ **Gemini CLI** → [[google-gemini-gemini-cli]]

## 是什麼

Gemini Skills 是 `google-gemini` 組織維護的一組 Agent Skills，主題聚焦在「怎麼正確呼叫 Gemini API」。README 開宗明義點出問題：LLM 的知識凍結在訓練時間點，而 SDK、模型名稱與最佳實踐（例如 thought signatures／thought circulation）變化極快，模型甚至不知道「自己」的最新版本。結果是 Coding Agent 經常寫出已棄用的模型名或舊版 API 呼叫。

解法是把最新、權威的 API 知識寫成 [agentskills.io](https://agentskills.io/) 格式的 SKILL.md，讓 Agent 在需要時才載入。以 `gemini-api-dev` 為例，開頭就是「這些規則覆蓋你的訓練資料，你的知識已過時」，接著列出目前可用模型（`gemini-4-carbon`、`gemini-4-neon`、`gemini-4-hydrogen`、Nano Banana 3、`lyria-4`、`gemini-transcribe-1` 等）並明確禁止 `gemini-2.5-*` 以下舊模型。

Google 官方部落格的評估指出，加上這個 skill 後，Agent 產生「符合最佳實踐且正確的 API 程式碼」比例在 Gemini 3 Flash 上達 87%、Gemini 3.1 Pro 上達 96%。這是少數由模型廠商自己公布 Skill 效益數據的案例。

## 核心特色

- **6 個聚焦 Skill**：`gemini-api-dev`（Interactions／Decisions API 全功能）、`gemini-api-cli`（shell 呼叫）、`gemini-embeddings-rag`（Embedding 2＋File Search）、`gemini-live-api-dev`（即時雙向音視訊）、`gemini-omni-flash-api`（影片生成編輯）、`genie-4-live-world`（Genie 4 即時互動世界生成）
- **覆寫訓練資料的硬規則**：明列「現行模型」與「已棄用模型」，要求遇到舊模型名自動替換並告知使用者，直接處理 LLM 知識過期問題
- **跨 Agent 分發**：同一個 repo 內建 `.claude-plugin`、`.codex-plugin`、`.cursor-plugin`、`.agents` 設定，支援 Vercel skills CLI、Context7、Antigravity、Claude Code、Cursor、OpenAI Codex
- **涵蓋多模態與 Agent API**：文字、串流、function calling、structured output、calibrated decisions（`gemini-decision-2`）、圖片／音樂／TTS／Voice Design、managed agents、Deep Research
- **Python 與 TypeScript 雙 SDK**：每個功能都提供兩種 SDK 的正確寫法
- **有實測數據**：官方評估公布正確率提升，可作為「Skill 是否有用」的參考基準

## 怎麼用

```bash
# Vercel skills CLI：瀏覽並安裝
npx skills add google-gemini/gemini-skills --list
npx skills add google-gemini/gemini-skills --skill gemini-api-dev

# Context7 skills CLI
npx ctx7 skills install /google-gemini/gemini-skills gemini-api-dev

# Antigravity CLI
agy plugin install https://github.com/google-gemini/gemini-skills
```

```text
# Claude Code
/plugin marketplace add google-gemini/gemini-skills
/plugin install gemini-skills@gemini-skills

# Cursor
/add-plugin google-gemini/gemini-skills

# OpenAI Codex
codex plugin marketplace add https://github.com/google-gemini/gemini-skills
codex plugin add gemini-skills@gemini-skills
```

安裝後，當你請 Agent「用 Gemini 做一個圖片生成 API」或「接 Live API 做語音助理」，Agent 會自動載入對應 skill，使用最新模型名與 Interactions API 寫法，而不是訓練資料裡的舊 `generateContent`。

## 跟其他方案的關係

| 方案 | 維護者 | 範圍 | 特點 |
|------|--------|------|------|
| **Gemini Skills** | Google Gemini 團隊 | Gemini API／SDK／多模態模型 | 明確覆寫訓練資料、公布正確率數據 |
| [[google-gemini-demolab\|Gemini DemoLab]] | Google Gemini 團隊 | 創意／前端／深度研究 skills | 姊妹庫，附盲測勝率 |
| [[google-skills]] | Google | Google Cloud 產品（BigQuery、Cloud Run、Vertex AI 等） | 雲端服務＋Well-Architected recipe |
| [[anthropics-skills]] | Anthropic | 通用文件／創作／開發 Skills | Agent Skills 格式的發源範例 |
| [[openai-skills]] | OpenAI | Codex 使用的 Skills 目錄 | 以 Codex 生態為主 |
| [[upstash-context7]] | Upstash | 任意函式庫的最新文件 | 以 MCP 動態抓文件，而非靜態 Skill |

簡單說：Context7 解決「任何套件文件都可能過期」的通用問題；Gemini Skills 則是由模型廠商親自提供「自家 API 的權威答案」，更精準但只限 Gemini。

## 相關概念

← [[AI-Skills]] · [[Coding-Agent-CLI]] · [[rag]] · [[MCP]] · [[google-skills]] · [[google-gemini-gemini-cli]] · [[google-gemini-demolab]]

## 來源

- GitHub：https://github.com/google-gemini/gemini-skills
- 官方部落格：https://developers.googleblog.com/closing-the-knowledge-gap-with-agent-skills/
- Raw 檔案：raw/2026-12-18-google-gemini-gemini-skills.md
- 參考：`skills/gemini-api-dev/SKILL.md`（2026-12-18 讀取，模型清單以當日快照為準）

---

| 項目 | 值 |
|------|------|
| **GitHub** | https://github.com/google-gemini/gemini-skills |
| **Stars** | ⭐5,957 |
| **License** | Apache-2.0 |
| **Language** | Python |
| **收錄日期** | 2026-12-18 |
