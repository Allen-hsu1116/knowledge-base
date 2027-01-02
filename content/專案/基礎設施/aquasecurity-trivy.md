---
title: Trivy
slug: aquasecurity-trivy
created: 2026-12-17
updated: 2026-12-17
stars: 40487
language: Go
topics:
  - security
  - vulnerability-scanner
  - sbom
  - devsecops
  - kubernetes
  - supply-chain-security
---

# Trivy

> ⭐40.5k · Aqua Security 的開源全方位安全掃描器：一個 CLI 掃容器映像、檔案系統、Git repo、VM 映像與 Kubernetes，找出 CVE 弱點、IaC 錯誤設定、外洩 secrets、授權問題並產出 SBOM；屬 DevSecOps 基礎設施，非 LLM 專用工具。

## 快速導航

- 🔗 [[goharbor-harbor]] — Harbor 可用 `--with-trivy` 內建 Trivy 做映像弱點掃描
- 🔗 [[pentesting]] — 安全測試與 AI 資安工具的整理頁
- 🔗 [[Infisical-infisical]] — secrets 管理，對應 Trivy 的 secret 掃描
- 🔗 [[self-hosted]] — 自架 LLM／Agent 服務上線前的映像與設定檢查
- 🔗 [[kelseyhightower-kubernetes-the-hard-way]] — 理解 K8s 後再用 Trivy 掃叢集

## 是什麼

Trivy（發音近 **tri**gger + en**vy**）是 Aqua Security 開源、以 Go 撰寫的安全掃描器。它的設計概念很清楚：有一組「targets」（能掃什麼）和一組「scanners」（能找什麼）。Targets 包括容器映像、本機檔案系統、遠端 Git repository、虛擬機映像與 Kubernetes 叢集；scanners 則包括使用中的 OS 套件與軟體相依（產出 SBOM）、已知弱點（CVE）、IaC 問題與錯誤設定、敏感資訊與 secrets、軟體授權。

因為是單一 binary、沒有外部服務依賴，Trivy 很容易塞進各種流程：開發者本機用 `brew` 安裝跑一次、CI 用官方 GitHub Action 擋住有高風險 CVE 的 PR、Kubernetes 上用 trivy-operator 持續掃描、VS Code 外掛在編輯時提示。Harbor 等映像倉庫也內建 Trivy 作為預設掃描器。商業版 Aqua 平台則在 Trivy 之上提供更完整的安全管理。

收錄原因是它在 GitHub Trending。雖然不是 LLM 工具，但在 AI 工程實務上很相關：自架 [[vLLM]]、Ollama、Agent 沙箱等服務多以容器部署，映像裡的 Python／CUDA 相依常常非常龐大；Coding Agent 自動加套件、寫 Dockerfile 與 K8s manifest 時，也需要一道確定性的「供應鏈與設定」檢查閘門，Trivy 正好扮演這個角色。

## 核心特色

- **多目標掃描**：容器映像、檔案系統、遠端 Git repo、VM 映像、Kubernetes 叢集，同一套 CLI 語法 `trivy <target> <subject>`。
- **多種掃描器**：CVE 弱點、IaC 錯誤設定（Terraform、K8s YAML、Dockerfile 等）、secrets、授權、SBOM，可用 `--scanners` 自由組合。
- **SBOM 產生**：列出映像或專案實際使用的 OS 套件與語言相依，作為軟體供應鏈稽核基礎。
- **語言與平台覆蓋廣**：支援多數主流程式語言、作業系統與平台（詳見 Scanning Coverage）。
- **生態整合**：官方 GitHub Action、Kubernetes Operator、VS Code 外掛，Harbor 等倉庫內建。
- **發行管道多**：Homebrew、Docker 映像、GitHub Release binary，另有每次 push 產出的 canary build（不建議生產使用）。
- **Apache-2.0 開源**：Aqua Security 維護，商業版 Aqua 提供進階功能。

## 怎麼用

### 安裝

```bash
# macOS / Linux（Homebrew）
brew install trivy

# 或用 Docker
docker run aquasec/trivy --help
```

### 常見用法

```bash
# 掃容器映像的弱點
trivy image python:3.4-alpine

# 掃專案目錄：弱點 + secrets + 錯誤設定
trivy fs --scanners vuln,secret,misconfig myproject/

# 掃整個 Kubernetes 叢集並輸出摘要
trivy k8s --report summary cluster
```

### 放進 CI

用官方 [trivy-action](https://github.com/aquasecurity/trivy-action) 在 GitHub Actions 掃描建出來的映像；若讓 Coding Agent 產生 Dockerfile 或新增相依，可把 Trivy 結果當作合併前的確定性檢查。

> 本頁指令依官方 README 整理，收錄時未在本機實際執行。

## 跟其他方案的關係

| 方案 | 掃描範圍 | 型態 | 定位 |
|------|---------|------|------|
| **Trivy** | 映像、FS、Git、VM、K8s；CVE／IaC／secret／授權／SBOM | 開源 CLI | 一站式 DevSecOps 掃描器 |
| Grype + Syft | 弱點（Grype）＋SBOM（Syft） | 開源 CLI | Anchore 的拆分式組合 |
| [[google-osv-scanner\|OSV-Scanner]] | lockfile、容器映像、OS 套件、vendored C/C++；授權 | 開源 CLI（Google） | OSV.dev 開放資料、呼叫分析降誤報、Guided Remediation |
| Docker Scout | 映像弱點與 SBOM | Docker 內建服務 | Docker 生態整合 |
| [[goharbor-harbor\|Harbor]] | 倉庫層掃描（內建 Trivy） | 自架映像倉庫 | 存放＋掃描＋簽章 |
| [[openai-codex-security\|Codex Security]] | 程式碼安全發現與修補 | LLM 驅動 CLI／SDK | AI 找漏洞＋驗證＋修補 |

此比較為依各專案公開說明整理的編輯分析，非實測。Trivy 屬「規則／資料庫比對」的確定性掃描，結果可重現；[[openai-codex-security\|Codex Security]] 這類 LLM 驅動工具擅長找邏輯漏洞但結果需驗證。兩者適合互補：Trivy 守住已知 CVE 與設定錯誤，LLM 工具處理需要推理的問題。

← [[pentesting]] · [[goharbor-harbor]] · [[self-hosted]] · [[Infisical-infisical]] · [[openai-codex-security]] · [[google-osv-scanner]]

## 來源

- GitHub: <https://github.com/aquasecurity/trivy>
- 官網：<https://trivy.dev>
- 文件：<https://trivy.dev/docs/latest/>
- 原始 README: `raw/2026-12-17-aquasecurity-trivy.md`
- Metadata: `raw/2026-12-17-aquasecurity-trivy.metadata.json`

---

| 項目 | 值 |
|------|-----|
| GitHub | [aquasecurity/trivy](https://github.com/aquasecurity/trivy) |
| Stars | ⭐40,487（2026-12-17 快照） |
| License | Apache-2.0 |
| Language | Go |
| 最新版本 | v0.77.0（2026-12-01） |
| 收錄日期 | 2026-12-17 |
