---
title: "SpriteCast"
slug: Sunghwan0112-spritecast
created: 2026-12-31
updated: 2026-12-31
stars: 711
language: Python
topics: ["claude-code", "claude-code-plugin", "claude-skills", "game-assets", "gamedev", "isometric", "sprite-sheet", "sprites", "walk-cycle", "agent-skills", "sprite-generator"]
---

# SpriteCast

> ⭐711 · Claude Code 外掛：丟一張角色插畫進去，產出用你遊戲相機角度、你畫風重繪的 2D 精靈圖——8 方向行走、86 種內建動作、武器與法術、坐在你自己的椅子上，每一幀都有 3D 算出的影子，直接匯出 Godot／Unity／Phaser／Aseprite。

## 快速導航

- 🎮 [[ai-game-development|AI 遊戲開發]] — 解決「圖片模型畫不出會走路的角色」的 3D 引導路線
- 🛠 [[AI-Skills]] — 以 Claude Code plugin／skill 形式安裝，Agent 代你跑腳本
- 🎨 [[generative-AI]] — 由 OpenAI 圖片模型（可選 Nano Banana 3）負責重繪畫面
- 👁 [[computer-vision]] — 每張重繪會對回 3D 算圖檢查姿勢，偏掉就標記重畫
- 🎨 [[0x0funky-agent-sprite-forge|Agent Sprite Forge]] — 同類 2D 遊戲美術 skills，動作改走圖生影片

## 是什麼

SpriteCast 的核心觀察是：**圖片模型無法在幀與幀之間維持同一個身體與姿勢**。用文字要一段走路，GPT 會給你八張好看但不會走的圖——每幀同一隻腳在前、手臂亂抖、鏡頭在視平線、沒有影子。所以 SpriteCast 從不叫圖片模型「動」：**3D 負責動，圖片模型只負責重繪**。角色先綁在 3D 假人（20 種體型）或 Tripo 產生的 3D 模型上，用你遊戲的相機（預設俯角 30°）算出每一幀，再讓圖片模型照你插畫的風格逐幀重繪；每張重繪會被對回它的算圖檢查，姿勢畫錯的幀會被標記重畫，而不是硬擠進去。

道具也一樣：以真實尺寸的方塊代替骨架，所以隔好幾個月做的道具也會站在同一個地板上、被同一盞光照亮。作者用它在約一天內各做了兩款範例遊戲（等角像素動作遊戲 Rain Girl、橫向捲軸 The Castle Wall），README 有可直接在瀏覽器玩的連結。

收錄原因：在 [[ai-game-development|AI 遊戲開發]] 裡，它讓 Agent 在 **相機角度一致、角色跨幀一致、影子與光源一致**這三件事上變精細——「所有東西來自同一台相機」正是遊戲畫面不像拼貼的關鍵。限制：繪圖要付費（自己的 OpenAI key，走路角色另需 Tripo）；在假人上畫的 8 方向等角角色，各方向間裙子、體型可能飄移，作者建議等角主角用 Tripo；像素藝術目前以 96px（小設計 64px）為主，32px 臉部較粗糙；行走角色需要正面直立的插畫起手。

## 核心特色

- **3D 引導、AI 重繪**：`creature.py`（一句話做角色，畫在 20 種假人上，每張約 US$0.06）、`charpipe.py`（把你的插畫做成綁骨 3D 模型再逐幀畫回你的風格）。
- **動作與戰鬥**：86 個內建免費動作（CC0，Quaternius 動作庫）、`addclip.py` 可匯入 FBX／GLB／BVH；`compose.py` 把「架式→斬→架式」無縫串成一招；8 種武器、沿真實揮擊軌跡的閃電衝刺（`dashfx.py`）、遊戲可自行發射的子彈。
- **像素藝術與特效**：`pixelart.py` 把任意動作轉成乾淨輪廓、統一色盤、統一體型的像素精靈；內附 253 個 CC0 像素特效（PVFX Foundry），`fxpack.py` 自動對齊到精靈。
- **道具、地面、坐姿、光影**：`isoprop.py`／`proppixel.py` 用真實尺寸與遊戲角度做道具；`ground.py` 免費生地面；`seat.py` 讓角色坐上你做的任何椅子並算出前景遮擋（扶手在她前面）；`lightedit.py` 拖曳燈，影子即時跟著從 3D 烘焙。
- **免費修正工具**：`bodyedit.py`（逐幀剪貼重排）、`headedit.py`（用頸線肉眼調頭部大小）、`pixeledit.py`（逐幀像素編輯）、`touchup.py`。
- **成本透明**：每個付費步驟先印出價格、等你同意；8 方向假人角色約 US$0.75、自帶 3D 模型約 US$3、道具幾美分；沒有 key 時 `manualdraw.py` 可改成複製貼上到 ChatGPT App 的免費流程。
- **引擎匯出**：`export.py` 直出 Godot 4、Unity、Phaser 3、Aseprite，附影子與錨點 JSON，`play("walk", "south-east")` 即可播放。

## 怎麼用

依官方 README 整理，收錄時未在本機實際執行。

```bash
claude plugin marketplace add Sunghwan0112/spritecast
claude plugin install spritecast@spritecast
```

（或在 Claude Code 內：`/plugin marketplace add Sunghwan0112/spritecast`、`/plugin install spritecast@spritecast`）接著直接對 Claude 說：

```text
Here's my character (hero.png). Make her walk in 8 directions.
try SpriteCast        ← 免 key 免費試跑：在本機算一組範例的 3D 引導，配上範例內附的重繪圖
```

需求：Python 3.9+、Chrome 或 Edge（以 playwright 在本機算 3D 引導）；首次會跑 `doctor.py --fix` 在 `~/.cache/spritecast/` 建自己的 venv。`OPENAI_API_KEY` 用來畫、`TRIPO_API_KEY` 用於行走角色與動物的 3D 模型（Meshy 選用），金鑰存在外掛設定（系統憑證庫）。OpenAI 可能要求先完成組織驗證才能用圖片模型。手動執行腳本：

```bash
python3 skills/spritecast/scripts/doctor.py --fix
PYTHON=$(python3 skills/spritecast/scripts/doctor.py | sed -n 's/^PYTHON=//p')
$PYTHON skills/spritecast/scripts/isoprop.py --help
```

⚠️ README 提醒：描述中不要用真實品牌、商標或現有遊戲角色；未經同意不要拿在世畫家的作品當風格參考；`photo` 只能用當事人同意的照片。

## 跟其他方案的關係

| 方案 | 主要產出 | 畫面從哪來 | 一致性／品質靠什麼 | 授權重點 |
|---|---|---|---|---|
| [[0x0funky-agent-sprite-forge\|Agent Sprite Forge]] | 角色精靈圖、動作、地圖、可玩 HTML 遊戲 | 圖片＋圖生影片 API（或已登入的 CLI） | 人核准定稿＋確定性 Python 後處理與 QA 關卡 | MIT（僅程式碼），生成物受供應商條款 |
| [[seraseraqqq-vfxsmith-skill\|VfxSmith Skill]] | 程序化像素 VFX、2.5D／橫捲可玩場景 | VFX 純程式產生；場景需自備像素原圖 | 零 dither 自動檢查＋3D→像素 IK 骨架綁定 | MIT；遠端 MCP 的 Vault 素材與生成需付費 |
| [[WhiteTowerAI-ohmygame-skills\|OhMyGame Skills]] | 72 個遊戲製作 skill 市集（含 pixel-liquid-gif） | 依 skill 而異；pixel-liquid-gif 純程序 | Ed25519 簽章索引；液體動畫 64×64 確定性輸出 | Apache-2.0；改編的第三方 skill 見 NOTICE |
| [[Sunghwan0112-spritecast\|SpriteCast]] | 遊戲相機角度的 8 方向角色、道具、坐姿 | OpenAI 圖片模型重繪（Tripo 3D 選用） | 3D 假人／模型決定動作、角度與影子 | MIT；需自付 OpenAI／Tripo 費用 |
| [[cayden970207-nb3-pixel-craft\|NB3 Pixel Craft]] | 真像素角色、寵物、場景、道具、紙娃娃 | Nano Banana 3 重繪（場景可純程式） | CC0 2-Bone IK 假人＋無損格線擷取＋統一比例 | 雙授權：圖 CC0、碼 MIT；作者遊戲截圖保留權利 |
| [[augusto-scarvalho-tare.tools.pxl\|pxl]] | 用 JS DSL「寫」出的像素圖、動畫、3D→像素 | 完全程式繪製，不用圖片模型 | 文字回讀（describe／ascii）＋`pxl check` | MIT；tropical 範例匯入樹木為 CC-BY 4.0 |

SpriteCast 跟 [[0x0funky-agent-sprite-forge|Agent Sprite Forge]] 都在處理「AI 角色動起來會走樣」，但策略相反：ASF 用圖生影片產生動作、再用確定性後處理與 QA 修整；SpriteCast 則讓 3D 決定動作、角度與影子，圖片模型只上色重繪，所以在**等角遊戲的相機一致性與影子**上特別強。[[cayden970207-nb3-pixel-craft|NB3 Pixel Craft]] 也用 IK 假人當引導，但改用 Nano Banana 3、專攻真像素與生活模擬（紙娃娃、坐姿、場景）；[[augusto-scarvalho-tare.tools.pxl|pxl]] 則完全不用圖片模型。特效方面可再搭 [[seraseraqqq-vfxsmith-skill|VfxSmith]]。

> 此比較為依各專案公開說明整理的編輯分析，非實測。

## 相關概念

← [[ai-game-development|AI 遊戲開發]] · [[AI-Skills]] · [[generative-AI]] · [[computer-vision]] · [[0x0funky-agent-sprite-forge]] · [[cayden970207-nb3-pixel-craft]] · [[seraseraqqq-vfxsmith-skill]] · [[augusto-scarvalho-tare.tools.pxl]] · [[mrdoob-three.js]]

## 來源

- GitHub：https://github.com/Sunghwan0112/spritecast
- 範例遊戲 Rain Girl：https://sunghwan0112.github.io/rain-girl/
- 範例遊戲 The Castle Wall：https://sunghwan0112.github.io/rain-girl-castle-wall/
- Raw 檔案：`raw/2026-12-31-Sunghwan0112-spritecast.md`
- API metadata：`raw/2026-12-31-Sunghwan0112-spritecast.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/Sunghwan0112/spritecast |
| **Stars** | ⭐711（2026-12-31 快照） |
| **License** | MIT（程式碼與範例圖；內附 three.js 為 MIT，PVFX Foundry 特效、Quaternius 動作與武器、Kenney 粒子為 CC0 1.0） |
| **Language** | Python |
| **最新版本** | 未標示（無 GitHub Release，見 CHANGELOG.md） |
| **收錄日期** | 2026-12-31 |
