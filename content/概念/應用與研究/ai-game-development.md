---
title: AI 遊戲開發
slug: ai-game-development
created: 2026-12-31
updated: 2026-12-31
language: zh-TW
stars: —
---

# AI 遊戲開發

> 讓 Coding Agent 從「做出能動的 demo」進步到「做出精細、一致、可上線的遊戲」：靠的是分工流程、專門的美術／VFX／3D skills、可驗證的渲染管線，以及能拿來對照的實戰說明書。

## 核心內容

用 Claude Code、Codex 這類 Agent 做遊戲，最大的問題通常不是「寫不出程式」，而是**品質失控**：角色每張圖畫風不一樣、精靈圖的視角跟場景對不上、特效像預設粒子、3D 模型拓樸亂、鏡頭會穿地、幀率一高動作就變快。這些都是 LLM 單靠一句 prompt 很難自己顧到的細節。

近年的做法是把「遊戲開發的專業知識」拆成可重複使用的 [[AI-Skills|Agent Skills]] 和參考實作：**流程層**（像工作室一樣分企劃、程式、美術、QA 角色）、**引擎／渲染層**（three.js、React Three Fiber、Unity MCP、Bevy）、**資產層**（2D 像素精靈、VFX、Blender 3D、角色建模），以及**驗收層**（渲染一格給 Agent 看、確定性後處理、品質檢查腳本）。Agent 依 skill 的規格與檢查表一步步做，而不是一次生成。

另一個趨勢是「**實戰說明書**」：開發者把自己做過的遊戲拆成效果清單，每個效果附 A/B 對照圖與可直接複製的 prompt（例如 AURETH DUSK 的 17 種 Three.js 視覺效果）、或把水面 shader 拆成 6 層逐層開關（Summer Harbor）。這類素材讓 Agent 有具體的目標畫面和技術名詞可以對齊，是提升精細度最直接的方式。

要注意的限制：生成式美術資產的授權通常**不在**程式碼授權範圍內；部分 skill 依賴付費圖像／影片模型；而效能數字（FPS、粒子數）多是作者在特定裝置上的結果，要自己實測。

## 關鍵要素

- **流程分工**：用多 Agent 角色、品質門檻與 hook 管理整個專案，避免單一 session 越改越亂
- **風格與視角鎖定**：先定稿一張角色／美術基準，再要求後續資產沿用相機角度、色盤、像素格，防止畫風漂移
- **程式化資產**：VFX、像素圖、地形、水面盡量用程式碼／shader／DSL 產生，可重跑、可微調、無授權疑慮
- **渲染→觀察→修正迴圈**：讓 Agent 渲一格或錄一段影片自己看，再依檢查表修，而不是只看程式碼
- **確定性後處理與 QA**：去背、循環、色鎖、格線對齊、固定時間步進、效能預算都寫成腳本驗證
- **參考實作與 prompt 範本**：用實戰說明書的技術名詞（PBR、Object Pooling、Camera Follow、Procedural Fracture…）精準下指令

## 各框架的做法

### 🏢 流程與工作室分工
- **Claude Code Game Studios** → 49 個 Agent、75 個工作流 skills，模擬真實遊戲工作室階層與品質門檻
  👉 詳見 [[Donchitos-Claude-Code-Game-Studios]]
- **Awesome Gamedev Agent Skills** → 82 個遊戲開發 skills 分 9 類、支援 12 個引擎，Game Loop 讓 Agent 試玩後反覆調手感
  👉 詳見 [[gamedev-skills-awesome-gamedev-agent-skills]]
- **OhMyGame Skills** → 官方 72 個做遊戲 skills 與簽章 skills marketplace，含 pixel-liquid-gif 像素液體動畫
  👉 詳見 [[WhiteTowerAI-ohmygame-skills]]

### 🧱 引擎與渲染
- **three.js** → Web 3D 的基礎函式庫，多數瀏覽器 3D 遊戲與範例的底層
  👉 詳見 [[mrdoob-three.js]]
- **React Three Fiber** → 用 React 元件寫 three.js 場景，搭配 drei／rapier 生態系
  👉 詳見 [[pmndrs-react-three-fiber]]
- **MCP for Unity** → 透過 MCP 讓 Agent 直接操作 Unity Editor
  👉 詳見 [[CoplayDev-unity-mcp]]
- **raea** → Agent 寫 React／TypeScript，用 Rust＋Bevy 在本機 GPU 渲染影片與遊戲
  👉 詳見 [[shinyobjectz-raea]]

### 🎨 2D 像素與精靈圖
- **Agent Sprite Forge** → 定稿圖→圖生影片→確定性 QA／去背／循環→Godot／Aseprite 匯出
  👉 詳見 [[0x0funky-agent-sprite-forge]]
- **SpriteCast** → 依遊戲的實際相機角度和美術風格產生道具、8 方向行走與坐姿角色
  👉 詳見 [[Sunghwan0112-spritecast]]
- **NB3 Pixel Craft** → 不會畫圖也能做真像素的角色、寵物、場景、道具與服裝
  👉 詳見 [[cayden970207-nb3-pixel-craft]]
- **tare.tools.pxl** → 「像素圖即程式碼」的確定性 DSL，附文字讀出與即時檢視器
  👉 詳見 [[augusto-scarvalho-tare.tools.pxl]]

### ✨ VFX 特效
- **VFXSmith** → 零依賴程序式像素 VFX，避免棋盤格抖色，並可綁定 3D 骨架動作
  👉 詳見 [[seraseraqqq-vfxsmith-skill]]
- **00GameDevs VFX Library** → 109 個零貼圖、零模型的 three.js 程序式 3D 特效模組
  👉 詳見 [[00vchannel-00GameDevs-VFX-Library]]

### 🗿 3D 建模與角色
- **Blender Skills** → 95 個 Blender 技術美術 skills（retopo、UV、LOD、碰撞體），經 MCP 從 blockout 做到引擎匯出
  👉 詳見 [[arjun988-blender-skills]]
- **Anime Character AI Guide** → 3D 動漫角色建模指南與 Face Lab 臉部擬合工具
  👉 詳見 [[toyxyz-Anime-Character-AI-Guide]]
- **GNM** → Google 開源 3D 參數化人體／頭部模型，可作為數位人幾何底層
  👉 詳見 [[google-GNM]]

### 🗺 場景與世界
- **HD-2D World Builder** → 從一句話到可走的 HD-2D 地圖：比較佈局、白模試走、貼圖、通行與鏡頭檢查
  👉 詳見 [[Return7-T-hd2d-world-builder]]
- **Shadeland** → 純 WebGL 2、無函式庫無素材的手繪風可雕塑島嶼
  👉 詳見 [[xikhar-shadeland]]

### 📘 實戰開發說明書
- **AURETH DUSK 3D 視覺懶人包** → 17 種 Three.js 視覺效果 A/B 對照＋可複製 prompt，附實際遊戲用到的套件清單
  👉 詳見 [[samioo-aureth-dusk-guide]]
- **Summer Harbor** → 6 層像素水面 shader 逐層拆解，含浮力與航跡互動實驗
  👉 詳見 [[dominonotesexpert-pixel-summer-harbor]]

## 提升精細度的建議組合

1. **開專案**：用 Game Studios 或 Awesome Gamedev Agent Skills 建立流程與規則，先寫 GDD 與美術基準
2. **選引擎**：Web 遊戲用 three.js／R3F；Unity 專案接 MCP for Unity
3. **鎖風格**：2D 用 Sprite Forge／SpriteCast／NB3 Pixel Craft 先定稿再量產；3D 用 Blender Skills＋角色建模指南
4. **加特效**：VFXSmith（像素）或 00GameDevs VFX Library（3D）取代預設粒子
5. **對照說明書下指令**：照 AURETH DUSK、Summer Harbor 的技術名詞與分層方式描述目標效果
6. **驗收**：要求 Agent 截圖／錄影比對、固定時間步進測試、實機量 FPS，不把「看起來能跑」當完成

## 相關概念

- [[AI-Skills]] — 這些遊戲資源大多以 Agent Skills 形式提供
- [[Coding-Agent-CLI]] — Claude Code、Codex 等是主要執行者
- [[MCP]] — Agent 操作 Unity、Blender 等編輯器的協議
- [[generative-AI]] — 美術資產生成的底層技術
- [[AI-video-generation]] — 精靈圖動作常借用圖生影片模型
- [[frontend-design]] — Web 遊戲的 UI 與視覺品味
- [[computer-vision]] — 角色擬合、人體模型等 3D 感知技術

## 來源

- raw/2026-12-31-arjun988-blender-skills.md
- raw/2026-12-31-seraseraqqq-vfxsmith-skill.md
- raw/2026-12-31-gamedev-skills-awesome-gamedev-agent-skills.md
- raw/2026-12-31-00vchannel-00GameDevs-VFX-Library.md
- raw/2026-12-31-WhiteTowerAI-ohmygame-skills.md
- raw/2026-12-31-Sunghwan0112-spritecast.md
- raw/2026-12-31-mrdoob-three.js.md
- raw/2026-12-31-pmndrs-react-three-fiber.md
- raw/2026-12-31-Return7-T-hd2d-world-builder.md
- raw/2026-12-31-cayden970207-nb3-pixel-craft.md
- raw/2026-12-31-augusto-scarvalho-tare.tools.pxl.md
- raw/2026-12-31-toyxyz-Anime-Character-AI-Guide.md
- raw/2026-12-31-samioo-aureth-dusk-guide.md
- raw/2026-12-31-dominonotesexpert-pixel-summer-harbor.md
- raw/2026-12-31-xikhar-shadeland.md
- raw/2026-05-26-Donchitos-Claude-Code-Game-Studios.md
- raw/2026-12-26-0x0funky-agent-sprite-forge.md
- raw/2026-12-20-google-GNM.md
