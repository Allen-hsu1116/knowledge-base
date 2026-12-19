---
title: Unity Catalog
slug: unitycatalog-unitycatalog
created: '2026-12-19'
updated: '2026-12-19'
stars: 4020
language: zh-TW
topics:
- Context-Database
- Knowledge-Graph
- MCP
- data-analysis
---

# Unity Catalog

> ⭐4.0k · LF AI & Data 託管的開源資料與 AI 治理目錄：統一管理表格、檔案、函式、模型與 MCP 資產，相容 Iceberg REST／Hive Metastore；新 Unity Ontology 以 MCP 提供受權限控管的 Agent 業務脈絡層。

## 快速導航

- 🗄 [[Context-Database]] — Unity Ontology 是給 Agent 的「受治理脈絡層」
- 🕸 [[Knowledge-Graph]] — Typed Pages 以 Class／Property／Relationship 建模並支援 RDF／OWL
- 🔌 [[MCP]] — 內建 Streamable HTTP MCP 端點
- 📊 [[data-analysis]] — 可被 Spark、DuckDB 等多種計算引擎讀取

## 是什麼

Unity Catalog（UC）原為 Databricks 的資料治理目錄，2024 年開源並交由 Linux Foundation 旗下 LF AI & Data 基金會託管（目前為 sandbox 專案）。它是一個「目錄」：記錄資料湖倉中有哪些 catalog、schema、table、volume、function、model，誰可以讀寫，並提供稽核。

它的特點是「多模態、多格式、多引擎」：支援 Delta Lake、Apache Iceberg、透過 UniForm 的 Hudi、Parquet、JSON、CSV；API 相容 Hive Metastore 與 Iceberg REST Catalog，所以 Spark、DuckDB、Daft、StarRocks 等引擎都能讀同一份目錄。支持者包含 AWS、Azure、Google Cloud、NVIDIA、LangChain、LlamaIndex、LanceDB、Kuzu 等。

和 LLM 最直接相關的是開發中的 **Unity Ontology**（原型在 `ontology` 分支，預計併入 1.0）：把業務定義、從 wiki／術語表同步的知識片段、業務領域整合成一層受治理的脈絡，透過 MCP 給 Agent 查詢，且每個回傳結果都依呼叫者在 UC 的表格權限過濾。這正是企業 Agent 常缺的「語意層＋權限」。

## 核心特色

- **統一治理**：表格資料、非結構化檔案、AI 模型、函式、Agent 與 MCP 資產同一套權限與稽核。
- **開放 API**：OpenAPI 規格＋Apache 2.0 實作；相容 Hive Metastore API 與 Iceberg REST Catalog。
- **多格式**：Delta Lake、Iceberg、Hudi（UniForm）、Parquet、CSV、JSON 等。
- **多引擎**：Spark、DuckDB、Daft 等可直接連同一目錄。
- **Unity Ontology（原型）**：Pages（策展業務定義，有 draft／publish 審核）、Typed Pages（Class／Property／Relationship 對應到表與欄位，支援 RDF／OWL 匯入匯出）、Snippets（以 Python connector 從 wiki／Markdown 同步）、Domains（標籤化業務領域與圖形 UI）。
- **權限感知的 Agent 查詢**：MCP 工具 `ontology_search`、`ontology_get_asset_info`、`ontology_list_domains`、`ontology_create_page`、`ontology_submit_feedback`，結果依使用者表格權限過濾。
- **CLI＋UI**：`bin/uc` CLI 與 Bun 啟動的 Web UI。

## 怎麼用

### 啟動本地伺服器（需 JDK 17+）

```bash
git clone https://github.com/unitycatalog/unitycatalog.git
cd unitycatalog
build/sbt package
bin/start-uc-server
# 或：docker compose up
```

### 用 CLI 操作

```bash
bin/uc table list --catalog unity --schema default
bin/uc table get --full_name unity.default.numbers
bin/uc table read --full_name unity.default.numbers
```

### 從 DuckDB 查詢

```sql
install uc_catalog from core_nightly; load uc_catalog;
install delta; load delta;
CREATE SECRET (TYPE UC, TOKEN 'not-used', ENDPOINT 'http://127.0.0.1:8080', AWS_REGION 'us-east-2');
ATTACH 'unity' AS unity (TYPE UC_CATALOG);
SELECT * FROM unity.default.numbers;
```

### 使用界線

- 官方明說 API 仍在演進，不保證穩定。
- Unity Ontology 目前只在 `ontology` 分支的原型，正式版要等 1.0。
- 開源 UC 與 Databricks 託管版功能並不完全相同，遷移前應核對。

## 跟其他方案的關係

| 方案 | 定位 | 與 LLM／Agent 的關係 |
|---|---|---|
| Unity Catalog | 開源資料＋AI 資產治理目錄，含 Ontology 脈絡層 | MCP 直接提供受權限過濾的業務脈絡 |
| Apache Polaris／Iceberg REST Catalog | 專注 Iceberg 表格目錄 | 無內建 Agent 脈絡層 |
| Hive Metastore | 傳統 Hadoop 中繼資料庫 | 無 |
| [[semantica-agi-semantica\|Semantica]] | 語意層／知識圖譜框架 | 針對 Agent 的語意建模，但非資料湖治理 |
| [[topoteretes-cognee\|Cognee]] | Agent 記憶平台（圖譜＋向量） | 偏 Agent 記憶，不管資料存取權限 |

在知識庫脈絡中，UC 代表 [[Context-Database]] 的「企業治理版」：與其讓 Agent 自己讀 schema 猜欄位意義，不如由資料團隊在目錄中策展業務定義，再以 MCP 依權限提供，降低幻覺與越權讀取風險。

## 相關概念

← [[Context-Database]] · [[Knowledge-Graph]] · [[MCP]] · [[data-analysis]] · [[semantica-agi-semantica]]

## 來源

- [GitHub](https://github.com/unitycatalog/unitycatalog)
- [官方網站](https://unitycatalog.io/)
- [Unity Ontology 指南（ontology 分支）](https://github.com/unitycatalog/unitycatalog/blob/ontology/docs/usage/ontology.md)
- [Roadmap](https://github.com/unitycatalog/unitycatalog/blob/main/roadmap.md)
- 原始快照：`raw/2026-12-19-unitycatalog-unitycatalog.md`

---

| 欄位 | 內容 |
|---|---|
| GitHub | https://github.com/unitycatalog/unitycatalog |
| Stars | 4,020（2026-12-19 快照） |
| License | Apache-2.0 |
| Language | Java |
| 收錄日期 | 2026-12-19 |
