---
title: "Basalt"
slug: jesdga95-basalt
created: 2026-12-07
updated: 2026-12-07
stars: 3414
language: zh-TW
topics: ["模型推論與部署", "self-hosted", "llama-cpp", "MoE", "speculative-decoding"]
---

# Basalt

> ⭐3.4k · 針對 NVIDIA Blackwell（RTX 50／DGX Spark）最佳化的本地 LLM 推論引擎：MoE 專家放系統 RAM、可多 GPU、內建推測解碼，伺服器同時相容 OpenAI 與 Anthropic API。

## 快速導航

- 🧠 [[模型推論與部署]] — 單機本地推論與 API serving
- 🧬 [[Niko1221-Strata|Strata]] — Basalt fork 自 Strata（MIT）
- ⚡ [[gemma4-mtp-drafters|MTP 投機解碼]] — 每個模型預設開啟 drafter（MTP、DFlash 2、DSpark 等）
- 🏠 [[self-hosted]] — 模型與資料留在自己的機器上

## 是什麼

Basalt 是一個**本地大型語言模型推論引擎**，專門鎖定 NVIDIA Blackwell 架構：Linux／Windows x64 上的 sm_120 GPU（RTX 50 系列等），以及 DGX Spark（GB10，Arm64）與 RTX Spark 筆電（Windows on Arm）。它的策略和 [[Niko1221-Strata|Strata]] 一脈相承——事實上 Basalt 就是 **fork 自 Strata**——把放不進 VRAM 的部分（MoE 模型的 experts）放到系統 RAM，必要時再加更多 GPU。

它支援的模型清單很「當代」：Qwen3.8-Flash-Next、DeepSeek-V4.1-Flash、Qwen3.8-27B、Qwen4-35B-A3B、Qwen3.6-35B-A3B、Hy4-flash、Inkling 2 Mini、ERNIE-5.5-Flash、Gemma 4、GLM-5.3-Flash，多數支援 262K 到 1M context，並預設啟用推測解碼 drafter。每個模型都能讀文件（PDF、文字），部分模型能讀圖與影片（Flash-Next 用 NVDEC 在 GPU 解影格）。

伺服器同時講 **OpenAI 與 Anthropic API**，附 Web UI，因此可以直接接 Claude Code、OpenAI 相容客戶端或各種 Agent。模型以自家 `.basalt` 檔案格式打包，作者在 Hugging Face 提供現成的 pack（例如 NVFP4 + DQ6_K 混合精度），並為每個模型公開對照 BF16 參考的精度評估。

## 核心特色

- **Blackwell 專屬最佳化**：鎖定 sm_120 / sm_121，使用 NVFP4、FP8、int8 kernels，改編自 Infernix、NInfer 與 ggml／llama.cpp。
- **專家放 RAM + 多 GPU**：MoE experts 不進 VRAM 也能跑，`resident-experts` 常駐、`gpu-mode: peer` 多卡協作、KV cache 可 int8。
- **推測解碼預設開**：依模型使用 MTP、DFlash 2、DSpark、DFly2 或 assistant drafter 加速生成。
- **長 context 與多模態**：最高 1M context；文件、圖片、影片（需 `--vision` 與 FFmpeg）。
- **雙 API 相容**：OpenAI 與 Anthropic API，伺服器預設只聽 127.0.0.1，附 Web UI、`basalt-bench`、`basalt-probe` 診斷工具。
- **透明的精度報告**：每個模型都有 precision 文件與 quality-suite 方法說明，比較量化 pack 與 BF16 參考。

## 怎麼用

需求：Blackwell GPU、CUDA 13、CMake 3.24+、GCC 13+（Linux）、Python 3.12+，以及足夠放 experts 的系統 RAM。預編譯 Linux 檔需 glibc 2.38（Ubuntu 22.04 不行，請自行編譯或用容器）。

```sh
git clone https://github.com/jesdga95/basalt && cd basalt
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBASALT_MODELS=all
cmake --build build -j        # bin/basalt, basalt-bench, basalt-probe, basalt-vision
pip install -r requirements.txt
hf download jesdga/Qwen3.8-Flash-Next-Basalt Qwen3.8-FN-NVFP4-DQ6_K.basalt --local-dir models
```

`basalt_config.json`：

```json
{
  "version": 2,
  "models": [{ "model": "models/Qwen3.8-FN-NVFP4-DQ6_K.basalt", "gpu": "0,1", "gpu-mode": "peer", "kv": "int8" }],
  "engine": { "resident-experts": true },
  "server": { "port": 8080 }
}
```

```sh
bin/basalt serve --config basalt_config.json
```

本頁依 README 整理，未實際執行（手邊沒有 Blackwell 硬體）。

## 跟其他方案的關係

| 方案 | 定位 | 與 Basalt 的差異 |
|---|---|---|
| Basalt | Blackwell 專屬本地推論引擎 | 鎖定 sm_120／GB10，NVFP4 + experts 放 RAM + 推測解碼 |
| [[Niko1221-Strata\|Strata]] | 消費級電腦跑大型 MoE（GPU／RAM／SSD 分工） | Basalt 的上游；Strata 支援硬體更廣、有桌面 App，Basalt 專攻 Blackwell 與更多模型 |
| [[llama-cpp\|llama.cpp]] | 通用 GGUF 推論引擎 | 硬體與模型支援最廣；Basalt 借用 ggml 元件但做 Blackwell 深度最佳化 |
| [[FlashML-org-FreeToken\|FreeToken]] | CPU／GPU 協同的大型 MoE 引擎 | 同樣解決「MoE 放不進 VRAM」；Basalt 綁定 NVIDIA Blackwell |
| [[vLLM]]／[[sgl-project-sglang\|SGLang]] | 資料中心高吞吐 serving | 面向多 GPU 伺服器與多使用者；Basalt 面向單機工作站 |
| [[Ollama]] | 本地模型管理與 API | 重易用與生態；Basalt 重特定硬體上的極限效能 |

← [[模型推論與部署]] · [[self-hosted]] · [[llama-cpp]] · [[gemma4-mtp-drafters]] · [[embedded-AI]]

## 來源

- GitHub：https://github.com/jesdga95/basalt
- 官網：https://basalt.jgulfo.com
- 模型 pack：https://huggingface.co/jesdga
- Raw 檔案：`raw/2026-12-07-jesdga95-basalt.md`
- API metadata：`raw/2026-12-07-jesdga95-basalt.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/jesdga95/basalt |
| **Stars** | ⭐3,414 |
| **License** | MIT（第三方 kernels 與模型各依其授權） |
| **Language** | C++（CUDA） |
| **收錄日期** | 2026-12-07 |
