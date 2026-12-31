---
title: "pxl（tare.tools.pxl）"
slug: augusto-scarvalho-tare.tools.pxl
created: 2026-12-31
updated: 2026-12-31
stars: 278
language: TypeScript
topics: ["agent-skill", "ai-agents", "aseprite", "claude-code", "codex-cli", "gamedev", "godot", "javascript", "mcp", "pixel-art", "sprites", "wgpu"]
---

# pxl（tare.tools.pxl）

> ⭐278 · 「像素藝術即程式碼」：讓 Claude Code／Codex CLI／Antigravity／MCP 用短短的 JavaScript DSL 確定性地畫出 2D 與 3D→像素藝術，並以純文字讀回畫面與動作、跑自動檢查、匯出 1× PNG、GIF、精靈表、法線／自發光貼圖、Tiled、`.aseprite` 與 Godot 4 SpriteFrames。

## 快速導航

- 🎮 [[ai-game-development|AI 遊戲開發]] — 讓 Agent 「看得懂自己畫了什麼」，可逐像素精修
- 🛠 [[AI-Skills]] — 以 skill 資料夾 clone 進 `~/.claude/skills/` 或 `~/.codex/skills/`
- 🔌 [[MCP]] — `pxl mcp` 以 stdio 提供 5 個精簡工具（約 820 schema tokens）
- 💻 [[Coding-Agent-CLI]] — 17 個 CLI 指令，Agent 自己 build、check、edit
- 🎨 [[0x0funky-agent-sprite-forge|Agent Sprite Forge]] — 同類 2D 遊戲美術 skills，但走圖片模型路線

## 是什麼

pxl 從另一個角度解決 AI 像素圖的問題：圖片模型會產出大小不一的像素、飄移的色盤、無法編輯的動畫幀。pxl 不生圖，而是讓 Agent **寫一個 `.px.js` 檔**（色盤、色階、精靈、場景、3D 部件），由引擎確定性算出來。它是 crsolver/claude-pxl 的 fork，需要 Node 22.18+，零執行期依賴、不用 `npm install`。

關鍵在於「Agent 不再是瞎子」：平常 Agent 寫繪圖程式只能猜座標、看截圖，差 3 像素就重寫半個檔。pxl 把畫出來的東西以文字回饋——`pxl describe` 列出每個物件的座標、尺寸、遮擋前後、亮度與對比；`pxl ascii` 印出精確像素鍵；`pxl steps --at x,y` 能把單一像素追回畫它的那行原始碼；`pxl check` 驗光源、落地、輪廓邊緣、循環接縫、像素閃爍、滑步、8 方向頭部一致性、3D 部件碰撞。要改一盞燈的位置時，Agent 用 `pxl inspect` 依名稱找到它、`pxl edit` 只改那個值，而且會拒絕任何動到無關像素的修改。

收錄原因：在 [[ai-game-development|AI 遊戲開發]] 裡，它讓 Agent 在**像素級精修與可重現性**上變精細——每張圖都可版本控制、可 diff、可針對一個值局部修改，並能把 3D 模型（`.glb`／`.obj`／`.stl`／`.blend`、`.bvh` 動捕）轉成 8 方向像素角色或 HD-2D 立體透視造景。限制：複雜動畫場景需要多輪對話、高度依賴模型能力（作者公開了 17 次 Claude／Codex／Antigravity 試驗的時間與 token 成本）；畫風受程式繪製能力所限，不像圖片模型那樣「畫得豐富」；重型 1080p HD-2D／3D 算圖在 CPU 上較慢，可選裝 Rust wgpu GPU 加速。

## 核心特色

- **DSL 與文字回讀**：`describe`（版面與動作摘要）、`ascii`、`steps --at`（像素→原始碼行）、`shot`（多角度 contact sheet、頭腳 2× 特寫 `--focus`、前後 diff `--vs HEAD --diff`）。
- **自動檢查與數值修正**：`pxl check --motion --edges` 驗光源、落地、輪廓、循環、閃爍、滑步、頭部一致；版面規則失敗可 `--fix` 自動修。
- **安全的局部編輯**：`inspect` 依名稱找物件、`edit` 只改單一數值，會動到其他像素就拒絕。
- **瀏覽器即時觀看與標註**：`pxl serve` 每次存檔逐筆重播繪製過程、`/3d` 旋轉匯出模型、按 `a` 畫標記與編號像素釘，存成 `_feedback/<asset>.json`（含精確像素、3D 部件、原始碼行）讓 Agent 一次處理所有意見。
- **從參考學習**：`pxl study` 從 PNG、GIF、影片或 3D 檔抽出真 1× 像素格、色盤、光源、透視、節奏拍點（`--beats`）或 3D 比例。
- **3D→像素**：SDF 距離場、體素、體積霧、Gaussian splat（`.ply`）、靜態或骨架動畫網格，產出 8 方向角色到帶景深與 bloom 的 HD-2D 造景。
- **65 檔可重用素材庫（`lib/`）＋引擎匯出**：道具、建築、樹、類型設定檔、模組化奇幻角色與徒手連段、8 種坐騎；匯出 1× PNG、TexturePacker／Aseprite JSON 精靈表（附 `_n.png` 法線、`_e.png` 自發光）、GIF、Tiled `.tmj`、`.aseprite`、Godot 4 `.tres`（`--godot`）。

## 怎麼用

依官方 README 整理，收錄時未在本機實際執行。

```sh
# Claude Code
git clone --depth 1 https://github.com/augusto-scarvalho/tare.tools.pxl.git ~/.claude/skills/pxl-pixel-art
# Codex CLI
git clone --depth 1 https://github.com/augusto-scarvalho/tare.tools.pxl.git ~/.codex/skills/pxl-pixel-art
```

MCP（Claude Desktop、Cursor 等）：

```json
{ "mcpServers": { "pxl": { "command": "node", "args": ["/path/to/tare.tools.pxl/bin/pxl.js", "mcp"] } } }
```

一個最小的 `.px.js`（史萊姆＋紅色換色版，打包成精靈表）：

```js
pal({ k: "#1b1630", g: "#8ccf63", G: "#4c8a44", w: "#fff6e0", r: "#e2585e", R: "#a63a4c" })
ramps("kGg", "kRr")
sprite("slime", { mx: true, form: true, outline: "k" }, `
  ....ggg
  ..ggGGg
  .ggGwGg
  gggkwgg
  GGGGGGG`)
sprite("slime_red", { base: "slime", swap: { g: "r", G: "R" } })
sheet("chars", ["slime*"], { pad: 1 })
```

```sh
node bin/pxl.js serve examples/shop.px.js
node bin/pxl.js build art.px.js --godot
node bin/pxl.js check art.px.js --motion --edges
```

選配：`ffmpeg`（研究 JPEG／WebP／影片時）、Blender（轉 `.blend`）、Rust＋`npm run build:gpu`（wgpu GPU 加速，README 稱重型算圖快 4–17 倍）。

## 跟其他方案的關係

| 方案 | 主要產出 | 畫面從哪來 | 一致性／品質靠什麼 | 授權重點 |
|---|---|---|---|---|
| [[0x0funky-agent-sprite-forge\|Agent Sprite Forge]] | 角色精靈圖、動作、地圖、可玩 HTML 遊戲 | 圖片＋圖生影片 API（或已登入的 CLI） | 人核准定稿＋確定性 Python 後處理與 QA 關卡 | MIT（僅程式碼），生成物受供應商條款 |
| [[seraseraqqq-vfxsmith-skill\|VfxSmith Skill]] | 程序化像素 VFX、2.5D／橫捲可玩場景 | VFX 純程式產生；場景需自備像素原圖 | 零 dither 自動檢查＋3D→像素 IK 骨架綁定 | MIT；遠端 MCP 的 Vault 素材與生成需付費 |
| [[WhiteTowerAI-ohmygame-skills\|OhMyGame Skills]] | 72 個遊戲製作 skill 市集（含 pixel-liquid-gif） | 依 skill 而異；pixel-liquid-gif 純程序 | Ed25519 簽章索引；液體動畫 64×64 確定性輸出 | Apache-2.0；改編的第三方 skill 見 NOTICE |
| [[Sunghwan0112-spritecast\|SpriteCast]] | 遊戲相機角度的 8 方向角色、道具、坐姿 | OpenAI 圖片模型重繪（Tripo 3D 選用） | 3D 假人／模型決定動作、角度與影子 | MIT；需自付 OpenAI／Tripo 費用 |
| [[cayden970207-nb3-pixel-craft\|NB3 Pixel Craft]] | 真像素角色、寵物、場景、道具、紙娃娃 | Nano Banana 3 重繪（場景可純程式） | CC0 2-Bone IK 假人＋無損格線擷取＋統一比例 | 雙授權：圖 CC0、碼 MIT；作者遊戲截圖保留權利 |
| [[augusto-scarvalho-tare.tools.pxl\|pxl]] | 用 JS DSL「寫」出的像素圖、動畫、3D→像素 | 完全程式繪製，不用圖片模型 | 文字回讀（describe／ascii）＋`pxl check` | MIT；tropical 範例匯入樹木為 CC-BY 4.0 |

pxl 是這批工具裡唯一**完全不靠圖片模型**、從頭到尾用程式繪製的：好處是確定性、可 diff、可逐像素追溯與局部修改、零生圖成本；代價是畫面豐富度取決於 Agent 寫程式畫圖的功力。[[Sunghwan0112-spritecast|SpriteCast]]、[[cayden970207-nb3-pixel-craft|NB3 Pixel Craft]]、[[0x0funky-agent-sprite-forge|Agent Sprite Forge]] 都讓圖片模型負責「畫」、程式負責「管」；pxl 則讓程式兼兩者。同屬「程式畫像素」的還有 [[seraseraqqq-vfxsmith-skill|VfxSmith]]（專攻 VFX）與 [[WhiteTowerAI-ohmygame-skills|OhMyGame Skills]] 的 pixel-liquid-gif（專攻液體）、Pixel Art Code Studio。HD-2D 造景可對照 [[Return7-T-hd2d-world-builder]]。

> 此比較為依各專案公開說明整理的編輯分析，非實測。

## 相關概念

← [[ai-game-development|AI 遊戲開發]] · [[AI-Skills]] · [[MCP]] · [[Coding-Agent-CLI]] · [[0x0funky-agent-sprite-forge]] · [[Sunghwan0112-spritecast]] · [[cayden970207-nb3-pixel-craft]] · [[seraseraqqq-vfxsmith-skill]] · [[WhiteTowerAI-ohmygame-skills]] · [[Return7-T-hd2d-world-builder]]

## 來源

- GitHub：https://github.com/augusto-scarvalho/tare.tools.pxl
- 上游：https://github.com/crsolver/claude-pxl
- 模型試驗報告：https://github.com/augusto-scarvalho/tare.tools.pxl/blob/main/docs/model-study.md
- Raw 檔案：`raw/2026-12-31-augusto-scarvalho-tare.tools.pxl.md`
- API metadata：`raw/2026-12-31-augusto-scarvalho-tare.tools.pxl.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/augusto-scarvalho/tare.tools.pxl |
| **Stars** | ⭐278（2026-12-31 快照） |
| **License** | MIT（`examples/tropical/` 匯入的叢林樹木為 CC-BY 4.0 LPC，需標註） |
| **Language** | TypeScript |
| **最新版本** | 未標示（無 GitHub Release） |
| **收錄日期** | 2026-12-31 |
