---
title: Motty
slug: t8y2-motty
created: '2027-01-02'
updated: '2027-01-02'
stars: 6910
language: Go
topics:
- ssh-client
- sftp
- mcp
- ai-assistant
- self-hosted
---

# Motty

> ⭐6.9k · Go 寫的原生桌面 SSH 客戶端：終端、SFTP、端口轉發、VNC／RDP、資源監控與 AI 助理（Ask／Agent 模式＋風險審核閘門）同一視窗；內建可選 MCP server 讓外部 Agent 操作已授權主機，也有 Docker 瀏覽器版，Apache-2.0。

## 快速導航

- 🔌 [[MCP]] — 桌面 HTTP MCP 與 `motty mcp-serve` stdio MCP，把 SSH 主機交給外部 Agent
- 🤖 [[AI-Agent]] — 終端內 Agent 可執行指令，有風險分級與人工核准
- 🏠 [[self-hosted\|自架]] — Docker 映像跑在 NAS／無頭伺服器，瀏覽器操作
- 🛡 [[prompt-security\|Prompt 安全]] — 送模型前遮蔽機密、網頁內容視為資料而非指令

## 是什麼

Motty 是 2026-10 才建立、兩個多月衝到近 7k 星的桌面 SSH 客戶端（中國開發者社群 HelloGitHub、LINUX DO 推薦）。它想取代「Termius／MobaXterm＋FileZilla＋VNC Viewer＋瀏覽器 ChatGPT」的多視窗工作流：一個 session 裡同時有 shell、SFTP 檔案面板、端口轉發規則、遠端桌面、主機資源監控，以及讀得到目前終端畫面的 AI 助理。

技術上它用 Go 寫在自家 Viva UI 框架上，透過 Metal／Direct3D／Vulkan 直接繪製——沒有 Electron、沒有 webview、沒有 JavaScript 層，閒置視窗不重繪。SSH、認證、SFTP、終端模擬、轉發、VNC（RFB）與 RDP 協定都是自己實作。另外提供 `t8y2/motty-web` Docker 映像，在 8090 port 提供瀏覽器版。

對 Agent 使用者來說，它最有意思的是「**把 SSH 主機安全地交給 Agent**」這件事：只有明確開放給 Agent 的主機才會出現在 MCP 工具裡，支援 observe／ask／allow-all 三段權限，長指令用背景 job（start／poll／stop）避免卡住對話。等於是 Claude Code、Codex 之類 Agent 操作遠端伺服器的一個有護欄的跳板。

## 核心特色

- **一窗整合**：終端（分割窗格、Mosh 漫遊）、SFTP 面板跟隨 shell 目錄、傳輸中心、本地／遠端／SOCKS5／HTTP CONNECT 轉發、VNC／RDP（可經 SSH 跳板）、CPU／記憶體／磁碟／網路監控儀表板。
- **主機管理與憑證安全**：群組、標籤、顏色；可從 OpenSSH config、PuTTY、MobaXterm 等 15 種來源匯入；密碼存 AES-256-GCM vault，金鑰在系統 secret store；連線前先驗 host key。
- **AI 助理 Ask／Agent 模式**：Ask 以可見終端為上下文回答；Agent 可在終端執行指令，經風險分級＋核准閘門；送模型前自動遮蔽金鑰、token、URL 內帳密；長對話只送最新輪次、控制在固定預算內。
- **MCP server（預設關閉）**：桌面 HTTP MCP 僅 loopback＋bearer token；`motty mcp-serve` 走 stdio 免 port 免 token；工具含 `list_hosts`、`terminal_start/poll/stop`、`terminal_open`、`forward_*`、`local_proxy_*`、serial console 控制。
- **加密備份與同步**：`.mottybak` 匯出；WebDAV／S3／GitHub Gist／Gitee／Gitea／GitLab 記錄級同步，使用 hybrid logical clock 與 90 天刪除墓碑避免互相覆蓋。
- **原生效能、多平台**：macOS（簽章公證）、Windows（含 Win7 SP1 可攜版）、Linux（deb／rpm／AppImage）、Docker amd64／arm64；無分析追蹤，只檢查更新。

## 怎麼用

### 安裝

```bash
brew install --cask motty            # macOS
scoop bucket add t8y2 https://github.com/t8y2/scoop-bucket
scoop install t8y2/motty             # Windows
```

### Docker 瀏覽器版（NAS／無頭主機）

```bash
docker run -d --name motty \
  -p 8090:8090 \
  -e 'MOTTY_PASSWORD=change-me' \
  -v motty-data:/data \
  t8y2/motty-web:latest
# 對外開放前務必加 TLS 並設 MOTTY_SECURE_COOKIES=1
```

### 讓 Agent 透過 MCP 操作主機

1. 在 Motty 把特定主機設為「開放給 Agent」。
2. 無視窗模式：讓 Agent 以 stdio 啟動 `motty mcp-serve`。
3. 或在設定開啟桌面 HTTP MCP（loopback＋token），選 observe／ask 權限。

### 使用界線

- 官方明說：**核准閘門是安全控制，不是沙箱**；不要讓 Agent 碰「下錯指令就不能接受」的主機。
- 沒有系統 secret store 時 vault 金鑰放在資料夾內，能複製該資料夾的人就能讀 vault。
- 從原始碼建置需同時 clone Viva 框架（獨立授權）。

## 跟其他方案的關係

| 方案 | Stars | 類型 | AI／MCP | 強項 | 授權 |
|------|-------|------|---------|------|------|
| **Motty** | ⭐6.9k | 原生 SSH 客戶端 | 內建助理＋HTTP／stdio MCP | 一窗整合、無 webview、主機級授權 | Apache-2.0 |
| [[wonderwhy-er-DesktopCommanderMCP\|Desktop Commander MCP]] | ⭐6.4k | MCP Server | 本機終端／檔案 | Agent 操作本機 | 見原頁 |
| [[ccch1mneyyy-dsh-TUI\|dsh-TUI]] | ⭐9.7k | Coding Agent 終端 UI | Agent 本體 | 串流思考、diff | 見原頁 |
| Termius／MobaXterm | — | SSH 客戶端 | 無或付費 AI | 成熟、跨裝置 | 商業 |
| Tabby／WindTerm | — | SSH 終端 | 無 | 開源、外掛 | 各異 |

Motty 與 Desktop Commander 互補：後者讓 Agent 操作「本機」，Motty 讓 Agent 在人類可視、可核准的前提下操作「遠端 SSH 主機」。

## 相關概念

← [[MCP]] · [[AI-Agent]] · [[self-hosted]] · [[prompt-security]] · [[wonderwhy-er-DesktopCommanderMCP]] · [[sandbox]]

## 來源

- GitHub: <https://github.com/t8y2/motty>
- 文件：<https://motty.page/en/docs>
- 原始 README: `raw/2027-01-02-t8y2-motty.md`
- Metadata: `raw/2027-01-02-t8y2-motty.metadata.json`

---

| 項目 | 值 |
|------|-----|
| GitHub | [t8y2/motty](https://github.com/t8y2/motty) |
| Stars | ⭐6,910（2027-01-02 快照） |
| License | Apache-2.0 |
| Language | Go |
| 最新版本 | v0.5.24（2027-01-01） |
| 收錄日期 | 2027-01-02 |
