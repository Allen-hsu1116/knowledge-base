---
title: "LinkedIn Skills"
slug: sergebulaev-linkedin-skills
created: 2026-12-27
updated: '2026-12-27'
stars: 7284
language: Python
topics: ["AI-Skills", "content-automation", "marketing", "linkedin", "humanizer"]
---

# LinkedIn Skills

> ⭐7.3k · 12 個 LinkedIn 行銷用 Agent Skills（Claude Code／Codex／claude.ai／OpenClaw／Hermes）：用你的語氣寫貼文、留言、回覆，去除 AI 痕跡、對照演算法稽核，一切都先給草稿、等你核准才發布；可選 Apify 讀取貼文與互動者，MIT。

## 快速導航

- 🛠 [[AI-Skills]] — 標準 `skills/*/SKILL.md` 結構，跨 Agent 可攜
- ✍️ [[content-automation]] — 從選題、寫作、改寫到互動追蹤的社群內容管線
- 🧽 [[blader-humanizer\|Humanizer]] — 同類「去 AI 味」Skill，可對照
- 📣 [[coreyhaines31-marketingskills\|Marketing Skills]] — 更廣的行銷 Skills 合集
- 🤖 [[hermes-agent\|Hermes Agent]] — README 有專門的 Hermes 安裝方式

## 是什麼

LinkedIn Skills 是 Serge Bulaev 團隊做的一組 **12 個 LinkedIn 行銷 Skills**，目標是讓不會寫程式的人也能透過 Claude Code、Codex 或 claude.ai 經營 LinkedIn：寫貼文、在別人貼文下留言、回覆留言串、稽核草稿、規劃一週內容、改寫個人檔案。所有 skill 都遵循「**先給草稿、等你 OK**」的核准流程，沒有你的同意不會發任何東西。

它的核心是一套「語氣引擎」：Interviewer 會訪談你並建立 **Story Bank**（角色、真實數字、轉折點、你願意辯護的立場），其他 skill 都讀這份資料，所以寫稿時不會一直停下來問你要數字；Post Writer 遇到需要你個人觀點的地方會標 `[MY TAKE]`，而不是幫你捏造意見。Humanizer 負責拿掉 2026 年常見的 AI 用詞、排比三連、刻意真誠等痕跡，並坦白說明「沒有任何改寫能可靠騙過偵測器」。

讀取 LinkedIn 資料是選配：設好 `APIFY_TOKEN` 後，Comment Drafter、Reply Handler、Hook Extractor、Engagement Monitor 會透過 Apify 無 cookie actors 抓貼文、留言串、互動者（每千筆約 \$1–5）；在 claude.ai 上則改用 Apify MCP connector。發布動作走 Publora client。同團隊也出了 X、Instagram、YouTube、TikTok、Threads、Facebook 版本。

## 核心特色

- **Post Writer**：20 種 2026 hook 公式（anaphora、R.I.P. 訃聞、年對年轉折、好奇缺口、假二分法…）＋創辦人視角庫，提供 2–3 個不同 hook；`--mode transcript` 語音備忘轉貼文、`--mode pair` 你寫它補 `[FIND]`／`[EXPAND]`／`[CHART]`。
- **互動三件組**：Comment Drafter（從 URL 起草留言）、Reply Handler（正確處理 LinkedIn 兩層留言攤平，可整串批次回覆）、Engagement Monitor（追蹤 6–24 小時回覆窗口、把按讚／留言者依 ICP 分組）。
- **Humanizer**：以段落密度計分 AI 詞彙、限制而非禁止 em dash；附 AI emoji 密度計分、多偵測器（GPTZero、Originality.ai、ZeroGPT…）分歧測試；`rubric-setup`／`judge`／`learn` 從你的文章與修改學規則。
- **Post Audit／Hook Extractor**：發布前對照演算法與 AI 偵測規則；逆向拆解爆文 hook 給你空白模板。
- **規劃與檔案**：Content Planner 7 天計畫（題目、格式、發文時間、留言目標）、Profile Optimizer 改寫 headline／About、Employee Advocacy 員工倡議計畫、Repurposer 把推文／影片／部落格改成 LinkedIn 原生貼文。
- **創辦人層**：10 個 founder angles、4 種結構型 hook（F17–F20）、founders-edition 內容計畫，針對投資人、候選人等少數高價值讀者。
- **跨平台安裝**：Claude Code plugin、Codex plugin、claude.ai／Desktop marketplace、OpenClaw、Hermes、`npx skills add`。

## 怎麼用

Claude Code：

```text
/plugin marketplace add sergebulaev/linkedin-skills
/plugin install linkedin-skills@linkedin-skills
```

Codex CLI／任意 Agent／Hermes：

```bash
codex plugin marketplace add sergebulaev/linkedin-skills
codex plugin add linkedin-skills@linkedin-skills

npx skills add sergebulaev/linkedin-skills

git clone https://github.com/sergebulaev/linkedin-skills.git ~/.hermes/skills/linkedin-skills
```

選配 Apify（讀貼文／留言／互動者）：在 `.env` 放 `APIFY_TOKEN=apify_api_...`。接著直接說：「幫我寫一篇關於 AI 代理商取代傳統代理商的 LinkedIn 貼文」「稽核這篇草稿的 AI 痕跡」「排一份 7 天內容計畫，我是 B2B SaaS 創辦人」。⚠️ claude.ai 需付費方案且開啟 code execution；Windows clone 需開 symlink 否則 skills 載不到；自動化社群操作請留意 LinkedIn 使用條款。本頁依 README 整理，未實機測試。

## 跟其他方案的關係

| 方案 | 定位 | 與 LinkedIn Skills 的差異 |
|---|---|---|
| LinkedIn Skills | LinkedIn 專用 12 skills | 單平台深挖：Story Bank 語氣、留言串處理、核准後發布 |
| [[coreyhaines31-marketingskills\|Marketing Skills]] | 45+ 通用行銷 skills（CRO／SEO／文案） | 範圍廣；LinkedIn Skills 專攻單一社群平台 |
| [[blader-humanizer\|Humanizer]] | 通用 AI 寫作去痕跡 skill | LinkedIn Skills 內建類似 Humanizer，並加 rubric 學習 |
| [[ethanplusai-sellbird\|Sellbird]] | 外展業務 Agent（找客戶、寄信） | 偏 email 開發；LinkedIn Skills 偏內容與品牌經營 |
| [[KKKKhazix-khazix-skills\|Khazix Skills]] | 中文創作者日用 skills（含寫作風格） | 中文寫作情境；LinkedIn Skills 為英文 B2B 社群 |

← [[AI-Skills]] · [[content-automation]] · [[blader-humanizer]] · [[coreyhaines31-marketingskills]] · [[hermes-agent]]

## 來源

- GitHub：https://github.com/sergebulaev/linkedin-skills
- 其他平台版本：https://github.com/sergebulaev/x-skills 等
- Raw 檔案：`raw/2026-12-27-sergebulaev-linkedin-skills.md`
- API metadata：`raw/2026-12-27-sergebulaev-linkedin-skills.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/sergebulaev/linkedin-skills |
| **Stars** | ⭐7,284 |
| **License** | MIT |
| **Language** | Python |
| **最新版本** | v1.1.33（2026-12-23） |
| **收錄日期** | 2026-12-27 |
