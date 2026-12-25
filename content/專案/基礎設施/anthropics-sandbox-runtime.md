---
title: Anthropic Sandbox Runtime
slug: anthropics-sandbox-runtime
created: '2026-12-25'
updated: '2026-12-25'
stars: 8365
language: TypeScript
topics:
- sandbox
- MCP
- Coding-Agent-CLI
- prompt-security
---

# Anthropic Sandbox Runtime（srt）

> ⭐8.4k · Claude Code 背後的輕量沙箱工具：不用容器，直接用 OS 原生機制（macOS `sandbox-exec`、Linux bubblewrap、Windows 專用帳號＋WFP）加上 proxy 網路過濾，限制任意程序的檔案讀寫與對外連線；`srt "指令"` 一行就能把 Agent、MCP Server 或 bash 指令關起來。

## 快速導航

- 🧱 [[sandbox]] — OS 層沙箱的代表實作：檔案＋網路「雙重隔離」
- 🔌 [[MCP]] — 最典型用法是把本機 MCP Server 包進 `srt`，限制它能寫哪、能連哪
- 💻 [[anthropics-claude-code\|Claude Code]] — 原本就是為 Claude Code 的 sandbox 功能開發
- 🛡 [[prompt-security]] — 就算 Agent 被 prompt injection，也偷不到 `~/.ssh`、連不到攻擊者網域

## 是什麼

Sandbox Runtime（指令名 `srt`）是 Anthropic 開源的 Beta 研究預覽版，原本為 [[anthropics-claude-code\|Claude Code]] 打造，用來讓 Agent 在「少一點權限詢問、但更安全」的前提下自主工作。它不需要 Docker：macOS 用動態產生的 Seatbelt 設定檔、Linux 用 bubblewrap＋網路命名空間、Windows（alpha）則讓程序以專用的 `srt-sandbox` 本機帳號執行，搭配 Windows Filtering Platform 出口防火牆。

它的核心理念是 **secure-by-default 的雙重隔離**：只做檔案隔離，被入侵的程序可以把 SSH 金鑰經網路送出去；只做網路隔離，程序可以改你的 shell 設定來逃脫。所以兩者都要。寫入預設全禁、只開白名單路徑；讀取預設開放、可用 deny-then-allow 封鎖敏感區；網路預設全禁，所有流量都被導向宿主上的 HTTP／SOCKS5 proxy，依網域白名單／黑名單放行。

除了 CLI，它也是一個 npm 函式庫（`SandboxManager`），可在你自己的 Agent 中包裝每條指令、追蹤違規事件、用 ask callback 動態詢問使用者要不要放行某網域，甚至以 `--control-fd` 在指令執行中即時更新網路規則。社群工具也開始直接拿它當底層，例如 [[kalil0321-reverse-api-engineer\|Reverse API Engineer]] 的 `--sandbox` 模式。

## 核心特色

- **免容器、跨平台**：macOS Seatbelt、Linux bubblewrap＋seccomp BPF、Windows 專用帳號＋WFP＋ACL，限制作用於整棵程序樹。
- **網路白名單 proxy**：HTTP/HTTPS 與其他 TCP 皆經 proxy 判斷網域；還會檢查解析後的 IP，防止允許的網域被指向 loopback、link-local 或本機位址。
- **強制保護路徑**：即使 `allowWrite: ["."]`，`.bashrc`、`.zshrc`、`.gitconfig`、`.git/hooks/`、`.mcp.json`、`.vscode/`、`.claude/commands/` 等一律禁寫，防止藉設定檔逃逸。
- **違規監控與歸因**：macOS 直接讀系統 sandbox violation log；可依 `commandId` 把違規事件對應到每次 tool call，在 Claude Code 裡就是觸發權限提示的來源。
- **動態授權**：ask callback 可回傳 `{ allow: false, reason }`，把拒絕原因寫進 `<sandbox_violations>` 讓模型知道該怎麼改；每條指令也能註冊自己的臨時網域白名單。
- **TLS 終止（實驗）**：可在程序內終止 HTTPS 以過濾解密後的請求、注入憑證（含 AWS SigV4），對憑證釘選的客戶端可排除。
- **`srt proxy` 模式**：只跑 proxy，把放行決策交給外部 decider 程序，適合工作負載跑在別處的架構。

## 怎麼用

```bash
# 安裝（請裝在任何可寫路徑之外，例如 global prefix）
npm install -g @anthropic-ai/sandbox-runtime

# 基本用法
srt "curl anthropic.com"        # 白名單內 → 成功
srt "curl example.com"          # → Connection blocked by network allowlist
srt "cat ~/.ssh/id_rsa"         # → Operation not permitted
srt --settings ./srt-settings.json npm install
```

設定檔 `~/.srt-settings.json`：

```json
{
  "filesystem": {
    "denyRead": ["~/.ssh"],
    "allowWrite": [".", "/tmp"],
    "denyWrite": [".env"]
  },
  "network": {
    "allowedDomains": ["api.github.com", "registry.npmjs.org"],
    "deniedDomains": []
  }
}
```

把 MCP Server 關進沙箱（`.mcp.json`）：

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "srt",
      "args": ["npx", "-y", "@modelcontextprotocol/server-filesystem"]
    }
  }
}
```

使用要點：

- 允許 `github.com` 這種大網域等於允許「推到任意 repo」，仍有資料外洩路徑；README 也提醒 domain fronting 可能繞過。
- 開放 `/var/run/docker.sock` 等 Unix socket 幾乎等於交出主機；`enableWeakerNestedSandbox`、`allowAppleEvents` 會大幅削弱隔離。
- 設定檔存在但空白或格式錯誤時，`srt` 會直接報錯退出，而不是默默退回預設值。
- 仍是 Beta 研究預覽，API 與設定格式可能變動。

## 跟其他方案的關係

| 方案 | Stars | 隔離層級 | 需要容器／VM | 適合場景 |
|------|-------|----------|-------------|----------|
| **Sandbox Runtime** | ⭐8.4k | OS 原生（Seatbelt／bubblewrap／WFP） | 否 | 本機 Coding Agent、MCP Server、單條指令 |
| [[pydantic-monty\|Monty]] | ⭐9.9k | 語言層（Rust Python 直譯器） | 否 | AI 生成的 Python 片段、Code Mode |
| [[NVIDIA-OpenShell\|OpenShell]] | ⭐10.6k | 容器＋執行期政策 | 是 | 整個 Agent 工作環境、憑證代理 |
| [[cubesandbox\|CubeSandbox]] | ⭐5.2k | KVM MicroVM | 是 | 雲端大規模程式碼執行 |
| [[volcengine-OpenSandbox\|OpenSandbox]] | ⭐10.4k | Docker／K8s | 是 | 平台型沙箱服務 |
| [[trycua-cua\|CUA]] | — | 桌面 VM | 是 | Computer-Use Agent |

簡單說：Sandbox Runtime 走的是「**你本機上的真實程序，但被 OS 關起來**」的中間路線——比 Monty 能跑的東西多（任何指令都行），又比容器／VM 輕量得多（不用 image、毫秒啟動）。對在自己電腦上跑 Claude Code、Codex 或各種 MCP Server 的人，它是最容易導入的一層防護。

## 相關概念

← [[sandbox]] · [[MCP]] · [[prompt-security]] · [[Coding-Agent-CLI]] · [[anthropics-claude-code]] · [[harness-engineering]]

## 來源

- GitHub: <https://github.com/anthropics/sandbox-runtime>
- Claude Code Sandboxing 文件：<https://docs.claude.com/en/docs/claude-code/sandboxing>
- Anthropic 工程部落格：<https://www.anthropic.com/engineering/claude-code-sandboxing>
- 原始 README: `raw/2026-12-25-anthropics-sandbox-runtime.md`
- Metadata: `raw/2026-12-25-anthropics-sandbox-runtime.metadata.json`

---

| 項目 | 值 |
|------|-----|
| GitHub | [anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime) |
| Stars | ⭐8,365（2026-12-25 快照） |
| License | Apache-2.0 |
| Language | TypeScript |
| 最新版本 | v0.0.84（2026-12-18） |
| 建立日期 | 2025-10-20 |
| 收錄日期 | 2026-12-25 |
