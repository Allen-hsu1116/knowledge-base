---
title: React Bits
slug: DavidHDev-react-bits
created: '2027-01-02'
updated: '2027-01-02'
stars: 56709
language: JavaScript
topics:
- react
- ui-components
- animations
- shadcn
- mcp
---

# React Bits

> ⭐56.7k · 最大的開源 React／Next.js 動畫元件庫：220+ 個文字動畫、互動、卡片、微互動與 shader 背景，每個都有 JS／TS × CSS／Tailwind 四種版本；透過 shadcn registry＋shadcn MCP 讓 Claude Code、Cursor、Codex 直接找元件安裝；MIT + Commons Clause。

## 快速導航

- 🎨 [[frontend-design\|前端設計]] — Agent 做出「有質感」網頁的現成動畫素材
- 🔌 [[MCP]] — 透過 shadcn MCP server 讓 Coding Agent 搜尋、預覽、安裝元件
- 🛠 [[AI-Skills\|AI Skills]] — Pro 版 Agent Kit 含設計 skills 與頁面 prompts
- ⚛️ [[react-react\|React]] — 底層框架

## 是什麼

React Bits 是 David Haz 維護的 React 動畫元件集合，定位是「讓網站被記住的動畫元件」。它不是 npm 套件式的 UI kit，而是 shadcn 風格的「複製原始碼進專案」：每個元件都有線上 demo 與參數控制面板，調好之後把程式碼拿走，完全可改。

元件分五大類：Text Animations（33，Split text、打字機、滾動揭示）、Animations（39，游標特效、hover、邊框與圖片效果）、Components（48，卡片、導覽、輪播、圖庫）、Micro（34，按鈕、開關、指示器）、Backgrounds（67，漸層、粒子、網格、shader 背景如 Liquid Chrome、Light Tunnel）。每個元件有 JavaScript／TypeScript × 純 CSS／Tailwind 四種口味。

它近期明確把「**Built for humans and AI agents**」當定位：元件透過 shadcn registry 提供，接上 shadcn MCP 後 Coding Agent 就能依需求搜尋並安裝。這解決了 Agent 生成前端「通用、平淡、一眼 AI 味」的問題——與其讓 LLM 從零寫 WebGL shader，不如讓它挑一個成熟的元件。

## 核心特色

- **220+ 免費動畫元件**：涵蓋文字、互動、版面元件、微互動與 67 種全區背景，皆附即時 demo 與可調參數。
- **四種口味**：JS／TS × CSS／Tailwind，以安裝名稱後綴選擇（如 `SplitText-TS-TW`）。
- **shadcn／jsrepo 安裝**：一行 CLI 把原始碼加入專案，不鎖版本、可自由改。
- **Agent 友善**：在 `components.json` 加 `@react-bits` registry，`npx shadcn@latest mcp init --client claude` 後 Agent 可自動找元件。
- **五個創意工具**：Background Studio（背景調參、匯出 MP4／WebM）、Center Stage（截圖變產品展示圖）、Shape Magic（Logo 3D 材質）、Texture Lab（160 種風格濾鏡）、Sound Lab（200 種介面音效）。
- **Pro 付費版**：更多元件、行銷區塊、App UI、Next.js／Astro 模板，以及專屬 MCP 與 Agent Kit（設計 skills、頁面 prompts、recipes）。

## 怎麼用

### 用 shadcn CLI 加元件

```bash
npx shadcn@latest add @react-bits/SplitText-TS-TW
# 或用 jsrepo
npx jsrepo@latest add https://reactbits.dev/r/SplitText-TS-TW
```

### 接給 Coding Agent

```json
{
  "registries": {
    "@react-bits": "https://reactbits.dev/r/{name}.json"
  }
}
```

```bash
npx shadcn@latest mcp init --client claude
# 然後對 Claude Code 說：「首頁 hero 加一個 React Bits 的 Light Tunnel 背景和 SplitText 標題」
```

### 使用界線

- **授權是 MIT + Commons Clause**：可用在任何商業網站／App，但不能販售、再授權或重新散布元件本身（含打包、移植版），工具也不能做成類似的託管服務；匯出的素材不能單獨當素材包販售。
- 重度 shader／WebGL 背景在低階手機上耗電，正式上線要測效能並提供 reduced-motion。

## 跟其他方案的關係

| 方案 | Stars | 類型 | Agent 整合 | 強項 | 授權 |
|------|-------|------|------------|------|------|
| **React Bits** | ⭐56.7k | 動畫元件庫（複製原始碼） | shadcn MCP＋registry | 220+ 動畫、shader 背景、創意工具 | MIT + Commons Clause |
| shadcn/ui | — | 基礎 UI 元件 registry | shadcn MCP | 設計系統基礎、生態最大 | MIT |
| [[thesysdev-openui\|OpenUI]] | ⭐17.2k | Generative UI 標準 | LLM 串流渲染 | 模型直接產生 UI | 見原頁 |
| [[nextlevelbuilder-ui-ux-pro-max-skill\|UI UX Pro Max Skill]] | — | 設計 Skill | Agent Skill | 設計規則與風格庫 | 見原頁 |
| [[gsap-ai-skills\|GSAP AI Skills]] | — | 動畫 Skill | Agent Skill | 時間軸動畫 | 見原頁 |

shadcn/ui 給「骨架」，React Bits 給「讓人記住的動態細節」，設計 Skill 則告訴 Agent 何時該用哪一種；三者一起用，Agent 產出的前端才不會一眼 AI 味。

## 相關概念

← [[frontend-design]] · [[MCP]] · [[AI-Skills]] · [[react-react]] · [[thesysdev-openui]] · [[gsap-ai-skills]]

## 來源

- GitHub: <https://github.com/DavidHDev/react-bits>
- 官網：<https://reactbits.dev>
- 原始 README: `raw/2027-01-02-DavidHDev-react-bits.md`
- Metadata: `raw/2027-01-02-DavidHDev-react-bits.metadata.json`

---

| 項目 | 值 |
|------|-----|
| GitHub | [DavidHDev/react-bits](https://github.com/DavidHDev/react-bits) |
| Stars | ⭐56,709（2027-01-02 快照） |
| License | MIT + Commons Clause |
| Language | JavaScript |
| 收錄日期 | 2027-01-02 |
