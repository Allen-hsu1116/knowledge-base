---
title: Gemini DemoLab
slug: google-gemini-demolab
created: '2026-12-25'
updated: '2026-12-25'
stars: 9396
language: JavaScript
topics:
- AI-Skills
- frontend-design
- Coding-Agent-CLI
- deep-research
---

# Gemini DemoLab

> ⭐9.4k · Google Gemini 團隊用來做官方模型 demo 的 Agent Skills 庫：deep-research（平行子 Agent 深度研究）、gemini-frontend-design（前端設計）、nano-banana-parallax（4K 視差敘事網站）、research-visuals（研究圖表），可裝進 Claude Code、Codex、Cursor、Antigravity。

## 快速導航

- 🧩 [[AI-Skills]] — 標準 Agent Skills 格式，按需載入、不灌爆每次 prompt
- 🎨 [[frontend-design]] — `gemini-frontend-design` 專門調教 Gemini 4 的前端設計品味
- 💻 [[Coding-Agent-CLI]] — 支援 skills CLI、Context7、Claude Code／Codex plugin marketplace
- 🔷 [[google-gemini-gemini-skills\|Gemini Skills]] — 姊妹庫，偏 Gemini API／SDK 正確用法

## 是什麼

DemoLab 是 Google Gemini 團隊在 2026 年 10 月開源的 skills 集合，內容是他們實際「建立並重現 Gemini 模型 demo」所用的 skills、prompts 與腳本。和姊妹專案 [[google-gemini-gemini-skills\|Gemini Skills]]（教 Agent 用對最新 API）不同，DemoLab 偏向**創意、前端與實驗型**任務：怎麼做出漂亮的網站、怎麼做有引用來源的深度研究報告、怎麼產生研究用插圖。

它遵循 [agentskills.io](https://agentskills.io/) 的開放 Skills 格式：skill 平時只佔極少 context，任務需要時才載入完整的工藝知識、設計方向與流程指引。每個 skill 都附有 Google 自己的評測數字，這點在一般社群 skills 庫很少見，可以當作「skill 該怎麼驗證效果」的範例。

雖然是為 Gemini 4 與 Nano Banana 3 調教，但安裝方式涵蓋 Claude Code、OpenAI Codex、Cursor、Antigravity 等主流 Coding Agent；其中 `deep-research` 與 `gemini-frontend-design` 的方法論對其他模型也有參考價值，但影像相關 skill 依賴 Gemini 的影像模型。

## 核心特色

- **`deep-research`**：平行生成多個子 Agent 各自搜尋、驗證一手來源，再綜合成有引用的報告；數百次盲測中評審 >90% 偏好使用此 skill 的結果。
- **`gemini-frontend-design`**：針對 Gemini 4 的設計「怪癖」調校，涵蓋首屏格式、版面、配色、字體、客製圖像、文案與動態；使用者 67% 偏好它勝過不用 skill，75% 勝過熱門第三方前端 skill。
- **`nano-banana-parallax`**：用 Nano Banana 3 原生透明圖層＋Node.js／sharp RGBA 管線，做捲動驅動的 4K 多層 2.5D 視差敘事網站，並以 Playwright 做像素對比 QA 與 WCAG 對比檢查。
- **`research-visuals`**：`deep-research` 的搭檔，把驗證過的證據轉成精簡圖表、結構圖、硬體剖面、科學插圖與地圖（HTML／SVG＋Nano Banana 3）；40 主題盲測對上只用 Mermaid 的版本 78/80 勝出。
- **多管道安裝**：Vercel skills CLI、Context7 `ctx7`、AGY plugin、Claude Code／Codex plugin marketplace、Cursor `/add-plugin`。
- **附評測數據**：每個 skill 都說明測試方法與勝率，可借鏡來設計自己的 skill 評測。

## 怎麼用

```sh
# Vercel skills CLI：裝單一 skill（建議）
npx skills add google-gemini/demolab --skill deep-research
npx skills add google-gemini/demolab --skill gemini-frontend-design
npx skills add google-gemini/demolab --list          # 互動式瀏覽

# Context7 skills CLI
npx ctx7 skills install /google-gemini/demolab deep-research

# Claude Code（plugin marketplace）
/plugin marketplace add google-gemini/demolab
/plugin install demolab@demolab

# OpenAI Codex
codex plugin marketplace add https://github.com/google-gemini/demolab
codex plugin add demolab@demolab

# Antigravity
agy plugin install https://github.com/google-gemini/demolab
```

使用要點：

- 只需要某一個能力時，建議用 `--skill` 單裝，避免 skill 清單太長干擾 Agent 選擇。
- `nano-banana-parallax`、`research-visuals` 需要 Gemini 影像模型（Nano Banana 3）的 API 存取權。
- 非 Google 官方支援產品，也不在 Google 開源漏洞獎勵計畫範圍內。

## 跟其他方案的關係

| 方案 | Stars | 定位 | 代表 skill | 特點 |
|------|-------|------|-----------|------|
| **Gemini DemoLab** | ⭐9.4k | Google 官方創意／前端 skills | deep-research、frontend-design | 附盲測勝率、Gemini 4 調校 |
| [[google-gemini-gemini-skills\|Gemini Skills]] | ⭐6.0k | Google 官方 API／SDK skills | Interactions API、Live | 修正過期 API 寫法 |
| [[anthropics-skills\|Anthropic Skills]] | — | Anthropic 官方 skills | frontend-design、docx／pdf | Skills 格式的原點 |
| [[openai-skills\|OpenAI Skills]] | — | OpenAI 官方 skills | Codex 工作流 | Codex 生態 |
| [[Frontend-Design-Agent-Skills]] | — | 前端設計 skills 彙整 | 各家前端 skill | 社群比較 |
| [[jordan-gibbs-hyperresearch\|HyperResearch]] | — | 深度研究工具 | 多 Agent 研究 | 研究流程專用 |

簡單說：三大模型廠（Anthropic、OpenAI、Google）現在都有官方 skills 庫，Google 又細分成「教你用對 API」的 Gemini Skills 與「教你做出好 demo」的 DemoLab。對想寫研究報告或做前端的人，`deep-research`＋`research-visuals` 這組搭配最值得參考；它的「附盲測數字」做法也提醒我們：skill 寫完要能證明比不用好。

## 相關概念

← [[AI-Skills]] · [[frontend-design]] · [[Coding-Agent-CLI]] · [[google-gemini-gemini-skills]] · [[google-gemini-gemini-cli]]

## 來源

- GitHub: <https://github.com/google-gemini/demolab>
- 原始 README: `raw/2026-12-25-google-gemini-demolab.md`
- Metadata: `raw/2026-12-25-google-gemini-demolab.metadata.json`

---

| 項目 | 值 |
|------|-----|
| GitHub | [google-gemini/demolab](https://github.com/google-gemini/demolab) |
| Stars | ⭐9,396（2026-12-25 快照） |
| License | Apache-2.0 |
| Language | JavaScript |
| 最新版本 | 無正式 release |
| 建立日期 | 2026-10-20 |
| 收錄日期 | 2026-12-25 |
