---
title: Ladybird
slug: LadybirdBrowser-ladybird
created: '2027-01-02'
updated: '2027-01-02'
stars: 73625
language: Rust
topics:
- browser
- browser-engine
- web-standards
---

# Ladybird

> ⭐73.6k · 真正獨立的網頁瀏覽器：不基於 Chromium／WebKit／Gecko，自己從 Web 標準實作排版引擎 LibWeb、JS 引擎 LibJS、Wasm、TLS、HTTP；多程序沙箱架構，目前 alpha，已提供 Linux／macOS／Windows 下載，BSD-2-Clause。非 LLM。

## 快速導航

- 🖥 [[computer-use-agent\|Computer Use Agent]] — 瀏覽器是 Agent 最大的操作介面，引擎多樣性影響自動化生態
- 🕷 [[網頁爬蟲\|網頁爬蟲]] — 新引擎代表網站相容性與反爬指紋的新變數
- 🔒 [[privacy\|隱私]] — 非營利、無廣告商業模式的瀏覽器
- 💸 [[open-source-business\|開源商業模式]] — 靠捐款與贊助、不收搜尋引擎分潤

## 是什麼

Ladybird 是由 Andreas Kling 發起、從 SerenityOS 專案獨立出來的瀏覽器，現由非營利的 Ladybird Browser Initiative 開發。它的核心主張是「真正獨立」：今天幾乎所有瀏覽器都建立在 Google 的 Blink（Chromium）、Apple 的 WebKit 或 Mozilla 的 Gecko 之上，而 Ladybird 是直接照著 Web 標準規格從零實作一個新引擎。

架構上採多程序設計：一個主 UI 程序、每個網站獨立的 WebContent 渲染程序（各自沙箱隔離），網路連線、圖片解碼、合成與媒體播放也都放到獨立輔助程序，降低惡意內容的衝擊面。核心程式庫大多繼承自 SerenityOS：LibWeb（排版渲染）、LibJS（JavaScript）、LibWasm、LibCrypto／LibTLS、LibHTTP、LibGfx、LibUnicode、LibMedia、LibCore、LibIPC。GitHub 目前主要語言標示為 Rust，代表新程式碼持續往記憶體安全語言遷移。

它現在是 alpha 軟體：官方直說有些網站會壞、偶爾會當機，可在瀏覽器內回報壞掉的網站、當機後自行決定是否送出報告。2027-01-02 仍有新版 2026.53.2 發布，開發非常活躍。

## 核心特色

- **獨立引擎**：不共用 Blink／WebKit／Gecko 任何程式碼，為 Web 生態帶來第四個實作，有助標準健康。
- **多程序沙箱**：每個站台獨立渲染程序；網路與圖片解碼在程序外、分站台執行，對惡意內容更耐打。
- **全自製技術棧**：HTML／CSS 排版、JS 引擎、Wasm、TLS、HTTP/1.1、2D 圖形、Unicode、音視訊全部自己寫。
- **跨平台 alpha 可下載**：Linux、macOS、Windows，以及多數 *nix。
- **非營利、無商業綁定**：不靠搜尋引擎分潤或廣告，資金來自捐款與贊助。
- **開放開發**：Discord 協作、清楚的 issue 政策與貢獻指南，文件在 `Documentation/`。

## 怎麼用

### 直接下載

- 到 <https://ladybird.org/download/> 下載 Linux／macOS／Windows alpha 版。

### 自行建置（概要，細節見 BuildInstructionsLadybird.md）

```bash
git clone https://github.com/LadybirdBrowser/ladybird.git
cd ladybird
./Meta/ladybird.py run
```

### 對 Agent／爬蟲使用者的意義

- 目前 Agent 與自動化工具（Playwright、CDP、browser-use）幾乎都綁 Chromium；Ladybird 尚非自動化目標，但長期可能成為新的測試與指紋變數。
- 可用來測試自家網站對「純照標準實作」的相容性。

### 使用界線

- alpha 階段，不適合當日常主力瀏覽器或處理敏感帳號。
- 沒有 Chrome 擴充套件生態。

## 跟其他方案的關係

| 方案 | Stars | 引擎 | 定位 | 強項 | 授權 |
|------|-------|------|------|------|------|
| **Ladybird** | ⭐73.6k | 自製 LibWeb／LibJS | 獨立日常瀏覽器（alpha） | 引擎多樣性、非營利 | BSD-2-Clause |
| [[lightpanda-io-browser\|Lightpanda]] | ⭐34.9k | 自製（Zig） | Agent 專用無頭瀏覽器 | 極輕量、CDP、MCP | 見原頁 |
| [[CloakHQ-CloakBrowser\|CloakBrowser]] | — | Chromium 修改 | 反偵測瀏覽器 | 指紋偽裝 | 見原頁 |
| [[yushui2022-Moltskin-Browser\|Moltskin Browser]] | ⭐1.2k | Chromium 159＋patch | 反偵測指紋瀏覽器＋MCP | 多視窗指紋隔離 | MIT |
| Chromium／Firefox | — | Blink／Gecko | 主流瀏覽器 | 相容性、擴充生態 | BSD／MPL |

Lightpanda 與 Ladybird 都是「不套 Chromium 的自製引擎」，但方向相反：Lightpanda 為 Agent 砍掉渲染求速度，Ladybird 要做給人用的完整瀏覽器。

## 相關概念

← [[computer-use-agent]] · [[網頁爬蟲]] · [[privacy]] · [[open-source-business]] · [[lightpanda-io-browser]] · [[CloakHQ-CloakBrowser]]

## 來源

- GitHub: <https://github.com/LadybirdBrowser/ladybird>
- 官網：<https://ladybird.org>
- 原始 README: `raw/2027-01-02-LadybirdBrowser-ladybird.md`
- Metadata: `raw/2027-01-02-LadybirdBrowser-ladybird.metadata.json`

---

| 項目 | 值 |
|------|-----|
| GitHub | [LadybirdBrowser/ladybird](https://github.com/LadybirdBrowser/ladybird) |
| Stars | ⭐73,625（2027-01-02 快照） |
| License | BSD-2-Clause |
| Language | Rust |
| 最新版本 | 2026.53.2（2027-01-02） |
| 收錄日期 | 2027-01-02 |
