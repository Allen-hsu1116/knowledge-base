---
title: MCP
slug: MCP
created: 2026-05-07
updated: 2026-11-17
language: zh-TW
---

# MCP

> MCP（Model Context Protocol）是 Anthropic 提出的開放協議，讓 LLM 能透過統一介面連接外部工具和資料來源。已成為 AI agent 生態系的標準化方向。

## 核心內容

MCP 是一個 JSON-RPC 協議，定義了 LLM 和外部工具/資料來源之間的通訊標準。就像 USB 之於硬體裝置——任何工具只要實作 MCP 介面，任何 LLM 都能使用它。在 MCP 出現之前，每個工具整合都需要客製化：ChatGPT 有 Plugins、Claude 有 Tools、Cursor 有 Extensions，每個 AI 工具都有自己的整合方式。MCP 統一了這些介面。

MCP 定義了三種能力模型：Tools（LLM 可呼叫的函數，如搜尋、執行程式碼、讀寫檔案）、Resources（LLM 可讀取的資料，如檔案內容、資料庫查詢結果）、Prompts（預定義的提示範本）。這三種能力涵蓋了 Agent 與外部世界互動的所有方式。

MCP 採用沙盒化安全設計——Server 端控制存取權限，Client 端控制工具呼叫，雙重驗證確保安全。Apache 2.0 開源授權，提供 TypeScript SDK 和 Python SDK 官方實作。Claude Code、Cursor、Gemini CLI、Codex CLI 等主流 Agent 工具都已原生支援 MCP，生態系正在快速成長。

## 關鍵要素

- **統一標準**：一個 JSON-RPC 協議連接所有工具和資料源，工具開發者只需實作一次即可被所有支援 MCP 的 LLM 使用
- **三種能力模型**：Tools（可呼叫的函數）、Resources（可讀取的資料）、Prompts（預定義的提示範本）
- **廣泛採用**：Claude Code、Cursor、Gemini CLI、Codex CLI 等主流工具已原生支援
- **安全性設計**：沙盒化設計，Server 端控制存取權限，Client 端控制工具呼叫
- **開源可擴展**：Apache 2.0 授權，TypeScript SDK 和 Python SDK 官方實作

## 各框架的做法

- **HexStrike AI** → 以 FastMCP 暴露 nmap／nuclei／sqlmap／ghidra 等 150+ 資安工具給 Claude、Cursor、Copilot
  👉 詳見 [[0x4m4-hexstrike-ai\|HexStrike AI]]
- **Knolo** → `@knolo/mcp` 唯讀 stdio 伺服器，掛載以 digest 釘選的 Knowledge Image，查詢附可驗證收據
  👉 詳見 [[HiveForensics-AI-knolo-core\|Knolo]]


- **anarlog** → `anarlog mcp` 以 stdio 提供本地會議資料庫，不開 port
  👉 詳見 [[fastrepl-anarlog]]
- **Unity Catalog** → Unity Ontology 內建 Streamable HTTP MCP 端點，依使用者表格權限過濾業務脈絡
  👉 詳見 [[unitycatalog-unitycatalog]]
- **Appwrite** → 整合認證、資料庫、儲存與 MCP 的應用後端平台。 詳見 [[appwrite-appwrite]]。

- **uv** → Rust 實作的 Python 套件、環境與專案管理工具。 詳見 [[astral-sh-uv]]。

- [[DeanChensj-jiangshan-map]] — 具時間軸、古地名查詢及 MCP／Agent 接口的互動歷史地圖。

- [[kajisho5-ffmpeg-skill]] — 為 Coding Agent 提供本地 FFmpeg 編輯、機器可讀契約與產物驗證。

- [[google-labs-code-stitch-skills]] — 把 Google Stitch 的設計、前端建置與設計系統操作封裝成 Agent Skills。

- [[ag-ui-protocol-ag-ui]] — 作為互補協議，連接 Agent 與使用者應用；MCP 著重工具連接，兩者不是替代關係。

- [[backnotprop-plannotator]] — 提供 `plannotator inbox mcp`，讓其他 Agent 接入本地待審閱工作台。

- **GBrain** → 以 MCP 提供共享記憶；遠端 source／operation grants 不等於本地檔案與資料庫的隔離。詳見 [[garrytan-gbrain]]。
- **HA-MCP** → 讓 AI 客戶端管理 Home Assistant；官方偏好 integration／HTTP，stdio 僅建議 demo 與測試。詳見 [[homeassistant-ai-ha-mcp]]。

- **agent-browser** → 透過 `agent-browser mcp` 提供 stdio MCP 瀏覽器工具入口。詳見 [[vercel-labs-agent-browser]]。
- **Auto Ontology** → MCP 以登入使用者權限提供唯讀術語查詢、readiness、answerability 與問答工具。詳見 [[NVIDIA-auto-ontology]]。

- **Horizon** → 用 profiles 驅動多來源篩選、去重與補充背景的中英文 AI 新聞簡報工具。 詳見 [[Thysrael-Horizon]]。

- Macro：透過託管 MCP 接口向外部 Agent 提供工作空間能力；仍需帳號授權。 詳見 [[macro-inc-macro]]。

- **ThinkRail** → JetBrains 孵化的 pi Agent IDE，以 Git worktree 與 living specs 組織開發工作。 詳見 [[JetBrains-thinkrail]]。

- **Coolify** → 以 SSH 管理自有伺服器的開源 PaaS，部署應用、資料庫及服務。 詳見 [[coollabsio-coolify]]。

- **Agent Toolkit for AWS** → AWS 官方提供的 MCP、Skills 與插件組合，讓既有 Coding Agent 操作 AWS。 詳見 [[aws-agent-toolkit-for-aws]]。

- **Cindy** → 整合 Claude Code／Codex、多模型與工具的桌面及行動 Agent 客戶端。 詳見 [[makecindy-cindy]]。

- **Gemini CLI** → Google 開源終端 Coding Agent；須注意官方已公告部分使用者轉向 Antigravity CLI。 詳見 [[google-gemini-gemini-cli]]。

- **REA** → 以本地 MCP 暴露逆向工程工具，保留 provider 能力邊界與 Evidence；外部模型仍有自己的資料政策。詳見 [[morluto-rea]]。

- **openGym** → 另附本地唯讀 MCP server 供助理查詢訓練紀錄；預設 Docker build 不包含它，本地工具不代表模型端不外傳。詳見 [[DuarteSantos8-openGym]]。

- **官方參考 Servers** → 展示 SDK、tools/resources/prompts 與各種工具服務；官方明確標示非 production-ready，需自行設計安全控制。見 [[modelcontextprotocol-servers]]。

- **DBX** → 獨立 MCP Server 沿用資料庫連線，提供 allowlist 與三種讀寫模式；見 [[t8y2-dbx]]。
- **Openship** → 僅將 opt-in routes 暴露為 MCP tools，每次重新檢查權限；部署操作仍具有主機風險，見 [[oblien-openship]]。

- **OpenRig** → 以 YAML 拓樸、穩定角色與 tmux 管理 Claude Code／Codex 團隊的多 Agent Harness。 詳見 [[mvschwarz-openrig]]。

- **StarNet** → 以太空站映射真實 runtime、能力邊界和多 Agent 交接的 local-first Harness。 詳見 [[androoAGI-starnet]]。

- **AX** → Workspace 可預接 MCP servers，Gateway 另管出口網路，MCP 本身不提供沙箱隔離。詳見 [[google-ax]]。
- **Treg** → 提供 curated MCP connector 及團隊工具介面；工具目錄、憑證與計費是平台層而非 MCP 標準。詳見 [[superdesigndev-treg]]。

- **Codex-X** → 集中管理 Codex 的 MCP 配置與啟停；設定管理介面不等於新的 MCP 協議實作。 詳見 [[yynxxxxx-Codex-X]]。

- **AutoClip** → 以 autoclip mcp 提供 stdio 入口，讓客戶端調用同一影片處理管線；雲端分析會送出字幕。 詳見 [[zhouxiaoka-autoclip]]。

- **TradingView MCP Bridge** → stdio MCP 經本機 CDP 操作圖表；不是官方 API、行情授權或安全沙箱，本機 bridge 也不保證模型端無外傳。詳見 [[tradesdontlie-tradingview-mcp]]。

- **LibreChat** → Agent 可連接 MCP servers 並搭配 Skills、子 Agent 與角色權限；實驗性的 Agent Plugins 可封裝 Skills 和 MCP 設定。詳見 [[danny-avila-LibreChat]]。

- **TeamAI CLI** → 向支援的 Agent 分發團隊 MCP 設定；不是所有適配器都有相同功能。
  👉 詳見 [[Tencent-teamai-cli]]
- **PI-Desktop** → 可連外部 MCP，也有預設關閉的 loopback 控制端點；啟用等於授予呼叫者相應桌面權限。
  👉 詳見 [[vastsa-PI-Desktop]]

- **Escrcpy** → 官方列出基於 MCP 的 Android Copilot；README 未列外部主機連接端點，不能直接推論通用相容性。
  👉 詳見 [[viarotel-org-escrcpy]]

- **Lightpanda** → 原生 stdio／HTTP MCP，透過工作階段 ID 隔離或共用瀏覽上下文
  👉 詳見 [[lightpanda-io-browser]]
- **Pascal Editor** → 本地 CLI 啟動具驗證機制的 MCP，提供建築場景工具、資源、提示與儲存
  👉 詳見 [[pascalorg-editor]]

- **awesome-agentic-ai-zh** → 繁中 Agentic AI 學習地圖、CLI Power User／Agent Builder 雙路線、練習與驗收
  👉 詳見 [[WenyuChiou-awesome-agentic-ai-zh]]

- **prompts.chat** → 以 MCP server 讓 Claude Code、Codex、Gemini CLI、OpenCode 等 Agent 搜尋並讀取社群 Prompt
  👉 詳見 [[f-prompts.chat\|prompts.chat]]
- **DeepSeek Harness** → 工具註冊表與 Capability Seam 可接入外部工具服務，並以 pre/execute/post 流水線治理每次呼叫
  👉 詳見 [[deepseek-ai-deepseek-harness\|DeepSeek Harness]]
- **OpenAI Codex CLI** → 內建 MCP client/server 相關模組，讓本機 Coding Agent 接入外部工具與資料
  👉 詳見 [[openai-codex]]
- **Claude Code** → Anthropic 官方 Coding Agent CLI，MCP 原生支援
  👉 詳見 [[anthropics-claude-code\|Claude Code]]
- **Goose** → 通用 AI Agent，MCP + ACP，Rust 實現
  👉 詳見 [[aaif-goose-goose\|Goose]]
- **OpenCode** → Coding Agent CLI，MCP + 子 Agent + 工作樹平行
  👉 詳見 [[anomalyco-opencode\|OpenCode]]
- **Browser Use** → 瀏覽器 Agent，Computer-Use + MCP
  👉 詳見 [[browser-use-browser-use\|Browser Use]]
- **n8n MCP** → 工作流自動化 + MCP 整合
  👉 詳見 [[czlonkowski-n8n-mcp\|n8n MCP]]
- **Awesome MCP Servers** → 30+ 分類的 MCP Server 策展列表
  👉 詳見 [[punkpeye-awesome-mcp-servers\|Awesome MCP Servers]]
- **Kimi CLI** → Moonshot AI 終端 Agent，`kimi mcp` 子命令管理 MCP Server
  👉 詳見 [[MoonshotAI-kimi-cli\|Kimi CLI]]
- **wigolo** → 本地優先 MCP 網頁情報層，10 工具免 API key
  👉 詳見 [[KnockOutEZ-wigolo\|wigolo]]
- **Hister** → 以 MCP server 把個人瀏覽網頁與本機檔案的全文索引提供給 AI 助理搜尋
  👉 詳見 [[asciimoo-hister]]

- **VoiceStudio** → 透過 MCP 將本地語音合成與轉錄能力提供給 Agent 客戶端
  👉 詳見 [[debpalash-VoiceStudio\|VoiceStudio]]
- **wacrm-mcp** → 業務系統型 MCP：包裝公開 REST API，預設唯讀，寫入與群發需分別 opt-in 並明確 confirm。
  👉 詳見 [[ArnasDon-wacrm]]
- **Figma MCP server** → 官方遠端 Streamable HTTP server，提供設計脈絡、變數、截圖工具，並可寫回 Figma 畫布。
  👉 詳見 [[figma-mcp-server-guide]]
- **Rusty Teams MCP** → 原生 Teams 客戶端內建的本地 MCP server（預設關閉），Agent 只讀授權聊天、只能提議回覆，送出由人執行。
  👉 詳見 [[danieldaeschle-rusty-teams]]
- **Passenger MCP** → .NET IDE 把 Roslyn 語意、除錯器、profiler 開放成 MCP 工具；`--mcp-attach` 逐次詢問改動類工具，`--mcp` 給 Agent 無視窗獨立工作。
  👉 詳見 [[Zaneris-passenger\|Passenger]]

## 相關概念

- [[public-apis-public-apis]] — 社群維護的公開 API 目錄，供應用與 Agent 工具整合時尋找資料來源。


- [[AI-Agent]] — Agent 透過 MCP 使用工具
- [[AI-Skills]] — Skills 定義「做什麼」，MCP 定義「怎麼連」
- [[Context-Database]] — Context DB 可透過 MCP 介面提供記憶服務
- [[Knowledge-Graph]] — 知識圖譜可透過 MCP 介面提供查詢服務
- [[sandbox]] — MCP 的沙盒化設計是安全邊界的一部分
- [[harness-engineering]] — MCP 是 Harness 的工具連接標準
- [[PrefectHQ-fastmcp]] — 最 Pythonic 的 MCP Server/Client 建構框架
- [[asciimoo-hister]] — 透過 MCP 暴露個人搜尋索引的本地優先服務
- [[f-prompts.chat\|prompts.chat]] — 以 MCP 暴露 Prompt 搜尋與讀取能力

- [[zed-industries-zed]] — 以 Rust 打造的多人協作編輯器，整合原生 Agent、ACP 外部 Agent 與終端工作流程。
- [[hindsightai-hindsight]] — 每個記憶庫內建 MCP 端點，把 retain／recall／reflect 暴露為工具。
- [[langbot-app-LangBot]] — IM 機器人平台，插件系統支援 MCP 工具。
- [[t8y2-motty]] — 原生 SSH 客戶端，內建 HTTP／stdio MCP 讓 Agent 操作已授權主機。
- [[DavidHDev-react-bits]] — React 動畫元件庫，透過 shadcn MCP 讓 Coding Agent 搜尋安裝元件。

## 來源
- MCP 官方規範與相關原始資料
- 知識庫內 MCP 相關專案頁面