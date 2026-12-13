---
title: Locally Uncensored
slug: PurpleDoubleD-locally-uncensored
created: 2026-12-10
updated: 2026-12-13
stars: 6339
language: TypeScript
topics:
  - local-ai
  - desktop-ai-app
  - comfyui
  - coding-agent
  - ollama
---

# Locally Uncensored

> ⭐6.3k · 一站式本地 AI 桌面工作室：聊天、圖片／影片生成、Coding Agent、Agent 與語音集中在一個 App，免 Docker、免終端機、免設定檔。

## 快速導航

- 🔗 [[模型推論與部署]]
- 🔗 [[Ollama]]
- 🔗 [[self-hosted]]
- 🔗 [[Coding-Agent-CLI]]
- 🔗 [[computer-use-agent]]

## 是什麼

Locally Uncensored（LU）是 AGPL-3.0 開源的桌面 App（Tauri＋TypeScript），把本地 AI 常見的幾件事——聊天、生圖、生影片、寫程式、Agent 任務、語音對話——放進同一個視窗的分頁裡。它的目標族群是「想用本地 AI 但不想碰終端機、Docker、設定檔」的人：首次啟動的精靈會偵測機器上是否已有推論引擎（Ollama、LM Studio 等），沒有就一鍵安裝；同樣的方式安裝、啟動、修復並更新 ComfyUI 作為生圖生影片後端。

模型管理器會標示哪些模型適合你的硬體並一鍵下載，也能直接連結 Ollama／LM Studio 已下載的模型而不重複複製。官方建議聊天約 8GB RAM、生圖需 6–8GB VRAM、大型影片模型 12GB 以上。支援 Windows、Linux、Apple Silicon macOS（Beta）與 Android APK；本地模式完全免費、不需帳號。

名稱中的「Uncensored」指聊天選單中同時提供「不拒答」模型與主流模型；雲端部分的「No Filter」標記則是官方自行測量後給的標記（36 個雲端模型中 13 個完整回答）。若顯卡不夠，可切換付費的 LU Cloud 用雲端 GPU 跑大模型，切回本地不收費。

## 核心特色

- **Chat**：即時顯示思考過程、圖片理解、本地文件索引問答、語音輸入與朗讀、跨對話記憶、persona，可匯入 ChatGPT／Claude／Gemini 匯出檔，長對話自動摘要壓縮。
- **Create**：透過自動管理的 ComfyUI 做文生圖、局部重繪、去背、影片、圖生影片、延長片段、動作控制、說話角色、音樂與 Character Studio（在本機訓練角色 LoRA），無需節點圖。
- **Code**：Coding Agent 先建 repo 地圖、只改指定行、套用前顯示 diff、跑測試讀失敗訊息，支援 `.lurules` 專案規則與 Ask／Plan／Bypass 模式；3.1 起可逐 hunk 審查、中途引導與回溯。
- **Agent**：網頁搜尋、讀寫檔、shell、程式執行、截圖、生圖生影片，並可掛自己的 MCP server；背景 Agent 與權限閘門控制每個工具呼叫。
- **Local API**：把所有本地模型以單一 OpenAI 相容位址＋token 提供給其他 coding 工具。
- **Voice 與 Computer Control（Beta）**：本機語音對話（15 種聲音、可插話打斷）；電腦操控預設關閉、每個動作需確認、不碰終端機與密碼欄位。
- **跨裝置**：手機透過區網或 Cloudflare tunnel（QR＋密碼配對）連回桌機；可並排比較與基準測試兩個模型；更新走簽章通道。

## 怎麼用

### 一般使用者

到 Releases 下載對應平台安裝檔（Windows `setup.exe`、macOS `.dmg`、Linux `.AppImage`/`.deb`/`.rpm`、Android `.apk`），安裝後依精靈完成三步：安裝 → 選模型 → 開始使用。

### 從原始碼建置

```bash
git clone https://github.com/PurpleDoubleD/locally-uncensored.git
cd locally-uncensored
npm install
npm run dev          # 瀏覽器開發模式
npm run tauri build  # 打包桌面執行檔
```

Windows 可用 `setup.bat`、Linux/macOS 用 `setup.sh` 自動準備 Node、Git 與 Ollama。

> 本頁指令依官方 README 整理，收錄時未在本機實際執行。Windows 安裝檔目前尚未有程式碼簽章憑證，SmartScreen 警告屬預期現象，官方在 SECURITY.md 提供驗證方式。

## 跟其他方案的關係

| 方案 | Stars | 類型 | 生圖／影片 | 特色 |
|------|-------|------|------------|------|
| **Locally Uncensored** | ⭐6.3k | 一站式本地 AI 桌面 App | ✅ 內建 ComfyUI 管理 | 聊天＋Create＋Code＋Agent＋Voice 一體 |
| [[Ollama]] | ⭐171k | 本地推論引擎 | ❌ | LU 可直接使用其模型 |
| [[open-webui-open-webui\|Open WebUI]] | ⭐100k+ | 自架 Web 聊天介面 | 有限 | 多使用者、RAG，需 Docker 或 pip |
| [[CherryHQ-cherry-studio\|Cherry Studio]] | ⭐47.3k | 多模型桌面客戶端 | 有限 | 偏雲端 API 與助手管理 |
| [[Comfy-Org-ComfyUI\|ComfyUI]] | ⭐129.4k | 節點式生成工作流 | ✅ | LU 的生圖後端，LU 隱藏節點圖 |

此比較為依各專案 README 定位整理的編輯分析，非效能實測。

← [[模型推論與部署]] · [[Ollama]] · [[self-hosted]] · [[generative-AI]] · [[Coding-Agent-CLI]]

## 來源

- GitHub: <https://github.com/PurpleDoubleD/locally-uncensored>
- 官網與入門指南：<https://locallyuncensored.com/guide/>
- 原始 README: `raw/2026-12-10-PurpleDoubleD-locally-uncensored.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) |
| Stars | ⭐6,339（2026-12-10 快照） |
| License | AGPL-3.0 |
| Language | TypeScript |
| 最新版本 | v3.1.6（2026-12） |
| 收錄日期 | 2026-12-10 |
