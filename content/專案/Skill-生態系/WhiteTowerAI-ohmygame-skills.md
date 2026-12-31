---
title: "OhMyGame Skills（重點：Pixel Liquid GIF）"
slug: WhiteTowerAI-ohmygame-skills
created: 2026-12-31
updated: 2026-12-31
stars: 28
language: JavaScript
topics: ["agent-skills", "gamedev", "ohmygame"]
---

# OhMyGame Skills（重點：Pixel Liquid GIF）

> ⭐28 · OhMyGame 官方的遊戲製作 Agent Skills 庫與簽章 v2 市集索引：72 個 skill（4 組合集＋44 個獨立 skill）涵蓋瀏覽器引擎、像素美術、3D、手感、音效、類型玩法、QA 與發行；本頁詳述其中純程序產生 64×64 像素液體動畫的 `pixel-liquid-gif`。

## 快速導航

- 🎮 [[ai-game-development|AI 遊戲開發]] — 一站式的遊戲製作 skill 目錄，從原型、美術到上架檢查
- 🛠 [[AI-Skills]] — 每個都是標準 Agent Skills 資料夾（`SKILL.md`），OhMyGame、Claude Code、Codex、Pi 都能用
- 💻 [[Coding-Agent-CLI]] — `omg skill add …` 指令安裝、更新、發佈
- 🎨 [[0x0funky-agent-sprite-forge|Agent Sprite Forge]] — 被收編為本 repo 的「Agent Sprite & Map Forge」合集（v1.2.1）
- 🧍 [[cayden970207-nb3-pixel-craft|NB3 Pixel Craft]] — 其角色 skill 也以 `nb3-pixel-character-craft` 收錄在這裡

## 是什麼

OhMyGame Skills 是 WhiteTowerAI 為自家 AI 遊戲製作工具 OhMyGame 維護的官方 skill 庫，同時也是 **Skills › Discover** 市集的索引來源。repo 裡的 `index.yml` 會把每個 skill 打包成確定性 ZIP、用 Ed25519 簽章，並鏡像到 `skills.ohmygame.ai`；App 安裝時會驗證簽章與 SHA-256。社群也能把自己的公開 repo 加上 `ohmygame-skill` topic 並發 Release 上架，不必對這個 repo 發 PR。

內容很廣：合集有 Web Game Studio（10 個，瀏覽器遊戲從點子到試玩）、Game Studio、Realtime World & VFX Studio（天氣、水光學、WebGL2 shader、程序化 PBR、元素戰鬥特效）、以及收編 Agent Sprite Forge 的 Agent Sprite & Map Forge；獨立 skill 則有 Aseprite AI Artist、Pixel Art Style、Pixelcore、Isometric 2.5D、Game Feel System（hitstop、震屏、squash-and-stretch、coyote time）、Phaser／PixiJS／Three.js、Roguelike／塔防／卡牌／平台跳躍等類型規則、Blind Playtest QA、Web Release Check、Proper Pixel Art 等。

使用者指名的 **`skills/pixel-liquid-gif`** 是其中一個小而精的美術 skill：用 `numpy`＋`Pillow` 純程序產生 64×64 賽璐珞風像素液體動畫（藥水、咖啡、珍奶、汽水、調酒、熔岩、實驗試劑…），**不花任何 AI 生圖額度、也沒有逐幀 AI 閃爍**。收錄原因：在 [[ai-game-development|AI 遊戲開發]] 裡，它讓 Agent 在 **UI 圖示與道具動畫的一致性**上變得精細——100 個預設共用同一套容器輪廓、波動物理與調色規則，整套 RPG 藥水或咖啡廳飲料可以一次批量出、風格不跑掉。限制：輸出固定 64×64 基底（可整數倍放大），題材限於「容器裡的液體」。

## 核心特色

- **pixel-liquid-gif：100 個預設、10 大類**：nature、coffee、tea、soda、cocktail、potion、lab、element、sweet、cyber，編號 `001`–`100`，目錄在 `scripts/catalog.json` 與 `references/catalog.md`。
- **可組合的積木**：10 種容器（tumbler、beaker、round_flask、erlenmeyer、wine_glass、coffee_mug、boba_cup、potion_bottle、teacup、test_tube）× 6 種運動（pour、boil、fizz、layered、drip、swirl）× 11 種效果（bubbles、steam、foam、ice、boba、embers、sparkles…）＋ 6–7 色 hex 色盤，自訂配方。
- **引擎可直接用的輸出**：預設 4× 最近鄰 256×256 GIF；或 `--transparent --spritesheet --scale 1` 輸出無損 RGBA 橫向精靈條（循環類 32 幀、約 12.5 FPS；注入類 40 幀，第 0 幀是空杯、第 17 幀注滿、第 39 幀靜止）。
- **踩雷提醒寫進 skill**：背包靜態圖示請用 swirl／boil／drip 或取 pour 的第 24 幀以後；CSS／WebGL 務必 `image-rendering: pixelated` 或 `NearestFilter`；產出永遠寫進遊戲專案目錄，不寫進 skill 目錄。
- **整個 repo：72 個 skill 的遊戲製作光譜**：美術（像素、等角、動漫角色、精靈堆疊、3D 清模）、引擎（Phaser 4、PixiJS v8、Three.js）、手感與鏡頭、程序音效、類型規則、QA 與發行。
- **可信的市集機制**：確定性 ZIP、內容雜湊版本、Ed25519 簽章、`blocked.json` 下架機制、上游 skill 每日比對（`upstream.json`）。

## 怎麼用

依官方 README 與 SKILL.md 整理，收錄時未在本機實際執行。

用 OhMyGame CLI 安裝（先預覽，加 `--yes` 才套用）：

```sh
omg skill add ohmygame/pixel-liquid-gif --yes            # 全域安裝單一 skill
omg skill add ohmygame/web-game-studio --project --yes   # 把合集裝進單一專案
omg skill update --yes
```

不用 OhMyGame 時，可直接把 `skills/pixel-liquid-gif/` 複製進 Claude Code／Codex 的 skills 目錄。產生液體動畫：

```bash
# 列出所有預設
python3 "<SKILL_DIR>/scripts/liquid_engine.py" --list

# 整組 RPG 藥水：原生 64x64 透明 PNG 精靈條 + GIF
python3 "<SKILL_DIR>/scripts/liquid_engine.py" \
  --category potion --scale 1 --transparent --spritesheet \
  --out public/assets/potions

# 自訂配方：酒杯 + 漩渦 + 星光，6 色色盤
python3 "<SKILL_DIR>/scripts/liquid_engine.py" --custom \
  --vessel wine_glass --motion swirl --effect sparkles \
  --colors "#1c1a2e,#4a228e,#8444d6,#b87aff,#e2c2ff,#7ef4ff" \
  --scale 1 --transparent --out public/assets/potions/astral_goblet_strip.png
```

`scripts/build_sheets.py` 可把一整個資料夾的 GIF 做成 10×10 總覽圖（`atlas_100.png`）與可即時播放的 `index.html` 圖庫。需求：Python 3＋numpy＋Pillow；repo 開發需 Node.js 22.12+。

## 跟其他方案的關係

| 方案 | 主要產出 | 畫面從哪來 | 一致性／品質靠什麼 | 授權重點 |
|---|---|---|---|---|
| [[0x0funky-agent-sprite-forge\|Agent Sprite Forge]] | 角色精靈圖、動作、地圖、可玩 HTML 遊戲 | 圖片＋圖生影片 API（或已登入的 CLI） | 人核准定稿＋確定性 Python 後處理與 QA 關卡 | MIT（僅程式碼），生成物受供應商條款 |
| [[seraseraqqq-vfxsmith-skill\|VfxSmith Skill]] | 程序化像素 VFX、2.5D／橫捲可玩場景 | VFX 純程式產生；場景需自備像素原圖 | 零 dither 自動檢查＋3D→像素 IK 骨架綁定 | MIT；遠端 MCP 的 Vault 素材與生成需付費 |
| [[WhiteTowerAI-ohmygame-skills\|OhMyGame Skills]] | 72 個遊戲製作 skill 市集（含 pixel-liquid-gif） | 依 skill 而異；pixel-liquid-gif 純程序 | Ed25519 簽章索引；液體動畫 64×64 確定性輸出 | Apache-2.0；改編的第三方 skill 見 NOTICE |
| [[Sunghwan0112-spritecast\|SpriteCast]] | 遊戲相機角度的 8 方向角色、道具、坐姿 | OpenAI 圖片模型重繪（Tripo 3D 選用） | 3D 假人／模型決定動作、角度與影子 | MIT；需自付 OpenAI／Tripo 費用 |
| [[cayden970207-nb3-pixel-craft\|NB3 Pixel Craft]] | 真像素角色、寵物、場景、道具、紙娃娃 | Nano Banana 3 重繪（場景可純程式） | CC0 2-Bone IK 假人＋無損格線擷取＋統一比例 | 雙授權：圖 CC0、碼 MIT；作者遊戲截圖保留權利 |
| [[augusto-scarvalho-tare.tools.pxl\|pxl]] | 用 JS DSL「寫」出的像素圖、動畫、3D→像素 | 完全程式繪製，不用圖片模型 | 文字回讀（describe／ascii）＋`pxl check` | MIT；tropical 範例匯入樹木為 CC-BY 4.0 |

OhMyGame Skills 跟其他幾個不在同一層：它是**目錄＋市集**，裡面直接收錄了 Agent Sprite Forge（合集）與 NB3 的角色 skill，也有 Pixelbolt（程序化像素 VFX，跟 [[seraseraqqq-vfxsmith-skill|VfxSmith]] 同類）、Proper Pixel Art（把 AI 假像素修回 1× 網格）等。`pixel-liquid-gif` 本身則跟 [[augusto-scarvalho-tare.tools.pxl|pxl]] 同屬「不靠圖片模型、用程式畫」路線，但只專精液體容器這一類小道具；需要角色或場景時，再搭配 [[Sunghwan0112-spritecast|SpriteCast]] 或 [[cayden970207-nb3-pixel-craft|NB3 Pixel Craft]]。想看更多遊戲 skill 清單可對照 [[gamedev-skills-awesome-gamedev-agent-skills]]。

> 此比較為依各專案公開說明整理的編輯分析，非實測。

## 相關概念

← [[ai-game-development|AI 遊戲開發]] · [[AI-Skills]] · [[Coding-Agent-CLI]] · [[0x0funky-agent-sprite-forge]] · [[cayden970207-nb3-pixel-craft]] · [[seraseraqqq-vfxsmith-skill]] · [[augusto-scarvalho-tare.tools.pxl]] · [[gamedev-skills-awesome-gamedev-agent-skills]] · [[mrdoob-three.js]]

## 來源

- GitHub：https://github.com/WhiteTowerAI/ohmygame-skills
- Pixel Liquid GIF：https://github.com/WhiteTowerAI/ohmygame-skills/tree/main/skills/pixel-liquid-gif
- Skills 指南：https://ohmygame.ai/docs/skills/
- Raw 檔案：`raw/2026-12-31-WhiteTowerAI-ohmygame-skills.md`（含 repo README 與 `skills/pixel-liquid-gif/SKILL.md` 原文）
- API metadata：`raw/2026-12-31-WhiteTowerAI-ohmygame-skills.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/WhiteTowerAI/ohmygame-skills |
| **Stars** | ⭐28（2026-12-31 快照） |
| **License** | Apache-2.0（改編的第三方 skill 各依其上游授權，見 NOTICE；pixel-liquid-gif 未列於 NOTICE） |
| **Language** | JavaScript |
| **最新版本** | 未標示（無 GitHub Release；skill 版本由內容雜湊決定） |
| **收錄日期** | 2026-12-31 |
