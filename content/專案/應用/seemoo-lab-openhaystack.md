---
title: OpenHaystack
slug: seemoo-lab-openhaystack
created: '2026-12-20'
updated: '2026-12-20'
stars: 14963
language: zh-TW
topics:
- privacy
- embedded-AI
- pentesting
---

# OpenHaystack

> ⭐15.0k · TU Darmstadt SEEMOO 實驗室逆向 Apple「尋找」(Find My) 網路後做出的開源框架：用 micro:bit、ESP32 或 Linux 藍牙裝置自製「AirTag」，靠全球 iPhone 匿名回報位置；AGPL-3.0、非 LLM，屬無線安全研究與隱私案例。

## 快速導航

- 🔐 [[privacy]] — 端對端加密的群眾外包定位，以及隨之而來的追蹤風險
- 📟 [[embedded-AI]] — 低功耗 BLE 嵌入式裝置韌體（nRF51、ESP32）
- 🛡 [[pentesting]] — 源自對 Apple 離線尋找系統的逆向工程與安全分析（CVE-2020-9986）

## 是什麼

OpenHaystack 是德國達姆施塔特工業大學 Secure Mobile Networking Lab（SEEMOO）的研究成果。團隊自 2019 年 Apple 發表「離線尋找」後開始分析，公開了這套封閉系統的規格，並完成完整的安全與隱私分析，發現兩個漏洞，其中較嚴重、可讓惡意 App 讀取位置資料的漏洞已由 Apple 修補（CVE-2020-9986）。論文發表於 PoPETs 2021。

Find My 網路的原理是「藍牙廣播＋公鑰加密＋中央加密報告資料庫」：配件廣播自己的公鑰（BLE advertisement），附近的 iPhone 收到後用該公鑰加密自身 GPS 位置並上傳 Apple 伺服器；Apple 不知道哪筆報告屬於誰，只有持有私鑰的人能下載並解密。OpenHaystack 利用這點：在 Mac 上產生 P-224 金鑰對，私鑰存在鑰匙圈、公鑰燒進自製配件，再透過 Apple Mail 外掛（借用 Mail 的 entitlement 存取私有 API）下載並解密位置報告。

專案包含 macOS App、韌體（BBC micro:bit v1／nRF51、ESP32、Linux HCI 腳本）以及以 Flutter 重寫的 OpenHaystack Mobile（Android／iOS，需要一台 Mac 當代理伺服器）。最新 release 為 v0.5.3（2023-10），近年更新較少，README 也明言是實驗性軟體、與 Apple 無關聯。

## 核心特色

- **自製 AirTag**：任何支援 BLE 的裝置都可變成可被 Find My 網路定位的配件，無需行動網路。
- **端對端加密**：位置報告以配件公鑰加密，只有持有私鑰的使用者能解密，Apple 也無法對應帳號。
- **多平台韌體**：nRF51（micro:bit v1）、ESP32（WROOM／WROVER，App 內一鍵部署）、Linux HCI（如 Raspberry Pi 4）。
- **macOS App**：建立配件、產生金鑰、USB 部署韌體、地圖顯示最新位置（首次回報約需 30 分鐘）。
- **OpenHaystack Mobile**：Flutter 跨平台 App，經 Mac 代理伺服器可多人共用。
- **學術透明**：附 PoPETs 論文、WiSec Demo 與碩士論文，完整說明 Pairing／Losing／Finding／Searching 四步驟。

## 怎麼用

### 安裝（macOS 11+）

```bash
# 1. 從 GitHub Releases 下載 OpenHaystack.app（或用 Xcode 自行編譯）
# 2. 開啟 App，依提示安裝 Mail 外掛到 ~/Library/Mail/Bundle
# 3. 暫時關閉 Gatekeeper 讓外掛載入
sudo spctl --master-disable
# 若 Mail 沒有「管理外掛」按鈕：
sudo defaults write "/Library/Preferences/com.apple.mail" EnableBundles 1
# 4. 在 Mail → 偏好設定 → 一般 → 管理外掛 勾選 OpenHaystackMail.mailbundle，重開 Mail
# 5. 立刻重新啟用 Gatekeeper
sudo spctl --master-enable
```

### 使用流程

1. 在 App 新增配件（名稱、圖示、顏色），自動產生金鑰對。
2. 將 micro:bit／ESP32 以 USB 接上 Mac，按 Deploy 燒錄；或複製公鑰自行部署。
3. 保持 Mail 開啟，等待附近 iPhone 回報；按 reload 更新地圖位置。

### 風險與界線

- 需要暫時關閉 Gatekeeper，並讓第三方外掛以 Mail 權限存取私有 API，屬安全性取捨。
- 官方韌體廣播**固定公鑰**，旁人可持續追蹤該配件——比真正的 AirTag（會輪替金鑰）更容易被跟蹤。
- 只能追蹤自己的物品；用於追蹤他人屬違法且侵害隱私。

## 跟其他方案的關係

| 方案 | Stars | 類型 | 與 OpenHaystack 的差異 |
|------|-------|------|------------------------|
| **OpenHaystack** | ⭐15.0k | Find My 網路自製配件框架 | 研究導向、DIY 硬體、需 Mac |
| Apple AirTag | — | 商用追蹤器 | 官方硬體、金鑰輪替、反跟蹤提醒 |
| [[mvt-project-mvt\\|MVT]] | — | 行動裝置鑑識工具 | 檢查裝置是否遭監控，屬防禦面 |
| [[derv82-wifit3\\|wifit3]] | — | Wi-Fi 稽核工具 | 同屬無線安全研究，但針對 Wi-Fi |
| [[HunxByts-GhostTrack\\|GhostTrack]] | — | OSINT 查詢 CLI | 資訊查詢而非實體定位 |

它與 LLM 無直接關係，收錄價值在於：一個「封閉協定被逆向、再被開放利用」的經典安全研究案例，也提醒群眾外包網路在便利與跟蹤風險之間的張力。

← [[privacy]] · [[embedded-AI]] · [[pentesting]] · [[mvt-project-mvt]] · [[derv82-wifit3]]

## 來源

- GitHub: <https://github.com/seemoo-lab/openhaystack>
- 專案網站：<https://owlink.org>
- 論文：Heinrich et al., *Who Can Find My Devices?* PoPETs 2021 — <https://arxiv.org/abs/2103.02282>
- 原始 README: `raw/2026-12-20-seemoo-lab-openhaystack.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | [seemoo-lab/openhaystack](https://github.com/seemoo-lab/openhaystack) |
| Stars | ⭐14,963（2026-12-20 快照） |
| License | AGPL-3.0 |
| Language | Swift |
| 最新版本 | v0.5.3（2023-10-09） |
| 收錄日期 | 2026-12-20 |
