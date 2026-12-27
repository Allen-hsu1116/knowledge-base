---
title: "Future AGI"
slug: future-agi-future-agi
created: 2026-12-27
updated: 2026-12-27
stars: 6484
language: Python
topics: ["observability", "AI-Gateway", "AI-Agent", "llm-evaluation", "guardrails", "opentelemetry"]
---

# Future AGI

> ⭐6.5k · 開源可自架的「自我改進 AI Agent」基礎設施：Trace → Evaluate → Simulate → Improve → Protect 一個閉環，OpenTelemetry 追蹤 50+ 框架、130+ 內建 eval 與 Agent-as-a-judge、模擬使用者測試世界、Epoch 自動找修正、Go 寫的 OpenAI 相容 Gateway＋Guardrails；核心 Apache-2.0。

## 快速導航

- 📈 [[observability\|可觀測性]] — Tracing、Dashboard、Alerts、Error Feed 是第一環
- 🚪 [[AI-Gateway]] — 內建 Agent Command Center：一個 API 接所有模型、路由、快取、預算
- 🔍 [[langfuse-langfuse\|Langfuse]] — 最接近的開源 LLM 觀測＋評測平台
- 🧪 [[promptfoo-promptfoo\|Promptfoo]] — CLI 型評測／紅隊工具，可對照
- 🔐 [[prompt-security\|Prompt 安全]] — Gateway Guardrails 掃 PII、Prompt Injection、外洩金鑰

## 是什麼

Future AGI 把自己定位成「**讓 AI Agent 自我改進的基礎設施**」。它的論點是：更好的模型對所有 Agent 都有幫助，但模型本身不知道上週哪些回答錯了、沒辦法在使用者看到之前測試修正、也無法確認修正有沒有弄壞別的東西。Future AGI 用一個繞著你的 Agent 轉的迴圈補上這些工作：**Trace**（逐步記錄每次執行）→ **Evaluate**（判斷每次執行對錯與原因）→ **Simulate**（用擬真使用者在測試世界裡打你的 Agent）→ **Improve**（找出修正並在上線前證明有效）→ **Protect**（Gateway 與 Guardrails 保護線上流量，新的 trace 又回到迴圈起點）。

評測是它最有份量的部分：除了 LLM-as-a-judge 與程式碼 eval，還有 **Agent-as-a-judge**——評審 Agent 會沿著 trace 樹逐個 span 找出錯的那一步，能開網路搜尋、知識庫或 MCP 工具查證事實，長 trace 自動壓縮，還可以選 Quick／Agent／Auto 深度。模擬測試會讀你的 Agent（repo、上傳或 Vapi／Retell／LiveKit 語音 Agent），建一個「測試世界」：工具呼叫打到的是種好資料的 Postgres／Redis／信箱／Slack 副本，所以「已幫你取消訂單」但訂單其實還在的情況會被判失敗。

整個平台開源、可自架（Docker Compose 單機、Distributed、Helm），核心 Apache-2.0；但 `ee/` 目錄屬企業授權，Error Feed、Insights、Instant eval、Turing／Protect 模型、Epoch 在自架版需要 Enterprise license key。自架版**預設開啟部署遙測**，會回傳管理員 email，可用 `--no-telemetry` 關閉。

## 核心特色

- **Tracing 與監控**：OpenTelemetry 為底，traceAI 自動埋點 50+ 框架（OpenAI、Anthropic／Claude Agent SDK、LangChain／LangGraph、LlamaIndex、CrewAI、DSPy、Vercel AI SDK、Mastra…），`fi-instrument python app.py` 零程式碼追蹤；含 sessions、使用者、live evals、儀表板、Email／Slack 告警。
- **評測**：130+ 內建 eval（幻覺、groundedness、工具使用、任務完成、PII、毒性、JSON 有效性），Agent／LLM／Code 三種 judge、加權 Composite eval、錯誤定位、回饋重評；可在資料集、線上 trace、模擬通話或 **CI 每個 PR** 上跑。
- **資料集、實驗、標註**：從檔案、production trace、Hugging Face 建資料集；多組 prompt／模型並排比較；人工標註佇列含一致性統計。
- **模擬測試世界**：自動理解 Agent 用途與工具、建立帶種子資料的沙箱副本、persona 化的文字／語音模擬使用者、每情境最多 20 次重複抓偶發錯誤、單次 build 最多 1,000 情境；可把 production 失敗案例轉成回歸測試。
- **Improve**：Epoch 從失敗執行出發搜尋能修好失敗又不破壞通過案例的 Agent 版本（限定可改範圍與成本），在沒看過的案例上驗證；Prompt 優化支援 GEPA、ProTeGi、PromptWizard、貝氏搜尋等。
- **Gateway＋Guardrails**：Go 寫的 OpenAI 相容端點，原生支援 OpenAI、Anthropic、Gemini、Bedrock、Azure、Cohere 與自架模型；round-robin／權重／最低延遲／最低成本路由、重試與熔斷、精確＋語意快取、金鑰預算與限流、Shadow 實驗、MCP 與 A2A 流量；15 家 guardrail 供應商（Lakera、Presidio、Llama Guard…）。
- **Build 工具**：Prompt 版本管理、Agent Playground 畫布、知識庫、Falcon AI 儀表板內 Agent、MCP server 讓 Coding Agent 直接查失敗 trace。

## 怎麼用

自架（Docker Compose v2.24+，至少 2 vCPU／4 GB）：

```bash
git clone https://github.com/future-agi/future-agi.git
cd future-agi
./bin/install                 # 加 --no-telemetry 關閉遙測；--distributed 為分散式
# 完成後到 http://localhost:3000，在 Keys 建立 API key 與 secret
```

在你的 app 加上追蹤：

```bash
pip install -U "fi-instrumentation-otel>=1.5.0" traceai-openai openai
export FI_API_KEY="<key>" FI_SECRET_KEY="<secret>" FI_PROJECT_NAME="my-agent"
export FI_BASE_URL="http://localhost:8000" FI_TRACES_URL="http://localhost:4318"   # 自架才需要
fi-instrument python app.py   # 原本的 OpenAI 程式碼不用改
```

也可在程式內 `fi_instrumentation.init(project_name="my-agent")`，TypeScript 用 `@traceai/fi-core`。首次安裝會拉約 800 MB 映像並跑 10–20 分鐘 migration；Standalone 資料之後**無法**遷移到 Distributed／Helm，要先選好。本頁依 README 整理，未實機測試。

## 跟其他方案的關係

| 方案 | 定位 | 與 Future AGI 的差異 |
|---|---|---|
| Future AGI | 觀測＋評測＋模擬＋自動改進＋Gateway 一體 | 範圍最廣，主打閉環「自我改進」；進階功能需企業授權 |
| [[langfuse-langfuse\|Langfuse]] | 開源 LLM 觀測、評測、Prompt 管理 | 成熟社群大；沒有模擬測試世界與內建 Gateway |
| [[promptfoo-promptfoo\|Promptfoo]] | CLI 評測與紅隊、CI 整合 | 輕量、測試導向；Future AGI 是常駐平台 |
| [[NVIDIA-garak\|garak]] | LLM 弱點掃描器 | 專注安全探測；Future AGI 以 Guardrails 做線上防護 |
| [[NVIDIA-SkillEvaluator\|SkillEvaluator]] | Agent Skill 評測 | 評 skill 品質；Future AGI 評整個 Agent 執行軌跡 |
| [[AI-Gateway]] 各家（如 [[Wei-Shaw-sub2api\|Sub2API]]） | 模型統一入口與路由 | Future AGI 的 Gateway 與 eval／trace 共用資料 |

← [[observability]] · [[AI-Gateway]] · [[AI-Agent]] · [[prompt-security]] · [[langfuse-langfuse]]

## 來源

- GitHub：https://github.com/future-agi/future-agi
- 文件：https://docs.futureagi.com
- traceAI：https://github.com/future-agi/traceAI
- Raw 檔案：`raw/2026-12-27-future-agi-future-agi.md`
- API metadata：`raw/2026-12-27-future-agi-future-agi.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/future-agi/future-agi |
| **Stars** | ⭐6,484 |
| **License** | Apache-2.0（核心）＋ Future AGI Enterprise License（`ee/`） |
| **Language** | Python |
| **最新版本** | v1.68.2（2026-12-25） |
| **收錄日期** | 2026-12-27 |
