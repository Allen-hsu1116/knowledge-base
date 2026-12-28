---
title: NVIDIA Warp
slug: NVIDIA-warp
created: '2026-12-28'
updated: '2026-12-28'
stars: 8081
language: zh-TW
topics:
- 模型推論與部署
- world-model
- llm-internals
- AI-Agent
---

# NVIDIA Warp

> ⭐8.1k · NVIDIA 的 Python GPU 運算框架：把一般 Python 函式 JIT 編譯成 CPU／CUDA kernel，內建物理模擬、機器人、幾何處理與 FEM 原語，kernel 可微分並能接進 PyTorch／JAX／Paddle 的機器學習管線；Apache-2.0，非 LLM。

## 快速導航

- 🚀 [[模型推論與部署]] — 用 Python 寫 GPU kernel、CUDA graph capture、tile 程式設計與多 GPU（NCCL）
- 🌍 [[world-model]] — 可微分物理模擬是機器人與物理 AI 的訓練環境底座
- ⚙️ [[llm-internals]] — 與 Triton 類似的「Python 寫 kernel」路線，理解 GPU 運算的好入口
- 🤖 [[AI-Agent]] — 機器人／具身智慧的模擬器層，與 MuJoCo、Cosmos 同一條技術鏈

## 是什麼

Warp 是 NVIDIA 從 2022 年開源的 Python 框架（PyPI 套件名 `warp-lang`，最新 v1.20.1，2026-12-12 發佈），定位是「GPU 加速的模擬、機器人與機器學習」。你用 `@wp.kernel` 裝飾一般 Python 函式，Warp 會在執行時 JIT 編譯成高效的 C++／CUDA kernel，在 CPU 或 NVIDIA GPU 上平行執行；README 的 Quick Start 用 20 行模擬一百萬顆粒子的重力運動。

它不只是「Python 轉 CUDA」：框架附帶大量領域原語——向量／四元數／矩陣型別、Mesh 與 BVH 查詢、射線投射、Hash Grid、NanoVDB 體素、稀疏網格、FEM 有限元模組（`warp.fem`）、tile-based GPU 程式設計，以及與 PyTorch、JAX、Paddle、DLPack 的零拷貝互通。最關鍵的是 **kernel 可自動微分**，能把物理模擬直接嵌進神經網路訓練做梯度優化（例如形狀最佳化、拓撲最佳化、可微分 Navier-Stokes）。

在 NVIDIA 生態中，Warp 是 Isaac Lab、Newton 物理引擎與 Omniverse 背後常見的運算層；對知識庫而言，它屬於「物理 AI／科學運算」這條非 LLM 但與 AI 訓練密切相關的技術線，跟 [[NVIDIA-physicsnemo|PhysicsNeMo]]（學習式物理代理模型）、[[google-deepmind-mujoco|MuJoCo]]（剛體接觸物理）互補。

## 核心特色

- **Python → GPU kernel JIT**：`@wp.kernel`＋`wp.launch(dim=N)`，同一份程式可跑 CPU 或 CUDA；支援 CUDA graph capture 降低啟動開銷。
- **可微分程式設計**：kernel 自動產生反向傳播，`wp.Tape` 記錄計算圖，用於可微分模擬、逆向設計與參數辨識。
- **豐富模擬原語**：粒子、SPH 流體、DEM、波動方程、FDTD 電磁、Mesh／BVH／raycast、marching cubes、NanoVDB，涵蓋 core／geometry／fem／optim／tile／interop 六大範例目錄。
- **FEM 有限元模組**：擴散、彈性、Darcy、磁靜力、Kelvin-Helmholtz、自適應網格、非協調接觸、拓撲最佳化等範例。
- **ML 框架互通**：與 PyTorch、JAX、Paddle 互轉陣列並串接梯度，範例含 MLP、神經 SDF（cuTile 實驗模組）。
- **跨平台 wheel**：Windows x86-64（實驗性 Arm64）、Linux x86-64／AArch64、macOS Apple Silicon（僅 CPU）；預設 CUDA 13.4，另有 `+cu12` wheel。
- **多 GPU**：分散式範例以 NCCL 做 3-D FDTD 多 GPU 模擬。

## 怎麼用

```bash
# 需要 Python 3.11+；CUDA 加速需 R580+ 驅動與 Turing（sm_75）以上 GPU
pip install warp-lang

# 含範例與 USD 相關依賴
pip install "warp-lang[examples]"

# 執行範例 / 瀏覽範例原始碼
python -m warp.examples.core.example_fluid
python -m warp.examples.browse
```

```python
import warp as wp
import numpy as np

@wp.kernel
def gravity_step(pos: wp.array[wp.vec3], vel: wp.array[wp.vec3]):
    i = wp.tid()
    p = pos[i]
    acc = -1000.0 / (wp.length_sq(p) + 0.01) * wp.normalize(p)
    vel[i] = vel[i] + acc * 0.01
    pos[i] = pos[i] + vel[i] * 0.01

rng = np.random.default_rng(42)
pos = wp.array(rng.normal(size=(1_000_000, 3)), dtype=wp.vec3)
vel = wp.array(rng.normal(size=(1_000_000, 3)), dtype=wp.vec3)
for _ in range(100):
    wp.launch(gravity_step, dim=1_000_000, inputs=[pos, vel])
```

使用要點：

- macOS 只能跑 CPU（無 Metal 加速），要體驗 GPU 速度需 NVIDIA 顯卡或用 Colab 跑官方 4 本教學 notebook（Intro、Ising Model、2D Navier-Stokes、可微分模擬）。
- 預建 wheel 內含 NVIDIA 專有元件（NVRTC、CUDA runtime、libmathdx），受 NVIDIA Software License 規範，與主程式的 Apache-2.0 分開看。

## 跟其他方案的關係

| 方案 | Stars | 定位 | 可微分 | 與 Warp 的差異 |
|------|-------|------|--------|----------------|
| **Warp** | ⭐8.1k | Python JIT GPU kernel＋模擬原語 | ✅ | 通用運算框架，自己組模擬 |
| [[google-deepmind-mujoco\|MuJoCo]] | ⭐16.4k | 多關節接觸物理引擎 | 部分（MJX） | 現成剛體機器人引擎，Warp 偏底層積木 |
| [[NVIDIA-physicsnemo\|PhysicsNeMo]] | ⭐3.8k | 物理 AI 代理模型訓練框架 | ✅（PyTorch） | 學習式 surrogate；Warp 是數值模擬本身 |
| [[NVIDIA-cosmos\|NVIDIA Cosmos]] | — | 影片式世界模型平台 | — | 學「看起來」的物理，Warp 算真實數值 |
| Taichi | — | Python 嵌入式 GPU DSL | ✅ | 概念最接近，Warp 與 NVIDIA 生態整合更深 |
| OpenAI Triton | — | Python 寫 GPU kernel | ❌ | 專攻深度學習算子（矩陣、attention），Warp 專攻模擬 |

簡單來說：要現成機器人物理就用 MuJoCo，要訓練物理代理模型用 PhysicsNeMo，要自己寫可微分模擬或把 GPU 平行運算塞進 Python 管線，Warp 是 NVIDIA 官方的那塊積木。

← [[模型推論與部署]] · [[world-model]] · [[llm-internals]] · [[AI-Agent]] · [[NVIDIA-physicsnemo]] · [[google-deepmind-mujoco]] · [[NVIDIA-cosmos]]

## 來源

- GitHub: <https://github.com/NVIDIA/warp>
- 官方文件：<https://nvidia.github.io/warp/stable/>
- Release v1.20.1：<https://github.com/NVIDIA/warp/releases/tag/v1.20.1>
- 教學 notebook：<https://github.com/NVIDIA/accelerated-computing-hub/blob/main/tutorials/warp/README.md>
- 原始 README: `raw/2026-12-28-NVIDIA-warp.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | [NVIDIA/warp](https://github.com/NVIDIA/warp) |
| Stars | ⭐8,081（2026-12-28 快照） |
| License | Apache-2.0（預建 wheel 內含 NVIDIA 專有 CUDA 元件） |
| Language | Python ＋ C++／CUDA |
| 版本 | v1.20.1（2026-12-12 release） |
| 收錄日期 | 2026-12-28 |
