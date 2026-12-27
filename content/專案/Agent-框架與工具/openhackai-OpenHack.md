---
title: OpenHack
slug: openhackai-OpenHack
created: '2026-12-22'
updated: '2026-12-27'
stars: 4093
language: zh-TW
topics:
- pentesting
- AI-Agent
- sandbox
- harness-engineering
- Coding-Agent-CLI
---

# OpenHack

> ⭐4.1k · 自稱「#1 開源滲透測試 Harness」的本地 AI 資安掃描器：多 Agent 審查原始碼並逐一質疑、驗證候選漏洞，或在 Docker 沙箱裡對授權的 Web 應用做外部滲透並寫出可執行 PoC；可直接沿用 Codex／Claude Code 訂閱。

## 快速導航

- 🛡 [[pentesting]] — 白箱源碼審查＋黑箱 Web 滲透，兩條流程共用一個 Findings 收件匣
- 🤖 [[AI-Agent]] — 地圖→分派→挑戰→裁決的多 Agent 流程，每個發現由獨立 Agent 重現
- 📦 [[sandbox]] — 滲透測試在 Docker 沙箱執行，唯一出口是限制 scope 的 egress proxy
- 🧰 [[harness-engineering]] — 「Pentest Harness」：工具權限、花費上限、checkpoint 與驗證流程由 Harness 掌控
- 💻 [[Coding-Agent-CLI]] — 可借用 Codex／Claude Code CLI 登入，但停用其原生執行工具

## 是什麼

OpenHack 是 2026 年 5 月建立的開源專案（v2.1.1，TypeScript／Bun，滲透引擎以 Python 寫成並跑在容器中），提供單一執行檔 `openhack`：啟動後在 `127.0.0.1:6969` 開出瀏覽器儀表板，也可完全用終端機操作。它做兩件事——**Source scan**：把程式碼庫建立地圖、分派聚焦的源碼審查任務、對每個候選漏洞再派 Agent 反方挑戰、最後裁決證據，確認的漏洞附上 PoC（但不替你執行）；**Pentest**：從外部對「正在運行、你有授權的 Web 應用」做測試，全程在 Docker 沙箱內，每個發現由另一個 Agent 獨立重現並實際跑 PoC。

它的設計重點在「Harness」而不是模型：OpenHack 自己掌控掃描流程與來源工具，模型只是可替換的大腦。支援 OpenAI、Anthropic、Morph、OpenRouter／Together／Groq／DeepSeek 等 OpenAI 相容服務、本地 vLLM／Ollama／LM Studio，也能直接沿用 Codex 或 Claude Code 的訂閱登入——此時它在隔離暫存目錄呼叫官方 CLI 並停用其原生執行工具，不複製登入 token。所有掃描紀錄、發現、筆記與設定都存在本機 `~/.openhack`，不需帳號。

資安治理方面做得相當細：每個 pentest 請求都帶 `X-OpenHack-Engagement` 標頭讓目標擁有者能辨識與封鎖、每個 engagement 記錄授權人且變更範圍時再確認、egress proxy 只放行 scope 內主機、每次掃描有花費上限（預設 \$50）與時間上限。要注意的是：Source scan 的結果是 AI 源碼審查，不等於已被證實可利用；源碼片段會送到你選的遠端模型供應商；授權已從 MIT 改為 AGPL-3.0-only（v2.0.0 以前仍為 MIT）。

## 核心特色

- **兩種掃描模式**：白箱 Source scan（讀不執行程式碼）＋黑箱 Pentest（Docker 沙箱、外部攻擊視角），發現匯入同一個 Findings 收件匣。
- **對抗式驗證**：候選漏洞會被另一個 Agent 挑戰、再由裁決步驟判斷證據；pentest 發現由獨立 Agent 重現並跑 PoC，降低 AI 誤報。
- **沙箱與出口管控**：滲透引擎、Agent 沙箱（含瀏覽器、curl、ffuf、sqlmap）、egress proxy 三個 image；proxy 只允許 scope 內主機。
- **訂閱模式**：可用 Codex／Claude Code CLI 登入做 Source scan（Pentest 目前需 OpenAI、Morph 或 OpenAI 相容端點）。
- **成本與韌性控制**：依公開 token 價格估算成本並設上限、可設 worker 數與 tool rounds、Ctrl+C 存 checkpoint 可 resume，未完成的掃描標記 Partial。
- **CI 友善 CLI**：`openhack scan . --json --fail-on high`，以結束碼 `2` 表示有符合門檻的已驗證漏洞，可直接卡 PR。
- **OpenHack Assistant**：用自然語言查詢發現、啟動／恢復掃描；建立或啟動 pentest 前會出現需人工核准的 Run／Cancel 卡片，API 金鑰不經過聊天。
- **隱私取向**：只監聽 loopback、遵守 `.gitignore`／`.openhackignore`、OpenAI 請求帶 `store: false`；唯一遙測是匿名安裝／更新事件，可關閉。

## 怎麼用

```sh
# 安裝（macOS / Linux，會驗證 SHA-256，裝到 ~/.local/bin）
curl -fsSL https://install.openhack.com | sh
export PATH="$HOME/.local/bin:$PATH"

# 開啟儀表板（http://127.0.0.1:6969），依引導連接 provider、選模型與專案
openhack

# 用 API 金鑰從終端掃描
export ANTHROPIC_API_KEY='your-api-key'
openhack scan /path/to/project --anthropic

# 沿用 Claude Code 訂閱
claude auth login
openhack scan /path/to/project --claude-code

# CI：輸出 JSON，有 high 以上已驗證漏洞時回傳 exit code 2
openhack scan . --json --fail-on high --context 'Multi-tenant API; verify tenant isolation.'

# 查看與處理發現
openhack findings --severity high --state open
openhack status SCAN_ID:FINDING_ID resolved
```

使用要點：

- Pentest 需要 Docker（Docker Desktop／OrbStack／Colima）運行中，從儀表板 Pentests 頁面建立 engagement。
- 只測試自己擁有或取得書面授權的系統；敏感路徑先寫入 `.openhackignore` 再掃描。
- API 金鑰以明文存在 `~/.openhack/credentials.json`（限擁有者讀取），共用機器上要留意。

## 跟其他方案的關係

| 方案 | Stars | 類型 | 模式 | 驗證／治理 |
|------|-------|------|------|-----------|
| **OpenHack** | ⭐4.1k | 本地 AI 掃描器＋Pentest Harness | 白箱源碼＋黑箱 Web | 對抗式挑戰、獨立重現、egress proxy、花費上限 |
| [[KeygraphHQ-shannon\|Shannon]] | ⭐42.7k | 白箱滲透 Agent | 源碼＋動態驗證 | 以實際利用證明漏洞 |
| [[usestrix-strix\|Strix]] | ⭐26.7k | AI 駭客 Agent | 動態 Web 測試 | Graph of Agents、PoC 驗證、CI/CD |
| [[BaaRai-ARTEX\|ARTEX]] | ⭐39.2k | 自架自主滲透平台 | 黑箱網路／Web | 攔截閘門、預算、流量證據綁定 |
| [[vxcontrol-pentagi\|PentAGI]] | ⭐19.4k | 全自主多 Agent | 黑箱 | Docker 沙箱＋知識圖譜 |
| [[0x4m4-hexstrike-ai\|HexStrike AI]] | ⭐15.8k | MCP 工具伺服器 | 由外部 Agent 決定 | 無內建沙箱 |
| [[NVIDIA-garak\|garak]] | ⭐11.9k | LLM 弱點掃描器 | 攻擊 LLM 本身 | probe／detector 失敗率 |

OpenHack 的差異化在「一個執行檔、本地儀表板、可沿用現有 Coding Agent 訂閱」，門檻比 ARTEX／PentAGI 低；與 Shannon、Strix 相比則同時涵蓋源碼審查與外部滲透。官網 benchmark 屬官方自述，選型時應以自家專案實測為準。

← [[pentesting]] · [[AI-Agent]] · [[sandbox]] · [[harness-engineering]] · [[Coding-Agent-CLI]] · [[KeygraphHQ-shannon]] · [[usestrix-strix]]

## 來源

- GitHub: <https://github.com/openhackai/OpenHack>
- 官網與 benchmark：<https://openhack.com/benchmarks>
- Release v2.1.1：<https://github.com/openhackai/OpenHack/releases/tag/v2.1.1>
- 原始 README: `raw/2026-12-22-openhackai-OpenHack.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | [openhackai/OpenHack](https://github.com/openhackai/OpenHack) |
| Stars | ⭐4,093（2026-12-22 快照） |
| License | AGPL-3.0-only（v2.0.0 及更早為 MIT） |
| Language | TypeScript（Bun）＋ Python 滲透引擎 |
| 版本 | v2.1.1（2026-12-18 release） |
| 收錄日期 | 2026-12-22 |
