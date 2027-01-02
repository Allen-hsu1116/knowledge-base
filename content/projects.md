---
title: 專案索引
slug: projects
language: zh-TW
stars: —
created: 2025-06-07
updated: 2027-01-02
---

# 專案索引

> 知識庫收錄的所有專案、工具和資源，按功能分類排列。

---

## 🤖 Agent 框架與工具

| 專案 | Stars | 概念 | 收錄日期 |
|------|-------|------|----------|
| [[t8y2-motty\|Motty]] | ⭐6,910 | Go 原生桌面 SSH 客戶端（無 webview）：終端、SFTP、端口轉發、VNC／RDP、資源監控＋AI 助理 Ask／Agent 模式（機密遮蔽、風險核准閘門）；可選 HTTP／stdio MCP 讓外部 Agent 操作已授權主機，Docker 瀏覽器版；Apache-2.0 | 2027-01-02 |
| [[lusor-ai-lusor\|Lusor]] | ⭐1,752 | 把 AI Agent 帶到真實 iPhone／Android：確定性 `phone.*` 腳本＋世代式 `{ ref, seq }` 快照（StaleRefError），畫面變了交給 Pi Agent 接手；`scrape`／`crawl` App 畫面成 Markdown、Kits＋App Skills、遠端 MCP；本地 CLI 免帳號，雲端手機／Vault／SIM 簡訊另付費，MIT 為主 | 2026-12-28 |
| [[anthropics-claude-code-action\|Claude Code Action]] | ⭐11,021 | Anthropic 官方 GitHub Action：PR／Issue 留言 @claude、指派或貼標籤即在自家 runner 跑 Claude Code，回答問題、Code Review、實作並開分支；`prompt` 跑排程自動化、結構化 JSON 輸出、plugins／MCP，支援 API／OAuth／OIDC、Bedrock、Vertex、Foundry，MIT | 2026-12-27 |
| [[agegr-pi-web\|Pi Web]] | ⭐9,304 | pi coding agent 的本地瀏覽器 UI：共用 `~/.pi/agent` session 與設定，專案分組續聊、兩種分支、`#` 跨對話引用、Git diff／worktree／多格式預覽、網頁管理模型與 skills；npm／Mac／Windows／Docker，繁中介面，MIT | 2026-12-27 |
| [[ccch1mneyyy-dsh-TUI\|dsh-TUI]] | ⭐9,667 | DeepSeek Harness 官方首推社群終端 UI：Ink＋React 分割工作區、串流思考、並排 diff、Agent Teams 側欄；`/kernel` 切換 DSH／Claude／Codex 與 ACP Agent，唯讀匯入各家歷史，MIT | 2026-12-26 |
| [[walidboulanouar-freefall\|Freefall]] | ⭐42,726 | 開源版 OpenAI Skydive：按住 ⌃Space 說話就幫你點，連續螢幕串流＋Planner 逐行指令＋Decision 小模型判斷，Dry-run／Background／Drive／Guide 四模式、送出付款前必問、Esc×2 全停；任意模型、可當 MCP Server，MIT | 2026-12-25 |
| [[NVIDIA-NOCA\|NOCA]] | ⭐8,782 | NVIDIA Labs 研究用 Computer-Use Agent 工具包：Go CLI 平行開多台隔離 VM＋OpenShell 沙箱，Planner／Executor／Assessor 操作桌面、瀏覽器、終端機，金鑰不進沙箱、工具核准與完整軌跡；OSWorld 1.0 88.1% | 2026-12-23 |
| [[openhackai-OpenHack\|OpenHack]] | ⭐4,093 | 本地 AI 資安掃描器／Pentest Harness：多 Agent 源碼審查＋對抗式驗證、Docker 沙箱外部滲透＋獨立重現 PoC、scope egress proxy、花費上限；可沿用 Codex／Claude Code 訂閱，AGPL-3.0 | 2026-12-22 |
| [[NVIDIA-garak\|garak]] | ⭐11,894 | NVIDIA LLM 弱點掃描器：190+ probe（越獄、Prompt Injection、資料外洩、幻覺、毒性、Agent）＋detector，OWASP LLM Top 10／AVID 標籤，支援本地與各家 API／REST 端點 | 2026-12-22 |
| [[0x4m4-hexstrike-ai\|HexStrike AI]] | ⭐15,753 | MCP 資安自動化伺服器：150+ Kali 工具（nmap、nuclei、sqlmap、ghidra、prowler）供任意 MCP Agent 呼叫，決策引擎選工具調參、12+ 工作流 Agent（Bug Bounty／CTF／CVE）；無內建沙箱，僅限授權目標 | 2026-12-20 |
| [[Zaneris-passenger\|Passenger]] | ⭐1,897 | MIT 開源 C#／.NET IDE：Step Back 除錯、Hot Reload、profiler、DB Deck，整個 IDE 以 MCP 開放給 Claude Code／Codex，改動類工具逐次授權。 | 2026-12-17 |
| [[BaaRai-ARTEX\|ARTEX]] | ⭐39,237 | 自架自主 AI 滲透測試平台：Planner／Worker 閉環、資產圖＋探索圖雙圖譜、MITM 流量證據綁定、攔截閘門與預算、多 LLM 輪替、MCP | 2026-12-13 |
| [[MervinPraison-PraisonAI\|PraisonAI]] | ⭐10,046 | 可完全離線／自架的 Python 多 Agent 框架：五層 Agent 堆疊、Bot／Code／MCP／Train 套件、遠端沙箱，主打受監管產業 Private AI。 | 2026-12-12 |
| [[MiniMax-AI-minimax-code\|MiniMax Code]] | ⭐2,992 | MiniMax 開源 Coding Agent harness＋runtime：PTC 批次工具呼叫、快取友善壓縮、TUI／CLI／SDK／ACP，官方稱比 Claude Code 少 57% token。 | 2026-12-11 |
| [[langbot-app-LangBot\|LangBot]] | ⭐20,622 | 生產級多平台 IM Agent 機器人：13+ 聊天平台、RAG、視覺化工作流、插件與 MCP，可外接 Dify／n8n。 | 2026-12-10 |
| [[ccch1mneyyy-dsh-Go\|DSH Go]] | ⭐39,616 | DeepSeek Harness 社群手機 App：Android 內建 Linux 本機跑 DSH、遙控電腦、手機操控與插件介面。 | 2026-12-07 |
| [[BitterSecurity-Decepticon\|Decepticon]] | ⭐7,826 | 自主紅隊 Agent：16 專家 Agent 在隔離 Kali 沙箱跑完整攻擊鏈，XBOW 98%，可經 MCP 接入。 | 2026-12-07 |
| [[andrewyng-openworker\|OpenWorker]] | ⭐20,416 | Andrew Ng 團隊本機優先 AI 同事桌面 App＋Harness SDK，核准階梯、稽核與 OpenShell 沙箱。 | 2026-12-05 |
| [[thesysdev-openui\|OpenUI]] | ⭐17,193 | Generative UI 開放標準：元件庫產生 prompt、串流 OpenUI Lang 漸進渲染，支援 AG-UI。 | 2026-12-05 |
| [[Tracer-Cloud-opensre\|OpenSRE]] | ⭐13,125 | 以工具呼叫調查 CI/CD 失敗原因並提出可審查修補的 Agent。 | 2026-11-20 |
| [[google-research-paper-orchestra\|PaperOrchestra]] | ⭐1,522 | 將研究想法與實驗紀錄轉成 LaTeX 論文稿的多 Agent 寫作流程。 | 2026-11-17 |
| [[ag-ui-protocol-ag-ui\|AG-UI]] | ⭐17,371 | Agent 與前端互動的事件協議、串流及共享狀態；與 MCP 互補。 | 2026-11-15 |
| [[backnotprop-plannotator\|Plannotator]] | ⭐10,460 | 本地計畫、產物與程式碼審閱，Inbox 回饋 Agent。 | 2026-11-14 |
| [[QwenLM-qwen-code\|qwen-code]] | ⭐29,813 | 多協議、多平台開源 Coding Agent，支援終端、SDK 與實驗性共享 daemon。 | 2026-11-13 |
| [[openai-codex-security\|Codex Security]] | ⭐11,735 | OpenAI 的安全掃描 CLI 與 TypeScript SDK，串接發現、驗證及修補流程。 | 2026-11-12 |
| [[zed-industries-zed\|Zed]] | ⭐93,629 | 以 Rust 打造的多人協作編輯器，整合原生 Agent、ACP 外部 Agent 與終端工作流程。 | 2026-11-07 |
| [[vercel-labs-agent-browser\|agent-browser]] | ⭐45,886 | Rust CLI、瀏覽器快照 refs、CDP、MCP 與逐步操作驗證 | 2026-11-06 |
| [[The-PR-Agent-pr-agent\|PR-Agent]] | ⭐14,759 | 社群維護的 AI PR 審查工具，以 CLI、Actions 或 webhook 整合開發流程。 | 2026-11-05 |
| [[vercel-labs-agent-desktop\|agent-desktop]] | ⭐9,702 | 以 OS accessibility tree 與 snapshot refs 操作桌面應用的跨平台 CLI／C library。 | 2026-11-03 |
| [[CopilotKit-OpenBot\|OpenBot（CopilotKit）]] | ⭐8,150 | AG-UI 企業 Agent 模板、政策閘道與稽核 | 2026-10-30 |
| [[milind-soni-OpenMausBot\|OpenMausBot]] | ⭐7,479 | Local-first 多 Agent 聊天桌面、電腦操作與核准 | 2026-10-30 |
| [[nightly-labs-openbot\|OpenBot]] | ⭐1,479 | 持久 AI 隊友、桌面工作台與佇列；預覽版全權限，非商用授權。 | 2026-10-27 |
| [[JetBrains-thinkrail\|ThinkRail]] | ⭐1,746 | JetBrains 孵化的 pi Agent IDE，以 Git worktree 與 living specs 組織開發工作。 | 2026-10-26 |
| [[makecindy-cindy\|Cindy]] | ⭐4,106 | 整合 Claude Code／Codex、多模型與工具的桌面及行動 Agent 客戶端。 | 2026-10-25 |
| [[google-gemini-gemini-cli\|Gemini CLI]] | ⭐108,057 | Google 開源終端 Coding Agent；須注意官方已公告部分使用者轉向 Antigravity CLI。 | 2026-10-25 |
| [[ifixai-ai-iFixAi\|iFixAi]] | ⭐27,420 | Agent 業務政策稽核、獨立 judge、fixture、證據不足標記 | 2026-10-15 |
| [[browser-use-browser-harness\|Browser Harness]] | ⭐18,393 | CDP 真實瀏覽器、可重用 helper、MCP、錄製同意 | 2026-10-12 |
| [[morluto-rea\|REA]] | ⭐9,458 | CLI／MCP 逆向工程工具、原生與 JavaScript 分析、可追溯 Evidence | 2026-10-07 |
| [[tester-army-e2e\|e2e（TesterArmy）]] | ⭐3,118 | 結合自然語言 Agent 操作、明確斷言與動作重播的 Web／行動端測試框架。 | 2026-10-05 |
| [[cloudflare-cloudflare-os\|Cloudflare OS]] | ⭐10,570 | Workers、Gadgets、Code Mode、Gatekeepers 與延後核准 | 2026-10-04 |
| [[modelcontextprotocol-servers\|MCP Servers]] | ⭐90,816 | MCP 參考實作、SDK 示範；非 production-ready | 2026-10-01 |
| [[stanfordnlp-dspy\|DSPy]] | ⭐38,435 | 宣告式 LLM 程式、Signature／Module、GEPA 最佳化、RAG／Agent | 2026-09-30 |
| [[mvschwarz-openrig\|OpenRig]] | ⭐976 | 以 YAML 拓樸、穩定角色與 tmux 管理 Claude Code／Codex 團隊的多 Agent Harness。 | 2026-09-28 |
| [[androoAGI-starnet\|StarNet]] | ⭐478 | 將真實 Agent 工作、權限與交接映射為像素太空站的本地優先 Harness。 | 2026-09-26 |
| [[strands-agents-harness-sdk\|Strands Harness SDK]] | ⭐7,843 | 程序內 Agent loop、預組裝 Harness、Python／TypeScript、hooks 與觀測 | 2026-09-24 |
| [[yynxxxxx-Codex-X\|Codex-X]] | ⭐3,685 | 集中管理 Codex 的 Provider、提示詞、會話、Skills、MCP 與 TOML 設定。 | 2026-09-22 |
| [[BuilderIO-agent-native\|Agent-Native]] | ⭐5,215 | 讓 Agent 與 UI 共用 actions、資料及應用狀態的 TypeScript 框架。 | 2026-09-21 |
| [[TencentCloud-Octop\|Octop]] | ⭐3,441 | 自架、多使用者、多 Agent、IM、RAG、ACP | 2026-09-18 |
| [[cline-cline\|Cline]] | ⭐68,375 | IDE／CLI／SDK 開發 Agent、Plan/Act、MCP、人工核准 | 2026-09-17 |
| [[danny-avila-LibreChat\|LibreChat]] | ⭐43,838 | 自架多模型聊天、Agent、MCP、Skills、子 Agent、權限與觀測 | 2026-09-16 |
| [[pacifio-atlas\|Atlas（pacifio）]] | ⭐4,626 | Coding Agent 工作台、Git checkpoint、session 溯源、本地共享記憶、ACP | 2026-09-16 |
| [[alphaXiv-OpenResearch\|OpenResearch]] | ⭐3,363 | 研究 Agent、Git 實驗樹、不可變來源快照、多運算後端、autoresearch | 2026-09-16 |
| [[max-sixty-worktrunk\|Worktrunk]] | ⭐7,236 | Git worktree CLI、平行 Coding Agent、Hooks、合併與清理；非安全沙箱 | 2026-09-13 |
| [[vastsa-PI-Desktop\|PI-Desktop]] | ⭐1,666 | Local-first 桌面 Coding Agent、Electron＋Rust＋pi、Plan/Goal、MCP、插件；Early Preview | 2026-09-10 |
| [[henryqin1997-statem\|StateM]] | ⭐984 | Agent 長任務 CLI 狀態機, YAML runbook, checked transitions, dynamic checks, durable runtime history, context recovery, Terminal-Bench 2.1 harness scaling, Python | 2026-09-02 |
| [[unclebob-swarm-forge\|SwarmForge]] | ⭐3,756 | tmux／worktree 多 Agent 工程編排、品質工具、handoff、Uncle Bob 訪談理念與官方實作對照 | 2026-09-02 |
| [[deepseek-ai-deepseek-harness\|DeepSeek Harness]] | ⭐190.8k | DeepSeek AI 開源 Agent Harness, Everything is a Plugin, Cordis 插件樹, Profile+Bundle+Patch, 事件溯源 Session, Web+Headless, 工具審批與沙箱, Typert API Gateway, TypeScript | 2026-08-24 |
| [[apache-maka\|Apache Maka]] | ⭐2.0k | Local-first Agent workspace, Runtime Event Log, Runtime Host, context projection, recovery, Desktop+TUI+CLI+Eval, 權限工具, SQLite | 2026-08-22 |
| [[openai-codex\|OpenAI Codex CLI]] | ⭐111.0k | OpenAI 官方 Coding Agent, Rust 核心, 終端機+IDE+桌面+Web, AGENTS.md, Skills, MCP, 沙箱與審批, 非互動自動化, ChatGPT 登入 | 2026-08-22 |
| [[agent-substrate-substrate\|Agent Substrate]] | ⭐1.4k | 高密度 Agent 執行基礎設施, Actor/Worker multiplexing, 亞秒級 suspend/resume, RAM+FS 快照, Kubernetes, gVisor+microVM, request parking, 30x+ oversubscription | 2026-08-21 |
| [[Tencent-AI-Infra-Guard\|AI-Infra-Guard]] | ⭐5.0k | 全棧 AI 紅隊平台, Agent/Skill/MCP 掃描, 2000+ CVE 規則, 越獄評估, SkillTrustBench, Docker+API+CLI, 騰訊朱雀實驗室 | 2026-08-21 |
| [[chaitanyagiri-munder-difflin\|Munder Difflin]] | ⭐2.7k | 本地多 Agent harness, 10 種終端 Coding Agent, GOD supervisor, Hive mailbox+blackboard, Markdown 語意記憶, human gates, circuit breaker, per-agent worktree, OTel 成本觀測, Electron 2D 辦公室 | 2026-08-20 |
| [[genlayerlabs-genlayer-project-boilerplate\|GenLayer Project Boilerplate]] | ⭐15.9k | Intelligent Contract 起始專案, LLM 網頁判讀, equivalence principle 共識驗證, Direct Mode Web/LLM mocks, genvm-lint, GenLayer Studio 整合測試, Next.js 15 前端, Coding Agent 快速回饋迴圈 | 2026-08-19 |
| [[langroid-langroid\|Langroid]] | ⭐4.1k | 多 Agent Python 框架, Actor 模型啟發, CMU+UW-Madison, 不依賴 Langchain, MCP 工具轉接器, 本地 LLM, DocChatAgent (RAG), Task 子任務委派, Claude Code 插件 | 2026-08-16 |
| [[citrolabs-ego-lite\|ego lite]] | ⭐10.4k | AI Agent 瀏覽器, 平行 Space, code-base 驅動, ego-browser Skill, Chrome 資料繼承, kernel 級快照, 2.5x 更快, Claude Code/Codex/Cursor, 經驗積累 | 2026-08-15 |
| [[semantica-agi-semantica\|Semantica]] | ⭐4.9k | Graph-Native AI 基礎設施, Context Graph, Decision Intelligence, W3C PROV-O 溯源, 確定性推理 (Rete/Datalog/SPARQL), SHACL 治理, OWL/SKOS 本體, Polyglot 圖儲存 (RDF+LPG), Databricks/Snowflake 連接器, MCP | 2026-08-12 |
| [[paperclipai-paperclip\|Paperclip]] | ⭐76.5k | AI Agent 編排平台, 多 Agent 公司管理, 組織架構, 預算控制, 治理審批, Heartbeat 排程, BYO Agent, 多公司隔離, 持久狀態 | 2026-08-11 |
| [[danielmiessler-LifeOS\|LifeOS]] | ⭐17.9k | General AI Harness, Current→Ideal State, Hill-Climbing, Intent Engineering, Euphoric Surprise, TELOS, Harness-Agnostic, 持久記憶, 自改進 | 2026-08-11 |
| [[langchain-ai-openwiki\|OpenWiki]] | ⭐14.8k | 自我維護 wiki CLI, Deep Agents, Code+Personal 模式, 12 模型供應商, OKF v0.1, Mermaid 圖表, 互動式節點圖, LangSmith 整合 | 2026-08-09 |
| [[Graphify-Labs-graphify\|Graphify (Graphify-Labs)]] | ⭐147623 | 本地 AST 知識圖譜、CLI/Skill/MCP、增量查詢、來源追蹤 | 2026-08-09 |
| [[headroomlabs-ai-headroom\|Headroom (headroomlabs-ai)]] | ⭐65.5k | Token Optimization, Context 壓縮層, 60-95% JSON 壓縮, 可逆 CCR, 輸出 token 削減, 跨 Agent 記憶, headroom learn, 18+ Agent 相容, MCP, Proxy | 2026-08-09 |
| [[bojieli-ai-agent-book\|深入理解 AI Agent]] | ⭐34.8k | 開源 AI Agent 教科書, 10 章 95 實驗, Agent=LLM+上下文+工具, MCP 專章, 評估方法論, SFT/RL 決策框架, 13 語言翻譯 | 2026-08-09 |
| [[DeusData-codebase-memory-mcp\|Codebase Memory MCP]] | ⭐38.3k | 程式碼智慧, Knowledge Graph, MCP, 158 語言, tree-sitter, Hybrid LSP, 43 Agent 支援面, 語義搜尋, Cypher, 跨 repo, 死碼偵測, ADR | 2026-08-09 |
| [[Shubhamsaboo-awesome-llm-apps\|Awesome LLM Apps]] | ⭐131.7k | LLM, RAG, AI-Agent, Awesome-List, Agent Skills, Voice AI, MCP, Generative UI, 多 Agent 團隊 | 2026-08-09 |
| [[PrimeIntellect-ai-prime-agent\|Prime Agent]] | ⭐6.5k | 自我進化 RLM Agent, 持久 IPython REPL, Continual Harness (/refine), 內建子 Agent (rlm()), 背景守護行程, Agent 間直接通訊, Skills 可執行, 長任務心跳+排程+自主模式 | 2026-08-08 |
| [[cloudflare-computer\|Cloudflare Computer]] | ⭐4.8k | Agent 虛擬電腦, Durable Object + SQLite 虛擬 FS, 可插拔後端 (Container/Isolate Shell/Isolate JS), FUSE 掛載, capnweb RPC, @cloudflare/think 整合 | 2026-08-07 |
| [[agentscope-ai-QwenPaw\|QwenPaw]] | ⭐33.6k | 個人 AI 助理, Agent OS, 三層記憶+ReMe, 7+ 通道, Loop Engineering, Scroll Context, Skills+Plugins, MCP, 自架 QwenPaw-Flash 模型, Kernel 級沙箱, Coding Mode | 2026-08-06 |
| [[esengine-DeepSeek-Reasonix\|DeepSeek-Reasonix]] | ⭐31.6k | DeepSeek 原生 Coding Agent, prefix-cache 穩定性, 99.82% cache hit, 三支柱架構, SEARCH/REPLACE diff, MCP, Skills, Memory, Hooks, Claude 格式相容, TUI+桌面 | 2026-08-06 |
| [[1jehuang-jcode\|jcode]] | ⭐13.5k | Coding Agent Harness, Rust, 27.8MB RAM, 14ms 首帧, 語意向量記憶, Swarm 多 Agent, Self-Dev 模式, 25+ Provider, MCP, 跨 Harness Session 恢復 | 2026-07-30 |
| [[different-ai-openwork\|OpenWork]] | ⭐17.9k | 開源 Claude Cowork, 一個 MCP 跨 Agent 共享 Skills/Plugins/服務, 桌面 App, Den 組織管理, Marketplace, Anthropic 插件匯入 | 2026-07-30 |
| [[pingdotgg-t3code\|T3 Code]] | ⭐15k | Coding Agent Web GUI, 多 Agent 統一介面, Codex+Claude+Cursor+OpenCode, BYO Agent, 桌面+CLI, TypeScript, Vite+ | 2026-07-27 |
| [[CoreBunch-Instatic\|Instatic]] | ⭐5k | 自架視覺化 CMS, Bun 伺服器, AI Agent 直接編輯畫布, BYO 模型, 純靜態 HTML/CSS 輸出, QuickJS-WASM 插件沙箱, Core Framework 設計系統 | 2026-07-26 |
| [[OtterMind-Chat2DB\|Chat2DB]] | ⭐26.3k | AI 資料庫工具, 30+ DB, BYO AI 模型, SQL 生成/解釋/優化, MCP, AES-256-GCM 加密, 儀表板, ER 圖, Docker | 2026-07-25 |
| [[alibaba-open-code-review\|Open Code Review]] | ⭐11.5k | AI 程式碼審查, 確定性工程+LLM Agent 混合架構, 行級精度, 內建規則集, CI/CD, Claude Code/Codex/Cursor | 2026-07-24 |
| [[AstrBotDevs-AstrBot\|AstrBot]] | ⭐36.7k | IM 優先 Agent 平台, 15+ 平台整合, MCP, Agent Sandbox, 1000+ 插件, 多模型, WebUI, 語音 | 2026-07-20 |
| [[MoonshotAI-kimi-cli\|Kimi CLI]] | ⭐9.5k | Coding Agent CLI, Moonshot AI, Shell 模式, ACP, MCP, VS Code, Zsh 整合 | 2026-07-19 |
| [[openinterpreter-openinterpreter\|Open Interpreter]] | ⭐65.5k | Coding Agent CLI, 低成本模型, 多 Harness 模擬, 原生沙箱, QA Skill, ACP, Rust | 2026-07-16 |
| [[Dicklesworthstone-destructive_command_guard\|dcg (Destructive Command Guard)]] | ⭐4.8k | Agent 安全, 命令攔截 Hook, 50+ Pack, 10+ Agent 平台, SIMD 加速, Rust | 2026-07-16 |
| [[davila7-claude-code-templates\|Claude Code Templates]] | ⭐29.2k | Claude Code 模板庫, 100+ Agent/Command/MCP/Hook/Skill, npx 一鍵安裝, Analytics, Health Check | 2026-07-13 |
| [[vxcontrol-pentagi\|PentAGI]] | ⭐19.4k | 全自主 AI Agent 滲透測試, 多 Agent 委派, 沙箱隔離, 20+ 安全工具, Graphiti 知識圖譜, 10+ LLM 提供者, 自架 | 2026-07-10 |
| [[wonderwhy-er-DesktopCommanderMCP\|Desktop Commander MCP]] | ⭐6375 | MCP Server, 終端控制, 檔案系統, Excel/PDF/DOCX, 遠端 MCP, Docker 沙箱 | 2026-07-09 |
| [[OthmanAdi-planning-with-files\|Planning with Files]] | ⭐24.7k | 檔案規劃, Crash-proof, Session 恢復, 18+ 平台, Agent Skills, 多 Agent 共享, 完成驗證門 | 2026-07-06 |
| [[alirezarezvani-claude-skills\|Claude Code Skills & Plugins]] | ⭐20.2k | AI Skills, 354 Skills, 13 工具, Claude Code/Codex/Gemini, C-Level, 研究, 合規 | 2026-07-05 |
| [[langflow-ai-langflow\|Langflow]] | ⭐150735 | 視覺化 AI Agent 工作流, 拖拽設計, API/MCP 部署, 多 Agent 編排, Playground, LangSmith/LangFuse 整合 | 2026-07-03 |
| [[diegosouzapw-OmniRoute\|OmniRoute]] | ⭐9.5k | AI Gateway, 236 提供者, RTK+Caveman 壓縮, 16+ 編碼代理, MCP, A2A, 免費 1.6B tokens/月 | 2026-07-02 |
| [[ogulcancelik-herdr\|herdr]] | ⭐9013 | Agent 多工器, 終端機, tmux-for-agents, 狀態感知, SSH 遠端, Socket API, 15+ Agent 支援, Rust | 2026-07-01 |
| [[usestrix-strix\|Strix]] | ⭐26735 | AI 駭客 Agent, 滲透測試, 動態 PoC 驗證, Graph of Agents, CI/CD 整合, LLM-Security | 2026-06-29 |
| [[zhayujie-CowAgent\|CowAgent]] | ⭐45643 | Agent Harness, 三層記憶, 自演化, 9+ 通道, Skill Hub, MCP | 2026-06-28 |
| [[The-Pocket-PocketFlow\|Pocket Flow]] | ⭐10882 | 100 行 LLM 框架, Graph 抽象, Agentic Coding, 零依賴, 6 語言版本 | 2026-06-28 |
| [[FoundationAgents-MetaGPT\|MetaGPT]] | ⭐69060 | 多 Agent 框架, 軟體公司模擬, SOP 驅動, 產品經理/架構師/工程師角色, MGX | 2026-06-27 |
| [[alibaba-page-agent\|Page Agent]] | ⭐19.8k | In-page GUI Agent, 自然語言控制網頁, 純文字 DOM, BYO LLM, MCP Server, Chrome 擴充 | 2026-06-26 |
| [[stablyai-orca\|Orca]] | ⭐6.8k | ADE, 平行 worktree, 25+ Agent 支援, 手機 Companion, SSH Worktree, Design Mode | 2026-06-25 |
| [[JCodesMore-ai-website-cloner-template\|AI Website Cloner Template]] | ⭐17.7k | AI Coding Agent, 網站克隆, Next.js, 平行 builder, 12+ Agent 平台 | 2026-06-23 |
| [[Kilo-Org-kilocode\|Kilo Code]] | ⭐23359 | AI 編碼 Agent, VS Code+JetBrains+CLI, 500+ 模型, MCP Marketplace, 自主模式 | 2026-06-21 |
| [[HarnessX]] | ⭐442 | Agent Harness, Harness Evolution, Substitution Algebra, AEGIS, RL | 2026-06-20 |
| [[OpenHands-OpenHands\|OpenHands]] | ⭐77391 | Coding Agent 控制中心, ACP 協議, 多後端, 自動化工作流 | 2026-06-17 |
| [[microsoft-autogen\|AutoGen]] | ⭐59010 | 多 Agent 框架, AgentChat, MCP 整合, 維護模式 | 2026-06-17 |
| [[farion1231-cc-switch\|CC Switch]] | ⭐101664 | AI Agent 管理器, 跨平台桌面, Claude Code/Codex/OpenCode | 2026-06-16 |
| [[lobehub-lobehub\|LobeHub]] | ⭐78706 | Agent 營運平台, CAO, 7×24 Agent 排班, 10k+ Skills | 2026-06-16 |
| [[CherryHQ-cherry-studio\|Cherry Studio]] | ⭐47327 | AI 生產力工作室, 多模型客戶端, Agent Skills, 300+ 助手 | 2026-06-15 |
| [[punkpeye-awesome-mcp-servers\|Awesome MCP Servers]] | ⭐89151 | MCP, 策展列表, 工具目錄, 30+ 分類 | 2026-06-15 |
| [[anomalyco-opencode\|OpenCode]] | ⭐174051 | Coding Agent CLI, AI Agent, MCP, 子Agent, 工作樹平行 | 2026-06-14 |
| [[andrewyng-aisuite\|aisuite + OpenCoworker]] | ⭐14114 | LLM, Multi-Provider, Agent Harness, 桌面代理, BYOK | 2026-06-14 |
| [[langgenius-dify\|Dify]] | ⭐144883 | LLM 應用平台, AI Agent, RAG, Workflow, 自架 | 2026-06-12 |
| [[browser-use-browser-use\|Browser Use]] | ⭐98341 | 瀏覽器 Agent, Computer-Use, Rust 核心, MCP | 2026-06-12 |
| [[aaif-goose-goose\|Goose]] | ⭐48112 | AI Agent, MCP, ACP, 通用 Agent, Rust | 2026-06-09 |
| [[danielmiessler-Personal_AI_Infrastructure\|Personal AI Infrastructure]] | ⭐15425 | Life OS, Ideal State, Context Scaffolding, 記憶 | 2026-06-09 |
| [[CopilotKit-CopilotKit\|CopilotKit]] | ⭐32684 | AI Agent, Generative UI, AG-UI Protocol, React | 2026-06-06 |
| [[github-copilot-sdk\|GitHub Copilot SDK]] | ⭐9244 | AI Agent, Agent SDK, MCP, BYOK | 2026-06-06 |
| [[1weiho-open-slide\|open-slide]] | ⭐4744 | AI Agent, Presentation, Agent-Native, React | 2026-06-05 |
| [[chopratejas-headroom\|Headroom]] | ⭐6416 | Token Optimization, Context 壓縮, MCP, AI Agent | 2026-06-03 |
| [[dmtrKovalenko-fff\|FFF]] | ⭐7176 | MCP, 檔案搜尋, AI Agent 工具, Neovim | 2026-06-02 |
| [[nesquena-hermes-webui\|Hermes WebUI]] | ⭐9980 | Coding Agent CLI, AI Agent, Web UI | 2026-06-01 |
| [[anthropics-claude-code\|Claude Code]] | ⭐127875 | Coding Agent CLI, AI Agent, Git 工作流 | 2026-05-30 |
| [[EveryInc-compound-engineering-plugin\|Compound Engineering Plugin]] | ⭐17771 | AI Skills, 複利工程, Coding Agent CLI | 2026-05-29 |
| [[revfactory-harness\|Harness 團隊架構工廠]] | ⭐3887 | AI Agent, Agent 團隊, Harness Engineering | 2026-05-29 |
| [[microsoft-SkillOpt\|SkillOpt]] | ⭐1415 | AI Skills, Prompt Engineering, Agent Optimization | 2026-05-28 |
| [[earendil-works-pi\|Pi Agent Harness]] | ⭐53931 | Coding Agent CLI, Agent Skills, Agent Runtime | 2026-05-26 |
| [[manaflow-ai-cmux\|cmux]] | ⭐19020 | Coding Agent CLI, 終端機, AI Agent 通知 | 2026-05-26 |
| [[Donchitos-Claude-Code-Game-Studios\|Claude Code Game Studios]] | ⭐45,283 | Coding Agent, AI Skills, Game Dev, Multi-Agent | 2026-05-26 |
| [[moeru-ai-airi\|AIRI]] | ⭐39726 | AI Agent, 自架平台, Computer-Use | 2026-05-26 |
| [[multica-ai-multica\|Multica]] | ⭐31926 | AI Agent, Managed Agents, 多Agent協作 | 2026-05-24 |
| [[mukul975-Anthropic-Cybersecurity-Skills\|Anthropic Cybersecurity Skills]] | ⭐7418 | AI Skills, 網安, Cybersecurity | 2026-05-24 |
| [[open-webui-open-webui\|Open WebUI]] | ⭐100k+ | LLM, AI Agent, RAG, 向量資料庫, 自架平台 | 2026-05-24 |
| [[ChromeDevTools-chrome-devtools-mcp\|Chrome DevTools MCP]] | ⭐46697 | MCP, Browser, AI Agent | 2026-05-22 |
| [[rohitg00-agentmemory\|agentmemory]] | ⭐15140 | AI Agent, MCP, 記憶, RAG | 2026-05-22 |
| [[Alishahryar1-free-claude-code\|Free Claude Code]] | ⭐26376 | Coding Agent CLI, LLM, AI Agent | 2026-05-20 |
| [[affaan-m-ECC\|ECC]] | ⭐187193 | AI Agent, Harness, Token Optimization | 2026-05-20 |
| [[msitarzewski-agency-agents\|The Agency]] | ⭐101621 | Agent Persona, AI Skills, 人格庫 | 2026-05-20 |
| [[multica-ai-andrej-karpathy-skills\|Karpathy CLAUDE.md 規則]] | ⭐141652 | AI Skills, Prompt Engineering, CLAUDE.md, Coding Agent CLI | 2026-05-20 |
| [[trycua-cua\|CUA]] | ⭐16887 | AI Agent, 沙箱, Computer-Use, 桌面操控 | 2026-05-18 |
| [[czlonkowski-n8n-mcp\|n8n MCP]] | ⭐'21031' | MCP, AI Agent, 工作流自動化 | 2026-05-16 |
| [[tinyhumansai-openhuman\|OpenHuman]] | ⭐'9.1k' | AI Agent, MCP, 記憶 | 2026-05-16 |
| [[garrytan-gstack\|gstack]] | ⭐'96762' | Coding Agent CLI, AI Skills, Agent 工作流程 | 2026-05-15 |
| [[llama-index\|LlamaIndex]] | ⭐49,422 | RAG, 資料框架, 文件解析 | 2026-05-15 |
| [[AutoGPT]] | ⭐184,119 | AI Agent, 自主規劃 | 2026-05-10 |
| [[LangChain]] | ⭐136,755 | AI Agent, LLM, RAG | 2026-05-10 |
| [[CrewAI]] | ⭐51,031 | AI Agent, 多 Agent 協作 | 2026-05-10 |
| [[RightNow-AI-openfang]] | ⭐17,551 | AI Agent, MCP, Knowledge Graph | 2026-05-07 |
| [[cft0808-edict]] | ⭐15,781 | AI Agent, AI Skills, MCP | 2026-05-07 |
| [[lsdefine-GenericAgent]] | ⭐'9199' | AI Agent, 自演化, Token Optimization | 2026-05-06 |
| [[holaboss-ai-holaOS]] | ⭐'4757' | AI Agent, 環境工程, 記憶連續性 | 2026-05-06 |
| [[Panniantong-Agent-Reach\|Agent Reach]]（[[agent-reach\|別名]]） | ⭐54949 | AI Agent, MCP, AI Skills | 2026-05-05 |
| [[jackwener-OpenCLI\|OpenCLI]]（[[opencli\|別名]]） | ⭐18,700 | AI Agent, MCP, AI Skills | 2026-05-05 |
| [[openai-codex-plugin-cc]] | ⭐17,527 | AI Agent, AI Skills, Coding Agent CLI | 2026-05-05 |
| [[Gitlawb-openclaude]] | ⭐25,668 | Coding Agent CLI, AI Agent, MCP | 2026-05-04 |
| [[affaan-m-everything-claude-code]] | ⭐172,098 | AI Agent, AI Skills, Prompt Security, Token Optimization | 2026-05-03 |
| [[HKUDS-nanobot]] | ⭐41,527 | AI Agent, MCP | 2026-05-03 |
| [[googleworkspace-cli]] | ⭐25,672 | AI Agent, MCP, AI Skills | 2026-05-03 |
| [[addyosmani-agent-skills\|addyosmani/agent-skills]] | ⭐'37.9k' | Agent Skills, 開源 Skill 庫 | 2026-04-28 |
| [[google-skills\|google/skills]] | ⭐'9.6k' | Agent Skills, GCP, 雲端 | 2026-04-28 |
| [[agency-agents-144-personas\|Agency Agents 144 人格]] | ⭐84k+ | Agent Persona, 開源人格庫 | 2026-04-28 |
| [[Mininglamp-AI-Mano-P\|Mano-P]] | ⭐2288 | VLA, GUI-Agent, Computer-Use, Edge-AI | 2025-06-07 |
| [[HKUDS-CLI-Anything\|CLI-Anything]] | ⭐42231 | CLI, Agent-Native, MCP, Software-Automation | 2025-06-07 |

## 🔄 Agent 編排與記憶

| 專案 | Stars | 概念 | 收錄日期 |
|------|-------|------|----------|
| [[hatchet-dev-hatchet\|Hatchet]] | ⭐8,765 | Go 寫、以 Postgres 為持久層的背景任務／AI Agent／durable workflow 編排引擎：佇列、重試、cron、DAG、durable tasks、動態限流與公平排程、OTel 監控；Python／TS／Go／Ruby SDK，可替代 Temporal、Celery；MIT | 2027-01-01 |
| [[Tencent-LoopForge\|LoopForge]] | ⭐914 | 自架 Coding Agent 交付工作台、SOP、腳本與人工核准；限可信團隊。 | 2026-11-15 |
| [[ranxianglei-billion-context\|billion-context]] | ⭐4,615 | 增量上下文壓縮、還原、代理與宿主整合；授權含產品署名附加條款 | 2026-11-08 |
| [[Orkas-AI-Orkas\|Orkas]] | ⭐6,217 | 桌面 Commander、多 Agent、CLI 協作、專案與排程 | 2026-11-01 |
| [[google-ax\|AX（Google）]] | ⭐7,605 | 宣告式任務編排、Agent Substrate、工作區、網路政策、suspend/resume | 2026-09-23 |
| [[huangruiteng-loopx\|LoopX]] | ⭐2.9k | Agent 迴圈工程控制平面, 本地狀態核心, 目標+關卡+待辦+證據+配額, Agent 無關 (Codex/Claude Code/Cursor), Peer Agent 交接, Quota 感知排程, 200+ 小時案例 | 2026-08-07 |
| [[block-buzz\|Buzz]] | ⭐11.9k | 人類+AI Agent 共建工作空間, Nostr relay, ACP harness (Goose/Codex/Claude Code), buzz-cli, YAML 工作流, NIP-34 Git 整合, Rust | 2026-07-26 |
| [[gastownhall-gastown\|Gas Town]] | ⭐16.4k | 多 Agent 工作空間, The Mayor 協調, Git-backed hooks, Beads tracking, 20-30 agents, Refinery 合併佇列 | 2026-07-06 |
| [[humanlayer-12-factor-agents\|12-Factor Agents]] | ⭐24159 | Agent 設計原則, 工程實踐 | 2026-05-18 |
| [[ruvnet-ruflo\|Ruflo]] | ⭐'47k' | 多Agent編排, Swarm, 聯邦通訊 | 2026-05-09 |
| [[upstash-context7\|Context7]] | ⭐'54.8k' | LLM 文件查詢, MCP | 2026-05-09 |
| [[bytedance-deer-flow\|DeerFlow 2.0]] | ⭐'68098' | Agent 編排, 子Agent, 沙箱 | 2026-05-09 |

## 🧠 記憶與知識管理

| 專案 | Stars | 概念 | 收錄日期 |
|------|-------|------|----------|
| [[HiveForensics-AI-knolo-core\|Knolo]] | ⭐463 | Agent 間分享知識的開源框架：可攜可驗證 Knowledge Image、digest 釘選、MCP 掛載、確定性收據、KAR 最小證據檢索；本地優先、免向量 DB | 2026-12-20 |
| [[hindsightai-hindsight\|Hindsight]] | ⭐68,360 | 會學習的 Agent 記憶：事實／經驗／觀察／心智模型，retain／recall／reflect，LongMemEval SOTA，內建 MCP。 | 2026-12-10 |
| [[toeverything-AFFiNE\|AFFiNE]] | ⭐75,172 | 整合文件、無邊畫布與 AI 的 local-first 知識工作空間。 | 2026-11-20 |
| [[garrytan-gbrain\|GBrain]] | ⭐32,152 | 可溯源、可修正的跨 Agent 記憶，keyless 檢索、合成與 MCP。 | 2026-11-10 |
| [[NVIDIA-auto-ontology\|Auto Ontology]] | ⭐7,338 | 企業語義本體、人工認證、SQL 溯源、MCP 可回答性檢查 | 2026-11-06 |
| [[FengZhenfei-carrel\|Carrel]] | ⭐643 | 文件解析、混合檢索與選配知識圖譜；Agent Loop 尚未實作。 | 2026-10-27 |
| [[xerj-org-xerj\|XERJ]] | ⭐5,662 | 自動索引、混合檢索、reference coding、MCP | 2026-10-16 |
| [[VectifyAI-PageIndex\|PageIndex]] | ⭐37,384 | 文件樹索引、推理式 RAG、Local／Cloud 功能邊界 | 2026-09-30 |
| [[vectorize-io-hindsight\|Hindsight]] | ⭐27,784 | Agent 記憶、混合召回、證據整合、knowledge pages | 2026-09-25 |
| [[Tencent-WeKnora\|WeKnora]] | ⭐25,298 | RAG、ReAct、自動 Wiki、可編輯切塊與工作區治理 | 2026-09-17 |
| [[jordan-gibbs-hyperresearch\|Hyperresearch]] | ⭐2,616 | 研究 Harness、持久 Markdown vault、來源獨立性與引用審核；benchmark 為內部評估 | 2026-09-12 |
| [[nashsu-llm_wiki\|LLM Wiki（nashsu）]] | ⭐18,105 | 以 Tauri 桌面介面將文件增量編譯成持久 Wiki，整合圖譜與 Agent 查詢 | 2026-09-11 |
| [[asciimoo-hister\|Hister]] | ⭐2.8k | 本地個人搜尋引擎, 瀏覽歷史+網頁全文+本機檔案, 進階查詢, 選配語義搜尋, Web+TUI+CLI+MCP, 無遙測, 多使用者隔離 | 2026-08-26 |
| [[AgriciDaniel-claude-obsidian\|claude-obsidian]] | ⭐11.9k | Obsidian+Claude Code 本地第二大腦, LLM Wiki, 15 Agent Skills, 來源與 claim ledger, 交易式寫入, 並行 Agent canonical merge, BM25, LYT/PARA/Zettelkasten | 2026-08-25 |
| [[akitaonrails-ai-memory\|ai-memory]] | ⭐2.1k | Coding Agent 長期記憶, lifecycle hooks, 跨 Claude Code/Codex/OpenCode handoff, managed workstreams, Markdown+Git wiki, FTS5+entity+graph+vector 混合召回, MCP, 專案隔離, capture exclusions, 自架 Rust 服務 | 2026-08-18 |
| [[Unstructured-IO-unstructured\|Unstructured]] | ⭐15.3k | 開源文件 ETL, 60+ 格式 (PDF/HTML/Word/圖片/掃描), Transform MCP Server, OCR (tesseract), 分塊/嵌入, Docker, Claude Code/Cursor/Codex CLI | 2026-08-16 |
| [[vitali87-code-graph-rag\|Code-Graph-RAG]] | ⭐3k | 程式碼 RAG, Tree-sitter 多語言 AST, Memgraph 知識圖譜, 自然語言→Cypher, AST 手術式修改, Dead Code 偵測, ast-grep 結構化搜尋, MCP Server, Qdrant 語意搜尋, 即時更新 | 2026-08-10 |
| [[firecrawl-pdf-inspector\|pdf-inspector]] | ⭐11.5k | 高速 Rust PDF 解析, 智慧分類 TextBased/Scanned/Mixed, OCR 路由, 位置感知擷取, Markdown 轉換, 雙模式表格偵測, 瀏覽器 WASM, 200ms 本地處理 | 2026-08-06 |
| [[TencentCloud-TencentDB-Agent-Memory\|TencentDB Agent Memory]] | ⭐7646 | Agent 記憶, 4 層金字塔, Mermaid 符號化, 61% Token 節省, 零外部 API, OpenClaw/Hermes | 2026-07-09 |
| [[ComPDFKit-docslight\|DocSlight]] | ⭐108 | 文件解析引擎, PDF/掃描/圖片/Office, OCR 80+ 語言, 結構化擷取, Bounding Box, Markdown/JSON, RAG 就緒 | 2026-07-08 |
| [[karakeep-app-karakeep\|Karakeep]] | ⭐26897 | 自架書籤管理, AI 自動標記, 全文搜尋, Agent 友善 CLI+Skills, 頁面存檔, OCR, 多平台 App | 2026-07-07 |
| [[allenai-olmocr\|olmOCR]] | ⭐18.2k | VLM OCR, PDF 線性化, LLM 資料集, 7B VLM, RL 訓練, olmOCR-Bench | 2026-07-02 |
| [[pathwaycom-llm-app\|Pathway LLM App]] | ⭐59201 | 即時資料同步 RAG 管線, 零外部依賴, 7+ 模板, Docker, Adaptive RAG | 2026-06-28 |
| [[Mintplex-Labs-anything-llm\|AnythingLLM]] | ⭐62153 | 本地優先 AI 應用, 30+ LLM, RAG, Agent, 多用戶, 向量資料庫, MCP | 2026-06-27 |
| [[opendatalab-MinerU\|MinerU]] | ⭐69.6k | 文件解析, PDF/DOCX/PPTX/XLSX, OCR 109 語言, VLM+OCR 雙引擎, MCP Server, RAG | 2026-06-26 |
| [[topoteretes-cognee\|Cognee]] | ⭐18638 | AI 記憶平台, 知識圖譜, 向量搜尋, 認知科學本體, Agent 跨 session 記憶 | 2026-06-22 |
| [[basicmachines-co-basic-memory\|Basic Memory]] | ⭐3215 | AI 記憶, MCP, Markdown, 知識圖譜, 語意搜尋 | 2026-06-13 |
| [[mem0ai-mem0\|Mem0]] | ⭐58363 | AI Agent 記憶層, RAG, SOTA, 向量資料庫 | 2026-06-12 |
| [[refactoringhq-tolaria\|Tolaria]] | ⭐13580 | Markdown 知識庫, Git-first, AI Agent 整合, 桌面應用 | 2026-06-09 |
| [[PaddlePaddle-PaddleOCR\|PaddleOCR]] | ⭐79871 | OCR, 文件解析, LLM-Ready, RAG | 2026-06-05 |
| [[opendataloader-project-opendataloader-pdf\|OpenDataLoader PDF]] | ⭐25475 | 文件解析, PDF, OCR, RAG, Bounding Box, 無障礙 | 2026-06-04 |
| [[supermemoryai-supermemory\|Supermemory]] | ⭐23340 | AI 記憶引擎, 使用者畫像, RAG, MCP | 2026-06-01 |
| [[run-llama-liteparse\|LiteParse]] | ⭐7302 | 文件解析, PDF, OCR, Rust | 2026-05-30 |
| [[paperless-ngx-paperless-ngx\|Paperless-ngx]] | ⭐41336 | 文件管理, OCR, 自架平台 | 2026-05-26 |
| [[qmd\|QMD]] | ⭐'24.9k' | RAG, 本地搜尋引擎, MCP | 2026-05-15 |
| [[hichunk\|HiChunk]] | ⭐'96' | RAG, 文件分塊, 階層式結構化 | 2026-05-13 |
| [[pdfcraft\|PDFCraft]] | ⭐'5.5k' | 文件解析, PDF, 隱私優先 | 2026-05-13 |
| [[self-rag\|Self-RAG]] | ⭐2377 | RAG, 自我反思, 研究 | 2026-05-11 |
| [[thedotmack-claude-mem\|claude-mem]] | ⭐83416 | 記憶, Claude Code, MCP | 2026-05-09 |
| [[run-llama-ParseBench]] | ⭐'468' | 文件解析, AI Agent, 評測基準 | 2026-05-09 |
| [[LeDat98-NexusRAG]] | ⭐'297' | RAG, Knowledge Graph, 文件解析 | 2026-05-09 |
| [[aiptimizer-TurboOCR]] | ⭐'264' | OCR, 文件解析, GPU 加速 | 2026-05-09 |
| [[flamehaven01-Flamehaven-Filesearch]] | ⭐'100' | RAG, 搜尋引擎, 自架式 | 2026-05-09 |
| [[pymupdf4llm]] | ⭐1,664 | RAG, 文件解析, OCR | 2026-05-08 |
| [[microsoft-markitdown]] | ⭐120,637 | RAG, 文件解析, MCP | 2026-05-05 |
| [[datalab-to-chandra]] | ⭐10,444 | RAG, OCR, 文件解析 | 2026-05-05 |
| [[safishamsi-graphify]] | ⭐41,860 | Knowledge Graph, RAG, MCP | 2026-05-04 |
| [[volcengine-OpenViking]]（[[openviking\|OpenViking]]） | ⭐26594 | Context Database, RAG, AI Agent | 2026-05-04 |
| [[mempalace\|MemPalace]]（[[MemPalace-mempalace\|別名]]） | ⭐'50787' | AI Agent, MCP, 記憶, RAG, 知識圖譜 | 2026-05-03 |
| [[ragflow]] | ⭐84833 | RAG, AI Agent | 2026-05-03 |
| [[docling]] | ⭐'59878' | RAG, 文件解析 | 2026-05-03 |
| [[cocoindex]] | ⭐9,822 | RAG, 增量索引 | 2026-05-03 |

## 🧠 模型推論與部署

| 專案 | Stars | 概念 | 收錄日期 |
|------|-------|------|----------|
| [[OpenBMB-MiniCPM-o\|MiniCPM-o／MiniCPM-V]] | ⭐28,048 | 清華 THUNLP＋面壁智能端側多模態模型：MiniCPM-o 5.5（35B-A3B MoE）原生全雙工全模態，邊看邊聽邊說並呼叫工具、可委派背景 Agent；M4 iPad 即時執行，vLLM／SGLang／llama.cpp-omni；另含 MiniCPM-V 4.7；Apache-2.0 | 2027-01-01 |
| [[physicsdolphin-nv-uefi-unlocker\|nv-uefi-unlocker]] | ⭐5,890 | Rust UEFI 預驅動工具：開機前解除 GeForce RTX 20／30／40 FP32 累加張量半速限制（FP16／BF16／TF32／FP8 約 1.5–2×），另可開核、ReBAR；免刷 VBIOS、斷電還原，利於本地生圖與 LLM prefill | 2026-12-31 |
| [[NVIDIA-warp\|NVIDIA Warp]] | ⭐8,081 | NVIDIA Python GPU 運算框架：`@wp.kernel` JIT 編譯成 CPU／CUDA kernel，可微分模擬、Mesh／BVH、FEM、tile 程式設計，與 PyTorch／JAX／Paddle 互通；機器人與物理 AI 的模擬底層，Apache-2.0，非 LLM | 2026-12-28 |
| [[NVIDIA-physicsnemo\|PhysicsNeMo]] | ⭐3,824 | NVIDIA PyTorch 物理 AI／SciML 框架：FNO、MeshGraphNet、Transolver、GraphCast 代理模型＋CFD／氣象／結構食譜，ShardTensor 多 GPU；非 LLM | 2026-12-19 |
| [[vllm-project-vllm-ascend\|vLLM Ascend]] | ⭐3,365 | vLLM 官方 Hardware Pluggable 插件，讓 vLLM 在華為昇騰 NPU 跑 Transformer／MoE／多模態；預建容器含 CANN＋TorchNPU。 | 2026-12-17 |
| [[PurpleDoubleD-locally-uncensored\|Locally Uncensored]] | ⭐6,339 | 一站式本地 AI 桌面 App：聊天、ComfyUI 生圖影片、Coding Agent、MCP Agent 與語音，免 Docker。 | 2026-12-10 |
| [[jesdga95-basalt\|Basalt]] | ⭐3,414 | Fork 自 Strata 的 Blackwell 專屬本地推論引擎：experts 放 RAM、多 GPU、推測解碼、OpenAI／Anthropic API。 | 2026-12-07 |
| [[Niko1221-Strata\|Strata]] | ⭐52,003 | GPU／RAM／SSD 分工與 MTP 推測解碼，讓大型 MoE 在消費級電腦本機執行，附桌面 App 與相容 API。 | 2026-12-06 |
| [[openvinotoolkit-openvino\|OpenVINO]] | ⭐11,327 | 用於模型最佳化與跨 CPU、Intel GPU／NPU 推論部署的工具套件。 | 2026-11-19 |
| [[ggml-org-ggml\|ggml]] | ⭐15,908 | 低依賴、可攜的 C/C++ 張量運算函式庫，提供量化與多硬體後端。 | 2026-11-16 |
| [[ashhart-TensorFold\|TensorFold]] | ⭐1,939 | 以 Zig binary 在 Apple Silicon／NVIDIA GPU 執行原生語言模型推論與 API serving。 | 2026-11-13 |
| [[FareedKhan-dev-kimi-k3-in-c\|kimi-k3-in-c]] | ⭐10,298 | 以 C99、CPU 與磁碟串流研究大型 MoE 低常駐記憶體推論的專用引擎。 | 2026-11-05 |
| [[FlashML-org-FreeToken\|FreeToken]] | ⭐15,409 | 面向消費級異質硬體，以 CPU／GPU 協同與快取管理執行大型 MoE 的推論引擎。 | 2026-11-02 |
| [[lightseekorg-tokenspeed\|TokenSpeed]] | ⭐2,490 | Agent 推論、C++ 排程控制面、Python 執行面、模組化 kernels | 2026-10-16 |
| [[microsoft-BitNet\|BitNet（bitnet.cpp）]] | ⭐40,911 | 三元權重、1.58-bit、CPU／GPU kernels、本地推論 | 2026-10-13 |
| [[tensorflow-tensorflow\|TensorFlow]] | ⭐200,458 | 通用機器學習框架、Python／C++ API、模型開發與部署；非專用聊天服務 | 2026-09-27 |
| [[leejet-stable-diffusion.cpp\|stable-diffusion.cpp]] | ⭐7,244 | C/C++、ggml、圖像與影片擴散模型、本地推論 | 2026-09-25 |
| [[higgsfield-ai-higgsfield\|Higgsfield（分散式訓練框架）]] | ⭐4,957 | 透過 GPU 資源編排與 GitHub 工作流管理大型模型訓練實驗。 | 2026-09-20 |
| [[JustVugg-colibri\|Colibrì]] | ⭐27,465 | 以 VRAM、RAM、NVMe 分層與專家串流執行大型 MoE 的 C 推論引擎 | 2026-09-11 |
| [[radixark-miles\|Miles]] | ⭐2.6k | 企業級 LLM/VLM 強化學習後訓練, SGLang rollout, Megatron-LM, 非同步 RL, 秒級權重更新, MXFP8/NVFP4, Token-in-token-out, MoE R3, Agent 環境 | 2026-09-05 |
| [[magnitudedev-magnitude\|Magnitude]] | ⭐2.0k | Agent-first 本地推論伺服器, 硬體 profiling, 模型推薦, 自動調校, 按需載入, GGUF, 離線隱私, Codex/Claude Code/Hermes/OpenClaw | 2026-09-04 |
| [[marin-community-marin\|Marin]] | ⭐2.1k | 開放基礎模型研發, 資料策展+tokenization+預訓練+後訓練+評估, step DAG, 可重現實驗, scaling laws, MoE, GPU/TPU 叢集, Agent Skills | 2026-08-26 |
| [[microsoft-onnxruntime\|ONNX Runtime]] | ⭐21.5k | 跨平台 ML runtime, ONNX graph, Execution Providers, CPU/GPU/NPU/行動/Web, 推論與訓練加速 | 2026-08-22 |
| [[elder-plinius-OBLITERATUS\|OBLITERATUS]] | ⭐7.8k | LLM refusal directions, abliteration, 權重投影, steering vectors, mechanistic interpretability, alignment 紅隊研究 | 2026-08-22 |
| [[modular-modular\|Modular Platform]] | ⭐27.9k | Mojo 語言, MAX Framework, AI 推論服務, accelerator kernels, Python graph pipelines, OpenAI 相容 API, 跨層效能最佳化 | 2026-08-21 |
| [[jundot-omlx\|oMLX]] | ⭐19k | Apple Silicon LLM 推論伺服器, MLX, continuous batching, RAM+SSD 分層 KV Cache, 跨重啟 prefix reuse, OpenAI+Anthropic API, 多模型 LLM/VLM/OCR/Embedding/Reranker, macOS 選單列, Coding Agent 整合 | 2026-08-18 |
| [[unslothai-unsloth\|Unsloth]] | ⭐71.1k | 本地桌面 App, 跑+訓練 LLM/Diffusion/TTS/Embedding, 2x 更快 70% 更少 VRAM, Unsloth Start 接 Claude Code/Codex/Hermes, OpenAI 相容 API, MCP, GRPO/DPO/FP8, GGUF 匯出, Cloudflare HTTPS | 2026-08-14 |
| [[cactus-compute-needle\|Needle 2]] | ⭐4.2k | 14MB 基礎模型, 45M 參數, on-device tool calling, 28MB RAM, CQ2-bit 量化, Simple Attention Network, byte-level grammar, 信心 gating, tool retrieval, LoRA 微調, 結構化擷取 | 2026-08-13 |
| [[dottxt-ai-outlines\|Outlines]] | ⭐14.8k | 結構化生成, logits mask + CFG, Pydantic/JSON/Regex/Function Calling, 跨 OpenAI/vLLM/Ollama/transformers/llama.cpp, Jinja 模板, .txt 公司 | 2026-07-22 |
| [[kvcache-ai-ktransformers\|KTransformers]] | ⭐18.7k | CPU-GPU 異構推論, MoE 專家調度, AMX/AVX 加速, LLaMA-Factory 微調, DeepSeek-R1 24GB VRAM, Day0 模型支援 | 2026-07-21 |
| [[PrismML-Eng-Bonsai-demo\|Bonsai Demo]] | ⭐1.7k | 1-bit/Ternary LLM, 超低精度量化, 27B 視覺語言, iPhone 可跑, llama.cpp/MLX, Tool Calling, MCP, 256k 上下文 | 2026-07-18 |
| [[pytorch-pytorch\|PyTorch]] | ⭐101233 | 深度學習框架, 動態計算圖, autograd, GPU/TPU 加速, 分散式訓練, TorchScript, 量化, LLM 生態基石 | 2026-07-03 |
| [[hiyouga-LlamaFactory\|LlamaFactory]] | ⭐72532 | LLM 微調, 100+ 模型, LoRA/QLoRA, SFT/DPO/PPO, vLLM/SGLang 推理, Web UI | 2026-06-27 |
| [[LMCache-LMCache\|LMCache]] | ⭐8600 | KV Cache 加速, 跨實例共享, TTFT 降低, vLLM | 2026-06-13 |
| [[lyogavin-airllm\|AirLLM]] | ⭐18902 | LLM, 分層推理, 低 VRAM, 記憶體最佳化 | 2026-06-04 |
| [[p-e-w-heretic\|Heretic]] | ⭐22010 | LLM, 模型安全, 審查移除 | 2026-05-28 |
| [[ds4\|DwarfStar（ds4）]] | ⭐23,447 | 特定模型本地推論、Metal／CUDA／ROCm、SSD streaming（2026-10-05 更新） | 2026-05-13 |
| [[huggingface-transformers\|Hugging Face Transformers]] | ⭐160,425 | LLM, 模型生態 | 2026-05-10 |
| [[llama-cpp\|llama.cpp]] | ⭐109,260 | LLM, 推論加速, 本地部署 | 2026-05-10 |
| [[sgl-project-sglang\|SGLang]] | ⭐27,589 | LLM, 推論加速, 多模態 | 2026-05-10 |
| [[Ollama\|Ollama]] | ⭐171,080 | LLM, 本地部署 | 2026-05-10 |
| [[vLLM]] | ⭐79,515 | LLM, 推論加速 | 2026-05-10 |
| [[NVIDIA-TensorRT-LLM]] | ⭐13,598 | LLM, 推論加速, GPU 最佳化 | 2026-05-10 |

## 🔍 向量資料庫

| 專案 | Stars | 概念 | 收錄日期 |
|------|-------|------|----------|
| [[RyanCodrai-turbovec\|turbovec]] | ⭐13.3k | 向量索引, TurboQuant, 無訓練量化, 16x 壓縮, SIMD 加速, Rust, Python 綁定, LangChain/LlamaIndex/Haystack 整合 | 2026-07-18 |
| [[alibaba-zvec\|Zvec]] | ⭐13506 | In-process 向量資料庫, 阿里巴巴, 毫秒級搜尋, Dense+Sparse, 全文搜尋, 混合搜尋, DiskANN, WAL, Python/Node/Go/Rust/Dart | 2026-07-07 |
| [[elastic-elasticsearch\|Elasticsearch]] | ⭐77337 | 分散式搜尋引擎, 向量資料庫, RAG, 全文搜尋, 混合搜尋, Lucene, Kibana | 2026-07-04 |
| [[yichuan-w-LEANN\|LEANN]] | ⭐11790 | RAG, 向量資料庫, MCP, 本地隱私 | 2026-05-28 |
| [[Milvus]] | ⭐44,202 | RAG, 向量資料庫 | 2026-05-10 |
| [[Qdrant]] | ⭐31,189 | RAG, 向量資料庫 | 2026-05-10 |
| [[Chroma]] | ⭐27,889 | RAG, 向量資料庫 | 2026-05-10 |

## 🎯 多媒體與爬蟲

| 專案 | Stars | 概念 | 收錄日期 |
|------|-------|------|----------|
| [[huggingface-speech-to-speech\|Speech To Speech]] | ⭐14,762 | Hugging Face 全本地語音 Agent：Silero VAD → Parakeet TDT → Qwen3.5-4B → Qwen3-TTS，每段可換；OpenAI Realtime 協定伺服器（WS／WebRTC）、tool call、LLM Proxy、Reachy Mini 生產使用；Apache-2.0 | 2027-01-02 |
| [[00vchannel-00GameDevs-VFX-Library\|00GameDevs VFX Library]] | ⭐315 | 109 個 three.js 程序化 3D 特效，零貼圖零 GLB，標示 GPU 負載等級，一行 CLI 安裝，讓 Web 遊戲招式與打擊特效更精緻；MIT | 2026-12-31 |
| [[shinyobjectz-raea\|raea]] | ⭐7,802 | Agent-first 渲染引擎：Agent 寫 React／TypeScript，Rust＋Bevy 在本機 GPU 渲出影片、動態圖像、3D 與遊戲；`raea check` 自檢、Claude Code skill／plugin；FSL 授權 | 2026-12-30 |
| [[kalil0321-reverse-api-engineer\|Reverse API Engineer]] | ⭐10,007 | 把網站變 API：人或 Agent 操作瀏覽器錄 HAR，Claude Code／Codex／OpenCode 等讀流量寫出型別化 client（10 種語言）＋CLI＋MCP，批次、成本上限、srt 沙箱、本機 isolated 模式 | 2026-12-25 |
| [[hacksider-Deep-Live-Cam\|Deep-Live-Cam]] | ⭐100,663 | 單張照片即時換臉／一鍵影片 deepfake：insightface＋inswapper＋GFPGAN，Mouth Mask、多臉映射、CUDA／CoreML／DirectML；deepfake 詐騙與 eKYC 風險案例，非 LLM | 2026-12-23 |
| [[google-GNM\|GNM]] | ⭐11,742 | Google 開源 3D 參數化人體模型生態系：GNM Head（含眼球／牙齒／舌頭，NumPy／JAX／PyTorch／TF）＋GNM Prediction 單眼影像擬合 3D 網格；Apache-2.0、非 LLM | 2026-12-20 |
| [[fastrepl-anarlog\|anarlog]] | ⭐10,571 | 本地優先開源 AI 會議筆記（Granola 替代）：免 Bot 擷取裝置音訊、Whisper 本地轉錄、SQLite、BYOK／Ollama 摘要、CLI＋MCP，2.0 改 GPUI 原生 UI | 2026-12-19 |
| [[antoniaci-blackbird\|Blackbird]] | ⭐10,868 | username／email 反查 600+ 平台帳號的 OSINT CLI，WhatsMyName 站點庫、PDF／CSV 匯出、免費 AI 側寫；結果需人工核對 | 2026-12-14 |
| [[XiaoYouChR-Ghost-Downloader-3\|Ghost Downloader 3]] | ⭐12,719 | 多協議、跨平台的下載工具，可支援知識素材蒐集但不是 LLM 框架。 | 2026-11-20 |
| [[Likely7-Veyra-NRVideo\|Veyra]] | ⭐1,617 | Windows GPU 超解析、降噪、HDR 與補幀；非 LLM 工具。 | 2026-11-14 |
| [[sherlock-project-sherlock\|Sherlock]] | ⭐100,478 | 跨站公開帳號名稱查詢、OSINT、CSV／XLSX；非 LLM，結果需人工核對 | 2026-11-08 |
| [[JiaFeiMiao-K-Cat-DiscImageStudio\|Disc Image Studio]] | ⭐7,269 | 光碟可見盤面圖案、標定與實驗性燒錄；非 LLM | 2026-11-06 |
| [[anomalyco-hex\|Hex]] | ⭐4,587 | 跨平台本地語音聽寫工具，按住快捷鍵說話，再將文字貼入目前應用。 | 2026-11-04 |
| [[Usagi-org-ai-goofish-monitor\|閒魚智能監控系統]] | ⭐16,374 | Playwright 搭配多模態 AI，定時監控閒魚商品並推送符合條件的結果。 | 2026-11-04 |
| [[kornia-kornia\|Kornia]] | ⭐12,131 | 以 PyTorch 張量實作可微影像處理、資料增強與幾何視覺的函式庫，非聊天 LLM。 | 2026-11-03 |
| [[cjpais-Handy\|Handy]] | ⭐36,559 | 以快捷鍵啟動、本地辨識並貼入文字欄位的開源語音輸入桌面工具。 | 2026-11-02 |
| [[Kruk2-jasna\|Jasna]] | ⭐2,406 | GPU 局部影片修復、BasicVSR++／LTX、電腦視覺；非聊天 LLM | 2026-10-19 |
| [[datalab-to-indra\|Indra OCR]] | ⭐450 | CPU OCR、文字層抽取、閱讀順序、Markdown／JSON、模型授權限制 | 2026-10-17 |
| [[hypit-ai-hypit\|Hypit]] | ⭐21,204 | Agent 影片工作流、SVML、字幕與素材重用；附加商業授權限制 | 2026-10-12 |
| [[Robbyant-lingbot-map\|LingBot-Map]] | ⭐17,701 | 串流三維重建、Geometric Context Transformer、關鍵幀 KV cache；非聊天 LLM | 2026-10-10 |
| [[storytold-artcraft\|ArtCraft]] | ⭐7,972 | 2D／3D 視覺構圖、多模型影像生成、自訂 fair-source 授權 | 2026-10-09 |
| [[Stremio-stremio-web\|Stremio Web]] | ⭐14,297 | React／Rust-WASM 官方影音 UI、addons、PWA；非 LLM | 2026-10-06 |
| [[meituan-longcat-LongCat-Video\|LongCat-Video]] | ⭐8,740 | 統一影片生成、影片延續、音訊驅動 Avatar 1.5 | 2026-10-04 |
| [[pablostanley-yoinks\|yoinks]] | ⭐2,939 | yt-dlp 終端 UI、影音下載；非 LLM | 2026-10-02 |
| [[Friedrich-M-UniMate\|UniMate]] | ⭐1,079 | 文字條件跨骨架動作生成、flow matching、3D 動畫 | 2026-10-02 |
| [[InfinityLoop1308-PipePipe\|PipePipe]] | ⭐6,572 | 以 NewPipe 硬分叉為基礎的 Android 影音客戶端；不是 LLM 工具。 | 2026-09-28 |
| [[FxEmbed-FxEmbed\|FxEmbed]] | ⭐5,365 | X／Bluesky 媒體預覽、Cloudflare Worker、自架；非 LLM | 2026-09-25 |
| [[harry7557558-spirula-studio\|Spirula Studio]] | ⭐739 | Vulkan／CUDA 3D Gaussian Splatting、SfM、網格重建；非 LLM | 2026-09-24 |
| [[zhouxiaoka-autoclip\|AutoClip]] | ⭐8,237 | 以字幕分析找出長影片高光，串接自動剪輯、合集與短影音匯出。 | 2026-09-22 |
| [[tonhowtf-omniget\|OmniGet]] | ⭐11,666 | 多站桌面下載、yt-dlp、轉錄與閱讀／學習工具 | 2026-09-14 |
| [[jiji262-douyin-downloader\|Douyin Downloader]] | ⭐11,360 | 抖音批次下載、磁碟增量判斷、完整性檢查與選配 API 轉錄 | 2026-09-14 |
| [[yuliskov-SmartTube\|SmartTube]] | ⭐33,214 | Android TV 媒體客戶端、SponsorBlock；非 LLM，注意官方供應鏈安全公告 | 2026-09-13 |
| [[multimodal-art-projection-YuE\|YuE／YuE2]] | ⭐7,292 | ABC 符號作曲、音樂生成、翻唱、Agent Skill；權重限非商業 | 2026-09-13 |
| [[Sonarr-Sonarr\|Sonarr]] | ⭐15,736 | 劇集 RSS、下載協調、品質升級與媒體庫整理；非 LLM 工具 | 2026-09-12 |
| [[armory3d-armorpaint\|ArmorPaint]] | ⭐4,721 | GPU 3D PBR 材質繪製、貼圖輸出；非 LLM 工具，官方 binary 收費 | 2026-09-12 |
| [[lightpanda-io-browser\|Lightpanda Browser]] | ⭐34.9k | Zig 無頭瀏覽器、原生 Agent、PandaScript 重播、CDP／BiDi、MCP | 2026-09-08 |
| [[pascalorg-editor\|Pascal Editor]] | ⭐22.3k | 3D 建築編輯器、結構化場景、MCP 領域工具、本地持久化 | 2026-09-08 |
| [[OpenWhispr-openwhispr\|OpenWhispr]] | ⭐7.4k | 本地／雲端語音辨識、桌面聽寫、會議轉錄、語音 Agent、MCP | 2026-09-07 |
| [[debpalash-VoiceStudio\|VoiceStudio]] | ⭐14.7k | 本地語音工作室, 16 TTS+11 ASR, 646 語言目錄, 語音克隆, 影片配音, 聽寫, 有聲書, OpenAI API, MCP, Tauri+FastAPI | 2026-09-03 |
| [[Comfy-Org-ComfyUI\|ComfyUI]] | ⭐129.4k | 節點式生成工作流, 圖片/影片/音訊/3D/文字, 局部重算, VRAM/RAM 管理, custom nodes, API, App Mode, 離線執行 | 2026-08-24 |
| [[freestylefly-awesome-gpt-image-2\|Awesome GPT-Image-2]] | ⭐12.7k | GPT-Image-2, Prompt as Code, 500+ 案例, 20+ 工業模板, style library, Agent Skill, 圖片生成自動化 | 2026-08-24 |
| [[PrefectHQ-fastmcp\|FastMCP]] | ⭐26.5k | MCP 框架, 零樣板 Python API, 自動 schema/驗證, Apps 互動式 UI, Client 連接, Horizon 企業 Gateway | 2026-07-21 |
| [[moonshine-ai-moonshine\|Moonshine Voice]] | ⭐9.8k | 即時語音 AI, 串流 STT/TTS/意圖辨識, 超低延遲 107ms, 全裝置本地, 語言專屬模型, 比 Whisper V3 更準 | 2026-07-21 |
| [[KnockOutEZ-wigolo\|wigolo]] | ⭐1.2k | 本地優先 MCP 網頁情報層, 10 工具, 18 引擎搜尋, 免 API key, byte-pinned evidence, REST+SDK, 自主收集 | 2026-07-19 |
| [[OpenCut-app-OpenCut\|OpenCut]] | ⭐74k | 開源 CapCut 替代, 跨平台影片編輯器, Rust 核心, Plugin-first, MCP Server, 無頭模式 | 2026-07-17 |
| [[kyutai-labs-pocket-tts\|Pocket TTS]] | ⭐6168 | TTS, CPU 原生, 100M 參數, 6x 即時, 200ms 延遲, 語音克隆, 6 語言, 瀏覽器端 WASM | 2026-07-08 |
| [[AhmadIbrahiim-Website-downloader\|Website Downloader]] | ⭐3999 | 網站完整下載, wget 鏡像, CSS/JS/圖片, 自動 ZIP 壓縮, Web 介面, 6+ 雲端部署 | 2026-07-08 |
| [[bradautomates-claude-video\|Claude Video (/watch)]] | ⭐4237 | 影片分析 Skill, Claude 看影片, 場景感知截取, 免費字幕優先, Whisper fallback, 畫面去重, 50+ Agent 宿主 | 2026-07-07 |
| [[Zackriya-Solutions-meetily\|Meetily]] | ⭐15.3k | 隱私優先 AI 會議助手, 100% 本地, Whisper/Parakeet 轉錄, Ollama 摘要, 語者分離, Rust | 2026-07-05 |
| [[altic-dev-FluidVoice\|FluidVoice]] | ⭐5.5k | macOS 聽寫, on-device STT, Fluid Intelligence, Command/Write Mode, 8+ 語音模型, 本地優先 | 2026-07-02 |
| [[browser-use-video-use\|video-use]] | ⭐12595 | Coding Agent 影片編輯, 文字優先理解, 自我評估迴圈, ElevenLabs Scribe, Skill 格式 | 2026-07-01 |
| [[NanmiCoder-MediaCrawler\|MediaCrawler]] | ⭐52.8k | 社群媒體爬蟲, 小紅書/抖音/快手/B站/微博/貼吧/知乎, Playwright+CDP, WebUI | 2026-06-26 |
| [[calesthio-OpenMontage\|OpenMontage]] | ⭐12.1k | Agentic 影片製作, 12 管線, 52 工具, 500+ Agent Skills, Remotion, 多供應商 | 2026-06-23 |
| [[palmier-io-palmier-pro\|Palmier Pro]] | ⭐7.4k | macOS AI 影片編輯器, Swift 原生, MCP, 時間軸內生成式 AI | 2026-06-23 |
| [[jamiepine-voicebox\|Voicebox]] | ⭐31021 | AI 語音工作室, 7 TTS 引擎, 語音克隆, 聽寫, MCP, Whisper STT | 2026-06-21 |
| [[Lightricks-LTX-2\|LTX-2]] | ⭐7672 | DiT 音影片生成, 22B, 10 種管線, LoRA 訓練, ComfyUI | 2026-06-20 |
| [[OpenBMB-VoxCPM\|VoxCPM]] | ⭐31007 | TTS, Tokenizer-Free, Voice Design, 語音克隆, 30 語言, 48kHz, Diffusion AR | 2026-06-20 |
| [[shuvonsec-claude-bug-bounty\|BugHunter]] | ⭐2757 | Bug Bounty, AI 獵蟲, 滲透測試, Claude Code, 免費離線 | 2026-06-13 |
| [[firecrawl-firecrawl\|Firecrawl]] | ⭐131562 | 網頁爬蟲 API, LLM-ready, MCP, Agent | 2026-06-12 |
| [[microsoft-VibeVoice\|VibeVoice]] | ⭐48476 | ASR, TTS, 語音AI, 多語言, 長語音辨識, 串流TTS | 2026-06-07 |
| [[NVIDIA-cosmos\|NVIDIA Cosmos]] | ⭐9417 | 世界模型, Physical AI, 機器人, 自駕車, 多模態 | 2026-06-06 |
| [[Open-LLM-VTuber-Open-LLM-VTuber\|Open-LLM-VTuber]] | ⭐8356 | AI 陪伴, VTuber, Live2D, 語音互動, 離線 | 2026-06-03 |
| [[D4Vinci-Scrapling\|Scrapling]] | ⭐102832 | 自適應解析、HTTP/瀏覽器爬取、Spider、MCP、RemoteSession 遷移 | 2026-06-01 |
| [[OpenMOSS-MOSS-TTS\|MOSS-TTS]] | ⭐2241 | TTS, 語音合成, 語音克隆, 多語言 | 2026-05-29 |
| [[HKUDS-ViMax\|ViMax]] | ⭐6064 | AI 影片生成, AI Agent, 生成式 AI | 2026-05-22 |
| [[opentoonz-opentoonz\|OpenToonz]] | ⭐6347 | 2D 動畫, 開源, 生成式 AI | 2026-05-22 |
| [[NVlabs-Sana\|Sana]] | ⭐6361 | 擴散模型, 影片生成, 世界模型 | 2026-05-19 |
| [[BigBodyCobain-Shadowbroker\|Shadowbroker]] | ⭐7,555 | OSINT, AI Agent, 情報平台 | 2026-05-19 |
| [[KeygraphHQ-shannon\|Shannon]] | ⭐42711 | 滲透測試, AI Agent, 白箱安全 | 2026-05-18 |
| [[Anil-matcha-Open-Generative-AI\|Open Generative AI]] | ⭐14436 | 生成式 AI, 影片生成, 開源 | 2026-05-17 |
| [[supertone-inc-supertonic\|Supertonic]] | ⭐'6.0k' | TTS, 邊緣裝置, 語音合成 | 2026-05-16 |
| [[roboflow-supervision\|supervision]] | ⭐'38878' | 電腦視覺, 模型無關工具箱 | 2026-05-15 |
| [[Crawl4AI]] | ⭐65,284 | RAG, 網頁爬蟲, AI Agent | 2026-05-10 |
| [[Whisper]] | ⭐99,208 | 語音辨識, 多模態 | 2026-05-10 |
| [[harry0703-MoneyPrinterTurbo\|MoneyPrinterTurbo]] | ⭐80701 | Video-Generation, AI-Video, Content-Automation | 2025-06-07 |
| [[linyqh-NarratoAI\|NarratoAI]] | ⭐9698 | Video-Generation, AI-Video, Content-Automation | 2025-06-07 |
| [[feicaiclub-video-spec-builder\|video-spec-builder]] | ⭐306 | Video-Generation, Spec-Driven, Coding-Agent | 2025-06-07 |

## ⚡ 效能與壓縮

| 專案 | Stars | 概念 | 收錄日期 |
|------|-------|------|----------|
| [[lz4-lz4\|LZ4]] | ⭐12,384 | 高速無損位元組壓縮、Block／Frame、字典；不是 token 壓縮 | 2026-11-06 |
| [[deepseek-ai-DeepGEMM\|DeepGEMM]] | ⭐8,701 | 低精度 GEMM、DeepJIT、Mega MoE 通訊計算重疊、Indexer kernels | 2026-10-07 |
| [[tile-ai-tilelang\|TileLang]] | ⭐8,113 | Pythonic kernel DSL、TVM、多後端、Attention 算子 | 2026-10-02 |
| [[NVIDIA-Model-Optimizer\|NVIDIA Model Optimizer]] | ⭐4,079 | PTQ、QAT／QAD、剪枝、蒸餾、checkpoint 匯出 | 2026-09-25 |
| [[linshenkx-prompt-optimizer\|Prompt Optimizer]] | ⭐31489 | Prompt 優化, 多模型, 圖片生成, MCP, 多平台部署 | 2026-06-28 |
| [[mksglu-context-mode\|Context Mode]] | ⭐17358 | Context Optimization, 沙箱工具輸出, MCP, 98% 壓縮, 15 平台 | 2026-06-14 |
| [[jieba\|jieba 結巴分詞]] | ⭐34,952 | NLP, 中文分詞, 關鍵詞提取 | 2026-05-16 |
| [[nltk\|NLTK]] | ⭐14,500 | NLP, 分詞, 詞性標注, 語料庫 | 2026-05-16 |
| [[AlexsJones-llmfit]] | ⭐26,314 | LLM, Token Optimization | 2026-05-07 |
| [[tirth8205-code-review-graph]] | ⭐15,581 | Knowledge Graph, Token Optimization, MCP | 2026-05-07 |
| [[rtk\|RTK (Rust Token Killer)]]（[[rtk-ai-rtk\|別名]]） | ⭐'6k' | Token Optimization, Prompt Engineering | 2026-05-03 |
| [[JuliusBrussee-caveman]] | ⭐52,506 | Token Optimization, Prompt Engineering | 2026-05-03 |
| [[litellm]] | ⭐20k | LLM, AI Gateway | 2026-05-03 |

## 📖 學習資源

| 專案 | Stars | 概念 | 收錄日期 |
|------|-------|------|----------|
| [[toyxyz-Anime-Character-AI-Guide\|Anime Character AI Guide]] | ⭐476 | 寫給 Agent 的動漫角色 3D 建模規範＋Face Lab 離線擬合工具：擬合臉身→修拓撲→衣服頭髮，含面數預算與多角度驗收；MIT＋CC BY 4.0 | 2026-12-31 |
| [[dominonotesexpert-pixel-summer-harbor\|Summer Harbor 像素水面實驗]] | ⭐56 | 6 層像素鎖定水面 shader 逐層拆解：焦散、量化小波、倒影、泡沫、四點浮力、航跡尾浪；WebGL2 互動實驗室＋C++ 參考渲染器；MIT | 2026-12-31 |
| [[samioo-aureth-dusk-guide\|AURETH DUSK 3D 視覺懶人包]] | —（網頁指南） | Three.js 沙漠遊戲 v129 反推的繁中實戰說明書：17 種視覺效果 A/B 範例＋可複製 Prompt，含破壞、粒子、跟拍、物件池、固定步進做法；無公開 repo | 2026-12-31 |
| [[openai-openai-cookbook\|OpenAI Cookbook]] | ⭐78,127 | OpenAI 官方 API 實戰食譜：Embeddings/RAG, Function Calling, Agents SDK, Evals, Realtime 語音, 微調 | 2026-12-15 |
| [[XiaomingX-ai-money-maker-handbook\|AI 副業賺錢手冊]] | ⭐9,710 | 簡中 AI 副業點子與新創基本功文章合集；非 LLM 工具。 | 2026-12-10 |
| [[Universidade-Livre-ciencia-da-computacao\|Universidade Livre CC]] | ⭐21,312 | 巴西葡語免費自學資工課綱，7 階段含 AI 與深度學習；非 LLM 框架。 | 2026-12-05 |
| [[TheAlgorithms-Java\|The Algorithms — Java]] | ⭐67,024 | 以 Java 實作演算法的教學資料庫；不是 LLM 框架。 | 2026-11-12 |
| [[anthropics-claude-quickstarts\|Claude Quickstarts]] | ⭐19,424 | Anthropic 官方 Claude 應用起始專案，涵蓋桌面／瀏覽器操作、長任務與 Managed Agents。 | 2026-11-09 |
| [[karpathy-nanochat\|nanochat]] | ⭐59,891 | 以精簡實驗程式串起 tokenizer、預訓練、微調、評估與對話推論的 LLM 訓練專案。 | 2026-11-03 |
| [[patchy631-ai-engineering-hub\|AI Engineering Hub]] | ⭐40,251 | 以分級實作專案學習 LLM、RAG、Agent 與模型評估的教學資源庫。 | 2026-11-02 |
| [[public-apis-public-apis\|Public APIs]] | ⭐494,614 | 社群維護的公開 API 目錄，供應用與 Agent 工具整合時尋找資料來源。 | 2026-11-02 |
| [[bregman-arie-devops-exercises\|DevOps Exercises]] | ⭐85,989 | DevOps／SRE 題庫；自架基礎配套，非 LLM 專案 | 2026-11-01 |
| [[xiaolai-the-craft-of-selfteaching\|自學是門手藝]] | ⭐18,509 | Python／Notebook 自學教材；非 LLM 工具 | 2026-10-29 |
| [[togg53192-cmd-jailbreaks\|Jailbreaks]] | ⭐5,545 | 指令衝突、persona 與 workspace policy 的研究素材；非有效性保證。 | 2026-10-28 |
| [[jbiaojerry-ebook-treasure-chest\|電子書下載寶庫]] | ⭐22,612 | 按標籤整理的電子書連結與搜尋目錄，非 LLM 工具；個別書籍授權須另核對。 | 2026-10-25 |
| [[withmarbleapp-os-taxonomy\|Marble Skill Taxonomy]] | ⭐6,125 | 教育知識圖譜、微主題、先備 DAG、課綱對齊；非 LLM 框架 | 2026-10-20 |
| [[evolinkai-awesome-gpt-image-2-api-and-prompts\|Awesome GPT Image 2 Prompts]] | ⭐17,302 | 圖像提示詞案例、來源歸屬、多語策展；非生成後端 | 2026-10-12 |
| [[liquidslr-system-design-notes\|System Design Notes]] | ⭐24,620 | 章節式系統設計筆記；非 LLM 框架 | 2026-10-09 |
| [[byoungd-up\|人生進階指南（up）]] | ⭐64,682 | 以真實任務、AI 協作與成果證據串起終身學習的開放內容指南。 | 2026-09-29 |
| [[cs341-illinois-coursebook\|CS 341 Systems Programming Coursebook]] | ⭐2,515 | 伊利諾大學 CS 341 的 C／Linux 系統程式設計教材與多格式出版原始碼。 | 2026-09-29 |
| [[kelseyhightower-kubernetes-the-hard-way\|Kubernetes The Hard Way]] | ⭐50,123 | 手動組裝 Kubernetes 叢集的實作教材，重點是理解元件，不是生產部署。 | 2026-09-26 |
| [[mihail911-modern-software-dev-assignments\|CS146S Modern Software Developer Assignments]] | ⭐4,555 | Stanford CS146S 的實作作業庫，練習 prompting 與 Agent 輔助軟體開發。 | 2026-09-21 |
| [[ruanyf-weekly\|科技愛好者周刊]] | ⭐103,129 | 以每週科技策展追蹤軟體、AI 與開發者議題的中文閱讀資源。 | 2026-09-20 |
| [[f-prompts.chat\|prompts.chat]] | ⭐169.0k | 開源 Prompt 資料庫, Web+CLI+API+MCP, 搜尋/投票/分支, 多模型, Docker 自架, MIT+CC0 | 2026-09-04 |
| [[zyronon-TypeWords\|TypeWords]] | ⭐9.3k | 英文單字與文章練習, 鍵盤輸入, 聽寫, 記憶曲線, 錯題追蹤, 多考試詞庫, Nuxt, 可本機運行 | 2026-09-03 |
| [[WenyuChiou-awesome-agentic-ai-zh\|awesome-agentic-ai-zh]] | ⭐7,232 | 繁中 Agentic AI 學習地圖、CLI／Agent 雙路線與驗收 | 2026-09-02 |
| [[ripienaar-free-for-dev\|free-for.dev]] | ⭐133.9k | 開發者免費服務策展, SaaS/PaaS/IaaS free tier, 雲端與 DevOps 基礎設施, Generative AI, 1600+ 社群貢獻者 | 2026-08-23 |
| [[microsoft-generative-ai-for-beginners\|Generative AI for Beginners]] | ⭐116.3k | 微軟 21 課 GenAI 入門, LLM, Prompt Engineering, RAG, Function Calling, AI Agent, 微調, Python+TS, 50+ 語言翻譯 | 2026-08-05 |
| [[Lordog-dive-into-llms\|Dive into LLMs]] | ⭐45k | 上海交通大學大模型教程, 11 主題, 微調/提示/知識編輯/數學推理/水印/越獄/隱寫/多模態/GUI Agent/安全對齊, 華為昇騰國產化 | 2026-07-25 |
| [[anthropics-cwc-workshops\|Code with Claude Workshops]] | ⭐1.6k | Anthropic 官方工作坊, 9 個實作 workshop, Claude Managed Agents, Skills, MCP, Evals, Agent Memory, 多 Agent 分解 | 2026-07-18 |
| [[ossu-computer-science\|OSSU Computer Science]] | ⭐206.5k | 完整免費自學資工系課程, Harvard/MIT/Princeton 精選, CS 2013 課綱, 2 年可完成, 4 階段架構 | 2026-07-17 |
| [[HenryNdubuaku-maths-cs-ai-compendium\|Maths, CS & AI Compendium]] | ⭐5.2k | 開源教科書, 18 章全棧, 數學/ML/AI/GPU, MCP Server 知識庫, 面試實戰驗證 | 2026-07-15 |
| [[hesreallyhim-awesome-claude-code\|Awesome Claude Code]] | ⭐48.4k | 策展列表, 19 大分類, Claude Code 全生態, Skills/Plugins/Hooks/Subagents, GitHub shields | 2026-07-06 |
| [[harvard-edge-cs249r_book\|ML Systems (CS249r)]] | ⭐25586 | Harvard ML Systems 教科書, AI Engineering, TinyTorch, Labs, MLSys·im 模擬器, 硬體 Kits, StaffML 面試, MIT Press 2026 | 2026-07-03 |
| [[microsoft-AI-For-Beginners\|AI for Beginners]] | ⭐49365 | AI 入門課程, 12 週 24 課, PyTorch+TensorFlow, 電腦視覺, NLP, GAN, RNN, 50+ 語言翻譯 | 2026-07-01 |
| [[shanraisshan-claude-code-best-practice\|Claude Code Best Practice]] | ⭐59447 | Claude Code, 最佳實踐, Subagents, Skills, Hooks, MCP, 20+ 概念 | 2026-06-24 |
| [[aishwaryanr-awesome-generative-ai-guide\|Awesome Generative AI Guide]] | ⭐27628 | GenAI 學習資源, 90+ 課程, 論文追蹤, 面試題, 10週課程 | 2026-06-20 |
| [[krahets-hello-algo\|Hello 算法]] | ⭐127446 | 演算法, 資料結構, 動畫圖解, 12+ 語言 | 2026-06-18 |
| [[freeCodeCamp-freeCodeCamp\|freeCodeCamp]] | ⭐449140 | 程式學習, Full-Stack, Machine Learning, 認證 | 2026-06-18 |
| [[mlabonne-llm-course\|LLM Course]] | ⭐80186 | LLM 學習路線圖, 微調, 量化, 合併, Colab 筆記本 | 2026-06-17 |
| [[dair-ai-Prompt-Engineering-Guide\|Prompt Engineering Guide]] | ⭐75657 | Prompt Engineering, RAG, AI Agents, 論文+課程 | 2026-06-16 |
| [[shareAI-lab-learn-claude-code\|Learn Claude Code]] | ⭐66678 | Harness Engineering, Agent Loop, 從零建構 | 2026-06-16 |
| [[luongnv89-claude-howto\|Claude HowTo]] | ⭐35777 | Claude Code, 學習指南, Slash Commands, Skills, Hooks | 2026-06-09 |
| [[lfnovo-open-notebook\|Open Notebook]] | ⭐25031 | NotebookLM 替代, RAG, 自架 AI, 多模型, Podcast | 2026-06-05 |
| [[jamwithai-production-agentic-rag-course\|Production Agentic RAG Course]] | ⭐6376 | RAG, Agentic RAG, OpenSearch, FastAPI, 課程 | 2026-06-03 |
| [[stefan-jansen-machine-learning-for-trading\|ML for Trading]] | ⭐17870 | ML, 金融交易, 教學, Jupyter Notebook | 2026-06-02 |
| [[FareedKhan-dev-train-llm-from-scratch\|Train LLM From Scratch]] | ⭐2258 | LLM, 從零訓練, 教學, Transformer | 2026-05-31 |
| [[byoungd-English-level-up-tips\|English Level Up Tips]] | ⭐46667 | AI Tutoring, 學習指南, 英語 | 2026-05-28 |
| [[codecrafters-io-build-your-own-x\|Build Your Own X]] | ⭐504263 | LLM, AI Tutoring, 從零手做 | 2026-05-26 |
| [[datawhalechina-easy-vibe\|Easy-Vibe]] | ⭐14776 | Vibe Coding, AI Tutoring, Coding Education | 2026-05-26 |
| [[teng-lin-notebooklm-py\|notebooklm-py]] | ⭐15157 | NotebookLM, AI Skills, Research Automation | 2026-05-26 |
| [[anthropics-claude-cookbooks\|Claude Cookbooks]] | ⭐44023 | LLM, Prompt Engineering, RAG, AI Agent | 2026-05-26 |
| [[walkinglabs-learn-harness-engineering\|Learn Harness Engineering]] | ⭐24803 | Harness Engineering 課程，14 講／8 專案／15 語言，loop 與 graph | 2026-05-24 |
| [[nn-zero-to-hero\|Neural Networks: Zero to Hero]] | ⭐22,343 | LLM, 神經網路, 教學 | 2026-05-23 |
| [[rohitg00-ai-engineering-from-scratch\|AI Engineering from Scratch]] | ⭐9567 | LLM, AI Agent, MCP, 教學 | 2026-05-22 |
| [[microsoft-ai-agents-for-beginners\|AI Agents for Beginners]] | ⭐62542 | AI Agent, 教學課程, MCP | 2026-05-18 |
| [[minimind\|MiniMind]] | ⭐49,797 | LLM, 從零訓練, 教學 | 2026-05-14 |
| [[rasbt-LLMs-from-scratch\|LLMs from Scratch]] | ⭐'93785' | LLM, 底層技術, KV Cache | 2026-05-13 |
| [[datawhalechina-hello-agents\|Hello-Agents]] | ⭐'48' | AI Agent, MCP, RAG, Prompt Engineering | 2026-05-13 |

## 📊 應用

| 專案 | Stars | 概念 | 收錄日期 |
|------|-------|------|----------|
| [[xikhar-shadeland\|Shadeland]] | ⭐242 | 純 WebGL 2、零依賴零素材的手繪風熱帶島嶼地形編輯器：即時雕塑、植被擺放、復原存檔，筆觸紋理與海浪 shader 可當 Agent 參考實作；MIT | 2026-12-31 |
| [[thisnick-agent-wechat\|Agent WeChat]] | ⭐3,549 | 開源非官方微信客戶端：Rust 直接實作協定（免官方 App／RPA），桌面、`wx` CLI、HTTP／WS API 與 OpenClaw 外掛共用一個 daemon；21 個 `wechat_*` Agent 工具、DM／群組白名單預設關閉；`wechat-protocol` 可編譯 wasm32，MIT，帳號有被限制風險 | 2026-12-29 |
| [[HeyPuter-everything\|Everything（Puter）]] | ⭐14,515 | Puter 團隊「從零重寫全世界軟體並開源」monorepo：50+ 款瀏覽器即用 App（Office、Slack、Photoshop、AutoCAD、CRM、會計、POS 等替代品），每款可線上試用或 `npm run dev` 自架，MIT；非 LLM | 2026-12-28 |
| [[Gamer92000-echo-dot-assist\|echo-dot-assist]] | ⭐3,766 | 舊 Amazon Echo 變本地 Home Assistant 語音衛星：保留 Amazon 麥克風前端與喚醒詞，C daemon 取代 Alexa（ESPHome／Wyoming），多機仲裁、簽章 OTA、防火牆斷雲；AI 寫成未稽核，非 LLM | 2026-12-26 |
| [[armanlife-arman-vpn-client\|Arman VPN]] | ⭐2,489 | 非官方 Firefox VPN 客戶端：Mozilla／Fastly 伺服器、HTTP/1.1／2／3 通道、uTLS 偽裝與 TLS 分段抗封鎖、分流、Docker／OpenWrt 伺服器版，每帳號月 50 GB；非 LLM | 2026-12-26 |
| [[HuskerMinion-techo5\|TECHO5]] | ⭐1,723 | Amazon Echo 開源替代韌體：Alpine Linux＋Go 常駐程式，本地 Home Assistant 語音衛星、裝置端雙喚醒詞、A/B 安全更新，無 Alexa／Amazon 雲；非 LLM | 2026-12-22 |
| [[seemoo-lab-openhaystack\|OpenHaystack]] | ⭐14,963 | TU Darmstadt 逆向 Apple Find My 網路：micro:bit／ESP32／Linux 自製 AirTag、端對端加密位置報告；固定公鑰有被跟蹤風險，非 LLM 安全研究案例 | 2026-12-20 |
| [[commaai-openpilot\|openpilot]] | ⭐65,331 | comma.ai 開源機器人 OS：端到端駕駛模型（880M 參數）升級 325+ 款車 ADAS，v1.0 Autospeed；非 LLM，實體 AI 落地案例。 | 2026-12-18 |
| [[danieldaeschle-rusty-teams\|Rusty Teams]] | ⭐1,876 | Rust＋GPUI 非官方原生 Teams 客戶端：聊天／通話／行事曆，內建預設關閉的本地 MCP，Agent 只能提議回覆、人工送出。 | 2026-12-16 |
| [[abhinavxd-libredesk\|LibreDesk]] | ⭐4,207 | Go 單一執行檔自架客服台：email／live chat／WhatsApp 共享收件匣、Help Center 知識庫 AI 助理＋客服 Copilot、SLA／CSAT；Intercom／Zendesk 替代。 | 2026-12-14 |
| [[ethanplusai-sellbird\|Sellbird]] | ⭐9,809 | 跑在 Claude／Codex 訂閱上的開源外展業務 Agent：找客戶、驗證 email、寫信寄信與回覆，預設人工核准。 | 2026-12-10 |
| [[ArnasDon-wacrm\|wacrm]] | ⭐3,272 | 自架 WhatsApp CRM 模板：共享收件匣、銷售管線、群發、BYOK AI 回覆＋RAG 與唯讀預設 MCP。 | 2026-12-06 |
| [[DeanChensj-jiangshan-map\|江山時序（jiangshan-map）]] | ⭐6,724 | 具時間軸、古地名查詢及 MCP／Agent 接口的互動歷史地圖。 | 2026-11-17 |
| [[we-promise-sure\|Sure]] | ⭐11,958 | 自架個人財務管理、可選 AI 助理與 LLM agent 存取。 | 2026-11-11 |
| [[homeassistant-ai-ha-mcp\|HA-MCP]] | ⭐5,975 | Home Assistant MCP server，裝置控制、自動化、儀表板與安全政策。 | 2026-11-10 |
| [[google-deepmind-mujoco\|MuJoCo]] | ⭐16,420 | 用於機器人、控制與機器學習研究的多關節接觸物理引擎；不是 LLM。 | 2026-11-09 |
| [[Thysrael-Horizon\|Horizon]] | ⭐12,491 | 用 profiles 驅動多來源篩選、去重與補充背景的中英文 AI 新聞簡報工具。 | 2026-11-05 |
| [[vorssaint-vorssaint-utils\|Vorssaint]] | ⭐31,905 | macOS 模組化工具箱、Coding Agent 用量與工作狀態監看 | 2026-11-01 |
| [[macro-inc-macro\|Macro]] | ⭐5,423 | 團隊工作空間、雙向引用、共享 AI 記憶與 MCP | 2026-10-29 |
| [[gitroomhq-postiz-app\|Postiz]] | ⭐38,455 | AI 社群排程、分析、CLI／MCP，提供 Cloud 與自架版本。 | 2026-10-27 |
| [[pollen-robotics-microduck\|Microduck]] | ⭐10,997 | 以 Rust daemons 執行強化學習動作策略的小型雙足機器人系統，非 LLM Agent。 | 2026-10-25 |
| [[Renhuai123-ziwei-doushu\|紫微斗數開源排盤引擎]] | ⭐6,863 | 排盤 Demo、領域語料、RAG 資料來源；AI API 未開源 | 2026-10-24 |
| [[strelov1-freehire\|freehire]] | ⭐2,388 | 開源求職搜尋、履歷與投遞追蹤、可選 LLM 助理、自架 | 2026-10-22 |
| [[hmjz100-LinkSwift\|LinkSwift]] | ⭐23,702 | 網盤下載輔助、使用者腳本、下載器整合；非 LLM 工具、不破解限速 | 2026-10-17 |
| [[boykopovar-AnyPS5\|AnyPS5]] | ⭐4,964 | PS5 執行檔 relinker、PRX 函式庫與 SPIR-V；相容性研究、非 LLM | 2026-10-06 |
| [[DuarteSantos8-openGym\|openGym]] | ⭐4,225 | 自架健身紀錄、passkeys、選用 AI coach、本地唯讀 MCP | 2026-10-06 |
| [[HunxByts-GhostTrack\|GhostTrack]] | ⭐16,404 | 授權 OSINT 資訊查詢；非 LLM、不代表即時定位 | 2026-10-02 |
| [[t8y2-dbx\|DBX]] | ⭐22,014 | 多資料庫客戶端、AI SQL、獨立 MCP、連線與寫入權限 | 2026-09-30 |
| [[NawfalMotii79-PLFM_RADAR\|AERIS-10 / PLFM_RADAR]] | ⭐25,761 | 以 FPGA、STM32 與 Python GUI 組成的開放相控陣雷達研發專案，非 LLM 工具。 | 2026-09-29 |
| [[willfaust-Madeira\|Madeira]] | ⭐814 | 在未越獄 iPhone 上結合 Wine、FEX 與 DXMT 執行 Windows 遊戲的研究專案。 | 2026-09-28 |
| [[shy3130-tick-stock-panel\|TSP（tick-stock-panel）]] | ⭐5,129 | 結合 A 股選股、監控、回測與可選 LLM 助手的自架研究工作台。 | 2026-09-26 |
| [[julyx10-lap\|Lap]] | ⭐2,874 | 本地相片管理、CLIP 搜尋、人臉分群、隱私；非聊天 LLM | 2026-09-25 |
| [[TNT-Likely-PanWatch\|PanWatch]] | ⭐1,504 | 自架盯盤、TradingAgents、多市場持倉、排程與通知；未列台股支援 | 2026-09-24 |
| [[dream-num-univer\|Univer]] | ⭐15,404 | Office SDK、Agent 文件操作、瀏覽器／Node.js、OSS／Pro 分層 | 2026-09-23 |
| [[mvt-project-mvt\|MVT（Mobile Verification Toolkit）]] | ⭐13,593 | Android／iOS 行動裝置鑑識與間諜軟體跡證分析；非 LLM 工具。 | 2026-09-22 |
| [[vercel-labs-json-render\|json-render]] | ⭐17,311 | 以元件目錄和 JSON 規格約束模型，串流生成可渲染的使用者介面。 | 2026-09-21 |
| [[ZuodaoTech-everyone-can-use-english\|Enjoy／人人都能用英語]] | ⭐37,792 | 以 Enjoy 網頁與瀏覽器工具配合英語訓練教材的 AI 語言學習專案。 | 2026-09-20 |
| [[ahmedkhaleel2004-gitdiagram\|GitDiagram]] | ⭐16,469 | GitHub 架構圖、來源片段、圖驗證、Mermaid、私有 repo | 2026-09-19 |
| [[tradesdontlie-tradingview-mcp\|TradingView MCP Bridge]] | ⭐6,472 | 本機 CDP、MCP、Pine Script、圖表分析；非實盤交易，注意平台條款 | 2026-09-19 |
| [[abue-ammar-tinycast\|Tinycast]] | ⭐6,149 | 原生 macOS 啟動器、剪貼簿、快捷鍵、選用 AI | 2026-09-18 |
| [[ankitects-anki\|Anki]] | ⭐30,861 | 間隔重複、主動回想、跨裝置記憶卡；非 LLM 專案 | 2026-09-17 |
| [[NationalSecurityAgency-ghidra\|Ghidra]] | ⭐76,710 | NSA 逆向工程、反編譯、多指令集、腳本擴充；非 LLM 專案 | 2026-09-16 |
| [[localsend-localsend\|LocalSend]] | ⭐91,323 | 區網 HTTPS 跨平台傳檔、CLI、無雲端中繼；非 LLM | 2026-09-15 |
| [[peetzweg-opendisplay\|OpenDisplay]] | ⭐3,570 | Mac 延伸螢幕、iPhone/iPad/Mac 接收端、USB/WiFi、私有 API 與加密限制 | 2026-09-15 |
| [[ever-co-ever-gauzy\|Ever Gauzy]] | ⭐5,082 | ERP／CRM／HRM、專案與工時管理；非通用 LLM 框架 | 2026-09-14 |
| [[melgarafael-DeskcommCRM\|DeskcommCRM]] | ⭐2,191 | WhatsApp AI 銷售 CRM、租戶 RAG、MCP、人工交接與自架 | 2026-09-14 |
| [[nab138-iloader\|iloader]] | ⭐2,908 | iOS 側載、SideStore、配對檔案與憑證管理；非 LLM 工具 | 2026-09-12 |
| [[THU-MAIC-OpenMAIC\|OpenMAIC]] | ⭐35,313 | 多 Agent 互動教室，將主題與教材轉成可討論、可修改的完整課程 | 2026-09-11 |
| [[viarotel-org-escrcpy\|Escrcpy]] | ⭐11,399 | Android 圖形化控制、MCP Copilot、多裝置自動化；部分功能需私有付費擴充 | 2026-09-09 |
| [[Rockyzsu-stock\|Rockyzsu/stock]] | ⭐8,439 | A 股資料、技術形態選股、Python 策略範例與視覺化 | 2026-09-07 |
| [[The-Swarm-Corporation-AutoHedge\|AutoHedge]] | ⭐4.7k | 多 Agent 金融分析、風控、Solana 交易執行 | 2026-09-07 |
| [[aipoch-open-science\|AIPOCH Open Science]] | ⭐3.9k | 科學研究工作台、Python／R、Skills、成果溯源 | 2026-09-07 |
| [[sngyai-Sequoia-X\|Sequoia-X]] | ⭐6.1k | A 股量化選股, baostock, SQLite 增量日 K, 六種技術策略, 8 process 更新, 飛書通知, Python | 2026-09-03 |
| [[bilawalsidhu-gods-eye-view\|God's Eye View]] | ⭐8.1k | OSINT, GEOINT, 3D globe, CesiumJS, 即時航班/船舶/衛星, 公開資料, OpenAI Realtime, 語音 Agent | 2026-08-28 |
| [[TryGhost-Ghost\|Ghost]] | ⭐54.9k | 開源專業出版 CMS, 會員, 付費訂閱, newsletter, Content API, 主題, 自架或 Ghost(Pro) | 2026-08-22 |
| [[mahlernim-google-timeline-visualizer\|Google Timeline Visualizer]] | ⭐1.6k | Google Timeline JSON, 本地旅行軌跡視覺化, Android+iPhone Web+Python, 動畫 MP4, GPS 跳點過濾, 隱私優先 | 2026-08-21 |
| [[AprilNEA-OpenLogi\|OpenLogi]] | ⭐11.9k | Logitech Options+ 開源替代, Rust+GPUI, HID++/UVC, 按鍵重映射, DPI+SmartShift, TOML+CLI, 跨平台, 無帳號無遙測 | 2026-08-21 |
| [[nautechsystems-nautilus_trader\|NautilusTrader]] | ⭐26.4k | Rust 原生交易引擎, 研究到實盤一致性, 確定性事件驅動回測, 多資產多場所, Python 控制平面, 進階訂單, AI trading agent 訓練 | 2026-08-20 |
| [[marceloprates-prettymaps\|prettymaps]] | ⭐13.1k | OpenStreetMap 地圖視覺化, OSMnx, Matplotlib, Shapely, 生成藝術, 圖層樣式, JSON preset, Streamlit+marimo | 2026-08-20 |
| [[HKUDS-Vibe-Trading]] | ⭐30.4k | AI Agent, AI Skills, MCP, 金融交易, 回測, 量化交易, Shadow Account, Alpha Zoo, 12 券商連接器, 23 資料來源 | 2026-08-09 |
| [[paperswithbacktest-awesome-systematic-trading\|Awesome Systematic Trading]] | ⭐9.6k | 量化交易策展清單, 97 庫, 40+ 策略+論文+程式碼, 55 本書, 跨資產類別, Sharpe 排序 | 2026-07-29 |
| [[elder-plinius-G0DM0D3\|G0DM0D3]] | ⭐9.5k | 多模型越獄對話介面, 60+ OpenRouter 模型競賽, Parseltongue 33 擾動, AutoTune, Ollama, 紅隊測試 | 2026-07-19 |
| [[hasaneyldrm-exercises-dataset\|Exercises Dataset]] | ⭐15k | 1,324 健身動作資料集, 動畫 GIF, 10 語言步驟, JSON Schema, 互動瀏覽器, SQL/API 整合指南 | 2026-07-17 |
| [[virattt-ai-hedge-fund\|AI Hedge Fund]] | ⭐61.4k | AI Agent, 多Agent交易, 13 投資大師模擬, LLM, 金融預測, 回測 | 2026-07-13 |
| [[MadsLorentzen-ai-job-search\|AI Job Search]] | ⭐10898 | AI 求職框架, Claude Code, Drafter-Reviewer 雙 Agent, PDF 驗證迴圈, ATS 可讀性驗證, LaTeX CV/求職信, 6+ 指令 | 2026-07-08 |
| [[steipete-CodexBar\|CodexBar]] | ⭐16.2k | macOS 選單列, 57+ AI provider 使用量監控, 重置倒數, 信用餘額, 支出儀表板, CLI, WidgetKit | 2026-07-06 |
| [[soxoj-maigret\|Maigret]] | ⭐34379 | OSINT, 用戶名搜尋, 3000+ 站台, AI 分析模式, 遞迴搜尋, Tor/I2P, 多格式報告 | 2026-06-30 |
| [[koala73-worldmonitor\|WorldMonitor]] | ⭐57245 | 全球情報儀表板, AI 新聞聚合, Ollama 本地, 地緣政治監控 | 2026-06-20 |
| [[google-research-timesfm\|TimesFM]] | ⭐23178 | 時間序列預測, 基礎模型, Google Research, ICML 2024 | 2026-06-19 |
| [[makeplane-plane\|Plane]] | ⭐51840 | 專案管理, Jira 替代, 開源, Docker/K8s 自架 | 2026-06-19 |
| [[sansan0-TrendRadar\|TrendRadar]] | ⭐59429 | AI 輿情監控, 多平台聚合, RSS, MCP, 10+ 推送管道 | 2026-06-15 |
| [[promptfoo-promptfoo\|Promptfoo]] | ⭐22198 | LLM 評測, 紅隊, Prompt Engineering, RAG, CI/CD | 2026-06-15 |
| [[maziyarpanahi-openmed\|OpenMed]] | ⭐3193 | 醫療 AI, 本地裝置, PII 去識別化, 臨床 NER, MLX | 2026-06-13 |
| [[TauricResearch-TradingAgents\|TradingAgents]] | ⭐124,058 | 多 Agent 金融研究、時點資料、決策回測（v0.7.1） | 2026-06-02 |
| [[DayuanJiang-next-ai-draw-io\|Next AI Draw.io]] | ⭐30250 | AI, draw.io, MCP, 資料視覺化 | 2026-05-28 |
| [[ZhuLinsen-alphaevo\|AlphaEvo]] | ⭐38100 | 策略回測, 金融預測, 自演化 | 2026-05-28 |
| [[ZhuLinsen-alphasift\|AlphaSift]] | ⭐38100 | 多因子選股, 股市掃描, 金融分析 | 2026-05-28 |
| [[Open-Dev-Society-OpenStock\|OpenStock]] | ⭐12114 | 股市追蹤, 開源, 即時報價 | 2026-05-27 |
| [[twentyhq-twenty\|Twenty]] | ⭐46861 | CRM, 開源, AI 整合 | 2026-05-27 |
| [[666ghj-MiroFish\|MiroFish]] | ⭐62147 | AI Agent, 世界模型, 群體智慧, 金融預測 | 2026-05-26 |
| [[presenton-presenton\|Presenton]] | ⭐6369 | AI, PPT, 簡報生成 | 2026-05-24 |
| [[FinceptTerminal\|Fincept Terminal]] | ⭐22,646 | AI Agent, 金融預測, 金融分析 | 2026-05-23 |
| [[frappe-erpnext\|ERPNext]] | ⭐34279 | ERP, 企業管理, 開源 | 2026-05-20 |
| [[shiyu-coder-Kronos\|Kronos]] | ⭐'24824' | 金融預測, LLM 基礎模型, K 線 | 2026-05-15 |
| [[HKUDS-AI-Trader\|AI-Trader]] | ⭐'16611' | AI Agent, MCP, 金融交易 | 2026-05-13 |
| [[yikart-AiToEarn\|AiToEarn]] | ⭐'11864' | AI Agent, MCP, 內容變現 | 2026-05-13 |
| [[anthropics-financial-services\|Anthropic Financial Services]] | ⭐18,951 | AI Agent, AI Skills, MCP, 金融服務 | 2026-05-11 |
| [[Imbad0202-academic-research-skills]] | ⭐4,927 | AI Skills, AI Agent, 學術研究 | 2026-05-08 |
| [[Narcooo-inkos]] | ⭐'5672' | AI Agent, AI Skills, 小說寫作 | 2026-05-06 |
| [[saturndec-waoowaoo\|waoowaoo AI 影視 Studio]]（[[waoowaoo\|別名]]） | ⭐'12k' | AI, 短劇, 影片製作 | 2026-05-05 |
| [[hugohe3-ppt-master\|PPT Master]]（[[ppt-master\|別名]]） | ⭐'11.3k' | AI, PPT, 可編輯 | 2026-05-05 |
| [[virattt-dexter]] | ⭐23,560 | LLM, AI Agent, 金融研究 | 2026-05-05 |
| [[HKUDS-DeepTutor]] | ⭐23,109 | AI Tutoring, RAG, AI Agent | 2026-05-04 |
| [[daily-stock-analysis\|Daily Stock Analysis]] | ⭐'38.1k' | LLM, 股市分析, GitHub Actions | 2026-05-03 |
| [[autoresearch]] | ⭐81,499 | AI Agent, AI Skills | 2026-05-03 |
| [[ZhuLinsen-daily_stock_analysis]] | ⭐38100 | LLM, AI Agent | 2026-05-03 |
| [[santifer-career-ops]] | ⭐41,864 | AI Agent | 2026-05-03 |

## 🔄 Agent 自演化

| 專案 | Stars | 概念 | 收錄日期 |
|------|-------|------|----------|
| [[google-research-harness2\|Harness²]] | ⭐32,446 | Google Research 遞迴式 Agent Harnessing：權重不動，Propose–Probe–Compose 自動改寫 8 個 harness 元件（prompt／記憶／skills／subagent…），跨任務累積 improvement harness；OpenCode／Codex 執行器 | 2026-12-23 |
| [[hexo-ai-sia\|SIA]] | ⭐1655 | Self-Improving AI, Harness + 權重更新, 基準測試驅動 | 2026-06-14 |
| [[EvoMap-evolver]] | ⭐'7241' | AI Agent, GEP 協議, 自演化引擎 | 2026-05-06 |

## 🛠 Skill 生態系

| 專案 | Stars | 概念 | 收錄日期 |
|------|-------|------|----------|
| [[gamedev-skills-awesome-gamedev-agent-skills\|Awesome GameDev Agent Skills]] | ⭐19,714 | 82 個遊戲開發 skills 分 9 類、支援 12 個引擎（Godot／Unity／Unreal／Bevy／Phaser／three.js…），router 自動挑 skill；Game Loop 把一句點子做成可玩遊戲再試玩調手感；Apache-2.0 | 2026-12-31 |
| [[arjun988-blender-skills\|Blender Skills]] | ⭐10,488 | 95 個 Blender 技術美術 skills，透過 Blender MCP 讓 Agent 完成建模、retopo、UV、LOD、碰撞體，匯出 Unity／Unreal／Godot game-ready 資產；MIT | 2026-12-31 |
| [[cayden970207-nb3-pixel-craft\|NB3 Pixel Craft]] | ⭐2,293 | CC0 2-Bone IK 假人引導 Nano Banana 3，產出同比例同網格的真像素角色、寵物、道具與換裝紙娃娃，搭配程式蓋出晨昏夜三光可走場景；圖 CC0／程式 MIT | 2026-12-31 |
| [[Sunghwan0112-spritecast\|SpriteCast]] | ⭐711 | Claude Code 外掛：3D 假人／Tripo 模型決定動作、相機角度與影子，圖片模型只照畫風重繪，產出 8 方向角色、道具、坐姿精靈圖並匯出 Godot／Unity／Phaser；MIT | 2026-12-31 |
| [[Return7-T-hd2d-world-builder\|HD-2D 地圖工坊]] | ⭐583 | HD-2D 地圖 Skill：比較三種路線→米制規劃圖→可試走白模→GLB／Godot 工程，腳本檢查通行、視線與淨空後才做精模與燈光；MIT | 2026-12-31 |
| [[augusto-scarvalho-tare.tools.pxl\|pxl（tare.tools.pxl）]] | ⭐278 | 像素藝術即程式碼：JS DSL 確定性畫 2D 與 3D→像素圖，文字讀回畫面、自動檢查與局部修改，匯出精靈表／Aseprite／Tiled／Godot SpriteFrames；MIT | 2026-12-31 |
| [[seraseraqqq-vfxsmith-skill\|VfxSmith Skill]] | ⭐39 | 零 dither 程序化像素 VFX＋3D→像素 IK 骨架綁定，特效與角色招式同步，可拆動靜分離 2.5D／橫捲場景並腳本檢查；MIT（遠端 MCP 素材另付費） | 2026-12-31 |
| [[WhiteTowerAI-ohmygame-skills\|OhMyGame Skills]] | ⭐28 | OhMyGame 官方 72 個遊戲製作 skills＋簽章市集（美術、引擎、手感、QA、發行）；pixel-liquid-gif 不耗 AI 額度程序產生 100 款 64×64 像素液體動畫；Apache-2.0 | 2026-12-31 |
| [[sergebulaev-linkedin-skills\|LinkedIn Skills]] | ⭐7,284 | 12 個 LinkedIn 行銷 skills：Story Bank 語氣、20 種 hook 寫貼文、留言／回覆串、Humanizer 去 AI 味＋rubric 學習、7 天內容計畫、檔案優化；先草稿後核准，Apify 選配讀資料；Claude Code／Codex／claude.ai／OpenClaw／Hermes，MIT | 2026-12-27 |
| [[0x0funky-agent-sprite-forge\|Agent Sprite Forge]] | ⭐15,576 | 2D 遊戲美術 skills：定稿圖→每動作圖生影片→確定性 QA／去背／循環／色鎖→Godot／Aseprite／網頁匯出；v1.0 產出瀏覽器可玩 HD-2D Boss 戰、橫捲與活地圖；Claude Code／Codex／Grok／Antigravity | 2026-12-26 |
| [[google-gemini-demolab\|Gemini DemoLab]] | ⭐9,396 | Google Gemini 團隊做 demo 用的 skills：deep-research 平行子 Agent 研究、gemini-frontend-design、nano-banana-parallax 4K 視差網站、research-visuals 研究圖表，附盲測勝率；Claude Code／Codex／Cursor／Antigravity | 2026-12-25 |
| [[Leonxlnx-cinetic\|Cinetic]] | ⭐4,026 | Coding Agent 動態設計 skill：從 brief 寫腳本、做動畫、配樂剪輯並檢查匯出，交付發表影片＋可改原始碼；Codex／Claude Code plugin | 2026-12-19 |
| [[google-gemini-gemini-skills\|Gemini Skills]] | ⭐5,957 | Google Gemini 官方 Agent Skills：6 個 skill 覆寫訓練資料中的過期模型與 API 寫法（Interactions API、Live、Embedding RAG、Genie 4），支援 Claude Code／Codex／Cursor／Antigravity。 | 2026-12-18 |
| [[KKKKhazix-khazix-skills\|Khazix Skills]] | ⭐23,459 | 數字生命卡茲克的 7 個日用 Skills：agent-cast 多模型協作、leader 目標任務書、neat-freak 文件記憶收尾、橫縱分析研究、寫作風格等。 | 2026-12-12 |
| [[forcedotcom-sf-skills\|Salesforce Skills]] | ⭐1,345 | Salesforce 官方 Agent Skills＋builder plugins：Apex、Flow、LWC、Agentforce 開發與部署，支援 Claude Code／Codex／Cursor。 | 2026-12-11 |
| [[RinDig-icm-architect\|icm-architect]] | ⭐7,318 | 以 ICM 方法把流程設計成「資料夾即 Agent 架構」的工作區，或重構既有 repo／筆記庫。 | 2026-12-07 |
| [[figma-mcp-server-guide\|Figma MCP Server Guide]] | ⭐2,396 | Figma 官方 MCP 接入指南與多平台外掛，含設計轉程式碼／寫回畫布 Skills。 | 2026-12-06 |
| [[mjmirza-app-store-compliance\|App Store Compliance Playbook]] | ⭐1,842 | 將行動應用上架規範整理為 playbook、掃描 guard 與 Coding Agent hooks。 | 2026-11-20 |
| [[kajisho5-ffmpeg-skill\|ffmpeg-skill]] | ⭐6,732 | 為 Coding Agent 提供本地 FFmpeg 編輯、機器可讀契約與產物驗證。 | 2026-11-17 |
| [[google-labs-code-stitch-skills\|Stitch Design Skills]] | ⭐9,301 | 把 Google Stitch 的設計、前端建置與設計系統操作封裝成 Agent Skills。 | 2026-11-16 |
| [[elementalsouls-Claude-BugHunter\|Claude-BugHunter]] | ⭐6,450 | 面向授權漏洞研究的 Claude Code 技能包，整合方法論、驗證與報告流程。 | 2026-11-16 |
| [[NVIDIA-SkillEvaluator\|SkillEvaluator]] | ⭐1,688 | NVIDIA 的分層技能評估框架，區分靜態品質、語意重疊與實際 Agent 成效。 | 2026-11-16 |
| [[tradermonty-claude-trading-skills\|Claude Trading Skills]] | ⭐4,173 | 投資研究、風控與交易日誌 Skills；非自動下單。 | 2026-11-14 |
| [[GoogleChrome-modern-web-guidance-src\|Modern Web Guidance（Source）]] | ⭐1,756 | 把現代 Web API、相容性及實務指引送入 Coding Agent 的技能來源專案。 | 2026-11-12 |
| [[shadcn-improve\|improve]] | ⭐10,882 | 讓強模型稽核並寫實作計畫，再委派較便宜模型執行的 Agent Skill。 | 2026-11-12 |
| [[spotify-portal-ai-plugins\|Spotify Portal AI Plugins]] | ⭐3,040 | 把 Spotify Portal 的目錄查詢、服務摘要與受控操作接入 Coding Agent。 | 2026-11-04 |
| [[elayadesign-ai-design-skills\|AI Design Skills]] | ⭐9,355 | Landing page 策略、文案與視覺規則，供 Coding Agent 載入。 | 2026-10-28 |
| [[alchaincyf-huashu-design\|Huashu Design]] | ⭐26,758 | 跨 Agent 設計 Skill、方向探索、互動原型與可編輯 PPTX。 | 2026-10-27 |
| [[AgriciDaniel-claude-seo\|Claude SEO]] | ⭐20,882 | 把技術 SEO、內容、結構化資料與 AI 搜尋稽核封裝成 Claude Code 插件。 | 2026-10-26 |
| [[aws-agent-toolkit-for-aws\|Agent Toolkit for AWS]] | ⭐3,131 | AWS 官方提供的 MCP、Skills 與插件組合，讓既有 Coding Agent 操作 AWS。 | 2026-10-25 |
| [[op7418-guizang-ppt-skill\|Guizang PPT Skill]] | ⭐27,615 | HTML 簡報、双視覺系統、配圖、演講者模式 | 2026-10-12 |
| [[twostraws-SwiftUI-Agent-Skill\|SwiftUI Pro]] | ⭐5,431 | SwiftUI 領域技能、現代 API、效能與 VoiceOver 審查、跨 Coding Agent | 2026-10-10 |
| [[michael-denyer-pstack-claude\|pstack（多 Harness 移植版）]] | ⭐1,141 | 將 Lauren Tan 的 pstack 工作流移植到 Claude Code、Codex、Pi 等 Coding Agent。 | 2026-10-05 |
| [[Tencent-BrowserSkill\|BrowserSkill]] | ⭐4,148 | 真實登入瀏覽器、CLI、擴充、Skill、人類接手 | 2026-09-18 |
| [[cloudflare-security-audit-skill\|Cloudflare Security Audit Skill]] | ⭐7,247 | 六階段安全稽核、覆蓋帳本、獨立驗證與三態 findings | 2026-09-17 |
| [[rlaope-oh-my-hermes\|oh-my-hermes]] | ⭐2,040 | Hermes 社群插件、模型路由、專家 Skills、驗證 gate、審核式記憶 | 2026-09-15 |
| [[SnailSploit-Claude-Red\|Claude-Red]] | ⭐3,598 | 資安 SKILL.md 方法庫、按需載入、授權研究與 CTF；非獨立掃描引擎 | 2026-09-13 |
| [[jihe520-MathModelAgent\|MathModelAgent]] | ⭐4,858 | 数學建模 Skills、Typst 論文與驗收；自訂非商業授權，舊功能文件有矛盾 | 2026-09-12 |
| [[Tencent-teamai-cli\|TeamAI CLI]] | ⭐2,981 | 團隊 Skills／Rules／MCP 分發、Git review、beta 知識召回與圖譜 | 2026-09-10 |
| [[ayghri-i-have-adhd\|i-have-adhd]] | ⭐30,471 | ADHD-friendly 輸出 Skill、行動優先、步驟編號、按需啟用 | 2026-09-09 |
| [[yanliudesign-mono-color-skill\|Monocolor Editorial Print]] | ⭐2,844 | 單色與受控雙色編輯印刷、設計配方、圖像提示詞、素材授權界線 | 2026-09-07 |
| [[JetBrains-go-modern-guidelines\|Modern Go Guidelines]] | ⭐2.1k | Agent Skill, modern Go, go.mod 版本偵測, modernize analyzer, Junie, Claude Code, Codex, Cursor | 2026-08-28 |
| [[tt-a1i-archify\|Archify]] | ⭐17.9k | Agent Skill, 可驗證技術地圖, Architecture/Workflow/Sequence/Data Flow/Lifecycle, Typed JSON IR, 確定性驗證, 互動 route/reach/lens, 架構差異審查, HTML+PNG+SVG+WebM | 2026-08-27 |
| [[ConardLi-garden-skills\|Garden Skills]] | ⭐10.9k | 5 個 production-ready Agent Skills, 網頁簡報, 前端設計, GPT Image 2, 本地知識檢索, 美化文章, 固定版 ZIP+checksum, Claude Code/Cursor/Codex | 2026-08-27 |
| [[anthropics-claude-plugins-community\|Claude Plugins Community]] | ⭐1.4k | Claude Cowork+Claude Code 社群插件市集, 唯讀鏡像, 夜間同步, 自動安全掃描, 官方投稿審核, claude-community namespace | 2026-08-25 |
| [[VoltAgent-awesome-agent-skills\|Awesome Agent Skills]] | ⭐31.3k | 1,497+ Agent Skills, 官方+社群策展, Claude Code/Codex/Gemini/Cursor/OpenCode, 跨 Harness, 品質篩選 | 2026-08-24 |
| [[blader-humanizer\|Humanizer]] | ⭐35.8k | AI 寫作去痕跡 Skill, 33 模式偵測 (Wikipedia Signs of AI writing), 雙重審計, 語音校準, 不捏造規則, 跨 harness 便攜 (Claude Code/Codex/Cursor), skills.sh 安裝 | 2026-08-16 |
| [[cursor-plugins\|Cursor Plugins]] | ⭐3.0k | Cursor 官方插件規範, 11 開發工具插件 (Continual Learning/Thermos/Orchestrate 等), 11+ 第三方 MCP 整合 (Gmail/Salesforce/HubSpot), marketplace.json 結構 | 2026-08-16 |
| [[kepano-obsidian-skills\|Obsidian Skills]] | ⭐45.8k | Obsidian 官方 Agent Skills, 5 Skill (Markdown/Bases/JSON Canvas/CLI/Defuddle), Agent Skills 規範相容, 跨 Claude Code/Codex/OpenCode/Hermes, kepano 出品 | 2026-08-14 |
| [[cathrynlavery-diagram-design\|Diagram Design]] | ⭐10.4k | AI Skills, 27 種編輯級圖表, HTML+SVG 自包含, 品牌自動適配, WCAG AA, draw.io/Mermaid 匯入, 四調節旋鈕, 語意模式, 可選無障礙動畫, Claude Code/Codex/Pi | 2026-08-13 |
| [[VoltAgent-awesome-design-md\|Awesome DESIGN.md]] | ⭐107.4k | DESIGN.md 設計系統文件, 73 網站, Google Stitch, AI Agent UI 生成, Vibe Coding, 設計 Token, Retro Web | 2026-08-09 |
| [[zhaoxuya520-reverse-skill\|reverse-skill]] | ⭐10.8k | AI Skills, Cybersecurity, 逆向工程, 滲透測試, CTF, LLM Security, Skill Router | 2026-08-01 |
| [[virgiliojr94-book-to-skill\|book-to-skill]] | ⭐11.4k | AI Skills, 技術書→Skill, PDF/EPUB/DOCX, 24-51x Token 節省, 按需章節載入, Discovery Loop Tax, 跨 Agent 平台 | 2026-07-29 |
| [[earthtojake-text-to-cad\|Text-to-CAD]] | ⭐10.0k | CAD/機器人/硬體設計 Agent Skills, 11 Skills, STEP/STL/3MF/GLB/DXF/URDF/SRDF/SDF/G-code, 自然語言生成, 3D 列印 | 2026-07-24 |
| [[ibelick-ui-skills\|UI Skills]] | ⭐4.3k | 設計工程師 UI Skill 路由, 分類管理, CLI 查詢, npx 一鍵啟動, motion/layout/color Skill 集 | 2026-07-17 |
| [[Nutlope-hallmark\|Hallmark]] | ⭐5.1k | 反 AI 味設計 Skill, 57 道 slop-test gate, 21 種巨觀結構, 20 種主題, 14 種導覽原型, OKLCH 色彩, Claude Code/Cursor/Codex | 2026-07-14 |
| [[iOfficeAI-OfficeCLI\|OfficeCLI]] | ⭐9959 | AI Agent Office 套件, Word/Excel/PPT, 單一二進位, HTML/PNG 渲染引擎, LaTeX 方程式, Mermaid 圖表, 即時預覽 | 2026-07-08 |
| [[coreyhaines31-marketingskills\|Marketing Skills]] | ⭐36.4k | 行銷 Skills, 45+ skills, CRO/SEO/文案, Agent Skills 規範, product-marketing 基礎, 7 大領域 | 2026-07-06 |
| [[CoplayDev-unity-mcp\|MCP for Unity]] | ⭐11.6k | MCP, Unity Editor, 47 工具, 遊戲開發, 自然語言操控, AI Agent | 2026-07-05 |
| [[agentskills-agentskills\|Agent Skills]] | ⭐21614 | Agent Skill 開放標準, SKILL.md 格式, 漸進式揭露, 跨產品複用, Anthropic 發起 | 2026-07-03 |
| [[Fission-AI-OpenSpec\|OpenSpec]] | ⭐57126 | Spec-Driven Development, 四步工作流, opsx, brownfield, AI coding | 2026-06-28 |
| [[wshobson-agents\|wshobson/agents]] | ⭐37227 | 插件市場, 88 插件 + 194 Agent + 158 Skill, 5 大 Harness, PluginEval | 2026-06-27 |
| [[github-awesome-copilot\|Awesome GitHub Copilot]] | ⭐35791 | Copilot 資源, Agent/Skill/Hook/Workflow/Plugin, GitHub 官方, llms.txt | 2026-06-27 |
| [[google-labs-code-design.md\|DESIGN.md]] | ⭐17.3k | Design System Spec, YAML Tokens, Visual Identity, WCAG Contrast, CLI Lint | 2026-06-25 |
| [[asgeirtj-system_prompts_leaks\|System Prompts Leaks]] | ⭐44397 | Prompt Engineering, System Prompts, AI 透明性, 安全研究, 15+ 廠商 | 2026-06-22 |
| [[DietrichGebert-ponytail\|Ponytail]] | ⭐36775 | AI Skills, YAGNI, Token Optimization, 14 Agent 平台, 安全不妥協 | 2026-06-19 |
| [[penpot-penpot\|Penpot]] | ⭐50086 | 開源設計平台, MCP Server, Design Tokens, SVG/CSS | 2026-06-18 |
| [[ComposioHQ-awesome-claude-skills\|Awesome Claude Skills]] | ⭐64593 | AI Skills, 策展列表, 1000+ Skills, Claude Code, Codex, Cursor | 2026-06-15 |
| [[NVIDIA-SkillSpector\|SkillSpector]] | ⭐3496 | Skill 安全掃描, 64 漏洞模式, Prompt Injection, 資料外洩 | 2026-06-13 |
| [[x1xhlol-system-prompts-and-models-of-ai-tools\|System Prompts Collection]] | ⭐139871 | Prompt Engineering, System Prompts, 安全研究 | 2026-06-12 |
| [[nexu-io-open-design\|Open Design]] | ⭐61555 | AI Skills, 前端設計, Design System, MCP | 2026-06-08 |
| [[anthropics-skills\|Anthropic Skills]] | ⭐179,132 | 官方技能範例、文件處理、SKILL.md、混合授權 | 2026-06-08 |
| [[nextlevelbuilder-ui-ux-pro-max-skill\|UI UX Pro Max]] | ⭐88842 | AI Skills, Frontend Design, UI/UX | 2026-06-08 |
| [[openai-skills\|OpenAI Skills]] | ⭐21702 | AI Skills, Figma, Design System | 2026-06-08 |
| [[vercel-labs-agent-skills\|Vercel Agent Skills]] | ⭐27725 | AI Skills, Web Design, Accessibility | 2026-06-08 |
| [[softaworks-agent-toolkit\|Softaworks Agent Toolkit]] | ⭐1979 | AI Skills, Design System, UI/UX | 2026-06-08 |
| [[expo-skills\|Expo Skills]] | ⭐2038 | AI Skills, Mobile, React Native | 2026-06-08 |
| [[Figma-Skills\|Figma Skills]] | ⭐23546 | AI Skills, Figma, 設計脈絡, 設計生成, 程式碼實作 | 2026-06-08 |
| [[Frontend-Design-Agent-Skills\|Frontend Design Agent Skills]] | ⭐171039 | AI Skills, 前端設計, Design System, Web Design Guidelines | 2026-06-08 |
| [[Leonxlnx-taste-skill\|Taste Skill]] | ⭐36016 | AI Skills, Prompt Engineering, 前端設計 | 2026-06-07 |
| [[mvanhorn-last30days-skill\|last30days]] | ⭐67647 | 跨平台近期研究、來源條件選擇、library/watchlist、公司訊號 | 2026-06-05 |
| [[pbakaus-impeccable\|Impeccable]] | ⭐32698 | AI Skills, 前端設計, 設計語言, 反模式 | 2026-06-02 |
| [[hardikpandya-stop-slop\|stop-slop]] | ⭐5700 | AI Skills, Prompt Engineering, 寫作品質 | 2026-05-28 |
| [[anthropics-knowledge-work-plugins\|Knowledge Work Plugins]] | ⭐15460 | AI Skills, MCP, Prompt Engineering | 2026-05-26 |
| [[mattpocock-skills\|Matt Pocock Skills]] | ⭐89,433 | AI Skills, 工程實踐, 對齊, 架構 | 2026-05-18 |
| [[Kappaemme-git-codex-complexity-optimizer\|Codex Complexity Optimizer]] | ⭐648 | AI Skills, 演算法複雜度, 效能優化 | 2026-05-18 |
| [[colbymchenry-codegraph\|CodeGraph]] | ⭐3112 | 程式碼智慧, Knowledge Graph, MCP | 2026-05-17 |
| [[obra-superpowers\|Superpowers]] | ⭐'189' | AI Skills, AI Agent, 方法論 | 2026-05-14 |
| [[github-spec-kit\|Spec Kit]] | ⭐'98' | AI Skills, Coding Agent CLI, Spec-Driven | 2026-05-14 |
| [[K-Dense-AI-scientific-agent-skills\|Scientific Agent Skills]] | ⭐'21' | AI Skills, AI Agent, 科學研究 | 2026-05-14 |
| [[Understand-Anything\|Understand Anything]] | ⭐81,724 | 程式碼與知識庫互動圖譜、Domain View、Tree-sitter＋LLM、增量更新與獨立 viewer | 2026-05-10 |
| [[nidhinjs-prompt-master]] | ⭐7,257 | Prompt Engineering, Token Optimization | 2026-05-08 |
| [[open-design]] | ⭐30,632 | AI Skills, Coding Agent CLI, Prompt Engineering | 2026-05-07 |
| [[heygen-com-hyperframes]] | ⭐18,926 | AI Skills, AI Agent, Prompt Engineering | 2026-05-07 |
| [[sickn33-antigravity-awesome-skills\|AAS Core — Agentic Awesome Skills]] | ⭐48,093 | 技能目錄、本地 MCP、Agent 選擇、stack 驗證與計畫預覽（更名更新） | 2026-05-04 |

## 🏗 基礎設施

| 專案 | Stars | 概念 | 收錄日期 |
|------|-------|------|----------|
| [[LadybirdBrowser-ladybird\|Ladybird]] | ⭐73,625 | 真正獨立的瀏覽器：不基於 Chromium／WebKit／Gecko，自製 LibWeb／LibJS／Wasm／TLS，多程序沙箱；alpha 版可下載，非營利開發；BSD-2-Clause，非 LLM | 2027-01-02 |
| [[DavidHDev-react-bits\|React Bits]] | ⭐56,709 | 220+ React／Next.js 動畫元件與 shader 背景，JS／TS × CSS／Tailwind 四口味；shadcn registry＋MCP 讓 Coding Agent 直接安裝，附 5 個創意工具；MIT + Commons Clause（不可轉售元件） | 2027-01-02 |
| [[google-osv-scanner\|OSV-Scanner]] | ⭐12,635 | Google 官方 OSV.dev 漏洞掃描 CLI：lockfile／容器映像／OS 套件／vendored C/C++，呼叫分析降誤報、授權掃描、離線模式、Guided Remediation 升版；Agent 改依賴後的供應鏈閘門；Apache-2.0，非 LLM | 2027-01-02 |
| [[mrdoob-three.js\|three.js]] | ⭐123,629 | 最主流 JavaScript 3D 函式庫，WebGL／WebGPU 渲染器、TSL shader、addons 載入器與控制器；Agent 做瀏覽器 3D 遊戲最常用的底層；MIT | 2026-12-31 |
| [[pmndrs-react-three-fiber\|React Three Fiber]] | ⭐34,825 | three.js 的 React renderer，用 JSX 宣告 3D 場景，搭配 drei、rapier 物理、postprocessing；React 專案做 Web 3D 遊戲主流堆疊；MIT | 2026-12-31 |
| [[yushui2022-Moltskin-Browser\|Moltskin Browser]] | ⭐1,162 | 開源反偵測指紋瀏覽器：Chromium 159＋10 個 C++ patch，每視窗獨立指紋／Cookie／代理、代理池與時區語系對齊、AdsPower／BitBrowser 相容；71 工具 MCP＋CLI＋Skill 給 Claude Code／Codex／Playwright 用，本地優先、MIT | 2026-12-28 |
| [[future-agi-future-agi\|Future AGI]] | ⭐6,484 | 開源自架「自我改進 Agent」平台：OTel Tracing 50+ 框架 → 130+ eval／Agent-as-a-judge → 擬真使用者測試世界 → Epoch 自動修正 → Go 寫 OpenAI 相容 Gateway＋Guardrails；核心 Apache-2.0、`ee/` 企業授權，自架預設遙測 | 2026-12-27 |
| [[google-or-tools\|OR-Tools]] | ⭐15,320 | Google 組合最佳化套件：CP-SAT 約束求解、Glop／PDLP 線性規劃、MathOpt 包裝 MIP 求解器、TSP／VRP 路由、背包／裝箱、圖論流演算法；C++＋Python／Java／C#，Apache-2.0；非 LLM，可當 Agent 建模後的確定性求解器 | 2026-12-27 |
| [[pydantic-monty\|Monty]] | ⭐9,860 | Pydantic 用 Rust 寫的 AI 程式碼專用 Python 沙箱：無 FS／env／網路、只能呼叫宿主傳入函式，pool 取用 <1 ms（容器約 1500 ms），Pydantic AI Code Mode 底座，Python／JS／Rust 套件 | 2026-12-25 |
| [[anthropics-sandbox-runtime\|Sandbox Runtime（srt）]] | ⭐8,365 | Claude Code 背後的免容器 OS 沙箱：macOS Seatbelt／Linux bubblewrap＋seccomp／Windows WFP，檔案＋網路雙重隔離、proxy 網域白名單、強制保護 .bashrc／.git/hooks，可包 MCP Server | 2026-12-25 |
| [[twbs-bootstrap\|Bootstrap]] | ⭐175,397 | 最普及的 HTML／CSS／JS 前端框架：12 欄響應式 grid、現成元件、Sass 客製、RTL；v6 alpha 開發中；非 LLM | 2026-12-23 |
| [[vitejs-vite\|Vite]] | ⭐84,785 | 新世代前端建置工具：原生 ESM dev server＋極速 HMR、Rolldown 正式打包、通用 Plugin API；AI 生成前端專案常用底座，非 LLM | 2026-12-23 |
| [[deepseek-ai-3FS\|3FS]] | ⭐11,604 | DeepSeek AI 分散式檔案系統：SSD＋RDMA 解耦架構、CRAQ 強一致、FUSE／USRBIO；訓練 checkpoint＋推論 KVCache（300 節點 ~100 PiB），vnext 加 EC | 2026-12-22 |
| [[unitycatalog-unitycatalog\|Unity Catalog]] | ⭐4,020 | LF AI & Data 開源資料＋AI 治理目錄：Delta／Iceberg／Hudi、多引擎；Unity Ontology 以 MCP 提供受權限過濾的 Agent 業務脈絡 | 2026-12-19 |
| [[aquasecurity-trivy\|Trivy]] | ⭐40,487 | 開源安全掃描器：映像／FS／Git／K8s 的 CVE、IaC 錯誤設定、secrets、授權與 SBOM；非 LLM。 | 2026-12-17 |
| [[gofiber-fiber\|Fiber]] | ⭐40,688 | Express 風格 Go Web 框架，fasthttp＋Zero Allocation，內建 SSE／WebSocket／限流；非 LLM。 | 2026-12-17 |
| [[weave-os-router\|Weave Router]] | ⭐6,030 | Go 寫的 Agent 模型路由代理：HMM 分類器 <50ms 逐輪選模型，相容 Anthropic／OpenAI／Gemini API，一鍵接 Claude Code／Codex。 | 2026-12-12 |
| [[zed-industries-gpui\|GPUI]] | ⭐4,542 | Zed 團隊的 GPU 加速 Rust UI 框架，Metal／DX11／wgpu 直繪、類 Tailwind 樣式；非 LLM。 | 2026-12-11 |
| [[prettier-prettier\|Prettier]] | ⭐52,673 | 主觀式多語言程式碼格式化器，可作 Agent 編輯後的確定性格式步驟；非 LLM。 | 2026-12-09 |
| [[helm-helm\|Helm]] | ⭐30,730 | Kubernetes 套件管理器，Chart 模板化部署、升級與回滾；非 LLM。 | 2026-12-09 |
| [[goharbor-harbor\|Harbor]] | ⭐30,038 | CNCF 自架 OCI 映像倉庫，RBAC、弱點掃描、簽章與跨倉庫同步。 | 2026-12-09 |
| [[grafana-loki\|Grafana Loki]] | ⭐29,526 | 只索引 label 的日誌聚合系統，與 Prometheus 共用 label 模型；AGPL。 | 2026-12-09 |
| [[rancher-rancher\|Rancher]] | ⭐26,216 | 多叢集 Kubernetes 管理平台，集中認證、RBAC 與應用市集。 | 2026-12-09 |
| [[Infisical-infisical\|Infisical]] | ⭐31,359 | 開源 secrets／PKI／KMS／PAM 平台，Agent Vault 代理注入憑證防 prompt injection 外洩。 | 2026-12-05 |
| [[bitcoin-bitcoin\|Bitcoin Core]] | ⭐91,030 | 比特幣參考實作全節點，完整驗證區塊與交易；非 LLM 專用工具。 | 2026-12-05 |
| [[nginx-nginx\|NGINX]] | ⭐32,335 | 提供 Web、反向代理、負載平衡與快取的基礎設施，非 LLM 專用工具。 | 2026-11-20 |
| [[solidjs-solid\|Solid]] | ⭐36,584 | 以細粒度響應式更新真實 DOM 的宣告式 UI 函式庫。 | 2026-11-19 |
| [[appwrite-appwrite\|Appwrite]] | ⭐58,227 | 整合認證、資料庫、儲存與 MCP 的應用後端平台。 | 2026-11-19 |
| [[jquery-jquery\|jQuery]] | ⭐60,008 | 提供 DOM、事件與 AJAX 操作的 JavaScript 函式庫。 | 2026-11-19 |
| [[astral-sh-uv\|uv]] | ⭐92,220 | Rust 實作的 Python 套件、環境與專案管理工具。 | 2026-11-19 |
| [[getarcaneapp-arcane\|Arcane]] | ⭐8,731 | 以 Web UI 管理 Docker、Compose 與遠端主機的自架管理平台。 | 2026-11-17 |
| [[sveltejs-svelte\|Svelte]] | ⭐88,994 | 編譯式 Web UI 框架，作為 AI 應用前端的開發底座，而非 LLM 框架。 | 2026-11-17 |
| [[louislam-uptime-kuma\|Uptime Kuma]] | ⭐93,865 | 自架可用性監控、通知與狀態頁；非 LLM 評測。 | 2026-11-14 |
| [[tailscale-tailcat\|Tailcat]] | ⭐9,458 | WireGuard 加密通道、NAT 穿透與帶外連線資訊交換。 | 2026-11-14 |
| [[tokio-rs-topcoat\|Topcoat]] | ⭐6,817 | 實驗性 Rust 全端 Web 框架，SSR 與瀏覽器互動；非 LLM。 | 2026-11-11 |
| [[dsx-ai-factory-nvke\|NVIDIA Kubernetes Engine（NVKE）]] | ⭐854 | 自架 GPU Kubernetes 叢集管理平面，目前為不建議生產使用的 Preview。 | 2026-11-09 |
| [[tailwindlabs-tailwindcss\|Tailwind CSS]] | ⭐98,474 | Utility-first CSS、響應式與狀態 variants、靜態樣式建置；非 LLM | 2026-11-08 |
| [[astral-sh-ruff\|Ruff]] | ⭐50,979 | Rust 實作 Python lint／formatter、確定性程式品質檢查；非 Agent | 2026-11-08 |
| [[meta-astryx\|Astryx]] | ⭐14,532 | Meta React 19+ 設計系統、主題、元件、Agent-friendly CLI；Beta | 2026-11-08 |
| [[rails-rails\|Ruby on Rails]] | ⭐59,026 | 以 MVC 組織資料庫驅動 Web 應用的 Ruby 全端框架。 | 2026-11-07 |
| [[prometheus-prometheus\|Prometheus]] | ⭐67,183 | 以多維時間序列、PromQL 與 HTTP 拉取模型進行系統監控。 | 2026-11-07 |
| [[angular-angular\|Angular]] | ⭐101,361 | 以 TypeScript 為主的 Web 應用開發平台，提供元件、CLI 與完整工具生態。 | 2026-11-07 |
| [[react-react\|React]] | ⭐252,257 | 以宣告式元件建立 Web 與原生應用介面的 JavaScript 函式庫。 | 2026-11-07 |
| [[floci-io-floci\|Floci]] | ⭐28,783 | 本地 AWS 模擬器，為開發、測試與 CI 提供雲端服務相容端點。 | 2026-11-04 |
| [[hyprwm-Hyprland\|Hyprland]] | ⭐39,373 | 可高度客製的動態平鋪 Wayland compositor；屬桌面基礎設施而非 LLM 工具。 | 2026-11-02 |
| [[coollabsio-coolify\|Coolify]] | ⭐64,387 | 以 SSH 管理自有伺服器的開源 PaaS，部署應用、資料庫及服務。 | 2026-10-26 |
| [[php-php-src\|PHP Interpreter]] | ⭐41,564 | PHP 直譯器、原始碼建置、擴充與測試；非 LLM 框架 | 2026-10-24 |
| [[rust-lang-rust\|Rust]] | ⭐120,035 | 語言、編譯器、ownership、原生工具鏈；非 LLM | 2026-10-15 |
| [[nvm-sh-nvm\|nvm]] | ⭐95,456 | Node.js 版本管理、POSIX shell、專案環境；非 LLM | 2026-10-15 |
| [[ntdevlabs-tiny11builder\|Tiny11 Builder]] | ⭐20,230 | WinUI／C#、Windows ISO 製作、Core 風險與授權限制；非 LLM | 2026-10-15 |
| [[xtool-org-xtool\|xtool]] | ⭐9,380 | SwiftPM、跨平台 iOS 建置、簽署與真機部署；非 LLM 專案 | 2026-10-14 |
| [[lidge-jun-opencodex\|opencodex]] | ⭐17,270 | Coding Agent 本地模型代理、協議轉換、提供者路由與 dashboard | 2026-10-12 |
| [[flutter-flutter\|Flutter]] | ⭐179,524 | Dart 跨平台 UI SDK、widgets、hot reload、原生整合；非 LLM／Agent 框架 | 2026-10-11 |
| [[EpicGames-raddebugger\|RAD Debugger]] | ⭐7,861 | 原生圖形化除錯器、PDB→RDI、RAD Linker；Alpha，非 LLM | 2026-10-08 |
| [[M-Abozaid-esp32-c3-adblock\|esp32-c3-adblock]] | ⭐1,347 | ESP32-C3 DNS sinkhole、flash hashes、OTA 容量取捨；非 LLM | 2026-10-06 |
| [[caddyserver-caddy\|Caddy]] | ⭐76,567 | 以自動 HTTPS、Caddyfile 與動態設定提供自架服務的 HTTP 入口。 | 2026-10-05 |
| [[getsentry-sentry\|Sentry]] | ⭐45,032 | 錯誤監控、效能追蹤、Python OpenAI 整合；平台為 FSL 授權 | 2026-10-03 |
| [[Effect-TS-effect\|Effect]] | ⭐16,552 | TypeScript 工程底座、型別化錯誤、並行、AI providers、OpenTelemetry | 2026-10-03 |
| [[firebase-firebase-ios-sdk\|Firebase Apple SDK]] | ⭐6,767 | Apple SDK、Firebase AI Logic、Swift Package Manager | 2026-10-01 |
| [[rakyll-hey\|hey]] | ⭐20,477 | HTTP 負載測試、每 worker 限速、HTTP/2；非 LLM benchmark | 2026-09-30 |
| [[oblien-openship\|Openship]] | ⭐13,831 | 自架部署、CI/CD、OpenResty、CLI／MCP、主機權限邊界 | 2026-09-30 |
| [[NVIDIA-OpenShell\|NVIDIA OpenShell]] | ⭐10,615 | Agent 沙箱、執行期政策、憑證代理、政策變更驗證 | 2026-09-30 |
| [[vercel-labs-scriptc\|scriptc]] | ⭐5,402 | 將 TypeScript／JavaScript 編譯為原生與 WebAssembly 產物的實驗性編譯器。 | 2026-09-28 |
| [[microsoft-vscode\|Visual Studio Code / Code - OSS]] | ⭐193,074 | 編輯器、擴充模型、開發容器；原始碼與產品授權分離 | 2026-09-27 |
| [[llvm-llvm-project\|LLVM Project]] | ⭐40,750 | 編譯器、IR、Clang、LLD 與可重用工具鏈 | 2026-09-27 |
| [[actions-runner-images\|GitHub Actions Runner Images]] | ⭐13,300 | CI 虛擬機映像、預裝軟體、OS 標籤與版本漂移 | 2026-09-27 |
| [[derv82-wifit3\|wifit3]] | ⭐922 | 以使用者空間 USB mini-drivers 實作跨平台 Wi-Fi 授權稽核。 | 2026-09-26 |
| [[openbao-openbao\|OpenBao]] | ⭐7,731 | 以開放治理維護的 secrets、憑證與金鑰管理系統。 | 2026-09-26 |
| [[superdesigndev-treg\|Treg]] | ⭐2,222 | 工具 registry、憑證代理、MCP、按次計費；附加授權限制 | 2026-09-23 |
| [[cloudflare-quiche\|quiche]] | ⭐12,018 | Cloudflare 以 Rust 實作的 QUIC 與 HTTP/3 協定函式庫。 | 2026-09-20 |
| [[rustfs-rustfs\|RustFS]] | ⭐33,166 | Rust 分散式物件儲存、S3 相容、IAM、KMS、資料湖；非 RAG 引擎 | 2026-09-19 |
| [[cilium-cilium\|Cilium]] | ⭐25,266 | eBPF、Kubernetes 網路、安全與觀測；非 LLM | 2026-09-18 |
| [[coder-coder\|Coder]] | ⭐14,837 | Terraform 工作區、自架開發環境、控制平面 Coding Agent | 2026-09-18 |
| [[Lakr233-vphone-cli\|vphone-cli]] | ⭐13,343 | 虛擬 iPhone、視覺控制、AI E2E 研究；須注意主機防護放寬 | 2026-09-17 |
| [[Homebrew-BrewUI\|BrewUI]] | ⭐1,363 | Homebrew 官方 macOS GUI、SwiftUI、套件管理與環境診斷；非 LLM 工具 | 2026-09-16 |
| [[Swordfish90-cool-retro-term\|cool-retro-term]] | ⭐26,226 | Qt6／QML CRT 風格終端、Linux／macOS；非 LLM 工具 | 2026-09-14 |
| [[Flowseal-zapret-discord-youtube\|zapret-discord-youtube]] | ⭐33,209 | Windows zapret／WinDivert、連線策略與診斷；非 LLM、非 VPN | 2026-09-13 |
| [[fmtlib-fmt\|fmt]] | ⭐24.3k | C++ 格式化函式庫, 型別安全, 編譯期檢查, std::format/std::print, Dragonbox, Unicode, MIT | 2026-09-03 |
| [[vercel-labs-portless\|portless]] | ⭐11.8k | 具名本機 HTTPS URL, reverse proxy, HTTP/2, framework port injection, monorepo, git worktree, Tailscale/ngrok | 2026-09-03 |
| [[google-googletest\|GoogleTest]] | ⭐39.0k | C++ 測試框架, xUnit, GoogleMock, 自動測試探索, 參數化測試, death test, CMake, CI | 2026-08-28 |
| [[zedeus-nitter\|Nitter]] | ⭐13.9k | 隱私前端, Twitter/X, 無 JavaScript, 後端代理, RSS, Nim, Valkey, 自架, 已封存 | 2026-08-28 |
| [[actions-checkout\|actions/checkout]] | ⭐8.7k | GitHub Actions, CI/CD, Git checkout, sparse checkout, shallow clone, submodules, credential security | 2026-08-28 |
| [[tashfeenahmed-freellmapi\|FreeLLMAPI]] | ⭐19.8k | 免費 LLM 額度聚合 AI Gateway, 34 providers, 635 endpoints, OpenAI+Anthropic+Gemini+Ollama API, 智慧路由, 配額追蹤, 自動 failover, 加密金鑰, Coding Agent 設定器 | 2026-08-25 |
| [[dani-garcia-vaultwarden\|Vaultwarden]] | ⭐66.0k | Rust, Bitwarden Client API 相容, 自架密碼庫, Docker/Podman, 組織協作, MFA, HTTPS, 備份 | 2026-08-24 |
| [[basecamp-omarchy\|Omarchy]] | ⭐29.1k | Arch Linux, opinionated developer OS, 終端/Neovim/AI 工具, hotkeys, dotfiles, themes, 快照與安全手冊 | 2026-08-24 |
| [[Wei-Shaw-sub2api\|Sub2API]] | ⭐38.8k | 自架 AI Gateway, Claude/OpenAI/Gemini/Grok, 訂閱配額分發, 多帳號池, token 計費, 限流與支付, Docker, 上游 ToS 風險 | 2026-08-23 |
| [[protocolbuffers-protobuf\|Protocol Buffers]] | ⭐71.8k | schema-first 二進位序列化, `.proto`, protoc codegen, 跨語言資料契約, schema 演化, RPC/資料管線 | 2026-08-22 |
| [[amadeusprotocol-node\|Amadeus Protocol Node]] | ⭐4.6k | 實驗性區塊鏈節點, 本地 testnet, RPC API, WebAssembly 合約, Podman/Docker build, systemd 維運, Linux UDP 調校, validator 模式 | 2026-08-20 |
| [[ToolJet-ToolJet\|ToolJet]] | ⭐40k | 開源低代碼平台, AI 應用生成, 60+ 元件, 80+ 資料來源, 內建資料庫, AI Agent 建構器, 自架 Docker/K8s, AES-256-GCM, GitSync, 多人協作 | 2026-08-17 |
| [[mlflow-mlflow\|MLflow]] | ⭐27.5k | 開源 AI 工程平台, LLM Tracing (OpenTelemetry), 60+ 框架自動追蹤, 50+ 評估指標, Prompt 管理與優化, AI Gateway, 模型註冊表, 6000 萬月下載, MCP 整合 | 2026-08-16 |
| [[linear-linear\|Linear API]] | ⭐1.5k | 專案管理, GraphQL SDK, TypeScript, Codegen 插件, 匯入工具, Monorepo | 2026-08-09 |
| [[PostHog-posthog\|PostHog]] | ⭐35.8k | 開源產品分析+AI 觀測, self-driving mode, session replay, feature flags, A/B 實驗, MCP 整合, AI observability | 2026-07-17 |
| [[chenyme-grok2api\|Grok2API]] | ⭐5.8k | AI Gateway, Grok 專用, 多帳號池調度, OpenAI+Anthropic 雙協議, Go, 媒體生成 | 2026-07-15 |
| [[vercel-next.js\|Next.js]] | ⭐140706 | 全棧 React 框架, SSR/SSG/ISR, App Router, Server Components, SWC 編譯器, API Routes, Edge Runtime | 2026-07-11 |
| [[microsoft-TypeScript\|TypeScript]] | ⭐109776 | JavaScript 超集, 靜態型別, 漸進式型別, 型別推論, Compiler API | 2026-07-11 |
| [[oven-sh-bun\|Bun]] | ⭐94228 | 一體化 JS/TS 工具鏈, Rust 執行環境, JavaScriptCore, Node.js 替代, 套件管理, 測試框架, 打包器 | 2026-07-11 |
| [[hashicorp-terraform\|Terraform]] | ⭐49167 | 基礎設施即程式碼, HCL, 執行計畫, 資源圖譜, 多雲, Module 複用 | 2026-07-11 |
| [[grpc-grpc\|gRPC]] | ⭐45136 | 高效能 RPC 框架, HTTP/2, Protocol Buffers, 雙向串流, 10+ 語言, 跨平台 | 2026-07-11 |
| [[rommapp-romm\|RomM]] | ⭐10.2k | 自架 ROM 管理器, 400+ 平台, EmulatorJS 瀏覽器遊玩, IGDB 中繼資料, AGPL | 2026-07-05 |
| [[immich-app-immich\|Immich]] | ⭐105.6k | 自架照片/影片管理, Google Photos 替代, 人臉辨識, CLIP 搜尋, Flutter App, NestJS | 2026-07-05 |
| [[supabase-supabase\|Supabase]] | ⭐105480 | PostgreSQL 後端平台, pgvector, 向量搜尋, 認證, 即時訂閱, Edge Functions, Firebase 替代, 自架 | 2026-07-04 |
| [[logto-io-logto\|Logto]] | ⭐12672 | 認證基礎設施, OIDC, OAuth 2.1, SSO, RBAC, MCP, AI Agent 認證, 多租戶, 30+ SDK | 2026-06-30 |
| [[Kong-insomnia\|Insomnia]] | ⭐38681 | API Client, GraphQL/REST/gRPC, 開源, Apache-2.0 | 2026-06-19 |
| [[dotnet-aspnetcore\|ASP.NET Core]] | ⭐38097 | Web 框架, C#, 跨平台, 微軟開源, MIT | 2026-06-19 |
| [[FlowiseAI-Flowise\|Flowise]] | ⭐53659 | 視覺化 Agent 建構, LangChain, 低代碼, RAG | 2026-06-17 |
| [[langfuse-langfuse\|Langfuse]] | ⭐29216 | LLM 觀測, 評測, Prompt 管理, Playground, YC W23 | 2026-06-17 |
| [[n8n-io-n8n\|n8n]] | ⭐192675 | 工作流自動化, 400+ 整合, AI-Native, MCP, 自架 | 2026-06-16 |
| [[kenn-io-agentsview\|agentsview]] | ⭐2363 | Coding Agent 分析, Session 智慧, 成本追蹤, 本地優先 | 2026-06-14 |
| [[reconurge-flowsint\|Flowsint]] | ⭐4509 | OSINT, 圖譜調查, 情報平台, 網安 | 2026-06-03 |
| [[Crosstalk-Solutions-project-nomad\|Project N.O.M.A.D.]] | ⭐26965 | 離線知識伺服器, 自架 AI 平台, Ollama, RAG | 2026-05-30 |
| [[arthurpanhku-DocSentinel\|DocSentinel]] | ⭐88 | SSDLC, 安全評估, MCP, RAG | 2026-05-29 |
| [[iii-hq-iii\|iii]] | ⭐16876 | 工作流自動化, 後端平台, Agent 友善 | 2026-05-28 |
| [[DigitalPlatDev-FreeDomain\|FreeDomain]] | ⭐167376 | 免費域名, 自架, 開源 | 2026-05-27 |
| [[jellyfin-jellyfin\|Jellyfin]] | ⭐52381 | 媒體串流, 自架平台, 開源 | 2026-05-27 |
| [[Axorax-awesome-free-apps\|Awesome Free Apps]] | ⭐5268 | 免費軟體, 工具策展, 開源 | 2026-05-27 |
| [[blakeblackshear-frigate\|Frigate NVR]] | ⭐32846 | 邊緣AI, 電腦視覺, 自架NVR | 2026-05-26 |
| [[jo-inc-camofox-browser\|Camofox Browser]] | ⭐5829 | AI Agent, 瀏覽器自動化, 反偵測 | 2026-05-26 |
| [[trimstray-the-book-of-secret-knowledge\|The Book of Secret Knowledge]] | ⭐232835 | DevOps, 資安, 系統管理, 工具全集 | 2026-05-22 |
| [[rmyndharis-OpenWA\|OpenWA]] | ⭐4864 | WhatsApp, API Gateway, 工作流自動化 | 2026-05-22 |
| [[plausible-analytics\|Plausible Analytics]] | ⭐27669 | 隱私分析, 網站統計, GDPR 合規 | 2026-05-18 |
| [[CloakHQ-CloakBrowser\|CloakBrowser]] | ⭐28078 | 隱私, 瀏覽器, 反偵測 | 2026-05-18 |
| [[trycua-cua\|CUA]] | ⭐16887 | 沙箱, Computer-Use, 桌面操控 | 2026-05-18 |
| [[ruvnet-RuView\|RuView]] | ⭐'56007' | 嵌入式AI, WiFi感測, 電腦視覺 | 2026-05-15 |
| [[obscura\|Obscura]] | ⭐'11.1' | 隱私, Rust, 瀏覽器 | 2026-05-09 |
| [[cubesandbox\|CubeSandbox]] | ⭐'5.2' | 沙箱, Rust, 程式碼執行 | 2026-05-09 |
| [[fireworks-tech-graph\|Fireworks Tech Graph]] | ⭐'5.7' | Knowledge Graph, JavaScript | 2026-05-09 |
| [[openmythos\|OpenMythos]] | ⭐'12.3' | AI, 神話, Python | 2026-05-09 |
| [[codeburn\|CodeBurn]] | ⭐'5.9' | AI Skills, 程式碼優化 | 2026-05-09 |
| [[printing-press]] | ⭐1 | TypeScript Markdown 靜態網站產生器, CLI, 已封存 | 2026-05-09 |
| [[anthropics-claude-plugins-official]] | ⭐18,801 | AI Skills, MCP, Plugin 生態系 | 2026-05-08 |
| [[can1357-oh-my-pi]] | ⭐4,108 | Coding Agent CLI, LSP, 自主記憶 | 2026-05-08 |
| [[volcengine-OpenSandbox\|OpenSandbox]]（[[opensandbox\|別名]]） | ⭐10,400 | AI Agent, MCP, Context Database | 2026-05-05 |
| [[hermes-agent]] | ⭐154,414 | AI Agent, 學習閉環, 跨 session 記憶 | 2026-05-02 |
| [[openclaw\|OpenClaw]] | ⭐382625 | AI Agent, Skill, MCP, 自架助手框架 | 2026-05-02 |
| [[project-golem]] | ⭐630 | AI Agent, 記憶系統, MCP | 2026-05-02 |

---

_此頁由 daily-llm-trending 自動維護_
