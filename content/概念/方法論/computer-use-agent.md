---
title: Computer Use Agent
slug: computer-use-agent
created: 2026-05-18
updated: '2026-12-28'
language: zh-TW
---

# Computer Use Agent

> 能操作桌面應用和瀏覽器的 AI Agent，模擬人類的鍵盤滑鼠操作完成 GUI 任務。

## 核心內容

Computer Use Agent（CUA）是 AI Agent 的進階形態，能直接操控圖形化介面——點擊按鈕、填寫表單、切換視窗、捲動頁面。不同於只能操作 API 或 CLI 的傳統 Agent，Computer Use Agent 能像人類一樣使用任何桌面軟體和瀏覽器，不需要目標應用提供專用 API。

這個能力之所以重要，是因為現實中絕大多數軟體只有 GUI 介面，沒有可程式化的 API。從企業內部 ERP 系統到銀行網銀操作，從設計工具到辦公文檔，Computer Use Agent 讓 AI 能直接介入這些「API 不可及」的場景，大幅擴展了 AI Agent 的應用邊界。

技術上，Computer Use Agent 通常結合視覺模型（VLM）理解螢幕畫面、座標映射定位 UI 元素、以及動作執行模組模擬鍵盤滑鼠輸入。先進的 CUA 還能處理多視窗切換、拖放操作、右鍵選單等複雜互動，並在沙箱環境中安全執行以避免對實際系統造成損害。

## 關鍵要素

- **視覺理解** — 透過 VLM 分析螢幕截圖，辨識按鈕、輸入框、選單等 UI 元素
- **座標映射** — 將視覺辨識結果映射到實際螢幕座標，精準定位點擊位置
- **動作執行** — 模擬鍵盤輸入、滑鼠點擊、拖放、捲動等完整人類操作
- **沙箱隔離** — 在隔離環境中執行操作，防止 Agent 行為影響實際系統
- **多步規劃** — 將複雜任務分解為多個 UI 操作步驟，逐步完成目標
- **錯誤恢復** — 偵測操作失敗（彈窗、載入錯誤）並自動調整策略

## 各框架的做法

- **Lusor** → 把 Agent 帶到真實 iPhone／Android：確定性 `phone.*` 腳本＋世代式 `{ ref, seq }` 快照擋下過期點擊，畫面變了再交給 Pi Agent；本地 CLI 免帳號，雲端提供託管手機、Vault 與 SIM 簡訊。
  👉 詳見 [[lusor-ai-lusor]]

- **Moltskin Browser** → 反偵測指紋瀏覽器，每個 profile 獨立指紋／Cookie／代理，以 71 工具 MCP 與 CDP 提供給 Claude Code、Codex、Playwright 操作的隔離瀏覽器環境。
  👉 詳見 [[yushui2022-Moltskin-Browser]]

- **Freefall** → 開源版 OpenAI Skydive：語音＋連續螢幕串流，Planner 逐行寫指令、Decision 小模型做判斷，Background 模式以 Accessibility 操作、敏感動作必問、Esc×2 全停，也能當 MCP Server。
  👉 詳見 [[walidboulanouar-freefall]]

- **NOCA（NVIDIA）** → 研究用 Computer-Use 工具包：Agent 跑在 OpenShell 沙箱、操作另一台隔離 VM，金鑰由 CLI router 代管不進沙箱，可平行跑多台並保存完整軌跡；OSWorld 1.0 88.1%。
  👉 詳見 [[NVIDIA-NOCA]]

- **DSH Go** → DeepSeek Harness 的 Android 客戶端，開啟無障礙權限後讓本機引擎讀螢幕、點按與輸入，三檔確認並保留敏感操作保護。詳見 [[ccch1mneyyy-dsh-Go]]。

- [[anthropics-claude-quickstarts]] — Anthropic 官方 Claude 應用起始專案，涵蓋桌面／瀏覽器操作、長任務與 Managed Agents。

- **agent-browser** → Rust CLI 經 CDP 操作瀏覽器，以無障礙樹 snapshot refs 串起觀察、動作與驗證；頁面變動後需重新取 ref。詳見 [[vercel-labs-agent-browser]]。

- **agent-desktop** → 以 OS accessibility tree 與 snapshot refs 操作桌面應用的跨平台 CLI／C library。 詳見 [[vercel-labs-agent-desktop]]。

- **Browser Harness** → 以 CDP 連接真實瀏覽器，讓 Agent 在獨立工作區累積操作 helper；錄製截圖與 trace 需事先同意。詳見 [[browser-use-browser-harness]]。

- **e2e（TesterArmy）** → 結合自然語言 Agent 操作、明確斷言與動作重播的 Web／行動端測試框架。 詳見 [[tester-army-e2e]]。

- **BrowserSkill** → 用獨立 Agent Window 共用登入狀態，明確借用既有分頁並支援人類接手。詳見 [[Tencent-BrowserSkill]]。

- **vphone-cli** → 研究用虛擬 iPhone 透過 control socket 提供截圖、觸控與滑動，作為 AI E2E 測試環境；不自帶 LLM。詳見 [[Lakr233-vphone-cli]]。

- **Lightpanda** → 無圖形渲染引擎的 DOM／JavaScript 瀏覽器自動化路線；與視覺式桌面 Agent 互補，不能替代所有 GUI 任務
  👉 詳見 [[lightpanda-io-browser]]

- **Browser Use** → 瀏覽器自動化 Agent，Rust 核心 + MCP 整合，專注網頁操作
  👉 詳見 [[browser-use-browser-use]]
- **CUA** → 沙箱環境中的桌面操控 Agent，支援 macOS 和 Linux
  👉 詳見 [[trycua-cua]]
- **AIRI** → 自架 Agent 平台，整合 Computer-Use 能力
  👉 詳見 [[moeru-ai-airi]]
- **Mano-P** → GUI-VLA 邊緣裝置 AI，在 Edge 裝置上實現 Computer-Use
  👉 詳見 [[Mininglamp-AI-Mano-P]]
- **OpenHands** → Coding Agent 控制中心，整合瀏覽器和桌面操控能力
  👉 詳見 [[OpenHands-OpenHands]]

## 相關概念

- [[hyprwm-Hyprland]] — 可高度客製的動態平鋪 Wayland compositor；屬桌面基礎設施而非 LLM 工具。


- [[AI-Agent]] — Computer Use Agent 是 AI Agent 的進階形態
- [[sandbox]] — 沙箱是 Computer Use Agent 安全執行的基礎
- [[computer-vision]] — 視覺理解是 CUA 感知螢幕的核心能力
- [[MCP]] — MCP 提供 Agent 連接外部工具的協議層

## 來源

- raw/2026-10-12-browser-use-browser-harness.md

- Browser Use、CUA、AIRI 等專案頁面
- VLM 與 GUI Agent 相關研究論文