---
title: Cinetic
slug: Leonxlnx-cinetic
created: '2026-12-19'
updated: '2026-12-19'
stars: 4026
language: zh-TW
topics:
- AI-Skills
- AI-video-generation
- Coding-Agent-CLI
---

# Cinetic

> ⭐4.0k · 給 Coding Agent 用的動態設計 Skill：讓 Claude Code／Codex 從 brief 寫腳本、做動畫、配樂剪輯並檢查輸出，交付「產品發表影片＋可修改的原始碼」。

## 快速導航

- 🛠 [[AI-Skills]] — 以 `cinetic-studio` skill 形式發布，可用 `npx skills add` 安裝
- 🎬 [[AI-video-generation]] — 程式化動態設計，而非擴散模型生成影片
- 💻 [[Coding-Agent-CLI]] — 提供 Codex CLI 與 Claude Code plugin marketplace 安裝
- 🎞 [[heygen-com-hyperframes]] — 同為「用程式碼做影片、讓 Agent 導演」的路線

## 是什麼

Cinetic 是 Leonxlnx 發布的動態設計（motion design）技能包，v3 的核心是 **Cinetic Studio**。使用者給 Agent 一段 brief（產品發表、功能 demo、更新說明、知識解說），Studio 引導 Agent 撰寫腳本、繪製並動畫化素材、對著音樂剪接，最後檢查匯出檔。產出不只是一支影片，還有能再修改的程式碼。

它和 Sora、LTX 這類「文字生成影片」模型不同：畫面是程式算繪出來的，每個字、每個轉場都可追溯到原始碼。README 示範把 Jump 範例中的 `ink = "Cobalt"` 改成 `"Coral"`，重算單一影格確認色票，就能讓整段動畫換色。預設輸出 1920×1080、60 fps，也可在 brief 指定尺寸與片長。

v3 以前的版本是基於 Remotion 的 Cinetic 2 kit；兩個 plugin（Codex、Claude Code）同時包含 Studio 與 Remotion kit，新片建議用 Studio，既有專案可繼續用 `cinetic`。本地算繪工具以 Python 3.10+ 與 FFmpeg（libx264、ffprobe）為基礎。

## 核心特色

- **Brief → 成片**：腳本、動畫、配樂、剪輯、匯出檢查一條龍交給 Agent。
- **可編輯原始碼**：影片同時交付程式碼，改一個變數即可重算。
- **導演知識參考檔**：launch 方向、字體與動態、八種合成特效、配樂試聽室、節奏審查等 references，回答「什麼先動？」「哪裡拖節奏？」這類創作問題。
- **節奏分析工具**：`tempo.py` 分析粗剪片段的安靜段與密集段，協助決定是否剪掉停頓。
- **特效預覽**：`fx_preview.py` 產出 contact sheet 與無聲測試片。
- **參考比對**：可指定參考影片的某段，比較時間與動態，同時產出原創素材。
- **評測腳本**：`evals/studio.py` 測試合成器、字體、音訊比對、編碼與匯出審查。

## 怎麼用

### 安裝 Skill

```bash
# 獨立 skill
npx skills add Leonxlnx/cinetic --skill cinetic-studio

# Codex CLI plugin
codex plugin marketplace add Leonxlnx/cinetic
codex plugin add cinetic@cinetic
```

Claude Code 內則依序輸入 `/plugin marketplace add Leonxlnx/cinetic` 與 `/plugin install cinetic@cinetic`。

### 本地算繪依賴

```bash
python -m pip install numpy scipy skia-python uharfbuzz opencv-python-headless
python skills/cinetic-studio/scripts/fx_preview.py --sheet out/FX.png --movie out/FX.mp4
python skills/cinetic-studio/scripts/tempo.py out/FX.mp4 --out out/pace.json --tail 1
```

### Brief 範例

```text
Use $cinetic-studio to make a 20-second feature film for our translator.
Deliver the movie with music, sound effects, credits and editable source.
```

### 使用界線

- Studio 音效庫連結的錄音各有授權，成片需自行附上必要的 credits。
- 發表影片本身與第三方素材不屬於 MIT 授權的 skill 套件。

## 跟其他方案的關係

| 方案 | 做法 | 輸出 | 適合 |
|---|---|---|---|
| Cinetic | Skill 引導 Agent 以程式碼做動態設計 | 影片＋可改原始碼 | 產品發表片、功能 demo、解說動畫 |
| [[heygen-com-hyperframes\|HyperFrames]] | HTML／CSS 寫影片，Agent 生成 | 影片＋HTML 原始碼 | 網頁技術棧的影片製作 |
| [[calesthio-OpenMontage\|OpenMontage]] | 多管線 Agentic 影片平台 | 完整影片專案 | 大量素材的長片製作 |
| [[browser-use-video-use\|video-use]] | Agent 剪輯既有素材 | 剪好的影片 | 素材剪輯而非動畫創作 |
| 擴散影片模型（LTX-2、Sana） | 文字／圖片生成像素 | 影片檔 | 寫實鏡頭，難以精準修改 |

Cinetic 屬於「程式化影片」陣營：比擴散模型可控、可重現，但需要算繪環境與一定的設計判斷。和 HyperFrames 相比，Cinetic 把重心放在導演與剪輯的創作決策（節奏、轉場、配樂），而非渲染技術本身。

## 相關概念

← [[AI-Skills]] · [[AI-video-generation]] · [[Coding-Agent-CLI]] · [[heygen-com-hyperframes]] · [[calesthio-OpenMontage]] · [[0x0funky-agent-sprite-forge]] · [[shinyobjectz-raea]]

## 來源

- [GitHub](https://github.com/Leonxlnx/cinetic)
- [Studio 使用指南](https://github.com/Leonxlnx/cinetic/blob/main/docs/studio.md)
- [cinetic-studio SKILL.md](https://github.com/Leonxlnx/cinetic/blob/main/skills/cinetic-studio/SKILL.md)
- [v3.0.0 Release](https://github.com/Leonxlnx/cinetic/releases/tag/v3.0.0)
- 原始快照：`raw/2026-12-19-Leonxlnx-cinetic.md`

---

| 欄位 | 內容 |
|---|---|
| GitHub | https://github.com/Leonxlnx/cinetic |
| Stars | 4,026（2026-12-19 快照） |
| License | MIT |
| Language | TypeScript |
| 收錄日期 | 2026-12-19 |
