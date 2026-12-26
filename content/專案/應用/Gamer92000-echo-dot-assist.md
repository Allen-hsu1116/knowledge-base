---
title: "echo-dot-assist"
slug: Gamer92000-echo-dot-assist
created: 2026-12-26
updated: 2026-12-26
stars: 3766
language: C
topics: ["privacy", "embedded-AI", "語音辨識", "home-assistant", "self-hosted"]
---

# echo-dot-assist

> ⭐3.8k · 把舊 Amazon Echo（Dot 2／3、Echo 2、Echo Show 5／8、Echo Input…）變成本地 Home Assistant 語音衛星：保留 Amazon 的麥克風前處理與喚醒詞引擎，只把 Alexa 換成一支小 C 常駐程式 `hassmic`（ESPHome／Wyoming），防火牆擋掉 Amazon 雲；非 LLM。

## 快速導航

- 🔒 [[privacy]] — 裝置被防火牆封鎖，永遠不跟 Amazon 通訊
- 🔌 [[embedded-AI]] — 在 MediaTek 晶片的舊 Echo 上跑裝置端喚醒詞與聲音偵測
- 🎙 [[語音辨識]] — 語音交給 Home Assistant Assist pipeline（STT → 對話 Agent → TTS）
- 🏠 [[homeassistant-ai-ha-mcp|ha-mcp]] — Home Assistant 生態；Echo 上的按鈕、燈環都變成 HA entity
- 📟 [[HuskerMinion-techo5|TECHO5]] — 同類 Echo 替代方案，但整套換成 Alpine Linux

## 是什麼

echo-dot-assist 的目標是「**讓舊 Echo 變成永遠不跟 Amazon 說話的 Home Assistant 語音衛星**」。它的思路跟換整套韌體不同：保留 Echo 最擅長的部分——Amazon 的麥克風陣列前處理與喚醒詞引擎，所以隔著房間、在自己播音樂時仍聽得到你——只把 Alexa 客戶端拿掉，換成 `hassmic` 這支小型 C daemon。Home Assistant 會把它自動發現成一台 ESPHome 裝置，不用寫 YAML、不用裝 add-on；也可以改當 Wyoming 衛星。

功能上幾乎複製了 Alexa 的體驗並加上本地化好處：多台 Echo 同時聽到時由它們在區網內自行仲裁只讓最近的回答、計時器與廣播、區網內 Drop In、Music Assistant（Sendspin）多房間音樂、藍牙喇叭（SBC／AAC／aptX HD）與 HA 藍牙 proxy、手機藍牙免持通話、煙霧警報與玻璃破碎聲偵測、耳語偵測、用 Wi-Fi 訊號做動作感測（實驗性），Echo Show 還能把你的話、回覆與計時器大字顯示在螢幕上。每台 Echo 自帶設定頁 `http://<echo-ip>:28931/`。

作者很誠實地寫了大大的警告：**程式碼、筆記與文件都是 AI（Claude）跟作者對話寫出來的，未經稽核**，每個型號只在一台機器上試過；安裝會解鎖 bootloader 並寫入 system 分割區，可能變磚，防火牆或更新出錯也可能讓裝置在網路上裸奔。進入 Echo 的漏洞利用（amonet、kamakiri、kaeru、TWRP 移植）全是 R0rt1z2 的成果，且依其要求解鎖步驟必須照 XDA 討論串手動做，安裝腳本只會等你做完再檢查。

## 核心特色

- **保留 Amazon 前端、換掉 Alexa**：麥克風處理、遠場收音與 Alexa／Echo／Computer 喚醒詞照舊，也可換任意 microWakeWord／openWakeWord 模型。
- **零設定接入 HA**：以 ESPHome 裝置被自動發現，選 Assist pipeline 就能用；按鈕成為 HA event、燈環成為 light entity，可自繪燈環動畫。
- **多機仲裁不靠雲**：所有 Echo 都聽到，但在區網內幾毫秒內決定由聽得最清楚的那台回答。
- **豐富感測**：聲音偵測（煙霧警報、玻璃）、耳語偵測 sensor、Wi-Fi 動作感測、Echo Dot 2／Echo 2 喇叭最多 +12 dB。
- **簽章更新＋自動回滾**：可從 PC 用自己的 `secrets/update.key` 簽章推送，或從 HA 拉 GitHub release；新版 30 秒內自測失敗就退回上一個可用版本。
- **一條引導式安裝**：`scripts/setup.sh` 支援中斷續跑、`--dry-run`、`--from <step>`，可直接用 GitHub 已建好的版本省掉 1 GB NDK。

## 怎麼用

需求：支援的 Echo（韌體越舊越容易解鎖，**絕對不要讓它更新、不要用 Alexa App 設定**）、一台實體 Linux 電腦（不能用 macOS／VM／WSL，Live USB 可）、Home Assistant 2026.8+ 且 Assist pipeline 可用、WPA2 Wi-Fi。

```bash
git clone https://github.com/Gamer92000/echo-dot-assist.git
cd echo-dot-assist
scripts/setup.sh            # 引導式安裝：工具 → 解鎖（依 XDA 手動）→ root → 建置 → 上網
scripts/setup.sh --dry-run  # 只印出每個指令不執行
scripts/ota-push.sh <echo-ip>   # 之後從 PC 簽章推送更新
```

裝好後 Home Assistant 會自動發現（例如「Echo Dot 3 5695c4」），加入、選 pipeline、說「Alexa」即可。排錯：`adb shell tail -30 /data/local/hassmic/boot.log`。⚠️ 安裝會清空 Echo 並可能變磚；記得備份 `secrets/update.key`。本頁依 README 整理，未實機測試。

## 跟其他方案的關係

| 方案 | 做法 | 與 echo-dot-assist 的差異 |
|---|---|---|
| echo-dot-assist | 保留 Fire OS 與 Amazon 前端，替換 Alexa 客戶端 | 收音與喚醒詞品質跟原廠一樣；支援型號最多（含 Echo Show） |
| [[HuskerMinion-techo5\|TECHO5]] | 整套換成 Alpine Linux＋Go daemon | 更徹底去 Amazon；喚醒詞改用開源模型 |
| Home Assistant Voice PE／ESP32 衛星 | 新買專用硬體 | 不用拆機與解鎖，但要另外花錢 |
| [[homeassistant-ai-ha-mcp\|ha-mcp]] | 讓 LLM 透過 MCP 控制 HA | 屬於「大腦端」；echo-dot-assist 是「耳朵與嘴巴」 |
| 原廠 Alexa | 雲端語音助理 | 一切經 Amazon 雲；echo-dot-assist 完全本地 |

← [[privacy]] · [[embedded-AI]] · [[語音辨識]] · [[self-hosted]] · [[HuskerMinion-techo5]] · [[homeassistant-ai-ha-mcp]]

## 來源

- GitHub：https://github.com/Gamer92000/echo-dot-assist
- Wiki：https://github.com/Gamer92000/echo-dot-assist/wiki
- 解鎖漏洞：https://github.com/R0rt1z2/amonet 、https://github.com/R0rt1z2/kaeru
- Raw 檔案：`raw/2026-12-26-Gamer92000-echo-dot-assist.md`
- API metadata：`raw/2026-12-26-Gamer92000-echo-dot-assist.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/Gamer92000/echo-dot-assist |
| **Stars** | ⭐3,766 |
| **License** | MIT |
| **Language** | C |
| **最新版本** | v2026.12.08.160405（2026-12-08） |
| **收錄日期** | 2026-12-26 |
