---
title: GPUI
slug: zed-industries-gpui
created: 2026-12-11
updated: 2026-12-16
stars: 4542
language: Rust
topics:
  - rust
  - gui
  - gpu-acceleration
  - desktop
  - cross-platform
---

# GPUI

> ⭐4.5k · Zed 團隊的 GPU 加速 Rust UI 框架：直接走 Metal／DirectX／wgpu 畫到 120fps，Tailwind 風格樣式＋React 式宣告視圖，支撐 Zed 編輯器；非 LLM。

## 快速導航

- 🔗 [[zed-industries-zed]]
- 🔗 [[rust-lang-rust]]
- 🔗 [[Coding-Agent-CLI]]
- 🔗 [[vastsa-PI-Desktop]]
- 🔗 [[frontend-design]]

## 是什麼

GPUI 是 Zed 編輯器與 Delta 背後的 UI 框架，由 Zed Industries 從 Zed 主 repo 中獨立出來、以 Apache-2.0 開源。它可原生跑在 macOS、Windows、Linux，也能透過 WebAssembly 跑在瀏覽器，iOS 為實驗性支援。和 Electron、Tauri 這類「用網頁技術畫桌面 App」不同，GPUI 直接呼叫各平台的圖形 API 繪製每一幀，目標是 120fps 的流暢度。

設計上它混合 immediate mode 與 retained mode：視圖像 React 一樣從狀態建出元素樹，但沒有 Virtual DOM 和 hooks——你只要更新一個普通的 Rust struct、呼叫 `cx.notify()`，GPUI 就畫下一幀。版面用 Flexbox，間距、顏色、邊框、hover 狀態寫成 Rust 方法鏈，讀起來像 Tailwind class。

它本身不是 LLM 專案，收錄原因是它出現在 GitHub Trending，且是 Zed（重要的 AI 編輯器與 ACP 協議推動者）的底層。目前仍在 1.0 之前，會隨 Zed 與 Delta 演進而有破壞性 API 變更，也不保證最低支援 Rust 版本（追最新 stable）。

## 核心特色

- **GPU 直繪、高效能**：Metal、DirectX 11、wgpu、WebAssembly 各平台原生繪圖，目標 120fps。
- **熟悉的版面與樣式**：Flexbox 版面＋類 Tailwind 的方法鏈樣式（spacing、color、border、hover）。
- **宣告式視圖、顯式狀態**：無 Virtual DOM、無 hooks，改 struct＋`cx.notify()` 即重繪。
- **跨平台**：macOS、Windows、Linux、Web（Wasm），iOS 實驗中。
- **生產驗證**：每天支撐 Zed 與 Delta 的桌面與網頁版。
- **完整文件與範例**：entities、contexts、views／elements、actions、async、無障礙（AccessKit）、測試指南；範例涵蓋文字輸入、虛擬化清單、自訂 shader、選單。

## 怎麼用

### 跑官方範例

```bash
rustup update stable
git clone https://github.com/zed-industries/gpui.git
cd gpui
cargo run -p gpui --example hello_world
```

### 加入自己的專案

```bash
cargo add gpui
```

部分傳遞依賴的修正只在 Zed 的 fork 中，需要時要在你的應用根目錄 `Cargo.toml` 加 `[patch.crates-io]`（例如 Linux 的 `calloop`、EGL 驅動相容的 `khronos-egl`），詳見 README。

> 本頁指令依官方 README 與 crates.io 慣例整理，收錄時未在本機實際執行。入門請看 <https://gpui.rs/get-started>。

## 跟其他方案的關係

| 方案 | 語言 | 繪製方式 | 模式 | 定位 |
|------|------|----------|------|------|
| **GPUI** | Rust | GPU 直繪（Metal／DX11／wgpu） | 混合 immediate／retained | Zed 底層、高效能桌面＋Web |
| Tauri | Rust＋Web | 系統 WebView | DOM | 用網頁技術做輕量桌面 App |
| Electron | JS／TS | 內嵌 Chromium | DOM | 生態最大但較吃資源 |
| egui | Rust | GPU | immediate mode | 工具類、除錯 UI 常用 |
| iced | Rust | GPU（wgpu） | Elm 架構 | 純 Rust 宣告式 GUI |

此比較為依各框架公開定位整理的編輯分析，非效能實測。GPUI 最主要的使用者是 [[zed-industries-zed\|Zed 編輯器]]（⭐93.6k）；第三方應用如 [[danieldaeschle-rusty-teams\|Rusty Teams]] 也用它打造原生 Teams 客戶端。知識庫中的 [[vastsa-PI-Desktop\|PI-Desktop]] 等 Agent 桌面 App 多採 Electron／Tauri 路線，GPUI 則代表「原生 GPU 繪製」的另一條路。

← [[zed-industries-zed]] · [[rust-lang-rust]] · [[frontend-design]] · [[Coding-Agent-CLI]]

## 來源

- GitHub: <https://github.com/zed-industries/gpui>
- 官網與文件：<https://gpui.rs/>
- API 文件：<https://docs.rs/gpui>
- 原始 README: `raw/2026-12-11-zed-industries-gpui.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | [zed-industries/gpui](https://github.com/zed-industries/gpui) |
| Stars | ⭐4,542（2026-12-11 快照） |
| License | Apache-2.0 |
| Language | Rust |
| 狀態 | Pre-1.0（API 可能破壞性變更） |
| 收錄日期 | 2026-12-11 |
