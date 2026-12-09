---
title: Rancher
slug: rancher-rancher
created: 2026-12-09
updated: 2026-12-09
stars: 26216
language: zh-TW
topics: ["kubernetes", "container-management", "self-hosted"]
---

# Rancher

> ⭐26.2k · SUSE 維護的開源容器／多叢集 Kubernetes 管理平台，在任何環境建立、匯入與集中管理 K8s 叢集；屬基礎設施，非 LLM 專用工具。

## 快速導航

- 🏠 [[self-hosted]] — 在自有機房或混合雲集中管理多個 K8s 叢集（含 GPU 推論叢集）。
- ☸️ [[kelseyhightower-kubernetes-the-hard-way]] — 先理解 K8s 元件，再用 Rancher 把維運圖形化。
- ⎈ [[helm-helm]] — Rancher 的應用市集以 Helm Chart 安裝應用。

## 是什麼

Rancher 是為「在生產環境部署容器的組織」設計的開源容器管理平台，目前由 SUSE 維護。它的核心訴求是「在任何地方執行 Kubernetes」：可以建立新叢集（例如 RKE2、K3s），也能匯入雲端代管叢集（EKS、AKS、GKE），再從單一介面統一管理。

在多叢集之上，Rancher 提供集中式認證與 RBAC、政策管理、監控與日誌整合、應用市集等功能，讓 IT 部門滿足合規要求、同時讓 DevOps 團隊自助部署。這個 GitHub repo 是打包用的 meta-repo，包含大部分 Rancher 程式碼，其他模組見 `go.mod`。

對想自架 LLM 推論的團隊，Rancher 可以統一管理分散在不同機房的 GPU 叢集；但它是通用平台，GPU 排程、模型服務仍需 NVIDIA GPU Operator、vLLM 等元件配合。快速啟動指令需要 `--privileged`，僅適合測試，正式環境應依官方文件以 Helm 安裝在 K8s 上。

## 核心特色

### 1. 多叢集集中管理

建立或匯入任意 K8s 叢集（自建、邊緣、公有雲代管），單一控制台管理。

### 2. 集中認證與 RBAC

整合 AD/LDAP、SAML、OIDC 等身分來源，跨叢集統一授權。

### 3. 應用市集

以 Helm Chart 為基礎的 Apps & Marketplace，一鍵部署監控、日誌等元件。

### 4. 叢集生命週期

RKE2／K3s 叢集的建立、升級、備份等維運操作。

### 5. 開放且可自架

Apache-2.0 授權，Docker 單機即可試用，正式環境部署在 K8s 上。

## 怎麼用

### 快速試用（單機 Docker）

```bash
sudo docker run -d --restart=unless-stopped -p 80:80 -p 443:443 --privileged rancher/rancher
# 瀏覽 https://localhost
```

### 正式安裝（Helm）

```bash
helm repo add rancher-stable https://releases.rancher.com/server-charts/stable
kubectl create namespace cattle-system
helm install rancher rancher-stable/rancher \
  --namespace cattle-system --set hostname=rancher.example.com
```

正式安裝前需先準備 K8s 叢集與 cert-manager（或自備憑證），並依 Support Matrix 確認 OS／K8s 版本。

> 本頁指令依官方 README 與安裝文件整理，收錄時未在本機實際安裝執行。

## 跟其他方案的關係

| 方案 | 定位 | 關係 |
|---|---|---|
| Rancher | 多叢集 K8s 管理平台 | 本頁收錄專案 |
| OpenShift | Red Hat 企業 K8s 發行版 + 平台 | 商業競品，整合度更高 |
| [[dsx-ai-factory-nvke\|NVKE]] | 自架 GPU K8s 管理平面（Preview） | 專注 GPU AI 叢集，範圍較窄 |
| [[coollabsio-coolify\|Coolify]] | 以 SSH 管理伺服器的 PaaS | 輕量替代，不以 K8s 為核心 |

此比較為依專案定位整理的編輯分析，不是效能測試或採用率排名。

## 相關概念

← [[self-hosted]] · [[kelseyhightower-kubernetes-the-hard-way]] · [[helm-helm]]

## 來源

- [GitHub](https://github.com/rancher/rancher)
- [官方文件](https://ranchermanager.docs.rancher.com/)
- README 快照：`raw/2026-12-09-rancher-rancher.md`
- Metadata 快照：`raw/2026-12-09-rancher-rancher.metadata.json`

---

| 欄位 | 資料 |
|---|---|
| GitHub | https://github.com/rancher/rancher |
| Stars | 26,216（2026-12-09 快照） |
| License | Apache-2.0 |
| Language | Go |
| 最新版本 | v2.16.0 |
| 收錄日期 | 2026-12-09 |
