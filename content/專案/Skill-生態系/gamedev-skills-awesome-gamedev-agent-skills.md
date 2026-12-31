---
title: "Awesome GameDev Agent Skills"
slug: gamedev-skills-awesome-gamedev-agent-skills
created: 2026-12-31
updated: 2026-12-31
stars: 19714
language: Python
topics:
  - agent-skills
  - awesome-list
  - claude-code
  - codex
  - cursor
  - game-development
  - godot
  - unity
  - unreal
  - bevy
  - phaser
  - roblox
  - threejs
---

# Awesome GameDev Agent Skills

> ⭐19.7k · 82 個遊戲開發 Agent Skills＋一個 router，涵蓋 Godot、Unity、Unreal、Bevy、Phaser、three.js、Roblox 等 12 個引擎；3.0 起的 Game Loop 能把一句粗略點子做成可玩遊戲，再靠試玩反覆調校。

## 快速導航

- 🎮 [[ai-game-development|AI 遊戲開發]] — 目前最完整的跨引擎遊戲開發 skill 合集
- 🛠 [[AI-Skills]] — 採開放 Agent Skills 格式，`npx skills add` 一行安裝
- 💻 [[Coding-Agent-CLI]] — Claude Code、Codex、Cursor、Copilot、Gemini CLI、OpenCode 皆可用
- 🏢 [[Donchitos-Claude-Code-Game-Studios|Claude Code Game Studios]] — 另一種「Agent 做遊戲」組織法（多 Agent 工作室）
- 🧊 [[mrdoob-three.js|three.js]] — Web 引擎分類收錄 three.js r188 的三個 skill

## 是什麼

這是一套給 Coding Agent 用的**遊戲開發技能庫**，由 Abhishek Barali 建立維護。你可以描述整款遊戲，也可以只描述「跳躍的手感」；**router** skill 會先從 `project.godot`、`*.uproject` 等檔案判斷引擎並鎖定專案釘選的版本，再依需求只載入當下步驟要用的 skill。在專案的 `AGENTS.md`（或 `CLAUDE.md`／`GEMINI.md`）加一行「遊戲開發任務先載入 router」，Agent 就不必被點名也會自己挑對 skill。

3.0 新增的 **Game Loop** 是重點：從一句點子開始，Agent 會選引擎、做出可玩版本，接著以「pass」為單位反覆試玩改良（Quick Play 3 次、Arcade 預設 8 次、Overdrive 16 次、Insane 32 次、Ultra 不設上限可跨 session 續跑）。官方以 410 個請求測試 skill 選擇，挑中率 96.85%、需要的 skill 覆蓋率 99.21%（官方自評，且描述本身是用多數這些請求調過的）。

收錄原因：它把「遊戲做得精細」拆成可被 Agent 載入的專門知識——**game-feel（hit-stop、螢幕震動、擠壓伸展）、camera-systems、shader-programming、performance-optimization、level-design、create-game-assets 的美術一致性與授權紀錄**——並附 headless 測試、瀏覽器實際輸入試玩（`web-game-playtest`）等驗證手段。限制：官方明說沒有在 Unity Editor、Unreal Editor、Roblox Studio 內跑過測試；Apache-2.0 授權，NOTICE 另有商標註記。

## 核心特色

- **82 個 skill、9 大分類、12 個引擎**（下表）＋ 1 個 router；每個都是一個資料夾＋`SKILL.md`，有 validator 與 trigger evals。
- **Router 自動選 skill**：偵測引擎與版本 → 判斷是整款遊戲（走 Game Loop）還是局部修改 → 只載入需要的 skill，有編輯器工具或專案測試就用。
- **Game Loop 試玩迭代**：選引擎、做一段可玩切片、用不同打法測同一關、主動嘗試破壞遊戲（捷徑跳檢查點、重來清掉紀錄），修完從頭重玩才交付；可寫 journal 續跑。
- **精細度 skills**：`game-feel`、`camera-systems`、`game-visuals`（白話美術指示 → 打光、反射、粒子）、`shader-programming`（GLSL＋HLSL 對照）、`performance-optimization`（先量測 CPU／GPU 瓶頸）。
- **可驗證**：多數引擎 skill 附 headless 檢查（Godot 落地測試、UI 版面檢查、shader 編譯檢查）；`web-game-playtest` 以鍵盤／滑鼠／觸控實際玩並截圖。
- **類型與發行**：9 種類型指南（平台跳躍附跳躍計算器、塔防附波次曲線檢查器…），以及 Steam／itch 上架流程。

### 82 個 skills 分類結構

| 大類 | 數量 | 引擎／版本 | 收錄 skill |
|---|---|---|---|
| Godot | 16 | Godot 4.8 | gdscript、nodes-scenes、signals-groups、2d-movement、tilemap、physics、ui-control、animation、shaders、3d-essentials、resources、audio、multiplayer、export、csharp、gdscript-headless-testing |
| Unity | 9 | Unity 6.7 LTS／6.3 LTS | csharp-scripting、input-system、physics、animation、scriptableobjects、tilemap-2d、navmesh、build-pipeline、build-size |
| Unreal | 6 | UE 5.9 | blueprints、cpp-gameplay、enhanced-input、behavior-trees、niagara、packaging |
| Ebitengine | 1 | v2.10.7・Go 1.25+ | ebitengine-game |
| Web engines | 7 | Phaser 4.3・PixiJS 8.23・three.js r188 | web-game-playtest、phaser-core、phaser-arcade-physics、pixijs-rendering、threejs-scene-setup、threejs-gltf-loading、threejs-materials-lighting |
| Other engines | 12 | Bevy 0.20・pygame-ce 2.5.8・LÖVE 11.5・Defold 1.14.2・Roblox | bevy-ecs、pygame-core、love2d-core、defold-core、roblox-luau／datastores／ui／networking／characters／physics／studio-workflow／simulator-economy |
| Disciplines | 16 | 跨引擎 | create-game-assets、game-visuals、game-ai、ai-behavior-trees-utility-ai、procedural-gen、dialogue-systems、save-systems、audio-design、shader-programming、physics-tuning、level-design、input-systems、game-feel、game-ui-ux、camera-systems、performance-optimization |
| Genres | 9 | 跨引擎 | platformer、roguelike、rpg、fps-shooter、tower-defense、card-game、visual-novel、survival-crafting、puzzle |
| Workflows | 6 | 跨引擎 | game-loop、game-jam、prototype-fast、steam-publish、itch-publish、game-docs |

**支援的 12 個引擎**：Godot、Unity、Unreal、Ebitengine、Phaser、PixiJS、three.js、Bevy、pygame、LÖVE、Defold、Roblox（另有「小型瀏覽器遊戲可不用引擎」的路線）。

## 怎麼用

```bash
# 在專案資料夾執行
npx skills add gamedev-skills/awesome-gamedev-agent-skills -y

# Claude Code 也可改裝 plugin（會在每次 session 開頭自動加入 router 指示）
claude plugin install gamedev --marketplace gamedev-skills/awesome-gamedev-agent-skills
```

在 `AGENTS.md`（Gemini CLI 用 `GEMINI.md`；專案已有 `CLAUDE.md` 時 Claude Code 讀它）加入：

```text
For any game-development task, load the `router` skill first and follow the skill it points to.
```

之後直接描述需求；Agent 沒反應時可手動輸入 `/router`、`/game-loop`（Codex 用 `$router`；plugin 版為 `/gamedev:router`）。範例：

```text
My jump feels right on the way up. I want a faster fall and a little puff of dust when I land.
Use Game Loop on my racing game. Stop after four passes or one hour, whichever comes first.
```

Ultra 模式沒有 pass 上限，可能跑數小時、耗大量 token，建議加時間或次數限制。依官方 README 整理，收錄時未在本機實際執行。

## 跟其他方案的關係

| 方案 | 定位 | 與本專案的差異 |
|---|---|---|
| Awesome GameDev Agent Skills | 跨 12 引擎的遊戲開發 skill 庫＋router＋Game Loop | 廣度最大，程式、玩法、手感、上架都有 |
| [[Donchitos-Claude-Code-Game-Studios\|Claude Code Game Studios]] | 49 個 Agent 模擬遊戲工作室 | 偏角色分工與流程；本專案偏「按需載入的專門知識」 |
| [[WhiteTowerAI-ohmygame-skills\|ohmygame skills]] | 遊戲美術／特效 skills | 美術資產生成；本專案的 create-game-assets 較通用 |
| [[arjun988-blender-skills\|Blender Skills]] | 3D 資產管線 | 補上本專案沒有的 Blender 建模端 |
| [[CoplayDev-unity-mcp\|Unity MCP]] | Agent 直接操作 Unity 編輯器 | router 會優先使用已連線的編輯器工具，兩者互補 |

此比較為依各專案公開說明整理的編輯分析，非實測。若只做 Web 3D 遊戲，可搭配 [[mrdoob-three.js|three.js]]／[[pmndrs-react-three-fiber|React Three Fiber]] 與 [[00vchannel-00GameDevs-VFX-Library|00GameDevs VFX]]；要精緻 3D 資產再接 Blender Skills。

## 相關概念

← [[ai-game-development]] · [[AI-Skills]] · [[Coding-Agent-CLI]] · [[MCP]] · [[Donchitos-Claude-Code-Game-Studios]] · [[mrdoob-three.js]]

## 來源

- GitHub：https://github.com/gamedev-skills/awesome-gamedev-agent-skills
- 官網：https://gamedevskills.org/
- Raw 檔案：`raw/2026-12-31-gamedev-skills-awesome-gamedev-agent-skills.md`
- API metadata：`raw/2026-12-31-gamedev-skills-awesome-gamedev-agent-skills.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/gamedev-skills/awesome-gamedev-agent-skills |
| **Stars** | ⭐19,714（2026-12-31 快照） |
| **License** | Apache License 2.0 |
| **Language** | Python |
| **最新版本** | v3.1.0「Skills start on their own」（2026-12-20） |
| **收錄日期** | 2026-12-31 |
