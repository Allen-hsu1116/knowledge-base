---
title: Moltskin Browser
slug: yushui2022-Moltskin-Browser
created: '2026-12-28'
updated: '2026-12-28'
stars: 1162
language: zh-TW
topics:
- privacy
- 網頁爬蟲
- computer-use-agent
- MCP
- AI-Skills
---

# Moltskin Browser

> ⭐1.2k · 開源、本地優先的反偵測指紋瀏覽器：Chromium 159 打 10 個 C++ patch，每個視窗一套獨立指紋／Cookie／代理，代理池與時區語系自動對齊；內建 71 個工具的 MCP Server、CLI 與 Skill，讓 Claude Code、Codex、Antigravity、Playwright 操作隔離 profile；MIT、永久免費。

## 快速導航

- 🕵️ [[privacy]] — 每個 profile 一致的硬體／OS 指紋、WebRTC 防洩漏、密鑰存 OS Keychain／DPAPI
- 🕷 [[網頁爬蟲]] — 反偵測瀏覽器是嚴格 bot 防護網站的進階爬蟲基礎設施
- 🖱 [[computer-use-agent]] — 給 Agent 用的 profile 隔離瀏覽器，經 CDP 接 Playwright／browser-use／Stagehand
- 🔌 [[MCP]] — `moltskin-mcp` 提供 71 個工具（profile、代理、頁面控制、Cookie、排程）
- 🧩 [[AI-Skills]] — 附 `SKILL.md`、`llms.txt` 與 AI Zero-GUI Quickstart，讓 Agent 自己安裝設定

## 是什麼

Moltskin 是 2026 年 10 月開源的「指紋瀏覽器」（anti-detect browser），對標 AdsPower、BitBrowser 這類商業多帳號瀏覽器。它以 Chromium `159.0.8154.113` 為核心，打上 10 個正交的 C++ patch（宣稱 40/40 原生能力探測通過），讓每個視窗擁有獨立的 profile 目錄與一致的 OS／GPU／螢幕／字型／Canvas／WebAudio 指紋，硬體參數採「不放回抽樣」避免多視窗撞同一組指紋，並防 WebRTC 洩漏真實 IP。

它有兩種用途：一是**視覺化多帳號營運**（電商、社群矩陣），提供代理池、批次工具、擴充自動掛載、本地加密密碼庫＋2FA TOTP 自動填入、多視窗同步器、AdsPower／BitBrowser 匯入與 Local API 相容橋接；二是**給 AI Agent 用的隔離瀏覽器**，提供 `moltskin-browser` CLI、`moltskin-mcp`、Python／Node SDK（`launch_browser()` 回傳 CDP URL），三行接上 Playwright、browser-use 或 Stagehand，並內建多供應商 API 切換與「敏感動作需人工核准」的 Side Agent。

整體是本地架構：FastAPI 常駐程式只聽 `127.0.0.1`（23 個模組化 APIRouter），SQLite WAL 存資料、OS Keychain／Windows DPAPI 加密機密，無雲端帳號、無遙測、無付費功能。授權聲明強調僅供隱私研究、多環境 QA 與合規自動化，本身不提供 VPN／代理服務也不含驗證碼破解工具；「Moltskin」名稱與 Logo 另受商標條款保護。

## 核心特色

- **C++ 核心層指紋隔離**：直接改 Chromium 原始碼而非 JS 注入，指紋在核心層就一致，比 playwright-stealth 類方案更難被偵測；同時保留一個 100% 原生的 Personal Browser。
- **智慧代理池與前置代理鏈**：可直接貼 SOCKS5／HTTP(S)、廠商 curl 指令、Clash／Mihomo `listeners:` YAML 或連接埠範圍；支援本地 Clash → 住宅 IP 的前置代理鏈（不需 TUN／系統代理）、動態換 IP URL、出口 IP 重複警告、時區與語系自動對齊。
- **零擴充原生翻譯**：網址列與右鍵整頁翻譯（取代或雙語對照），SQLite 本地快取，翻譯請求走該視窗綁定的代理，且不改 `navigator.language`。
- **71 個 MCP 工具**：Profile 與指紋（14）、代理與 GeoIP（8）、CDP 頁面控制（24）、憑證／社群／同步／書籤（12）、狀態／擴充／排程（13），含社群貼文排程與 `paste_as_human`。
- **Agent 友善安裝**：`moltskin-browser install-skills --with-mcp` 一次註冊 CLI＋Skill＋MCP 到 Antigravity／Claude／Codex／Cursor；README 提供可直接貼給 Agent 的安裝 prompt。
- **跨平台發佈**：macOS arm64（簽章＋公證）、Windows x64 安裝檔／免安裝版、Linux deb／tar.gz，附 SHA-256 校驗；另提供 159／158／156 多版 Chromium 核心。

## 怎麼用

```bash
# 從原始碼執行（亦可直接下載 Releases 的 dmg / exe / deb）
git clone https://github.com/yushui2022/Moltskin-Browser.git && cd Moltskin-Browser
uv venv .venv --python 3.12
uv pip install --python .venv/bin/python -r requirements.txt
uv pip install --python .venv/bin/python -e . --no-deps
.venv/bin/moltskin install                           # 下載並 SHA-256 驗證預建 Chromium 159 核心
.venv/bin/moltskin-browser install-skills --with-mcp # 註冊 CLI + Skill + MCP
.venv/bin/python chromium/open_panel.py              # 開 GUI；或 nohup .venv/bin/moltskin serve & 跑無頭常駐

# 接到 Claude Code
claude mcp add moltskin -- /path/to/Moltskin-Browser/.venv/bin/moltskin-mcp
```

```python
from moltskin import launch_browser

with launch_browser(profile="store-us-1", proxy="socks5://user:pass@host:port") as browser:
    print(browser.cdp_url)   # 交給 Playwright / browser-use / Stagehand 連線
```

使用要點：

- 反偵測瀏覽器本身合法，但多帳號、規避平台風控可能違反網站服務條款，使用前確認用途合規。
- 自我檢查可跑 `python3 scripts/verify_moltskin.py`；官方二進位檔只在 GitHub Releases 發佈，避免下載來路不明的「破解版／重打包版」。
- 讓 Agent 操作登入中的 profile 時，搭配 Side Agent 的人工核准閘門，避免誤發文或誤操作帳號。

## 跟其他方案的關係

| 方案 | Stars | 核心 | Patch 層級 | Agent 整合 | 授權 |
|------|-------|------|-----------|------------|------|
| **Moltskin** | ⭐1.2k | Chromium 159 | C++ 原始碼（10 patch） | MCP 71 工具、CLI、Skill、SDK | MIT |
| [[CloakHQ-CloakBrowser\|CloakBrowser]] | ⭐28.1k | Chromium | C++ 原始碼 | Playwright 原生 API | MIT |
| [[jo-inc-camofox-browser\|Camofox Browser]] | ⭐5.8k | Firefox（Camoufox） | C++ 原始碼 | 給 AI Agent 的 REST 介面 | — |
| [[obscura\|Obscura]] | ⭐11.1k | Rust 自製 | — | 隱私瀏覽器 | — |
| [[lightpanda-io-browser\|Lightpanda]] | ⭐34.9k | Zig 無頭引擎 | 無渲染 | CDP／MCP | AGPL |
| AdsPower／BitBrowser | — | Chromium | 商業閉源 | Local API | 商業付費 |

Moltskin 與 CloakBrowser 同屬「改 Chromium 原始碼」路線，差異在 Moltskin 多了完整的多帳號營運 GUI（代理池、批次、密碼庫、同步器）並相容 AdsPower／BitBrowser 的 Local API，等於開源免費的商業指紋瀏覽器替代品；與 Camofox 相比則是 Chromium vs Firefox 核心的選擇。對 Agent 而言，它和 [[browser-use-browser-use|Browser Use]]、[[vercel-labs-agent-browser|agent-browser]] 是上下游關係——Moltskin 提供隔離的瀏覽器環境，後者負責 Agent 的操作邏輯。

← [[privacy]] · [[網頁爬蟲]] · [[computer-use-agent]] · [[MCP]] · [[AI-Skills]] · [[CloakHQ-CloakBrowser]] · [[jo-inc-camofox-browser]]

## 來源

- GitHub: <https://github.com/yushui2022/Moltskin-Browser>
- 官網與教學：<https://moltskin.org/zh/>
- Release v1.0.20：<https://github.com/yushui2022/Moltskin-Browser/releases/tag/v1.0.20>
- 原始 README: `raw/2026-12-28-yushui2022-Moltskin-Browser.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | [yushui2022/Moltskin-Browser](https://github.com/yushui2022/Moltskin-Browser) |
| Stars | ⭐1,162（2026-12-28 快照） |
| License | MIT（名稱與 Logo 另受 TRADEMARK.md 規範） |
| Language | Python（FastAPI 常駐程式）＋ Chromium C++ patch |
| 版本 | v1.0.20（2026-12-27 release） |
| 收錄日期 | 2026-12-28 |
