---
title: Bootstrap
slug: twbs-bootstrap
created: '2026-12-23'
updated: '2026-12-23'
stars: 175397
language: JavaScript
topics:
- frontend-design
- css-framework
- responsive-design
- sass
---

# Bootstrap

> ⭐175.4k · 全球最普及的 HTML／CSS／JS 前端框架：12 欄 grid、現成元件與 utilities，讓響應式、行動優先網頁快速成形；預設分支正在開發 Bootstrap 6（v6.0.0-alpha.2），v5.3.9 仍是穩定版。非 LLM 專案。

## 快速導航

- 🎨 [[frontend-design]] — AI 產生網頁 UI 時最常被套用的元件與排版慣例
- 🌬 [[tailwindlabs-tailwindcss\|Tailwind CSS]] — Utility-first 路線的主要對照
- ⚛️ [[react-react\|React]] — Bootstrap 可單獨使用，也常與 React 元件庫搭配

## 是什麼

Bootstrap 由 Twitter 的 Mark Otto 與 Jacob Thornton 於 2011 年開源，MIT 授權，是 GitHub 上星數最高的前端框架之一。它提供一套預先設計好的 CSS 樣式（grid 版面、排版、表單、按鈕）、JavaScript 互動元件（modal、dropdown、tooltip、carousel 等）與 utility class，讓不擅長設計的開發者也能快速做出一致、可響應各種螢幕尺寸的網頁。

專案目前的預設分支在開發 **Bootstrap 6**（npm `bootstrap@6.0.0-alpha.2`），v5 系列（最新 v5.3.9，2026-11）移到 `v5-dev` 分支維護。v6 的 JS bundle 內含 Floating UI 與 Vanilla Calendar Pro，所有 CSS 透過邏輯屬性同時支援 LTR／RTL（在 `<html>` 設 `dir="rtl"` 即可），文件改用 Astro 建置、Pagefind 提供搜尋。

收錄理由：它不是 AI 工具，但在 AI 時代仍有重要角色——大量 LLM 生成的網頁、後台、原型都會直接產出 Bootstrap class；當你請 Coding Agent「做一個簡單的管理介面」，Bootstrap 是最省 token、最不容易出錯的選項之一。理解它的元件與 grid 慣例，有助於審查與修改 AI 產生的前端程式碼。

## 核心特色

- **12 欄響應式 Grid**：`container`／`row`／`col-md-6` 等 class 定義不同斷點的版面，行動優先。
- **大量現成元件**：導覽列、卡片、表單、按鈕群組、modal、toast、offcanvas、accordion 等，HTML 加 class 即可用。
- **Utility classes**：間距、顏色、flex、顯示等輔助 class，減少自寫 CSS；另提供 `bootstrap-grid`、`bootstrap-reboot`、`bootstrap-utilities` 分包。
- **Sass 原始碼可客製**：透過變數、maps、mixins 調整主題色、斷點與元件，只編譯需要的部分。
- **RTL 與無障礙**：邏輯屬性原生支援右至左語系，元件遵循 ARIA 慣例。
- **多種發佈管道**：npm、yarn、Bun、Composer、NuGet、CDN 皆可安裝，並附 source map。

## 怎麼用

```bash
# npm 安裝（v6 alpha）
npm install bootstrap@6.0.0-alpha.2

# 或安裝穩定的 v5
npm install bootstrap@5.3.9

# 其他套件管理器
yarn add bootstrap@6.0.0-alpha.2
bun add bootstrap@6.0.0-alpha.2
composer require twbs/bootstrap:6.0.0-alpha.2
```

在專案中引用：

```js
// 引入 CSS 與（含 Floating UI 的）JS bundle
import 'bootstrap/dist/css/bootstrap.min.css'
import 'bootstrap/dist/js/bootstrap.bundle.min.js'
```

本機跑官方文件：`npm install` → `npm run test`（重建 dist 與文件資源）→ `npm run docs-serve`，打開 <http://localhost:9001>。

## 跟其他方案的關係

| 方案 | Stars | 類型 | 樣式方式 | 互動元件 | 適合場景 |
|------|-------|------|----------|----------|----------|
| **Bootstrap** | ⭐175.4k | 元件式 CSS 框架 | 預設計元件＋utilities | ✅ 內建 JS | 後台、原型、快速上線 |
| [[tailwindlabs-tailwindcss\|Tailwind CSS]] | ⭐98.5k | Utility-first CSS | 原子 class 組合 | ❌ 需另配 | 客製設計、AI 生成 UI 主流 |
| [[meta-astryx\|Astryx]] | ⭐14.5k | React 設計系統 | 主題＋元件 | ✅ React 元件 | React 19+ 產品、Agent-friendly |
| [[jquery-jquery\|jQuery]] | ⭐60.0k | DOM 函式庫 | — | 自寫 | Bootstrap 4 以前的 JS 依賴 |
| [[react-react\|React]] | ⭐252.3k | UI 函式庫 | 不含樣式 | 元件模型 | 可搭配 Bootstrap 或 Tailwind |

簡單說：Bootstrap 是「給你一套現成長相」，Tailwind 是「給你積木自己拼」。目前 AI 設計類 Skill（如 [[frontend-design]] 收錄的各家）多以 Tailwind 為預設，但對追求穩定、少客製的內部工具，Bootstrap 仍是最快的選擇。

## 相關概念

← [[frontend-design]] · [[tailwindlabs-tailwindcss]] · [[react-react]] · [[vitejs-vite]]

## 來源

- GitHub: <https://github.com/twbs/bootstrap>
- 官方文件：<https://getbootstrap.com/docs/6.0/>
- 原始 README: `raw/2026-12-23-twbs-bootstrap.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | [twbs/bootstrap](https://github.com/twbs/bootstrap) |
| Stars | ⭐175,397（2026-12-23 快照） |
| License | MIT |
| Language | JavaScript（＋ Sass） |
| 版本 | v5.3.9 穩定（2026-11-11）；v6.0.0-alpha.2 開發中 |
| 收錄日期 | 2026-12-23 |
