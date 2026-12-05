---
title: "Bitcoin Core"
slug: bitcoin-bitcoin
created: 2026-12-05
updated: 2026-12-05
stars: 91030
language: zh-TW
topics: ["open-source-business", "self-hosted", "privacy"]
---

# Bitcoin Core

> ⭐91.0k · 比特幣網路的參考實作全節點軟體，下載並完整驗證區塊與交易；非 LLM 專用工具。

## 快速導航

- 🏠 [[self-hosted]] — 自行運行全節點，獨立驗證而不依賴第三方
- 🔐 [[privacy]] — 自架節點可減少錢包查詢洩漏給外部服務
- 🌐 [[open-source-business]] — 由社群審查驅動、無單一公司主導的開源治理範例
- 📈 [[financial-forecasting]] — 加密資產分析與交易系統的底層資料來源之一

## 是什麼

Bitcoin Core 是比特幣網路的參考實作，連上點對點網路後會下載並**完整驗證**所有區塊與交易，另外可選擇建置錢包與圖形介面（GUI）。這個 GitHub 儲存庫是其「整合／暫存樹」（integration/staging tree），以 C++ 撰寫，從 2010 年延續至今。

開發流程強調安全與審查：`master` 會定期建置與測試但不保證穩定，正式穩定版透過 release branch 上的 tag 發布。README 直說「測試與 code review 是開發瓶頸」，因為這是安全關鍵專案，任何錯誤都可能讓人損失大量金錢。GUI 另在 `bitcoin-core/gui` 儲存庫開發，但 master 分支與此 monotree 一致。

收錄這個專案不是因為它與 LLM 有直接關係，而是它今日登上 GitHub Trending；對知識庫的價值在於：作為大型、長壽、高安全要求開源專案的工程與治理範本，以及想自架節點、做鏈上資料分析或金融 Agent 時的底層參考。

## 核心特色

- **完整驗證節點**：獨立驗證每個區塊與交易，不需信任第三方。
- **可選錢包與 GUI**：建置時可決定是否包含錢包與圖形介面。
- **嚴格測試文化**：C++ 單元測試（`ctest`）加上 Python 撰寫的回歸與整合測試；CI 在 Windows、Linux、macOS 測每個 PR，必須全部通過才能合併。
- **人工 QA**：鼓勵由非作者的人測試變更，高風險 PR 應附測試計畫。
- **翻譯流程獨立**：翻譯只透過 Transifex 提交，不接受 GitHub PR，避免被下次同步覆蓋。
- **長期維護**：2010 年起持續開發，MIT 授權。

## 怎麼用

一般使用者直接下載官方編譯好的二進位檔：https://bitcoincore.org/en/download/

從原始碼建置與測試（依 `doc/build-*.md` 指引，以下為概略流程）：

```bash
git clone https://github.com/bitcoin/bitcoin.git
cd bitcoin
cmake -B build
cmake --build build
ctest --test-dir build                            # 單元測試
build/test/functional/test_runner.py              # 功能／整合測試
```

實際相依套件與參數依作業系統而異，請以 `doc/build-*.md` 為準。運行全節點需要大量磁碟空間與頻寬。本頁依 README 整理，未在本機建置或實測。

## 跟其他方案的關係

| 方案 | 定位 | 選擇時的界線 |
|---|---|---|
| Bitcoin Core | 參考實作全節點 | 驗證最完整，資源需求最高 |
| 輕節點／SPV 錢包 | 只下載區塊頭 | 省資源但需信任部分節點 |
| 託管錢包／交易所 | 第三方保管 | 最方便，但不自持私鑰 |
| 區塊鏈 API 服務 | 查詢鏈上資料 | 適合分析程式快速取數，但需信任服務商 |

本表比較工作層次，不涉及投資建議。

## 相關概念

← [[self-hosted]] · [[privacy]] · [[open-source-business]] · [[financial-forecasting]]

## 來源

- GitHub：https://github.com/bitcoin/bitcoin
- 官方網站：https://bitcoincore.org
- 開發者筆記：https://github.com/bitcoin/bitcoin/blob/master/doc/developer-notes.md
- Raw 檔案：`raw/2026-12-05-bitcoin-bitcoin.md`
- API metadata：`raw/2026-12-05-bitcoin-bitcoin.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/bitcoin/bitcoin |
| **Stars** | ⭐91,030 |
| **License** | MIT |
| **Language** | C++ |
| **收錄日期** | 2026-12-05 |
