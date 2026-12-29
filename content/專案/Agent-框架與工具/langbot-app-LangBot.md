---
title: LangBot
slug: langbot-app-LangBot
created: 2026-12-10
updated: 2026-12-13
stars: 20622
language: Python
topics:
  - chatbot
  - im-bot
  - ai-agent
  - mcp
  - rag
---

# LangBot

> ⭐20.6k · 生產級多平台 IM Agent 機器人平台：一套程式碼接 Discord／Telegram／Slack／LINE／微信／飛書等，內建 RAG、工作流、插件市集與 MCP。

## 快速導航

- 🔗 [[AI-Agent]]
- 🔗 [[MCP]]
- 🔗 [[rag]]
- 🔗 [[workflow-automation]]
- 🔗 [[self-hosted]]

## 是什麼

LangBot 是一個開源（Apache-2.0）的 AI 即時通訊機器人開發平台，2022 年底從 QChatGPT 演化而來，目標是「把 LLM 接到任何聊天平台」。開發者在 Web 管理面板中設定模型、知識庫、插件與管線（pipeline），就能把同一個 Agent 部署到 Discord、Telegram、Slack、LINE、QQ、微信／企業微信、飛書、釘釘、KOOK、Matrix 等平台，不需要編輯 YAML。

它定位為「生產級」：內建存取控制、速率限制、敏感詞過濾、監控與例外處理，並支援多管線架構——不同情境可以有不同的 bot 與設定。模型端支援 OpenAI、Anthropic、DeepSeek、Gemini、xAI、Moonshot、智譜，以及 Ollama、LM Studio 等本地模型與 SiliconFlow、阿里百煉、火山方舟等中國閘道；也能直接把 Dify、Coze、n8n、Langflow、DeerFlow 的 Agent 當成後端。

2026 年新增的 Workflows（Beta）提供視覺化畫布：從訊息、指令、排程、平台事件或 webhook 觸發，接分類、呼叫模型／Agent／API、存資料與回覆；甚至可以用一句話描述，讓 Workspace 助理在畫布上自動搭好、測試並啟用。

## 核心特色

- **全平台 IM 支援**：Discord、Telegram、Slack、LINE、QQ、微信（個人與公眾號）、企業微信、飛書、釘釘、KOOK、Satori、Email、Matrix（可橋接 Signal、WhatsApp、iMessage 等）。
- **Agent 與 RAG**：多輪對話、tool calling、多模態、串流輸出，內建知識庫並可深度整合 Dify／Coze／n8n／Langflow。
- **視覺化工作流（Beta）**：事件觸發 → 分類 → 模型／Agent／API → 存資料 → 回覆，支援自然語言自動建構。
- **插件生態＋MCP**：數百個插件、事件驅動架構與元件擴充，並支援 Model Context Protocol 工具。
- **Web 管理面板**：瀏覽器設定、管理與監控所有 bot，免改設定檔。
- **生產級防護**：存取控制、限流、敏感詞過濾、監控告警與例外處理。
- **多種部署方式**：一行安裝腳本（lbctl CLI）、Docker Compose、K8s、寶塔、Zeabur／Railway 一鍵部署，或官方 LangBot Cloud。

## 怎麼用

### 一行安裝（自架）

```bash
# macOS / Linux
curl -fsSL https://langbot.app/install.sh | bash
# 完成後開 http://localhost:5300，之後用 lbctl upgrade 升級
```

### Docker Compose

```bash
git clone https://github.com/langbot-app/LangBot
cd LangBot/docker
docker compose --profile all up -d
```

### 基本流程

1. 在 Web 面板新增模型供應商（例如 OpenAI 或本機 Ollama）。
2. 建立 pipeline，選擇內建 Agent 或外接 Dify／n8n。
3. 新增 bot，填入 Discord／Telegram 等平台的 token 並綁定 pipeline。
4. 視需要安裝插件、MCP 工具或建立知識庫。

> 本頁指令依官方 README 整理，收錄時未在本機實際執行。

## 跟其他方案的關係

| 方案 | Stars | 類型 | 平台覆蓋 | 特色 |
|------|-------|------|----------|------|
| **LangBot** | ⭐20.6k | IM Agent 平台 | 13+ 平台含 Matrix 橋接 | 工作流畫布、外接 Dify/n8n、生產級防護 |
| [[AstrBotDevs-AstrBot\|AstrBot]] | ⭐36.7k | IM 優先 Agent 平台 | 15+ 平台 | Agent Sandbox、1000+ 插件 |
| [[zhayujie-CowAgent\|CowAgent]] | ⭐45.6k | Agent Harness | 9+ 通道 | 三層記憶、自演化、Skill Hub |
| [[langgenius-dify\|Dify]] | ⭐144.9k | LLM 應用平台 | 需外接 | 可作為 LangBot 的 Agent 後端 |
| [[hermes-agent\|Hermes Agent]] | — | 個人 Agent | Discord／Telegram 等 gateway | 偏個人助理、技能與記憶 |

此比較為依各專案 README 定位整理的編輯分析，非功能完整度實測。

← [[AI-Agent]] · [[MCP]] · [[rag]] · [[workflow-automation]] · [[self-hosted]] · [[thisnick-agent-wechat]]

## 來源

- GitHub: <https://github.com/langbot-app/LangBot>
- 官方文件：<https://langbot.app/docs/en/insight/guide>
- 插件市集：<https://space.langbot.app>
- 原始 README: `raw/2026-12-10-langbot-app-LangBot.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | [langbot-app/LangBot](https://github.com/langbot-app/LangBot) |
| Stars | ⭐20,622（2026-12-10 快照） |
| License | Apache-2.0 |
| Language | Python |
| 收錄日期 | 2026-12-10 |
