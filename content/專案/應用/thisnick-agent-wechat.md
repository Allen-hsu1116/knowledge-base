---
title: "Agent WeChat"
slug: "thisnick-agent-wechat"
created: "2026-12-29"
updated: "2026-12-29"
stars: 3549
language: "Rust"
topics: ["AI-Agent", "MCP", "privacy", "wechat", "openclaw-plugin"]
---

# Agent WeChat

> ⭐3.5k · Rust · 開源非官方微信客戶端：桌面 App、`wx` CLI、HTTP／WebSocket API 與 OpenClaw 外掛共用同一個 Rust daemon，讓 AI Agent 直接收發微信，不需跑官方微信。

## 快速導航

- 🤖 [[AI-Agent]] — 把個人微信帳號變成 Agent 可呼叫的通道與工具集
- 🦞 [[openclaw]] — 官方 OpenClaw 外掛 `@agent-wechat/agent-wechat`，提供 21 個 `wechat_*` 工具
- 🔐 [[privacy]] — 帳號憑證留在自有裝置；但非官方客戶端有被騰訊限制帳號的風險
- 🦀 [[rust-lang-rust]] — 協定層為純 Rust、可編譯成 wasm32

## 是什麼

Agent WeChat 是一個以 Rust 從協定層直接與微信伺服器溝通的開源微信客戶端，參考官方 WeChat for Linux 的實作，目標是把完整的微信功能搬到桌面、命令列、HTTP API 和 AI Agent。它的賣點是「不靠官方 App、也不靠 RPA」：沒有 GUI 點擊、無障礙樹爬取、VNC 容器或 Windows DLL／記憶體 hook，所以不會因官方客戶端更新而大面積壞掉。

架構上，所有入口（桌面／Web App、`wx` CLI、OpenClaw、自訂腳本）都打到同一個 `wechat-hub` Rust daemon 的 HTTP、SSE 與 Calls WebSocket；daemon 管理微信 profile、憑證、工作與事件。想更底層的人可直接用 crates.io 上的 `wechat-protocol`（純 Rust、無 OpenSSL、可編譯 `wasm32-unknown-unknown`）在 Node.js／WebAssembly 或自己的原生 App 裡跑，不必常駐 daemon。

與 LLM 的交集在 OpenClaw 外掛：Agent 可收多模態訊息（文字、圖片視覺、語音轉寫與原生語音、影片／檔案、貼圖）、接語音通話，並透過結構化工具查歷史、搜尋、轉發、管理聯絡人。DM 與群組 allowlist **預設關閉**，需手動開啟，屬於「先封鎖再授權」的設計。授權條款為 MIT，但明確聲明與騰訊無關，微信條款仍適用、帳號可能因使用非官方客戶端被限制。

## 核心特色

- **免官方 App、免 RPA**：Rust 直接講微信協定，不做畫面點擊或記憶體注入，抗客戶端改版。
- **功能覆蓋廣**：私訊／群組、引用、@、接龍、拍一拍、撤回、公眾號文章轉 Markdown、原圖原影片、SILK 語音、視頻號串流、1:1 與群組音視訊通話、朋友圈、收藏、轉帳與紅包狀態、聯絡人隱私設定。
- **四種入口共用一個後端**：桌面 App、`wx` JSON CLI、HTTP／SSE／WebSocket API、OpenClaw 外掛功能一致，另有 scoped API token、事件串流、headless 通話 session、離線 profile 讀取。
- **OpenClaw Agent 工具組**：21 個結構化工具（`wechat_history`、`wechat_search`、`wechat_media`、`wechat_forward`、`wechat_contacts`、`wechat_call`、選用 `wechat_archive_*` 等），支援 `@mention` 觸發門檻與 DM／群組白名單。
- **相容官方 Linux profile**：可在官方 App 關閉時原地讀寫 WeChat for Linux 資料（一次一個 writer），也可獨立運行。
- **可嵌入的 Rust crates**：`wechat-protocol`、`wechat-profile`、`wechat-calls`、`wechat-media`、`wechat-hub`，已有 LiteTalk（SwiftUI iPhone）、whochats（GPUI 桌面）等衍生客戶端。
- **無帳號模擬器**：內建合成聊天與媒體的 simulator，可先試 UI 不碰真帳號；專案聲明無遙測。

## 怎麼用

### 桌面 App

從 GitHub Releases 下載安裝檔（已內含 UI、`wx` CLI 與 FFmpeg），選「Use this device」建立本機 hub，新增 profile 後用手機確認登入。

### CLI 與 HTTP API

```bash
npm install -g --allow-scripts=@agent-wechat/cli @agent-wechat/cli
wx serve

# 另開終端機
wx auth login            # 或加 --official 掛載已備份且關閉的官方 Linux profile
wx chats list
wx messages send CHAT_ID --text "Hello from wx"
wx moments list --limit 10
wx events --watch
```

語音／影片功能需在 daemon 主機安裝 FFmpeg；另有 pnpm、預編譯 binary、Docker 等安裝方式。

### 接上 OpenClaw

```bash
openclaw plugins install @agent-wechat/agent-wechat
```

依官方 OpenClaw setup 文件挑選帳號並設定 DM／群組 allowlist（預設全關）。

### 不用帳號先試

```bash
pnpm install --frozen-lockfile
pnpm client:dev   # 對內建模擬器跑 UI
```

### 使用前提醒

本次僅擷取 README 與 metadata 整理，未實際登入或測試。這是非官方客戶端，建議用非主力帳號評估；開放 Agent 自動回覆前，務必收緊 allowlist 與 `@mention` 門檻，避免 Agent 在群組亂發言或洩漏聊天內容。

## 跟其他方案的關係

| 方案 | 定位 | 微信接入方式 | 適用情境 |
|------|------|--------------|----------|
| Agent WeChat | 非官方微信客戶端＋Agent 通道 | Rust 直接實作協定，桌面／CLI／API／OpenClaw 共用 | 想要個人微信完整功能（通話、朋友圈、收藏）並給 Agent 用 |
| [[openclaw]] | 個人助手框架，25+ 頻道 | 透過頻道外掛（Agent WeChat 即其官方微信外掛之一） | Agent 本體，需要搭配通道 |
| [[zhayujie-CowAgent\|CowAgent]] | Agent Harness＋9+ 通道 | 微信、公眾號、企業微信等通道整合 | 一站式聊天機器人，重 Agent 邏輯 |
| [[langbot-app-LangBot\|LangBot]] | 多平台 IM 機器人平台 | 個人微信與公眾號、企業微信適配器 | 要 RAG、視覺化工作流、多平台同時部署 |
| [[AstrBotDevs-AstrBot\|AstrBot]] | IM 優先 Agent 平台 | 微信公眾號、企業微信等 | 插件生態與 WebUI 管理 |
| [[danieldaeschle-rusty-teams\|Rusty Teams]] | 非官方原生 Teams 客戶端 | Rust＋GPUI，本地 MCP 預設關閉 | 同類思路：非官方 IM 客戶端內建 Agent 介面 |

簡單說，CowAgent／LangBot／AstrBot 是「Agent 平台順便接微信」，Agent WeChat 則是「把微信客戶端本身做成可程式化 API」，兩者可以互補——上層用 Agent 框架，下層用 Agent WeChat 當通道。和 Rusty Teams 一樣，它代表「非官方 IM 客戶端＋Agent 介面」這類新興做法，共同風險都是平台條款與帳號封鎖。

## 相關概念

← [[AI-Agent]] · [[openclaw]] · [[MCP]] · [[privacy]] · [[rust-lang-rust]] · [[danieldaeschle-rusty-teams]]

## 來源

- GitHub：https://github.com/thisnick/agent-wechat
- 官方文件：https://thisnick.github.io/agent-wechat/
- README 快照：`raw/2026-12-29-thisnick-agent-wechat.md`
- Metadata 快照：`raw/2026-12-29-thisnick-agent-wechat.metadata.json`（最新 release v4.18.0，2026-12-26）

---

| 欄位 | 內容 |
|---|---|
| GitHub | https://github.com/thisnick/agent-wechat |
| Stars | ⭐3,549（2026-12-29 擷取） |
| License | MIT |
| Language | Rust（另有 TypeScript／JavaScript） |
| 收錄日期 | 2026-12-29 |
