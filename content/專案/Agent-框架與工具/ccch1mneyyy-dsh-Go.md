---
title: "DSH Go"
slug: ccch1mneyyy-dsh-Go
created: 2026-12-07
updated: 2026-12-07
stars: 39616
language: zh-TW
topics: ["AI-Agent", "Coding-Agent-CLI", "harness-engineering", "computer-use-agent", "mobile"]
---

# DSH Go

> ⭐39.6k · 把 DeepSeek Harness 裝進口袋的社群版手機 App：Android 內建 Linux 環境在本機跑 DSH 引擎，也能透過 SSH／DSHarness Remote 遙控電腦上的 DSH，附手機操控與桌寵。

## 快速導航

- 🧩 [[deepseek-ai-deepseek-harness|DeepSeek Harness]] — DSH Go 在手機上跑的就是這個 Harness 引擎
- 🤖 [[AI-Agent]] — 聊天、工具審批、插件卡片與手機操控的 Agent 客戶端
- 💻 [[Coding-Agent-CLI]] — 把終端 Coding Agent 帶到手機與平板
- 📱 [[computer-use-agent]] — 開啟無障礙權限後讓本機引擎讀螢幕、點按與輸入
- 🧱 [[harness-engineering]] — 引擎、主機、插件與審批流程的分層設計

## 是什麼

DSH Go 是 [[deepseek-ai-deepseek-harness|DeepSeek Harness（DSH）]] 的**非官方社群手機客戶端**，用 Flutter（Dart）寫成，Android 版已正式發布，iOS 版仍在開發與真機測試（需自行在 Mac 簽名編譯），鴻蒙版也在推進。它在 2026-10-30 拿下 Trendshift 全語言日榜第一，短短一個多月衝到近 4 萬星。

它的核心賣點是「**本機運行，也能遙控電腦**」：App 內可一鍵安裝 Ubuntu、Node.js 與 DSH 執行環境（PRoot 相容啟動，免 Root、免 Termux），讓 DSH 引擎直接跑在手機上；也能透過 SSH 或李國宝的 DSHarness Remote 連到電腦／伺服器上的 DSH，一鍵切換主機接著用。要注意「本機運行」指的是 Harness 引擎在手機上，**模型請求仍送到你設定的提供方**，不是離線模型。

除了聊天介面，DSH Go 還做了不少「手機原生」的體驗：回覆中途插話與排隊訊息、過程自動折疊、和官方網頁版一鍵切換、分享卡與端到端加密的對話回放連結、橫屏／平板排版、主題色與 Deepy／鯨娘兩隻會陪你工作的桌寵。進階則有原生插件介面 SDK，以及「手機操控」——讓本機引擎看螢幕幫你點，並提供三檔確認與敏感操作保護。

## 核心特色

- **手機本機跑 Harness**：App 內建 Linux 環境（Ubuntu + Node.js + DSH），約需 1 GB 空間，免 Root、免 Termux；開發者選項可改直接啟動。
- **遙控電腦上的 DSH**：支援 SSH 與 [DSHarness Remote](https://github.com/liguobao/ds-harness-remote)，可在本機與遠端主機間切換；遠端模式功能有部分限制（如只支援圖片附件）。
- **插話與打斷**：生成中可排隊訊息並「立即發送」，完成的工具過程折疊成一行，支援工具審批與提問、語音輸入、圖片。
- **手機操控（Phone Control）**：開啟無障礙權限後由本機引擎讀螢幕、點按、輸入，三檔確認；不打擾模式需 Android 14+ 與 Shizuku 或自連 ADB。
- **原生插件介面**：插件可提供原生工具卡、表單與面板，倉庫附 `sdk/plugin-kit`（MIT）與範例。
- **分享與回放**：回覆一鍵做成分享卡，整段對話生成端到端加密的回放連結（金鑰只在連結裡）。
- **外觀與在地化**：六套主題、跟隨桌布配色、四款桌面圖示、中英介面、Deepy／鯨娘桌寵與 Live2D 夥伴製作文件。

## 怎麼用

一般使用者直接從 Release 下載 APK（Android 8.0+，常見手機選 arm64）：

```text
1. 到 https://github.com/ccch1mneyyy/dsh-go/releases/latest 下載 arm64 APK
2. 首次啟動選「在本機安裝執行環境」或「連接遠端主機」
3. 為主機設定模型提供方與憑證，開始對話
```

從原始碼建置（Linux x86_64，腳本會安裝 JDK 17、Flutter 與 Android SDK/NDK）：

```bash
git clone https://github.com/ccch1mneyyy/dsh-go.git
cd dsh-go
bash tooling/setup-toolchain.sh
source tooling/env.sh
bash runtime/build-runtime.sh arm64-v8a
DSH_BETA_TOKEN_FILE= bash tooling/build-apk.sh -f arm64 --keep-daemon
# 產物：app/build/app/outputs/flutter-apk/app-arm64-release.apk
```

⚠️ 「發送匿名使用統計」預設開啟，可在「設定 → 隱私與分享」關閉；開啟手機操控時螢幕文字或截圖可能送給模型，不建議在存有支付資訊的裝置上解除限制。本頁依 README 整理，未實機測試。

## 跟其他方案的關係

| 方案 | 定位 | 與 DSH Go 的差異 |
|---|---|---|
| DSH Go | DSH 的社群手機客戶端 | 手機本機跑 Harness 引擎 + 遙控電腦 + 手機操控 |
| [[deepseek-ai-deepseek-harness\|DeepSeek Harness]] | 官方開源 Agent Harness | DSH Go 的底層引擎；官方提供 Web + Headless，DSH Go 補上手機原生體驗 |
| [[esengine-DeepSeek-Reasonix\|DeepSeek Reasonix]] | DeepSeek 生態的 Agent 工具 | 同屬 DeepSeek 周邊；DSH Go 專注行動端客戶端 |
| [[anthropics-claude-code\|Claude Code]]／[[openai-codex\|Codex CLI]] | 桌面終端 Coding Agent | 官方有遠端／雲端用法；DSH Go 直接把引擎裝進 Android |
| [[ccch1mneyyy-dsh-TUI\|dsh-TUI]] | 同作者的 DSH 終端介面 | 電腦用 TUI、手機用 DSH Go，吉祥物共用 |
| [[Lakr233-vphone-cli\|vphone-cli]] | 手機虛擬化／操控工具 | 偏 iOS 裝置操控；DSH Go 的手機操控是 Agent 功能的一部分 |

← [[deepseek-ai-deepseek-harness]] · [[AI-Agent]] · [[Coding-Agent-CLI]] · [[computer-use-agent]] · [[harness-engineering]] · [[ccch1mneyyy-dsh-TUI]]

## 來源

- GitHub：https://github.com/ccch1mneyyy/dsh-Go
- 官網下載頁：https://go.chimneys.ai/download
- 遠端協定：https://github.com/liguobao/ds-harness-remote
- Raw 檔案：`raw/2026-12-07-ccch1mneyyy-dsh-Go.md`
- API metadata：`raw/2026-12-07-ccch1mneyyy-dsh-Go.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/ccch1mneyyy/dsh-Go |
| **Stars** | ⭐39,616 |
| **License** | AGPL-3.0（`sdk/`、`examples/` 為 MIT；名稱、標識與吉祥物不在授權範圍） |
| **Language** | Dart（Flutter，另含 Kotlin／Swift） |
| **收錄日期** | 2026-12-07 |
