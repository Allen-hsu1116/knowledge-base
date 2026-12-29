---
title: 隱私
slug: privacy
created: 2026-06-05
updated: '2026-12-28'
language: zh-TW
---

# 隱私

> 保護個人資料和線上行為不被未授權存取的技術與原則。

## 核心內容

隱私是自架和開源運動的核心驅動力之一。在資料成為「新石油」的時代，商業服務透過追蹤使用者行為、收集個人資料、投放定向廣告來獲利。隱私技術和工具的目標是讓使用者重新掌控自己的資料和線上足跡。

隱私保護涵蓋多個層面：網路層面有 VPN 和 Tor 等匿名化技術；瀏覽器層面有反追蹤擴充和隱私瀏覽器；分析層面有無 Cookie 的隱私分析工具；通訊層面有端對端加密的訊息應用；資料層面有去識別化和差分隱私技術。開源社群在每個層面都提供了替代方案。

AI 時代帶來了新的隱私挑戰。LLM 的訓練資料可能包含敏感資訊，AI Agent 在執行任務時可能存取個人資料，而雲端 API 供應商可能記錄所有對話。自架 AI 平台（如 Open WebUI + Ollama）讓 AI 對話完全留在本地，是隱私導向使用者的解決方案。醫療 AI 工具透過 PII 去識別化確保臨床資料安全，文件解析工具透過本地處理避免敏感文件上傳雲端。

隱私與安全密切相關但不等同：安全是防止未授權存取，隱私是控制資訊的流通範圍。一個系統可能很安全（加密存儲）但缺乏隱私（收集過多資料）。

## 關鍵要素

- **資料主權** — 資料留在自有環境，不經過第三方伺服器
- **反追蹤** — 阻止瀏覽器指紋、Cookie、像素追蹤等監控技術
- **無 Cookie 分析** — 使用 GDPR 合規的隱私分析工具替代 Google Analytics
- **端對端加密** — 通訊和儲存過程中資料始終加密，服務提供商也無法讀取
- **本地 AI 處理** — LLM 推論在本地完成，對話記錄不上傳雲端
- **去識別化** — 移除或模糊化資料中的個人識別資訊（PII）

## 各框架的做法

- **Moltskin Browser** → Chromium C++ 核心層指紋隔離、WebRTC 防洩漏，密鑰存 OS Keychain／DPAPI，本地優先無遙測；多帳號用途需留意平台條款。
  👉 詳見 [[yushui2022-Moltskin-Browser]]

- **Deep-Live-Cam** → 單張照片即可即時換臉，肖像權與視訊身分驗證首當其衝；官方僅以軟體端內容過濾與同意聲明約束。
  👉 詳見 [[hacksider-Deep-Live-Cam]]

- **TECHO5** → 把 Amazon Echo 刷成 Alpine Linux＋Home Assistant 語音衛星，無 Alexa、無 Amazon 雲端，喚醒詞在裝置端
  👉 詳見 [[HuskerMinion-techo5\|TECHO5]]

- **OpenHaystack** → Find My 網路位置報告端對端加密，但自製韌體廣播固定公鑰，容易被旁人持續追蹤——隱私與跟蹤風險的案例
  👉 詳見 [[seemoo-lab-openhaystack\|OpenHaystack]]


- **anarlog** → 會議錄音、逐字稿存本機 SQLite，雲端同步與託管 AI 皆可選
  👉 詳見 [[fastrepl-anarlog]]
- **Bitcoin Core** → 自架全節點可避免錢包查詢洩漏給第三方服務。
  👉 詳見 [[bitcoin-bitcoin\|Bitcoin Core]]

- [[tailscale-tailcat]] — WireGuard 端對端加密、帶外交換位址；應用層仍須適當驗證。

- [[anomalyco-hex]] — 跨平台本地語音聽寫工具，按住快捷鍵說話，再將文字貼入目前應用。

- **openGym** → 自架保存訓練與體重資料，AI coach 預設關閉；啟用雲端 provider 或 MCP 助理仍要檢查資料外傳。詳見 [[DuarteSantos8-openGym]]。
- **esp32-c3-adblock** → 以 DNS sinkhole 減少封鎖名單內的廣告／追蹤網域查詢；HTTP Basic Auth 不加密、不能代替 VPN。詳見 [[M-Abozaid-esp32-c3-adblock]]。

- **GhostTrack** → OSINT 查詢可能涉及個資；只限自有或授權資料，不能將號碼資訊視為即時 GPS。詳見 [[HunxByts-GhostTrack]]。

- **PipePipe** → 以 NewPipe 硬分叉為基礎的 Android 影音客戶端；不是 LLM 工具。 詳見 [[InfinityLoop1308-PipePipe]]。

- **wifit3** → 跨平台 USB Wi-Fi 稽核工具，僅限自有或明確授權網路；不是 AI Agent。 詳見 [[derv82-wifit3]]。

- **OpenBao** → 集中保管 secrets 並管理動態憑證生命週期，與模型或 Agent runtime 分工。 詳見 [[openbao-openbao]]。

- **Lap** → 相片與 AI 索引採本地優先，但標籤、評分與 Collections 存在應用資料庫，不會自動隨原檔移轉；備份需同時涵蓋媒體與整理資料。詳見 [[julyx10-lap]]。

- **Tinycast** → README 宣稱無 telemetry，AI 預設關閉；啟用外部 AI 或擴充後仍須檢查資料傳送。詳見 [[abue-ammar-tinycast]]。

- **LocalSend** → 以 HTTPS 在區網內傳送檔案與訊息，不需第三方中繼；仍應確認接收對象。
  👉 詳見 [[localsend-localsend]]
- **OpenDisplay** → 螢幕串流留在本地，但 README 的 WiFi 加密仍列 roadmap；本地不等於加密。
  👉 詳見 [[peetzweg-opendisplay]]

- **zapret-discord-youtube** → 本機 DPI 規避屬連通性工具，不是 VPN，也不保證匿名或隱藏來源 IP；是隱私與連線可用性需分開評估的案例。
  👉 詳見 [[Flowseal-zapret-discord-youtube]]

- **Plausible Analytics** → 無 Cookie 的隱私網站分析，GDPR 合規，替代 Google Analytics
  👉 詳見 [[plausible-analytics|Plausible Analytics]]
- **Obscura** → Rust 實現的隱私瀏覽工具，反追蹤和反指紋
  👉 詳見 [[obscura|Obscura]]
- **CloakBrowser** → 反偵測隱私瀏覽器，適合自動化和安全研究
  👉 詳見 [[CloakHQ-CloakBrowser|CloakBrowser]]
- **OpenMed** → 醫療 AI 本地部署，PII 去識別化確保臨床資料安全
  👉 詳見 [[maziyarpanahi-openmed|OpenMed]]
- **PDFCraft** → 隱私優先的文件解析工具，本地處理敏感 PDF
  👉 詳見 [[pdfcraft|PDFCraft]]
- **LEANN** → 本地隱私優先的向量資料庫，97% 儲存節省
  👉 詳見 [[yichuan-w-LEANN|LEANN]]
- **OpenLogi** → 不需帳號或遙測，以本地 TOML 管理 Logitech 裝置設定
  👉 詳見 [[AprilNEA-OpenLogi|OpenLogi]]
- **Google Timeline Visualizer** → Timeline JSON 留在裝置端，只向底圖供應商請求可見區域 tiles
  👉 詳見 [[mahlernim-google-timeline-visualizer|Google Timeline Visualizer]]
- **Vaultwarden** → 把 Bitwarden 相容密碼庫部署在自有環境，以資料主權換取 HTTPS、更新與備份責任
  👉 詳見 [[dani-garcia-vaultwarden|Vaultwarden]]
- **Hister** → 無遙測、無強制雲端同步的個人搜尋引擎；語義搜尋是否外傳文字由使用者選擇
  👉 詳見 [[asciimoo-hister]]

- **Nitter** → 以無 JavaScript 替代前端和後端代理降低 Twitter／X 的 IP 與指紋追蹤；專案目前已封存
  👉 詳見 [[zedeus-nitter]]
- **God's Eye View** → 只融合公開事件與基礎設施訊號，明確拒絕 named-person search、臉部辨識與個人追蹤
  👉 詳見 [[bilawalsidhu-gods-eye-view]]
- **Rusty Teams** → 不碰使用者密碼，access token 只留記憶體、Google refresh token 放 OS keyring；Agent 透過預設關閉的本地 MCP 只讀授權聊天
  👉 詳見 [[danieldaeschle-rusty-teams]]
- **echo-dot-assist** → 舊 Echo 保留 Amazon 麥克風前端但換掉 Alexa，防火牆讓裝置永不連 Amazon 雲
  👉 詳見 [[Gamer92000-echo-dot-assist\|echo-dot-assist]]
- **Arman VPN** → 非官方 Firefox VPN 客戶端，HTTP/3 通道＋uTLS 指紋偽裝＋DoH，帳號 token 只留裝置
  👉 詳見 [[armanlife-arman-vpn-client\|Arman VPN]]
- **Agent WeChat** → 非官方微信客戶端，憑證與 profile 留在自有裝置、聲明無遙測，Agent 白名單預設關閉；但使用非官方客戶端可能遭平台限制帳號
  👉 詳見 [[thisnick-agent-wechat\|Agent WeChat]]

## 相關概念

- [[cjpais-Handy]] — 以快捷鍵啟動、本地辨識並貼入文字欄位的開源語音輸入桌面工具。


- [[self-hosted|自架]] — 自架是隱私保護的基礎手段
- [[self-hosted|自架 AI 平台]] — 本地 AI 處理保護對話隱私
- [[pentesting|滲透測試]] — 安全測試與隱私保護相輔相成
- [[free-software|免費軟體]] — 開源軟體的透明性有助於隱私審計
- [[prompt-security|Prompt 安全]] — AI 應用中的隱私和安全風險
- [[asciimoo-hister]] — 將敏感瀏覽歷史與文件索引保留在自有搜尋服務

## 來源

- 隱私保護工具專案頁面
- GDPR 合規與隱私分析趨勢
- AI 時代隱私挑戰研究