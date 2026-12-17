---
title: Harbor
slug: goharbor-harbor
created: 2026-12-09
updated: 2026-12-09
stars: 30038
language: zh-TW
topics: ["container-registry", "kubernetes", "self-hosted", "supply-chain-security"]
---

# Harbor

> ⭐30.0k · CNCF 畢業的自架容器映像／OCI artifact 倉庫，提供 RBAC、弱點掃描、簽章與跨倉庫同步；屬基礎設施，非 LLM 專用工具。

## 快速導航

- 🏠 [[self-hosted]] — 私有化部署時，用 Harbor 取代 Docker Hub 存放內部映像。
- ⎈ [[helm-helm]] — Harbor 可存放 Helm Chart，也能用 Harbor 官方 Chart 部署到 K8s。
- 🐄 [[rancher-rancher]] — 多叢集環境常搭配私有 registry 統一映像來源。

## 是什麼

Harbor 是開源的「可信任雲原生 registry」，負責儲存、簽章與掃描容器映像等內容。它以 Docker Distribution 為基礎，補上企業需要的安全、身分與管理功能，例如專案層級權限、稽核紀錄與 LDAP／OIDC 登入。

把 registry 放在離建置與執行環境更近的位置，可以加快映像傳輸；Harbor 也支援依規則在多個 registry 之間同步映像與 Chart，用於負載分散、高可用與多資料中心／混合雲部署。專案由 CNCF 託管並已畢業，並通過 OCI Distribution 一致性測試。

對 AI 基礎設施而言，推論服務映像（含 CUDA、模型伺服器）往往動輒數 GB，在內網或離線環境部署時，私有 registry 是必要元件；Harbor 的弱點掃描與 Cosign 簽章驗證也能支撐供應鏈安全要求。注意 `main` 分支可能不穩定，官方建議使用 release 版本。

## 核心特色

### 1. 雲原生 registry

同時支援容器映像與 Helm Chart 等 OCI artifact。

### 2. 角色權限控制（RBAC）

以「專案」為單位，對不同使用者設定映像與 Chart 的存取權限。

### 3. 規則式同步（Replication）

依 repository／tag／label 篩選，在多個 registry 間同步並自動重試。

### 4. 弱點掃描

定期掃描映像，並可用政策阻擋含弱點的映像被部署。

### 5. 企業身分整合與稽核

支援 LDAP/AD、OIDC 單一登入；所有倉庫操作都有稽核日誌。

### 6. 維運與 API

垃圾回收釋放空間、圖形化入口、RESTful API（內建 Swagger UI）；v2.15 起 release 以 Cosign 簽章。

## 怎麼用

### 系統需求

Linux 主機需 docker 20.10.10-ce+ 與 docker-compose 1.18.0+；K8s 環境改用官方 harbor-helm Chart。

### 安裝（Docker Compose）

```bash
# 下載 release 的 offline installer 後
tar xzvf harbor-offline-installer-v2.15.5.tgz && cd harbor
cp harbor.yml.tmpl harbor.yml   # 設定 hostname、憑證、管理員密碼
sudo ./install.sh --with-trivy  # 啟用 Trivy 掃描器
```

內建的弱點掃描器即 [[aquasecurity-trivy|Trivy]]。

### 驗證 release 簽章

```bash
cosign verify-blob --bundle harbor-offline-installer-v2.15.5.tgz.sigstore.json \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp '^https://github.com/goharbor/harbor/.github/workflows/publish_release.yml@refs/tags/v.*$' \
  harbor-offline-installer-v2.15.5.tgz
```

> 本頁指令依官方 README 與安裝文件整理，收錄時未在本機實際安裝執行。

## 跟其他方案的關係

| 方案 | 定位 | 關係 |
|---|---|---|
| Harbor | 自架企業級 OCI registry | 本頁收錄專案 |
| Docker Distribution（registry） | 最小化 registry 實作 | Harbor 的底層基礎，缺少權限與掃描 |
| Docker Hub／GHCR／ECR | 託管型 registry | SaaS 替代方案，Harbor 可與之同步 |
| [[helm-helm\|Helm]] | K8s 套件管理 | Harbor 可當 Chart 倉庫，互補 |

此比較為依專案定位整理的編輯分析，不是效能測試或採用率排名。

## 相關概念

← [[self-hosted]] · [[helm-helm]] · [[rancher-rancher]] · [[aquasecurity-trivy]]

## 來源

- [GitHub](https://github.com/goharbor/harbor)
- [官方文件](https://goharbor.io/docs/)
- README 快照：`raw/2026-12-09-goharbor-harbor.md`
- Metadata 快照：`raw/2026-12-09-goharbor-harbor.metadata.json`

---

| 欄位 | 資料 |
|---|---|
| GitHub | https://github.com/goharbor/harbor |
| Stars | 30,038（2026-12-09 快照） |
| License | Apache-2.0 |
| Language | Go |
| 最新版本 | v2.15.5 |
| 收錄日期 | 2026-12-09 |
