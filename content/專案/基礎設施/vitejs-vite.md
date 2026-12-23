---
title: Vite
slug: vitejs-vite
created: '2026-12-23'
updated: '2026-12-23'
stars: 84785
language: TypeScript
topics:
- frontend-design
- build-tool
- dev-server
- hmr
---

# Vite

> ⭐84.8k · 新世代前端建置工具：開發時用原生 ES Modules 秒開 dev server 與極速 HMR，正式建置改用 Rust 寫的 Rolldown 打包；React、Vue、Svelte 等框架的預設起手式，也是大多數 AI 產生前端專案的底座。非 LLM 專案。

## 快速導航

- 🎨 [[frontend-design]] — AI 生成的前端專案幾乎都以 Vite 建置與預覽
- ⚛️ [[react-react\|React]] · [[sveltejs-svelte\|Svelte]] — `create-vite` 官方範本支援的主要框架
- 🥟 [[oven-sh-bun\|Bun]] — 另一條「一體化 JS 工具鏈」路線的對照

## 是什麼

Vite（法文「快」，唸作 /viːt/）由 Vue 作者尤雨溪於 2020 年發起，MIT 授權，現由 VoidZero 團隊與社群維護，最新版本 v8.4.5（2026-12-21）。它要解決的是傳統打包工具（如 webpack）在專案變大後「dev server 啟動要等、改一行要重編很久」的痛點。

Vite 由兩大部分組成：一是**開發伺服器**，直接以瀏覽器原生 ES Modules 提供原始碼、只在請求時才轉譯單一檔案，並提供極快的 Hot Module Replacement；二是**建置指令**，以 [Rolldown](https://rolldown.rs)（Rust 實作、相容 Rollup API）打包出最佳化的正式靜態資源。外加型別完整的 Plugin API 與 JavaScript API，讓框架與工具能在上面擴充。

在 AI 開發情境中，Vite 幾乎是「預設前端底座」：Coding Agent 被要求做一個網頁或 dashboard 時，常以 `npm create vite@latest` 起手；許多 AI 產品原型（Open Design、各類 Artifact 預覽）背後也是 Vite dev server。Agent 改檔→HMR 立即反映的回饋迴圈，正好適合 AI 迭代 UI。

## 核心特色

- **💡 即時啟動 dev server**：不需預先打包整個專案，依賴用 esbuild／Rolldown 預建，原始碼按需轉譯。
- **⚡ 極速 HMR**：模組級熱替換，專案再大也維持近乎即時的更新速度。
- **🛠 豐富內建功能**：TypeScript、JSX、CSS Modules、PostCSS、靜態資源、環境變數、Web Worker 開箱即用。
- **📦 Rolldown 正式建置**：Rust 打包器輸出 tree-shaking、code splitting 後的最佳化資源。
- **🔩 通用 Plugin 介面**：相容 Rollup 外掛生態，React、Vue、Svelte、Solid 等官方／社群外掛齊全。
- **🔑 完整型別 API**：Plugin API 與 JavaScript API 都有完整型別，方便框架（如 SvelteKit、Nuxt、Astro）建於其上。
- **官方套件**：`vite`、`create-vite` 腳手架、`@vitejs/plugin-legacy`（舊瀏覽器支援）。

## 怎麼用

```bash
# 建立新專案（互動式選擇框架與 TS/JS）
npm create vite@latest my-app
cd my-app
npm install

# 開發模式（dev server + HMR）
npm run dev

# 正式建置與本機預覽
npm run build
npm run preview

# 直接指定範本，例如 React + TypeScript
npm create vite@latest my-app -- --template react-ts
```

`vite.config.ts` 範例：

```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  server: { port: 5173 },
})
```

## 跟其他方案的關係

| 方案 | Stars | 類型 | 開發伺服器 | 正式打包 | 特點 |
|------|-------|------|------------|----------|------|
| **Vite** | ⭐84.8k | 前端建置工具 | 原生 ESM＋HMR | Rolldown（Rust） | 框架中立、外掛生態最大 |
| [[oven-sh-bun\|Bun]] | ⭐94.2k | JS 執行環境＋工具鏈 | 內建 | 內建 bundler | 執行、套件管理、測試一體化 |
| [[vercel-next.js\|Next.js]] | ⭐140.7k | React 全端框架 | Turbopack | Turbopack／SWC | 綁 React、含 SSR／路由 |
| [[sveltejs-svelte\|Svelte]] | ⭐89.0k | 編譯式 UI 框架 | 透過 Vite | 透過 Vite | SvelteKit 建於 Vite 之上 |
| webpack | — | 傳統打包器 | 需先打包 | JS 實作 | 生態成熟但較慢 |

簡單說：Vite 是「框架之下、執行環境之上」的那一層；Next.js 這類全端框架自帶建置鏈，Bun 則想把執行環境與工具鏈全吃下。做 AI 工具的前端原型或 Agent 控制台時，Vite＋React／Svelte 仍是最輕、最好被 AI 理解的組合。

## 相關概念

← [[frontend-design]] · [[react-react]] · [[sveltejs-svelte]] · [[oven-sh-bun]] · [[vercel-next.js]] · [[twbs-bootstrap]]

## 來源

- GitHub: <https://github.com/vitejs/vite>
- 官方文件：<https://vite.dev>
- 原始 README: `raw/2026-12-23-vitejs-vite.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | [vitejs/vite](https://github.com/vitejs/vite) |
| Stars | ⭐84,785（2026-12-23 快照） |
| License | MIT |
| Language | TypeScript |
| 版本 | v8.4.5（2026-12-21 release） |
| 收錄日期 | 2026-12-23 |
