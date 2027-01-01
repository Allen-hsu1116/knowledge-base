---
title: MiniCPM-o／MiniCPM-V（OpenBMB）
slug: OpenBMB-MiniCPM-o
created: '2027-01-01'
updated: '2027-01-01'
stars: 28048
language: Python
topics:
- multimodal
- omni-modal
- full-duplex
- on-device
- MoE
- speech
---

# MiniCPM-o／MiniCPM-V（OpenBMB）

> ⭐28.0k · 清華 THUNLP＋面壁智能的端側多模態模型家族：2026-12-29 開源 MiniCPM-o 5.5（35B-A3B MoE），號稱首個「原生全雙工全模態 Agent 模型」，可邊看、邊聽、邊說、邊呼叫工具；同 repo 也收 MiniCPM-V 4.7 視覺語言模型；程式碼與權重 Apache-2.0。

## 快速導航

- 🧠 [[模型推論與部署]] — GGUF／AWQ／GPTQ 量化、vLLM／SGLang／llama.cpp-omni、M4 iPad 與 iPhone 端側推論
- 🎙 [[語音辨識\|語音辨識 (ASR/TTS)]] — 即時語音理解＋語音生成，全雙工可被打斷
- 👁 [[computer-vision]] — 即時影片串流、圖片、多圖、文件理解
- 🤖 [[AI-Agent]] — 前台即時對話、背景委派 CUA／Codex／Claude Code 的雙層 Agent 架構

## 是什麼

MiniCPM-o 是 OpenBMB（清華大學 NLP 實驗室 THUNLP 與面壁智能 ModelBest）維護的多模態模型 repo，涵蓋兩條產品線：**MiniCPM-V**（Vision，圖片／影片／文件理解）與 **MiniCPM-o**（Omni，視覺＋語音＋文字的即時互動）。這個系列的定位一直是「手機上跑得動的 GPT-4V 等級 MLLM」，MiniCPM-V 在 2024-05、MiniCPM-o 在 2025-01 都曾拿下 GitHub Trending 第一。

最新主角 **MiniCPM-o 5.5**（API 2026-12-23 上線，權重 2026-12-29 開源）採 **35B-A3B MoE**（總參數 35B、每 token 啟用約 3B），官方稱為全球首個「原生全雙工全模態 Agent 模型」。所謂全雙工，是模型在說話的同時仍持續接收即時影片與音訊，可以被使用者插話（barge-in）打斷並立刻調整；5.5 再把這個能力從「對話」延伸到「行動」——工具在背景執行時，模型依然在看、在聽、在回應。

另一條線 **MiniCPM-V 4.7**（2026-10-12）提供 35B-A3B 與 1B 兩個版本，是系列首個 MoE；配合 Lookahead Expert Scheduling（LES）推論加速，官方數據是在 iPhone 17 Pro Max 上以約 3 GB 記憶體跑到 13+ tokens/s。2026-10 另外開源了 MiniCPM-OCR 套件（OCR 1.0＋結果校驗模型 Jev）。

## 核心特色

- **OmniAgent-Flow 全雙工工具呼叫**：用分時多工（TDM）把即時影像、音訊、語音輸出、推理與工具呼叫交錯在同一條時間軸上，工具跑的時候不中斷對話。
- **DuFlex 可客製互動**：透過輕量 harness 調整（多模態 context、prompt、工具設定）決定模型監看什麼、何時開口或默默執行、輸出語音還是結構化 UI。
- **前台／背景並行**：5.5 當即時前台，把電腦操作（CUA）與長任務委派給背景模型或外部 Agent（如 Codex、Claude Code），透過 CPM-o Desktop 與 AgentBus 共享記憶，在對話中派發、更新或取消任務。
- **端側低延遲**：LES 2.0 同時加速 prefill 與 decode，搭配記憶體與量化優化，記憶體 42.4 → 7.58 GiB（-82%），P95 決策延遲 2.28 s → 0.88 s，可在 M4 iPad 即時執行。
- **Benchmark**（官方自報）：Omni-StreamingEval 76.6、FDB v1.5 86.4、FDB v3 60.0，宣稱為 100B 以下全模態模型 SOTA，並超過 Doubao-Seed-Realtime-1.0、GPT-Live-1、Gemini 4 Live 對應分數。
- **廣泛硬體與 serving**：Day 0 支援華為昇騰、Intel、AMD、沐曦 MetaX、後摩、Calculet；可直接跑在 vLLM、vLLM-Omni、SGLang-Omni、llama.cpp、llama.cpp-omni。
- **MiniCPM-V 4.7**：4×／16× 混合視覺 token 壓縮、DSpark 推測解碼頭（BF16／GGUF）、支援 iOS／Android／HarmonyOS，並開源 Self-Replay Fine-Tuning（SRFT）降低微調遺忘。

## 怎麼用

### 取得權重

```bash
# BF16 權重（Hugging Face）
huggingface-cli download openbmb/MiniCPM-o-5_5 --local-dir ./MiniCPM-o-5_5

# 量化版本：GGUF（llama.cpp 系）、AWQ、GPTQ
huggingface-cli download openbmb/MiniCPM-o-5_5-gguf --local-dir ./MiniCPM-o-5_5-gguf

# MiniCPM-V 4.6 也可直接用 Ollama
ollama run minicpm-v4.6
```

### 部署路線

- **雲端／GPU 伺服器**：依 repo 內 `docs/minicpm_o5dot5/vllm.md` 用 vLLM／vLLM-Omni，或依 SGLang-Omni cookbook 部署。
- **Apple Silicon 本機**：依 `openbmb/llama.cpp-omni` 的 SKILL.md 走 llama.cpp-omni，這份文件本身就是寫給 Coding Agent 執行的部署 Skill。
- **桌面 App 與電腦操作**：使用 CPM-o Desktop，由 5.5 擔任語音／視訊前台，背景接其他模型或 Agent 做 CUA。
- **先試用**：官方平台 playground 與 API（modelbest.ai，另有中國大陸站）。

### 使用界線

- 官方註明 5.5 **尚不支援端到端 CUA**，電腦操作必須搭配背景模型或 Agent。
- Benchmark 多為官方自報，且比較對象的版本與設定需自行核對。
- 即時影像＋語音屬高度敏感資料，端側部署才能確保不出機；走官方 API 則資料會送到雲端。

## 跟其他方案的關係

| 方案 | Stars | 類型 | 即時全雙工 | 端側 | 授權 |
|------|-------|------|-----------|------|------|
| **MiniCPM-o 5.5** | ⭐28.0k | 全模態 MoE（35B-A3B） | ✅ 含工具呼叫 | ✅ M4 iPad | Apache-2.0 |
| MiniCPM-V 4.7 | （同 repo） | 視覺語言模型（35B-A3B／1B） | — | ✅ 手機 | Apache-2.0 |
| [[OpenBMB-VoxCPM\|VoxCPM]] | ⭐31.0k | TTS／聲音克隆（同團隊） | — | ✅ | Apache-2.0 |
| [[microsoft-VibeVoice\|VibeVoice]] | — | 長篇語音生成 | — | 部分 | 見原頁 |
| Qwen Omni 系列 | — | 全模態模型 | 部分 | 依尺寸 | 依模型 |
| GPT Realtime／Gemini Live | — | 閉源即時語音視訊 API | ✅ | ❌ | 商業 |

MiniCPM-o 的差異在「開源＋端側＋全雙工＋工具呼叫」四者同時成立；要純文字語音合成可看同團隊的 VoxCPM，要部署引擎則參考 [[vLLM]]、[[llama-cpp]]、[[Ollama]]。

## 相關概念

← [[模型推論與部署]] · [[語音辨識\|語音辨識 (ASR/TTS)]] · [[computer-vision]] · [[generative-AI]] · [[AI-Agent]] · [[computer-use-agent]] · [[OpenBMB-VoxCPM]]

## 來源

- GitHub: <https://github.com/OpenBMB/MiniCPM-o>
- Hugging Face：<https://huggingface.co/openbmb/MiniCPM-o-5_5>
- 部署 Skill：<https://github.com/openbmb/llama.cpp-omni/blob/main/docs/SKILL.md>
- 原始 README: `raw/2027-01-01-OpenBMB-MiniCPM-o.md`
- Metadata: `raw/2027-01-01-OpenBMB-MiniCPM-o.metadata.json`

---

| 項目 | 值 |
|------|-----|
| GitHub | [OpenBMB/MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o) |
| Stars | ⭐28,048（2027-01-01 快照） |
| License | Apache-2.0（程式碼與權重） |
| Language | Python |
| 最新動態 | MiniCPM-o 5.5 開源（2026-12-29） |
| 收錄日期 | 2027-01-01 |
