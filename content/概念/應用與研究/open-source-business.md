---
title: 開源商業模式
slug: open-source-business
created: 2026-06-03
updated: 2026-08-22
language: zh-TW
---

# 開源商業模式

> 開源軟體的商業化策略：如何讓開源專案持續生存並獲利。

## 核心內容

開源商業模式探討如何以開放原始碼為基礎建立可持續的商業模式。開源不等於免費——維護一個大型開源專案需要全職開發者、基礎設施、社群管理，這些都需要資金。成功的開源專案通常有清晰的商業模式來支撐長期維護，否則最終面臨維護者倦怠或專案荒廢。

最常見的模式是 Open Core：核心功能開源免費，進階功能（企業級權限、SSO、審計日誌、SLA 支援）需付費取得。這種模式讓社群免費使用基礎版本，同時從企業客戶獲取營收。代表性案例包括 GitLab、Plane、n8n 等。

另一種主流模式是 SaaS（開源軟體即服務）：軟體本身開源，但提供託管版本讓使用者免於自行部署的麻煩。使用者付費換取「不用自己架」的便利性，專案方則獲得穩定訂閱收入。此外還有 Marketplace 模式（平台抽佣，如 VS Code 擴充商店）、雙授權（AGPL 開源 + 商業授權付費）、以及諮詢與支援服務等。

近年 AI 領域出現了新的開源商業模式：模型開源但推論服務收費、Agent Skills 市場、MCP Server 生態系等。這些模式結合了開源的社群效應和 AI 服務的變現能力。

## 關鍵要素

- **Open Core** — 核心開源免費，進階企業功能付費，最常見的開源商業模式
- **SaaS 託管** — 軟體開源但提供付費託管版本，使用者付費換取免部署的便利
- **雙授權** — AGPL 等 copyleft 授權開源，商業用途需購買商業授權
- **Marketplace** — 建立生態系市集，從第三方插件或服務中抽佣
- **諮詢與支援** — 開源免費使用，但付費獲得專業支援、客製化和培訓
- **雲端服務綁定** — 軟體開源，但最佳體驗需要搭配特定雲端服務

## 各框架的做法

- **Infisical** → MIT 主體 + `ee/` 企業授權的 open-core 模式。
  👉 詳見 [[Infisical-infisical\|Infisical]]
- **Bitcoin Core** → 無單一公司主導、以社群審查驅動的長壽開源專案。
  👉 詳見 [[bitcoin-bitcoin\|Bitcoin Core]]

- **n8n** → 開源工作流自動化，社群版免費，企業版提供 SSO 和進階功能
  👉 詳見 [[n8n-io-n8n|n8n]]
- **Plane** → 開源專案管理，自架免費，雲端版訂閱制
  👉 詳見 [[makeplane-plane|Plane]]
- **Twenty** → 開源 CRM，自架免費，雲端版付費
  👉 詳見 [[twentyhq-twenty|Twenty]]
- **ERPNext** → 開源 ERP，自架免費，雲端版和支援服務收費
  👉 詳見 [[frappe-erpnext|ERPNext]]
- **Langfuse** → 開源 LLM 觀測平台，自架免費，雲端版訂閱制
  👉 詳見 [[langfuse-langfuse|Langfuse]]
- **Ghost** → MIT 開源出版核心搭配 Ghost(Pro) 代管，收入回饋非營利基金會與專案維護
  👉 詳見 [[TryGhost-Ghost|Ghost]]

## 相關概念

- [[self-hosted|自架]] — 開源商業模式中自架通常是免費方案
- [[free-software|免費軟體]] — 開源軟體的免費使用面向
- [[productivity|生產力]] — 開源生產力工具的商業化
- [[self-hosted|自架 AI 平台]] — AI 領域的開源商業模式實踐
- [[TryGhost-Ghost|Ghost]] — 開源軟體＋官方代管服務的基金會營運案例

## 來源

- 開源專案商業模式分析
- Open Core 和 SaaS 模式案例研究
- AI 領域開源商業化趨勢