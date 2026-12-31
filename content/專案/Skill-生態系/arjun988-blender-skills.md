---
title: "Blender Skills"
slug: arjun988-blender-skills
created: 2026-12-31
updated: 2026-12-31
stars: 10488
language: TypeScript
topics:
  - 3d-models
  - agent-skills
  - blender
  - blender-mcp
  - claude-code
  - cursor-ai
  - game-development
  - mcp
---

# Blender Skills

> ⭐10.5k · 95 個 Blender 專業 skills（README 數字；GitHub 描述寫 94）＋ Blender MCP：讓 Cursor／Claude Code／Kiro／Codex／Muse／Antigravity 直接在 Blender 裡從 blockout 做到 retopo、UV、材質、LOD、碰撞體，再匯出 Unity／Unreal／Godot。

## 快速導航

- 🎮 [[ai-game-development|AI 遊戲開發]] — 補上 3D 美術管線：建模、拓樸、UV、材質、引擎匯出
- 🛠 [[AI-Skills]] — 以 `.claude/skills/` 資料夾形式散布，一份 skill pack 多家 Agent 共用
- 🔌 [[MCP]] — 每個 skill 都透過 BlenderMCP addon 在執行中的 Blender 裡實際操作
- 💻 [[Coding-Agent-CLI]] — 支援 Claude Code plugin、Cursor、Codex、Kiro 等
- 🖼 [[0x0funky-agent-sprite-forge|Agent Sprite Forge]] — 2D 美術管線的對照組

## 是什麼

Blender Skills 想把 Coding Agent 變成「資深技術美術（Senior Technical Art）團隊」，而不是只會念教學步驟的聊天機器人。它收錄 95 個分工細的 skill：建模（hard-surface、道具、載具、角色、生物、植被）、生產（雕刻、retopology、UV、材質、貼圖、毛髮、布料、lookdev）、技術（geometry nodes、打光、攝影機、渲染、合成、動畫、骨架、VFX、物理）、管線（LOD、碰撞代理、資產最佳化、Unity／Unreal／Godot 匯出、QA），以及一大批風格、恐怖題材、世界觀與遊戲類型方向的 skill。

核心機制是 **`blender-director` 調度 skill**：它先解析需求並排出整條管線，例如「3k 三角面、寫實 PBR 的 Unreal 科幻步槍」會被路由成 hard-surface → uv-workflow → materials → asset-optimization → export-pipeline；所有動作都透過 [[MCP]]（ahujasid 的 BlenderMCP addon）直接在 Blender 執行，不叫你手動點 UI。

收錄原因：用 AI 做遊戲時，3D 資產最容易「能看但不能用」——面數爆掉、沒有 UV、沒有碰撞體、命名亂、比例不對。這套 skills 把**面數預算、命名規範、LOD、collision proxy、引擎匯出與匯出前檢查清單**寫成 Agent 必須遵守的流程，讓 Agent 產出的是 game-ready 資產；參考圖比對（攝影機對位 → 幾何分層 → 截圖比較迴圈）也讓「照概念圖做」更精準。

## 核心特色

- **導演式路由**：`blender-director` 先規劃整條管線再動 Blender，角色、道具、模組化場景套件各有預設流程。
- **MCP 實際執行**：透過 BlenderMCP addon 直接操作 Blender；Cursor 附 `.cursor/mcp.json`、Claude Code 附 `.mcp.json`。
- **遊戲就緒的品質關卡**：retopology、UV、LOD pipeline、collision-proxy、asset-optimization、qa-review，匯出前一律過檢查清單——這是 Agent 做 3D 資產最需要的「精細度」。
- **參考圖比對迴圈**：分析參考圖 → 攝影機對位 → 幾何分層 → 材質 → 打光 → 截圖比對，直到符合 visual-match-checklist。
- **風格與類型方向**：8 個核心風格（PSX 恐怖、low-poly、動漫、voxel、等角…）、15 個延伸風格（像素、手繪、HD-2D…）、恐怖包、世界觀／氛圍與 13 種遊戲類型方向，有助維持整款遊戲的美術一致性。
- **175+ 份共用參考檔**：資產管線、命名、MCP 工具、檢查清單放在 `references/`；另有 lite 包（19 個核心 skill）。
- **限制與注意**：MCP 會執行 `execute_blender_code`，官方另附 SECURITY.md 說明安全事項；`meshy-3d` 需 `MESHY_API_KEY` 且消耗 Meshy 點數；MIT 授權只涵蓋這套 skills，第三方生成服務另有條款。

## 怎麼用

一行安裝（需 Node 18+，在專案目錄執行）：

```bash
npx --yes github:arjun988/blender-skills -- --agent cursor
npx --yes github:arjun988/blender-skills -- --agent claude --pack lite
# --agent 可選 cursor / claude / muse / antigravity / kiro / codex / all
```

或手動複製到 Claude Code：

```bash
git clone https://github.com/arjun988/blender-skills.git
cp -r blender-skills/.claude/skills /path/to/your/project/.claude/skills/
```

連接 Blender MCP（4 步）：安裝 `uv` → 在 Blender 安裝 BlenderMCP addon → Blender 側欄 `N` → **BlenderMCP** → **Connect to Claude** → 重啟 Agent。接著直接下需求：

```text
Build a game-ready sci-fi rifle for Unreal Engine, 3k tris, realistic PBR
Retopologize this creature sculpt for game animation, 15k triangle budget
```

依官方 README 整理，收錄時未在本機實際執行。

## 跟其他方案的關係

| 方案 | 定位 | 與 Blender Skills 的差異 |
|---|---|---|
| Blender Skills | 3D 資產管線 skills + Blender MCP | 建模到引擎匯出全流程，強調面數／LOD／碰撞與檢查清單 |
| [[0x0funky-agent-sprite-forge\|Agent Sprite Forge]] | 2D 精靈圖與地圖 skills | 2D 動畫資產；HD-2D 模式也會用 Blender 算光 |
| [[gamedev-skills-awesome-gamedev-agent-skills\|Awesome GameDev Agent Skills]] | 12 引擎、82 個遊戲開發 skills | 負責程式與玩法；Blender Skills 補 3D 美術端 |
| [[CoplayDev-unity-mcp\|Unity MCP]] | 讓 Agent 操作 Unity 編輯器 | 資產進引擎之後的那一段；兩者可串接 |
| [[mrdoob-three.js\|three.js]] | Web 3D 引擎 | Blender 匯出 glTF 後由 three.js 載入 |

此比較為依各專案公開說明整理的編輯分析，非實測。Blender Skills 處在「資產生產」這一段：上游可接概念圖或 Meshy 生成，下游接 Unity／Unreal／Godot 或 Web 引擎；它不寫遊戲邏輯，適合和引擎面的 skills 搭配。

## 相關概念

← [[ai-game-development]] · [[AI-Skills]] · [[MCP]] · [[Coding-Agent-CLI]] · [[generative-AI]] · [[CoplayDev-unity-mcp]] · [[0x0funky-agent-sprite-forge]]

## 來源

- GitHub：https://github.com/arjun988/blender-skills
- 官方文件：https://blender-skills.vercel.app/
- Raw 檔案：`raw/2026-12-31-arjun988-blender-skills.md`
- API metadata：`raw/2026-12-31-arjun988-blender-skills.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/arjun988/blender-skills |
| **Stars** | ⭐10,488（2026-12-31 快照） |
| **License** | MIT License |
| **Language** | TypeScript |
| **最新版本** | v2.2.0（2026-12-27） |
| **收錄日期** | 2026-12-31 |
