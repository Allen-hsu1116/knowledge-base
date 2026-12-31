---
title: "Anime Character AI Guide（動漫角色 3D 建模 Agent 指南）"
slug: toyxyz-Anime-Character-AI-Guide
created: 2026-12-31
updated: 2026-12-31
stars: 476
language: HTML
topics:
  - ai-game-development
  - 3d-modeling
  - anime-character
  - face-fitting
  - agent-guide
  - topology
---

# Anime Character AI Guide（動漫角色 3D 建模 Agent 指南）

> ⭐0.5k · toyxyz 寫給 AI Agent 的動漫角色 3D 建模說明書＋Face Lab 擬合工具：附上正／側／背參考圖，Agent 依 `AGENTS.md` → `Guide.md` 依序擬合臉與身體、修拓撲輪廓，再加衣服、頭髮、配件並多角度驗收；Face Lab 是單檔離線 HTML 檢視器。

## 快速導航

- 🎮 [[ai-game-development|AI 遊戲開發]] — 屬於「角色 3D 建模」環節的實戰說明書
- 🧍 [[google-GNM|GNM]] — 另一條路線：參數化 3D 人體模型
- 🧱 [[arjun988-blender-skills|Blender Skills]] — 讓 Agent 操作 Blender，可與本指南互補
- 💻 [[Coding-Agent-CLI]] — 需要能讀檔、跑 Node.js 20+ 的 Agent
- 🛠 [[AI-Skills]] — 以 AGENTS.md＋章節化 Guide 的形式「教」Agent 工作流程

## 是什麼

Anime Character AI Guide 不是模型，也不是一鍵生成器，而是一份**寫給 Agent 讀的動漫角色建模作業規範**，加上一套叫 **Face Lab** 的臉部／身體擬合工具（Node.js 引擎＋離線 HTML 檢視器）。使用方式是把 repo clone 下來交給 Agent，附上角色正面圖（最好加側面、背面），叫它「讀 AGENTS.md 跟著完整角色流程走」。`AGENTS.md` 會導向 `Guide.md`（約 128KB 的章節化手冊）與 `Face_Lab/Engine/AGENTS.md`，並用 `Sections.json` 決定這次要讀哪些共用章節、主題章節與最終檢查（完整角色選 `full_character`）。

手冊以可搜尋的章節 ID 組織：REF-1～4（建立工作、對齊視圖、分階段與定位第一個失敗階段）、MESH-1～2（面數預算、邊流、關節與衣物曲面、胸廓與胸部分開擬合）、HEAD-0～2（個別臉型、風格化側臉、讓額頭臉頰在階梯光下平順）、EYE-0、KEY-0～1（連動圖層）、HAIR-0～4（髮型規劃、髮片 vs 實體網格、遮擋與眉眼透出）、OUT-0～2（服裝、遮住皮膚前先問使用者）、SHD-0（動漫臉方向性陰影／SDF、各材質分開調）、QA-6（交付前檢查）。它把「人類建模師的判斷」寫成 Agent 能遵守的規則：建模前**一定先問面數預算**、建頭髮前先確認方法、隱藏被衣服蓋住的皮膚前先問。

收錄原因：它讓 Agent 做遊戲角色時在 **3D 角色拓撲、臉部比例、眼睛／唇形、頭髮覆蓋與多角度一致性** 變精細，是少見把「怎麼檢查、怎麼找第一個出錯階段」寫成流程的資源，很適合直接當 Agent 的參考實作與 prompt 範本。注意：程式碼 MIT、指南／預設／網格等素材 **CC BY 4.0（需標註 toyxyz）**；若分享或販售含本專案 base mesh 的擬合模型要標註；第三方參考圖與角色設計的權利需另外確認。

## 核心特色

- **給 Agent 的作業守則**：`AGENTS.md` 規定先讀 Guide 與 Face Lab 指示、建模前確認面數預算與頭髮方法、私人參考圖與產出放在被 ignore 的 `work/`、專案檔用英文但用使用者語言回覆。
- **完整角色流程**：參考圖設定 → 擬合臉 → 擬合身體 → Agent 自己修線 → 衣服、頭髮、配件；局部修改只重做受影響階段，保留已接受的成果。
- **面數預算規則化**：區分硬上限與目標值、單位（面或三角形）與階段（base／細分後／匯出），全四邊形三角化後三角形數加倍，並在建構中與交付時用 QA-6 核對。
- **Face Lab 擬合工具**：單檔離線 HTML（`Face_Lab/Face_Lab.html`），含身體量測滑桿、12 種臉型／眼型預設比較、眼型混合、上下眼瞼三段曲線、3D 睫毛、唇線六段、張口／口腔、耳朵附著、剖面與表面檢查；設定匯出成 JSON（`Fit.json`／`Edit.json`），圖片不離開瀏覽器。
- **可驗證的擬合引擎**：`Face_Lab/Engine/*.js|cjs`（fit、depth、side、trace、export…）與 `Wrap/fit.cjs`、`check.cjs`、`checkBody.cjs`；文件記錄驗證數據（例如 21 種表情 × 9 段左右轉 × 5 段上下仰共 945 次檢查）。
- **保護來源資訊**：可重用指南只寫通用作法，禁止寫入來源名稱、路徑、量測、截圖、網格等可識別細節，適合團隊沉澱自己的建模知識。

## 怎麼用

依官方 README 與 AGENTS.md 整理，收錄時未在本機實際執行。

```sh
git clone https://github.com/toyxyz/Anime-Character-AI-Guide.git
cd Anime-Character-AI-Guide
# 需要能讀檔並執行 Node.js 20+ 的 Agent
cd Face_Lab && node Wrap/fit.cjs --body-ranges   # 查看身體參數範圍；全身擬合範例見 Face_Lab/Wrap/README.md#agent-task
```

附上角色正面（可加側面、背面）參考圖，對 Agent 說：

```text
Read AGENTS.md and follow the full character workflow using my references.
Fit the face and body, refine the contours, then add clothing, hair and accessories.
Check the result from multiple angles.
```

想先看工具：用桌面瀏覽器開 `Face_Lab/Face_Lab.html`（離線單檔）。Agent 會先問你面數預算（例如「整體上限 100,000 面」或交給它決定），再問頭髮要實體網格還是髮片。

## 跟其他方案的關係

| 方案 | 定位 | 與本指南的差異 |
|---|---|---|
| Anime Character AI Guide | 動漫角色建模流程規範＋Face Lab | 教 Agent 怎麼建模、怎麼驗收；Node.js 擬合工具 |
| [[google-GNM\|GNM]] | 參數化 3D 人體模型 | 偏寫實人體參數；本指南偏動漫風格與手工拓撲 |
| [[arjun988-blender-skills\|Blender Skills]] | Agent 操作 Blender | 提供操作能力；本指南提供「做到什麼程度才算好」的標準 |
| [[0x0funky-agent-sprite-forge\|Agent Sprite Forge]] | 2D 角色精靈圖管線 | 2D 動畫資產；本指南是 3D 角色網格 |
| [[generative-AI]] 圖轉 3D 模型 | 直接生成網格 | 生成快但拓撲難控；本指南重視可動畫的邊流與檢查 |

此比較為依各專案公開說明整理的編輯分析，非實測。若遊戲需要可綁骨、可換裝的動漫 3D 角色，可以讓 Agent 先照本指南擬合 base mesh，再用 Blender 類 skill 處理綁定與匯出。

## 相關概念

← [[ai-game-development|AI 遊戲開發]] · [[AI-Skills]] · [[Coding-Agent-CLI]] · [[generative-AI]] · [[google-GNM]] · [[arjun988-blender-skills]] · [[0x0funky-agent-sprite-forge]]

## 來源

- GitHub：https://github.com/toyxyz/Anime-Character-AI-Guide
- 建模手冊：https://github.com/toyxyz/Anime-Character-AI-Guide/blob/main/Guide.md
- Face Lab 說明：https://github.com/toyxyz/Anime-Character-AI-Guide/blob/main/Face_Lab/README.md
- 授權說明：https://github.com/toyxyz/Anime-Character-AI-Guide/blob/main/LICENSING.md
- Raw 檔案：`raw/2026-12-31-toyxyz-Anime-Character-AI-Guide.md`
- API metadata：`raw/2026-12-31-toyxyz-Anime-Character-AI-Guide.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/toyxyz/Anime-Character-AI-Guide |
| **Stars** | ⭐476（2026-12-31 快照） |
| **License** | MIT（程式碼）＋ CC BY 4.0（指南、預設、網格、貼圖等素材，需標註 toyxyz） |
| **Language** | HTML |
| **最新版本** | v1.0.0（2026-12-30） |
| **收錄日期** | 2026-12-31 |
