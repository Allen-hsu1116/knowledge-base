---
title: HexStrike AI
slug: 0x4m4-hexstrike-ai
created: '2026-12-20'
updated: '2026-12-20'
stars: 15753
language: zh-TW
topics:
- MCP
- pentesting
- AI-Agent
- prompt-security
- sandbox
---

# HexStrike AI

> ⭐15.8k · 把 150+ 個資安工具（nmap、nuclei、sqlmap、ghidra、prowler…）包成 MCP 工具的 Python 伺服器，讓 Claude／GPT／Copilot 等 Agent 自主執行滲透測試、漏洞探索、CTF 與 Bug Bounty 流程；僅限授權目標。

## 快速導航

- 🔌 [[MCP]] — 以 FastMCP 把整套 Kali 工具鏈暴露給任何 MCP 客戶端
- 🛡 [[pentesting]] — AI 驅動的自動化滲透測試／紅隊工作流
- 🤖 [[AI-Agent]] — 內建 12+ 個「專職 Agent」負責選工具、調參數、串攻擊鏈
- 📦 [[sandbox]] — 官方建議只在隔離 VM／專用測試環境執行

## 是什麼

HexStrike AI（v6.0）是 OTT Cybersecurity LLC 開發、MIT 授權的開源專案。它由兩個元件組成：`hexstrike_server.py` 是一個 Flask 風格的 HTTP 伺服器（預設 `localhost:8888`），負責實際呼叫系統上安裝的資安工具並管理行程；`hexstrike_mcp.py` 則是 MCP 轉接層，把伺服器的能力包成 `nmap_scan()`、`nuclei_scan()`、`ghidra_analyze()`、`trivy_scan()` 等 MCP 工具，讓 Claude Desktop、Cursor、VS Code Copilot、Roo Code 等客戶端直接叫用。

它的定位不是「另一個掃描器」，而是 LLM 與既有攻防工具之間的橋樑：Agent 提出目標與意圖，伺服器端的 IntelligentDecisionEngine 分析目標技術棧、挑選工具與參數，再由 BugBounty、CTF、CVE Intelligence、Exploit Generator 等工作流管理器串起多步驟流程，最後輸出漏洞卡片與風險分析。

與 [[BaaRai-ARTEX]]、[[vxcontrol-pentagi]]、[[usestrix-strix]] 這類「完整自主滲透平台」相比，HexStrike 更薄：它不自帶規劃 LLM，也沒有內建沙箱，而是把「工具層」標準化給任何 MCP Agent 使用。這讓整合非常容易，但也代表權限邊界、授權範圍與人工監督全部落在使用者身上。README 中的效能數字（如 98.7% 偵測率、24 倍加速）屬官方自述，未附可重現的評測方法，應視為行銷宣稱。

## 核心特色

- **150+ 工具封裝**：網路偵察（nmap、rustscan、masscan、amass、subfinder）、Web（gobuster、ffuf、nuclei、sqlmap、dalfox、wpscan）、密碼（hydra、hashcat、john）、二進位（ghidra、radare2、pwntools、angr）、雲端與容器（prowler、scout-suite、trivy、kube-hunter）、OSINT 等。
- **MCP 原生**：任何支援 MCP 的客戶端只要加一段 `mcpServers` 設定就能使用，不綁特定模型。
- **Intelligent Decision Engine**：依目標特徵自動選工具、最佳化參數、發掘攻擊鏈（VulnerabilityCorrelator）。
- **12+ 專職工作流 Agent**：BugBountyWorkflowManager、CTFWorkflowManager、CVEIntelligenceManager、AIExploitGenerator、TechnologyDetector、RateLimitDetector、FailureRecoverySystem 等。
- **Browser Agent**：Selenium 驅動 headless Chrome，做截圖、DOM 分析、表單偵測、安全標頭檢查與網路流量記錄，可串接 Burp 代理。
- **行程與快取管理**：LRU 智慧快取、即時行程列表／終止、效能遙測與即時 dashboard。
- **REST API**：`/api/intelligence/analyze-target`、`/select-tools`、`/optimize-parameters` 等端點可脫離 MCP 單獨呼叫。
- **v7.0 預告**：一鍵安裝、Docker、250+ 工具、桌面客戶端（尚未釋出，以官方實際 release 為準）。

## 怎麼用

### 安裝伺服器

```bash
git clone https://github.com/0x4m4/hexstrike-ai.git
cd hexstrike-ai
python3 -m venv hexstrike-env
source hexstrike-env/bin/activate
pip3 install -r requirements.txt

# 另外需自行安裝要用到的資安工具（建議在 Kali 或專用 VM）
# 例如：nmap nuclei ffuf sqlmap ghidra prowler trivy ...

python3 hexstrike_server.py --port 8888      # 啟動
curl http://localhost:8888/health             # 健康檢查（會列出可用工具）
```

### 接到 Claude Desktop／Cursor

```json
{
  "mcpServers": {
    "hexstrike-ai": {
      "command": "python3",
      "args": ["/path/to/hexstrike-ai/hexstrike_mcp.py", "--server", "http://localhost:8888"],
      "timeout": 300
    }
  }
}
```

### 使用要點

- Prompt 需先說明身分與**授權關係**（例如「我公司擁有此網站，要做授權滲透測試」），並指明使用 hexstrike MCP 工具。
- `/api/command` 可執行任意指令——**不要把伺服器暴露到公網**，README 也提醒正式部署要自行加上認證。
- 只在隔離 VM／測試網段執行，透過 dashboard 監看 Agent 實際下的指令；未授權測試屬違法行為。

## 跟其他方案的關係

| 方案 | Stars | 類型 | 規劃者 | 隔離／治理 |
|------|-------|------|--------|-----------|
| **HexStrike AI** | ⭐15.8k | MCP 工具伺服器 | 外部 MCP Agent（Claude、GPT…） | 無內建沙箱，靠使用者 VM |
| [[BaaRai-ARTEX\\|ARTEX]] | ⭐39k | 自架自主滲透平台 | 內建 Planner／Worker | 攔截閘門、預算、流量證據綁定 |
| [[vxcontrol-pentagi\\|PentAGI]] | ⭐19.4k | 全自主多 Agent 系統 | 內建多 Agent 委派 | Docker 沙箱＋知識圖譜 |
| [[usestrix-strix\\|Strix]] | ⭐26.7k | AI 駭客 Agent | 內建 Graph of Agents | 動態 PoC 驗證、CI/CD |
| [[KeygraphHQ-shannon\\|Shannon]] | ⭐42.7k | 白箱滲透 Agent | 內建 | 原始碼＋動態驗證 |
| [[aquasecurity-trivy\\|Trivy]] | ⭐40.5k | 確定性掃描器 | 無（被 HexStrike 呼叫的工具之一） | — |

簡單說：要「讓自己慣用的 Agent 直接拿到 Kali 工具箱」選 HexStrike；要「可治理、可稽核的自主滲透流程」則 ARTEX／PentAGI 這類平台更完整。

← [[MCP]] · [[pentesting]] · [[AI-Agent]] · [[sandbox]] · [[prompt-security]] · [[BaaRai-ARTEX]] · [[vxcontrol-pentagi]]

## 來源

- GitHub: <https://github.com/0x4m4/hexstrike-ai>
- 官網：<https://www.hexstrike.com/>
- 安裝示範影片：<https://www.youtube.com/watch?v=pSoftCagCm8>
- 原始 README: `raw/2026-12-20-0x4m4-hexstrike-ai.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) |
| Stars | ⭐15,753（2026-12-20 快照） |
| License | MIT |
| Language | Python |
| 版本 | v6.0（README；GitHub 無正式 release） |
| 收錄日期 | 2026-12-20 |
