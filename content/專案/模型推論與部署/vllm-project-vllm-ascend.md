---
title: vLLM Ascend
slug: vllm-project-vllm-ascend
created: 2026-12-17
updated: 2026-12-17
stars: 3365
language: Python
topics:
  - vllm
  - llm-serving
  - inference
  - huawei-ascend
  - npu
---

# vLLM Ascend

> ⭐3.4k · vLLM 社群官方維護的華為昇騰（Ascend）NPU 硬體插件：透過 vLLM 的 Hardware Pluggable 介面，讓 Transformer、MoE、Embedding、多模態模型不改 vLLM 主程式就能跑在昇騰 NPU 上。

## 快速導航

- 🔗 [[vLLM]] — 上游推論服務引擎，vLLM Ascend 是它的昇騰後端
- 🔗 [[模型推論與部署]] — 推論加速、部署架構與硬體後端選擇
- 🔗 [[sgl-project-sglang]] — 另一個高吞吐 serving 引擎，可對照硬體支援策略
- 🔗 [[tile-ai-tilelang]] — 同樣支援 Ascend 950 的 kernel 編譯層
- 🔗 [[kvcache-ai-ktransformers]] — 也支援 Ascend NPU 的 MoE 異質推論框架

## 是什麼

vLLM Ascend（`vllm-ascend`）是 `vllm-project` 組織底下、由社群維護的硬體插件，目的是讓 [[vLLM]] 能「無縫」跑在華為昇騰 NPU 上。它遵循 vLLM 在 2024 年底提出的 [RFC: Hardware pluggable](https://github.com/vllm-project/vllm/issues/11162)：vLLM 主程式只定義硬體抽象介面，各家加速器以獨立 repo 的插件形式實作，昇騰的整合就不必塞進 vLLM 主線、兩邊可以分開開發與測試。官方 README 稱這是 vLLM 社群支援昇騰後端的「推薦做法」。

實際上它就是 vLLM 的另一個 backend：你照樣用 `vllm serve` 或 Python `LLM` API，底層的 attention、通訊、kernel 改走 CANN（昇騰的計算架構）＋ PyTorch／TorchNPU。官方表示 Transformer 類、Mixture-of-Experts（MoE）、Embedding 與多模態 LLM 都能在昇騰上執行，詳細模型與功能清單看 Support Matrix。2025 年曾發布大規模 Expert Parallelism（EP）部署教學，用戶案例涵蓋 LLaMA-Factory、verl、TRL、GPUStack 等微調／強化學習／部署場景。

版本與 vLLM 同步：每個 vLLM 版本會開 `releases/vX.Y.Z` 分支並由 Ascend CI 把關，`main` 追 vLLM main。收錄時最新為 v0.30.0.post2（2026-12-08）。收錄原因是它在 GitHub Trending，且代表「非 NVIDIA 硬體如何接入主流 serving 引擎」的典型路線，對理解國產算力上的 LLM 部署很有參考價值。

## 核心特色

- **Hardware Pluggable 架構**：依 vLLM 官方 RFC 實作硬體插件，昇騰整合與 vLLM 主線解耦，獨立發版、獨立 CI。
- **與 vLLM 版本對齊**：`main` 對應 vLLM main，另維護 `releases/v0.13.0`～`v0.30.0` 等分支；只修 bug 的舊分支與持續開發的分支分開標註。
- **模型覆蓋廣**：Transformer、MoE、Embedding、多模態 LLM 皆可在昇騰執行，支援清單集中在 Support Matrix。
- **大規模 MoE 部署**：提供 Large-scale Expert Parallelism（EP）部署指南，針對 DeepSeek 類 MoE 模型的多卡多機場景。
- **預建容器映像**：`quay.io/ascend/vllm-ascend:<TAG>` 內含驗證過的 CANN、NNAL、PyTorch、TorchNPU、vLLM、vLLM Ascend 版本組合；A2／A3／950DT 映像另含 Triton Ascend。
- **硬體範圍明確**：Atlas 800I A2、Atlas 800I A3、Atlas 300I Duo、950PR／950DT 等產品；作業系統僅 Linux。
- **社群運作公開**：每週三 15:00（UTC+8）例會、Slack #SIG-Ascend、使用者論壇、DeepWiki 與工程部落格。

## 怎麼用

### 前置需求（README 所列）

- 硬體：Atlas 800I A2／A3、Atlas 300I Duo、950PR／950DT 等昇騰產品
- OS：Linux；Python 3.12；CANN 9.2.1；PyTorch 2.13.0、TorchNPU 2.13.0.post1；vLLM 需與 vllm-ascend 同版本

### 用官方容器快速啟動（Quick Start）

```bash
export IMAGE=quay.io/ascend/vllm-ascend:v0.30.0.post2
docker pull "$IMAGE"

export DEVICE=/dev/davinci0
docker run --rm --name vllm-ascend --shm-size=1g \
  --device "$DEVICE" --device /dev/davinci_manager \
  --device /dev/devmm_svm --device /dev/hisi_hdc \
  -v /usr/local/dcmi:/usr/local/dcmi \
  -v /usr/local/bin/npu-smi:/usr/local/bin/npu-smi \
  -v /usr/local/Ascend/driver/lib64/:/usr/local/Ascend/driver/lib64/ \
  -v /usr/local/Ascend/driver/version.info:/usr/local/Ascend/driver/version.info \
  -v /etc/ascend_install.info:/etc/ascend_install.info \
  -v "$HOME/.cache:/root/.cache" -p 8000:8000 -it "$IMAGE" bash

# 容器內：確認 NPU 可用後啟動 OpenAI 相容服務
npu-smi info
vllm serve Qwen/Qwen3-0.6B
```

國內拉映像慢時，可把 `quay.io` 前綴換成 `m.daocloud.io/quay.io` 或 `quay.nju.edu.cn`（保留完整 tag，含 `-a3`、`-310p`、`-950dt`、`-openeuler` 等後綴）。pip、CANN 與原始碼安裝方式見官方 Installation Guide。

> 本頁指令依官方 README 與 v0.30.0 Quick Start 整理，收錄時未在昇騰硬體上實際執行。沒有昇騰卡可透過華為 HiDevLab 線上開發平台申請算力。

## 跟其他方案的關係

| 方案 | 硬體 | 與 vLLM 的關係 | 定位 |
|------|------|----------------|------|
| **vLLM Ascend** | 華為昇騰 NPU | vLLM 官方硬體插件 | 在昇騰上跑 vLLM 的推薦路線 |
| [[vLLM]] | NVIDIA／AMD GPU 為主 | 上游本體 | 高吞吐 PagedAttention 推論服務 |
| [[sgl-project-sglang\|SGLang]] | GPU 為主 | 獨立引擎 | RadixAttention、結構化生成 serving |
| [[NVIDIA-TensorRT-LLM\|TensorRT-LLM]] | NVIDIA GPU | 無（替代方案） | NVIDIA 官方極致最佳化推論 |
| [[openvinotoolkit-openvino\|OpenVINO]] | Intel CPU／GPU／NPU | 無（替代方案） | Intel 硬體的模型最佳化與部署 |
| [[kvcache-ai-ktransformers\|KTransformers]] | 異質（含 Ascend） | 無 | CPU／GPU 協同跑大型 MoE |

此比較為依各專案公開說明整理的編輯分析，非實測。vLLM Ascend 的價值不在演算法創新，而是「沿用 vLLM 的 API 與生態，只換掉硬體層」，因此已在 NVIDIA 上用 vLLM 的服務遷到昇騰時改動最小；代價是版本必須與 vLLM、CANN、TorchNPU 嚴格對齊。

← [[vLLM]] · [[模型推論與部署]] · [[sgl-project-sglang]] · [[tile-ai-tilelang]] · [[self-hosted]]

## 來源

- GitHub: <https://github.com/vllm-project/vllm-ascend>
- 官方文件：<https://docs.vllm.ai/projects/ascend/en/latest/>
- v0.30.0 Quick Start：<https://docs.vllm.ai/projects/ascend/en/v0.30.0/getting_started/quick_start.html>
- Hardware pluggable RFC：<https://github.com/vllm-project/vllm/issues/11162>
- 原始 README: `raw/2026-12-17-vllm-project-vllm-ascend.md`
- Metadata: `raw/2026-12-17-vllm-project-vllm-ascend.metadata.json`

---

| 項目 | 值 |
|------|-----|
| GitHub | [vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend) |
| Stars | ⭐3,365（2026-12-17 快照） |
| License | Apache-2.0 |
| Language | Python |
| 最新版本 | v0.30.0.post2（2026-12-08） |
| 收錄日期 | 2026-12-17 |
