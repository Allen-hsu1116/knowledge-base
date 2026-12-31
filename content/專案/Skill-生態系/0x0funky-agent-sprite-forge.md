---
title: "Agent Sprite Forge"
slug: 0x0funky-agent-sprite-forge
created: 2026-12-26
updated: 2026-12-31
stars: 15576
language: Python
topics: ["AI-Skills", "generative-AI", "AI-video-generation", "Coding-Agent-CLI", "game-dev"]
---

# Agent Sprite Forge

> ⭐7.4k · 給 Claude Code／Codex／Grok／Antigravity 的 2D 遊戲美術 skills：一張核准的主角定稿圖 → 每個動作一段圖生影片 → 確定性 Python 工具去背、對位、循環、重定時、上色鎖並匯出 Godot／Aseprite／網頁；v1.0 更能直接做出瀏覽器可玩的整款遊戲。

## 快速導航

- 🛠 [[AI-Skills]] — 五個互相呼叫的 skill 資料夾，安裝到各家 Agent 的 skills 目錄
- 🎨 [[generative-AI]] — 圖片生成（OpenAI、Gemini、xAI、Seedream、fal.ai）產出主角定稿與場景畫
- 🎬 [[AI-video-generation]] — 每個動作一段 image-to-video（Grok、Seedance、Kling、Veo…）再切成精靈圖
- 💻 [[Coding-Agent-CLI]] — 沒有 API key 時改走你已登入的 Codex／Antigravity／Grok CLI 訂閱額度
- 🎮 [[Donchitos-Claude-Code-Game-Studios|Claude Code Game Studios]] — 同樣用 Coding Agent 做遊戲，但偏開發流程

## 是什麼

Agent Sprite Forge（ASF）是一組 **Agent Skills**，讓 Coding Agent 把「幫我做一個角色」這種請求變成可以直接進遊戲引擎的 2D 美術資產。核心流程是 **master → set → finish → export**：Agent 先用你手上最好的圖片路線生成 3 張主角定稿（master still）讓你挑一張核准；接著從這張定稿為每個動作（idle、walk、run、attack、jump、hurt…）各生一段圖生影片；最後由一整套**確定性的 Python 工具**做品質關卡、軟遮罩去背、對位、量測選循環、把一次性動作重定時到遊戲節奏、色彩鎖定到定稿，並打包成 Godot、Aseprite 或網頁可用的格式。

它的立場很清楚：「**腳本不是創意大腦**」——數字 QA 看不出武器換了或臉被遮住，所以 Agent 必須親眼看每張 review sheet 才能 accept，而主角定稿永遠由人核准。每次生成都經過 `route_media.py` 決定路線：先用你設定的 API key，沒有就用本機已登入的 Codex（`image_gen`）、Antigravity、Grok CLI，再沒有才退回「程式畫」的 `codeart2d`，並且一定標示是程式畫的。所有呼叫（付費或本地）都記在 `.forge/ledger.jsonl`，可以設預算上限。

v1.0（2026-12）從「給你零件」進化到「給你整款遊戲」：Agent 能做出 **HD-2D Boss 戰**（用畫作搭出 3D 舞台、Blender 算光，Boss 斷手斷腳後打法改變）、**有真實深度的橫向捲軸關卡**、以及**從上往下看的活地圖**（草、樹、布、水隨同一陣風擺動，草會讓路），每個都是單一 HTML 檔，開瀏覽器就能玩，還能錄成影片。ASF 刻意沒有自己的畫風：第一步會把你的場景畫成 3–4 種截然不同的風格讓你挑，之後全部照選定風格走。

## 核心特色

- **一張定稿 → 整套動作**：`master_still.py` 生成／修圖／核准，`sprite_set.py` 為每個動作生 clip，`run` 可中斷續跑且同一 clip 絕不重生。
- **嚴格品質關卡**：面積、腳位、身分、縮放、轉身、邊緣、背景、多餘物件、動作量、結束姿勢、顏色溢出、時序等 gates，最多 3 次重拍並附修正子句；攻擊動作壞幀只重畫壞的那幾格（測試中 12/12 完整）。
- **量測式循環與重定時**：walk／run／idle 循環依量測挑選，一次性動作重定時（attack 0.7s、jump 0.9s、hurt 0.5s）並釘住打擊幀；跑速由著地腳量出，腳不會滑。
- **多種完成風格**：HD（預設）、pixel、hibit（從平面 AI 圖做出真像素畫）、pixel looks（照參考的 1x 精靈），共用調色盤與色彩鎖。
- **引擎匯出**：animation.json 3.0、PNG atlas、VP9-alpha WebM、iPhone 用 packed-alpha MP4；Godot 4 SpriteFrames／AnimatedSprite3D、Aseprite JSON；地圖匯出 Tiled 1.10、Godot 4.3+、LDtk 1.5.3。
- **地圖技能 `generate2dmap`**：分層繪製地圖、tiles／autotiles、橫捲舞台、HD-2D 戰鬥底圖，碰撞與可達性由資料算出，附可走動的 HTML 預覽。
- **安全的金鑰處理**：每家只讀自己的 key，不印、不記錄、不放命令列、不傳子程序；moderation 拒絕或可能已扣費的請求絕不換路線重試。

## 怎麼用

Claude Code（plugin）：

```bash
claude plugin marketplace add 0x0funky/agent-sprite-forge --sparse .claude-plugin skills
claude plugin install agent-sprite-forge@agent-sprite-forge
python -m pip install "numpy>=1.26" "Pillow>=10.1" "scipy>=1.11"
```

Codex／Grok／Antigravity：

```bash
git clone https://github.com/0x0funky/agent-sprite-forge.git
cd agent-sprite-forge
python -m pip install -r requirements.txt
python tools/install_skills.py --apply --host codex    # 或 --host grok / --host agents
```

接著在 Agent 對話中：

```text
Use $generate2dsprite to make a master still of Aria, a young swordswoman hero ... Side view, facing right, HD.
Use $video2dsprite to animate the approved Aria master: idle, walk, run, attack, jump and hurt. Package them for Godot and the web.
```

需求：Python 3.10+、ffmpeg 5.1+（影片相關）、任一家圖片／影片 API key 或已登入的 Codex／Antigravity／Grok CLI；HD-2D 戰鬥與深度橫捲需 Blender 4.2+ 與 Chrome／Edge。金鑰放 `~/.config/agent-sprite-forge/config.json`（記得 `chmod 600`）。⚠️ 編輯器匯入（Godot／LDtk／Aseprite）尚未實際驗證；生成的圖片影片受各供應商條款約束，MIT 只涵蓋程式碼。本頁依 README 整理，未實機測試。

## 跟其他方案的關係

| 方案 | 定位 | 與 ASF 的差異 |
|---|---|---|
| Agent Sprite Forge | 2D 遊戲美術＋可玩遊戲 skills | 定稿→圖生影片→確定性後處理→引擎匯出，人核准定稿 |
| [[Donchitos-Claude-Code-Game-Studios\|Claude Code Game Studios]] | 用 Claude Code 模擬遊戲工作室 | 偏多 Agent 開發流程；ASF 專注美術資產與可玩成品 |
| [[Sunghwan0112-spritecast\|SpriteCast]] | 依遊戲相機角度與畫風產生道具／8 方向角色 | 更聚焦「視角一致」；ASF 涵蓋動作、地圖到可玩成品 |
| [[cayden970207-nb3-pixel-craft\|NB3 Pixel Craft]] | 真像素角色、寵物、場景、服裝 skill | 偏像素格正確性與換裝；ASF 偏動畫管線 |
| [[augusto-scarvalho-tare.tools.pxl\|tare.tools.pxl]] | 像素圖即程式碼 DSL | 確定性、不靠生成模型；ASF 走生成＋後處理 |
| [[Leonxlnx-cinetic\|Cinetic]] | Coding Agent 動態設計 skill | 產出發表影片；ASF 產出遊戲精靈圖與地圖 |
| [[google-gemini-demolab\|Gemini DemoLab]] | Gemini 團隊創意／前端 skills | 偏網站與研究視覺；ASF 偏遊戲資產管線 |
| [[AI-video-generation]] 各家模型 | Kling、Veo、Seedance 等 | ASF 不自己訓練模型，而是把它們當路線並加上 QA 與打包 |

## 相關概念

← [[ai-game-development|AI 遊戲開發]] · [[AI-Skills]] · [[generative-AI]] · [[AI-video-generation]] · [[Coding-Agent-CLI]] · [[Donchitos-Claude-Code-Game-Studios]]

## 來源

- GitHub：https://github.com/0x0funky/agent-sprite-forge
- v1.0.0 發表影片：https://github.com/0x0funky/agent-sprite-forge/releases/tag/v1.0.0
- 已知限制：https://github.com/0x0funky/agent-sprite-forge/blob/main/docs/known-limitations.md
- Raw 檔案：`raw/2026-12-26-0x0funky-agent-sprite-forge.md`
- API metadata：`raw/2026-12-26-0x0funky-agent-sprite-forge.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/0x0funky/agent-sprite-forge |
| **Stars** | ⭐15,576（2026-12-31 快照） |
| **License** | MIT（僅涵蓋程式碼與文件，不含生成資產） |
| **Language** | Python |
| **最新版本** | v1.2.1（2026-12-31 查詢） |
| **收錄日期** | 2026-12-26 |
