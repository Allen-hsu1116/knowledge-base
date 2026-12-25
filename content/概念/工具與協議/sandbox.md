---
title: 沙箱
slug: sandbox
created: 2026-05-18
updated: '2026-12-22'
language: zh-TW
---

# 沙箱 (Sandbox)

> 程式碼執行的隔離環境，防止未授權操作影響主系統。是 AI Agent 安全執行程式碼的基礎設施。

## 核心內容

沙箱是一種安全隔離機制，讓程式在受控環境中執行，限制其對系統資源的存取。在 AI Agent 時代，沙箱尤其重要——Agent 產生的程式碼必須在不影響主機的環境中運行，防止惡意或錯誤操作造成損害。

AI Agent 需要沙箱的原因包括：程式碼生成不可控（AI 產生的程式碼可能包含危險操作）、遠端程式碼執行（Agent 需要安全地執行程式碼）、多租戶隔離（不同使用者的 Agent 需要彼此隔離）、資源限制（防止 Agent 消耗過多 CPU、記憶體或網路資源）。

隔離層級從輕到重分為四種：程序級（seccomp、namespaces，輕量快速）、容器級（Docker、Podman，一般隔離）、輕量 VM（gVisor、Kata Containers，安全要求較高）、完整 VM（Firecracker、QEMU，最高安全需求）。現代沙箱方案追求極速啟動和超低記憶體佔用，讓單機可運行數千個 Agent 實例。

## 關鍵要素

- **隔離層級**：程序級 → 容器級 → 輕量 VM → 完整 VM，從輕量快速到最高安全
- **極速啟動**：CubeSandbox 冷啟動 <60ms（P95 <150ms），比傳統 VM 快數百倍
- **超低記憶體**：每個沙箱實例 <5MB，單機可運行數千個 Agent
- **核心級隔離**：每個 Agent 運行在獨立 Guest OS 核心中，透過 KVM 實現硬體級隔離
- **網路隔離**：基於 eBPF 的沙箱間網路隔離，防止跨沙箱攻擊
- **MCP 整合**：沙箱透過 MCP 協議暴露給 Claude Code、Cursor 等 AI 工具使用

## 各框架的做法

- **Anthropic Sandbox Runtime（srt）** → 免容器 OS 層沙箱：macOS Seatbelt／Linux bubblewrap＋seccomp／Windows WFP，檔案＋網路雙重隔離、proxy 網域白名單，Claude Code 與 MCP Server 都可包進去。
  👉 詳見 [[anthropics-sandbox-runtime]]

- **Monty（Pydantic）** → 語言層沙箱：Rust 寫的 Python 子集直譯器，沒有 FS／env／網路、只能呼叫宿主函式，<1 ms 取用，Code Mode 底座。
  👉 詳見 [[pydantic-monty]]

- **NOCA** → 「Agent 沙箱」與「被操作的目標 VM」分離，加上模型金鑰不進沙箱與工具核准，作為 Computer-Use Agent 的安全實驗平台。
  👉 詳見 [[NVIDIA-NOCA]]

- **OpenHack** → Pentest 在 Docker 沙箱執行，唯一出口是只放行 scope 內主機的 egress proxy，每個請求帶 engagement 標頭
  👉 詳見 [[openhackai-OpenHack\|OpenHack]]

- **OpenWorker** → 每個 Agent 一個 OpenShell 容器，金鑰與 connectors 留在牆外；macOS／Windows 另有平台沙箱。
  👉 詳見 [[andrewyng-openworker\|OpenWorker]]

- **OpenBot（CopilotKit）** → AG-UI 接入與政策 gateway，預設使用者容器和選用 Bot 隔離需分清。見 [[CopilotKit-OpenBot]]。
- **OpenMausBot** → 本機 CLI Agent 搭配核准卡、雲端／Local VM／宿主操作；宿主權限不是 VM 隔離。見 [[milind-soni-OpenMausBot]]。

- **Tiny11 Builder（非沙箱）** → 只準備 Windows ISO；裁剪系統不會產生安全隔離，Core 應在獨立測試 VM 驗證。詳見 [[ntdevlabs-tiny11builder]]。

- **NVIDIA OpenShell** → 在 runtime 強制檔案、syscall 與網路政策，並代理憑證及審查政策變更；見 [[NVIDIA-OpenShell]]。

- **MVT（Mobile Verification Toolkit）** → MVT 是鑑識工具而非沙箱；處理敏感採集與可疑樣本時，隔離屬分析環境的額外責任。 詳見 [[mvt-project-mvt]]。

- **vphone-cli** → 研究 guest 雖使用虛擬化，但主機可能需放寬 SIP/AMFI；不可把 guest 隔離誤認為整台主機安全。詳見 [[Lakr233-vphone-cli]]。

- **OpenSandbox** → 阿里巴巴開源，多語言 SDK（Python/Java/JS/Go/C#），Docker/K8s runtime
  👉 詳見 [[opensandbox|OpenSandbox]]
- **CubeSandbox** → 騰訊雲開源，Rust 實現，<60ms 冷啟動，KVM MicroVM + eBPF
  👉 詳見 [[cubesandbox|CubeSandbox]]
- **CUA** → 跨平台桌面沙箱，macOS 驅動，虛擬化桌面環境
  👉 詳見 [[trycua-cua|CUA]]
- **DeerFlow** → Agent 編排 + 子 Agent + 沙箱整合
  👉 詳見 [[bytedance-deer-flow|DeerFlow 2.0]]
- **OpenSandbox（字節跳動）** → AI Agent + MCP + Context Database + 沙箱
  👉 詳見 [[volcengine-OpenSandbox|OpenSandbox]]
- **GenLayer Direct Mode** → 在記憶體中部署合約並 mock Web/LLM 呼叫，隔離快速測試與真實共識環境
  👉 詳見 [[genlayerlabs-genlayer-project-boilerplate|GenLayer Project Boilerplate]]
- **Agent Substrate** → 在 Kubernetes 上統一管理 gVisor 與 microVM sandbox，並以快照保存 Agent 狀態
  👉 詳見 [[agent-substrate-substrate|Agent Substrate]]

## 相關概念

- [[cs341-illinois-coursebook]] — 伊利諾大學 CS 341 的 C／Linux 系統程式設計教材與多格式出版原始碼。

- [[AI-Agent]] — Agent 需要沙箱來安全執行程式碼
- [[MCP]] — 沙箱透過 MCP 協議暴露給 Agent
- [[pentesting]] — 滲透測試需要在沙箱中進行以控制影響範圍
- [[harness-engineering]] — 沙箱是 Harness 安全防護的一部分
- [[self-hosted]] — 自架平台需要沙箱來安全運行 Agent 程式碼
- [[prompt-security]] — 沙箱是 Prompt 安全的實體防線
- [[genlayerlabs-genlayer-project-boilerplate|GenLayer Project Boilerplate]] — 用 Direct Mode 隔離外部網路與 LLM 依賴的測試
- [[radixark-miles\|Miles]] — 以 AgentENV、Daytona、E2B 或 Modal 沙箱承載 Agent 強化學習任務

## 來源

- [[amadeusprotocol-node|Amadeus Protocol Node]] — 以本地 testnet 隔離驗證 RPC、轉帳與 WebAssembly 合約
- 知識庫內沙箱相關原始資料與專案頁面