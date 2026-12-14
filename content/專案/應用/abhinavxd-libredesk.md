---
title: LibreDesk
slug: abhinavxd-libredesk
created: 2026-12-14
updated: 2026-12-14
stars: 4.2k
language: Go
topics: ["ai-agent", "customer-support", "helpdesk", "livechat", "knowledge-base", "self-hosted", "omnichannel"]
---

# LibreDesk

> ⭐4.2k · 單一執行檔的開源自架客服系統：email／網站即時聊天／WhatsApp 共享收件匣，內建 Help Center 知識庫、AI 助理自動回答與客服 Copilot，定位是 Intercom／Zendesk／Chatwoot 的輕量替代

## 快速導航

- 🏠 **自架服務** → [[self-hosted]]
- 🤖 **AI Agent** → [[AI-Agent]]
- 📚 **RAG（知識庫問答）** → [[rag]]
- 💬 **同類應用** → [[ArnasDon-wacrm]] · [[melgarafael-DeskcommCRM]]

## 是什麼

LibreDesk 是一套開源、可自架的客服（customer support desk）軟體，把 email、網站 live chat、WhatsApp 三種通路的對話集中到同一個共享收件匣處理。後端用 Go、前端用 Vue 3 + Shadcn UI，整個系統打包成**單一執行檔**，只需要 PostgreSQL 和 Redis，部署門檻比 Chatwoot 這類 Rails 多服務架構低很多。

AI 的部分分兩層：對外的 **AI assistant** 會用你在 Help Center 發佈的知識庫回答 live chat 問題，答不了時再轉給真人客服（典型的 [[rag|RAG]] + human handoff）；對內的 **Agent copilot** 則讓客服在收件匣裡直接請 AI 草擬回覆、摘要對話、查找答案。再加上自動化規則、巨集、自動指派、SLA、CSAT 分析、SSO 與權限，功能面已經接近商業 helpdesk。

專案由 abhinavxd 開發，掛著 Zerodha Tech 徽章，2024 年建立，AGPL-3.0 授權，目前約 4.2k stars、2,900+ commits、30+ 位貢獻者，仍在活躍開發（WhatsApp 通路是近期新增）。對想要「資料留在自己機器上、又要有 AI 客服」的小團隊來說，是很實際的選項。

## 核心特色

- **多通路共享收件匣**：email、網站即時聊天 widget、WhatsApp（Meta Cloud API）集中處理；支援團隊、標籤、自訂狀態、自訂屬性、snooze 與搜尋
- **Help Center + AI 助理**：發佈可搜尋的多語系知識庫，AI 依知識庫自動回答 live chat 問題，必要時轉交真人
- **Agent Copilot**：在收件匣內直接草擬回覆、摘要長對話、查找答案，不用切換工具
- **工作流自動化**：規則式自動標籤／指派／路由、巨集一鍵套用、依客服負載自動分配、SLA 目標與違規預警
- **報表與治理**：CSAT 評分、回應時間、解決率、客服活動分析；角色權限細到每個動作、Google／Microsoft／OIDC SSO、操作稽核日誌
- **單一執行檔部署**：Go binary + PostgreSQL + Redis，支援 Docker、Railway 一鍵部署、直接下載 binary；另有 API 與 webhook（含失敗重試）可串接外部系統

## 怎麼用

### Docker 部署

```bash
# 下載 compose 與範例設定
curl -LO https://github.com/abhinavxd/libredesk/raw/main/docker-compose.yml
curl -LO https://github.com/abhinavxd/libredesk/raw/main/config.sample.toml
cp config.sample.toml config.toml   # 依需求修改

# 背景啟動
docker compose up -d

# 設定 System 使用者密碼
docker exec -it libredesk_app ./libredesk --set-system-user-password
```

開啟 `http://localhost:9000`，用帳號 `System` 與剛設定的密碼登入。

### Binary 部署

```bash
# 從 Releases 下載並解壓後
./libredesk --install                    # 初始化 PostgreSQL schema
./libredesk --set-system-user-password   # 設定管理員密碼
./libredesk                              # 啟動服務
```

### 基本流程

1. 建立 inbox（email／live chat／WhatsApp），把 chat widget 嵌到網站
2. 在 Help Center 撰寫並發佈知識庫文章
3. 設定 AI 助理，讓它用知識庫回覆並設定轉真人條件
4. 建立團隊、自動化規則、SLA 與巨集，開始處理對話

## 跟其他方案的關係

| 方案 | 定位 | 與 LibreDesk 的差異 |
|------|------|---------------------|
| **LibreDesk** | 自架多通路客服台 | Go 單一執行檔、內建 Help Center + AI 助理 + Copilot、AGPL-3.0 |
| Chatwoot | 開源多通路客服平台 | 通路與整合更多、社群更大；Rails 多服務架構，部署較重 |
| Intercom／Zendesk | 商業 SaaS 客服 | 功能最完整、AI（Fin 等）成熟；按座位計費、資料在廠商雲端 |
| [[ArnasDon-wacrm\|wacrm]] | 自架 WhatsApp CRM 模板 | 專注 WhatsApp 與銷售管線、內建 MCP；LibreDesk 偏客服與工單流程 |
| [[melgarafael-DeskcommCRM\|DeskcommCRM]] | WhatsApp AI 銷售 CRM | 偏 AI 銷售與多租戶；LibreDesk 偏客服 SLA／CSAT |
| [[AstrBotDevs-AstrBot\|AstrBot]] | IM 聊天機器人平台 | 把 AI bot 部署到各 IM；LibreDesk 是真人客服為主、AI 輔助的工作台 |

一句話：如果需求是「AI 先擋第一線、答不了交給真人，而且全部自己架」，LibreDesk 是目前最輕量的開源選擇之一；要重度 AI 自動化或銷售外展則看 wacrm、[[ethanplusai-sellbird|Sellbird]] 這類專案。

← [[self-hosted]] · [[AI-Agent]] · [[rag]] · [[open-source-business]]

## 相關概念

← [[self-hosted]] · [[AI-Agent]] · [[rag]] · [[open-source-business]] · [[ArnasDon-wacrm]] · [[melgarafael-DeskcommCRM]] · [[AstrBotDevs-AstrBot]]

## 來源

- GitHub: https://github.com/abhinavxd/libredesk
- 官網：https://libredesk.io ・ Demo：https://demo.libredesk.io
- raw/2026-12-14-abhinavxd-libredesk.md

---

| 欄位 | 資訊 |
|------|------|
| GitHub | https://github.com/abhinavxd/libredesk |
| Stars | ⭐4,207 |
| License | AGPL-3.0 |
| Language | Go（+ Vue 3 前端） |
| 收錄日期 | 2026-12-14 |
