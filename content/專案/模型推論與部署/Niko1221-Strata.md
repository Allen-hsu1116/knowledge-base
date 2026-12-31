---
title: "Strata"
slug: Niko1221-Strata
created: 2026-12-06
updated: 2026-12-07
stars: 52003
language: zh-TW
topics: ["模型推論與部署", "llama-cpp", "MoE", "self-hosted", "Token-Optimization"]
---

# Strata

> ⭐52.0k · 把原本要在伺服器跑的大型 MoE 模型塞進消費級電腦：GPU／RAM／SSD 分工的本機推論引擎，附桌面 App 與終端機工具。

## 快速導航

- 🧠 [[模型推論與部署]] — 消費級異質硬體上的大型 MoE 推論，屬於本機部署路線
- 🦙 [[llama-cpp]] — 引擎使用 llama.cpp／ggml 的部分元件與 i-quant kernels
- 🏠 [[self-hosted]] — 免帳號、完全在自己電腦上跑，對外提供 OpenAI／Anthropic 相容 API
- ⚡ [[Token-Optimization]] — MTP 草稿 + prompt lookup 的推測解碼，提升每秒 token 數
- 🔁 [[FlashML-org-FreeToken]] — 同樣走 CPU／GPU 協同跑大型 MoE 的推論引擎，可對照

## 是什麼

Strata 是一個開源（MIT）的本機 AI 推論引擎與應用程式，目標是讓 Qwen3.8-Flash-Next、Qwen4-35B-A3B、Tencent Hy4-Flash、Inkling 2 Mini 這類大型模型，能在 12–24 GB 顯示卡、甚至 6 GiB 顯示卡或 16 GiB 記憶體的 Mac 上執行。它同時提供三種入口：一鍵安裝的桌面 App（Windows／Linux／macOS）、`strata launch` 終端機程式，以及給 Claude Code、Codex CLI、OpenCode、Hermes Agent、OpenClaw 等工具接用的 OpenAI／Anthropic 相容 API。

核心思路是「把整台電腦一起用」：MoE 模型由大量小專家（例如 24,576 個 experts）組成，但每個 token 只需要其中約 10 個。Strata 把每個 token 都要用到的部分（attention／DeltaNet mixer、router、shared experts、輸出頭、MTP 草稿層、KV cache 熱區）與「最常被叫到的專家」放在 GPU；全部專家則常駐在 RAM，由 CPU 就地平行計算 GPU 沒有的那些；SSD 上則放一張很大的 n-gram 查表，每個 token 只讀幾列。

這個 repo 在 2026-09 建立，到 2026-12 已累積 5 萬多顆星、6 千多個 fork，版本迭代很快（收錄時最新版 v0.2.28，2026-12-05 發布）。程式碼以 C++ 為主，另有大量 CUDA、Python、Metal 與前端程式碼；AMD HIP 後端由社群貢獻並驗證。

## 核心特色

- **GPU／RAM／SSD 三層分工**：GPU 放每個 token 都要用的權重和自適應 expert cache（聊天時持續學習哪些專家最熱），RAM 放全部專家、由 CPU 用 AVX-512／AVX2 kernel 同步計算，SSD 放 28.8 GB n-gram 表。官方說法是「VRAM 大小比 GPU 速度更重要」：每多 1 GB 大約多放 ~700 個專家。
- **猜測再驗證（推測解碼）**：模型自帶的 MTP 層一次草擬最多 3 個 token，大模型一次前向就把草稿全部驗證，平均每輪產出 2.4–3.2 個 token，宣稱同品質下快 1.6–1.8 倍；遇到程式碼修改、引用原文等重複內容，再用 prompt lookup 草擬最多 5 個 token（只在量測後划算時才開）。
- **長文分塊讀入**：prefill 一次最多吃 8,192 tokens，下一層的專家在當前層 attention 運算時經 PCIe 串流到 GPU，長文件可達每秒上千 tokens；對話會保留狀態，後續訊息只讀新增部分。
- **多種量化包（packs）**：自家 Strata Compact／Balanced／Ultra 與 SQ 系列，另支援 ISTA-DASLab（GSQ-RCO）、Unsloth（UD-Q4_K_XL 等）、Gyro 等第三方 GGUF，並附「依記憶體挑模型」指南。
- **廣泛硬體支援**：NVIDIA RTX 20–50 系列、AMD RX 7000／9000 與 AI PRO R9700（RX 6000 實驗性）、Intel Arc（Linux）、Apple Silicon M1+、AMD Strix Halo、NVIDIA DGX Spark。
- **工具串接**：`strata connect` 會列出各 Coding Agent 的接法；桌面 App 內含聊天、檔案與即時程式碼預覽，終端機版有模型活動、速度與記憶體監看畫面。

## 怎麼用

### 桌面 App

到 GitHub Releases 下載對應系統的安裝檔（例如 `Strata-0.2.28-macos-arm64.dmg`），安裝後選模型即可開始聊天；第一次啟動會依顯示卡自動下載對應引擎。

### 終端機

```sh
# Linux / macOS
curl -fsSL --connect-timeout 15 --max-time 120 \
  https://github.com/Niko1221/Strata/releases/latest/download/install.sh -o install.sh && sh install.sh

# 啟動並依提示下載、執行模型
strata launch

# 查看如何接到 Claude Code / Codex / Hermes Agent 等工具
strata connect
```

Windows 用 PowerShell：`irm -TimeoutSec 120 https://github.com/Niko1221/Strata/releases/latest/download/install.ps1 | iex`，裝完開新終端機再執行 `strata launch`。另有 Docker 與從原始碼建置的文件。

> 提醒：安裝腳本是「下載後直接執行」型，建議先看過 `install.sh` 內容再跑。本頁依 README 與 `docs/HOW_IT_WORKS.md` 整理，未在本機實測；速度數字為官方宣稱。

## 跟其他方案的關係

| 方案 | 定位 | 與 Strata 的差異 |
|---|---|---|
| Strata | 消費級硬體跑大型 MoE 的整合引擎 + App | 自適應 expert cache、MTP 推測解碼、SSD n-gram 表，鎖定特定模型深度最佳化 |
| [[llama-cpp\|llama.cpp]] | 通用 GGUF 推論引擎 | Strata 使用其 ggml 元件；llama.cpp 支援模型更廣但不做這套專家快取策略 |
| [[Ollama]] | 本地模型管理與 API | Ollama 重易用與模型生態；Strata 重「超出 VRAM 的大 MoE 也能跑得快」 |
| [[FlashML-org-FreeToken\|FreeToken]] | CPU／GPU 協同的大型 MoE 引擎 | 方向相近；Strata 另有完整桌面 App、終端機監看與工具串接 |
| [[FareedKhan-dev-kimi-k3-in-c\|kimi-k3-in-c]] | C99 + 磁碟串流的研究型引擎 | 研究導向、低常駐記憶體；Strata 偏產品化 |
| [[vLLM]] | 資料中心高吞吐 serving | vLLM 針對多 GPU 伺服器；Strata 針對單機個人電腦 |
| [[jesdga95-basalt\|Basalt]] | Fork 自 Strata 的 Blackwell 專屬引擎 | Basalt 鎖定 RTX 50／DGX Spark 與 NVFP4；Strata 硬體更廣並附桌面 App |

## 相關概念

← [[模型推論與部署]] · [[llama-cpp]] · [[self-hosted]] · [[Token-Optimization]] · [[Coding-Agent-CLI]] · [[jesdga95-basalt]] · [[physicsdolphin-nv-uefi-unlocker]]

## 來源

- GitHub：https://github.com/Niko1221/Strata
- 運作原理：https://github.com/Niko1221/Strata/blob/main/docs/HOW_IT_WORKS.md
- Raw 檔案：`raw/2026-12-06-Niko1221-Strata.md`
- API metadata：`raw/2026-12-06-Niko1221-Strata.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/Niko1221/Strata |
| **Stars** | ⭐52,003 |
| **License** | MIT（ggml 等第三方元件與模型檔各依其授權） |
| **Language** | C++（另含 CUDA、Python、Metal、TypeScript） |
| **最新版本** | v0.2.28（2026-12-05） |
| **收錄日期** | 2026-12-06 |
