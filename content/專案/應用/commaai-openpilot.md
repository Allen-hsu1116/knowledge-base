---
title: openpilot
slug: commaai-openpilot
created: 2026-12-18
updated: 2026-12-18
stars: 65331
language: zh-TW
topics: [robotics, computer-vision, 自動駕駛, end-to-end model]
---

# openpilot

> ⭐65k · comma.ai 開源的「機器人作業系統」，目前用端到端神經網路駕駛模型升級 325+ 款車的輔助駕駛（ADAS）；非 LLM，但是大規模真實資料驅動 AI 落地的代表專案。

## 快速導航

- 👁 **電腦視覺** → [[computer-vision]]（以車前鏡頭影像直接輸出駕駛軌跡）
- 🧠 **模型推論與部署** → [[模型推論與部署]]（880M 參數模型在車機／外接 GPU 推論）
- 🤖 **同類實體 AI** → [[pollen-robotics-microduck]]（另一個開源機器人專案）
- 🔒 **隱私** → [[privacy]]（預設上傳行車資料訓練模型，可關閉）

## 是什麼

openpilot 是 comma.ai 自 2016 年開發的開源專案，官方定位是「robotics 的作業系統」，現階段的主要應用是升級汽車原廠的駕駛輔助系統：裝上 comma four 裝置與車型專用線組（car harness），就能接管支援車款的方向盤與油門／煞車，提供車道置中、自適應巡航等功能。

它的核心是端到端（end-to-end）駕駛模型：模型直接看鏡頭影像決定行駛路徑與速度，而不是靠大量手寫規則。根據 RELEASES.md，0.11.0（2026-03）的駕駛模型「完全以 learned simulator 訓練」，0.11.2（2026-10）換上 880M 參數的大模型並支援外接 GPU 推論，2026-12-15 發布的 v1.0 則讓 Autospeed（看紅綠燈、彎道、車流自動決定車速）正式脫離實驗模式、預設啟用。

雖然不是 LLM 專案，但它展示了「大量使用者資料 → 訓練模型 → OTA 回饋到裝置」的資料飛輪，以及安全關鍵系統中把 AI 決策與 C 寫的安全模型分離的工程方法，對理解 AI Agent 在實體世界的落地很有參考價值。

## 核心特色

- **端到端駕駛模型**：0.11.x 起以 learned simulator 訓練，模型規模達 880M 參數；v1.0 推出 Autospeed，可依紅綠燈、彎道、周邊車流自動調整車速
- **325+ 車款支援**：透過 [opendbc](https://github.com/commaai/opendbc) 解析各車廠 CAN 訊號，社群持續貢獻新車型
- **安全模型與 AI 分離**：遵循 ISO 26262 指引，強制執行安全限制的程式碼以 C 撰寫於 panda／opendbc，並對每款車做 software-in-the-loop 安全測試
- **多層測試**：每次 commit 跑 SIL 測試、內部 hardware-in-the-loop 測試，另有放 10 台 comma 裝置的「測試衣櫃」持續重播真實路線
- **駕駛監控**：driver-facing 鏡頭的駕駛監控模型，v1.0 新增常時睡意偵測
- **模組化架構**：`selfdrive/` 下分 `modeld`（模型推論）、`controls`、`locationd`、`monitoring`、`pandad`、`ui` 等程序，以 cereal（Cap'n Proto）訊息互通；推論使用自家 tinygrad
- **資料飛輪**：預設上傳道路鏡頭、CAN、GPS、IMU 等資料用於訓練，使用者可關閉

## 怎麼用

在車上使用需要四樣東西：comma four 裝置、軟體、支援車款、車型線組。

```bash
# 在 comma four 開機設定流程輸入自訂軟體 URL
openpilot.comma.ai            # release 版
openpilot-test.comma.ai       # staging
openpilot-nightly.comma.ai    # nightly（不穩定）
```

開發者在電腦上快速建置：

```bash
# 官方 quick start
bash <(curl -fsSL openpilot.comma.ai)

# 或手動 clone（含 submodules 與 LFS）
git clone --recurse-submodules https://github.com/commaai/openpilot.git
cd openpilot && tools/op.sh setup
```

開發文件在 docs.comma.ai，`tools/` 內含重播（replay）、資料視覺化等工具。注意 README 明確聲明這是「僅供研究用途的 alpha 品質軟體」，使用者須自行遵守當地法規。

## 跟其他方案的關係

| 方案 | 類型 | 開源 | 特點 |
|------|------|------|------|
| **openpilot** | 售後 ADAS 升級 | ✅ MIT | 端到端模型、325+ 車款、社群驅動 |
| Tesla FSD | 原廠自駕系統 | ❌ | 封閉、僅限 Tesla 車隊 |
| Autoware | 自駕研究框架（ROS 2） | ✅ Apache-2.0 | 模組化 L4 研究堆疊，偏學術與 Robotaxi |
| Apollo（百度） | 自駕平台 | ✅ | 規則＋模型混合、偏 Robotaxi |
| [[pollen-robotics-microduck]] | 小型雙足機器人 | ✅ | 強化學習動作策略，同屬實體 AI |

openpilot 的差異在於「能裝在一般消費者自己的車上」，且走純端到端路線；Autoware／Apollo 則以完整自駕軟體堆疊與研究平台為主。

## 相關概念

← [[computer-vision]] · [[模型推論與部署]] · [[privacy]] · [[pollen-robotics-microduck]]

## 來源

- GitHub：https://github.com/commaai/openpilot
- 文件：https://docs.comma.ai
- 版本紀錄：https://github.com/commaai/openpilot/blob/master/RELEASES.md（v1.0，2026-12-15）
- 安全說明：https://github.com/commaai/openpilot/blob/master/docs/SAFETY.md
- Raw 檔案：raw/2026-12-18-commaai-openpilot.md

---

| 項目 | 值 |
|------|------|
| **GitHub** | https://github.com/commaai/openpilot |
| **Stars** | ⭐65,331 |
| **License** | MIT |
| **Language** | Python（C++／C 次之） |
| **收錄日期** | 2026-12-18 |
