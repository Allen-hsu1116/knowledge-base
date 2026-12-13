---
title: Weave Router
slug: weave-os-router
created: 2026-12-12
updated: 2026-12-13
stars: 6030
language: Go
topics:
  - model-router
  - ai-gateway
  - claude-code
  - codex
  - openai-compatible
---

# Weave Router

> ⭐6.0k · 給 Agent／Coding 工具用的模型路由代理：以 HMM 分類器在 50ms 內替每個請求挑最合適的模型，相容 Anthropic／OpenAI／Gemini API，官方宣稱只換端點即可省 40–70% 成本。

## 快速導航

- 🔗 [[AI-Gateway]]
- 🔗 [[Token-Optimization]]
- 🔗 [[Coding-Agent-CLI]]
- 🔗 [[litellm]]

## 是什麼

Weave Router 是 weave-os 用 Go 寫的 LLM 請求代理。它不是單純把一個 API 格式轉成另一個，而是「每一輪對話都重新決定該交給哪個模型」：路由器先把這一輪丟給 HMM（隱馬可夫模型）分類策略 sidecar 判斷屬於哪個路由群組，再從已啟用的模型中選一個轉發，支援串流、tool calls 與 vision。目標是讓 Claude Code、Codex 這類長時間跑的 Agent，簡單回合用便宜模型、困難回合才用貴模型。

有兩種用法：官方託管版（`router.weaveos.com`，含持續訓練、線上學習與模型 registry），或用自己的供應商 key 自架（Router＋Postgres＋Dashboard＋HMM sidecar，Docker Compose 一鍵起）。自架版的 HMM 是凍結的精簡版，官方明講最佳體驗是託管版；另有月費 \$10 的 Weave Max 主打用開源模型跑。

從 `router-v0.2.24` 起改為 Apache-2.0。它屬於 [[AI-Gateway]] 家族，但與 [[litellm]] 這類「統一 API／手動選模型」的閘道不同，重點在「自動選模型」這層策略。

## 核心特色

- **逐輪自動路由**：HMM classifier policy 在 <50ms 內為每個 prompt 選模型；`POST /v1/route` 可只看路由決策、不實際呼叫模型。
- **多協議相容**：同時接受 Anthropic Messages（`/v1/messages`）、OpenAI Chat Completions、OpenAI Responses（`/v1/responses`）與 Gemini（`/v1beta/models/:action`），上游可接 Anthropic、OpenAI、Gemini、OpenRouter 或任何 OpenAI 相容端點。
- **Coding 工具一鍵接入**：`npx @weave-os/router --claude / --codex / --copilot / --opencode / --pi` 自動改寫工具設定，`off`／`on`／`--uninstall` 可切回；Cursor 需用公開可達 URL 並自訂 `Weave Auto` 模型。
- **自架完整堆疊**：Router（:8080）、HMM sidecar（:8093）、Postgres（rk_ 路由金鑰、加密 BYOK、用量）、`/ui` Dashboard；多副本需 Pub/Sub 做快取失效。
- **可觀測與成本分析**：OpenTelemetry 追蹤（Honeycomb／Datadog／Grafana）、路由決策匯出、session 成本與節省報告。
- **金鑰分離**：客戶端只拿 `rk_…` 路由金鑰，供應商 key 留在 `.env.local` 或加密 BYOK。

## 怎麼用

### 託管版（需 Node 18+）

```bash
npx @weave-os/router            # 互動設定
npx @weave-os/router --claude   # 直接設定 Claude Code
npx @weave-os/router off --codex  # 把 Codex 切回原供應商
```

### 自架（需 Docker、Go 1.26+）

```bash
git clone https://github.com/weave-os/router.git
cd router
echo 'OPENROUTER_API_KEY=sk-or-v1-...' >> .env.local
echo 'ROUTER_ADMIN_PASSWORD=replace-with-a-strong-password' >> .env.local
make full-setup
npx @weave-os/router --codex --local   # 讓 Codex 改走本機 router
```

### 直接呼叫 API

```bash
curl http://localhost:8080/v1/chat/completions \
  -H 'Authorization: Bearer rk_...' \
  -H 'Content-Type: application/json' \
  -d '{"model":"gpt-4o-mini","messages":[{"role":"user","content":"Hi"}]}'
```

> 本頁指令依官方 README 整理，收錄時未在本機實際執行。「省 40–70%」為官方說法，未經獨立驗證；自架版預設 HMM sidecar 會呼叫 Google embedding API，本機 compose 預設甚至是把所有回合放同一群組的 stub 分類器（`make up-hmm` 才換成真的）。

## 跟其他方案的關係

| 方案 | Stars | 類型 | 選模型方式 | 特色 |
|------|-------|------|------------|------|
| **Weave Router** | ⭐6.0k | 智慧模型路由代理 | HMM 分類器逐輪自動選 | 針對 Coding Agent 省成本，託管＋自架 |
| [[litellm\|LiteLLM]] | ⭐20k | 統一 API 閘道 | 呼叫端指定模型（可設 fallback） | 100+ Provider 統一 OpenAI 格式 |
| [[diegosouzapw-OmniRoute\|OmniRoute]] | ⭐9.5k | AI Gateway | 規則／配額路由 | 236+ 提供者、token 壓縮 |
| [[tashfeenahmed-freellmapi\|FreeLLMAPI]] | ⭐19.8k | 免費額度聚合閘道 | 依配額、速度、可靠度路由 | 自動 failover |
| [[Wei-Shaw-sub2api\|Sub2API]] | ⭐38.8k | 訂閱帳號池閘道 | 帳號池分配 | 計費、限流；有 ToS 風險 |
| [[lidge-jun-opencodex\|opencodex]] | ⭐17.3k | Coding Agent 本地代理 | 提供者路由 | 協議轉換＋dashboard |

此比較為依各專案 README 定位整理的編輯分析，非實測。

← [[AI-Gateway]] · [[Token-Optimization]] · [[Coding-Agent-CLI]]

## 來源

- GitHub: <https://github.com/weave-os/router>
- 官網：<https://weaveos.com/products/router>
- 原始 README: `raw/2026-12-12-weave-os-router.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | [weave-os/router](https://github.com/weave-os/router) |
| Stars | ⭐6,030（2026-12-12 快照） |
| License | Apache-2.0（自 router-v0.2.24 起） |
| Language | Go |
| 建立日期 | 2026-04-27 |
| 收錄日期 | 2026-12-12 |
