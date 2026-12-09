---
title: Helm
slug: helm-helm
created: 2026-12-09
updated: 2026-12-09
stars: 30730
language: zh-TW
topics: ["kubernetes", "package-manager", "self-hosted"]
---

# Helm

> ⭐30.7k · Kubernetes 的套件管理器：用 Chart 打包、安裝、升級與回滾 K8s 應用；屬雲原生基礎設施，非 LLM 專用工具。

## 快速導航

- 🏠 [[self-hosted]] — 在自有 K8s 叢集部署推論服務、向量資料庫等元件時的常見工具。
- ☸️ [[kelseyhightower-kubernetes-the-hard-way]] — 理解 Kubernetes 底層後，再用 Helm 管理上層應用。
- 📦 [[goharbor-harbor]] — Harbor 可同時存放容器映像與 Helm Chart（OCI artifact）。

## 是什麼

Helm 是 CNCF 畢業專案，官方自稱「Kubernetes 的 apt／yum／homebrew」。它管理的單位叫 Chart：一個 Chart 至少包含描述檔 `Chart.yaml` 與一組 Kubernetes manifest 模板。Helm 在本機、CI/CD 或任何地方執行，負責把模板渲染成實際 YAML，並和 Kubernetes API 溝通完成安裝。

除了安裝，Helm 也追蹤「release」：同一個 Chart 安裝到叢集後會有版本紀錄，可以升級、比對、回滾。Chart 可以放在本地磁碟，也能從遠端 chart repository（或 OCI registry）抓取，像 Linux 發行版的套件倉庫。

目前 Helm v4 是穩定主線（`main` 分支）；v3 在 `dev-v3` 分支只接受修補，依 README 安全修補支援到 2026-11-11，此時（2026-12）v3 已過支援期，新部署應使用 v4。對 LLM 應用來說，vLLM、Qdrant、Langfuse 等常見元件多提供官方或社群 Helm Chart。

## 核心特色

### 1. Chart 打包

把多個 Deployment、Service、ConfigMap 等資源打包成一個可版本化、可分享的單位。

### 2. 模板與 values

用模板 + `values.yaml` 參數化，同一 Chart 可部署到不同環境（dev／prod）。

### 3. Release 生命週期

`install`／`upgrade`／`rollback`／`uninstall`，保留歷史版本，可快速回到上一版。

### 4. Chart 倉庫與 Artifact Hub

可從 Artifact Hub 搜尋大量現成 Chart，也可自建倉庫或推到 OCI registry。

### 5. 多平台安裝

提供各平台二進位檔，支援 Homebrew、Chocolatey、Winget、Scoop、Snap、mise 等套件管理器。

## 怎麼用

### 安裝

```bash
brew install helm          # macOS
# 或 winget install Helm.Helm / snap install helm --classic
helm version
```

### 部署一個 Chart

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm install my-redis bitnami/redis -f values.yaml
helm upgrade my-redis bitnami/redis --set replica.replicaCount=2
helm rollback my-redis 1
```

### 自製 Chart

`helm create mychart` 產生骨架，修改 `templates/` 與 `values.yaml` 後用 `helm lint`、`helm template` 檢查渲染結果。

> 本頁指令依官方文件整理，收錄時未在本機實際安裝執行。

## 跟其他方案的關係

| 方案 | 定位 | 關係 |
|---|---|---|
| Helm | 模板化 K8s 套件管理與 release 追蹤 | 本頁收錄專案 |
| Kustomize | 以 overlay 修補 YAML，無模板 | 替代方案，`kubectl` 內建 |
| Argo CD／Flux | GitOps 持續交付 | 常把 Helm Chart 當作部署來源，互補 |
| [[rancher-rancher\|Rancher]] | 多叢集管理平台 | Rancher 的應用市集底層使用 Helm Chart |

此比較為依專案定位整理的編輯分析，不是效能測試或採用率排名。

## 相關概念

← [[self-hosted]] · [[kelseyhightower-kubernetes-the-hard-way]] · [[goharbor-harbor]]

## 來源

- [GitHub](https://github.com/helm/helm)
- [官方文件](https://helm.sh/docs)
- README 快照：`raw/2026-12-09-helm-helm.md`
- Metadata 快照：`raw/2026-12-09-helm-helm.metadata.json`

---

| 欄位 | 資料 |
|---|---|
| GitHub | https://github.com/helm/helm |
| Stars | 30,730（2026-12-09 快照） |
| License | Apache-2.0 |
| Language | Go |
| 最新版本 | v4.3.3 |
| 收錄日期 | 2026-12-09 |
