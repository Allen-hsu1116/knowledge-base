---
title: AI Skills
slug: AI-Skills
created: 2026-06-07
updated: 2026-12-27
language: zh-TW
---

# AI Skills

> AI Skills 是一種結構化的操作指令格式（通常為 SKILL.md），讓 AI coding agent 能以明確的上下文、約束和輸出規範來執行重複性任務。從「一次性提示詞」進化到「可安裝、可搜尋、可重用」的技能庫。

## 核心內容

AI Skills 是一種結構化的操作指令格式（通常為 SKILL.md），讓 AI coding agent 能以明確的上下文、約束和輸出規範來執行重複性任務。一個 SKILL.md 包含四個部分：觸發條件（什麼情況下啟用）、指令（具體執行步驟）、約束（不可違反的規則）、輸出規範（期望的回覆格式）。

Skills 的核心價值在於從「一次性提示詞」進化到「可安裝、可搜尋、可重用」的技能庫。零散 prompt 貼在聊天視窗每次要重打，沒有版本控制，只適用一個工具；SKILL.md 安裝到 agent 目錄後一勞永逸，Git 管理版本，跨平台通用。技能層級分為 Bundle（一組相關技能的集合）、Workflow（多步驟執行流程）、Plugin（特定平台安裝包格式）。

Skills 的跨平台支援是關鍵優勢。同一個 SKILL.md 可以在 Claude Code、Cursor、Gemini CLI、Codex CLI 等多個工具中使用。Skills 生態系正在快速成長，GitHub 上已出現多個大型 Skill 庫，涵蓋前端設計、網安、科學研究、金融交易等領域。

## 關鍵要素

- **SKILL.md 四段式結構**：觸發條件 + 指令 + 約束 + 輸出規範，讓 prompt 從自然語言走向工程化
- **可安裝可重用**：安裝到 agent 目錄後一勞永逸，Git 版本控制，取代每次重打的零散 prompt
- **跨平台通用**：同一個 SKILL.md 可在 Claude Code、Cursor、Gemini CLI、Codex CLI 等多工具使用
- **技能層級**：Bundle（技能集合）、Workflow（多步驟流程）、Plugin（平台安裝包）
- **與 MCP 互補**：Skills 定義「做什麼」，MCP 定義「怎麼連」，兩者共同構成 Agent 的能力邊界

## 各框架的做法


- **Gemini DemoLab** → Google Gemini 團隊的創意／前端 skills（deep-research、gemini-frontend-design、nano-banana-parallax、research-visuals），每個附盲測勝率
  👉 詳見 [[google-gemini-demolab]]

- **Cinetic** → 動態設計 skill，讓 Agent 從 brief 產出發表影片與可改原始碼
  👉 詳見 [[Leonxlnx-cinetic]]
- **PhysicsNeMo** → NVIDIA 為 SciML 框架附上 Discover 與 ShardTensor 兩個官方 skill
  👉 詳見 [[NVIDIA-physicsnemo]]
- [[RinDig-icm-architect]] — 依 ICM 方法把流程設計成「資料夾即 Agent 架構」的工作區（sequence／shelf／catalog），以 walk test 驗收，跨 Agent 可攜。

- [[DeanChensj-jiangshan-map]] — 具時間軸、古地名查詢及 MCP／Agent 接口的互動歷史地圖。

- [[kajisho5-ffmpeg-skill]] — 為 Coding Agent 提供本地 FFmpeg 編輯、機器可讀契約與產物驗證。

- [[google-labs-code-stitch-skills]] — 把 Google Stitch 的設計、前端建置與設計系統操作封裝成 Agent Skills。
- [[elementalsouls-Claude-BugHunter]] — 面向授權漏洞研究的 Claude Code 技能包，整合方法論、驗證與報告流程。
- [[NVIDIA-SkillEvaluator]] — NVIDIA 的分層技能評估框架，區分靜態品質、語意重疊與實際 Agent 成效。

- [[tradermonty-claude-trading-skills]] — 以技能索引與工作流 manifest 封裝市場研究、風控和日誌，保留人工決策關卡。

- **Modern Web Guidance（Source）** → 把現代 Web API、相容性及實務指引送入 Coding Agent 的技能來源專案。 詳見 [[GoogleChrome-modern-web-guidance-src]]。

- **improve** → 讓強模型稽核並寫實作計畫，再委派較便宜模型執行的 Agent Skill。 詳見 [[shadcn-improve]]。

- [[spotify-portal-ai-plugins]] — 把 Spotify Portal 的目錄查詢、服務摘要與受控操作接入 Coding Agent。

- **Huashu Design** → 將設計方向探索、品牌參照、互動原型與簡報匯出封裝為技能包，需一併保留素材與腳本。詳見 [[alchaincyf-huashu-design]]。
- **OpenBot** → 提供持久 Agent 的桌面執行與協作環境；Skills 是可重用知識層，不等於整個工作台。詳見 [[nightly-labs-openbot]]。

- **ThinkRail** → JetBrains 孵化的 pi Agent IDE，以 Git worktree 與 living specs 組織開發工作。 詳見 [[JetBrains-thinkrail]]。

- **Claude SEO** → 把技術 SEO、內容、結構化資料與 AI 搜尋稽核封裝成 Claude Code 插件。 詳見 [[AgriciDaniel-claude-seo]]。

- **Agent Toolkit for AWS** → AWS 官方提供的 MCP、Skills 與插件組合，讓既有 Coding Agent 操作 AWS。 詳見 [[aws-agent-toolkit-for-aws]]。

- **Cindy** → 整合 Claude Code／Codex、多模型與工具的桌面及行動 Agent 客戶端。 詳見 [[makecindy-cindy]]。

- **AAS Core** → 由 Agent 選擇精確技能 ID，Core 提供目錄、結構驗證與計畫預覽；結構通過不等於安全或適用。詳見 [[sickn33-antigravity-awesome-skills]]。

- **Guizang PPT Skill** → 將需求、模板、視覺檢查與排練封裝成簡報技能。詳見 [[op7418-guizang-ppt-skill]]。
- **Hypit** → 以 Skill 入口協助 Coding Agent 建立可重跑影片 composition；技能安裝不等於所有影片工具與服務已備妥。詳見 [[hypit-ai-hypit]]。

- **SwiftUI Pro** → 將 SwiftUI API、效能與無障礙常見錯誤封裝為跨 Agent 技能；修改仍需編譯與行為驗收。詳見 [[twostraws-SwiftUI-Agent-Skill]]。

- **pstack（多 Harness 移植版）** → 將 Lauren Tan 的 pstack 工作流移植到 Claude Code、Codex、Pi 等 Coding Agent。 詳見 [[michael-denyer-pstack-claude]]。

- **Treg** → 將 SKILL.md、工具及 secrets 組成共享 bundle；upload 可能上傳敏感內容，須先 scan 並確認範圍。詳見 [[superdesigndev-treg]]。

- **BrowserSkill** → Skill 教導宿主使用 bsk，CLI/daemon 與瀏覽器擴充另行安裝；核對 profile 路徑並保留本地修改。詳見 [[Tencent-BrowserSkill]]。

- **Cloudflare Security Audit Skill** → 將稽核分成六階段，使用覆蓋帳本、獨立 verifier 與三態 findings，需搭配宿主 Agent 及 OS 沙箱。詳見 [[cloudflare-security-audit-skill]]。

- **oh-my-hermes** → 按需求載入專家 Skills，外層另管理模型鏈與驗證 gate；是第三方插件而非 Hermes 原生核心。
  👉 詳見 [[rlaope-oh-my-hermes]]

- **YuE2** → yue2-music 技能封裝作曲、翻唱、ABC 編輯與音樂約束檢查；技能安裝與 Python 推論 runtime 是兩件事。
  👉 詳見 [[multimodal-art-projection-YuE]]
- **Claude-Red** → 以領域分類的 SKILL.md 提供資安方法上下文；需審閱來源、限制工具權限，不能把技能描述當成測試授權。
  👉 詳見 [[SnailSploit-Claude-Red]]

- **MathModelAgent** → 將分析、建模、Typst 排版與驗收拆為可组合 Skills，不再另做 Harness 層。
  👉 詳見 [[jihe520-MathModelAgent]]
- **Hyperresearch** → 每個研究階段按需載入 Skill，以工具權限約束後期草稿修改。
  👉 詳見 [[jordan-gibbs-hyperresearch]]

- **TeamAI CLI** → 以 Roles、Tags、Sources 控制團隊技能訂閱，經 Git 流程同步到不同 Agent。
  👉 詳見 [[Tencent-teamai-cli]]
- **PI-Desktop** → 支援全域或專案 Skills，並以可安裝插件扩展桌面能力；插件不是完整 OS sandbox。
  👉 詳見 [[vastsa-PI-Desktop]]

- **i-have-adhd** → 把行動優先、步驟編號與任務狀態提示封裝為可按需啟用的輸出風格 Skill。
  👉 詳見 [[ayghri-i-have-adhd]]

- **awesome-agentic-ai-zh** → 繁中 Agentic AI 學習地圖、CLI Power User／Agent Builder 雙路線、練習與驗收
  👉 詳見 [[WenyuChiou-awesome-agentic-ai-zh]]

- **Monocolor Editorial Print** → 單色與受控雙色編輯印刷、設計配方、圖像提示詞、素材授權界線
  👉 詳見 [[yanliudesign-mono-color-skill]]

- **Open Science** → 科學研究 Skills 支援檔案與 GitHub 匯入，透過預覽及確認控制安裝流程
  👉 詳見 [[aipoch-open-science]]

- **Archify** → 把程式碼庫或系統描述轉為經 Typed IR 與確定性 gate 驗證的互動式技術地圖
  👉 詳見 [[tt-a1i-archify\|Archify]]
- **Garden Skills** → 以固定版 release、checksum 與多種安裝方式發布五個內容生產與檢索 Skill
  👉 詳見 [[ConardLi-garden-skills\|Garden Skills]]
- **Claude Plugins Community** → 以 Anthropic 審核與夜間同步的 marketplace catalog 發佈 Claude Cowork、Claude Code 社群插件
  👉 詳見 [[anthropics-claude-plugins-community\|Claude Plugins Community]]
- **claude-obsidian** → 以 15 個 Agent Skills 組成來源擷取、知識編譯、查詢、lint、研究與 Canvas 的完整 vault 工作流
  👉 詳見 [[AgriciDaniel-claude-obsidian\|claude-obsidian]]
- **OpenAI Codex CLI** → 原生支援 Skills，將可重用操作流程載入本機 Coding Agent
  👉 詳見 [[openai-codex]]
- **Anthropic Skills** → 官方結構化 Skill 集，前端設計、Web 測試等
  👉 詳見 [[anthropics-skills|Anthropic Skills]]
- **Awesome Claude Skills** → 1000+ 可安裝 Skills，跨 Claude Code / Codex / Cursor
  👉 詳見 [[ComposioHQ-awesome-claude-skills|Awesome Claude Skills]]
- **Superpowers** → AI Skills + AI Agent 方法論，涵蓋工程實踐
  👉 詳見 [[obra-superpowers|Superpowers]]
- **addyosmani/agent-skills** → 開源 Skill 庫，社群驅動
  👉 詳見 [[addyosmani-agent-skills|addyosmani/agent-skills]]
- **Anthropic Cybersecurity Skills** → 網安領域專用 Skill 集
  👉 詳見 [[mukul975-Anthropic-Cybersecurity-Skills|Anthropic Cybersecurity Skills]]
- **OpenAI Skills** → Figma、Design System 等 Skill
  👉 詳見 [[openai-skills|OpenAI Skills]]
- **Awesome Agent Skills** → 策展 1,497+ 官方與社群 Skill，涵蓋 Claude Code、Codex、Gemini CLI、Cursor、OpenCode 等宿主
  👉 詳見 [[VoltAgent-awesome-agent-skills|Awesome Agent Skills]]
- **Awesome GPT-Image-2** → 把圖片風格、模板與場景分類封裝成可安裝的 GPT-Image-2 style library Skill
  👉 詳見 [[freestylefly-awesome-gpt-image-2|Awesome GPT-Image-2]]
- **Marin** → 把新增資料集、scaling heuristic 等研究方法保存為 `.agents/skills/` 與 `.claude/skills/` 中的可載入流程
  👉 詳見 [[marin-community-marin]]

- **Modern Go Guidelines** → 依 `go.mod` 版本向 Coding Agent 提供 Go 1.0–1.27 的現代語法與標準函式庫指南
  👉 詳見 [[JetBrains-go-modern-guidelines]]

### 相關專案實例

- [[mvanhorn-last30days-skill|last30days]]：以 Agent skill 整合跨平台近期議題研究。
- [[Graphify-Labs-graphify|Graphify]]：以技能介面建立與查詢專案知識圖譜。
- **Figma 官方外掛** → 把 MCP 設定、約 18 個 Figma Skills 與規則打包成 Claude Code／Cursor plugin 與 Gemini extension。
  👉 詳見 [[figma-mcp-server-guide]]
- **Salesforce 官方 sf-skills** → 把 Apex、Flow、LWC、Agentforce 開發包成 Agent Skills，並以 builder plugin 綁 Hooks、指令與 MCP，支援 Claude Code／Codex／Cursor
  👉 詳見 [[forcedotcom-sf-skills]]
- **Khazix Skills** → 卡茲克個人日用 Skills 合集：agent-cast 叫本機其他 CLI Agent 交叉審查、leader 寫 `/goal` 目標任務書、neat-freak 收尾對齊文件與記憶
  👉 詳見 [[KKKKhazix-khazix-skills]]
- **Gemini 官方 gemini-skills** → 模型廠商以 Skill 覆寫訓練資料：列出現行／棄用 Gemini 模型與 Interactions API 正確寫法，官方評估正確率達 87–96%
  👉 詳見 [[google-gemini-gemini-skills]]
- **Agent Sprite Forge** → 五個互相呼叫的 2D 遊戲美術 skills：定稿圖→每動作圖生影片→確定性 QA／去背／循環→Godot／Aseprite／網頁匯出，v1.0 可產出瀏覽器可玩遊戲
  👉 詳見 [[0x0funky-agent-sprite-forge\|Agent Sprite Forge]]
- **LinkedIn Skills** → 12 個 LinkedIn 行銷 skills，Story Bank 共用語氣資料、先草稿後核准，跨 Claude Code／Codex／OpenClaw／Hermes
  👉 詳見 [[sergebulaev-linkedin-skills\|LinkedIn Skills]]

## 相關概念


- [[ai-game-development|AI 遊戲開發]] — 遊戲開發領域的 skills（流程、2D／3D 美術、VFX、場景）總覽
- [[mjmirza-app-store-compliance]] — 將行動應用上架規範整理為 playbook、掃描 guard 與 Coding Agent hooks。

- [[AI-Skills]] — 用自然語言定義 AI 編碼助理的行為規範，Agent Skill 的核心載體
- [[AI-Skills]] — Skills 正在從個人腳本進化成標準化的共享格式
- [[agent-persona]] — Persona 定義 AI 是誰，Skill 定義 AI 會什麼
- [[MCP]] — Skills 定義「做什麼」，MCP 定義「怎麼連」
- [[Prompt-Engineering]] — Skills 是 Prompt Engineering 的結構化終極形態
- [[marin-community-marin]] — 以 Skills 傳遞基礎模型研發的可重現方法
- [[tt-a1i-archify]] — 用 Skill 封裝可驗證的技術圖生成與交付流程
- [[ConardLi-garden-skills]] — 用 release 工程發布跨 Agent 的內容生產技能組

## 來源

- [[elayadesign-ai-design-skills]] — Landing page 策略、文案與視覺規則，供 Coding Agent 載入。


- raw/2026-10-12-op7418-guizang-ppt-skill.md
- raw/2026-10-12-hypit-ai-hypit.md
- 知識庫內 AI Skills 相關原始資料與專案頁面