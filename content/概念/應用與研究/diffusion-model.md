---
title: 擴散模型
slug: diffusion-model
created: 2025-06-07
updated: 2026-08-24
language: zh-TW
---

# 擴散模型

> 透過漸進去噪生成高品質內容的模型架構，是當前圖像和影片生成的主流技術。

## 核心內容

擴散模型（Diffusion Model）是一類生成模型，運作原理是先在前向過程中逐步對資料加入高斯雜訊，再在反向過程中學習逐步去噪，最終從純雜訊還原出高品質樣本。相較於 GAN，擴散模型訓練更穩定、生成多樣性更高，已成為影像生成的主流架構。

核心原理分為三步：前向過程（加噪）逐步向真實數據加入高斯雜訊直到變成純雜訊；反向過程（去噪）學習從雜訊逐步還原出清晰數據；取樣生成從隨機雜訊開始，經過去噪步驟生成新樣本。關鍵技術包括 Latent Diffusion（在壓縮後的潛在空間中做擴散，大幅降低計算成本）、Distillation（將多步擴散蒸餾為少步或一步生成）和 Flow Matching（用連續正規化流替代傳統擴散，訓練更穩定）。

擴散模型的應用已從圖像擴展到影片、3D、音訊等多模態場景，成為多模態生成的統一架構。推論優化空間大——蒸餾、量化、步數壓縮等技術將生成速度從秒級提升到亞秒級，使擴散模型能在邊緣裝置上運行。

## 關鍵要素

- **訓練穩定性高**：不像 GAN 有模式崩潰問題，擴散模型訓練更加穩定
- **生成多樣性好**：能生成多樣且高品質的樣本，不會陷入單一模式
- **可控制性強**：支援條件生成（文字、圖片、相機軌跡等），實現精細控制
- **Latent Diffusion**：在壓縮後的潛在空間中做擴散，大幅降低計算成本
- **推論優化多樣**：蒸餾、量化、步數壓縮等技術，從秒級到亞秒級
- **跨模態擴展**：從圖像到影片、3D、音訊，成為多模態生成的統一架構

## 各框架的做法


- **PhysicsNeMo** → 擴散 U-Net／DiT 用於區域氣象預報、降尺度與全波形反演
  👉 詳見 [[NVIDIA-physicsnemo]]
- **stable-diffusion.cpp** → 將 SD、Flux、Qwen Image、Wan 等模型的推論放進 C/C++ 引擎，搭配 LoRA、採樣器及記憶體調整；支援程度依模型與後端而異。詳見 [[leejet-stable-diffusion.cpp]]。

- **Sana** → NVIDIA 高效擴散模型家族，線性注意力 + DC-AE，涵蓋圖片/影片/世界模型
  👉 詳見 [[NVlabs-Sana|Sana]]
- **LTX-2** → DiT 音影片生成模型，22B 參數，支援 LoRA 訓練和 ComfyUI
  👉 詳見 [[Lightricks-LTX-2|LTX-2]]
- **VoxCPM** → Diffusion AR 語音合成，Tokenizer-Free 設計
  👉 詳見 [[OpenBMB-VoxCPM|VoxCPM]]
- **ComfyUI** → 以節點圖操作 Stable Diffusion、FLUX、Wan、LTX 等模型，並用局部重算提升反覆調參效率
  👉 詳見 [[Comfy-Org-ComfyUI|ComfyUI]]

## 相關概念

- [[generative-AI|生成式 AI]] — 擴散模型是生成式 AI 的核心架構之一
- [[AI-video-generation|AI 影片生成]] — 影片生成是擴散模型的重要應用方向
- [[world-model|世界模型]] — 世界模型用擴散模型生成可控環境影片
- [[模型推論與部署]] — 擴散模型需要大量推論優化才能實用
- [[embedded-AI|邊緣裝置 AI]] — 擴散模型量化後可在邊緣裝置運行

## 來源

- NVIDIA Sana、LTX-2 等擴散模型專案文件
- Stable Diffusion、FLUX 等開源模型文件