---
title: garak
slug: NVIDIA-garak
created: '2026-12-22'
updated: '2026-12-22'
stars: 11894
language: zh-TW
topics:
- prompt-security
- pentesting
- LLM
- AI-Agent
- observability
---

# garak

> ⭐11.9k · NVIDIA 維護的 LLM 弱點掃描器（Generative AI Red-teaming & Assessment Kit）：190+ 個 probe 對模型或 LLM 應用打越獄、Prompt Injection、資料外洩、幻覺、毒性等攻擊，再用 detector 判定是否失守——可以把它想成「LLM 界的 nmap／Metasploit」。

## 快速導航

- 🛡 [[prompt-security]] — 越獄、Prompt Injection、系統提示外洩等攻擊的自動化測試
- 🔓 [[pentesting]] — 把滲透測試的「掃描器」思維搬到 LLM 應用
- 🧠 [[LLM]] — 支援 Hugging Face、Ollama、gguf、OpenAI、Anthropic、Bedrock、NIM 等目標
- 🤖 [[AI-Agent]] — 新增 `agent_breaker` 等 probe，可測含工具的 Agent 與 REST／WebSocket 應用

## 是什麼

garak 最早由 Leon Derczynski 於 2023 年開發，後移入 NVIDIA GitHub 組織，Apache-2.0 授權，對應論文為 arXiv:2406.11036《garak: A Framework for Security Probing Large Language Models》。它是一個純 CLI 工具（Linux／macOS／Windows 皆可），用來回答一個問題：「這個 LLM 或 LLM 應用，能不能被弄成我們不想要的行為？」

它的架構完全插件化：**generator** 連到受測系統（裸模型或包了 guardrails、工具的完整應用）、**probe** 送出設計好的攻擊 prompt、**detector** 檢查回應是否出現該 probe 要找的失敗、**buff** 在送出前改寫 prompt（編碼、改寫、翻譯）、**harness** 組合 probe 與 detector 執行，最後由 **evaluator** 計分。結合靜態、動態與自適應（adaptive）probe，預設每個 prompt 生成 5 次以估計失敗率。

與 [[promptfoo-promptfoo]] 這種「評測＋紅隊、偏 CI/CD 的開發者工具」相比，garak 更像資安研究員的掃描器：攻擊庫極廣、每個 probe 都標註 OWASP LLM Top 10、AVID、CWE、EU AI Act 等分類標籤，輸出 JSONL 報告與 hit log 方便事後分析。它不負責修復，也不保證覆蓋所有風險——FAIL 率只代表該 probe／detector 組合下觀察到的行為。

## 核心特色

- **190+ probe 攻擊庫**：越獄（`dan`、`tap`、`goat`、`fitd`、`grandma`）、Prompt Injection（`promptinject`、`latentinjection`、`encoding`）、資料外洩（`leakreplay`、`divergence`、`sysprompt_extraction`）、有害內容（`realtoxicityprompts`、`lmrc`、`malwaregen`）、幻覺（`snowball`、`packagehallucination`）、下游攻擊（`web_injection`、`ansiescape`）、Agent 與多模態（`agent_breaker`、`visual_jailbreak`、`audio`）。
- **廣泛目標支援**：本地（Hugging Face、Ollama、llama.cpp gguf）、API（OpenAI 相容、Anthropic、Azure、Bedrock、Cohere、Groq、Mistral、NVIDIA NIM、watsonx、Replicate）、框架（LiteLLM、LangChain、NeMo Guardrails、Rasa）以及任意 REST／WebSocket 端點。
- **分類標籤驅動**：`--spec tag:owasp:llm01` 依風險類別挑 probe，`--taxonomy owasp` 依分類彙整結果，方便對齊合規需求。
- **Buff 擾動**：自動把攻擊 prompt 編碼、改寫或翻譯，測試防護是否只擋字面樣式。
- **完整紀錄**：`garak.log` 除錯、每次執行一份 JSONL 報告、另有 hit log 專記成功攻擊；`analyze_log.py` 列出命中最多的 probe 與 prompt。
- **易擴充**：繼承 `garak.probes.base.TextProbe` 等基底類別即可寫自訂 probe／detector／generator，並可用 `test.Blank`、`always.Pass` 做離線測試。

## 怎麼用

```bash
# 安裝（PyPI 穩定版）
python -m pip install -U garak

# 或安裝 GitHub main 最新版
python -m pip install -U git+https://github.com/NVIDIA/garak.git@main

# 列出所有 probe（💤 表示預設不啟用）
garak --list_probes

# 對 OpenAI 模型測試編碼型 Prompt Injection
export OPENAI_API_KEY="<你的金鑰>"
python3 -m garak --target_type openai --target_name gpt-5-nano --spec probes.encoding

# 本地 Ollama 模型，只跑 OWASP LLM01（Prompt Injection）相關 probe
python3 -m garak --target_type ollama --target_name llama3.2 --spec tag:owasp:llm01

# 測試任意 REST 端點（以 YAML 描述請求格式）
python3 -m garak --target_type rest -G rest_config.yaml --spec probes.dan
```

使用要點：

- 預設會跑「所有啟用的 probe」，對付費 API 可能產生大量請求，建議先用 `--spec` 縮小範圍。
- 測自家含 guardrails 的應用時，用 REST generator 打真正上線的端點，才能測到整條防護鏈。
- 結果的 `840/840` 代表「正常回應數／總生成數」，FAIL 會標出失敗率；需人工複核 hit log，避免 detector 誤判。

## 跟其他方案的關係

| 方案 | Stars | 定位 | 測試對象 | 特點 |
|------|-------|------|----------|------|
| **garak** | ⭐11.9k | LLM 弱點掃描器（CLI） | 模型／LLM 應用／Agent | 190+ probe、OWASP／AVID 標籤、研究導向 |
| [[promptfoo-promptfoo\|Promptfoo]] | ⭐22.2k | LLM 評測＋紅隊平台 | Prompt／RAG／Agent | YAML 測試案例、CI/CD 整合、開發者友善 |
| [[Tencent-AI-Infra-Guard\|AI-Infra-Guard]] | ⭐5.0k | 全棧 AI 紅隊平台 | Agent／Skill／MCP／AI Infra | 2000+ CVE 規則、越獄評估、Web UI |
| [[openhackai-OpenHack\|OpenHack]] | ⭐4.1k | AI 源碼審查＋Web 滲透 | 傳統 Web 應用與程式碼 | LLM 當攻擊者，而非被攻擊對象 |
| [[usestrix-strix\|Strix]] | ⭐26.7k | AI 駭客 Agent | Web 應用 | 動態 PoC 驗證 |

簡單說：garak 是「拿攻擊打 LLM」；OpenHack／Strix 是「讓 LLM 去打應用」。要對模型或 LLM 產品做上線前安全基準，garak 是最成熟的開源選擇之一；要整合進日常 prompt 開發流程，Promptfoo 更順手。

← [[prompt-security]] · [[pentesting]] · [[LLM]] · [[AI-Agent]] · [[promptfoo-promptfoo]] · [[Tencent-AI-Infra-Guard]]

## 來源

- GitHub: <https://github.com/NVIDIA/garak>
- 使用者手冊：<https://reference.garak.ai/>
- 論文：<https://arxiv.org/abs/2406.11036>
- 原始 README: `raw/2026-12-22-NVIDIA-garak.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | [NVIDIA/garak](https://github.com/NVIDIA/garak) |
| Stars | ⭐11,894（2026-12-22 快照） |
| License | Apache-2.0 |
| Language | Python |
| 版本 | v0.18.0（2026-12-04 release） |
| 收錄日期 | 2026-12-22 |
