---
title: "NB3 Pixel Craft"
slug: cayden970207-nb3-pixel-craft
created: 2026-12-31
updated: 2026-12-31
stars: 2293
language: Python
topics: ["agent-skill", "cc0", "gamedev", "godot", "indie-game", "isometric", "nano-banana-3", "pixel-art", "sprite-sheet", "top-down"]
---

# NB3 Pixel Craft

> ⭐2.3k · 「不會畫也能做像素遊戲」的 Agent Skill 套組：以 CC0 2-Bone IK 假人引導 Nano Banana 3 畫出真像素角色、寵物、道具與換裝紙娃娃，並用程式蓋出有晨昏夜三光、流水與可走地面的場景，全部同比例同視角、可直接進遊戲。

## 快速導航

- 🎮 [[ai-game-development|AI 遊戲開發]] — 讓角色、場景、家具在同一套尺寸與視角下拼得起來
- 🛠 [[AI-Skills]] — 四個 skill（character／scene／prop／paperdoll），`npx skills add` 安裝到 Claude Code、Cursor、Codex、Antigravity
- 🎨 [[generative-AI]] — 由 Nano Banana 3 負責上色重繪，每張約 US$0.025
- 💻 [[Coding-Agent-CLI]] — 需要能在本機執行程式的 Agent
- 🎨 [[0x0funky-agent-sprite-forge|Agent Sprite Forge]] — 同類 2D 遊戲美術 skills

## 是什麼

NB3 Pixel Craft（原名 nb3-pixel-character-craft，舊連結仍可用）是一套給 Coding Agent 用的像素遊戲美術 skills。使用者用一張照片、一張圖或一句話描述角色，Agent 以 CC0 的 2-Bone IK 假人（8 方向等角、4 方向俯視、橫向捲軸）當姿勢與比例的引導，讓 Nano Banana 3 重繪，再用**無損格線擷取器**切回乾淨的像素格、**自動鏡像**組成精靈表並檢查腳位與邊緣——左邊是右邊的鏡像，所以付 5 個方向的錢拿到 8 個方向。流程刻意是「先做一張小測試 → 你看過、指正 → 才做其餘」，並要求 Agent 下單前先報價。

它的範圍比單純角色更廣：寵物（貓、柴犬、小豬、狐狸，七個滑桿可捏柯基、垂耳兔）、14 種日常動作（喝茶、趴桌睡、聊天、鞠躬…）、換裝紙娃娃（一個身體、每件衣服一層，56 個位置）、人坐上家具的高度與前後遮擋檢查，以及用 Blender 程式化蓋出的場景（內附範例 Heron Mill，免付費圖）。所有東西共用一套尺寸規則：32 像素＝1 公尺、人高 57、左上光源、深色細輪廓。

收錄原因：在 [[ai-game-development|AI 遊戲開發]] 裡，它讓 Agent 在**美術一致性（同比例、同網格、同視角）**與**生活模擬類的細節（坐姿高度、前後遮擋、晨昏夜光影、可走地面）**上變精細，不再是每張圖各自漂亮卻拼不起來。限制：README 自承 14 種動作的引導圖最近重畫過、實際只驗證過喝茶；坐姿只在 64 尺寸實測；室內夜間光影還需更多嘗試；繪製衣服只支援四個斜向；它只做圖與動作，不寫遊戲規則。

## 核心特色

- **五種角色尺寸**：`chibi_32`、`cozy_48`、`studio_64`（建議起點，動作／場景／衣服／家具都以它為準）、`heroic_128`、`side_chibi_64`；附 12 個現成起手角色（現代城市、東方奇幻、西方奇幻）。
- **真像素輸出管線**：IK 假人引導 → NB3 重繪 → 無損格線擷取 → 自動鏡像組表 → 腳位與邊緣檢查；輸出透明背景 PNG 精靈表＋描述尺寸、列、腳位的文字檔。規則明定「完成的像素圖永不放大、旋轉、平滑」。
- **場景 skill**：晨、昏、夜三種光（入夜窗與燈會亮）、池塘運河瀑布、風吹與煙、小動物、自動算可走地面（含階梯橋樑）與路徑、人物被房屋樹木逐像素遮擋、長椅可坐。進階「遠看近看都好看」流程：故事 → 灰盒 → 母版標準（一個母版樹籬／長椅／鋪面）→ 逐區比對母版。
- **道具與小動物**：程式建形、NB3 上色或兩者混合；鳥貓蟹多姿勢成循環、魚與水母單張圖用程式彎折游動；可修復模糊、粉邊、抖動、尺寸錯的「壞圖」。
- **紙娃娃換裝**：一件衣服畫一次就能配任何褲子、步伐與姿勢；「坐 2.4 秒、喝 1.2 秒、坐 3.2 秒」這類時間序列動作，全體 NPC 不論穿什麼都能同時做。
- **人與家具**：七種程式家具各 8 面、四種體型的座高桌高對照表、前後層遮擋、自動找出漂浮、陷入、坐歪、面向錯誤的人。
- **引擎匯入**：附 Godot、Unity、Phaser、RPG Maker 的精確設定；場景可直接在瀏覽器跑，其他引擎則取圖、深度與地面檔。

## 怎麼用

依官方 README 整理，收錄時未在本機實際執行。

```bash
npx skills add cayden970207/nb3-pixel-craft
```

接著用自然語言下指令（README 範例）：

```text
Use nb3-pixel-character-craft. Make a café barista with a green apron who walks in 8 directions. Tell me the price first.
Use nb3-pixel-scene-craft. Show me the water mill, then turn it into a fishing village with a bridge.
Use nb3-pixel-paperdoll-craft. Dress a figure from the samples and let it drink tea.
```

需求：能在本機執行程式的 Agent；繪製需要一條通往 Nano Banana 3 的路（Agent 內建生圖工具、API key，或手動在網頁存圖）；程式化場景需 Blender 5.2（Heron Mill 約十分鐘運算）。成本參考：角色首測約 US$0.05、8 方向行走 US$0.15、行走＋跑＋待機 8 方向 US$0.40、寵物 8 方向 US$0.15、新衣服 US$0.05、房子加花園的精緻場景約 US$2；程式產生的場景、範例衣服與家具免費。免 key 可試：起手場景、紙娃娃範例、鴨子與鯉魚、家具與所有測試。

## 跟其他方案的關係

| 方案 | 主要產出 | 畫面從哪來 | 一致性／品質靠什麼 | 授權重點 |
|---|---|---|---|---|
| [[0x0funky-agent-sprite-forge\|Agent Sprite Forge]] | 角色精靈圖、動作、地圖、可玩 HTML 遊戲 | 圖片＋圖生影片 API（或已登入的 CLI） | 人核准定稿＋確定性 Python 後處理與 QA 關卡 | MIT（僅程式碼），生成物受供應商條款 |
| [[seraseraqqq-vfxsmith-skill\|VfxSmith Skill]] | 程序化像素 VFX、2.5D／橫捲可玩場景 | VFX 純程式產生；場景需自備像素原圖 | 零 dither 自動檢查＋3D→像素 IK 骨架綁定 | MIT；遠端 MCP 的 Vault 素材與生成需付費 |
| [[WhiteTowerAI-ohmygame-skills\|OhMyGame Skills]] | 72 個遊戲製作 skill 市集（含 pixel-liquid-gif） | 依 skill 而異；pixel-liquid-gif 純程序 | Ed25519 簽章索引；液體動畫 64×64 確定性輸出 | Apache-2.0；改編的第三方 skill 見 NOTICE |
| [[Sunghwan0112-spritecast\|SpriteCast]] | 遊戲相機角度的 8 方向角色、道具、坐姿 | OpenAI 圖片模型重繪（Tripo 3D 選用） | 3D 假人／模型決定動作、角度與影子 | MIT；需自付 OpenAI／Tripo 費用 |
| [[cayden970207-nb3-pixel-craft\|NB3 Pixel Craft]] | 真像素角色、寵物、場景、道具、紙娃娃 | Nano Banana 3 重繪（場景可純程式） | CC0 2-Bone IK 假人＋無損格線擷取＋統一比例 | 雙授權：圖 CC0、碼 MIT；作者遊戲截圖保留權利 |
| [[augusto-scarvalho-tare.tools.pxl\|pxl]] | 用 JS DSL「寫」出的像素圖、動畫、3D→像素 | 完全程式繪製，不用圖片模型 | 文字回讀（describe／ascii）＋`pxl check` | MIT；tropical 範例匯入樹木為 CC-BY 4.0 |

NB3 Pixel Craft 跟 [[Sunghwan0112-spritecast|SpriteCast]] 最像——兩者都用 3D／IK 假人鎖住動作與比例、圖片模型只負責重繪——差別在 NB3 用 Nano Banana 3、強調**真像素格與統一尺寸系統**，並延伸到紙娃娃換裝、坐姿與生活模擬場景；SpriteCast 用 OpenAI 圖片模型、強調任意相機角度與 3D 影子，畫風可以是手繪或像素。[[0x0funky-agent-sprite-forge|Agent Sprite Forge]] 則走圖生影片＋後處理路線，偏動作遊戲與可玩成品。值得注意的是 NB3 的角色 skill 也被 [[WhiteTowerAI-ohmygame-skills|OhMyGame Skills]] 收錄為 `nb3-pixel-character-craft`。

> 此比較為依各專案公開說明整理的編輯分析，非實測。

## 相關概念

← [[ai-game-development|AI 遊戲開發]] · [[AI-Skills]] · [[generative-AI]] · [[Coding-Agent-CLI]] · [[0x0funky-agent-sprite-forge]] · [[Sunghwan0112-spritecast]] · [[WhiteTowerAI-ohmygame-skills]] · [[augusto-scarvalho-tare.tools.pxl]] · [[dominonotesexpert-pixel-summer-harbor]]

## 來源

- GitHub：https://github.com/cayden970207/nb3-pixel-craft
- 授權全文：https://github.com/cayden970207/nb3-pixel-craft/blob/main/LICENSE
- 技術指南：https://github.com/cayden970207/nb3-pixel-craft/blob/main/docs/TECHNICAL.md
- Raw 檔案：`raw/2026-12-31-cayden970207-nb3-pixel-craft.md`
- API metadata：`raw/2026-12-31-cayden970207-nb3-pixel-craft.metadata.json`

### 授權說明（依 repo 的 LICENSE 檔，2026-12-31 讀取）

GitHub 顯示為「Other」，實際是自訂的 **Dual License**：

- **美術資產與假人（`mannequins/`、`samples/`）— CC0 1.0**：可複製、修改、散布，**包含商業用途**，不需徵得同意、不需標註。
- **程式、工具、viewer 與文件（`tools/`、`viewer/`、`*.md`）— MIT**：可商用，散布時需保留著作權與授權聲明。
- **`skills/` 下各子 skill**：各自附 LICENSE，同樣是「圖 CC0、程式與文件 MIT」。
- **例外（不可使用）**：`docs/home/game/`、`skills/nb3-pixel-scene-craft/samples/game/` 內所有圖片，以及 `skills/nb3-pixel-paperdoll-craft/samples/in_a_game.gif`，是作者自己遊戲的截圖，**非 CC0、保留所有權利**，只能隨 repo 展示。README 中的街道、公園、咖啡廳、圖書館、居家、換裝圖多屬此類。
- 另需注意：你自己用 Nano Banana 3 新畫出的圖，除這份授權外還受 Google 該服務的使用條款約束（此點為編輯補充，非 LICENSE 原文）。

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/cayden970207/nb3-pixel-craft |
| **Stars** | ⭐2,293（2026-12-31 快照） |
| **License** | 自訂 Dual License（GitHub 顯示 Other）：圖 CC0 1.0、程式與文件 MIT，可商用；作者遊戲截圖保留所有權利 |
| **Language** | Python |
| **最新版本** | 未標示（無 GitHub Release） |
| **收錄日期** | 2026-12-31 |
