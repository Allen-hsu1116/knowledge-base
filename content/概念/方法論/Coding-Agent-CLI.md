---
title: Coding Agent CLI
slug: Coding-Agent-CLI
created: 2025-06-07
updated: 2026-12-27
language: zh-TW
---

# Coding Agent CLI

> 以終端機為主要介面的 AI 程式開發助手，從單一 chatbot 走向多模型、多工具、多 Agent 的整合開發環境。

## 核心內容

Coding Agent CLI 讓開發者在終端機中直接使用 AI 完成程式開發任務。不同於 IDE 內嵌的 AI（如 GitHub Copilot），CLI 模式更貼近開發者的日常工作流——命令列、腳本、自動化。開發者不需要切換到另一個應用，AI 就在已經習慣的終端機環境中運作。

現代 Coding Agent CLI 已經從簡單的程式碼生成工具，進化成整合多模型切換、Agent Routing、MCP 工具連接、Skills 系統、串流輸出和斜線指令的完整開發環境。同一個 CLI 可以在 OpenAI、Gemini、Anthropic、Ollama 之間切換，根據任務複雜度選擇最適合的模型。

CLI 模式的核心優勢在於可組合性和自動化。透過 Agent Routing，簡單任務（如程式碼探索）路由到快模型、複雜任務（如架構規劃）路由到強模型、精準任務（如程式碼修復）路由到精準模型，優化成本和品質。同時，CLI 可以被腳本呼叫、被 CI/CD 管線觸發，實現自動化的程式碼審查和測試生成。

## 關鍵要素

- **多模型切換** — 同一個 CLI 支援多個 LLM Provider，按任務複雜度選擇模型
- **Agent Routing** — Explore 用快模型、Plan 用強模型、Execute 用精準模型，優化成本
- **MCP 整合** — 透過 MCP 連接外部工具、API 和資料源，擴展 CLI 能力邊界
- **Skills 系統** — SKILL.md 格式定義結構化操作手冊，讓 Agent 按規範執行特定任務
- **串流輸出** — 即時串流回應，不需等待完成，提升開發體驗
- **斜線指令** — `/review`、`/test`、`/deploy` 等快捷指令，一鍵觸發常見操作

## 各框架的做法

- **Solid** → 以細粒度響應式更新真實 DOM 的宣告式 UI 函式庫。 詳見 [[solidjs-solid]]。

- **jQuery** → 提供 DOM、事件與 AJAX 操作的 JavaScript 函式庫。 詳見 [[jquery-jquery]]。

- **uv** → Rust 實作的 Python 套件、環境與專案管理工具。 詳見 [[astral-sh-uv]]。

- [[sveltejs-svelte]] — 編譯式 Web UI 框架，作為 AI 應用前端的開發底座，而非 LLM 框架。

- [[Tencent-LoopForge]] — 編排 Codex、Claude Code、CodeBuddy 等既有 CLI，補上角色、檢查與核准；Local 版將內建工作流帶入助理。

- [[backnotprop-plannotator]] — 審閱計畫、文件與程式差異，作為 Coding Agent 的人類回饋層。

- [[QwenLM-qwen-code]] — 終端、IDE、SDK 與實驗性 daemon 共用開發工作流，源自 Gemini CLI 後獨立演進。

- **Modern Web Guidance（Source）** → 把現代 Web API、相容性及實務指引送入 Coding Agent 的技能來源專案。 詳見 [[GoogleChrome-modern-web-guidance-src]]。

- **improve** → 讓強模型稽核並寫實作計畫，再委派較便宜模型執行的 Agent Skill。 詳見 [[shadcn-improve]]。

- **Codex Security** → OpenAI 的安全掃描 CLI 與 TypeScript SDK，串接發現、驗證及修補流程。 詳見 [[openai-codex-security]]。

- **前端樣式與設計系統** → [[tailwindlabs-tailwindcss]] 提供 utility classes；[[meta-astryx]] 提供 React 元件、主題與人類／Agent 共用 CLI。兩者可搭配，並非模型或自主 Agent。
- **Ruff（確定性驗證）** → [[astral-sh-ruff]] 執行 Python lint 與格式檢查；可作為生成程式碼回饋，但不能取代測試與型別檢查。
- **billion-context（上下文配套）** → [[ranxianglei-billion-context]] 用增量摘要及還原延續會話；launcher 與插件的流量接入範圍依宿主而異。

- **PR-Agent** → 社群維護的 AI PR 審查工具，以 CLI、Actions 或 webhook 整合開發流程。 詳見 [[The-PR-Agent-pr-agent]]。

- [[spotify-portal-ai-plugins]] — 把 Spotify Portal 的目錄查詢、服務摘要與受控操作接入 Coding Agent。

- **Vorssaint（觀測配套）** → macOS 面板顯示 Claude、Codex、OpenCode 與 Copilot 狀態及用量；不取代 CLI Agent，估算值亦非帳單。詳見 [[vorssaint-vorssaint-utils]]。

- **ThinkRail** → JetBrains 孵化的 pi Agent IDE，以 Git worktree 與 living specs 組織開發工作。 詳見 [[JetBrains-thinkrail]]。

- **Gemini CLI** → Google 開源終端 Coding Agent；須注意官方已公告部分使用者轉向 Antigravity CLI。 詳見 [[google-gemini-gemini-cli]]。

- **PHP（外部語言環境）** → 提供直譯器、擴充與原始碼測試；不是 Agent，生成應用仍需獨立驗證。詳見 [[php-php-src]]。

- **Rust（外部工具鏈）** → 提供原生編譯與建置基礎，不是 Agent；應固定工具鏈並驗證生成程式。詳見 [[rust-lang-rust]]。
- **nvm（環境管理）** → 管理 Node.js 版本；cron／CI 要明確載入 shell 環境，不代表具備 Agent 功能。詳見 [[nvm-sh-nvm]]。

- **xtool（外部建置工具）** → 用 SwiftPM 建置、簽署及安裝 iOS App；不是 Agent，也未確認官方 MCP 整合。詳見 [[xtool-org-xtool]]。

- **opencodex** → 保留 Codex、Claude Code 等工具工作流，在代理層替換模型接入；工具呼叫與串流相容性仍需逐項驗證。詳見 [[lidge-jun-opencodex]]。

- **SwiftUI Pro（領域技能）** → Claude Code 可用 `/swiftui-pro`、Codex 可用 `$swiftui-pro` 啟動局部審查；不取代宿主或 Xcode。詳見 [[twostraws-SwiftUI-Agent-Skill]]。

- **RAD Debugger（外部驗證工具）** → 可由開發者用於原生程式的人工除錯；不是 Coding Agent，未確認官方 Agent／MCP 整合。詳見 [[EpicGames-raddebugger]]。

- **pstack（多 Harness 移植版）** → 將 Lauren Tan 的 pstack 工作流移植到 Claude Code、Codex、Pi 等 Coding Agent。 詳見 [[michael-denyer-pstack-claude]]。

- **e2e（TesterArmy）** → 結合自然語言 Agent 操作、明確斷言與動作重播的 Web／行動端測試框架。 詳見 [[tester-army-e2e]]。

- **Madeira** → 在未越獄 iPhone 上結合 Wine、FEX 與 DXMT 執行 Windows 遊戲的研究專案。 詳見 [[willfaust-Madeira]]。

- **OpenRig** → 以 YAML 拓樸、穩定角色與 tmux 管理 Claude Code／Codex 團隊的多 Agent Harness。 詳見 [[mvschwarz-openrig]]。

- **scriptc** → 將 TypeScript／JavaScript 編譯為原生與 WebAssembly 產物的實驗性編譯器。 詳見 [[vercel-labs-scriptc]]。

- **Code - OSS／VS Code** → 編輯器與擴充宿主，可配合 Coding Agent；MIT 原始碼與 Microsoft 發行版授權須分辨。詳見 [[microsoft-vscode]]。
- **LLVM Project** → Agent 可使用的原生編譯工具鏈，與生成程式碼的模型／CLI 本身不同。詳見 [[llvm-llvm-project]]。
- **Runner Images** → 核對 CI 映像及預裝工具；固定 OS 標籤仍需另外管理依賴版本。詳見 [[actions-runner-images]]。

- **Codex-X** → 以桌面介面管理 Codex Provider、提示詞與會話，不取代底層 CLI 執行引擎。 詳見 [[yynxxxxx-Codex-X]]。

- **CS146S Modern Software Developer Assignments**：Stanford CS146S 的實作作業庫，練習 prompting 與 Agent 輔助軟體開發。 → [[mihail911-modern-software-dev-assignments]]

- **Coder** → 提供 Coding Agent 的受管工作區及原生控制平面迴圈，不只是另一個 CLI。詳見 [[coder-coder]]。

- **Cline** → CLI 支援互動、headless、多 Agent 與排程；與 IDE 共用核心但需分別確認入口的開源範圍。詳見 [[cline-cline]]。

- **Atlas** → 用 ACP 整合 Claude Code、Codex 等 Agent，將 session、工具活動與 Git commit 連結；原生 Agent 使用 Codex engine hard fork。詳見 [[pacifio-atlas]]。
- **OpenResearch** → 把既有 Coding Agent 接進文獻、假說與實驗工作流，以 commit snapshot 追蹤 runs；worktree 隔離不是安全沙箱。詳見 [[alphaXiv-OpenResearch]]。

- **Worktrunk** → 以分支名稱操作 Git worktree，結合狀態總覽、Agent 啟動和 hooks；管理平行工作目錄而非取代 Coding Agent。
  👉 詳見 [[max-sixty-worktrunk]]

- **TeamAI CLI** → 跨 Coding Agent 同步團隊資源，功能需依各工具支援矩陣判讀。
  👉 詳見 [[Tencent-teamai-cli]]
- **PI-Desktop** → 將 coding 工作流放入獨立桌面，並支援匯入部分 CLI 的本機 sessions。
  👉 詳見 [[vastsa-PI-Desktop]]

- **Understand Anything** → 程式碼與知識庫互動圖譜、Domain View、Tree-sitter＋LLM、增量更新與獨立 viewer
  👉 詳見 [[Understand-Anything]]

- **Magnitude** → 讓 Codex、Claude Code、OpenCode、Hermes、OpenClaw 等既有 Agent 透過硬體感知 onboarding 改用本地模型
  👉 詳見 [[magnitudedev-magnitude\|Magnitude]]
- **FreeLLMAPI** → 提供 Claude Code、Codex、Aider、OpenCode 等工具的設定產生器，將多家免費 LLM 額度收斂成單一端點
  👉 詳見 [[tashfeenahmed-freellmapi\|FreeLLMAPI]]
- **Claude Plugins Community** → 以 Claude Code marketplace CLI 發佈通過審核的社群插件
  👉 詳見 [[anthropics-claude-plugins-community\|Claude Plugins Community]]
- **DeepSeek Harness** → DeepSeek AI 的插件化 Agent Harness，提供 Web 與 Headless runner，並能替換模型、工具、Loop、持久化與沙箱層
  👉 詳見 [[deepseek-ai-deepseek-harness\|DeepSeek Harness]]
- **OpenAI Codex CLI** → OpenAI 官方 Rust Coding Agent，支援 AGENTS.md、Skills、MCP、沙箱、IDE 與非互動自動化
  👉 詳見 [[openai-codex]]
- **Claude Code** → Anthropic 官方 CLI，Git 工作流深度整合，Skills 支援
  👉 詳見 [[anthropics-claude-code]]
- **OpenCode** → 開源 Coding Agent CLI，子 Agent + 工作樹平行執行
  👉 詳見 [[anomalyco-opencode]]
- **OpenHands** → Coding Agent 控制中心，ACP 協議 + 多後端 + 自動化工作流
  👉 詳見 [[OpenHands-OpenHands]]
- **cmux** → 終端機 AI Agent，支援多 session 和通知系統
  👉 詳見 [[manaflow-ai-cmux]]
- **Pi Agent Harness** → Coding Agent CLI + Agent Skills + Agent Runtime
  👉 詳見 [[earendil-works-pi]]
- **OpenClaude** → 開源多模型 CLI，支援 200+ 模型 + MCP + Skills + Agent Routing
  👉 詳見 [[Gitlawb-openclaude]]
- **ai-memory** → 以 hooks、MCP 與 managed workstreams 讓 Claude Code、Codex、OpenCode 等 CLI 共用長期記憶和 handoff
  👉 詳見 [[akitaonrails-ai-memory\|ai-memory]]
- **Sub2API** → 讓 Claude Code、Codex、Gemini CLI 改用自架 Gateway 的 Base URL 與平台 API Key；須先確認上游服務條款
  👉 詳見 [[Wei-Shaw-sub2api\|Sub2API]]
- **Awesome Agent Skills** → 為 Claude Code、Codex、Gemini CLI、Cursor 與 OpenCode 提供跨來源 Skill 導覽
  👉 詳見 [[VoltAgent-awesome-agent-skills\|Awesome Agent Skills]]
- **Omarchy** → 把 Coding Agent 放進整套 Arch Linux 開發者桌面、終端與編輯器工作流
  👉 詳見 [[basecamp-omarchy\|Omarchy]]

- **Modern Go Guidelines** → 以跨 Junie、Claude Code、Codex、Cursor 的版本感知 Skill 修正 Agent 過時 Go 寫法
  👉 詳見 [[JetBrains-go-modern-guidelines]]
- **actions/checkout** → 在 GitHub Actions 中為 Coding Agent 或測試 job 提供受控的 repository checkout
  👉 詳見 [[actions-checkout]]
- **GoogleTest** → 為 C++ Coding Agent 修改提供可執行的單元測試與 Mock 驗證門
  👉 詳見 [[google-googletest]]

- **portless** → 為平行 Agent 與 git worktree 提供不衝突、可預測的本機 HTTPS URL
  👉 詳見 [[vercel-labs-portless\|portless]]
- **Passenger** → 開源 C#／.NET IDE，讓 Claude Code／Codex 透過 MCP 建置、下中斷點、Hot Reload、profiling 並實際操作建出的 app
  👉 詳見 [[Zaneris-passenger\|Passenger]]
- **dsh-TUI** → DeepSeek Harness 社群終端 UI：一個 Ink TUI 以 `/kernel` 切換 DSH／Claude／Codex 與 ACP Agent（OpenCode、Gemini、Qwen），唯讀匯入各家歷史
  👉 詳見 [[ccch1mneyyy-dsh-TUI\|dsh-TUI]]
- **Agent Sprite Forge** → 沒 API key 時改走已登入的 Codex／Antigravity／Grok CLI 訂閱額度生成遊戲美術
  👉 詳見 [[0x0funky-agent-sprite-forge\|Agent Sprite Forge]]
- **Claude Code Action** → Anthropic 官方 GitHub Action，在 PR／Issue 以 @claude、指派、標籤或排程 prompt 觸發 Claude Code，跑在自家 runner
  👉 詳見 [[anthropics-claude-code-action\|Claude Code Action]]
- **Pi Web** → pi coding agent 的本地瀏覽器前端，共用 CLI 的 session 與設定，支援分支、跨對話引用與 Git diff
  👉 詳見 [[agegr-pi-web\|Pi Web]]

## 相關概念

- [[Tracer-Cloud-opensre]] — 以工具呼叫調查 CI/CD 失敗原因並提出可審查修補的 Agent。
- [[mjmirza-app-store-compliance]] — 將行動應用上架規範整理為 playbook、掃描 guard 與 Coding Agent hooks。

- [[AI-Agent]] — Coding Agent CLI 是 Agent 在開發領域的實作
- [[MCP]] — MCP 定義 CLI 如何連接外部工具
- [[AI-Skills]] — Skills 定義 CLI 在特定情境下的行為
- [[ogulcancelik-herdr\|herdr]] — 終端機 Agent 多工器，管理多個 Coding Agent CLI
- [[AI-Skills]] — CLAUDE.md 是 Agent 行為規範的核心載體
- [[harness-engineering]] — CLI 的配置和規則是 Harness Engineering 的實作
- [[Coding-Agent-CLI]] — 工具包為 CLI 提供搜尋和導航能力
- [[openinterpreter-openinterpreter\|Open Interpreter]] — 低成本模型 Coding Agent，多 Harness 模擬
- [[Dicklesworthstone-destructive_command_guard\|dcg]] — AI Coding Agent 命令安全守衛
- [[MoonshotAI-kimi-cli\|Kimi CLI]] — Moonshot AI 終端 AI Agent，Shell 模式 + ACP + MCP
- [[cloudflare-computer]] — Agent 虛擬電腦，為 Coding Agent 提供隔離執行環境
- [[huangruiteng-loopx]] — Agent 迴圈工程控制平面，管理 Coding Agent 的長時間運行狀態
- [[PrimeIntellect-ai-prime-agent]] — 自我進化 RLM Agent，持久 IPython + Continual Harness + 內建子 Agent
- [[akitaonrails-ai-memory\|ai-memory]] — 跨 Coding Agent CLI 的 session 記憶、原生恢復與進度交接層
- [[magnitudedev-magnitude\|Magnitude]] — 為多種 Coding Agent 自動選擇並接入本地模型

- [[react-react]] — 以宣告式元件建立 Web 與原生應用介面的 JavaScript 函式庫。

- [[angular-angular]] — 以 TypeScript 為主的 Web 應用開發平台，提供元件、CLI 與完整工具生態。

- [[zed-industries-zed]] — 以 Rust 打造的多人協作編輯器，整合原生 Agent、ACP 外部 Agent 與終端工作流程。

- [[prettier-prettier]] — 確定性程式碼格式化器，常作為 Agent 編輯後 hook 的格式收尾步驟。

- [[MiniMax-AI-minimax-code\|MiniMax Code]] — MiniMax 開源 harness＋runtime：PTC 批次工具呼叫、快取友善壓縮、TUI／CLI／SDK／ACP，官方稱比 Claude Code 少 57% token。

## 來源

- raw/2026-10-12-lidge-jun-opencodex.md

- [[chaitanyagiri-munder-difflin\|Munder Difflin]] — 統一包裝 Claude Code、Codex、OpenCode、Kimi、Qwen 等終端 Agent 並提供多 Agent 協作層

- Claude Code、OpenCode、OpenHands 等專案頁面
- Agent Routing 和 Provider Profile 相關技術文件