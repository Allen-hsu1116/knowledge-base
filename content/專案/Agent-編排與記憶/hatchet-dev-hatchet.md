---
title: Hatchet
slug: hatchet-dev-hatchet
created: '2027-01-01'
updated: '2027-01-01'
stars: 8765
language: Go
topics:
- workflow-engine
- durable-execution
- task-queue
- AI-Agent
- self-hosted
---

# Hatchet

> ⭐8.8k · 以 Postgres 為持久層的背景任務／AI Agent／durable workflow 編排引擎：佇列、重試、排程、DAG、durable tasks、限流與公平排程、即時監控一次到位；Python／TypeScript／Go／Ruby SDK，可自架或用 Hatchet Cloud，MIT。

## 快速導航

- 🔄 [[workflow-automation]] — 程式碼優先的工作流與排程底層，不是拖拉式自動化
- 🤖 [[AI-Agent]] — 長時間執行、會失敗要重試的 Agent 任務需要 durable execution
- 🏠 [[self-hosted\|自架 AI 平台]] — 只依賴 Postgres，自架門檻低

## 是什麼

Hatchet 是一個用 Go 寫的任務編排平台，目標是把「背景任務佇列」「DAG 工作流」「durable execution」三種常被拆成不同系統的東西收斂到一個平台。應用程式用 Python、TypeScript、Go 或 Ruby SDK 把函式註冊成 task，由 worker 拉取執行；Hatchet 負責排隊、重試、排程、路由、併發控制，以及把每次執行的歷史持久化下來供監控與重播。

它最大的技術特點是**用 Postgres 同時當任務執行時與可觀測性系統的持久層**。傳統 Celery／BullMQ 把任務放在 Redis 或 RabbitMQ，執行完就不留紀錄，很難做複雜工作流與事後重播；Hatchet 則是 durable queue，保存所有執行歷史（在保留期內），代價是資源消耗較高——官方壓測約 10k tasks/s，吞吐量低於純 Redis 方案。

在 AI Agent 情境下，Hatchet 的價值是讓 Agent 長任務變得可靠：LLM 呼叫失敗要退避重試、第三方 API 要限流、每個使用者要公平排程、任務中途要等事件或睡一段時間再繼續，這些都是 durable tasks 與併發政策原生支援的。官方定位它可以直接替換 Temporal 或 DBOS 的 workflow。

## 核心特色

- **背景任務**：函式即 task，支援 fire-and-forget 與 fire-and-wait（訂閱結果）；可設定重試政策與指數退避。
- **排程與觸發**：cron、scheduled runs、事件觸發、durable event waits、webhook 觸發。
- **Durable tasks＋DAG**：durable tasks 可從失敗中恢復，適合長流程；DAG 適合資料管線；支援 durable sleep 與事件等待組合出暫停／恢復條件。
- **規模化控制**：優先權、靜態與動態限流（可做 per-user rate limit）、依動態 key 的公平併發、worker slots 防止過載、worker labels／affinity 路由。
- **可觀測性**：即時 Web UI 含告警、監控、日誌；OpenTelemetry（內建 collector 或外部目的地）、Prometheus metrics。
- **多租戶**：預設 multi-tenant，內建使用者與角色，一個實例可給多個團隊用。
- **部署彈性**：Hatchet CLI 一鍵用 Docker 起本地伺服器；也有 Hatchet Cloud（自動擴展、多區域、SSO）。

## 怎麼用

### 本地啟動（需 Docker）

```bash
curl -fsSL https://install.hatchet.run/install.sh | bash
hatchet --version
hatchet server start
```

### 接入 SDK

```bash
# Python
pip install hatchet-sdk
# TypeScript
npm install @hatchet-dev/typescript-sdk
# Go
go get github.com/hatchet-dev/hatchet
```

### 適合的場景

- **AI Agent 長任務**：把每一步 LLM／工具呼叫包成 durable task，失敗自動重試、狀態不丟。
- **對外 API 限流**：對 OpenAI／Anthropic 等供應商做全域或 per-user rate limit。
- **排程工作**：取代 crontab＋自寫重試，例如每日收盤後跑資料更新與策略掃描。
- **資料管線**：DAG 串接 ETL，且要求吞吐量高於 Airflow 類平台（>100/s）。

### 使用界線

- 安裝腳本用 `curl | bash`，正式環境建議先讀腳本或依 self-hosting 文件部署。
- 需要極高吞吐、不需保留歷史的純佇列，Redis 系方案會更省資源。
- 沒有 Airflow／Dagster 那種大量現成資料連接器，整合要自己寫。

## 跟其他方案的關係

| 方案 | Stars | 類型 | 持久化 | 強項 | 授權 |
|------|-------|------|--------|------|------|
| **Hatchet** | ⭐8.8k | 佇列＋DAG＋durable execution | Postgres | 一站式、限流／公平排程、好自架 | MIT |
| Temporal／DBOS | — | Durable execution | 自有／Postgres | 成熟的 durable workflow | MIT／各異 |
| Celery／BullMQ | — | 任務佇列 | Redis／RabbitMQ（不留歷史） | 高吞吐 | BSD／MIT |
| Airflow／Prefect／Dagster | — | 資料 DAG 平台 | 資料庫 | 大量資料連接器 | Apache-2.0 等 |
| [[n8n-io-n8n\|n8n]] | — | 視覺化工作流 | 資料庫 | 400+ 整合、低程式碼 | Sustainable Use |
| [[google-ax\|AX（Google）]] | ⭐7.6k | Agent 任務編排 | — | Agent Substrate、suspend/resume | 見原頁 |
| [[bytedance-deer-flow\|DeerFlow 2.0]] | ⭐68k | Agent 編排框架 | — | 子 Agent、沙箱 | 見原頁 |

Hatchet 位在「Agent 框架之下、基礎設施之上」：DeerFlow、LangGraph 這類框架決定 Agent 怎麼思考，Hatchet 負責讓這些步驟可靠地排隊、重試與被觀測。

## 相關概念

← [[workflow-automation]] · [[AI-Agent]] · [[self-hosted\|自架 AI 平台]] · [[n8n-io-n8n]] · [[google-ax]] · [[bytedance-deer-flow]]

## 來源

- GitHub: <https://github.com/hatchet-dev/hatchet>
- 文件：<https://docs.hatchet.run>
- 官網：<https://hatchet.run>
- 原始 README: `raw/2027-01-01-hatchet-dev-hatchet.md`
- Metadata: `raw/2027-01-01-hatchet-dev-hatchet.metadata.json`

---

| 項目 | 值 |
|------|-----|
| GitHub | [hatchet-dev/hatchet](https://github.com/hatchet-dev/hatchet) |
| Stars | ⭐8,765（2027-01-01 快照） |
| License | MIT |
| Language | Go |
| 最新版本 | v0.123.4（2026-12-07） |
| 收錄日期 | 2027-01-01 |
