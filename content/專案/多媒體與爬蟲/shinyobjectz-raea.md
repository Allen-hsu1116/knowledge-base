---
title: raea
slug: shinyobjectz-raea
created: 2026-12-30
updated: 2026-12-30
stars: 7802
language: TypeScript
topics:
  - ai-video
  - motion-graphics
  - agent-skills
  - claude-code
  - game-engine
  - bevy
  - rust
  - react
---

# raea

> ⭐7.8k · Render Anything Engine：叫你的 AI 寫 React／TypeScript，就能在自己的 GPU 上渲染出影片、動態圖像、3D 場景和遊戲；Rust＋Bevy 引擎，內建 Agent Skills 與 Claude Code plugin，讓 Agent 自己渲一格、看一眼、再修。

## 快速導航

- 🎮 [[ai-game-development|AI 遊戲開發]] — 遊戲開發資源總覽
- 🎬 [[AI-video-generation]] — 影片生成的整體地圖
- 🛠 [[AI-Skills]] — raea 以 skill 教 Agent 寫 composition
- 🤖 [[Coding-Agent-CLI]] — Claude Code／Codex 等 Agent 是主要使用者
- 🎞 [[heygen-com-hyperframes]] — 同為「Agent 寫程式碼 → 渲染影片」路線
- 🎥 [[calesthio-OpenMontage]] — Agentic 影片製作管線

## 是什麼

raea（Render Anything Engine, for Anyone）是 Shane Murphy 開發的「給 AI 用的渲染引擎」。核心想法是：AI 最會寫的就是 React 和 TypeScript，那就讓影片、動態圖像、3D 和遊戲都用這種程式碼來描述。一個 composition 就是一個「給定時間點畫出一格」的 React 元件（API 長得很像 Remotion：`useCurrentFrame`、`interpolate`、`AbsoluteFill`、`Composition`），但底層不是瀏覽器截圖，而是用 Rust＋[Bevy](https://bevyengine.org) 0.20 直接在本機 GPU 合成，並盡量用硬體編碼；官方說在 Apple Silicon 上 90 格約 1 秒渲完。

同一份檔案可以有多種用途：`raea render` 輸出 MP4、`raea play` 當成遊戲即時玩、`--frame 45 -o frame.png` 只渲一格給 Agent 看、`raea check` 檢查品質門檻（文字被裁、對比太低、超出安全區、畫面凍結、音量問題）。因為畫出來的東西都保留成可查詢的資料，Agent 可以「渲染 → 看 → 修」自己跑循環，不需要人一直在旁邊盯。

除了引擎（免費、免帳號），還有一個桌面 App：左邊專案列、中間聊天，你用 Claude、ChatGPT、Kimi 或本地模型下指令，產出會進專案 feed，你可以拖時間軸、標註後丟回給 Agent；也有類 CapCut 的手動時間軸、可走進去留言的 3D 場景、Mac 上的本機素材索引（含 Apple Photos）、Review 分頁。收錄原因：GitHub Trending，且是少數把「Agent-first 影片／3D／遊戲」做成原生 GPU 引擎、而非 headless 瀏覽器方案的專案。授權是 FSL-1.1-ALv2（不能做競品，每版兩年後轉 Apache-2.0），不是傳統 OSI 開源。

## 核心特色

- **React／TypeScript 當內容語言**：composition 就是 React 元件，支援 layout、文字、Tailwind、SVG、動畫；three.js 可用 `<R3F>` 或 `<Three program>` 原樣跑。
- **Rust＋Bevy 原生 GPU 渲染**：內嵌 V8 跑 JS、React/HTML 畫在 Bevy 上，WGSL kernel、硬體編碼（VideoToolbox 等），跨 macOS（Apple Silicon）／Linux／Windows（DX12 或 Vulkan）。
- **一份程式碼多種輸出**：影片（`render`）、即時遊戲（`play`、`export-game` 匯出獨立程式）、單格截圖、3D 場景（glTF、Gaussian splats、Bevy plugins）。
- **Agent 自我檢查**：`raea check` 自動抓裁字、低對比、不安全區域、凍結畫面和響度問題；Claude plugin 會在回合結束時用 `raea check` 檢驗 brief 目標。
- **素材剪輯與聲音**：`raea cut` 依台詞內容剪片；統一 mixer 同時服務即時與離線渲染，本地模型生成擬音與樂器音（`raea make sao`、`raea make tokensynth`）。
- **Agent 生態整合**：安裝時自動把 skill 放進 `~/.claude/skills`，`raea skills install --agent NAME` 裝到其他 Agent；`raea guide` 提供 pitch、explainer、遊戲、動態、音樂、排版等 craft 指南。
- **隱私預設**：不送遙測、崩潰報告或更新檢查；`RAEA_OFFLINE=1` 拒絕所有網路請求；`raea bug` 回報前會去除路徑、email、金鑰。

## 怎麼用

### 安裝（macOS／Linux）

```bash
curl -fsSL https://raea.io/install | sh
```

安裝到 `~/.raea`、連結到 `~/.local/bin`，並把 skill 放進 `~/.claude/skills`。Windows 10/11 用 PowerShell：`irm https://raea.io/install.ps1 | iex`。Claude Code 也可直接裝 plugin：`/plugin install raea --marketplace shinyobjectz/raea`。

### Hello composition

```tsx
import { AbsoluteFill, Composition, interpolate, registerRoot, useCurrentFrame } from "raea";

function Hello() {
  const f = useCurrentFrame();
  return <AbsoluteFill style={{ background: "#000", color: "#fff", fontSize: 120, opacity: interpolate(f, [0, 20], [0, 1]) }}>Hello</AbsoluteFill>;
}

registerRoot(() => <Composition id="hello" component={Hello} width={1920} height={1080} fps={30} durationInFrames={90} />);
```

```bash
raea render hello.tsx -o hello.mp4          # 輸出影片
raea render hello.tsx -o frame.png --frame 45  # 單格給 Agent 看
raea play hello.tsx                         # 當遊戲即時跑
raea check hello.mp4                        # 品質檢查
raea init                                   # 開新專案
```

> 本頁指令依官方 README 整理，收錄時未在本機實際執行。官方註明 App 仍不穩定（尤其 Linux／Windows），版本快速迭代。

## 跟其他方案的關係

| 方案 | 內容描述方式 | 渲染方式 | 定位 |
|------|------------|---------|------|
| **raea** | React／TypeScript（類 Remotion API） | Rust＋Bevy 原生 GPU、硬體編碼 | 影片＋3D＋遊戲的 Agent-first 引擎＋桌面 App |
| [[heygen-com-hyperframes\|Hyperframes]] | HTML composition | 瀏覽器渲染管線 | Agent 寫 HTML 生成影片 |
| Remotion | React | headless Chrome 逐格截圖 | 程式化影片框架（raea API 與之相近） |
| [[calesthio-OpenMontage\|OpenMontage]] | Agent Skills＋多管線 | 整合 Remotion 與多供應商生成模型 | Agentic 影片製作系統 |
| [[Leonxlnx-cinetic\|Cinetic]] | Coding Agent skill | 依賴外部工具鏈 | 動態設計發表影片 skill |
| [[browser-use-video-use\|video-use]] | Agent 操作既有素材 | FFmpeg 系後製 | 影片剪輯自動化 |

此比較為依各專案公開說明整理的編輯分析，非實測。raea 和擴散模型路線（見 [[AI-video-generation]]）不同：它不「生成像素」，而是讓 Agent 寫可重跑、可修改的程式碼，輸出可控且可檢查；跟 [[heygen-com-hyperframes\|Hyperframes]]、Remotion 同屬「影片即程式碼」，差別在原生 GPU 引擎與延伸到 3D／遊戲。

## 相關概念

← [[ai-game-development|AI 遊戲開發]] · [[AI-video-generation]] · [[AI-Skills]] · [[Coding-Agent-CLI]] · [[heygen-com-hyperframes]] · [[calesthio-OpenMontage]] · [[Leonxlnx-cinetic]]

## 來源

- GitHub: <https://github.com/shinyobjectz/raea>
- 官網：<https://raea.io>（文件 <https://raea.io/learn/>）
- 作品範例原始碼：<https://github.com/shinyobjectz/raea-films>
- 原始 README: `raw/2026-12-30-shinyobjectz-raea.md`
- Metadata: `raw/2026-12-30-shinyobjectz-raea.metadata.json`

---

| 項目 | 值 |
|------|-----|
| GitHub | [shinyobjectz/raea](https://github.com/shinyobjectz/raea) |
| Stars | ⭐7,802（2026-12-30 快照） |
| License | FSL-1.1-ALv2（兩年後轉 Apache-2.0） |
| Language | TypeScript（引擎為 Rust） |
| 最新版本 | v0.2.0（2026-12-13） |
| 平台 | macOS（Apple Silicon）／Linux x86_64／Windows x86_64 |
| 收錄日期 | 2026-12-30 |
