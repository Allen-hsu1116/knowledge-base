---
title: NOCA
slug: NVIDIA-NOCA
created: '2026-12-23'
updated: '2026-12-23'
stars: 8782
language: Python
topics:
- computer-use-agent
- sandbox
- AI-Agent
- MCP
- prompt-security
---

# NOCA（NVIDIA Open Computer Agent）

> ⭐8.8k · NVIDIA Labs 的實驗性 Computer-Use Agent 研究工具包：一個 Go CLI 同時開多台隔離 VM 與 OpenShell 沙箱，讓 Planner／Executor／Assessor 三角色 Agent 操作桌面、瀏覽器與終端機，並完整記錄工具核准與每一步動作；OSWorld 1.0 跑出 88.1%。

## 快速導航

- 🖥 [[computer-use-agent]] — 本專案就是一套「研究安全 Computer Use」的完整實驗平台
- 🧱 [[sandbox]] — Agent 跑在 [[NVIDIA-OpenShell\|OpenShell]] 沙箱，目標機器是另一台 VM，兩者分離
- 🤖 [[AI-Agent]] — Planner 規劃、Executor 執行、Assessor 驗收的多角色架構
- 🔌 [[MCP]] — 工具可從 MCP server 接入
- 🛡 [[prompt-security]] — 研究重點之一：沙箱政策、憑證分離與工具核准能否把 Agent 關在範圍內

## 是什麼

NOCA 全名 NVIDIA-Labs Open Computer Agent，2026 年 7 月建立、12 月釋出 v0.0.1，Apache-2.0 授權，對應論文 arXiv:2612.29645《NOCA: Secure, Scalable Computer Use》與 NVIDIA 部落格〈Five controls help keep computer-use agents within scope〉。官方定位很明確：**給研究者用的實驗工具**，研究 AI Agent 如何在桌面應用、瀏覽器與終端機之間安全地操作電腦，而不是給一般使用者的桌面助理。

它把系統拆成三塊：**CLI**（Go）負責開 VM、建沙箱、路由模型請求、啟動與監控任務；**Agent**（Python，基於 Pydantic AI，發佈成 `ghcr.io/nvidia/noca` 簽章映像）跑在 OpenShell 沙箱裡；**VM services** 是裝在目標機器上的 HTTPS 服務，讓 Agent 控制螢幕、瀏覽器與終端機。關鍵設計是「Agent 所在的沙箱」與「被操作的目標機器」分開，加上 CLI 的 router 把模型供應商金鑰擋在沙箱外——即使 Agent 被 prompt injection 也拿不到憑證。

在成績上，NOCA＋Claude Opus 5.5 在 OSWorld 1.0（360 題）完整成功 88.1%（含部分分數 90.8%）、OSWorld 2.1（108 題）44.4%（83.0%）、WebArena-Verified 76.4%；MyPCBench 上 Claude Opus 4.8 與 GPT-5.6-sol 分別 63.6%、60.3%。官方 demo 包含從街景照片反查拍攝座標、訂多段火車票、看 CAD 影片在 SolveSpace 重建零件、在 Overleaf 處理共同作者評論、在 KiCad 補電路並佈線。

## 核心特色

- **一個終端機指揮多台桌面**：官方示範 8 台 VM＋8 個沙箱＋8 個任務平行跑，全部由 CLI 腳本控制，適合大規模評測。
- **沙箱與目標機分離**：Agent 在 OpenShell 沙箱內（檔案系統與網路受執行期政策管控），透過 HTTPS 控制獨立的目標 VM（Multipass 建立，或用 SSH 接自己的機器 BYOVM）。
- **憑證隔離**：CLI router 代理模型請求，供應商 API key 不進沙箱；本機憑證用 Secret Service／systemd-creds 管理。
- **三角色 Agent**：Planner 拆步驟、Executor 用 computer／browser／terminal 工具執行、Assessor 依任務需求驗收；規劃與執行可用不同的 OpenAI 相容端點，不綁模型權重。
- **工具核准與人類回饋**：可設定哪些工具要人工批准、Agent 可在執行中提出 input request，研究者能即時介入。
- **完整稽核軌跡**：任務事件、動作軌跡（traj.jsonl）、summary、產出檔全部保存，便於分析失敗案例；另有 Lite mode 可不經模型直接下控制器指令。
- **供應鏈安全**：Agent 映像以 cosign 簽章驗證，release 附 controller 封存檔與第三方授權清單；另附 Codex harness 作為第三方 Agent 對照。

## 怎麼用

```bash
# macOS（Apple silicon）前置：Docker 引擎、Multipass、cosign
brew install docker colima cosign
brew install --cask multipass
colima start
export DOCKER_HOST="unix://$HOME/.colima/default/docker.sock"

# 安裝 NOCA CLI 並啟動 OpenShell gateway
NOCA_TAG=v0.0.1
curl -fsSL "https://github.com/NVIDIA/NOCA/releases/download/$NOCA_TAG/install.sh" \
  | NOCA_INSTALL_VERSION="$NOCA_TAG" sh
export PATH="$HOME/.local/bin:$PATH"
noca version
noca gateway start && noca gateway status

# 設定模型路由（以 NVIDIA API catalog 為例；金鑰只留在 router）
read -r -s -p 'NVIDIA API key: ' NVIDIA_API_KEY; export NVIDIA_API_KEY
noca router provider create --name docs-nvidia --type nvidia \
  --base-url https://integrate.api.nvidia.com --from-existing
noca router route add --alias noca/planning --provider docs-nvidia --model "$PLANNING_MODEL" --timeout 600
noca router route add --alias noca/general  --provider docs-nvidia --model "$GENERAL_MODEL"  --timeout 600
noca router start

# 建立 Ubuntu 24.04 目標桌面並安裝控制器
noca vm create --service-tag "$NOCA_TAG"
noca vm list
```

使用要點：

- 兩個模型都要支援 Chat Completions 與強制 tool call，general 模型還要能看截圖；可用同一個模型兼任。
- Linux／WSL2 需先 `noca credentials configure` 設好憑證後端；WSL2 改用 `noca vm add` 註冊既有桌面（BYOVM）。
- 這是研究原型（v0.0.1），會自動下載 OpenShell、Agent 映像與 VM 服務封存檔；模型呼叫會產生費用。

## 跟其他方案的關係

| 方案 | Stars | 類型 | 執行環境 | 安全設計 | 特點 |
|------|-------|------|----------|----------|------|
| **NOCA** | ⭐8.8k | 研究用 Computer-Use 工具包 | 隔離 VM＋OpenShell 沙箱 | 沙箱／目標分離、金鑰不進沙箱、工具核准 | 多 VM 平行、OSWorld 88.1% |
| [[trycua-cua\|CUA]] | ⭐16.9k | Computer-Use 基礎設施 | macOS／Linux 沙箱 VM | 沙箱隔離 | 偏開發者 SDK 與 benchmark |
| [[browser-use-browser-use\|Browser Use]] | ⭐98.3k | 瀏覽器 Agent | 瀏覽器 | 依部署而定 | 專注網頁、生態最大 |
| [[vercel-labs-agent-desktop\|agent-desktop]] | ⭐9.7k | 桌面操作 CLI | 本機 OS | accessibility tree refs | 不靠截圖、偏工具層 |
| [[Mininglamp-AI-Mano-P\|Mano-P]] | ⭐2.3k | GUI-VLA 模型 | 邊緣裝置 | — | 模型端方案 |
| [[NVIDIA-OpenShell\|OpenShell]] | ⭐10.6k | Agent 沙箱 | 容器沙箱 | 執行期政策、憑證代理 | NOCA 的底層沙箱 |

簡單說：CUA、Browser Use 偏「讓開發者把 Computer Use 做進產品」；NOCA 偏「讓研究者可重複、可稽核地評估 Computer Use 安全與能力」，並把 [[NVIDIA-OpenShell\|OpenShell]] 的沙箱政策實際用在一個完整 Agent 上。

## 相關概念

← [[computer-use-agent]] · [[sandbox]] · [[AI-Agent]] · [[MCP]] · [[prompt-security]] · [[NVIDIA-OpenShell]]

## 來源

- GitHub: <https://github.com/NVIDIA/NOCA>
- 文件：<https://docs.nvidia.com/noca/docs/overview>
- 論文：<https://arxiv.org/abs/2612.29645>
- NVIDIA 部落格：<https://research.nvidia.com/ai-security/five-controls-help-keep-computer-use-agents-within-scope>
- 原始 README: `raw/2026-12-23-NVIDIA-NOCA.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) |
| Stars | ⭐8,782（2026-12-23 快照） |
| License | Apache-2.0（第三方元件各自授權） |
| Language | Python（Agent）＋ Go（CLI） |
| 版本 | v0.0.1（2026-12-16 release） |
| 收錄日期 | 2026-12-23 |
