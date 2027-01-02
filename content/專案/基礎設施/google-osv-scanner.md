---
title: OSV-Scanner
slug: google-osv-scanner
created: '2027-01-02'
updated: '2027-01-02'
stars: 12635
language: Go
topics:
- vulnerability-scanner
- supply-chain-security
- sbom
- security-tools
---

# OSV-Scanner

> ⭐12.6k · Google 官方的 OSV.dev 漏洞資料庫前端：掃原始碼目錄的 lockfile、容器映像、Linux OS 套件與 vendored C/C++，比對開放漏洞資料；支援呼叫分析降誤報、授權掃描、離線模式與實驗性 Guided Remediation 自動升版，Go、Apache-2.0。非 LLM。

## 快速導航

- 🛡 [[pentesting\|滲透測試]] — 依賴漏洞盤點是安全測試的第一步
- 🤖 [[Coding-Agent-CLI\|Coding Agent CLI]] — Agent 亂裝套件時的供應鏈把關工具
- 🔒 [[prompt-security\|Prompt 安全與越獄]] — Agent 安全的另一半：軟體供應鏈
- 🏠 [[self-hosted\|自架]] — 自架服務的映像與依賴定期掃描

## 是什麼

OSV-Scanner 是 Google 開源安全團隊做的依賴漏洞掃描器，是 [OSV.dev](https://osv.dev/) 開放漏洞資料庫的官方 CLI 前端，底層用可擴充的 OSV-Scalibr 函式庫做套件擷取。它把專案的依賴清單（package-lock、go.mod、pom.xml、Cargo.lock、requirements 等 19+ 種 lockfile）或容器映像內的套件，跟影響它們的已知漏洞對起來。

它的差異在資料來源：OSV.dev 彙整 GitHub Security Advisories、RustSec、Ubuntu security notices 等權威來源，採機器可讀的 OSV 格式精確描述「受影響版本範圍」，任何人都能提修正。相較於閉源資料庫，誤報少、來源透明。V2 版本又加上容器分層掃描、呼叫分析（判斷有漏洞的函式是否真的被呼叫）與 Guided Remediation。

在 AI 時代它的價值更明顯：Coding Agent 會大量替你 `npm install`／`pip install`，甚至產生不存在或被搶註的套件名。把 OSV-Scanner 放進 CI 或 Agent 的驗證迴圈，就能在合併前擋下已知漏洞依賴。它本身不是 LLM 工具，而是 Agent 工作流裡的確定性安全閘門。

## 核心特色

- **廣泛生態支援**：C/C++、Dart、Elixir、Go、Java、JavaScript、PHP、Python、R、Ruby、Rust；npm、pip、yarn、maven、go modules、cargo、gem、composer、nuget 等。
- **容器映像掃描**：分層感知，涵蓋 Alpine／Debian／Ubuntu OS 套件與 Go／Java／Node／Python 語言產物。
- **呼叫分析降誤報**：判斷漏洞函式是否實際被使用，只留可行動的警報；也能偵測 vendored C/C++ 程式碼。
- **授權掃描**：用 deps.dev 資料檢查依賴授權，可給 SPDX 白名單（如 `MIT,Apache-2.0`）。
- **離線模式**：先下載本地 OSV 資料庫，之後無網路也能掃，適合隔離環境。
- **Guided Remediation（實驗）**：依依賴深度、最低嚴重度、修正策略與投資報酬建議升版，可互動或自動改 manifest／lockfile。
- **資料隱私透明**：只送套件名、版本、生態與檔案雜湊，不傳原始碼；SLSA 3 建置、OpenSSF Scorecard。

## 怎麼用

### 安裝

```bash
# 建議從 releases 下載預編譯執行檔；或從原始碼
CGO_ENABLED=0 go install github.com/google/osv-scanner/v2/cmd/osv-scanner@latest
brew install osv-scanner   # macOS
```

### 常用指令

```bash
osv-scanner scan source -r /path/to/your/dir          # 遞迴掃 lockfile
osv-scanner scan image my-image-name:tag              # 掃容器映像
osv-scanner --licenses="MIT,Apache-2.0" ./repo        # 授權白名單
osv-scanner --offline --download-offline-databases ./repo   # 離線
osv-scanner fix -M path/to/package.json -L path/to/package-lock.json  # 建議升版
```

### 放進 Agent／CI 工作流

- Coding Agent 改完依賴後跑 `osv-scanner scan source -r .`，有 Critical 就要求 Agent 修正再提交。
- GitHub Actions 有官方 reusable workflow，可在 PR 上自動掃描。

### 使用界線

- `fix` 會觸發套件管理器執行腳本或走專案指定的外部 registry，**不要對不信任的專案執行**。
- 只處理「已知漏洞」；惡意套件、零日與 secrets 洩漏需搭配其他工具。

## 跟其他方案的關係

| 方案 | Stars | 類型 | 資料來源 | 強項 | 授權 |
|------|-------|------|----------|------|------|
| **OSV-Scanner** | ⭐12.6k | 依賴／映像漏洞掃描 | OSV.dev（開放） | 呼叫分析、Guided Remediation、離線 | Apache-2.0 |
| [[aquasecurity-trivy\|Trivy]] | ⭐40k | 全方位安全掃描 | 多來源 | IaC、secrets、K8s、SBOM 一把抓 | Apache-2.0 |
| [[openai-codex-security\|Codex Security]] | ⭐11.7k | LLM 安全掃描 CLI | LLM 推理 | 找邏輯漏洞並驗證修補 | 見原頁 |
| [[cloudflare-security-audit-skill\|Cloudflare Security Audit Skill]] | — | Agent Skill | LLM | 讓 Agent 做安全審查 | 見原頁 |
| Dependabot／Snyk | — | SaaS 依賴掃描 | GHSA／自有 | 自動 PR、商業支援 | 商業／部分免費 |

確定性掃描器（OSV-Scanner、Trivy）負責「已知漏洞」，LLM 類工具（Codex Security）負責「程式邏輯漏洞」，兩者疊起來才是完整的 Agent 時代安全流程。

## 相關概念

← [[pentesting]] · [[Coding-Agent-CLI]] · [[prompt-security]] · [[self-hosted]] · [[aquasecurity-trivy]] · [[openai-codex-security]]

## 來源

- GitHub: <https://github.com/google/osv-scanner>
- 文件：<https://google.github.io/osv-scanner/>
- 原始 README: `raw/2027-01-02-google-osv-scanner.md`
- Metadata: `raw/2027-01-02-google-osv-scanner.metadata.json`

---

| 項目 | 值 |
|------|-----|
| GitHub | [google/osv-scanner](https://github.com/google/osv-scanner) |
| Stars | ⭐12,635（2027-01-02 快照） |
| License | Apache-2.0 |
| Language | Go |
| 最新版本 | v2.8.1（2026-12-22） |
| 收錄日期 | 2027-01-02 |
