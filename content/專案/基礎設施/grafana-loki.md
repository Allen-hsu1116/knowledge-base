---
title: Grafana Loki
slug: grafana-loki
created: 2026-12-09
updated: 2026-12-09
stars: 29526
language: zh-TW
topics: ["observability", "logging", "self-hosted"]
---

# Grafana Loki

> ⭐29.5k · 「日誌版的 Prometheus」：只索引 label、不全文索引的水平擴展多租戶日誌聚合系統；屬可觀測性基礎設施，非 LLM 專用工具。

## 快速導航

- 📈 [[observability]] — metrics／logs／traces 三種觀測訊號中負責 logs。
- 🔥 [[prometheus-prometheus]] — Loki 沿用 Prometheus 的 label 模型，可在指標與日誌間無縫切換。
- 🏠 [[self-hosted]] — 單一二進位、無外部相依即可自架。

## 是什麼

Loki 是 Grafana Labs 開發的日誌聚合系統，設計靈感來自 Prometheus，目標是「便宜又好維運」。它最大的不同是：不對日誌內容做全文索引，只對每條日誌串流的一組 label（例如 `app`、`namespace`、`pod`）建立索引，日誌本體壓縮後存放在物件儲存中。

這讓 Loki 比 Elasticsearch 型的方案更省資源，特別適合 Kubernetes Pod 日誌——Pod label 會自動被抓取並索引。查詢時先用 label 縮小範圍，再在區塊內做過濾（LogQL）。和 Prometheus 的差別在於：Loki 處理日誌而非指標，且採「推送（push）」而非「拉取（pull）」。

完整堆疊由三個元件組成：Alloy（取代已停止新功能的 Promtail，負責收集並推送日誌）、Loki（儲存與查詢）、Grafana（查詢與視覺化）。對 LLM 應用，Loki 適合集中保存 API gateway、推論伺服器與 Agent 執行的結構化日誌，但它不會理解 prompt／回應品質，LLM 專用 trace 仍需 Langfuse 等工具。注意授權為 AGPL-3.0。

## 核心特色

### 1. 只索引 label

不做全文索引，儲存壓縮後的非結構化日誌，運算與儲存成本較低。

### 2. 與 Prometheus 共用 label

使用相同的 label 組合，在 Grafana 中可從指標異常直接跳到對應日誌。

### 3. 水平擴展與多租戶

可單體（single binary）或微服務模式部署，支援多租戶隔離（`auth_enabled`）。

### 4. Kubernetes 友善

Pod metadata 自動抓取與索引，是 K8s 日誌的常見選擇。

### 5. 生態工具

LogCLI 命令列查詢、Docker logging driver、Loki Canary 檢查日誌遺失、Grafana 原生資料來源。

## 怎麼用

### 從原始碼單機執行

```bash
git clone https://github.com/grafana/loki
cd loki
go build ./cmd/loki
./loki -config.file=./cmd/loki/loki-local-config.yaml
```

### 收集與查詢

1. 安裝 Grafana Alloy，設定將日誌推送到 Loki 的 push API。
2. 在 Grafana 新增 Loki 資料來源。
3. 以 LogQL 查詢，例如 `{app="vllm"} |= "error"`。

### K8s 部署注意

自 2026-03-16 起，社群 Helm Chart 移至 `grafana-community/helm-charts`，Loki repo 內的 Chart 僅維護給 GEL 使用者。

> 本頁指令依官方 README 整理，收錄時未在本機實際安裝執行。

## 跟其他方案的關係

| 方案 | 定位 | 關係 |
|---|---|---|
| Grafana Loki | label 索引的日誌聚合 | 本頁收錄專案 |
| [[prometheus-prometheus\|Prometheus]] | 指標時間序列監控 | 同一 label 模型，指標 vs 日誌互補 |
| [[elastic-elasticsearch\|Elasticsearch]] | 全文索引搜尋引擎（ELK） | 替代方案：查詢更彈性但成本較高 |
| Langfuse 等 LLM trace 工具 | prompt／回應層級觀測 | 互補：Loki 管系統日誌，不評估模型品質 |

此比較為依專案定位整理的編輯分析，不是效能測試或採用率排名。

## 相關概念

← [[observability]] · [[prometheus-prometheus]] · [[self-hosted]]

## 來源

- [GitHub](https://github.com/grafana/loki)
- [官方文件](https://grafana.com/docs/loki/latest/)
- README 快照：`raw/2026-12-09-grafana-loki.md`
- Metadata 快照：`raw/2026-12-09-grafana-loki.metadata.json`

---

| 欄位 | 資料 |
|---|---|
| GitHub | https://github.com/grafana/loki |
| Stars | 29,526（2026-12-09 快照） |
| License | AGPL-3.0 |
| Language | Go |
| 最新版本 | v3.7.11 |
| 收錄日期 | 2026-12-09 |
