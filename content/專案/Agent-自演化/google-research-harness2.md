---
title: Harness²
slug: google-research-harness2
created: '2026-12-23'
updated: '2026-12-23'
stars: 32446
language: Python
topics:
- harness-engineering
- AI-Agent
- self-correction
- Coding-Agent-CLI
- agent-benchmark
---

# Harness²

> ⭐32.4k · Google Research 的「遞迴式 Agent Harnessing」框架：模型權重不動，只靠 Propose–Probe–Compose 在任務當下自動改寫 system prompt、記憶、工具指引、subagent、skills 等 8 個 harness 元件，再把有證據支持的經驗累積成下一題可用的「改進 harness」。

## 快速導航

- 🧰 [[harness-engineering]] — 本專案把「調 harness」本身自動化，是 Harness Engineering 的研究級實作
- 🤖 [[AI-Agent]] — 執行器沿用 OpenCode 或 Codex，Harness² 只負責改造它們外圍的系統
- 🔁 [[self-correction]] — 不靠標準答案，而是比較多次執行的行為差異來決定怎麼改
- 🧬 [[hexo-ai-sia\|SIA]] · [[HarnessX]] — 同屬「Agent 自演化」路線的對照專案

## 是什麼

Harness² 是 Google Research 於 2026 年 10 月開源的研究框架（論文 arXiv:2610.14224《Harness²: Recursive Agent Harnessing for an Open World》，Apache-2.0），標題中的平方代表「對 harness 做 harnessing」。它對 harness 的定義是：模型以外、讓模型能當 Agent 的整套系統——prompt、工具、記憶、skills、編排等；而 **harnessing** 就是最佳化這套系統的過程。

重點在「開放世界」：Agent 在部署後會遇到設計 harness 時沒見過的任務，所以不能只靠事先調好的固定 harness。Harness² 把兩層遞迴接在一起，且全程**不更新模型權重**：

1. **任務層遞迴（Task-level recursion）**：針對眼前這題，做一次對比式的 Propose–Probe–Compose——先提出多個 harness 修改（通用 invariant 修改＋領域專屬修改）、在同一題上實際執行探測效果、再根據執行之間的行為差異組合出精煉後的 harness。過程**不需要 ground-truth 回饋**。
2. **Harnessing 層遞迴（Harnessing-level recursion）**：每題結束後由 experience reflector 反思，把被採用的 harness 與有證據支持的 lessons 寫進持續存在的「improvement harness」，讓之後的精煉更有方向。

論文在三個專業型 benchmark、四種「模型 × 執行器」組合上測試：單一步 Harness² 就讓 GLM-5 與 Gemini 3.5 Flash 超越原本的 base harness，WorkBuddy-Bench 最高 +11.5 分、JobBench +4.5 分、LAB（法律工作）部分通過率 +11.8 個百分點；加大任務層遞迴預算還能再往上。

## 核心特色

- **8 個可編輯的 harness 元件**：system prompt、guardrails、memory、tool guidance、subagents、skills、scripts、plugins，分別對應 context 建構、工具介面、委派與 tool loop 中介層，讓「改 harness」有明確的搜尋空間。
- **Propose–Probe–Compose 對比式精煉**：harness editor 提案、candidate probes 實際跑、harness composer 依行為對比組合；不用標準答案就能判斷哪些修改有效。
- **平行 vs 序列兩種遞迴**：`--mode parallel` 一次探測 K 個通用＋K 個領域候選再產生 K 個組合（探得廣）；`--mode sequential` 帶著精煉後 harness 與累積證據連跑 K 步（挖得深）。
- **跨任務經驗累積**：improvement harness 保存每題採用的 harness 與 lessons，等於讓「怎麼調 harness」本身也能學習。
- **沿用現成 Coding Agent 當執行器**：預設 [[anomalyco-opencode\|OpenCode]]，`--substrate cx` 改用 [[openai-codex\|Codex]]；模型走 Vertex AI。
- **內建三套專業 benchmark**：JobBench（專業工作）、LAB（法律工作）、WorkBuddy-Bench（Office／Web／Code 子集），附 setup、check、judge、report 全流程 CLI 與斷點續跑。
- **免金鑰 demo**：`harness2-demo` 用確定性 editor 與真實 Python 執行，兩種遞迴模式都能本機跑一遍。

## 怎麼用

```bash
# 需求：Linux、Python 3.12、uv
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -e '.[render]'

# 不需模型憑證的本機 demo（跑兩種遞迴模式）
harness2-demo --output runs/demo --k 2

# 跑真正的 benchmark 前：Node.js 20+、Google Cloud CLI、Vertex AI 設定
cp .env.example .env          # 填入 Vertex AI project 與 model ID
gcloud auth application-default login

# 以 LAB（法律）為例：安裝 → 檢查 → 精煉 → 評分 → 報告
harness2-setup lab
harness2-check --bench lab
harness2 --bench lab --k 1 --mode parallel \
  --only-domains antitrust-competition --max-tasks 1
harness2-judge --bench lab --k 1 --mode parallel
harness2-report --bench lab --k 1 --mode parallel
```

使用要點：

- `--k` 是任務層遞迴預算；judge／report 必須用與精煉時相同的 benchmark、執行器、子集、`--k`、`--mode` 與 seed。
- 加 `--dry-run` 可先預覽選到哪些任務、不呼叫模型；模型執行會產生 API 費用，先從單題開始。
- ⚠️ 執行器網路不受限、Codex 會關閉沙箱；公開 benchmark 的評分標準可能在網路上查得到，評測前務必依文件設定網路限制，避免「偷看答案」。
- 結果存在 `runs/`（含交付物、採用的 harness、反思筆記、評分），重跑同指令即可續跑。

## 跟其他方案的關係

| 方案 | Stars | 類型 | 改什麼 | 回饋來源 | 特點 |
|------|-------|------|--------|----------|------|
| **Harness²** | ⭐32.4k | 研究框架 | 8 個 harness 元件（權重不動） | 同題多次執行的行為對比 | 任務層＋跨任務兩層遞迴、OpenCode／Codex 執行器 |
| [[hexo-ai-sia\|SIA]] | ⭐1.7k | 自我改進框架 | Harness＋模型權重 | 基準測試分數 | 會動到權重，路線更重 |
| [[HarnessX]] | ⭐442 | 論文／框架 | 自動演化 harness | 演化訊號＋RL | Substitution Algebra、AEGIS |
| [[microsoft-SkillOpt\|SkillOpt]] | — | 優化工具 | Prompt／Skill 單一維度 | 評測集 | 範圍窄、易上手 |
| [[revfactory-harness\|Harness 團隊架構工廠]] | ⭐3.9k | 開源工具 | 團隊級 harness 配置 | 人工設計 | 靜態組合，不自動演化 |
| [[EvoMap-evolver\|Evolver]] | ⭐7.2k | 自演化引擎 | Agent 行為基因（GEP） | 執行回饋 | 協議導向 |

簡單說：多數 Harness Engineering 專案是「人來調 harness」，SIA 是「連權重一起訓」，Harness² 則卡在中間——**只動 harness、但讓 Agent 自己在任務現場調**。對已經用 OpenCode／Codex／Claude Code 的人，它提供的啟發是：system prompt、skills、memory 這些檔案本身就是可被 Agent 自動 A/B 的搜尋空間。

## 相關概念

← [[harness-engineering]] · [[AI-Agent]] · [[self-correction]] · [[Coding-Agent-CLI]] · [[hexo-ai-sia]] · [[HarnessX]]

## 來源

- GitHub: <https://github.com/google-research/harness2>
- 專案網站：<https://harness2.github.io>
- 論文：<https://arxiv.org/abs/2610.14224>
- 原始 README: `raw/2026-12-23-google-research-harness2.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | [google-research/harness2](https://github.com/google-research/harness2) |
| Stars | ⭐32,446（2026-12-23 快照） |
| License | Apache-2.0 |
| Language | Python |
| 建立日期 | 2026-10-06（非 Google 官方支援產品） |
| 收錄日期 | 2026-12-23 |
