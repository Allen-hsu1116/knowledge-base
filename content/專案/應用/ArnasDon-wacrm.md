---
title: "wacrm"
slug: ArnasDon-wacrm
created: 2026-12-06
updated: 2026-12-06
stars: 3272
language: zh-TW
topics: ["self-hosted", "MCP", "rag", "AI-Agent", "CRM"]
---

# wacrm

> ⭐3.3k · MIT 授權、可自架的 WhatsApp CRM 模板：共享收件匣、銷售管線、群發、無程式碼自動化，加上 BYOK AI 回覆與 MCP server。

## 快速導航

- 🏠 [[self-hosted]] — 資料放在自己的 Supabase 專案，沒有座位費與 SaaS 綁定
- 🔌 [[MCP]] — 內建 `wacrm-mcp`，讓 Claude、Cursor 等助理用自然語言操作 CRM
- 📚 [[rag]] — AI 回覆可接知識庫，Postgres 全文或 pgvector 語意檢索的混合檢索
- 🤖 [[AI-Agent]] — 可選的自動回覆機器人，有每則對話上限與人工交接
- 🗄 [[supabase-supabase]] — 資料層為 Supabase（Postgres + Auth + Storage + RLS）

## 是什麼

wacrm 是一個開源的 WhatsApp CRM「模板」，不是 SaaS 產品：作者希望你 fork 之後自己改品牌、自己部署，而不是對上游發 PR。它建立在 WhatsApp 官方 Business API（Meta Cloud API）之上，功能涵蓋多人共用一支號碼的共享收件匣、聯絡人與標籤、Kanban 銷售管線、用 Meta 核准範本做群發、以及視覺化的無程式碼自動化流程。

技術棧刻意選得「無聊」：Next.js 16（App Router）、React 19、TypeScript、Tailwind v4，資料層全部交給 Supabase。這讓它的學習曲線短、好改，也讓「自架」實際上只需要一個 Node.js 主機加一個 Supabase 專案。官方推薦 Hostinger 的 Managed Node.js 一鍵 Git 部署（README 內含推薦連結），但也能跑在 Vercel、Railway 或自己的 VPS／Docker。

AI 的部分採 BYOK：自帶 OpenAI 或 Anthropic 金鑰（加密儲存），在收件匣一鍵產生回覆草稿，或開啟自動回覆機器人；再掛上 FAQ、政策、產品文件組成的知識庫，就能根據自家內容作答。另外提供 `/api/v1` 公開 REST API 與 MCP server，讓外部自動化與 AI 助理都能存取 CRM。

## 核心特色

- **共享收件匣**：多個客服共用同一個 WhatsApp 號碼，支援指派、狀態與內部筆記；聯絡人支援標籤、自訂欄位、CSV 匯入與去重。
- **銷售管線 + 群發**：Kanban 管線的 deal 可連結到對話；群發使用 Meta 核准範本，有送達／已讀追蹤與逐人變數替換。
- **無程式碼自動化**：以收到訊息、新聯絡人、關鍵字或排程為觸發，支援條件分支、等待、加標籤、呼叫 webhook 的視覺化建構器。
- **AI 回覆助理 + 知識庫 RAG**：BYOK、無 AI 座位費；混合檢索（Postgres full-text，有 embeddings 金鑰時改用 pgvector 語意檢索）；自動回覆有每對話上限與乾淨的人工交接。
- **MCP server（預設唯讀）**：`wacrm-mcp` 是公開 API 的薄包裝，讀取永遠開啟；寫入需 `WACRM_ENABLE_WRITES=true`，群發需另外開 `WACRM_ENABLE_BROADCASTS=true` 且呼叫時要明確 `confirm`，疊加在 API key 自身 scope 之上。
- **安全基本功**：token 以 AES-256-GCM 加密、每張表都有 RLS、HMAC 驗證 webhook、CSP、rate limiting，每個 PR 都跑 typecheck／build CI。
- **團隊與多語系**：owner／admin／agent／viewer 角色、邀請連結；介面支援英文、韓文、巴西葡萄牙文、西班牙文。

## 怎麼用

```bash
# 先在 GitHub 上 Fork：https://github.com/ArnasDon/wacrm
git clone https://github.com/<your-username>/wacrm.git
cd wacrm
npm install
cp .env.local.example .env.local   # 填入 Supabase 與 Meta 憑證
npm run dev                        # 開 http://localhost:3000
```

要接 AI 助理時，先在 **Settings → API keys** 建立只含必要 scope 的金鑰，再把 MCP server 加入客戶端設定：

```jsonc
{
  "mcpServers": {
    "wacrm": {
      "command": "npx",
      "args": ["-y", "wacrm-mcp"],
      "env": {
        "WACRM_BASE_URL": "https://crm.example.com",
        "WACRM_API_KEY": "wacrm_live_xxx"
      }
    }
  }
}
```

前置條件：Supabase 專案（需跑 migrations）、Meta WhatsApp Business 帳號與 Cloud API 設定、HTTPS 網域（webhook 必需）。本頁依 README 與 `docs/mcp.md` 整理，未實際部署。

## 跟其他方案的關係

| 方案 | 定位 | 與 wacrm 的差異 |
|---|---|---|
| wacrm | MIT 自架 WhatsApp CRM 模板 | fork 後自己改、自己養；AI、API、MCP 都內建 |
| [[melgarafael-DeskcommCRM\|DeskcommCRM]] | WhatsApp AI 銷售 CRM | 同樣 WhatsApp + RAG + MCP；DeskcommCRM 更偏 AI 銷售流程與多租戶 |
| Kommo／Trengo／respond.io／WATI | 商業託管 WhatsApp CRM | 專有訂閱、按座位計費、資料在廠商雲端 |
| Chatwoot | 開源多通路客服平台 | 通路更多；wacrm 專注 WhatsApp 與銷售管線 |
| [[abhinavxd-libredesk\|LibreDesk]] | Go 單一執行檔自架客服台 | email／live chat／WhatsApp + Help Center AI 助理；偏客服 SLA，wacrm 偏銷售 |
| [[supabase-supabase\|Supabase]] | 後端平台 | wacrm 的資料、認證、儲存層 |

## 相關概念

← [[self-hosted]] · [[MCP]] · [[rag]] · [[AI-Agent]] · [[open-source-business]] · [[abhinavxd-libredesk]]

## 來源

- GitHub：https://github.com/ArnasDon/wacrm
- MCP 文件：https://github.com/ArnasDon/wacrm/blob/main/docs/mcp.md
- 官方網站與文件：https://wacrm.tech
- Raw 檔案：`raw/2026-12-06-ArnasDon-wacrm.md`
- API metadata：`raw/2026-12-06-ArnasDon-wacrm.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/ArnasDon/wacrm |
| **Stars** | ⭐3,272 |
| **License** | MIT |
| **Language** | TypeScript |
| **收錄日期** | 2026-12-06 |
