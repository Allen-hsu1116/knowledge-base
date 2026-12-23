---
title: 電腦視覺
slug: computer-vision
created: 2026-05-18
updated: 2026-11-06
language: zh-TW
---

# 電腦視覺

> 讓電腦理解和處理視覺資訊的 AI 領域，包括影像辨識、物體偵測、語義分割和場景理解。

## 核心內容

電腦視覺（Computer Vision，簡稱 CV）是 AI 的核心分支，目標是讓機器能從影像和影片中提取有意義的資訊。從影像分類到場景理解，CV 技術已在自動駕駛、醫療影像、工業檢測、安全監控等領域廣泛應用。

CV 的主要任務涵蓋多個層次：影像分類（識別物體類別，如 ResNet、ViT）、物體偵測（定位和辨識多個物體，如 YOLO、DETR）、語義分割（像素級場景理解，如 SAM、U-Net）、姿態估計（偵測人體關鍵點）、光學字元辨識（OCR）和 3D 視覺（深度估計和 3D 重建）。

近年 CV 的發展趨勢包括：模型無關工具箱（讓開發者自由組合不同框架的模型）、即時推理（YOLO 達到即時物體偵測速度，適合邊緣裝置）、通用分割模型（SAM 能分割任何物體）、多模態融合（Vision-Language Model 結合視覺和語言理解）和邊緣裝置部署（量化後的 CV 模型可在微控制器上即時推理）。

## 關鍵要素

- **模型無關工具箱** — 支援 Ultralytics、Transformers、MMDetection 等多種框架
- **即時推理** — YOLO 達到即時物體偵測速度，適合邊緣裝置部署
- **通用分割** — SAM 能分割任何影像中的任何物體，無需特定類別訓練
- **多模態融合** — VLM 將視覺和語言理解結合，實現視覺問答和推理
- **邊緣部署** — 量化後的 CV 模型可在 ESP32-S3 等微控制器上即時推理
- **OCR 文字辨識** — 從影像中提取文字，GPU 加速可達 270img/s

## 各框架的做法

- **Deep-Live-Cam** → 人臉偵測／對齊＋身分替換＋臉部修復，ONNX Runtime 支援 CUDA／CoreML／DirectML 即時推論。
  👉 詳見 [[hacksider-Deep-Live-Cam]]

- **GNM** → Google 開源 3D 參數化頭部模型（含眼球／牙齒／舌頭）＋GNM Prediction 單眼影像擬合 3D 網格；非 LLM
  👉 詳見 [[google-GNM\|GNM]]

- [[Likely7-Veyra-NRVideo]] — 以 GPU 對既有影片進行超解析、降噪與補幀，非文字生成影片模型。

- **Disc Image Studio（相鄰影像處理工具）** → 將影像與光碟幾何標定結合，輸出可產生可見盤面圖案的資料；不是辨識模型或 LLM。詳見 [[JiaFeiMiao-K-Cat-DiscImageStudio]]。

- **Kornia** → 以 PyTorch 張量實作可微影像處理、資料增強與幾何視覺的函式庫，非聊天 LLM。 詳見 [[kornia-kornia]]。

- **Jasna** → 結合馬賽克偵測、跨影格追蹤與 GPU 局部修復；生成細節不等於可驗證的原始內容。詳見 [[Kruk2-jasna]]。

- **LingBot-Map** → 以幾何上下文、關鍵幀 KV cache 與視窗推論重建長影像序列；屬串流三維視覺而非聊天 LLM。詳見 [[Robbyant-lingbot-map]]。

- **UniMate（圖形學相鄰研究）** → 在已知骨架拓樸與文字條件下生成關節動作，而非從影像估計骨架；輸出可經資料管線驅動網格。詳見 [[Friedrich-M-UniMate]]。

- **Lap** → 在桌面相片庫以 ONNX Runtime、CLIP 與人臉功能進行本地檢索和分群，屬電腦視覺應用而非聊天 LLM。詳見 [[julyx10-lap]]。

- **Spirula Studio** → 照片／影片經 SfM、Gaussian Splatting 訓練到網格重建；跨 GPU 廠商 Vulkan 後端，非 LLM。詳見 [[harry7557558-spirula-studio]]。

- **supervision** → 模型無關的 CV 工具箱，支援多種偵測框架和追蹤器
  👉 詳見 [[roboflow-supervision]]
- **Mano-P** → GUI-VLA 邊緣裝置 AI，在 Edge 上實現視覺理解
  👉 詳見 [[Mininglamp-AI-Mano-P]]
- **TurboOCR** → GPU 加速 OCR 伺服器，TensorRT FP16 達 270img/s
  👉 詳見 [[aiptimizer-TurboOCR]]
- **PaddleOCR** → 80k+ Stars 的 OCR 引擎，LLM-Ready 文件解析
  👉 詳見 [[PaddlePaddle-PaddleOCR]]
- **Frigate NVR** → 邊緣 AI + 電腦視覺，自架 NVR 安全監控
  👉 詳見 [[blakeblackshear-frigate]]
- **RuView** → ESP32-S3 上的輕量視覺 AI，嵌入式 CV 部署
  👉 詳見 [[ruvnet-RuView]]
- **openpilot** → 以車前鏡頭影像端到端輸出駕駛軌跡與車速的 880M 參數模型，部署於 325+ 款車
  👉 詳見 [[commaai-openpilot]]

## 相關概念

- [[AI-Agent]] — 視覺是 Agent 感知環境的重要能力
- [[embedded-AI]] — CV 模型量化後可在邊緣裝置即時推理
- [[computer-use-agent]] — Computer Use Agent 依賴 CV 理解螢幕畫面
- [[document-parsing]] — OCR 是文件解析的核心技術
- [[world-model]] — 世界模型需要 CV 理解物理世界

## 來源

- supervision、PaddleOCR、TurboOCR 等專案頁面
- CVPR、ECCV、ICCV 會議論文