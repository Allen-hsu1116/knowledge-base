---
title: OpenAI Cookbook
slug: openai-openai-cookbook
created: 2026-12-15
updated: 2026-12-15
stars: 78127
language: Jupyter Notebook
topics: [LLM, Prompt Engineering, RAG, AI Agent, Evals, MCP, 學習資源]
---

# OpenAI Cookbook

> ⭐78k · OpenAI 官方的 API 實戰食譜集：329 篇 Notebook／文章，涵蓋 Embeddings、Function Calling、Responses／Agents SDK、Evals、Realtime 語音與微調

## 快速導航

- 🧠 [[Prompt-Engineering]] — Prompt 遷移、Meta Prompting、GPT-4.1／GPT-5 提示指南
- 🔎 [[rag\|RAG]] — Embeddings 搜尋、PDF 解析、Graph DB RAG、File Search
- 🤖 [[AI-Agent]] — Agents SDK、Agents API、多 Agent 編排與沙箱
- 🔌 [[MCP]] — MCP 相關範例（registry 標記 10 篇）
- 💸 [[Token-Optimization]] — tiktoken 計數、Prompt Caching、Batch 處理

## 是什麼

OpenAI Cookbook 是 OpenAI 官方維護的 API 範例與指南庫，網站版位於 cookbook.openai.com。README 本身刻意極簡（只說明需要 `OPENAI_API_KEY`、範例以 Python 為主），真正的內容藏在 `examples/`（可執行 Notebook 與腳本）和 `articles/`（長篇概念文章）兩個資料夾，並由 `registry.yaml` 統一登錄每篇的路徑、日期、作者與 tags，靜態網站據此生成。

截至 2026-12-15 的快照，registry 共登錄 329 篇內容。標籤分布呈現它的演化軌跡：早期以 `embeddings`（99 篇）與 `completions`（94 篇）為主，近兩年大量轉向 `agents`、`evals`、`responses`、`agents-sdk`、`audio`、`codex`、`gpt-oss`、`mcp`。最新條目（2026-09 ~ 12 月）集中在 Agents API 沙箱（AWS Lambda MicroVM、Databricks）、Harness-aware plugin 評測、GPT-Live 語音 Agent 評測與音訊理解（diarization）。

對學習者來說，它是「官方怎麼用自家 API」的第一手參考：每個範例都標出模型、參數與設計取捨。不過許多早期 Notebook 使用已過時的 Completions／Assistants API，閱讀時要看 registry 日期，優先參考 Responses API 與 Agents SDK 時代的新範例。

## 核心特色

- 📚 **規模龐大且持續更新**：329 篇條目、examples/ 下 122 個頂層主題，2026-12-14 仍有新 commit
- 🗂 **registry.yaml 驅動**：每篇內容以 path／date／tags／authors 登錄，網站可依 tag 檢索，也方便程式化抓取最新範例
- 🔎 **Embeddings 與 RAG 全套**：語意搜尋、分類、分群、推薦、Cross-encoder 重排序、PDF 解析 RAG、Graph DB RAG
- 🛠 **Function Calling／Structured Outputs**：OpenAPI spec 轉 function、知識檢索 function、多 Agent structured outputs、reasoning function calls
- 🤖 **Agent 實作**：Agents SDK、Agents API 應用（SRE 事件處理 Bot、Slack Bot、資料分析師）、沙箱部署與客服 Agent 成本／品質最佳化
- 📏 **Evals 與 Guardrails**：自訂 LLM-as-a-Judge、幻覺護欄、Realtime 評測指南、Harness-aware plugin evals
- 🎙 **語音與多模態**：Whisper／GPT transcribe、Realtime API、GPT-Live 語音評測、影像生成與視覺理解
- 🎯 **微調全系列**：SFT、DPO、Reinforcement Fine-Tuning、模型蒸餾、function calling 微調
- 🤝 **AGENTS.md 範例**：repo 自身附 AGENTS.md，規定 Notebook 命名、registry 同步、`docs-editor` skill 審稿與 Codex 協作學到的經驗（Recent Learnings）

## 怎麼用

```bash
# 1. Clone（repo 很大，可用 --depth 1 加速）
git clone --depth 1 https://github.com/openai/openai-cookbook
cd openai-cookbook

# 2. 建立虛擬環境
python -m venv .venv && source .venv/bin/activate

# 3. 每個主題各自列依賴，只裝需要的
pip install -r examples/<topic>/requirements.txt

# 4. 設定 API Key（或在 repo 根目錄放 .env）
export OPENAI_API_KEY="sk-..."

# 5. 互動式開發
jupyter lab
```

建議閱讀路線：

1. 先看 `articles/how_to_work_with_large_language_models.md`、`techniques_to_improve_reliability.md` 建立觀念
2. 基礎：`How_to_count_tokens_with_tiktoken`、`How_to_handle_rate_limits`、`Structured_Outputs_Intro`
3. RAG：`Question_answering_using_embeddings` → `Parse_PDF_docs_for_RAG` → `File_Search_Responses`
4. Agent：`examples/agents_sdk/` → `examples/agents_api/`
5. 評測：`Custom-LLM-as-a-Judge`、`examples/evals/`

貢獻新範例時必須同步更新 `registry.yaml`，並執行 `python .github/scripts/check_notebooks.py` 驗證 Notebook 結構。

## 跟其他方案的關係

| 方案 | Stars | 類型 | 綁定廠商 | Agent 範例 | Evals | 語音 |
|------|-------|------|---------|-----------|-------|------|
| **OpenAI Cookbook** | ⭐78k | 官方實戰食譜 | OpenAI | ✅ Agents SDK／API | ✅ | ✅ Realtime／GPT-Live |
| [[anthropics-claude-cookbooks\|Claude Cookbooks]] | ⭐44k | 官方實戰食譜 | Anthropic | ✅ 子代理 | ✅ | ❌ |
| [[dair-ai-Prompt-Engineering-Guide\|Prompt Engineering Guide]] | ⭐76k | 教學指南 | 中立 | 部分 | ❌ | ❌ |
| [[mlabonne-llm-course\|LLM Course]] | ⭐80k | 學習路線圖 | 中立 | 部分 | 部分 | ❌ |
| [[microsoft-ai-agents-for-beginners\|AI Agents for Beginners]] | ⭐63k | 課程 | Microsoft／Azure | ✅ | 部分 | ❌ |

- 與 Claude Cookbooks 結構最像：都是官方 Notebook 集，但 OpenAI 版規模約數倍，且多了 registry 驅動的網站、語音與微調內容
- 與 Prompt Engineering Guide／LLM Course 互補：後兩者講原理與路線，Cookbook 給可跑的程式碼
- 範例中的 Agent 部分可搭配 [[openai-codex]]、[[openai-skills]] 了解 OpenAI 自家 Agent 生態

## 相關概念

← [[Prompt-Engineering]] · [[rag]] · [[AI-Agent]] · [[MCP]] · [[Token-Optimization]] · [[LLM]]

## 來源

- GitHub：<https://github.com/openai/openai-cookbook>
- 網站：<https://cookbook.openai.com>
- 原始 README + 結構快照 + AGENTS.md：`raw/2026-12-15-openai-openai-cookbook.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | https://github.com/openai/openai-cookbook |
| Stars | ⭐78,127 |
| License | MIT |
| Language | Jupyter Notebook |
| 收錄日期 | 2026-12-15 |
