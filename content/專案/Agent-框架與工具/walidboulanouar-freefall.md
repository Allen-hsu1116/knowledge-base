---
title: Freefall
slug: walidboulanouar-freefall
created: '2026-12-25'
updated: '2026-12-25'
stars: 42726
language: Python
topics:
- computer-use-agent
- AI-Agent
- 語音辨識
- MCP
- privacy
---

# Freefall

> ⭐42.7k · 自稱「OpenAI Skydive 的頭號開源替代品」的語音＋螢幕 Agent：按住 ⌃Space 說話，它一邊串流螢幕一邊邊聽邊做，planner 模型逐行寫指令、快速 decision 模型負責判斷，每一步都過安全閘門；macOS 原生 App（Windows／Linux 預覽），可接任何模型，MIT 授權。

## 快速導航

- 🖱 [[computer-use-agent]] — Freefall 是消費級桌面 Computer-Use Agent，主打「說話就會點」
- 🎙 [[語音辨識]] — push-to-talk、部分轉錄即時判斷，可選本機 Whisper／Parakeet／Canary
- 🔌 [[MCP]] — `freefall mcp` 讓 Claude Code／Codex／Cursor 也能透過它看螢幕、下指令
- 🔒 [[privacy]] — 明確揭露「什麼會送出、送給誰」，Private 模式只截單一 App
- 🧰 [[trycua-cua\|CUA]] · [[NVIDIA-NOCA\|NOCA]] — 偏開發者／研究用的 Computer-Use 對照組

## 是什麼

Freefall 是 2026 年 12 月 15 日才建立、十天內衝到 4 萬多星的開源桌面 Agent，定位非常直接：對標 OpenAI 只給 ChatGPT Pro（月費 100 美元起）使用的 Skydive，做一個免費、MIT、可接任何模型的版本。你按住快捷鍵說「在通訊錄找 Jev」，螢幕上的小夥伴（companion）就會飛到正確位置、把事情做完。

架構上它刻意拆成兩種模型：**planner 大模型**只負責規劃，一行寫一條指令（`click`、`type`、`press`、`scroll`…），每一行寫完就立刻執行，不必等整段回覆；**decision 小模型**處理有界的判斷題（這句話是對我說的嗎？這步完成了嗎？這動作有風險嗎？計畫過時了嗎？）。螢幕是「變動才送」的連續串流而非一問一截圖，所以第一個動作在模型還在寫第二行時就已經執行。

Freefall 由 Swift 寫的 macOS 選單列 App（`app/`）＋ Python 寫的「brain」組成，兩者以本機 WebSocket 溝通。整套設計非常重視安全與透明：預設 Background 模式（在目標 App 內透過 Accessibility 操作、游標不動）、送出／刪除／付款／登入前一定先問、連按兩次 Esc 全停、密碼欄位永不讀取、打字內容不寫入 log、無遙測。v0.3.1（2026-12-23）起登入、簽章、付款類動作變成「永遠詢問」。

## 核心特色

- **任何模型一個字串切換**：`openai:`、`anthropic:`、`gemini:`、`openrouter:`、`deepseek:`、`ollama:`／`lmstudio:`／`vllm:`，甚至 `chatgpt:` 直接走你已登入的 Codex CLI（不需 API key，且被鎖成只有一個回傳指令的工具）；沒有廠商 SDK，每個 adapter 都是薄 HTTP client。
- **Planner＋Decision 雙模型**：判斷題交給 OpenAI Decisions API、結構化輸出、TypeSafe Jev、NVIDIA Nemotron 3.5 Decision 8B（自架 vLLM）或離線 heuristic；官方實測 5 個判斷 736 ms vs Responses API 首字 2,619 ms。
- **四種模式**：Dry-run（只標位置不點）、Background（App 預設，Accessibility 操作、游標不動）、Drive（真的動滑鼠鍵盤，需另外開啟）、Guide（只講解＋畫圈／箭頭，拒絕所有動作指令）。
- **Instant commands 不呼叫模型**：「scroll down」「next tab」「zoom in」「open Safari」等約 1 ms 內直接執行，仍經過同一個安全閘門。
- **Live 模式（預覽）**：Gemini Live／OpenAI Realtime 全雙工，邊聽邊看邊用工具（`act`／`find`／`check`／`say`／`task`），講「stop」就停。
- **語音可完全留在本機**：`--stt whisper-local` 只送往 127.0.0.1、拒絕重導與 proxy；或下載 Parakeet v3／Canary／Whisper ONNX 模型離線轉錄。
- **MCP Server**：`freefall_observe`、`freefall_run_task`、`freefall_act`、`freefall_decide`、`freefall_stop` 等 8 個工具，HTTP 模式強制綁 127.0.0.1＋Bearer token。
- **六個時鐘可觀測性**：每個動作記錄觀察、傳輸、推論、派送、App 回應、回饋時間到本機 JSONL，`freefall replay`／`freefall bench` 看延遲表。
- **供應鏈安全**：每個 release 都在 CI 建置並附 `SHA256SUMS`、SPDX SBOM 與 build provenance attestation；README 明講其他同名 repo 都不是官方。

## 怎麼用

```bash
# 一行安裝（先驗 SHA-256、不需 sudo；macOS 14+ Apple Silicon）
curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh

# 或從原始碼（需 Command Line Tools + Python 3.11+ 或 uv）
git clone https://github.com/walidboulanouar/freefall && cd freefall
make app                      # 建 .venv brain + Freefall.app
open app/build/Freefall.app

# 只用終端機：先 dry-run 確認，再 --live
make doctor                   # 用白話列出缺什麼權限
freefall run --dry-run --text "search for Jev in the browser" \
  --provider openrouter:anthropic/claude-haiku-5.5 --decider openai:gpt-6-luna
freefall run --live --text "search for Jev in the browser" \
  --provider openrouter:anthropic/claude-haiku-5.5 --decider openai:gpt-6-luna

# 給 Claude Code 當 MCP 工具
claude mcp add freefall -- freefall mcp
```

使用要點：

- 第一次開啟會要求 Screen Recording、Accessibility、Microphone（必要時 Input Monitoring）——權限要給 **Freefall.app 本身**，給 Terminal／Cursor 沒用。
- 沒有 key 可選 **Demo**（腳本模型、離線）或 **Local**（Ollama），先跑 dry run 看它會點哪裡。
- App 尚未用 Apple Developer ID 簽章，DMG 首次開啟要到「隱私權與安全性」按「強制打開」；Intel Mac 不支援。
- 整個螢幕畫面會送到你選的模型供應商；敏感環境請用 Private 模式或本機模型。

## 跟其他方案的關係

| 方案 | Stars | 類型 | 操作方式 | 模型 | 特點 |
|------|-------|------|----------|------|------|
| **Freefall** | ⭐42.7k | 消費級桌面 App | 語音＋連續螢幕串流＋Accessibility | 任意（含本機、ChatGPT 方案） | Planner／Decision 分工、四種模式、MCP |
| OpenAI Skydive | — | 閉源產品 | 語音＋螢幕 | 僅 OpenAI | ChatGPT Pro 才能用 |
| [[trycua-cua\|CUA]] | — | 開發者框架 | 沙箱 VM 桌面 | 多模型 | 強調隔離環境與 benchmark |
| [[NVIDIA-NOCA\|NOCA]] | ⭐8.8k | 研究工具包 | 隔離 VM＋OpenShell 沙箱 | 多模型 | 平行多 VM、完整軌跡，非日用 |
| [[vercel-labs-agent-browser]] | — | CLI | 瀏覽器 CDP＋無障礙樹 refs | 由上層 Agent 決定 | 只管瀏覽器 |
| [[browser-use-browser-use]] | — | Agent 框架 | 瀏覽器自動化 | 多模型 | 網頁任務專用 |

簡單說：CUA、NOCA 把 Agent 關進 VM 裡操作「另一台電腦」，Freefall 則是直接在**你自己的 Mac 上**當語音助手，靠 Background 模式、確認閘門和 Esc×2 來控風險，而不是靠虛擬機隔離——方便很多，但也代表權限給下去就是真的能動你的電腦。它同時又能當 MCP Server，讓 Claude Code 這類 Coding Agent 多一雙「看螢幕、按按鈕」的手。

## 相關概念

← [[computer-use-agent]] · [[AI-Agent]] · [[語音辨識]] · [[MCP]] · [[privacy]] · [[prompt-security]]

## 來源

- GitHub: <https://github.com/walidboulanouar/freefall>
- 官網：<https://freefall.run>
- 原始 README: `raw/2026-12-25-walidboulanouar-freefall.md`
- Metadata: `raw/2026-12-25-walidboulanouar-freefall.metadata.json`

---

| 項目 | 值 |
|------|-----|
| GitHub | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) |
| Stars | ⭐42,726（2026-12-25 快照） |
| License | MIT |
| Language | Python（brain）＋ Swift（macOS App） |
| 最新版本 | v0.3.1（2026-12-23） |
| 建立日期 | 2026-12-15 |
| 收錄日期 | 2026-12-25 |
