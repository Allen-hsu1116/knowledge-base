---
title: Hindsight
slug: hindsightai-hindsight
created: 2026-12-10
updated: 2026-12-13
stars: 68360
language: Python
topics:
  - agent-memory
  - ai-memory
  - agentic-ai
  - mcp
---

# Hindsight

> ⭐68.4k · 「會學習」的 Agent 記憶系統：retain／recall／reflect 三操作、仿生記憶類型與觀察整合，LongMemEval SOTA，內建 MCP 端點。

## 快速導航

- 🔗 [[llm-knowledge-base]]
- 🔗 [[AI-Agent]]
- 🔗 [[rag]]
- 🔗 [[Knowledge-Graph]]
- 🔗 [[MCP]]

## 是什麼

Hindsight 是由 Hindsight AI（前身為 Vectorize）開源、MIT 授權的 Agent 長期記憶系統。它的定位不是「把對話歷史存起來再撈回來」，而是讓 Agent **隨時間學習**：把零散事實整合成有證據支撐的信念（observations）、再進一步歸納成心智模型（mental models），讓 Agent 越用越懂使用者與自己的工作環境。

技術上，寫入的內容會由 LLM 抽取事實、時間、實體與關係，正規化成標準實體、時間序列與稀疏／稠密向量索引；查詢時同時跑語意、BM25 關鍵字、圖（實體／時間／因果連結）與時間範圍四種檢索，再用 RRF（reciprocal rank fusion）合併、cross-encoder 重排並裁切到 token 預算內。官方宣稱在 LongMemEval 長期記憶基準達到 SOTA，且結果由 Virginia Tech 研究中心與華盛頓郵報獨立重現（其他廠商分數為自報）。

部署選項很完整：Docker 單容器（內嵌 PostgreSQL「pg0」）、外接 PostgreSQL、pip 裸機、Helm on K8s、Python 內嵌模式（不必跑 server），或付費的 Hindsight Cloud。LLM 端支援 25+ 供應商，含 Ollama／LM Studio／llama.cpp 本地模型，甚至可直接借用 ChatGPT Plus、Claude Pro/Max、Cursor、Copilot 訂閱而不需 API key。

## 核心特色

- **仿生記憶類型**：World facts（世界事實）、Experiences（Agent 自身經驗）、Observations（整合後的信念）、Mental models（綜合理解）四層，而非單純向量庫。
- **Retain／Recall／Reflect 三操作**：retain 寫入並抽取結構；recall 四路並行檢索＋RRF＋重排；reflect 做深度推理，例如業務 Agent 反思「為何某些開發信有回、某些沒有」。
- **Observations 會被「精煉」而非覆寫**：每個觀察保留原文引述證據與 proof count，新資訊會強化、削弱或擴充既有信念，不會靜默取代。
- **LLM Wrapper 兩行接入**：`wrap_openai()`／`wrap_anthropic()` 包住現有 client，呼叫前自動 recall、呼叫後自動 retain；底層 LiteLLM 涵蓋 100+ 模型。
- **60+ 整合**：Claude Code、Codex、Cursor、Copilot、opencode 等 coding agents；LangGraph、LlamaIndex、CrewAI、Pydantic AI、OpenAI Agents SDK、Google ADK；n8n、Dify、Flowise 等低程式碼平台。
- **Coding Agent 專案記憶**：一個 npx 套件自動從 git 歷史與過往 session 建立 per-repo 記憶庫，並產生架構、慣例、進行中工作的整理頁。
- **內建 MCP Server**：每個 memory bank 一個 `/mcp/{bank_id}/` 端點，預設開啟，任何 MCP client 都能把 retain／recall／reflect 當工具用。
- **多語言 SDK**：Python、Node.js/TypeScript、Go、CLI 與 REST API。

## 怎麼用

### 啟動 Server（Docker）

```bash
export OPENAI_API_KEY=sk-xxx
docker run -it --pull always --name hindsight --restart unless-stopped \
  -p 8888:8888 -p 9999:9999 \
  -e HINDSIGHT_API_LLM_API_KEY=$OPENAI_API_KEY \
  -v hindsight-data:/home/hindsight/.pg0 \
  images.hindsight.ai/hindsight:latest
# API: http://localhost:8888  UI: http://localhost:9999
```

### Python Client

```bash
pip install hindsight-client -U
```

```python
from hindsight_client import Hindsight
client = Hindsight(base_url="http://localhost:8888")
client.retain(bank_id="my-bank", content="Alice works at Google as a software engineer")
client.recall(bank_id="my-bank", query="What does Alice do?")
client.reflect(bank_id="my-bank", query="Tell me about Alice")
```

### 幫 Coding Agent 加長期記憶

```bash
npx @vectorize-io/hindsight-coding-agents install claude-code
```

> 本頁指令依官方 README 整理，收錄時未在本機實際執行。

## 跟其他方案的關係

| 方案 | Stars | 類型 | 記憶模型 | 特色 |
|------|-------|------|----------|------|
| **Hindsight** | ⭐68.4k | Agent 記憶系統 | 事實／經驗／觀察／心智模型 | reflect 深度推理、LongMemEval SOTA、MCP |
| [[mem0ai-mem0\|Mem0]] | ⭐58.4k | Agent 記憶層 | 向量＋圖 | 生態成熟、API 簡潔 |
| [[topoteretes-cognee\|Cognee]] | ⭐18.6k | AI 記憶平台 | 知識圖譜＋本體 | 認知架構、Graph RAG |
| [[supermemoryai-supermemory\|Supermemory]] | ⭐23.3k | 記憶 API | 向量＋使用者畫像 | 托管服務導向 |
| [[rohitg00-agentmemory\|agentmemory]] | — | Coding agent 記憶 | 檔案／session | 輕量、專注 coding agent |

此比較為依官方 README 定位整理，Hindsight 的基準數據由官方提供，非本知識庫實測。

← [[llm-knowledge-base]] · [[AI-Agent]] · [[rag]] · [[Knowledge-Graph]] · [[MCP]] · [[Context-Database]]

## 來源

- GitHub: <https://github.com/hindsightai/hindsight>
- 官方文件：<https://hindsight.ai/oss>
- 論文：<https://arxiv.org/abs/2512.12818>
- 基準：<https://benchmarks.hindsight.ai/>
- 原始 README: `raw/2026-12-10-hindsightai-hindsight.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | [hindsightai/hindsight](https://github.com/hindsightai/hindsight) |
| Stars | ⭐68,360（2026-12-10 快照） |
| License | MIT |
| Language | Python |
| 收錄日期 | 2026-12-10 |
