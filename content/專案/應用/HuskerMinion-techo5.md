---
title: TECHO5
slug: HuskerMinion-techo5
created: '2026-12-22'
updated: '2026-12-22'
stars: 1723
language: zh-TW
topics:
- privacy
- embedded-AI
- 語音辨識
- self-hosted
---

# TECHO5

> ⭐1.7k · 把 Amazon Echo Show／Dot 等舊智慧音箱刷成 Alpine Linux＋單一 Go 常駐程式的開源韌體：拿掉 Fire OS 與 Alexa，變成本地 Home Assistant 語音衛星，裝置端喚醒詞、觸控螢幕、A/B 安全更新，語音不再送到 Amazon。

## 快速導航

- 🔒 [[privacy]] — 無 Amazon 帳號、無 Amazon 雲端，語音只送到自己的 Home Assistant
- 🔌 [[embedded-AI]] — 在 MT8163 等老舊 SoC 上跑 microWakeWord 裝置端喚醒詞
- 🎙 [[語音辨識]] — 喚醒後交給 Home Assistant Assist 管線（本地 STT／LLM 可選）
- 🏠 [[self-hosted]] — 與自架 Home Assistant、Music Assistant、Immich 整合

## 是什麼

TECHO5（Tech Echo 5）是個人開發者 HuskerMinion 的 MIT 授權開源專案，起點是 Echo Show 5，現在支援 Echo Show 5／8（1、2 代）、Echo Spot、Echo Dot 2～5 代、Echo Pop、Echo Input，以及 Lenovo ThinkSmart View、Skylight Calendar 等裝置；姊妹專案 TECHO5 Panel 則以 Android App 形式支援 Meta Portal 與平板（免解鎖）。它把原廠 Fire OS（Android）與 Alexa 換成小型 Alpine Linux，再由一支 Go 寫成的 `echod` 常駐程式負責音訊、喚醒詞、螢幕、觸控、相機、藍牙與更新。

架構分四層：解鎖後的 bootloader＋重編的核心（LineageOS 4.9 核心或新移植機種的 mainline 核心）與挑選開機槽的救援系統；Alpine Linux 安裝在兩個唯讀 A/B 槽，搭配「試開—確認」開機計數；`echod` 一支程式包辦所有裝置功能；對 Home Assistant 則透過原生 ESPHome API 呈現為語音衛星、媒體播放器、相機、更新實體與設定。`echod` 源自 Yuri Gelfand 的 EchoLocal（把 Echo Dot 2 變成 ESPHome 衛星），喚醒詞引擎與音訊客戶端仍大量沿用其程式碼。

它本身不是 LLM 專案，但在知識庫中代表「把語音 AI 從雲端搬回家」的一條實作路線：喚醒詞在裝置上跑，語音進入你自己的 Home Assistant 管線，後端可以是本地 Whisper STT、本地或雲端 LLM 對話代理（社群 mira-app 就是為每台 Echo 配一個 LLM 角色）。作者明言這是 hobby project 而非產品，刷機前必須先用他人提供的漏洞解鎖 bootloader，並自行承擔變磚風險。

## 核心特色

- **Home Assistant 語音衛星**：同時兩個喚醒詞、各綁一個 Assistant；內建 Alexa、Okay Nabu、Hey Jarvis 等 11 個，或用 wakesmith 訓練自己的；免喚醒詞直接說「stop」停鬧鐘／音樂。
- **完全去 Amazon**：無 Alexa、無 Amazon 帳號與雲端；只要 HA 管線是本地的，斷網仍可語音控制。
- **實用螢幕**：時鐘天氣、正在播放（封面＋歌詞）、HA 儀表板、攝影機、行事曆、計時器、雨量雷達與天氣警報；13 種主題、16 種時鐘、15 種語言。
- **音樂與通話**：Music Assistant（Sendspin）、AirPlay 2、Spotify Connect、DLNA、藍牙、網路電台；裝置間廣播／通話／Drop In，SIP 電話。
- **獨立運作的鬧鐘**：HA 掛掉也會響，可選鬧鐘前 20 分鐘的螢幕日出喚醒。
- **安全 A/B 更新**：簽章 release 從 HA 更新卡安裝到備用槽，新版開機失敗自動回滾；簽章 add-on 目錄。
- **預設安全**：SSH 預設關閉且僅金鑰登入、網頁預設關閉、防火牆只開必要埠、相機僅在被觀看時啟用。
- **愛護快閃記憶體**：Show 8 2 代每天約寫入 35 MB，延長老裝置壽命。

## 怎麼用

```bash
# 1. 先依官方指南解鎖裝置（各機型解鎖工具為第三方作品，例如 amonet-cronos / kaeru）
#    新手入口：docs/getting-started.md
#    Echo Show 5／Show 8 1 代：docs/show-quick-start.md（四步驟）

# 2. 取得最新 release（含韌體映像與安裝腳本）
gh release download --repo HuskerMinion/techo5 --pattern '*'
#    或瀏覽 https://github.com/HuskerMinion/techo5/releases/latest

# 3. 依機型指南刷入 Alpine Linux＋echod，開機後裝置會以 ESPHome 裝置出現
#    在 Home Assistant：設定 → 裝置與服務 → 新增整合 → ESPHome → 輸入裝置 IP

# 4.（選用）透過 SSH 維護——預設關閉，需在設定頁開啟並放入公鑰
ssh root@<echo-ip>
```

使用要點：

- 二手 Echo Show 8 請以標籤上的型號判斷世代（C7H6N3 為 1 代、A8H3N2 為 2 代）。
- 收音品質取決於 HA 的 STT，而非麥克風；可在 HA 調整增益、混音與降噪。
- 刷機前務必備份，保留 TWRP 作為回原廠的退路；購物與 Alexa Skills 等雲端服務將無法使用。

## 跟其他方案的關係

| 方案 | Stars | 定位 | 硬體 | 與 LLM 的關係 |
|------|-------|------|------|---------------|
| **TECHO5** | ⭐1.7k | Echo 替代韌體（Alpine＋Go） | 舊 Echo Show／Dot、ThinkSmart View | HA Assist 管線可接本地 STT／LLM |
| EchoLocal | — | TECHO5 的前身，Echo Dot 2 ESPHome 衛星 | Echo Dot 2 | 同上 |
| View Assist Companion App | — | 原廠系統上跑的 HA 衛星 App | Android 裝置 | 同上 |
| [[homeassistant-ai-ha-mcp\|HA-MCP]] | ⭐6.0k | Home Assistant MCP server | 無（軟體） | 讓 LLM Agent 直接控制 HA |
| [[seemoo-lab-openhaystack\|OpenHaystack]] | ⭐15.0k | 逆向 Apple Find My 網路 | micro:bit／ESP32 | 無，同屬「取回硬體主控權」案例 |

簡單說：TECHO5 是「語音入口」的硬體層，HA-MCP 是「讓 LLM 操作家庭」的控制層，兩者都透過 Home Assistant 串起來；想要不依賴 Alexa 的本地語音助理，又剛好有閒置 Echo，TECHO5 是目前覆蓋機型最廣的選擇。

← [[privacy]] · [[embedded-AI]] · [[語音辨識]] · [[self-hosted]] · [[homeassistant-ai-ha-mcp]] · [[seemoo-lab-openhaystack]] · [[Gamer92000-echo-dot-assist]]

## 來源

- GitHub: <https://github.com/HuskerMinion/techo5>
- 安裝入門：<https://github.com/HuskerMinion/techo5/blob/main/docs/getting-started.md>
- 方案比較：<https://github.com/HuskerMinion/techo5/blob/main/docs/comparison.md>
- 原始 README: `raw/2026-12-22-HuskerMinion-techo5.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | [HuskerMinion/techo5](https://github.com/HuskerMinion/techo5) |
| Stars | ⭐1,723（2026-12-22 快照） |
| License | MIT |
| Language | Go |
| 版本 | v1.6.85（2026-12-21 release） |
| 收錄日期 | 2026-12-22 |
