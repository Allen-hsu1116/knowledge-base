---
title: Deep-Live-Cam
slug: hacksider-Deep-Live-Cam
created: '2026-12-23'
updated: '2026-12-23'
stars: 100663
language: Python
topics:
- generative-AI
- computer-vision
- AI-video-generation
- privacy
- deepfake
---

# Deep-Live-Cam

> ⭐100.7k · 只要一張臉部照片就能即時換臉的開源工具：選臉、選攝影機、按 Live 三步驟，就能把網路攝影機畫面或整部影片換成另一張臉，支援 NVIDIA／AMD／Apple Silicon／CPU；同時也是 deepfake 詐騙與 eKYC 攻防最常被引用的案例。

## 快速導航

- 🎨 [[generative-AI]] — 以生成式模型即時合成人臉，屬生成式 AI 的影像應用
- 👁 [[computer-vision]] — 依賴 insightface 人臉偵測／對齊＋inswapper 換臉＋GFPGAN 修復
- 🎬 [[AI-video-generation]] — 「一鍵影片 deepfake」與即時直播換臉
- 🔒 [[privacy]] — 肖像權、同意與身分驗證（eKYC）被繞過的風險

## 是什麼

Deep-Live-Cam 由 hacksider 於 2023 年 9 月建立，程式基底來自 s0md3v 的 roop，AGPL-3.0 授權，目前版本 2.9（README 標題為 2.2 系列，官方另有付費預編譯的 Ultimate 版）。它把「換臉」從需要訓練的離線流程，變成**只要一張來源照片、即時套用到攝影機畫面或影片**的桌面 GUI 工具，2024 年 8 月爆紅，被 Ars Technica、PetaPixel、Trend Micro 等媒體報導，也被 IShowSpeed 等實況主在直播中使用。

技術上它不是 LLM 專案，而是電腦視覺管線：用 insightface 偵測與對齊人臉，`inswapper_128_fp16.onnx` 做身分替換，再用 `gfpgan-1024.onnx` 修復細節，透過 ONNX Runtime 在 CUDA、CoreML、DirectML、OpenVINO 或 CPU 上執行。輸出可以直接當虛擬攝影機，接進視訊會議或直播軟體。

收錄它的價值主要在**安全與倫理面**：它讓「即時視訊 deepfake」的門檻降到任何人都能用，直接衝擊視訊身分驗證、遠端面試、親友詐騙等情境。官方內建裸露／暴力等不當內容檢查，要求使用真人臉需取得同意並標示為 deepfake，但這些約束只在軟體端，無法阻止濫用。注意 insightface 模型本身僅限非商業研究用途。

## 核心特色

- **單張照片即時換臉**：不需訓練或蒐集大量素材，選一張臉就能套用到攝影機或影片。
- **Mouth Mask**：保留原始嘴部，讓說話時唇形動作更自然。
- **Face Mapping／Many Faces**：同一畫面多個人可各自換成不同的臉。
- **Forehead 調整**：控制保留多少目標的髮際線與額頭，設定同時套用到圖片與影片輸出。
- **多硬體加速**：CUDA（RTX 30／40／50 用 CUDA 13.2，Turing 用 12.8）、Apple Silicon CoreML、Windows DirectML、Intel OpenVINO、純 CPU。
- **GUI＋CLI 兩種模式**：預設 Tkinter 介面；加 `-s/--source` 參數進入 CLI 模式，可批次處理。
- **內建內容過濾**：阻擋裸露、血腥、戰爭影像等敏感素材（僅軟體端約束）。

## 怎麼用

```bash
# 需求：Python 3.11–3.14（建議 3.14）、git、ffmpeg
git clone --depth 1 https://github.com/hacksider/Deep-Live-Cam.git
cd Deep-Live-Cam

# 下載模型放到 models/：
#   gfpgan-1024.onnx、inswapper_128_fp16.onnx（Hugging Face hacksider/deep-live-cam）

# macOS（Apple Silicon）
brew install python@3.14 python-tk@3.14
python3.14 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python3.14 run.py --execution-provider coreml

# NVIDIA GPU（Ampere 以上）
python -m pip install -r requirements-cuda.txt
python run.py --execution-provider cuda

# 沒有 GPU 時直接用 CPU（首次執行會下載約 300MB 模型）
python run.py
```

使用流程：選擇來源臉 → 選擇攝影機 → 按 Live；或選目標影片後匯出。不想手動裝環境可用官網（唯一官方站 deeplivecam.net）的預編譯版，其他來源的安裝包要特別小心。

## 跟其他方案的關係

| 方案 | Stars | 類型 | 即時性 | 輸入需求 | 特點 |
|------|-------|------|--------|----------|------|
| **Deep-Live-Cam** | ⭐100.7k | 即時換臉桌面工具 | ✅ 攝影機即時 | 單張照片 | 一鍵直播換臉、多硬體加速 |
| roop（s0md3v） | — | 單圖換臉（前身） | ❌ 離線 | 單張照片 | Deep-Live-Cam 的程式基底，已停止維護 |
| FaceFusion | — | 換臉／臉部增強平台 | 部分 | 單張照片 | 處理器模組更多、偏後製 |
| [[Lightricks-LTX-2\|LTX-2]] | — | 影音生成模型 | ❌ | 文字／圖片 | 生成全新影片而非替換臉 |
| [[google-GNM\|GNM]] | ⭐3.0k | 3D 參數化人體模型 | — | 單眼影像 | 擬合 3D 頭部網格，屬研究工具 |

一句話定位：LTX-2 這類是「從零生成影片」，Deep-Live-Cam 是「把真實影像中的臉即時替換」——後者對身分詐騙的威脅更直接。若在做 AI 安全或 KYC 相關研究，可搭配 [[NVIDIA-garak\|garak]] 等 LLM 紅隊工具一起看「生成式 AI 濫用」的全貌。

## 相關概念

← [[generative-AI]] · [[computer-vision]] · [[AI-video-generation]] · [[privacy]]

## 來源

- GitHub: <https://github.com/hacksider/Deep-Live-Cam>
- 官方網站：<https://deeplivecam.net/>
- Trend Micro〈AI vs AI: DeepFakes and eKYC〉：<https://www.trendmicro.com/vinfo/gb/security/news/cyber-attacks/ai-vs-ai-deepfakes-and-ekyc>
- 原始 README: `raw/2026-12-23-hacksider-Deep-Live-Cam.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | [hacksider/Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) |
| Stars | ⭐100,663（2026-12-23 快照） |
| License | AGPL-3.0（insightface 模型限非商業研究） |
| Language | Python |
| 版本 | 2.9（2026-12-14 release） |
| 收錄日期 | 2026-12-23 |
