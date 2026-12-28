---
title: NVIDIA PhysicsNeMo
slug: NVIDIA-physicsnemo
created: '2026-12-19'
updated: '2026-12-28'
stars: 3824
language: zh-TW
topics:
- 模型推論與部署
- world-model
- diffusion-model
- AI-Skills
---

# NVIDIA PhysicsNeMo

> ⭐3.8k · NVIDIA 開源的 PyTorch 物理 AI（Physics ML／SciML）框架：FNO、MeshGraphNet、Transolver、GraphCast 等模型家族＋端到端訓練食譜，用於 CFD、氣象、結構、地球物理代理模型；非 LLM。

## 快速導航

- 🧠 [[模型推論與部署]] — 訓練、分散式擴展與部署科學 AI 模型
- 🌍 [[world-model]] — 以神經網路模擬物理世界，與 [[NVIDIA-cosmos]] 同屬 NVIDIA Physical AI 版圖
- 🌫 [[diffusion-model]] — 內建擴散工具包，用於區域氣象預報與反演問題
- 🛠 [[AI-Skills]] — 附兩個給 Codex／Claude Code 的官方 skill

## 是什麼

PhysicsNeMo（前身 Modulus）是 NVIDIA 的開源 PyTorch 框架，專門做物理機器學習（Physics ML）、科學機器學習（SciML）與工程 AI。核心用途是訓練「代理模型（surrogate）」：用神經網路近似昂貴的數值模擬（CFD、有限元素、氣象模式），把需要數小時的模擬縮短到秒級推論，用於設計迭代與即時預測。

它提供可重用的函式庫元件與端到端的訓練食譜。展示案例涵蓋車輛外部空氣動力學、StormCast 生成式區域天氣預報、半導體封裝 underfill 點膠、整車碰撞變形、Diffusion 全波形反演（地球物理）、心血管血流、資料中心散熱氣流、金屬燒結變形等。

架構分三層，並以 import-linter 合約強制依賴方向：應用與工作流（examples、active learning、diffusion）→ 物理 AI 建構元件（models、datapipes、metrics、`ShardTensor` 域平行、optim）→ 可重用基礎（Mesh／DomainMesh、NN 層與數值運算、distributed FFT、checkpoint 等）。最新 release 為 v2.3.0（2026-11-21）。

## 核心特色

- **PyTorch 原生、可組合**：所有模型都是一般的 `torch.nn.Module`，可只拿一個 layer 或算子嵌入現有流程。
- **科學資料表示**：原生處理規則網格、非結構網格、點雲、圖、巢狀物理場。
- **單一樣本切分**：`ShardTensor` 域平行把一個高解析度樣本切到多張 GPU，可與 DDP／FSDP2 並用。
- **代理模型家族**：FNO／DPOT、MeshGraphNet／VFGN、Transolver／FLARE、GeoTransolver、DoMINO、FIGConvNet、GLOBE、AeroJEPA（實驗）。
- **氣象模型**：AFNO、GraphCast、Pangu-Weather、FengWu、DLWP／DLWP-HEALPix。
- **生成與反演**：Diffusion U-Net、DiT、TopoDiff（拓撲最佳化）。
- **主動學習迴圈**：挑選下一批最值得跑的模擬，降低資料成本。
- **Coding Agent Skills**：PhysicsNeMo Discover（找模型／範例）與 ShardTensor（加入域平行與多 GPU 測試），各附評測 BENCHMARK。

## 怎麼用

### 安裝

```bash
# CUDA 13（預設建議）
pip install "nvidia-physicsnemo[cu13]"

# CUDA 12（僅 Linux，需指定 PyTorch index）
pip install "nvidia-physicsnemo[cu12]" --extra-index-url https://download.pytorch.org/whl/cu129

# 加 GNN 選配
pip install "nvidia-physicsnemo[cu13,gnns]"

# 從原始碼（uv）
git clone https://github.com/NVIDIA/physicsnemo.git
cd physicsnemo && uv sync --extra cu13
```

### 起手方式

- 依物理領域挑 recipe：CFD 外部空氣動力、氣象、結構、地球物理、醫療等，在 `examples/` 中修改成自己的幾何與資料。
- 依資料表示挑模型：規則網格→FNO；非結構網格→MeshGraphNet；大型點雲→Transolver／FIGConvNet；經緯度場→GraphCast。
- 生態系延伸：資料前處理用 PhysicsNeMo Curator、工程推論用 PhysicsNeMo CFD、氣象部署用 Earth2Studio。

### 使用界線

- `physicsnemo.experimental` 下的 API 可能變動；穩定模組才遵循語意化版本。
- 部分 datapipe 與範例會下載外部資料集或 checkpoint，授權需自行確認。
- 代理模型只在訓練分布內可信，正式工程決策仍需用數值模擬驗證。

## 跟其他方案的關係

| 方案 | 定位 | 與 PhysicsNeMo 的差異 |
|---|---|---|
| PhysicsNeMo | 通用物理 AI 訓練框架＋食譜 | 涵蓋 CFD、氣象、結構等多領域 |
| [[NVIDIA-cosmos\|NVIDIA Cosmos]] | 機器人／自駕的影片式世界模型平台 | 學「看起來」的物理；PhysicsNeMo 學數值物理場 |
| Earth2Studio | NVIDIA 氣象氣候推論與部署 | 應用層，建在類似模型之上 |
| [[NVIDIA-warp\|NVIDIA Warp]] | Python JIT GPU kernel＋可微分模擬原語 | 數值模擬積木，可產生訓練資料或嵌入可微分管線 |
| [[google-deepmind-mujoco\|MuJoCo]] | 剛體接觸物理引擎 | 傳統數值模擬，不是學習式代理模型 |
| DeepXDE 等 PINN 函式庫 | 物理資訊神經網路 | 偏學術 PINN；PhysicsNeMo 偏工業級多 GPU 訓練 |

在知識庫中，它與 [[world-model]] 互補：世界模型著重可控的視覺／環境模擬，PhysicsNeMo 則是工程與科學場景的高精度數值代理。

## 相關概念

← [[NVIDIA-warp]] · [[模型推論與部署]] · [[world-model]] · [[diffusion-model]] · [[AI-Skills]] · [[NVIDIA-cosmos]] · [[google-deepmind-mujoco]]

## 來源

- [GitHub](https://github.com/NVIDIA/physicsnemo)
- [官方文件](https://docs.nvidia.com/physicsnemo/latest/)
- [範例目錄](https://github.com/NVIDIA/physicsnemo/blob/main/examples/README.md)
- [v2.3.0 Release](https://github.com/NVIDIA/physicsnemo/releases/tag/v2.3.0)
- 原始快照：`raw/2026-12-19-NVIDIA-physicsnemo.md`

---

| 欄位 | 內容 |
|---|---|
| GitHub | https://github.com/NVIDIA/physicsnemo |
| Stars | 3,824（2026-12-19 快照） |
| License | Apache-2.0 |
| Language | Python |
| 最新版本 | v2.3.0（2026-11-21） |
| 收錄日期 | 2026-12-19 |
