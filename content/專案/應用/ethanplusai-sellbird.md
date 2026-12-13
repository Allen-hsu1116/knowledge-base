---
title: Sellbird
slug: ethanplusai-sellbird
created: 2026-12-10
updated: 2026-12-13
stars: 9809
language: Python
topics:
  - sales-automation
  - cold-email
  - ai-agent
  - claude-code
---

# Sellbird

> ⭐9.8k · 跑在 Claude／ChatGPT 訂閱上的開源外展業務 Agent：找公司、找決策者、驗證 email、寫個人化開發信、寄送並處理回覆，預設每封都要人工核准。

## 快速導航

- 🔗 [[AI-Agent]]
- 🔗 [[Coding-Agent-CLI]]
- 🔗 [[MCP]]
- 🔗 [[workflow-automation]]

## 是什麼

Sellbird（前身 Harvey）是一個自架的 B2B 外展（outbound）平台，把傳統要靠 Apollo、ZoomInfo、Clay 等付費工具＋業務人力完成的「名單 → 開發信 → 回覆」流程，變成一條可以端到端跑、也可以在任何一步停下的 Agent 管線。它跑在使用者自己的電腦上，預設任何信件在使用者批准前都不會寄出。

最特別的是「沒有模型 API 帳單」：Sellbird 透過 Claude Code CLI（Claude Pro/Max）或 Codex CLI（ChatGPT 方案）思考，沒有 API key 也沒有按 token 計費，並會自我節流、保留額度給使用者自己的工作。名單來源預設用免費的 OpenStreetMap，讀官網找購買訊號（例如沒有線上預約、正在投廣告、在徵某職位）時只發 HTTP 請求、不呼叫模型。

0.5 版起 Sellbird「住進你的 Agent」：執行 `sellbird connect` 後，可以在 Claude Code、Claude desktop、Codex 裡問「What needs me?」，Agent 會以卡片回報昨晚做了什麼、哪些等你核准。Agent 拿到的是權限受限的獨立金鑰，核准、寄送、購買、恢復等動作永遠需要使用者在 App 裡點擊。

## 核心特色

- **六步管線**：找公司（Discovery）→ 讀官網找購買訊號（Signals）→ 找決策者（Enrich，每家最多 2 人）→ 驗證地址（verified／risky／guess／invalid）→ 撰寫並寄送序列信 → 處理回覆。
- **訂閱制思考**：用 Claude Code 或 Codex 訂閱額度，不需 API key；名單與訊號階段零模型成本。
- **人在迴路（Human-in-the-loop）**：所有外寄信件先進 Outbox 等核准；寄前檢查（不經模型）擋下未填 merge tag、禁用詞、過長、多餘連結與無效地址；`sellbird sending pause` 一鍵停止。
- **Agent 內嵌**：在 Claude Code／Claude desktop／Codex 中以卡片查看狀態，一鍵開啟側邊面板 Dashboard。
- **最小權限設計**：Agent 金鑰受限、每次呼叫有日誌與斷路開關；設定檔中不寫入任何 key 或 token。
- **完整 Dashboard**：Today、Outbound、Inbound、People、Calendar、Numbers 六區，含 found-to-meeting 漏斗圖，手機與窄側欄皆可用。
- **可只拿名單**：驗證後 `sellbird export` 匯出給其他 sequencer 使用的 CSV。

## 怎麼用

### 讓 Claude 幫你安裝

```bash
git clone https://github.com/ethanplusai/sellbird.git
cd sellbird
claude   # 然後說「set up Sellbird for me」，repo 的 CLAUDE.md 會引導設定
```

### 手動安裝

```bash
python3.13 -m venv .venv && source .venv/bin/activate && pip install -e .
cp .env.example .env && $EDITOR .env
sellbird train https://your-company.com   # 從官網學習產品
sellbird signals --confirm free           # 確認好潛在客戶的訊號
sellbird discover                         # 找公司（預設免費來源）
sellbird dashboard                        # http://127.0.0.1:5555
sellbird run                              # 啟動循環
sellbird connect                          # 接到 Claude Code / Codex
```

前置需求：Python 3.11+、Claude Pro/Max 或 ChatGPT＋Codex CLI、一個寄信信箱（建議獨立網域並先暖信），以及 email 驗證服務。

> 本頁指令依官方 README 整理，收錄時未在本機實際執行。冷郵件涉及各地法規（如 CAN-SPAM、GDPR），使用前請自行確認合規。

## 跟其他方案的關係

| 方案 | Stars | 類型 | 模型成本 | 特色 |
|------|-------|------|----------|------|
| **Sellbird** | ⭐9.8k | 自架外展 Agent | 使用既有訂閱 | 預設人工核准、Agent 內嵌 |
| Apollo／Clay 等 SaaS | — | 商用名單＋序列信 | 訂閱＋點數 | 資料庫大，但封閉且昂貴 |
| [[ArnasDon-wacrm\|wacrm]] | ⭐3.3k | 自架 WhatsApp CRM | BYOK | 收件匣與銷售管線，偏客服 |
| [[yikart-AiToEarn\|AiToEarn]] | ⭐11.9k | 內容變現 Agent | 依模型 | 社群內容自動化，非 B2B 外展 |

此比較為依各專案 README 定位整理的編輯分析。

← [[AI-Agent]] · [[Coding-Agent-CLI]] · [[MCP]] · [[workflow-automation]]

## 來源

- GitHub: <https://github.com/ethanplusai/sellbird>
- 官網：<https://sellbird.ai>
- 原始 README: `raw/2026-12-10-ethanplusai-sellbird.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | [ethanplusai/sellbird](https://github.com/ethanplusai/sellbird) |
| Stars | ⭐9,809（2026-12-10 快照） |
| License | AGPL-3.0 |
| Language | Python |
| 收錄日期 | 2026-12-10 |
