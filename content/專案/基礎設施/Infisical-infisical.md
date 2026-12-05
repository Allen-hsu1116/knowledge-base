---
title: "Infisical"
slug: Infisical-infisical
created: 2026-12-05
updated: 2026-12-05
stars: 31359
language: zh-TW
topics: ["prompt-security", "self-hosted", "AI-Agent", "AI-Gateway"]
---

# Infisical

> ⭐31.4k · 開源安全基礎設施平台：統一管理 secrets、憑證、金鑰、特權存取，以及 AI Agent 的 API 存取。

## 快速導航

- 🛡 [[prompt-security]] — Agent Vault 讓被 prompt injection 的 Agent 手上沒有真實憑證可洩漏
- 🤖 [[AI-Agent]] — 支援 Claude Code、Codex、OpenCode 與自建 Agent 的憑證代理
- 🏠 [[self-hosted]] — 可 Docker Compose 自架或使用 Infisical Cloud
- 🚪 [[AI-Gateway]] — 以代理在網路邊界注入憑證，概念上接近 API gateway

## 是什麼

Infisical 是開源的安全基礎設施平台，最早以 secrets 管理起家（取代散落各處的 `.env`），現在擴充為涵蓋 secrets、X.509 憑證與 PKI、KMS 金鑰管理、特權存取管理（PAM），以及 AI Agent 存取控制的一體化平台。主要以 TypeScript 開發、PostgreSQL 為後端，提供 Web 儀表板、CLI、多語言 SDK、Kubernetes Operator 與 API。

和這個 LLM 知識庫最相關的是 **Agent Vault**：Agent 呼叫 LLM 供應商、GitHub、Slack 等 API 時，請求先經過代理，由代理在網路邊界附上真正的憑證。Agent 本身從頭到尾拿不到真實 key，因此即使遭 prompt injection，也沒有秘密可外洩。存取範圍以 Access Bundle 分組，並以有時效的 Session 授權，每個請求都可加密記錄到你自己的 S3。

授權方面，儲存庫主體為 MIT，但 `ee/` 目錄內的企業功能另依 `ee/LICENSE` 需要 Infisical 授權，屬典型的 open-core 模式。

## 核心特色

- **Secrets 管理**：跨專案與環境集中管理；版本控制、Point-in-Time Recovery、定期輪替、動態（臨時）secrets、限時分享連結、Honey Token 誘餌憑證。
- **Secret Scanning**：CLI 可掃描 140+ 種 secret 類型與完整 git 歷史，並安裝 pre-commit hook 阻擋含秘密的 commit；也能掃 GitHub／GitLab／Bitbucket 每次 push。
- **憑證管理（PKI）**：內部 CA 階層、串接 Let's Encrypt／DigiCert 等外部 CA，支援 ACME、EST、SCEP，含探索、同步、到期告警與程式碼簽章。
- **KMS**：金鑰留在 Infisical 內以 API 加解密、簽章、MAC，支援 KMIP 與 Kubernetes 靜態加密、Sigstore Cosign。
- **PAM**：使用者以 SSO 身份登入，由 Infisical 即時代理到 PostgreSQL、SSH、Kubernetes、AD 等資源；含 session 錄影、審批與帳號探索。
- **Agent Vault**：憑證代理、Access Bundles、限時 Sessions（CLI／API 簽發）、加密 Session Logs。
- **平台能力**：SSO／LDAP／SCIM、多種機器身份驗證、RBAC 與臨時存取、稽核日誌串流、免開入站連線的 Gateway。

## 怎麼用

本機以 Docker 快速啟動（需 Git 與 Docker）：

```bash
git clone https://github.com/Infisical/infisical && cd infisical
cp .env.example .env
docker compose -f docker-compose.prod.yml up
# 開啟 http://localhost:80 建立帳號
```

掃描與防止秘密外洩：

```bash
infisical scan --verbose                      # 掃描完整 git 歷史
infisical scan install --pre-commit-hook      # 安裝 pre-commit hook
```

讓 Coding Agent 走 Agent Vault 的設定方式，請參考官方 Claude Code／Codex／OpenCode 指南。本頁依 README 整理，未在本機實測。

## 跟其他方案的關係

| 方案 | 定位 | 與 Infisical 的差異 |
|---|---|---|
| Infisical | 開源 secrets＋PKI＋KMS＋PAM＋Agent 存取 | 一體化、可自架、open-core |
| HashiCorp Vault | 老牌 secrets／加密服務 | 功能深但設定複雜；授權已改為 BSL |
| 雲端 Secrets Manager | AWS／GCP／Azure 原生服務 | 綁定單一雲；Infisical 可同步到這些服務 |
| [[AI-Gateway\|AI Gateway]] | 模型 API 路由、計費與限流 | 著重模型流量管理，Agent Vault 著重憑證隔離 |
| `.env` 檔直接給 Agent | 最簡單作法 | Agent 可讀到真實 key，prompt injection 風險最高 |

## 相關概念

← [[prompt-security]] · [[AI-Agent]] · [[self-hosted]] · [[AI-Gateway]] · [[open-source-business]]

## 來源

- GitHub：https://github.com/Infisical/infisical
- Agent Vault 文件：https://infisical.com/docs/documentation/platform/agent-vault/overview
- 自架說明：https://infisical.com/docs/self-hosting/overview
- 授權條款：https://github.com/Infisical/infisical/blob/main/LICENSE
- Raw 檔案：`raw/2026-12-05-Infisical-infisical.md`
- API metadata：`raw/2026-12-05-Infisical-infisical.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/Infisical/infisical |
| **Stars** | ⭐31,359 |
| **License** | MIT（`ee/` 目錄另依企業授權） |
| **Language** | TypeScript |
| **收錄日期** | 2026-12-05 |
