---
title: "Decepticon"
slug: BitterSecurity-Decepticon
created: 2026-12-07
updated: 2026-12-07
stars: 7826
language: zh-TW
topics: ["pentesting", "AI-Agent", "sandbox", "MCP", "Knowledge-Graph"]
---

# Decepticon

> ⭐7.8k · 專業級自主紅隊 Agent：16 個依 Kill Chain 分工的專家 Agent，在隔離的 Kali 沙箱裡跑真實攻擊鏈（偵察、利用、提權、橫向移動、C2），XBOW 基準 102/104 通過。

## 快速導航

- 🛡 [[pentesting]] — 授權範圍內模擬攻擊者的自主紅隊演練
- 🤖 [[AI-Agent]] — 16 個專家 Agent、每個目標獨立 context window
- 📦 [[sandbox]] — 所有指令在獨立網路的 Kali Linux 沙箱執行
- 🔌 [[MCP]] — `decepticon mcp serve` 可掛進 Claude Code／Codex
- 🕸 [[Knowledge-Graph]] — Neo4j 保存攻擊鏈發現

## 是什麼

Decepticon 是 BitterSecurity 開源的**自主紅隊（Red Team）Agent**。它的自我定位很直白：「又一個 AI 駭客？讓我猜，跑個 nmap 然後寫報告」——Decepticon 想做的不是掃描器，而是像真實對手一樣走完整條攻擊鏈：偵察 → 利用 → 提權 → 橫向移動 → C2，依 OPPLAN 追目標、遇到新路徑就樞紐（pivot）與串接技巧。

每次 Red 演練都從**操作者核准的目標與交戰規則（RoE）**開始；可選的 Plan 模式會由 Soundwave Agent 討論並產出七份規劃文件，執行編排器擁有 OPPLAN。系統內有 16 個專家 Agent，按 Kill Chain 階段分組（編排、偵察、利用、後滲透、漏洞研究、AD／雲端／智慧合約／逆向／分析等領域專家），每個目標用新的 context window，避免雜訊累積。另有 Blue 模式做本地防禦監控，長期目標是「Offensive Vaccine」——把攻擊發現轉成防禦改進的 attack → defend → verify 迴圈。

技術上它建在 LangGraph 與 Deep Agents 之上，模型閘道用 [[litellm|LiteLLM]]，以 Docker Compose 在本機起一套服務。專案目前正**全面移植到 Rust**，並準備 Windows／Linux／macOS 桌面 App；現有 OSS CLI／TUI 仍可用。

## 核心特色

- **真實 Kill Chain**：不是 checklist 掃描，而是依 OPPLAN 自主選路、樞紐與串接技術，涵蓋 AD、雲端、智慧合約與逆向。
- **真正的互動式 Shell**：每個指令都在持久的 tmux session 執行並自動偵測提示字元，能操作 `msfconsole`、`sliver-client`、`evil-winrm` 等互動工具。
- **強化沙箱隔離**：雙網路設計——管理平面 `decepticon-net`（LiteLLM、PostgreSQL、Skillogy、LangGraph）與作業平面 `sandbox-net`（Kali 沙箱、C2、目標）分離；BloodHound CE、Sliver C2、REA／Ghidra 等專家工作負載按需啟動。
- **分層模型設定**：eco（預設，依 Agent 分 HIGH／MID／LOW）、max、test 三種 profile；支援 Anthropic、OpenAI、Gemini、DeepSeek、Ollama 等，也可用 Claude Max、ChatGPT Pro 等訂閱 OAuth，並有憑證感知的 fallback 鏈。
- **基準成績**：XBOW validation-benchmarks 共 102/104（98.08%），Easy 45/45、Medium 50/51、Hard 7/8，附 LangSmith traces 與跟 Strix、PentestGPT 等的比較。
- **多種接入方式**：互動 CLI（`/plan`、`/mode red|blue`、`/resume`）、MCP server 給 Coding Agent 使用、`pip install decepticon` 當 SDK 自建編排器。

## 怎麼用

前置條件：Docker 與 Docker Compose v2（macOS、Linux、Windows／WSL2 皆可）。

```bash
curl -fsSL https://decepticon.red/install | bash
decepticon onboard   # 互動式設定：provider、API key、model profile
decepticon           # 啟動核心服務並進入終端 CLI
```

接進 Claude Code 或 Codex：

```bash
claude mcp add --scope user decepticon -- decepticon mcp serve
codex mcp add decepticon -- decepticon mcp serve
decepticon skill install   # 安裝操作指南 Skill
```

當函式庫使用：

```bash
pip install decepticon            # 核心 SDK
pip install "decepticon[neo4j]"   # 加上知識圖譜攻擊鏈工具
```

⚠️ 只能在取得系統擁有者**明確書面授權**的目標上使用，未經授權存取電腦系統違法。本頁依 README 整理，未實際執行。

## 跟其他方案的關係

| 方案 | 定位 | 與 Decepticon 的差異 |
|---|---|---|
| Decepticon | 自主紅隊 Agent（全攻擊鏈 + C2） | 16 專家 Agent、tmux 互動 shell、雙網路沙箱、Blue 模式 |
| [[usestrix-strix\|Strix]] | AI 駭客 Agent，偏應用程式漏洞 | Strix 重動態 PoC 與 CI/CD；Decepticon 重紅隊演練與後滲透 |
| [[vxcontrol-pentagi\|PentAGI]] | 全自主滲透測試 Agent | 同為多 Agent + 沙箱 + 知識圖譜；Decepticon 加上 C2、AD 與 RoE／OPPLAN 流程 |
| [[BaaRai-ARTEX\|ARTEX]] | 自架多 Agent 滲透測試平台 | ARTEX 重資產覆蓋與流量證據綁定；Decepticon 重紅隊攻擊鏈與 C2 |
| [[KeygraphHQ-shannon\|Shannon]] | 白箱 AI 滲透測試 | Shannon 讀原始碼找洞；Decepticon 以黑箱攻擊鏈為主 |
| [[SnailSploit-Claude-Red\|Claude-Red]] | Claude 紅隊技能包 | Skill 形式掛在 Coding Agent；Decepticon 是完整服務棧，也能用 MCP 反向接入 |
| [[openai-codex-security\|Codex Security]] | 程式碼安全掃描與修補 | 防守端掃描修補；Decepticon 是攻擊端演練 |

← [[pentesting]] · [[AI-Agent]] · [[sandbox]] · [[MCP]] · [[Knowledge-Graph]] · [[prompt-security]] · [[BaaRai-ARTEX]]

## 來源

- GitHub：https://github.com/BitterSecurity/Decepticon
- 官網：https://decepticon.red ／ 文件：https://docs.decepticon.red
- Raw 檔案：`raw/2026-12-07-BitterSecurity-Decepticon.md`
- API metadata：`raw/2026-12-07-BitterSecurity-Decepticon.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/BitterSecurity/Decepticon |
| **Stars** | ⭐7,826 |
| **License** | Apache-2.0 |
| **Language** | Python（移植 Rust 中） |
| **收錄日期** | 2026-12-07 |
