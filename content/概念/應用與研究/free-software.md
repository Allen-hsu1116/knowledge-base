---
title: 免費軟體
slug: free-software
created: 2026-05-27
updated: '2026-12-28'
language: zh-TW
---

# 免費軟體

> 開源或免費的軟體工具，降低技術門檻、促進普及。

## 核心內容

免費軟體（Free Software）指可自由使用、修改和分發的軟體。在自由軟體運動的語境中，「free」指的是自由（liberty）而非價格——使用者有研究、修改、散布程式的自由。但在實務層面，開源和免費軟體大幅降低了技術門檻，讓個人開發者和小團隊能用上過去只有大企業才負擔得起的工具。

開源生態系提供了從開發、設計到日常使用的完整工具鏈。開發者有 VS Code、Git、Docker 等免費工具；設計師有 Penpot（開源 Figma 替代）、GIMP；生產力有 Plane（Jira 替代）、Twenty（CRM 替代）、ERPNext（ERP 替代）。這些工具的品質已經足以與商業軟體競爭，甚至在某些場景中超越。

AI 時代進一步推動了免費軟體的普及。Ollama 讓任何人都能在本地免費運行 LLM，Open WebUI 提供了免費的 ChatGPT 替代介面，大量 Agent Skills 和 MCP Server 以開源形式發布。免費軟體不再是「妥協方案」，而是許多場景下的首選。

策展列表（如 Awesome Free Apps）系統性地整理了各領域的免費軟體資源，讓使用者能快速找到替代商業軟體的開源方案。

## 關鍵要素

- **自由使用** — 不受授權費限制，個人和企業均可免費使用
- **可修改性** — 開源授權允許檢視和修改原始碼，適應特殊需求
- **社群驅動** — 由全球開發者社群維護，持續更新和改進
- **替代商業軟體** — 開源方案已能替代大部分商業軟體，品質持續提升
- **策展列表** — Awesome 系列等策展列表系統化整理免費軟體資源
- **AI 工具普及** — Ollama、Open WebUI 等讓 AI 工具也能免費使用

## 各框架的做法

- **Everything（Puter）** → 一個 MIT monorepo 重寫 50+ 款商業軟體（Office、Slack、Photoshop、AutoCAD、CRM、會計），每款可線上試用或自架。
  👉 詳見 [[HeyPuter-everything]]

- **開發基礎設施** → [[tailwindlabs-tailwindcss]]（CSS 框架）、[[astral-sh-ruff]]（Python lint／formatter）與 [[meta-astryx]]（React 設計系統）在收錄快照均採 MIT；開源授權不保證生成程式碼的品質或相容性。

- **LinkSwift** → AGPL-3.0 網盤下載輔助腳本；開源不代表破解限速，也不授予下載內容的權利。詳見 [[hmjz100-LinkSwift]]。

- **AnyPS5** → GPL-2.0-only 的原生執行檔 relinker 與 PRX 相容函式庫研究；開源授權不授予遊戲或專有資源的使用權。詳見 [[boykopovar-AnyPS5]]。

- **Madeira** → 在未越獄 iPhone 上結合 Wine、FEX 與 DXMT 執行 Windows 遊戲的研究專案。 詳見 [[willfaust-Madeira]]。

- **scriptc** → 將 TypeScript／JavaScript 編譯為原生與 WebAssembly 產物的實驗性編譯器。 詳見 [[vercel-labs-scriptc]]。

- **PipePipe** → 以 NewPipe 硬分叉為基礎的 Android 影音客戶端；不是 LLM 工具。 詳見 [[InfinityLoop1308-PipePipe]]。

- **Ghidra** → Apache-2.0 授權的跨平台逆向工程框架，支援反編譯與 Java／Python 擴充；不是 LLM 產品。詳見 [[NationalSecurityAgency-ghidra]]。
- **BrewUI** → AGPL-3.0 授權的 Homebrew 官方 macOS GUI；套件管理介面本身不等於 AI 功能。詳見 [[Homebrew-BrewUI]]。

- **cool-retro-term** → CRT 風格終端，授權需分元件核對，不能因 GitHub 欄位空白便當成無授權。
  👉 詳見 [[Swordfish90-cool-retro-term]]
- **OmniGet** → GPL-3.0 桌面下載與媒體工作台；開源不代表取得內容的再分發權。
  👉 詳見 [[tonhowtf-omniget]]
- **Douyin Downloader** → MIT Python 下載器，登入 cookie 與媒體權利仍需使用者妥善處理。
  👉 詳見 [[jiji262-douyin-downloader]]
- **Ever Gauzy** → AGPL-3.0 企業管理平台，部署與修改服務需留意授權義務。
  👉 詳見 [[ever-co-ever-gauzy]]

- **SmartTube** → MIT 授權的電視媒體客戶端；開源不能取代發布來源與建置安全核對。
  👉 詳見 [[yuliskov-SmartTube]]
- **zapret-discord-youtube** → 一方程式碼採 MIT，附帶 WinDivert 另採 LGPLv3／GPLv2，分發時需分別遵守。
  👉 詳見 [[Flowseal-zapret-discord-youtube]]

- **ArmorPaint** → 原始碼採 zlib/libpng License，官方 binary 收費；軟體自由與零價格是不同概念。
  👉 詳見 [[armory3d-armorpaint]]
- **iloader** → 程式碼採 MIT，但品牌與媒體素材另有限制，重用時應分別檢查。
  👉 詳見 [[nab138-iloader]]

- **Ollama** → 免費在本地運行 LLM，一條指令下載並執行開源模型
  👉 詳見 [[Ollama]]
- **Open WebUI** → 免費的 ChatGPT 替代介面，支援多模型和 RAG
  👉 詳見 [[open-webui-open-webui|Open WebUI]]
- **Awesome Free Apps** → 策展列表，系統化整理各領域免費軟體
  👉 詳見 [[Axorax-awesome-free-apps|Awesome Free Apps]]
- **Penpot** → 開源設計平台，Figma 替代品
  👉 詳見 [[penpot-penpot|Penpot]]
- **Insomnia** → 開源 API 客戶端，Postman 替代品
  👉 詳見 [[Kong-insomnia|Insomnia]]
- **freeCodeCamp** → 免費程式學習平台，Full-Stack 課程和認證
  👉 詳見 [[freeCodeCamp-freeCodeCamp|freeCodeCamp]]
- **free-for.dev** → 依 SaaS、PaaS、IaaS 與開發領域整理可長期使用的免費服務額度
  👉 詳見 [[ripienaar-free-for-dev|free-for.dev]]
- **Omarchy** → MIT 授權的開發者 Linux 發行版，以完整預設環境降低工具選擇與配置成本
  👉 詳見 [[basecamp-omarchy|Omarchy]]
- **Vaultwarden** → AGPL 授權的 Bitwarden 相容自架伺服器，提供商業密碼服務的開源替代路徑
  👉 詳見 [[dani-garcia-vaultwarden|Vaultwarden]]

## 相關概念

- [[open-source-business|開源商業模式]] — 免費軟體背後的商業化策略
- [[productivity|生產力]] — 免費生產力工具提升個人和團隊效率
- [[self-hosted|自架]] — 自架是免費軟體的常見使用方式
- [[self-education|自主學習]] — 免費軟體和開源資源支撐自主學習

## 來源

- Awesome Free Apps 策展列表
- 開源軟體生態系整理
- 自由軟體基金會（FSF）理念