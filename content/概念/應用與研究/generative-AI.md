---
title: 生成式 AI
slug: generative-AI
created: 2026-06-20
updated: 2026-11-17
language: zh-TW
---

# 生成式 AI

> 能夠生成新內容（圖片、影片、音訊、文字等）的人工智慧技術，從訓練資料中學習分佈，創造前所未見的輸出。

## 核心內容

生成式 AI（Generative AI）是指能夠生成新內容的人工智慧技術。相較於判別式 AI 只做分類或預測（回答「這是什麼？」），生成式 AI 能從訓練資料中學習資料分佈，創造出前所未見的輸出（回答「創造新的什麼」）。

生成式 AI 的底層技術不斷演進：GAN（生成對抗網路）是早期的圖片生成主流，擴散模型（Diffusion Model）成為當前影像和影片生成的核心架構，自回歸模型（如 GPT 系列）則主導文字生成。2022-2026 年是生成式 AI 的爆發期——Stable Diffusion 開源圖片生成、ChatGPT 引爆文字生成、Sora 證明長影片生成可行。

生成式 AI 正在從「工具」進化成「AI Agent 的核心能力」。Agent 可以驅動多個生成式模型進行自動化媒體生成，從文字到圖片到影片，自動完成全流程。跨模態生成讓一個模型可以處理多種媒體類型，應用場景從文字擴展到跨模態的統一生成。

## 關鍵要素

- **跨模態生成**：從文字到圖片、影片、音訊、程式碼，一個模型可以跨多種媒體
- **從訓練資料學習分佈**：不是複製貼上，而是理解資料分佈後創造新內容
- **多種底層架構**：Transformer（文字）、擴散模型（圖片/影片）、GAN、VAE、自回歸模型
- **Agent 整合趨勢**：生成式 AI 成為 AI Agent 的核心能力，驅動自動化媒體生成
- **條件生成控制**：透過文字、圖片、相機軌跡等條件實現精細控制

## 各框架的做法

- **Deep-Live-Cam** → insightface＋inswapper＋GFPGAN 的即時換臉管線，展示生成式影像技術的普及與濫用風險（身分詐騙、eKYC 繞過）。
  👉 詳見 [[hacksider-Deep-Live-Cam]]

- **OpenUI** → 讓模型輸出結構化、可互動 UI 而非純文字的 Generative UI 標準。
  👉 詳見 [[thesysdev-openui\|OpenUI]]

- [[google-research-paper-orchestra]] — 將研究想法與實驗紀錄轉成 LaTeX 論文稿的多 Agent 寫作流程。

- **Postiz** → 將 AI 文案與媒體能力接到社群排程工作流，自架需自備模型金鑰。詳見 [[gitroomhq-postiz-app]]。
- **Huashu Design** → 由 Agent 產生 HTML 設計、可編輯簡報與動畫；風格探索與產物驗證不等於訓練新模型。詳見 [[alchaincyf-huashu-design]]。

- **Jasna** → 在局部影片修復中提供 LTX 擴散模型路徑；支持者模型需另行授權，不能把生成細節當成原始證據。詳見 [[Kruk2-jasna]]。

- **Awesome GPT Image 2 Prompts** → 提供電商、廣告、人像、海報等提示詞案例；服務費與第三方素材權利需另行確認。詳見 [[evolinkai-awesome-gpt-image-2-api-and-prompts]]。

- ArtCraft → 以 2D／3D 場景與畫布控制生成圖片及影片，整合多供應商；採自訂 fair-source 授權。 詳見 [[storytold-artcraft]]。

- **LongCat-Video** → 以 13.6B 基礎影片模型處理文字／圖片／延續條件，並提供獨立的音訊驅動 Avatar 模型；不是聊天 LLM 或單純權重清單。詳見 [[meituan-longcat-LongCat-Video]]。

- **UniMate** → 以文字與骨架條件的 flow matching 生成 3D 動作，提供補間、編輯與片段擴展；資料授權與任意 rig 支援仍須分別確認。詳見 [[Friedrich-M-UniMate]]。

- **Firebase Apple SDK** → 包含 Firebase AI Logic，作為 Apple App 整合生成式 AI 的服務 SDK；非模型訓練或自架推論框架。見 [[firebase-firebase-ios-sdk]]。

- **json-render**：以元件目錄和 JSON 規格約束模型，串流生成可渲染的使用者介面。 → [[vercel-labs-json-render]]

- **YuE2** → 先生成可編輯的 ABC 旋律與和弦計畫，再生成完整歌曲；編輯會重建錄音，不保證局部以外波形不變。
  👉 詳見 [[multimodal-art-projection-YuE]]

- **Garden Skills** → gpt-image-2 以三種執行模式、18 類視覺方向和 79 個模板封裝圖片生成與編輯
  👉 詳見 [[ConardLi-garden-skills\|Garden Skills]]
- **Open Generative AI** → 開源 AI 工作室，整合 200+ 生成式模型
  👉 詳見 [[Anil-matcha-Open-Generative-AI|Open Generative AI]]
- **ViMax** → AI 影片生成 Agent，整合生成式模型進行自動化媒體生成
  👉 詳見 [[HKUDS-ViMax|ViMax]]
- **OpenToonz** → 開源 2D 動畫工具，結合生成式 AI 輔助動畫製作
  👉 詳見 [[opentoonz-opentoonz|OpenToonz]]
- **Sana** → NVIDIA 高效擴散模型家族，涵蓋圖片、影片和世界模型生成
  👉 詳見 [[NVlabs-Sana|Sana]]
- **Generative AI for Beginners** → 微軟 21 課生成式 AI 入門課程，涵蓋 LLM、Prompt Engineering、RAG、Function Calling、AI Agent
  👉 詳見 [[microsoft-generative-ai-for-beginners|Generative AI for Beginners]]
- **ComfyUI** → 用節點圖把圖片、影片、音訊、3D 與文字模型組成可重用生成工作流
  👉 詳見 [[Comfy-Org-ComfyUI|ComfyUI]]
- **Awesome GPT-Image-2** → 把 GPT-Image-2 案例與模板整理成 Prompt as Code 和 Agent Skill
  👉 詳見 [[freestylefly-awesome-gpt-image-2|Awesome GPT-Image-2]]

## 相關概念

- [[AI-video-generation|AI 影片生成]] — 生成式 AI 的影片子領域
- [[diffusion-model|擴散模型]] — 生成式 AI 的核心架構之一
- [[LLM|大語言模型]] — 文字生成的核心技術
- [[語音辨識]] — 語音合成是音訊生成的基礎
- [[AI-Agent|AI Agent]] — Agent 驅動生成式模型進行自動化
- [[ConardLi-garden-skills]] — 將圖片生成與內容出版流程封裝為跨 Agent Skills
- [[PurpleDoubleD-locally-uncensored]] — 內建 ComfyUI 管理的本地生圖／生影片／角色 LoRA 訓練。
- [[XiaomingX-ai-money-maker-handbook]] — AI 副業點子合集：AI 圖文、影片、音訊自媒體變現思路。

## 來源

- raw/2026-10-12-evolinkai-awesome-gpt-image-2-api-and-prompts.md

- [[marceloprates-prettymaps|prettymaps]] — 以公開地理資料、圖層規則與程式化樣式產生風格化地圖

- 知識庫內生成式 AI 相關專案頁面
- Sana、Open Generative AI、ViMax 等專案文件