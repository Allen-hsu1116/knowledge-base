---
title: anarlog
slug: fastrepl-anarlog
created: '2026-12-19'
updated: '2026-12-19'
stars: 10571
language: zh-TW
topics:
- 語音辨識
- privacy
- MCP
- self-hosted
---

# anarlog

> ⭐10.6k · 本地優先、免 Bot 入會的開源 AI 會議筆記本：裝置錄音＋本地 Whisper 轉錄、SQLite 存筆記、BYOK／Ollama 摘要，內建 CLI＋MCP 讓 Agent 讀會議紀錄；Granola 的開源替代品。

## 快速導航

- 🎙 [[語音辨識]] — 裝置端 Whisper／Soniqo／Apple Speech 轉錄，與摘要用的 LLM 分開設定
- 🔒 [[privacy]] — 筆記與逐字稿存在本機 SQLite，雲端功能皆為可選
- 🔌 [[MCP]] — `anarlog mcp` 以 stdio 提供本地 MCP server，不開 port
- 🏠 [[self-hosted]] — 可搭配 Ollama／LM Studio 讓摘要與對話完全在本機執行

## 是什麼

anarlog（前身 Hyprnote，曾短暫改名 char）是 fastrepl 開發的開源 AI 會議筆記工具，定位是 Granola 的開源替代品。它不派 Bot 加入 Zoom／Meet／Teams，而是直接擷取本機的麥克風與系統音訊，因此參與者清單上不會多出一個「筆記機器人」。

轉錄與摘要被拆成兩個獨立階段：音訊 → 逐字稿可以用裝置端模型（Apple Silicon 上的 Soniqo／Apple Speech 即時轉錄，或 Whisper 批次轉錄）、本地轉錄伺服器或自選供應商；逐字稿 → 摘要／標題／對話則可以用自己的 API key、任何 OpenAI 相容本地伺服器（Ollama、LM Studio），或付費的 Anarlog Cloud。筆記、逐字稿存在本地 SQLite，錄音是本地檔案，隨時可匯出 Markdown。

2.0 版把 Tauri＋系統 WebView 外殼換成以 Zed 團隊的 GPUI 打造的原生 Rust UI。官方 macOS 量測：5,000 筆筆記清單的冷啟動從 4,404.8 ms 降到 248.7 ms，閒置記憶體從 985.1 MiB 降到 52.2 MiB。社群版為 MIT 授權，`enterprise/` 目錄下的企業元件則是商業授權。

## 核心特色

- **免 Bot 入會**：直接擷取裝置音訊，不會在會議中出現訪客帳號。
- **轉錄／摘要解耦**：兩段各自選模型，可「本地轉錄＋雲端摘要」或全本地。
- **本地資料格式**：SQLite＋本地錄音檔，可隨時匯出 Markdown；無 Pro 時只存本機。
- **BYOK 與本地 LLM**：自帶 API key，或接 Ollama／LM Studio 等 OpenAI 相容端點。
- **CLI＋MCP 合一**：`anarlog` 執行檔同時是 CLI 與本地 MCP server，直接讀桌面 App 的資料庫，讓 Coding Agent 搜尋、讀取會議內容。
- **原生 GPUI 介面**：2.0 起改 Rust 原生 UI，啟動與記憶體大幅改善。
- **跨平台**：macOS 15+ 正式版；Windows、Linux（APT、AppImage、Arch PKGBUILD）為 Beta。
- **附 Agent Skill**：`skills/anarlog` 發布給 Agent 使用 CLI／MCP 的技能說明。

## 怎麼用

### 安裝

```bash
# macOS 15+
brew install --cask anarlog

# Debian / Ubuntu（Beta）：先加入官方 APT 簽章 repo，再安裝
sudo apt update && sudo apt install anarlog
```

Windows 安裝檔與 macOS DMG 在 anarlog.so/download；每個 release 都附 SHA-256 checksum。

### 接上 MCP（讓 Agent 讀會議紀錄）

```bash
# 直接下載版可在 Settings → Integrations → CLI & MCP 安裝；App Store 版需自行編譯
cargo install --locked --path apps/cli
anarlog --version
```

```json
{
  "mcpServers": {
    "anarlog": { "command": "anarlog", "args": ["mcp"] }
  }
}
```

### 使用界線

- 即時裝置端轉錄需支援的 Apple Silicon Mac；Intel Mac 需改用本地轉錄伺服器或外部供應商。
- x86-64 上的 Whisper 需 CPU 支援 AVX2／FMA／F16C／BMI2，且為批次而非即時。
- Pro 版 CloudSync 預設開啟、雲端位於美國；官方明說未取得 SOC 2、ISO 27001、HIPAA，受規範環境需自行評估。
- 錄製他人發言前，仍須依當地法規取得同意，本地處理不等於免告知。

## 跟其他方案的關係

| 方案 | 會議 Bot | 資料存放 | 轉錄／AI | 開源 |
|---|---|---|---|---|
| anarlog | 無，擷取裝置音訊 | 本地 SQLite | 裝置端／本地伺服器／BYOK／可選雲端 | MIT |
| [[Zackriya-Solutions-meetily\|Meetily]] | 無 | 本地 | Whisper／Parakeet＋Ollama | 是 |
| [[OpenWhispr-openwhispr\|OpenWhispr]] | 無 | 本地為主 | Whisper／Parakeet 聽寫＋會議轉錄 | 是 |
| Granola | 無 | Granola 帳號（AWS US） | Granola 雲端，不能 BYOK | 否 |
| Otter | 可選 Notetaker 入會 | Otter 工作區（AWS） | Otter 雲端 | 否 |

anarlog 與 Meetily 都走「本地優先會議助手」路線；anarlog 的差異是 GPUI 原生介面、完整的 BYOK 路由，以及把本地資料庫直接以 MCP 開放給 Agent，適合想讓 Claude Code／Codex 引用會議脈絡的使用者。官方也坦承 Otter 能代你出席、Granola 有成熟團隊工作區與合規報告，是它尚未追上的地方。

## 相關概念

← [[語音辨識]] · [[privacy]] · [[MCP]] · [[self-hosted]] · [[Whisper]] · [[Zackriya-Solutions-meetily]]

## 來源

- [GitHub](https://github.com/fastrepl/anarlog)
- [官方文件](https://docs.anarlog.so)
- [Rebuilding Anarlog in GPUI](https://anarlog.so/blog/rebuilding-anarlog-in-gpui/)
- [MCP for agents](https://docs.anarlog.so/agents/mcp)
- 原始快照：`raw/2026-12-19-fastrepl-anarlog.md`

---

| 欄位 | 內容 |
|---|---|
| GitHub | https://github.com/fastrepl/anarlog |
| Stars | 10,571（2026-12-19 快照） |
| License | MIT（社群版）；enterprise/ 為商業授權 |
| Language | Rust |
| 收錄日期 | 2026-12-19 |
