---
title: AI Agent
slug: AI-Agent
created: 2026-06-01
updated: 2026-11-20
language: zh-TW
---

# AI Agent

> AI Agent 是能自主執行任務的 AI 系統，通常具備工具使用、記憶、規劃等能力。近年從單一 chatbot 走向多 agent 協作、長期運行的個人助理。

## 核心內容

AI Agent = LLM + 工具 + 記憶 + 規劃。不同於單純的聊天機器人，Agent 能夠自主規劃、使用工具、維持記憶、自我修正。Agent 架構從一問一答的 Chatbot，進化到能呼叫工具的 Tool-using 階段，再到具備規劃+工具+記憶的 Agent，如今更走向多 Agent 協作的模式。

Agent 的四大核心能力環環相扣：自主規劃讓 Agent 能拆解任務為多個步驟並按序或並行執行；工具使用讓 Agent 透過 MCP 等標準介面呼叫 API、執行程式碼、操作瀏覽器；記憶系統讓 Agent 跨 session 記住使用者偏好和長期知識；自我修正讓 Agent 偵測錯誤並調整策略。

AI 正在從「被問才回答」進化成「有身分、有流程、有記憶」的持續運作系統。Persona-first 設計讓 AI 有立場和一致性，Skill 標準化讓能力可跨框架共享，知識管理自動化讓人負責方向而 AI 負責整理，持久記憶讓跨 session 的長期記憶成為標配。Agent 自演化更讓技能自動結晶，越用越強。

## 關鍵要素

- **自主規劃**：拆解任務為多個步驟，按序或並行執行，不需要人工逐步指示
- **工具使用**：透過 MCP 等標準介面呼叫 API、執行程式碼、讀寫檔案、操作瀏覽器，從「只能說」變成「能做事」
- **記憶維持**：三層記憶——工作記憶（當前對話）、短期記憶（近期 session 摘要）、長期記憶（知識庫與偏好）
- **自我修正**：偵測錯誤、調整策略、重新嘗試，實現可靠的長期任務執行
- **技能系統**：透過結構化的 SKILL.md 格式定義在特定情境下該怎麼做，讓能力可版本控制和分享

## 各框架的做法

- **OpenAI Cookbook** → 官方 Agents SDK／Agents API 範例（SRE Bot、Slack Bot、資料分析師、沙箱部署與成本最佳化），偏教學參考而非框架。
  👉 詳見 [[openai-openai-cookbook\|OpenAI Cookbook]]

- **OpenWorker** → Andrew Ng 團隊的本機優先 AI 同事桌面 App 與 Harness SDK，內建核准階梯、稽核與沙箱。
  👉 詳見 [[andrewyng-openworker\|OpenWorker]]

- [[google-research-paper-orchestra]] — 將研究想法與實驗紀錄轉成 LaTeX 論文稿的多 Agent 寫作流程。

- [[kajisho5-ffmpeg-skill]] — 為 Coding Agent 提供本地 FFmpeg 編輯、機器可讀契約與產物驗證。

- [[google-labs-code-stitch-skills]] — 把 Google Stitch 的設計、前端建置與設計系統操作封裝成 Agent Skills。
- [[elementalsouls-Claude-BugHunter]] — 面向授權漏洞研究的 Claude Code 技能包，整合方法論、驗證與報告流程。
- [[NVIDIA-SkillEvaluator]] — NVIDIA 的分層技能評估框架，區分靜態品質、語意重疊與實際 Agent 成效。

- [[ag-ui-protocol-ag-ui]] — 標準化 Agent 與前端的事件、串流和狀態互動，不取代模型或工具權限。
- [[Tencent-LoopForge]] — 將 Coding Agent、腳本與人工閘門組成可追溯的軟體交付 SOP。

- [[backnotprop-plannotator]] — 以本地 Inbox 集中人類審閱與決策，再將批註送回 Agent session。

- [[QwenLM-qwen-code]] — 多協議 Coding Agent，整合工具、記憶、子 Agent 與多介面；daemon 權限需另外配置。

- **improve** → 讓強模型稽核並寫實作計畫，再委派較便宜模型執行的 Agent Skill。 詳見 [[shadcn-improve]]。

- **Codex Security** → OpenAI 的安全掃描 CLI 與 TypeScript SDK，串接發現、驗證及修補流程。 詳見 [[openai-codex-security]]。

- **GBrain** → 為既有 Agent 加入可溯源、可修正及跨客戶端共用的長期記憶，不要求取代 Agent 身分。詳見 [[garrytan-gbrain]]。
- **HA-MCP** → 將 Home Assistant 查詢與控制提供給 Agent；先驗證連線實例，再授權會影響實體設備的操作。詳見 [[homeassistant-ai-ha-mcp]]。

- [[google-deepmind-mujoco]] — 用於機器人、控制與機器學習研究的多關節接觸物理引擎；不是 LLM。
- [[NVIDIA-warp]] — NVIDIA Python GPU 可微分模擬框架，機器人／物理 AI 的模擬底層；不是 LLM。
- [[lusor-ai-lusor]] — 讓 Agent 操作真實 iPhone／Android App 的手機 Agent 平台，建在 Pi runtime 上。

- [[anthropics-claude-quickstarts]] — Anthropic 官方 Claude 應用起始專案，涵蓋桌面／瀏覽器操作、長任務與 Managed Agents。

- **billion-context（上下文配套）** → [[ranxianglei-billion-context]] 為長任務提供增量摘要、搜尋與還原，不是獨立 Agent，也不改變模型原生視窗上限。
- **Astryx（UI 工具配套）** → [[meta-astryx]] 以文件、型別與 CLI 統一人類／Agent 建立 React UI 的方式，不負責代理規劃與模型推論。

- **agent-browser** → 外部 Agent 透過瀏覽器 CLI 的 snapshot refs 逐步操作並驗證結果。詳見 [[vercel-labs-agent-browser]]。
- **Auto Ontology** → 為分析 Agent 提供企業語義定義、可回答性檢查及 SQL 溯源，不以生成草稿取代人工認證。詳見 [[NVIDIA-auto-ontology]]。

- **PR-Agent** → 社群維護的 AI PR 審查工具，以 CLI、Actions 或 webhook 整合開發流程。 詳見 [[The-PR-Agent-pr-agent]]。

- **agent-desktop** → 以 OS accessibility tree 與 snapshot refs 操作桌面應用的跨平台 CLI／C library。 詳見 [[vercel-labs-agent-desktop]]。

- **Orkas** → Commander 協調專家與外部 CLI，透過專案、待辦及排程推進工作；local-first 不代表模型請求不出網路。詳見 [[Orkas-AI-Orkas]]。

- **OpenBot（CopilotKit）** → AG-UI 接入與政策 gateway，預設使用者容器和選用 Bot 隔離需分清。見 [[CopilotKit-OpenBot]]。
- **OpenMausBot** → 本機 CLI Agent 搭配核准卡、雲端／Local VM／宿主操作；宿主權限不是 VM 隔離。見 [[milind-soni-OpenMausBot]]。

- Macro：團隊工作空間內的 Agent，以共享 Markdown 記憶與業務工具協作。 詳見 [[macro-inc-macro]]。

- **Postiz** → 將社群發布與分析提供給 Agent 使用；排程發布仍需明確授權。詳見 [[gitroomhq-postiz-app]]。
- **OpenBot** → 持久隊友、獨立工作區、佇列與通訊；預覽版不逐動作核准，工作區不等於安全沙箱。詳見 [[nightly-labs-openbot]]。

- **ThinkRail** → JetBrains 孵化的 pi Agent IDE，以 Git worktree 與 living specs 組織開發工作。 詳見 [[JetBrains-thinkrail]]。

- **Claude SEO** → 把技術 SEO、內容、結構化資料與 AI 搜尋稽核封裝成 Claude Code 插件。 詳見 [[AgriciDaniel-claude-seo]]。

- **Agent Toolkit for AWS** → AWS 官方提供的 MCP、Skills 與插件組合，讓既有 Coding Agent 操作 AWS。 詳見 [[aws-agent-toolkit-for-aws]]。

- **Cindy** → 整合 Claude Code／Codex、多模型與工具的桌面及行動 Agent 客戶端。 詳見 [[makecindy-cindy]]。

- **Microduck** → 以 Rust daemons 執行強化學習動作策略的小型雙足機器人系統，非 LLM Agent。 詳見 [[pollen-robotics-microduck]]。

- **Gemini CLI** → Google 開源終端 Coding Agent；須注意官方已公告部分使用者轉向 Antigravity CLI。 詳見 [[google-gemini-gemini-cli]]。

- **freehire（求職應用）** → 將聊天、瀏覽、履歷調整與面試練習整合為領域內 Agent；README 明示不提供 shell、不自行產生憑證。詳見 [[strelov1-freehire]]。

- **AAS Core（技能控制平面）** → 宿主 Agent 負責選擇技能，Core 不替候選排名，也不取代 Agent runtime。詳見 [[sickn33-antigravity-awesome-skills]]。

- **iFixAi（外部稽核）** → 用 fixture、實際 Agent adapter 與獨立 judge 評估業務政策和工具權限；證據不足不等於通過。詳見 [[ifixai-ai-iFixAi]]。

- **SwiftUI Pro（領域技能）** → 為既有 Coding Agent 提供 SwiftUI 審查知識，而非獨立 Agent runtime；宿主權限與驗收流程仍須管理。詳見 [[twostraws-SwiftUI-Agent-Skill]]。

- **REA** → 提供 Agent 調查二進位與應用的工具層；Agent 需以證據驗證假設，不能把反編譯結果當成原始碼還原。詳見 [[morluto-rea]]。

- **Cloudflare OS** → 以 Code Mode 操作獨立 Gadgets，Gatekeepers 控制資源權限並將模擬結果與實際副作用核准分離。詳見 [[cloudflare-cloudflare-os]]。

- **MCP 參考 Servers** → 提供工具與資料能力，仍需搭配 Agent／MCP client，並非完整 Agent runtime。見 [[modelcontextprotocol-servers]]。

- **DSPy** → 用 ReAct 與模組組合 Agent loop，並以任務資料和評分函式改善提示詞。
  👉 詳見 [[stanfordnlp-dspy]]


- **NVIDIA OpenShell（執行環境）** → 為現有 Agent 提供沙箱、政策與憑證邊界，不是模型或聊天框架；見 [[NVIDIA-OpenShell]]。

- **OpenRig** → 以 YAML 拓樸、穩定角色與 tmux 管理 Claude Code／Codex 團隊的多 Agent Harness。 詳見 [[mvschwarz-openrig]]。

- **Code - OSS／VS Code** → 可擴充的編輯器工作環境；Agent 擴充、模型及工具權限仍須個別設定，不是安裝編輯器就具備所有代理能力。詳見 [[microsoft-vscode]]。

- **StarNet** → 以太空站映射真實 runtime、能力邊界和多 Agent 交接的 local-first Harness。 詳見 [[androoAGI-starnet]]。

- **Hindsight** → 以 retain／recall／reflect 串起事實擷取、混合召回與記憶推理；「學習」指記憶整合，不等同模型權重更新。詳見 [[vectorize-io-hindsight]]。

- **Strands Harness SDK** → 程序內 Agent loop 與預組裝 Harness，支援模型切換、hooks、執行限制及觀測。詳見 [[strands-agents-harness-sdk]]。
- **PanWatch** → 將 TradingAgents 投研流程整合到持倉監控、排程及 IM 通知；不代表投資績效保證。詳見 [[TNT-Likely-PanWatch]]。

- **Univer** → 提供 Agent 可操作的 Office 文件模型與人類編輯介面；協作與草稿審核依套件授權而定。詳見 [[dream-num-univer]]。
- **AX** → 以 Task／Workspace／Gateway／Model 宣告式編排叢集任務，沙箱依賴 Agent Substrate。詳見 [[google-ax]]。
- **Treg** → 工具目錄與憑證代理，集中管理工具存取及計量；不是模型 runtime。詳見 [[superdesigndev-treg]]。

- **Agent-Native**：讓 Agent 與 UI 共用 actions、資料及應用狀態的 TypeScript 框架。 → [[BuilderIO-agent-native]]

- **Coder** → 控制平面執行原生 Coding Agent，並以模板管理開發工作區。詳見 [[coder-coder]]。
- **BrowserSkill** → 為宿主 Agent 提供已登入瀏覽器工具；不是獨立推理 runtime。詳見 [[Tencent-BrowserSkill]]。
- **Octop** → 多使用者、多 Agent 助理平台；AgentTeams 自主協調仍列於 roadmap。詳見 [[TencentCloud-Octop]]。

- **Cline** → 同一引擎提供 IDE、CLI、桌面與 SDK 入口，以 Plan/Act 和核准串起開發流程。詳見 [[cline-cline]]。

- **LibreChat** → 自架多模型聊天與 Agent 平台，整合 MCP、Skills、子 Agent 及角色權限；attached workspaces 仍為高度實驗性。詳見 [[danny-avila-LibreChat]]。
- **Atlas** → 將 Agent session 連回 Git commit checkpoint，以本地索引共享不同 Agent 的上下文。詳見 [[pacifio-atlas]]。
- **OpenResearch** → 以獨立 session、worktree 與 Git 實驗樹，串接研究假說、執行結果與證據；流程自動化不保證科學結論正確。詳見 [[alphaXiv-OpenResearch]]。

- **oh-my-hermes** → 在 Hermes 宿主上加入模型路由、平行工作單位、證據驗證狀態與需審核的獨立記憶。
  👉 詳見 [[rlaope-oh-my-hermes]]

- **DeskcommCRM** → 每租戶 RAG 與 Skills 驅動 WhatsApp 銷售流程，配合人工交接、預算上限與人工審核改善提案。
  👉 詳見 [[melgarafael-DeskcommCRM]]

- **Worktrunk** → 讓平行 Agent 使用不同 Git worktree，降低檔案互相覆蓋；工作目錄分離不等於安全沙箱。
  👉 詳見 [[max-sixty-worktrunk]]
- **Claude-Red** → 給宿主 Agent 注入資安領域方法，執行範圍、工具審批與證據驗證仍由宿主和使用者負責。
  👉 詳見 [[SnailSploit-Claude-Red]]

- **MathModelAgent** → 把數學建模、計算與論文驗收封裝成既有 Harness 可執行的 Skills；文件中的舊版功能存在未完成項目。
  👉 詳見 [[jihe520-MathModelAgent]]
- **Hyperresearch** → 以分階段研究、多角色批評、引用審核與持久 vault 實作研究 Agent。
  👉 詳見 [[jordan-gibbs-hyperresearch]]

- **OpenMAIC** → 以 AI 老師／同學、多場景教材與可恢復課程 Agent 實作互動教學。
  👉 詳見 [[THU-MAIC-OpenMAIC]]

- **TeamAI CLI** → 用團隊 Git repo 分發既有 Agent 的 Skills、規則與知識，不取代執行引擎。
  👉 詳見 [[Tencent-teamai-cli]]
- **PI-Desktop** → Electron 桌面與 Rust Host 承載 pi runtime，以 Plan／Goal 與權限層管理實作。
  👉 詳見 [[vastsa-PI-Desktop]]

- **i-have-adhd** → 調整 Coding Agent 的回覆呈現，不是另一個 Agent 執行框架。
  👉 詳見 [[ayghri-i-have-adhd]]
- **Escrcpy** → Android 控制工作台整合 MCP Copilot；部分進階功能屬於私有付費擴充。
  👉 詳見 [[viarotel-org-escrcpy]]

- **Lightpanda** → 原生瀏覽器 Agent 將探索成果匯出 PandaScript，後續腳本重播不需模型
  👉 詳見 [[lightpanda-io-browser]]
- **Pascal Editor** → 透過 MCP 將結構化建築場景提供給 AI 主機操作，是領域工具而非通用 Agent 框架
  👉 詳見 [[pascalorg-editor]]

- **Understand Anything** → 程式碼與知識庫互動圖譜、Domain View、Tree-sitter＋LLM、增量更新與獨立 viewer
  👉 詳見 [[Understand-Anything]]

- **OpenWhispr** → 語音指令連接本地或雲端模型，整合聽寫、筆記及會議流程
  👉 詳見 [[OpenWhispr-openwhispr]]
- **AutoHedge** → Director、Quant、Risk、Execution 分工處理 Solana 交易；具風控角色不代表保證獲利
  👉 詳見 [[The-Swarm-Corporation-AutoHedge]]
- **Open Science** → 科學研究工作台，以 runtime、資料連接器、Python／R 及成果溯源組成研究流程
  👉 詳見 [[aipoch-open-science]]

- **DeepSeek Harness** → 以可替換的 Cordis 插件組裝 Agent Loop、工具流水線、事件 Session、Web 與 Headless 執行形態
  👉 詳見 [[deepseek-ai-deepseek-harness|DeepSeek Harness]]
- **OpenAI Codex CLI** → OpenAI 官方本機 Coding Agent，以工具、沙箱、AGENTS.md 與驗證迴圈完成程式開發任務
  👉 詳見 [[openai-codex]]
- **LangChain** → LLM 應用開發框架，100+ 整合，最廣泛使用的 Agent 開發工具鏈
  👉 詳見 [[LangChain]]
- **CrewAI** → 多 Agent 角色扮演協作框架，擅長多 Agent 團隊分工
  👉 詳見 [[CrewAI]]
- **AutoGen** → 微軟多 Agent 框架，AgentChat + MCP 整合
  👉 詳見 [[microsoft-autogen|AutoGen]]
- **OpenHands** → Coding Agent 控制中心，ACP 協議，多後端自動化工作流
  👉 詳見 [[OpenHands-OpenHands|OpenHands]]
- **Goose** → 通用 AI Agent，MCP + ACP，Rust 實現
  👉 詳見 [[aaif-goose-goose|Goose]]
- **hermes-agent** → 自我改進 Agent，學習閉環 + 跨 session 記憶
  👉 詳見 [[hermes-agent]]
- **GenericAgent** → 自演化 Agent，技能自動結晶，越用越強
  👉 詳見 [[lsdefine-GenericAgent]]
- **ai-memory** → 為多種 Coding Agent harness 提供 lifecycle capture、持久 wiki 與跨 session handoff
  👉 詳見 [[akitaonrails-ai-memory|ai-memory]]
- **GenLayer Project Boilerplate** → 以 lint、Direct Mode 與整合測試，讓 Coding Agent 能快速迭代具 LLM 能力的 intelligent contract
  👉 詳見 [[genlayerlabs-genlayer-project-boilerplate|GenLayer Project Boilerplate]]
- **Agent Substrate** → 以 actor/worker multiplexing、快照與亞秒級恢復承載大規模 stateful Agent
  👉 詳見 [[agent-substrate-substrate|Agent Substrate]]
- **Apache Maka** → Local-first Agent workspace，以 Runtime Event Log、單一 Runtime Host、recovery 與 eval 統一桌面、TUI、CLI
  👉 詳見 [[apache-maka|Apache Maka]]
- **SwarmForge** → 以 tmux、獨立 git worktree、角色管線、憲法與 handoff mail 編排多個 Coding Agent
  👉 詳見 [[unclebob-swarm-forge|SwarmForge]]
- **StateM** → 將長任務的階段、歷史與驗證 gate 外部化為 Agent 可操作的 YAML 狀態機
  👉 詳見 [[henryqin1997-statem|StateM]]
- **PraisonAI** → 可完全離線的 Python 多 Agent 框架，以 Prompt／Context／Harness／Loop／Graph 五層堆疊組織 API，附 Bot、Coding Agent、MCP 與微調套件
  👉 詳見 [[MervinPraison-PraisonAI]]
- **Agent WeChat** → 把個人微信做成 Agent 通道：Rust daemon＋CLI／API＋OpenClaw 外掛 21 個 `wechat_*` 工具
  👉 詳見 [[thisnick-agent-wechat|Agent WeChat]]

## 相關概念

- [[Tracer-Cloud-opensre]] — 以工具呼叫調查 CI/CD 失敗原因並提出可審查修補的 Agent。

- [[public-apis-public-apis]] — 社群維護的公開 API 目錄，供應用與 Agent 工具整合時尋找資料來源。


- [[MCP]] — Agent 使用工具的標準介面
- [[AI-Skills]] — Agent 的結構化操作手冊
- [[Context-Database]] — Agent 的記憶基礎設施
- [[LLM]] — Agent 的大腦，基礎推理引擎
- [[agent-persona]] — 用 Persona 定義 AI 是誰
- [[harness-engineering]] — 系統化駕馭 Agent 的方法論
- [[self-correction]] — Agent 自我修正的三條路徑
- [[llm-knowledge-base]] — 如何管理 Agent 的知識
- [[cloudflare-computer]] — 給 Agent 一台虛擬電腦，Durable Object 虛擬 FS + 可插拔執行層
- [[huangruiteng-loopx]] — Agent 迴圈工程控制平面，長時間運行的狀態管理
- [[PrimeIntellect-ai-prime-agent]] — 自我進化 RLM Agent，持久 IPython + Continual Harness + 內建子 Agent
- [[akitaonrails-ai-memory|ai-memory]] — 將 Agent 的短期 session 觀察固化成可查詢的長期專案記憶
- [[genlayerlabs-genlayer-project-boilerplate|GenLayer Project Boilerplate]] — 為 Agent 開發提供可 mock LLM/Web 的快速合約驗證迴圈
- [[chaitanyagiri-munder-difflin|Munder Difflin]] — 把多種終端 Coding Agent 組成本地協作團隊，加入 supervisor、mailbox、記憶與人類審批
- [[apache-maka|Apache Maka]] — 將 Agent 的執行事實、上下文 projection、權限與恢復整合在本地 runtime
- [[WenyuChiou-awesome-agentic-ai-zh|awesome-agentic-ai-zh]] — 從 LLM／Prompt 到 Agent Loop、Graph、Memory、Harness、Eval 與 production 的中文學習路線
- [[unclebob-swarm-forge|SwarmForge]] — 以隔離 worktree、工程角色與結構化交接管理多 Agent 軟體開發
- [[henryqin1997-statem|StateM]] — 以 checked transition 和 durable state 提升 Agent 長任務可靠度
- [[radixark-miles\|Miles]] — 透過 Agent 環境連接器與可驗證 rollout 訓練 coding、computer-use 等多輪 Agent

- [[zed-industries-zed]] — 以 Rust 打造的多人協作編輯器，整合原生 Agent、ACP 外部 Agent 與終端工作流程。
- [[langbot-app-LangBot]] — 多平台 IM Agent 機器人平台，Discord／Telegram／微信等一套程式碼部署，含工作流與 MCP。
- [[ethanplusai-sellbird]] — 跑在 Claude／Codex 訂閱上的外展業務 Agent，預設每封信人工核准。

## 來源
- 知識庫內 Agent 相關原始資料與專案頁面