---
title: RAG（檢索增強生成）
slug: rag
created: 2026-06-03
updated: 2026-10-27
language: zh-TW
---

# RAG（檢索增強生成）

> 結合外部知識檢索與 LLM 生成，讓模型回答有根據、可追溯，是 LLM 應用從玩具到工具的關鍵一步。

## 核心內容

RAG（Retrieval-Augmented Generation）是一種讓 LLM 在生成回答前先檢索外部知識的技術架構。核心流程：使用者提問 → 系統從知識庫檢索相關內容 → 將檢索結果作為上下文餵給 LLM → LLM 基於檢索內容生成回答。

RAG 可緩解 LLM 的三類限制：**知識截止日**、**幻覺問題**與**專業知識缺失**，讓模型利用可更新的外部來源回答。**[⚠️ 可能過時] 原文「解決了三大先天限制」過度概括**：檢索仍可能失敗，生成也可能誤讀來源；有引用不等於答案正確。Anthropic 的 Contextual Retrieval 實驗仍報告非零檢索失敗率，不能把檢索改善視為消除幻覺的保證（見來源）。

現代 RAG 系統已從單一向量搜尋進化為混合搜尋架構：結合 BM25 關鍵字搜尋 + 向量語義搜尋 + RRF 融合排序，再透過交叉編碼器（Cross-encoder）重排序提升精準度。知識圖譜增強的 RAG（GraphRAG）能沿邊推理發現隱含連結，支援多跳推理，大幅提升 Token 效率。增量索引技術讓頻繁更新的企業文件只需索引變更部分，降低計算成本。

## 關鍵要素

- **混合搜尋** — BM25 關鍵字 + 向量語義 + RRF 融合排序，比單一向量搜尋更精準
- **知識圖譜增強** — 提取實體與關係，支援多跳推理，Token 效率顯著提升
- **文件解析品質** — 上游解析品質決定下游 RAG 效果，表格錯位會沿管線放大
- **增量索引** — 只索引變更部分，降低頻繁更新場景的計算成本
- **重排序** — Cross-encoder 對候選結果精確評分，優化最終回用品質
- **引用追溯** — 回答附帶具體文件和段落引用，實現可驗證性

## 各框架的做法

- **OpenAI Cookbook** → 官方範例涵蓋 Embeddings 語意搜尋、PDF 解析 RAG、Cross-encoder 重排序、Graph DB RAG 與 File Search；以 OpenAI API 為主。
  👉 詳見 [[openai-openai-cookbook\|OpenAI Cookbook]]

- **Carrel** → 結合文件解析、向量／關鍵字／視覺／圖譜檢索，回傳來源證據讓 Agent 自行回答；不保證消除幻覺。詳見 [[FengZhenfei-carrel]]。

- **紫微斗數資料集（領域語料）** → 提供確定性生成的文化文本，可供自建 RAG 使用但不附檢索管線；須區分資料授權與非商用引文，不能把命理當成科學事實。見 [[Renhuai123-ziwei-doushu]]。

- **Marble Skill Taxonomy** → 可作為教育檢索的外部結構化資料來源，但不內建 embedding、檢索或生成；Agent 撰寫的教學紀錄仍需審閱。見 [[withmarbleapp-os-taxonomy]]。

- **Indra OCR** → 為 RAG 提供 CPU 文件前處理與位置資訊，不包含切塊、embedding 或檢索生成。詳見 [[datalab-to-indra]]。

- **XERJ** → 自動索引本地資料，結合全文、向量與混合檢索；預設 lexical embedding 不等同神經語意模型。詳見 [[xerj-org-xerj]]。

- **DSPy** → 將檢索與生成組合為模組化程式，評測並最佳化任務表現。
  👉 詳見 [[stanfordnlp-dspy]]


- **PageIndex** → 使用文件樹與模型推理選擇閱讀路徑，區分 local 文字 PDF 與 Cloud OCR 能力；見 [[VectifyAI-PageIndex]]。

- **RustFS** → 可供管線保存原始文件的 S3 相容物件層；這是基礎設施角色，不自帶檢索、embedding 或生成。詳見 [[rustfs-rustfs]]。

- **Octop** → 文件知識庫的語意檢索支援助理回答；應與 workspace 的持久記憶分開理解。詳見 [[TencentCloud-Octop]]。

- **WeKnora** → 整合文件解析、混合檢索、ReAct 與可編輯的 Wiki；檢索切塊支援版本紀錄與重新索引。詳見 [[Tencent-WeKnora]]。

- **awesome-agentic-ai-zh** → 繁中 Agentic AI 學習地圖、CLI Power User／Agent Builder 雙路線、練習與驗收
  👉 詳見 [[WenyuChiou-awesome-agentic-ai-zh]]

- **Garden Skills** → kb-retriever 以階層索引、有限搜尋輪次與局部讀取查詢本地文件並附來源
  👉 詳見 [[ConardLi-garden-skills\|Garden Skills]]
- **RAGFlow** → 開源 RAG 引擎，深度文件理解 + 接地引用
  👉 詳見 [[ragflow]]
- **LlamaIndex** → LLM 資料框架，RAG 管線 + 文件解析 + Agent 整合
  👉 詳見 [[llama-index]]
- **QMD** → 本地優先混合搜尋引擎，BM25 + 向量 + LLM 重排序
  👉 詳見 [[qmd]]
- **Hister** → 索引瀏覽過的網頁全文與本機檔案，並以 MCP 供 Agent 搜尋個人資料
  👉 詳見 [[asciimoo-hister]]
- **Self-RAG** → 按需檢索 + 自我審查反思 token，ICLR 2024 Oral
  👉 詳見 [[self-rag]]
- **Dify** → LLM 應用平台，RAG + AI Agent + Workflow + 自架
  👉 詳見 [[langgenius-dify]]
- **Open WebUI** → LLM + AI Agent + RAG + 向量資料庫，自架平台
  👉 詳見 [[open-webui-open-webui]]
- **wacrm** → CRM 內的 AI 回覆以自家 FAQ／政策文件為知識庫，Postgres 全文與 pgvector 語意檢索混合。
  👉 詳見 [[ArnasDon-wacrm]]
- **Gemini Skills（gemini-embeddings-rag）** → 教 Coding Agent 用 Gemini Embedding 2 與 File Search 建 RAG（metadata filter、citations）
  👉 詳見 [[google-gemini-gemini-skills]]

## 相關概念

- [[patchy631-ai-engineering-hub]] — 以分級實作專案學習 LLM、RAG、Agent 與模型評估的教學資源庫。


- [[ibm-stair-searchtome|STAIR（SearchTome）]] — 以完整目錄＋查詢微調生成章節葉節點；SearchTome 檢索實驗，不是端到端問答零幻覺保證。

- [[document-parsing]] — 文件解析是 RAG 管線的前置步驟
- [[hichunk]] — 階層式分塊改進 RAG 的檢索品質
- [[Knowledge-Graph]] — 知識圖譜增強 RAG 的推理能力
- [[cocoindex]] — 增量索引最佳化 RAG 的更新效率
- [[AI-Agent]] — Agent 系統整合 RAG 獲取外部知識
- [[向量資料庫]] — 向量資料庫是 RAG 的基礎設施
- [[asciimoo-hister]] — 以個人全文索引和選配語義搜尋提供 Agent retrieval layer
- [[ConardLi-garden-skills]] — 提供不灌爆 context 的本地知識庫漸進式檢索 Skill

## 來源

- [Anthropic：Contextual Retrieval](https://www.anthropic.com/engineering/contextual-retrieval) — 檢索失敗率與重排序實驗；不是最終回答零幻覺保證。
- RAGFlow、LlamaIndex、Self-RAG 等專案頁面
- 文件解析與 RAG 管線相關技術文件