---
title: ARTEX
slug: BaaRai-ARTEX
created: 2026-12-13
updated: 2026-12-13
stars: 39.2k
language: Go
topics: ["ai-agents", "autonomous-agents", "penetration-testing", "red-team", "bug-bounty", "security-automation", "mcp", "llm"]
---

# ARTEX

> ⭐39.2k · 自架、模型無關的自主 AI 滲透測試平台：Planner 拆解目標、Worker 在沙箱跑真實工具，每個漏洞都綁定錄下的 HTTP 流量當證據

## 快速導航

- 🔒 **滲透測試** → [[pentesting]]
- 🤖 **AI Agent** → [[AI-Agent]]
- 📦 **沙箱隔離** → [[sandbox]]
- 🕸 **知識圖譜** → [[Knowledge-Graph]]
- 🔌 **MCP** → [[MCP]]

## 是什麼

ARTEX 是一個由 LLM 驅動的自架滲透測試平台，主打「Autonomous penetration testing that keeps its receipts」——自主測試，而且每一步都留下收據。它不是把掃描器包一層聊天介面：Planner 把測試目標拆成多個 intent，Worker 認領 intent 後在容器沙箱裡執行 Kali／Bash／HTTP 等真實工具，結果再寫回圖譜，觸發下一輪規劃，形成閉環，直到 `prove_goal` 證明目標達成為止。

核心設計是「雙圖譜」：跨任務共享的**資產圖**（root_domain → subdomain → ip → service → app → endpoint）記錄「有什麼」，每個任務獨立的**探索圖**（goal / intent / fact / finding / hint）記錄「試了什麼、得到什麼、為什麼」，兩者用 anchor 連結，順便算出資產測試覆蓋率。所有發現都可以綁定錄製 MITM proxy 抓到的 request/response，只有在有證據引用支撐時才會標成 `verified`。

這個 repo 是原作者 Autumn-27 的 ARTEX 的社群延續版（原 repo 已不公開），AGPL-3.0 授權。後端是單一 Go 執行檔，內嵌 Next.js UI，只依賴 PostgreSQL；LLM 可接 Anthropic、OpenAI、OpenAI 相容中轉、Bedrock gateway 或本機 Ollama。上線約兩個月就衝到 39k stars、151 位貢獻者，是目前 AI 滲透測試賽道最熱門的專案之一。⚠️ 僅限書面授權的目標使用。

## 核心特色

- **事件驅動的 Planner／Worker 閉環**：圖譜一有變化就喚醒 Planner，派發 0..N 個 intent；Worker 用 `claimNext` 認領、執行、寫回 fact／asset／finding。Planner 保留跨喚醒的 todolist，能處理「找到注入 → 拿到憑證 → 橫向移動」這種有先後順序的攻擊鏈
- **雙圖譜 + 覆蓋率**：資產圖由程式去重、Agent 只提交原始觀察；探索圖記錄推理脈絡；anchor 把兩者連起來，提供力導向覆蓋圖，一眼看出哪些資產還沒測過
- **證據優先，不是聊天紀錄**：錄製 MITM proxy（:8788，自簽 CA）追蹤每個 Bash／HTTP 呼叫；瀏覽器擴充套件可在登入後擷取需驗證網站的流量；finding 帶 POE 等級與驗證狀態，支援流量重放、`retester` Agent 自動複測（仍可重現／已修復／無法確認）
- **自主但有煞車**：攔截閘門（string／regex／argv 前綴規則）、scope 與 target gate、任務／intent 級 token 與回合預算、目標噪音調速器（quiet／balanced／aggressive）、工具輸出用 nonce 標記包起來防 prompt injection
- **Turbo 模式**：按任務開關，自動核准 target／攔截請求，但 deny 規則與持久性變更（自訂工具、MCP server、skill）仍須人工核准
- **Worker 共享記憶**：Worker 能搜尋彼此的執行軌跡（`search_all_worker_traces`），沒升級成正式 fact 的錯誤訊息、隱藏參數也能被下一個 Worker 再利用
- **多 LLM 輪替與 failover**：一個任務可掛多個 LLM profile，Worker intent 依 A、B、A、B 輪替到不同供應商，失敗自動切換；有完整 token 帳本與快取讀寫統計
- **容器沙箱（預設 required）**：每個任務有獨立內網與 HTTP／SOCKS5 egress 白名單 proxy；可選 Ghidra sidecar 做二進位靜態分析，也能透過 MCP、skills、memory 擴充

## 怎麼用

### 一鍵安裝（推薦）

```bash
git clone https://github.com/BaaRai/ARTEX.git
cd ARTEX
./install.sh   # 偵測/安裝 Docker，選「全 Docker」或「本機編譯」
```

### Docker Compose 手動部署

```bash
cp .env.example .env            # 設 POSTGRES_PASSWORD、ARTEX_RUNNER_TOKEN（可選 LLM key）
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose up -d            # 啟動 PostgreSQL、面板、runner

# 首次登入需要 setup token
docker compose logs artex | grep "Setup token"
```

開啟 `http://localhost:8787`。macOS／Windows 的 Docker Desktop 要再疊 `-f docker-compose.desktop.yml`，否則隔離自檢會失敗。

### 基本流程

1. 在 **System → LLM** 設定 LLM profile（Anthropic／OpenAI／Ollama 等）
2. 建立公司與 scope，或從 ScopeSentry 同步資產
3. 建立任務、設定目標、預算與攔截規則
4. 觀察探索圖與 Worker 工具呼叫，必要時人工核准或接手瀏覽器（CAPTCHA／2FA）
5. 檢視 findings 與綁定的流量證據，匯出報告

## 跟其他方案的關係

| 方案 | 定位 | 與 ARTEX 的差異 |
|------|------|----------------|
| **ARTEX** | 自架多 Agent 滲透測試平台 | 雙圖譜、流量證據綁定、攔截閘門、Go 單一執行檔 |
| [[vxcontrol-pentagi\|PentAGI]] | 全自主多 Agent 滲透測試 | 同為 Go + 沙箱 + 圖譜；PentAGI 用 Graphiti/Neo4j 做記憶，ARTEX 更重證據鏈與人工核准閘門 |
| [[BitterSecurity-Decepticon\|Decepticon]] | 自主紅隊 Agent | Decepticon 走完整紅隊攻擊鏈 + C2；ARTEX 偏資產覆蓋與可稽核的漏洞發現 |
| [[usestrix-strix\|Strix]] | AI 駭客 Agent | Strix 重動態 PoC 與 CI/CD 整合；ARTEX 是長時間運行的平台型服務 |
| [[KeygraphHQ-shannon\|Shannon]] | 白箱 AI 滲透測試 | Shannon 讀原始碼找洞；ARTEX 以黑箱外部攻擊面探索為主 |
| [[SnailSploit-Claude-Red\|Claude-Red]] | Claude 紅隊技能包 | Skill 形式掛在 Coding Agent；ARTEX 是完整自架服務棧 |

ARTEX 跟 [[vxcontrol-pentagi|PentAGI]]、[[BitterSecurity-Decepticon|Decepticon]] 是同一波「多 Agent + 沙箱 + 圖譜」的自主滲透測試路線，最大差異在**可稽核性**：每個 finding 都要有錄製流量背書，每個自主動作都要過 scope／approval／budget 三道關卡，比較貼近正式滲透測試交付物的要求。

← [[pentesting]] · [[AI-Agent]] · [[sandbox]] · [[Knowledge-Graph]] · [[MCP]] · [[prompt-security]] · [[self-hosted]]

## 相關概念

← [[pentesting]] · [[AI-Agent]] · [[sandbox]] · [[Knowledge-Graph]] · [[MCP]] · [[prompt-security]] · [[self-hosted]] · [[vxcontrol-pentagi]] · [[BitterSecurity-Decepticon]]

## 來源

- GitHub: https://github.com/BaaRai/ARTEX
- raw/2026-12-13-BaaRai-ARTEX.md

---

| 欄位 | 資訊 |
|------|------|
| GitHub | https://github.com/BaaRai/ARTEX |
| Stars | ⭐39,237 |
| License | AGPL-3.0 |
| Language | Go（+ TypeScript／Next.js UI） |
| 收錄日期 | 2026-12-13 |
