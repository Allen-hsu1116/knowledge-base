---
title: "HD-2D 地圖工坊（HD-2D World Builder）"
slug: Return7-T-hd2d-world-builder
created: 2026-12-31
updated: 2026-12-31
stars: 583
language: JavaScript
topics:
  - ai-game-development
  - agent-skills
  - hd2d
  - level-design
  - blockout
  - three-js
  - godot
---

# HD-2D 地圖工坊（HD-2D World Builder）

> ⭐0.6k · 讓 AI 編程助手「先找路、再蓋房子」的 HD-2D 地圖 Skill：一句話 → 比較三種路線方案 → 產生米制規劃圖與可在瀏覽器試走的 3D 白模（附 GLB 與 Godot 工程）→ 沿路檢查通行、視線與鏡頭，再進精模、像素貼圖與八種燈光。

## 快速導航

- 🎮 [[ai-game-development|AI 遊戲開發]] — 屬於「地圖／關卡設計」環節的實戰說明書
- 🛠 [[AI-Skills]] — 以 `SKILL.md` + references + scripts + templates 的 skill 資料夾形式安裝
- 💻 [[Coding-Agent-CLI]] — Claude Code／Codex 等編程助手照著 SKILL 主流程分階段執行
- 🧊 [[mrdoob-three.js|three.js]] — 白模預覽內建離線 Three.js 元件
- 🎨 [[0x0funky-agent-sprite-forge|Agent Sprite Forge]] — 同樣做 HD-2D 場景，但偏角色與美術資產

## 是什麼

HD-2D 地圖工坊（Return7-T）是一個給 AI 編程助手用的 **Agent Skill**，專門解決「AI 直接生出一張漂亮鳥瞰圖，但根本走不通」的問題。它把地圖製作拆成固定階段：先讓助手針對同一個需求（例如「進鎮看得到鐘樓，但要繞過橋洞才走得到」）提出三種路線差異大的方案，選定後把方案寫成 `world.json` / `routes.json`，再由 Node.js 腳本產生**米制規劃圖 `plan.svg`、可用 WASD 試走的 3D 白模（index.html）、GLB 與 Godot 工程**。

它的核心立場是「**先驗證通行，再投資美術**」：自己走一圈白模，確認上橋／下橋不會突然跳層、地標沒有被擋、回程有別的選擇，才決定哪些房子值得細做。之後才進入精模（相鄰住戶共用木梁瓦片）、像素貼圖與圖集、同一機位比較灰模／基礎色／開燈效果，並在 Godot 4.8 Forward+ 裡用 1–8 鍵切換八種燈光、F 鍵開關景深。

收錄原因：它讓 Agent 做遊戲時在 **地圖動線、空間層次（橋上／橋下）、相機視線與遮擋、角色通行淨空** 這幾個最容易「看起來對、玩起來錯」的環節變精細，而且提供可直接拿來當參考實作的四套示例資料與檢查腳本，以及可照抄的「六階段提示詞」。限制：目前以**室外區域**為主；白模在瀏覽器與 Godot 驗證過，**Unity／Unreal 完整流程尚未驗證**；安裝包只含方法、示例資料與模板，不含成品鎮子與角色素材。

## 核心特色

- **方案比較先於建模**：要求助手先給三種路線差異大的方案，從「站在入口看得到什麼、走到目標經過哪裡、回程有沒有別條路」來挑，規模與路線複雜度可分開決定。
- **一鍵白模與規劃圖**：`blockout.mjs` 從 `world.json` 產生可試走白模、米制 `plan.svg`、GLB 與 Godot 預覽；空白鍵切鳥瞰，可走上高橋再從橋底穿過。
- **確定性檢查腳本**：`check-world.mjs` 核對布局資料、`check-views.mjs --route all` 沿路檢查角色與地標是否被擋；另有 Blender 腳本沿路線檢查地面支撐與頭頂淨空，`audit-art.mjs` 比對兩個 GLB 的相同幾何與 UV 疑點；可傳 `rules.json` 限制建築數量或地標前綴。
- **四套示例地圖**：風鈴港（terraces，高橋＋橋洞）、林中驛站（grove，一層一棟）、環泉市集（basin，繞開深水）、潮汐林（estuary，無房子、由潮溝與棧橋決定路線），都能直接當 Agent 的參考實作。
- **鏡頭與燈光驗收**：Godot 內建八種燈光（中性日光、雪暮、林下、海岸日照、陰天、燈夜、洞穴、乾燥日照）與景深開關，並附可選的遮擋輪廓著色器模板，處理 HD-2D 常見的「隊尾被屋頂擋住」問題。
- **分階段提示詞與參考指南**：`prompts.md`（六階段）、`scene-adaptation.md`（場地設計）、`layout.md`、`clearance.md`、`materials.md`、`lighting.md`、`pixel-art.md`、`exploration.md`（景深、像素樹、遮擋輪廓、腳步聲）等，可直接拿來當 prompt 範本。

## 怎麼用

依官方 README 整理，收錄時未在本機實際執行。

1. 下載 [Skill 安裝包](https://github.com/Return7-T/hd2d-world-builder/releases/latest/download/hd2d-world-builder.zip)（或複製 repo 的 `skills/hd2d-world-builder`），放進 AI 助手讀取專案 Skill 的目錄；不支援 skill 探索的工具可直接請它讀 `skills/hd2d-world-builder/SKILL.md`。
2. 在 `hd2d-world-builder` 資料夾內先跑示例（需 Node.js 18+，輸出目錄要空）：

```sh
node scripts/check-world.mjs examples/terraces/world.json
node scripts/blockout.mjs examples/terraces/world.json ../demo-port
node scripts/blockout.mjs examples/basin/world.json ../demo-basin
node scripts/check-views.mjs examples/basin/world.json --route all
node scripts/audit-art.mjs current.glb accepted/blockout.glb   # 比較兩個靜態模型
```

3. 雙擊輸出目錄的 `index.html`，WASD 走路、空白鍵切鳥瞰。
4. 對助手下官方示範 prompt：

```text
用 hd2d-world-builder 幫我做一個雪山小鎮。進鎮能看到鐘樓，去鐘樓要繞點路。
我想從同一座橋的上面和下面分別走一次。先給我三種路線差別大的方案，
我選完再搭能在瀏覽器裡試走的白模。
```

5. 進精模階段時可沿用 README 的範本：「保留已確認的布局，把同一條街做成可編輯精模……先關貼圖檢查屋身、入口和側面是否好辨認……用同一台遊戲相機比較灰模、基礎色和開燈後的效果，列出還沒替換的占位物。」
6. Godot 4.8 Forward+ 匯入生成的 `project.godot`，按 1–8 換光、F 開關景深。

## 跟其他方案的關係

| 方案 | 定位 | 與 HD-2D 地圖工坊的差異 |
|---|---|---|
| HD-2D 地圖工坊 | 地圖動線＋白模＋檢查腳本 skill | 先驗證通行與視線，再精模；輸出 GLB／Godot |
| [[0x0funky-agent-sprite-forge\|Agent Sprite Forge]] | 2D 遊戲美術 skills | 也能做 HD-2D Boss 戰舞台與地圖，但重點在角色精靈圖與可玩成品 |
| [[Donchitos-Claude-Code-Game-Studios\|Claude Code Game Studios]] | 多 Agent 遊戲工作室流程 | 偏專案管理與分工；本 skill 專精關卡空間 |
| [[arjun988-blender-skills\|Blender Skills]] | Agent 操作 Blender 建模 | 可接在本 skill 的精模階段之後 |
| [[CoplayDev-unity-mcp\|Unity MCP]] | 讓 Agent 操作 Unity 編輯器 | 本 skill 尚未驗證 Unity 流程，可作為移植方向 |

此比較為依各專案公開說明整理的編輯分析，非實測。HD-2D 地圖工坊適合放在「概念 → 關卡」的最前段：用它把動線與鏡頭定案，再交給美術類 skill（Sprite Forge、Blender Skills）或引擎類工具接手。

## 相關概念

← [[ai-game-development|AI 遊戲開發]] · [[AI-Skills]] · [[Coding-Agent-CLI]] · [[mrdoob-three.js]] · [[0x0funky-agent-sprite-forge]] · [[arjun988-blender-skills]] · [[Donchitos-Claude-Code-Game-Studios]]

## 來源

- GitHub：https://github.com/Return7-T/hd2d-world-builder
- v0.4.0 Release：https://github.com/Return7-T/hd2d-world-builder/releases/tag/v0.4.0
- Raw 檔案：`raw/2026-12-31-Return7-T-hd2d-world-builder.md`
- API metadata：`raw/2026-12-31-Return7-T-hd2d-world-builder.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/Return7-T/hd2d-world-builder |
| **Stars** | ⭐583（2026-12-31 快照） |
| **License** | MIT（離線 Three.js 元件保留其授權；成品地圖與角色素材不在包內） |
| **Language** | JavaScript |
| **最新版本** | v0.4.0（2026-12-24） |
| **收錄日期** | 2026-12-31 |
