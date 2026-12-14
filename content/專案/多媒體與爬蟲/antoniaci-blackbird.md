---
title: Blackbird
slug: antoniaci-blackbird
created: 2026-12-14
updated: 2026-12-14
stars: 10.9k
language: Python
topics: ["osint", "cybersecurity", "pentesting", "username-search", "ai-profiling"]
---

# Blackbird

> ⭐10.9k · Python 寫的 OSINT CLI：用使用者名稱或 email 掃描 600+ 平台的帳號，結果可匯出 PDF／CSV，另有免費 AI 引擎根據「在哪些網站找到」產出行為與技術側寫

## 快速導航

- 🔒 **滲透測試／偵察** → [[pentesting]]
- 🛡 **隱私與資料保護** → [[privacy]]
- 🕷 **網頁爬取** → [[網頁爬蟲]]
- 🔎 **同類工具** → [[sherlock-project-sherlock]] · [[soxoj-maigret]]

## 是什麼

Blackbird 是一個開源情報（OSINT）工具，核心功能是「反查帳號」：輸入一個使用者名稱或 email，它會到 600 多個社群與網路平台檢查這個身分是否存在帳號，並把命中的網站列出來。它的站點規則直接整合社群維護的 [WhatsMyName](https://github.com/WebBreacher/WhatsMyName) 資料集，藉此壓低誤報率。

跟 [[sherlock-project-sherlock|Sherlock]] 這類純比對工具相比，Blackbird 多了兩件事：一是支援 **email 反查**（不只是 username），二是內建一個**免費 AI 側寫引擎**——把「找到帳號的網站名稱清單」送給 AI，回傳這個人可能的興趣、技術背景與行為輪廓，並可以寫進 PDF 報告裡。README 特別強調只送出站點名稱、不送敏感資料，且有每日免費額度。

專案由巴西開發者 Lucas Antoniaci（p1ngul1n0）維護，2022 年建立，目前約 10.9k stars。它本身不是 LLM 框架，收錄原因是「AI 輔助 OSINT 側寫」這個用法，以及它跟 Sherlock、Maigret 同屬帳號偵察工具鏈。⚠️ README 明言僅供教育與授權用途；對個人做帳號蒐集涉及隱私與法律風險，AI 側寫結果也只是推測，不能當作身分確認。

## 核心特色

- **username + email 雙模式搜尋**：`--username` 或 `--email` 一行指令就能掃 600+ 平台，email 反查是相較 Sherlock 的主要差異
- **WhatsMyName 站點資料庫**：站點檢查規則來自社群專案 WhatsMyName，持續更新、誤報率較低
- **免費 AI 側寫（`--ai`）**：根據命中的網站清單產出行為與技術輪廓；用 `--setup-ai` 申請 API key，只傳站點名稱，有每日公平使用上限
- **報告匯出**：`--pdf`、CSV 匯出，AI 分析結果也會一起放進 PDF，方便交付調查報告
- **智慧篩選與自動化分析**：內建過濾器，可在單一 CLI 中完成搜尋 → 篩選 → 分析 → 匯出
- **多種安裝方式**：pip 安裝 requirements，或用第三方 OTinstaller（Linux）一鍵安裝與執行

## 怎麼用

### 安裝

```bash
git clone https://github.com/p1ngul1n0/blackbird
cd blackbird
pip install -r requirements.txt
```

### 基本搜尋

```bash
# 用使用者名稱搜尋
python blackbird.py --username johndoe

# 用 email 搜尋
python blackbird.py --email johndoe@example.com

# 匯出 PDF 報告
python blackbird.py --email johndoe@example.com --pdf
```

### 啟用 AI 側寫

```bash
# 產生 AI API key（免費、有每日額度）
python blackbird.py --setup-ai

# 搜尋並附上 AI 側寫
python blackbird.py --username johndoe --ai
```

### 用 OTinstaller（Linux）

```bash
pipx install otinstaller
otinstaller init
otinstaller install blackbird
otinstaller run blackbird -- --username johndoe
```

## 跟其他方案的關係

| 方案 | 定位 | 與 Blackbird 的差異 |
|------|------|---------------------|
| **Blackbird** | username／email 帳號反查 + AI 側寫 | 600+ 站（WhatsMyName）、支援 email、免費 AI 側寫與 PDF 報告 |
| [[sherlock-project-sherlock\|Sherlock]] | 跨站 username 查詢 | 社群最大（100k+ stars）、純比對、不含 AI；Blackbird 多了 email 與 AI 分析 |
| [[soxoj-maigret\|Maigret]] | Sherlock 進階版 | 3000+ 站、可遞迴挖掘關聯身分並支援 AI 分析；Blackbird 更輕量、上手快 |
| [[reconurge-flowsint\|Flowsint]] | 圖譜式 OSINT 調查 | 偏多來源關聯與視覺化；Blackbird 專注帳號存在性檢查 |
| [[BigBodyCobain-Shadowbroker\|Shadowbroker]] | AI Agent 情報平台 | 平台型、多資料源；Blackbird 是單一 CLI 工具 |

選擇建議：只想快速確認某個 username／email 在哪些平台有帳號，Blackbird 或 Sherlock 就夠；需要深入關聯分析時再上 Maigret 或 Flowsint。不論哪一種，結果都是「候選線索」，需要人工核對。

← [[pentesting]] · [[privacy]] · [[網頁爬蟲]] · [[sherlock-project-sherlock]] · [[soxoj-maigret]]

## 相關概念

← [[pentesting]] · [[privacy]] · [[網頁爬蟲]] · [[sherlock-project-sherlock]] · [[soxoj-maigret]] · [[reconurge-flowsint]] · [[BigBodyCobain-Shadowbroker]]

## 來源

- GitHub: https://github.com/antoniaci/blackbird
- 文件：https://p1ngul1n0.gitbook.io/blackbird/
- raw/2026-12-14-antoniaci-blackbird.md

---

| 欄位 | 資訊 |
|------|------|
| GitHub | https://github.com/antoniaci/blackbird |
| Stars | ⭐10,868 |
| License | 未標示（GitHub 未偵測到授權檔） |
| Language | Python |
| 收錄日期 | 2026-12-14 |
