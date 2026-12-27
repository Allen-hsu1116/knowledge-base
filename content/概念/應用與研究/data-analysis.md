---
title: 資料分析
slug: data-analysis
created: 2026-06-15
updated: 2026-12-27
language: zh-TW
---

# 資料分析

> 從原始資料中提取洞見、模式和結論的方法與工具，是金融預測、商業決策和科學研究的基礎。

## 核心內容

資料分析是從原始資料中提取洞見、模式和結論的系統化方法。在 AI 時代，資料分析的範疇已從傳統的統計分析擴展到涵蓋機器學習特徵工程、自動化報告生成和 AI 驅動的洞見發現。它是金融預測、商業決策和科學研究的共同基礎。

資料分析的典型流程包含：資料收集（從 API、資料庫、爬蟲取得原始資料）、資料清洗（處理缺失值、異常值、格式不一致）、探索性分析（統計摘要、分佈檢視、相關性分析）、特徵工程（從原始資料提取有意義的特徵）、建模與分析（統計模型、機器學習、AI Agent）和視覺化呈現（圖表、儀表板、報告）。

AI Agent 正在改變資料分析的工作方式。傳統流程需要分析師手動執行每個步驟，而 AI Agent 能自主完成資料探索、假設生成、分析執行和報告撰寫的閉環。LLM 讓 Agent 能用自然語言描述分析結果，RAG 讓 Agent 能結合外部知識做更深入的解讀，MCP 讓 Agent 能連接各種資料源和分析工具。

## 關鍵要素

- **資料清洗與預處理** — 處理缺失值、異常值和格式不一致，確保分析品質
- **探索性分析** — 統計摘要、分佈檢視、相關性分析，建立對資料的直覺理解
- **特徵工程** — 從原始資料提取有意義的特徵，為建模提供高品質輸入
- **視覺化呈現** — 圖表、儀表板和互動式報告，讓洞見易於理解和傳達
- **自動化管線** — 從擷取到分析的端到端自動化，減少人工介入
- **AI 驅動洞見** — LLM + Agent 自主發現模式、生成假設和解讀結果

## 各框架的做法


- **Unity Catalog** → 開源湖倉目錄，Spark／DuckDB 等多引擎共用同一份資料治理
  👉 詳見 [[unitycatalog-unitycatalog]]
- **DBX** → 資料庫查詢、AI SQL 與獨立 MCP Server；先以唯讀連線檢查模型產生的 SQL，見 [[t8y2-dbx]]。

- **MathModelAgent** → 串接數學建模、程式計算、繪圖與論文排版；模型假設與數值仍需人工重跑驗證。
  👉 詳見 [[jihe520-MathModelAgent]]

- **Open Science** → 在研究專案中執行 Python／R、查詢科學資料並保存成果版本與可取得的來源證據
  👉 詳見 [[aipoch-open-science]]

- **ML for Trading** → ML 金融交易教學，含完整的資料分析 Jupyter Notebook
  👉 詳見 [[stefan-jansen-machine-learning-for-trading]]
- **Next AI Draw.io** → AI + draw.io + MCP，資料視覺化與分析
  👉 詳見 [[DayuanJiang-next-ai-draw-io]]
- **Daily Stock Analysis** → GitHub Actions 自動化資料分析管線
  👉 詳見 [[daily-stock-analysis]]
- **Fincept Terminal** → 機構級金融資料分析平台
  👉 詳見 [[FinceptTerminal]]
- **WorldMonitor** → 全球情報儀表板，AI 新聞聚合與資料分析
  👉 詳見 [[koala73-worldmonitor]]
- **TrendRadar** → AI 輿情監控，多平台資料聚合與分析
  👉 詳見 [[sansan0-TrendRadar]]
- **Protocol Buffers** → 以明確 schema、緊湊二進位格式與跨語言 codegen 傳輸結構化資料
  👉 詳見 [[protocolbuffers-protobuf|Protocol Buffers]]
- **OR-Tools** → Google 組合最佳化套件（CP-SAT、LP、VRP），把排程、配置、路徑等決策問題交給確定性求解器
  👉 詳見 [[google-or-tools\|OR-Tools]]

## 相關概念

- [[NawfalMotii79-PLFM_RADAR]] — 以 FPGA、STM32 與 Python GUI 組成的開放相控陣雷達研發專案，非 LLM 工具。

- [[financial-forecasting]] — 金融預測是資料分析的核心應用場景
- [[visualization]] — 視覺化是資料分析結果的呈現方式
- [[stock-tracking]] — 股市追蹤產生的數據需要資料分析來解讀
- [[backtesting]] — 回測是資料分析在交易策略驗證上的應用
- [[rag]] — RAG 讓分析 Agent 能結合外部知識做深度解讀
- [[AI-Agent]] — AI Agent 自主執行資料分析的端到端流程
- [[protocolbuffers-protobuf|Protocol Buffers]] — 大規模資料管線常用的 schema-first 序列化格式

## 來源

- [[marceloprates-prettymaps|prettymaps]] — 將 OpenStreetMap 地理圖層轉為可客製化的靜態視覺成果

- ML for Trading、Daily Stock Analysis、Fincept Terminal 等專案頁面
- 資料分析方法論與 AI 驅動分析相關文獻