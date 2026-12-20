---
title: LLM 知識庫系統
slug: llm-knowledge-base
created: 2026-04-28
updated: 2026-11-20
language: zh-TW
---

# LLM 知識庫系統

> 用 LLM 當「編譯器」，把原始素材編譯成結構化的個人知識庫。人負責找素材，AI 負責整理。

## 核心內容

LLM 知識庫系統是一種知識管理方法論，核心觀念是讓 LLM 當「編譯器」，把原始素材編譯成結構化的個人知識庫。人負責找素材、定方向、問好問題；AI 負責摘要、交叉連結、一致性維護。這個方法論由 Andrej Karpathy 在 2026 年 4 月公開，靈感來自軟體工程的 compile/lint 循環。

關鍵差異在於跟傳統 RAG 的本質不同：LLM 知識庫是「編譯式」而非「檢索式」。知識編譯一次後持續更新，而非每次查詢重新推導。wiki 是一個持久的、複利的產物——交叉引用已經存在、矛盾已經被標記、綜合分析已經反映所有讀過的內容。每次提問都讓知識庫更強，探索也會複利。

系統由三層架構構成：Raw sources（不可改，LLM 只讀不寫）→ The wiki（LLM 擁有，建頁面、更新、維護交叉連結）→ The schema（告訴 LLM wiki 的結構和慣例，你和 LLM 共同演化）。四個 Phases 形成持續循環：Ingest（蒐集）→ Compile（整理）→ Query（提問）→ Lint（健康檢查），lint 完成後循環回 compile，wiki 持續成長。

在中等規模（~100 來源、~數百頁）效果很好，不需要 embedding-based RAG。Schema 品質決定一切——寫得模糊，輸出就模糊。未來方向是從 wiki 生成合成資料來微調 LLM，把知識「燒進」權重而不只是靠 context window。

## 關鍵要素

- **三層架構** — Raw sources（不可改）→ The wiki（LLM 擁有）→ The schema（共同演化），職責分明
- **四個 Phases** — Ingest（蒐集，不整理不改名）→ Compile（LLM 建結構化 wiki）→ Query（提問，答案回存）→ Lint（掃描矛盾、補缺漏、發現新連結）
- **知識複利** — 每次提問都讓知識庫更強，好的答案回存 wiki 而非消失在聊天歷史
- **人類策展 + LLM 書記** — 人類負責策展素材和提好問題，LLM 負責所有書記工作（摘要、交叉連結、一致性維護）
- **不需要 embedding-based RAG** — 在中等規模效果很好，index.md + log.md 就夠用
- **Schema 決定一切** — SCHEMA.md 是唯一的前期投入，隨使用共同演化

## 各框架的做法

- **Knolo** → 把知識庫打包成可攜、可驗證的 Knowledge Image，以 digest 釘選並透過 MCP 在 Agent 間交接，KAR 取回最小證據集
  👉 詳見 [[HiveForensics-AI-knolo-core\|Knolo]]

- **電子書下載寶庫** → 按標籤整理的電子書連結與搜尋目錄，非 LLM 工具；個別書籍授權須另核對。 詳見 [[jbiaojerry-ebook-treasure-chest]]。

- **Hindsight** → 以保留證據的 observations 與背景更新的 mental models 形成 knowledge pages，可投影成 Markdown。詳見 [[vectorize-io-hindsight]]。

- **WeKnora** → 文件可同時成為 RAG 來源與交叉連結 Markdown Wiki；提供人工修改、版本差異、回滾與工作區治理。詳見 [[Tencent-WeKnora]]。

- **Atlas** → 整合 `.atlas/knowledge/`、CLAUDE.md、AGENTS.md 與 session 歷史，以本地語意索引供不同 Agent 共享；本地檢索不代表外部模型推論不傳資料。詳見 [[pacifio-atlas]]。

- **Hyperresearch** → Markdown 為主要資料、SQLite 為可重建索引，研究來源持久保存並加入引用及來源獨立性審核。
  👉 詳見 [[jordan-gibbs-hyperresearch]]

- **LLM Wiki（nashsu）** → 以兩階段 ingest、持久 Markdown、四訊號關聯與 Louvain 社群偵測實作桌面知識庫。
  👉 詳見 [[nashsu-llm_wiki]]

- **Understand Anything** → 程式碼與知識庫互動圖譜、Domain View、Tree-sitter＋LLM、增量更新與獨立 viewer
  👉 詳見 [[Understand-Anything]]

- **Garden Skills** → kb-retriever 先導航階層索引，再搜尋 Markdown、文字、PDF 與 Excel 並保留來源
  👉 詳見 [[ConardLi-garden-skills\|Garden Skills]]
- **claude-obsidian** → 把 LLM Wiki 方法擴充成 Obsidian 本地 vault，加入來源與 claim ledger、交易式套用、lint、BM25 與多種筆記方法
  👉 詳見 [[AgriciDaniel-claude-obsidian\|claude-obsidian]]
- **Karpathy Gist** → 原始方法論定義，完整的 prompt 和流程
  👉 詳見 [[llm-knowledge-base]]
- **Karpathy Skills** → 將方法論封裝成可安裝的 SKILL.md 格式
  👉 詳見 [[multica-ai-andrej-karpathy-skills]]
- **MemPalace** → 索引式記憶，原文逐字儲存 + 宮殿結構索引，跟編譯式方法互補
  👉 詳見 [[mempalace]]
- **Project Golem** → 向量式記憶（lancedb-pro），金字塔摘要
  👉 詳見 [[project-golem]]
- **Hermes Agent** → 建模式記憶（Honcho dialectic user modeling）
  👉 詳見 [[hermes-agent]]
- **OpenViking** → 檔案系統 Context DB，L0/L1/L2 分層載入
  👉 詳見 [[openviking]]
- **CocoIndex** → 增量索引引擎，宣告目標狀態只跑 delta
  👉 詳見 [[cocoindex]]
- **ai-memory** → 從 Coding Agent lifecycle observations 編譯 Git-versioned Markdown wiki，並把 session 摘要交接給下一個 harness
  👉 詳見 [[akitaonrails-ai-memory|ai-memory]]

## 相關概念

- [[toeverything-AFFiNE]] — 整合文件、無邊畫布與 AI 的 local-first 知識工作空間。
- [[XiaoYouChR-Ghost-Downloader-3]] — 多協議、跨平台的下載工具，可支援知識素材蒐集但不是 LLM 框架。

- [[llm-knowledge-base]] — 原始 Gist，方法論的直接來源
- [[llm-knowledge-base]] — 數位時代中文報導版
- [[AI-Skills]] — Skill 格式標準化讓知識庫方法更容易部署
- [[agent-persona]] — Persona 設計影響知識庫整理的風格和深度
- [[context-engineering-basics]] — 知識庫是 Context Engineering 的實作
- [[AI-Agent]] — AI 工作流整體趨勢
- [[llm-knowledge-base]] — 視覺壓縮記憶（用圖片壓縮軌跡，ACL 2026）
- [[ConardLi-garden-skills]] — 以有限輪次與來源感知回答封裝本地知識檢索流程
- [[hindsightai-hindsight]] — 「會學習」的 Agent 記憶：事實／經驗／觀察／心智模型，retain／recall／reflect 三操作。

## 來源

- [[chaitanyagiri-munder-difflin|Munder Difflin]] — 以 Markdown-first 記憶、語意索引與 condensation 支援多 Agent 跨 session recall

- raw/2026-04-28-karpathy-gist-llm-wiki.md（Karpathy LLM 知識庫原始 Gist）
- raw/2026-04-28-llm-knowledge-base-obsidian-claude-code.md（數位時代中文報導）
- raw/2026-05-03-ocr-memory.md（Karpathy Skills 專案）