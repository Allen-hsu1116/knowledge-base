---
title: GNM（Generative aNthropometric Model）
slug: google-GNM
created: '2026-12-20'
updated: '2026-12-31'
stars: 11742
language: zh-TW
topics:
- computer-vision
- generative-AI
- world-model
---

# GNM（Generative aNthropometric Model）

> ⭐3.0k · Google 開源的 3D 參數化人體模型生態系：首發 GNM Head（含眼球、牙齒、舌頭的高精度頭部 3DMM），12 月新增 GNM Prediction，可從單張 RGB 或單眼影片擬合出可驅動的 3D 頭部網格；Apache-2.0、非 LLM。

## 快速導航

- 👁 [[computer-vision]] — 單眼影像／影片的 3D 人臉重建與 landmark 擬合
- 🎨 [[generative-AI]] — 3DMM 是數位人、頭像生成與動畫的幾何底層
- 🌍 [[world-model]] — 以參數化模型表示人體幾何，是感知與模擬的人體先驗

## 是什麼

GNM（發音同 genome，致敬人類基因組）是 Google 釋出的開源 3D 參數化統計人體模型家族，目標是做出「最精確、最完整」的 3D 參數化人體模型。3D Morphable Model（3DMM）在電腦視覺、圖學與生成式 AI 中被廣泛用來表示人的幾何與外觀：用一組低維參數（身分、表情、姿態）控制一個標準拓樸的網格，讓重建、動畫與生成可以在同一個可控空間中進行。

目前開源的有兩個套件。**GNM Head** 是高擬真的頭部與臉部幾何模型，提供身分、表情與頭部姿態的細粒度、解耦控制，並包含可控的內部構造（眼球、牙齒、舌頭）；同一模型支援 NumPy、JAX、PyTorch、TensorFlow 四種後端，以及語意化的參數取樣。技術報告為 arXiv 2607.23687（2026-07）。

**GNM Prediction**（2026-12-17 釋出）是生態系第一個感知堆疊：從非受控的 RGB 照片與單眼影片推論 2D landmarks，再最佳化擬合出有表情的 3D GNM Head 網格，並可轉成 OpenXR 角色驅動。渲染使用 Mitsuba／Dr.Jit。Roadmap 會陸續釋出更多統計模型（推測為身體、手部等）與分析技術。整個生態系採 Apache-2.0，商用與非商用皆可。

## 核心特色

- **高擬真頭部 3DMM**：身分、表情、頭部姿態解耦，可細粒度控制。
- **內部解剖構造**：眼球、牙齒、舌頭都是可控部件，對說話動畫與 AR 特寫很重要。
- **四框架後端**：NumPy、JAX、PyTorch、TensorFlow 同一套 API，方便接進可微分訓練流程。
- **語意化取樣**：可依語意屬性取樣參數，產生多樣但合理的頭部形狀，用於合成資料。
- **GNM Prediction**：單張影像／單眼影片 → 2D landmarks → 擬合 3D 網格（Fitter），並有 GMR 範例與 OpenXR Avatar 視覺化。
- **跨平台 CI**：Linux／macOS／Windows 皆有 CI；渲染預設 CPU（LLVM），可切 NVIDIA GPU。
- **寬鬆授權**：Apache-2.0，相較許多學術 3DMM（如部分 FLAME／SMPL 授權限制）更容易商用。

## 怎麼用

### 安裝

```bash
# 需 Python 3.12+
mamba create -n gnm python=3.12
mamba activate gnm

# macOS 渲染需要 LLVM；影片範例需要 ffmpeg
brew install llvm ffmpeg
export DRJIT_LIBLLVM_PATH="$(brew --prefix llvm)/lib/libLLVM.dylib"

git clone https://github.com/google/gnm.git
cd gnm
pip install -e ".[all]"

# 若要從 Kaggle 下載 checkpoint
pip install kagglehub
```

### 常見用途

- **數位人／頭像**：以 GNM Head 作為幾何骨架，從使用者照片擬合後驅動表情。
- **合成訓練資料**：語意取樣大量頭型與表情，渲染成臉部偵測／landmark 模型的訓練集。
- **AR／VR**：GNM Prediction 把單眼影片轉成 3D 頭部，再輸出 OpenXR 角色。
- **研究**：在 JAX／PyTorch 中把 3DMM 當可微分層，做自監督重建或生成式模型的幾何先驗。

### 使用界線

- 人臉 3D 重建屬生物特徵處理，應用於他人影像需留意當地個資法規與同意。
- 各子套件（`gnm/shape`、`gnm/prediction`）有獨立 README 與安裝選項，可只裝需要的部分。

## 跟其他方案的關係

| 方案 | Stars | 類型 | 範圍 | 授權 |
|------|-------|------|------|------|
| **GNM** | ⭐11.7k | 參數化人體模型＋感知堆疊 | 頭部（含眼／牙／舌），roadmap 擴充 | Apache-2.0 |
| FLAME | — | 學術頭部 3DMM | 頭部與表情 | 研究授權為主 |
| SMPL／SMPL-X | — | 學術全身參數模型 | 身體、手、臉 | 研究授權，商用需另談 |
| [[toyxyz-Anime-Character-AI-Guide\|Anime Character AI Guide]] | — | Agent 角色建模指南＋Face Lab | 動漫風 3D 角色臉部／身體擬合 | MIT／CC BY 4.0 |
| [[roboflow-supervision\|supervision]] | ⭐38.9k | CV 工具箱 | 偵測／追蹤後處理 | MIT |
| [[NVIDIA-cosmos\|NVIDIA Cosmos]] | ⭐9.4k | 世界模型平台 | 影片式物理世界模擬 | NVIDIA Open Model |

GNM 和 LLM 沒有直接關係，但它是生成式 AI 中「可控數位人」的幾何底層：LLM／TTS 負責說什麼、怎麼說，3DMM 負責臉怎麼動。

## 相關概念

← [[ai-game-development|AI 遊戲開發]] · [[computer-vision]] · [[generative-AI]] · [[world-model]] · [[roboflow-supervision]] · [[NVIDIA-cosmos]]

## 來源

- GitHub: <https://github.com/google/GNM>
- 專案網站：<https://google.github.io/GNM/>
- 技術報告：<https://arxiv.org/abs/2607.23687>
- 原始 README: `raw/2026-12-20-google-GNM.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | [google/GNM](https://github.com/google/GNM) |
| Stars | ⭐11,742（2026-12-31 快照） |
| License | Apache-2.0 |
| Language | Python |
| 最新動態 | GNM Prediction 釋出（2026-12-17） |
| 收錄日期 | 2026-12-20 |
