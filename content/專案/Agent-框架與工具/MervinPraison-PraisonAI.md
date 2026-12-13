---
title: PraisonAI
slug: MervinPraison-PraisonAI
created: 2026-12-12
updated: 2026-12-13
stars: 10046
language: Python
topics:
  - ai-agent-framework
  - multi-agent
  - private-ai
  - self-hosted
  - air-gapped
---

# PraisonAI

> ⭐10.0k · 主打「可完全離線、自架」的 Python 多 Agent 框架：Agents SDK、Bot（Telegram／Discord／Slack／WhatsApp）、Coding Agent、MCP server、微調工具一套包辦，並以「五層 Agent 堆疊」組織 API。

## 快速導航

- 🔗 [[AI-Agent]]
- 🔗 [[harness-engineering]]
- 🔗 [[CrewAI]]
- 🔗 [[microsoft-autogen]]
- 🔗 [[Ollama]]
- 🔗 [[MCP]]

## 是什麼

PraisonAI 是 Mervin Praison 維護、2024 年開源的 Python Agent 框架（MIT），近一年發了 600+ 個 release、下載量 2M+。它的核心賣點是「AI Agent 跑在你自己的電腦上，甚至完全離線」：同一段 `Agent(...)` 程式碼可以接 OpenAI／Anthropic／Gemini 等 100+ 雲端模型，也可以改成 `model="ollama/llama3.2"`、vLLM 或 LM Studio，在沒有網路、沒有 API Key 的環境下執行。

整個專案拆成多個可單獨安裝的套件：`praisonaiagents`（輕量核心 SDK）、`praisonai`（CLI＋整合）、`praisonai-bot`（多通訊平台 24/7 機器人）、`praisonai-code`（終端機 Coding Agent）、`praisonai-mcp`（把 85 個工具一鍵接進 Cursor／Claude Desktop）、`praisonai-train`（在自有 GPU 上微調開源模型），另有桌面 App、Dashboard、拖拉式 Flow builder 與 JS SDK。

最近的定位轉向「受監管產業的 Private AI」（銀行、保險、醫院，early access）：先記錄任務現在怎麼做（Watch），用沒看過的真實歷史工作出考題給自家模型（Test），通過才把任務交接（Hand over），品質下滑自動退回（Roll back），每一步都留下給監管機關查核的紀錄（Record）。

## 核心特色

- **五層 Agent 堆疊**：Prompt（`instructions`／`role`）→ Context（`memory`／`knowledge`／`context="summarize"`）→ Harness（`tools`／`MCP()`／`guardrails`／`approval`／`sandbox`）→ Loop（`ExecutionConfig` 迭代上限、預算上限、doom-loop 偵測）→ Graph（`AgentFlow` 的 route／parallel／loop／repeat），出問題時可對照層次除錯。
- **完全離線**：預設不送 telemetry（可設 `DO_NOT_TRACK=true`），搭配 [[Ollama]]／vLLM／LM Studio 本機模型即可 air-gapped 運作。
- **Managed Agents／遠端沙箱**：`tools_run_on="docker"`（或 e2b、modal、daytona、flyio、sandlock、ssh…）只把工具搬進沙箱；`run_on="anthropic"` 則整個 Agent 迴圈託管；多步驟共用同一沙箱，閒置自動關閉並重用快照。
- **多 Agent 模式**：handoffs、AgentTeam（循序／manager／workflow 三種 process）、AgentFlow 七種步驟模式，也能用 YAML 零程式碼定義。
- **完整周邊**：MCP（stdio／HTTP／WebSocket／SSE）、A2A、Planning Mode、Deep Research、外部 Agent 編排（Claude Code／Gemini CLI／Codex）、Model Router、Shadow Git checkpoint 自動回滾、Context Compaction、Graph Memory、Policy Engine、OpenTelemetry 與 Langfuse 追蹤。
- **框架開銷低**：官方 2026-10-15 基準，建立 1 個帶工具的 Agent 平均 46 μs。

## 怎麼用

### 雲端模型快速開始

```bash
pip install praisonai
export OPENAI_API_KEY="your-api-key"
```

```python
from praisonai import Agent

agent = Agent(instructions="You are a helpful assistant.")
print(agent.start("In two sentences, why do some companies keep their data on their own computers?"))
```

### 完全離線（Ollama）

```bash
ollama pull llama3.2
export DO_NOT_TRACK=true
```

```python
from praisonai import Agent
agent = Agent(instructions="You are a helpful assistant.", model="ollama/llama3.2")
print(agent.start("Why is the sky blue?"))
```

### 其他套件

```bash
pip install praisonaiagents                   # 只要輕量核心
pip install "praisonai-bot[gateway,bot]" && praisonai-bot onboard   # 聊天平台機器人
pip install praisonai-mcp && praisonai-mcp connect cursor           # 接進 Cursor
curl -fsSL https://praison.ai/install.sh | bash                     # 一行安裝
```

> 本頁指令依官方 README 整理，收錄時未在本機實際執行。

## 跟其他方案的關係

| 方案 | Stars | 類型 | 強項 | 差異 |
|------|-------|------|------|------|
| **PraisonAI** | ⭐10.0k | 多 Agent 框架＋周邊產品線 | 離線／自架、五層堆疊、Bot＋Code＋MCP＋Train 一站式 | 功能極廣、發版極頻繁，受監管產業 Private AI |
| [[CrewAI]] | ⭐51.0k | 多 Agent 協作框架 | role/goal/backstory 角色化團隊 | PraisonAI 早期即借鏡此角色模型 |
| [[microsoft-autogen\|AutoGen]] | ⭐59.0k | 多 Agent 框架 | AgentChat、研究導向 | 已進入維護模式 |
| [[FoundationAgents-MetaGPT\|MetaGPT]] | ⭐69.1k | 多 Agent 軟體公司模擬 | SOP 驅動角色分工 | 偏軟體開發流程 |
| [[langbot-app-LangBot\|LangBot]] | ⭐20.6k | IM 機器人平台 | 13+ 聊天平台、視覺化工作流 | PraisonAI Bot 是框架附屬模組 |

此比較為依各專案 README 定位整理的編輯分析，非實測。五層堆疊中的 Harness／Loop 層可對照 [[harness-engineering]]，Context 層對照 [[context-engineering-basics]]。

← [[AI-Agent]] · [[harness-engineering]] · [[MCP]] · [[self-hosted]]

## 來源

- GitHub: <https://github.com/MervinPraison/PraisonAI>
- 官方文件：<https://praison.ai/docs>
- 原始 README: `raw/2026-12-12-MervinPraison-PraisonAI.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | [MervinPraison/PraisonAI](https://github.com/MervinPraison/PraisonAI) |
| Stars | ⭐10,046（2026-12-12 快照） |
| License | MIT |
| Language | Python |
| 建立日期 | 2024-03-19 |
| 收錄日期 | 2026-12-12 |
