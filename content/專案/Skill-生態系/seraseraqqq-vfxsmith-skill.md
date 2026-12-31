---
title: "VfxSmith Skill"
slug: seraseraqqq-vfxsmith-skill
created: 2026-12-31
updated: 2026-12-31
stars: 39
language: Python
topics: ["claude-code", "codex", "gamedev", "inverse-kinematics", "pixel-art", "skeletal-animation", "sprite-sheet", "vfx", "claude-skills", "vfxsmith", "cursor-plugin", "gemini-cli-extension", "mcp-server"]
---

# VfxSmith Skill

> ⭐39 · 給 Claude Code／Codex／Antigravity／Cursor 的像素遊戲美術 skills：零 dither 的程序化像素 VFX、把角色骨架綁到招式軌跡的 3D→像素 IK，以及動靜分離的 2.5D／橫向捲軸可玩場景。

## 快速導航

- 🎮 [[ai-game-development|AI 遊戲開發]] — 讓 Agent 做 2D 戰鬥特效與場景時更精細的一塊拼圖
- 🛠 [[AI-Skills]] — 三個可直接複製進 `.claude/skills/`、`.agents/skills/` 的 skill 資料夾
- 🔌 [[MCP]] — 選配的遠端 MCP（`https://vfxsmith.com/mcp`）可搜尋 863+ 像素 VFX 並匯出 Godot／Unity 套件
- 💻 [[Coding-Agent-CLI]] — 全部以 Node／Python CLI 讓 Agent 自己跑、自己驗
- 🎨 [[0x0funky-agent-sprite-forge|Agent Sprite Forge]] — 同類的 2D 遊戲美術 skills，偏角色與地圖

## 是什麼

VfxSmith Skill 處理的是「Agent 寫出來的像素特效看起來很假」這個問題。README 點出三個常見毛病：用降低透明度做淡出，結果留下難看的 4×4 Bayer 棋盤格洞；特效是一整包一次性檔案，無法分層開關或拆成角色整套招式可重用的零件；特效跟角色動作沒有同步（預備動作、武器角度、空中轉身、hit-stop、掛點座標），像一張貼紙浮在角色上。

它的做法是一套 `defineParts` 撰寫合約：每個特效拆成可獨立開關的 Parts、用頂層 `export function` 匯出純繪圖元件、扁平 hex 色盤，並用 `tools/check.mjs` 自動驗證「零 Bayer dither、4 色短色盤安全、全關時 0 像素、IK 搆不到距離 ≤ 2px」。旗艦範例 `Dragon Dash Triple Cut` 是三段衝刺斬，另一招 `Dragon Counter Plunge` 直接 import 前一招的元件，約 100 行就做出共用同一套像素語法的連段。這些內容是從 vfxsmith.com 的商業產線抽出來以 MIT 釋出的。

收錄原因：在 [[ai-game-development|AI 遊戲開發]] 裡，它讓 Agent 在 **VFX 精細度**與**特效／角色動作同步**這兩個環節變得可量測——「沒有棋盤格」「IK 誤差 ≤ 2px」「動態元素與靜態底圖 0 破洞」都有腳本把關，而不是靠肉眼。限制是：場景 skill 需要你先準備好多層像素原圖（V7 規格 1344×756），它負責拆層、動畫化與驗證，不負責從零畫；README 前段大量導向付費的 Vault 素材與遠端 MCP 點數制服務，免費 MIT 部分是 repo 內的 runtime、工具與 245 個 MIT 預設（遠端）。

## 核心特色

- **三個 skill**：`pixel-vfx-author`（程序化 VFX＋連段＋骨架綁定，零依賴 Node 18+）、`pixel-scene-craft`（2:1 等角與 3/4 俯視多樓層可玩場景，BFS 尋路、X 光遮擋、可拖曳道具）、`pixel-sidescroller-craft`（6 層視差、2304×756 3:1 無縫全景、保證可達的平台）。
- **零 dither 消散**：用物理式消散（火花剝落、刀光尾追頭、裂縫冷卻收縮）取代透明度淡出，`npm run check` 自動擋下棋盤格與超色。
- **3D→像素 IK 骨架綁定**：`bindTrajectoryToRig()` 從招式路徑點推出角色位移、空中反向轉身（`face: -1`）、沿切線的劍角、殘影、hit-stop 凍結幀，並做解剖學 IK 限制；輸出 `rig-binding.json`（每幀 feet／chest／head／hand／weaponTip 座標＋震屏時機），可給 Godot 4、Unity 2D、Spine 用。
- **連段技能衍生**：每招匯出純繪圖函式，後續招式直接 import 共用刀光與煙霧原語，整套角色招式的視覺語言一致。
- **嚴格動靜分離（V7.3／V2.1）**：會動的元素（水、樹、風車、燈火、天氣粒子）各自輸出 24 幀透明循環 GIF＋精靈條；靜態底圖把動態像素挖空並驗證合成後 `hole_ratio == 0`。
- **匯出**：透明 PNG 精靈表＋Aseprite JSON＋contact sheet＋rig-binding.json；遠端 MCP 另可匯出 Godot 4（`.tscn`／`.tres`／`.gd`）與 Unity 2D 套件。

## 怎麼用

依官方 README 整理，收錄時未在本機實際執行。

```bash
git clone https://github.com/seraseraqqq/vfxsmith-skill.git
cd vfxsmith-skill
npm run preview   # 瀏覽器預覽：4 色盤、Parts 開關、骨架與掛點疊圖
npm run check     # 品質關卡：零 dither、4 色安全、IK reach <= 2px
npm run render    # 匯出透明 PNG 精靈表 + Aseprite JSON + rig-binding.json
```

自己寫一個特效（把 `skills/pixel-vfx-author/` 複製到專案的 `.claude/skills/` 或 `.agents/skills/` 後讓 Agent 照做）：

```bash
node tools/new.mjs my-effects/frost-nova
node tools/check.mjs my-effects/frost-nova.js
node tools/render.mjs my-effects/frost-nova.js --act --sheet --separate --contact --rig-json
```

可玩 2.5D 場景（需 Python 3.10+、pillow、numpy）：

```bash
pip install -r skills/pixel-scene-craft/requirements.txt
python3 skills/pixel-scene-craft/tools/extract_v7_art_scene.py pixel-scenes/my_scene
python3 skills/pixel-scene-craft/tools/animate_v7_outdoor.py pixel-scenes/my_scene
python3 skills/pixel-scene-craft/tools/upgrade_scene_static_vs_gif.py --scene pixel-scenes/my_scene
python3 skills/pixel-scene-craft/tools/verify_scene_gifs.py --scene pixel-scenes/my_scene
```

⚠️ 遠端 MCP（OAuth 2.1＋PKCE）的生成每次 5–16 點數，Vault 素材需購買；repo 本身 MIT，並註明建立在 pixelfx、Sprite Fusion Pixel Art VFX、Hollow Crown 等 MIT 專案之上（見 NOTICE.md）。

## 跟其他方案的關係

| 方案 | 主要產出 | 畫面從哪來 | 一致性／品質靠什麼 | 授權重點 |
|---|---|---|---|---|
| [[0x0funky-agent-sprite-forge\|Agent Sprite Forge]] | 角色精靈圖、動作、地圖、可玩 HTML 遊戲 | 圖片＋圖生影片 API（或已登入的 CLI） | 人核准定稿＋確定性 Python 後處理與 QA 關卡 | MIT（僅程式碼），生成物受供應商條款 |
| [[seraseraqqq-vfxsmith-skill\|VfxSmith Skill]] | 程序化像素 VFX、2.5D／橫捲可玩場景 | VFX 純程式產生；場景需自備像素原圖 | 零 dither 自動檢查＋3D→像素 IK 骨架綁定 | MIT；遠端 MCP 的 Vault 素材與生成需付費 |
| [[WhiteTowerAI-ohmygame-skills\|OhMyGame Skills]] | 72 個遊戲製作 skill 市集（含 pixel-liquid-gif） | 依 skill 而異；pixel-liquid-gif 純程序 | Ed25519 簽章索引；液體動畫 64×64 確定性輸出 | Apache-2.0；改編的第三方 skill 見 NOTICE |
| [[Sunghwan0112-spritecast\|SpriteCast]] | 遊戲相機角度的 8 方向角色、道具、坐姿 | OpenAI 圖片模型重繪（Tripo 3D 選用） | 3D 假人／模型決定動作、角度與影子 | MIT；需自付 OpenAI／Tripo 費用 |
| [[cayden970207-nb3-pixel-craft\|NB3 Pixel Craft]] | 真像素角色、寵物、場景、道具、紙娃娃 | Nano Banana 3 重繪（場景可純程式） | CC0 2-Bone IK 假人＋無損格線擷取＋統一比例 | 雙授權：圖 CC0、碼 MIT；作者遊戲截圖保留權利 |
| [[augusto-scarvalho-tare.tools.pxl\|pxl]] | 用 JS DSL「寫」出的像素圖、動畫、3D→像素 | 完全程式繪製，不用圖片模型 | 文字回讀（describe／ascii）＋`pxl check` | MIT；tropical 範例匯入樹木為 CC-BY 4.0 |

這批工具大多在解決「角色／道具」的一致性，VfxSmith 是少數專攻**戰鬥特效**與**特效跟角色動作同步**的：它不用圖片模型，而是讓 Agent 寫可驗證的程序化特效，跟 [[0x0funky-agent-sprite-forge|Agent Sprite Forge]]、[[Sunghwan0112-spritecast|SpriteCast]] 做出來的角色搭配最自然（角色走 AI 重繪、特效走程式）。OhMyGame Skills 裡的 Pixelbolt、SpriteCast 內附的 253 個 PVFX 特效是相近替代；[[augusto-scarvalho-tare.tools.pxl|pxl]] 同樣「以程式畫像素」，但範圍更廣、特效不是重點。

> 此比較為依各專案公開說明整理的編輯分析，非實測。

## 相關概念

← [[ai-game-development|AI 遊戲開發]] · [[AI-Skills]] · [[MCP]] · [[Coding-Agent-CLI]] · [[0x0funky-agent-sprite-forge]] · [[Sunghwan0112-spritecast]] · [[augusto-scarvalho-tare.tools.pxl]] · [[WhiteTowerAI-ohmygame-skills]] · [[00vchannel-00GameDevs-VFX-Library]]

## 來源

- GitHub：https://github.com/seraseraqqq/vfxsmith-skill
- 最新版本：https://github.com/seraseraqqq/vfxsmith-skill/releases/tag/v1.1.1
- Raw 檔案：`raw/2026-12-31-seraseraqqq-vfxsmith-skill.md`
- API metadata：`raw/2026-12-31-seraseraqqq-vfxsmith-skill.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/seraseraqqq/vfxsmith-skill |
| **Stars** | ⭐39（2026-12-31 快照） |
| **License** | MIT（遠端 MCP 的 Vault 素材為付費商業內容，不在此授權內） |
| **Language** | Python |
| **最新版本** | v1.1.1（2026-12-24） |
| **收錄日期** | 2026-12-31 |
