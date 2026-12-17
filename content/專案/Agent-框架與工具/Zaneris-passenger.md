---
title: Passenger
slug: Zaneris-passenger
created: 2026-12-17
updated: 2026-12-17
stars: 1897
language: C#
topics:
  - ide
  - dotnet
  - csharp
  - debugger
  - mcp
  - coding-agent
---

# Passenger

> ⭐1.9k · 免費開源（MIT）的 C#／.NET 跨平台 IDE：內建可「倒退」的除錯器、Hot Reload、CPU／記憶體 profiler、資料庫工具與 XAML 設計器，並把整個 IDE 以 MCP server 開放給 Claude Code、Codex 等 Coding Agent 操作。

## 快速導航

- 🔗 [[MCP]] — Passenger 以 `--mcp-attach`／`--mcp` 兩種模式提供 MCP server
- 🔗 [[Coding-Agent-CLI]] — Agent 不只改檔案，而是透過 IDE 建置、除錯、profiling
- 🔗 [[zed-industries-zed]] — 另一個把 Agent 當一等公民的開源編輯器
- 🔗 [[microsoft-vscode]] — 主流編輯器對照
- 🔗 [[harness-engineering]] — 逐次授權、權限閘門屬於 Agent harness 設計

## 是什麼

Passenger 是 Zaneris 開發、2026 年 10 月才開源的 C# 與 .NET IDE，以 Avalonia 打造，支援 Windows、macOS、Linux，介面有英文與另外十種語言。它自帶一份 .NET 11 執行環境，可讀 C# 15 語法，專案可 target .NET 8 以上。官方的定位很直接：除錯器、profiler、Hot Reload 這類「通常要付費 IDE 或外掛才有」的功能全部內建、MIT 授權、不需帳號、沒有授權碼也沒有遙測。對 Mac 使用者而言，Visual Studio for Mac 已在 2024 年 8 月退役，Passenger 是可原生跑在 Apple Silicon／Intel Mac 的完整 .NET IDE。

功能面非常厚：Roslyn 驅動的編輯器與重構、自製除錯器（基於 SharpDbg／ICorDebugSharp）支援「Step Back」——每次除錯都會錄下呼叫與參數／回傳值，從任何中斷點（包括未處理例外）往回走；EventPipe 取樣 profiler 與記憶體快照比對；DB Deck 資料庫工具（SQLite、PostgreSQL、SQL Server、MongoDB、Redis、DynamoDB 等）；Avalonia／WPF／MAUI 的 XAML 即時預覽與 Live Visual Tree；Windows Forms 設計器；Docker Compose 與 .NET Aspire 服務在容器內直接除錯；甚至支援 Godot 4 遊戲（C# 與 GDScript）。

收錄原因是它在 GitHub Trending，而且把「Coding Agent 透過 IDE 工作」做得很徹底：Agent 能找宣告與引用、讀警告、重新命名、建置測試、下中斷點、單步執行、讀寫變數、套用 Hot Reload、做 profiling，還能像測試人員一樣實際操作正在開發的 Avalonia／WPF app 或 Godot 遊戲，而且不搶你的游標與焦點。這是「Agent 工具從檔案層升級到 IDE 語意層」的具體範例。

## 核心特色

- **Step Back 除錯**：預設錄下每次呼叫（約 0.27 µs／call），從任何停點往回走並看參數、回傳值、例外，async 方法跨執行緒也能追。
- **Hot Reload 與進階除錯**：執行中改碼直接生效、Smart Step Into、方法回傳值、不中斷的 snapshot point、反編譯第三方庫、同時除錯多個程式。
- **CPU／記憶體 profiling**：call tree、flame graph、GC 與配置分析，兩份 heap snapshot 比對出新增／存活／死亡物件。
- **IDE 給 Agent 用（MCP）**：Claude Code、Codex、GitHub Copilot、Antigravity、OpenCode 等可建置、測試、除錯、profiling，並實際操作建出來的 app。
- **兩種 MCP 模式**：`--mcp-attach` 加入你開著的視窗並逐次詢問改動類工具（Allow Once／Allow for This Session／Deny，兩分鐘無回應視同拒絕）；`--mcp FOLDER` 開無視窗實例給 Agent 獨自工作。
- **容器與 Aspire**：Compose、Dockerfile、Aspire AppHost 的每個 .NET 服務都能在容器內除錯、Hot Reload、profiling。
- **Web 與資料**：Requests 視窗顯示每個請求跑的 SQL 並標出 N+1、EF Core migration 前先修好阻擋 `dotnet ef` 的問題、DB Deck 多資料庫工具。
- **設計器與 Godot**：Avalonia／WPF／MAUI XAML 預覽、WinForms 設計器、Godot 4 遊戲的除錯與場景檢查。

## 怎麼用

### 安裝

到 [passenger-ide.net](https://passenger-ide.net/#download) 下載，或用套件管理器：

```bash
# macOS（Homebrew）
brew install passenger-ide

# Windows（WinGet）
winget install PassengerIDE.Passenger

# Linux：解壓官方 archive 後
./install.sh            # 只裝給自己，連結到 ~/.local/bin/passenger-ide
./install.sh --system   # 裝給所有使用者

# 開專案
passenger-ide path/to/MySolution.sln
```

需求：專案用的 .NET SDK（8 以上）、Git；JS／TS／HTML／YAML 等語言支援需 Node.js 或 Bun；Godot 遊戲需 Godot 4。

### 接上 Coding Agent（MCP）

```bash
# Claude Code（macOS 路徑）
claude mcp add passenger -- /Applications/Passenger.app/Contents/MacOS/Passenger --mcp-attach

# Codex CLI
codex mcp add passenger -- /Applications/Passenger.app/Contents/MacOS/Passenger --mcp-attach
```

也可在 repo 放 `.mcp.json` 讓團隊共用；Settings | Agents 會偵測本機已安裝的 Agent 提供一鍵連線，並先列出會修改哪些設定。

> 本頁指令依官方 README 整理，收錄時未在本機實際執行。`passenger` 指令名屬於 Phusion Passenger，Passenger IDE 的指令是 `passenger-ide`。

## 跟其他方案的關係

| 方案 | 授權／價格 | 平台 | Agent 接入 | 定位 |
|------|-----------|------|-----------|------|
| **Passenger** | MIT 免費 | Win／macOS／Linux | 內建 MCP，可除錯、profiling、操作 app | 全功能 .NET IDE |
| JetBrains Rider | 商業（非商用免費） | Win／macOS／Linux | AI Assistant／Junie | 成熟商業 .NET IDE |
| Visual Studio | 商業／Community | Windows | GitHub Copilot | 微軟官方 .NET IDE |
| [[microsoft-vscode\|VS Code]] + C# Dev Kit | 編輯器開源、Dev Kit 另有授權 | 跨平台 | Copilot、擴充 | 輕量編輯器＋擴充 |
| [[zed-industries-zed\|Zed]] | 開源 | 跨平台 | 原生 Agent、ACP | 通用高速編輯器 |

此比較為依各專案公開說明整理的編輯分析，非實測。Passenger 與一般「給 Agent 檔案系統和 shell」的做法不同：它讓 Agent 透過 IDE 已有的 Roslyn 語意、除錯器與 profiler 工作，同時用逐次授權保留人在迴圈中（human-in-the-loop）的控制，屬於 [[harness-engineering]] 的權限設計；但專案很新（v0.5.x），穩定度與生態仍待時間驗證。

← [[MCP]] · [[Coding-Agent-CLI]] · [[zed-industries-zed]] · [[microsoft-vscode]] · [[harness-engineering]]

## 來源

- GitHub: <https://github.com/Zaneris/passenger>
- 官網：<https://passenger-ide.net>
- Agent 設定頁：<https://passenger-ide.net/agents#setup>
- 原始 README: `raw/2026-12-17-Zaneris-passenger.md`
- Metadata: `raw/2026-12-17-Zaneris-passenger.metadata.json`

---

| 項目 | 值 |
|------|-----|
| GitHub | [Zaneris/passenger](https://github.com/Zaneris/passenger) |
| Stars | ⭐1,897（2026-12-17 快照） |
| License | MIT |
| Language | C# |
| 最新版本 | v0.5.7（2026-12-16） |
| 收錄日期 | 2026-12-17 |
