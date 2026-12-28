---
title: 自架（Self-Hosted）
slug: self-hosted
created: 2026-06-05
updated: '2026-12-28'
language: zh-TW
---

# 自架（Self-Hosted）

> 在自有基礎設施上部署和運行軟體，掌控資料隱私、客製化和成本。

## 核心內容

自架（Self-Hosting）是指在自己的伺服器或設備上部署和運行軟體，而不是使用第三方雲端服務。這個概念涵蓋從個人 NAS 上的媒體伺服器到企業機房裡的完整 AI 平台，核心精神是「軟體和資料都掌握在自己手裡」。

自架的動力來自三個面向：資料隱私（資料不出門，免於第三方存取和廣告追蹤）、客製自由（可修改配置、接API、換前端，不受 SaaS 供應商限制）、以及成本控制（無按量計費，硬體成本一次性投入）。對於 AI 工具來說，自架更意味著可以選擇任何開源模型，不受 API 供應商的審查和地區限制。

自架生態系近年蓬勃發展。Docker 和 Docker Compose 大幅降低了部署門檻，一條指令就能啟動複雜的服務棧。免費域名服務讓自架服務能被外部存取，SSL 自動化工具解決了 HTTPS 問題，而如 Cloudflare Tunnel 等方案則提供了免暴露公網 IP 的安全通道。從 LLM 平台（Open WebUI）、媒體伺服器（Jellyfin）、文件管理（Paperless-ngx）到 NVR 監控（Frigate），開源自架方案已覆蓋絕大部分日常需求。

自架並非沒有代價——需要持續的維護成本（更新、備份、安全修補）、硬體投入、以及一定的技術能力。但對重視隱私和掌控權的使用者來說，這是值得的投資。

## 關鍵要素

- **資料主權** — 資料完全留在自有環境，不經過第三方伺服器
- **客製自由** — 可自由修改配置、更換元件、串接 API，不受 SaaS 限制
- **成本可控** — 硬體一次性投入，無按量計費，長期成本可預測
- **Docker 部署** — 容器化讓複雜服務棧能以一條指令啟動
- **離線運行** — 不依賴外部雲端服務，適合斷網或隱私敏感環境
- **開源生態** — 大量開源專案提供自架方案，從 AI 到媒體到生產力工具

## 各框架的做法

- **Everything（Puter）** → 50+ 款 SaaS 替代 App（CRM、Help Desk、POS、會計、Wiki…）各自是獨立 Node 專案，可挑需要的自架。
  👉 詳見 [[HeyPuter-everything]]

- **Infisical** → 可 Docker 自架的 secrets／PKI／PAM／Agent 存取平台。
  👉 詳見 [[Infisical-infisical\|Infisical]]
- **Bitcoin Core** → 自行運行比特幣全節點，獨立驗證區塊與交易。
  👉 詳見 [[bitcoin-bitcoin\|Bitcoin Core]]

- **Appwrite** → 整合認證、資料庫、儲存與 MCP 的應用後端平台。 詳見 [[appwrite-appwrite]]。

- [[getarcaneapp-arcane]] — 以 Web UI 管理 Docker、Compose 與遠端主機的自架管理平台。

- [[louislam-uptime-kuma]] — 自架可用性監控、告警及公開狀態頁，不評估模型回答品質。
- [[tailscale-tailcat]] — 不依賴控制平面的加密點對點通道，供自架服務受控連線。

- **Sure** → 自架個人財務應用，AI 為可選整合；外部模型可能接觸財務資料。詳見 [[we-promise-sure]]。
- **Topcoat** → 實驗性 Rust 全端 Web 框架，是應用開發底座而非部署平台或 LLM runtime。詳見 [[tokio-rs-topcoat]]。

- [[dsx-ai-factory-nvke]] — 自架 GPU Kubernetes 叢集管理平面，目前為不建議生產使用的 Preview。

- **LZ4（本地基礎工具）** → 無損壓縮函式庫與 CLI，可作資料處理配套，但不是自架 AI 服務。詳見 [[lz4-lz4]]。
- **Disc Image Studio（離線工具）** → Windows GUI 與 Linux／macOS 實驗性 CLI 在本機處理光碟圖像；非伺服器或 LLM。詳見 [[JiaFeiMiao-K-Cat-DiscImageStudio]]。

- [[floci-io-floci]] — 本地 AWS 模擬器，為開發、測試與 CI 提供雲端服務相容端點。

- **DevOps Exercises（學習配套）** → 用 Linux、網路、容器與可觀測性題庫補足自架基礎；不是部署平台或 LLM 工具。詳見 [[bregman-arie-devops-exercises]]。

- **Coolify** → 以 SSH 管理自有伺服器的開源 PaaS，部署應用、資料庫及服務。 詳見 [[coollabsio-coolify]]。

- **PHP（語言執行層）** → 可作自架 Web 應用的基礎，並不提供 LLM 或部署管理平台。詳見 [[php-php-src]]。
- **紫微斗數開源排盤引擎** → 本地 Demo 可排盤，但 AI API、正式斷語及商業介面未開源；命理不作診斷或決策依據。詳見 [[Renhuai123-ziwei-doushu]]。

- **freehire** → 自架 Go／SvelteKit 求職平台，需管理 PostgreSQL、Meilisearch 等服務與獨立 worker；外部 LLM 為選用，履歷及信件資料仍須檢查傳送政策。詳見 [[strelov1-freehire]]。

- **Rust（開發底座）** → 可用於自架服務或 CLI 的實作，語言本身不是部署平台。詳見 [[rust-lang-rust]]。
- **nvm（環境配套）** → 為 Node 服務維護不同版本；不提供程序管理、監控或安全隔離。詳見 [[nvm-sh-nvm]]。
- **Tiny11 Builder（映像準備）** → 客製 Windows 安裝媒體，而非自架服務；Core 缺乏更新與防護，不適合作為日常服務主機。詳見 [[ntdevlabs-tiny11builder]]。

- **Stremio Web** → 可以建置或用 Docker 執行官方網頁 UI，但 Stremio API、addon 與內容來源仍有外部依賴。詳見 [[Stremio-stremio-web]]。
- **openGym** → Docker Compose 自架健身紀錄，JSON 保存於 ./data；手機 passkey 需正確網域與 HTTPS，AI coach／MCP 另行選用。詳見 [[DuarteSantos8-openGym]]。
- **esp32-c3-adblock** → 在 ESP32-C3 自架 DNS sinkhole；4 MB flash 下 firmware OTA 與大容量名單須取捨，管理端不應暴露公網。詳見 [[M-Abozaid-esp32-c3-adblock]]。

- **DwarfStar（antirez/ds4）** → 針對少數大型開放權重模型最佳化的原生本地推論引擎。 詳見 [[ds4]]。

- **Caddy** → 以自動 HTTPS、Caddyfile 與動態設定提供自架服務的 HTTP 入口。 詳見 [[caddyserver-caddy]]。

- **Cloudflare OS** → 可本地試用或部署到自己的 Cloudflare 帳號；自有伺服器 workerd 的完整工具與文件仍列為 coming soon，不宜把試用流程當成正式部署。詳見 [[cloudflare-cloudflare-os]]。

- **LibreDesk** → Go 單一執行檔 + PostgreSQL／Redis 的自架客服台，內建知識庫 AI 助理與客服 Copilot，是 Intercom／Zendesk 的自架替代。詳見 [[abhinavxd-libredesk]]。

- **Sentry** → 平台與 self-hosted 部署封裝分離；官方自架 README 定位低流量與概念驗證，應評估資源及維運成本。詳見 [[getsentry-sentry]]。

- **Openship** → 以桌面或常駐控制平面部署應用，Compose 模式的 Docker socket 具有主機級權限；見 [[oblien-openship]]。
- **hey（配套測試工具）** → 在已授權的自架 HTTP 端點執行低速負載測試，不等同 LLM token 效能評測；見 [[rakyll-hey]]。

- **TSP（tick-stock-panel）** → A 股選股、監控和回測共用資料口徑，LLM 只讀取數；不等同台股或自動交易。 詳見 [[shy3130-tick-stock-panel]]。

- **OpenBao** → 集中保管 secrets 並管理動態憑證生命週期，與模型或 Agent runtime 分工。 詳見 [[openbao-openbao]]。

- **Kubernetes The Hard Way** → 手動建置 Kubernetes 的學習教材；非生產部署方案，也不是 LLM runtime。 詳見 [[kelseyhightower-kubernetes-the-hard-way]]。

- **FxEmbed** → Docker 內以 Wrangler 執行 Cloudflare Worker，依 Host header 選擇 realm；改動建置期設定後需重建。詳見 [[FxEmbed-FxEmbed]]。

- **Spirula Studio** → 在本機 GPU 執行 3D 重建與訓練；遮罩模型可能需額外下載，遠端 viewer 應使用 SSH 轉送。詳見 [[harry7557558-spirula-studio]]。

- [[cloudflare-quiche]] — Cloudflare 以 Rust 實作的 QUIC 與 HTTP/3 協定函式庫。

- **RustFS** → 自架 S3 相容物件儲存，需核對 API、磁碟拓撲與金鑰管理限制。詳見 [[rustfs-rustfs]]。

- **Cilium** → 自架 Kubernetes 的網路與政策底座，並非 LLM runtime。詳見 [[cilium-cilium]]。
- **Coder** → 以 Terraform 管理開發工作區與控制平面 Coding Agent。詳見 [[coder-coder]]。
- **Octop** → 單程序整合多使用者助理、IM、cron 與資料庫；自架不代表模型 API 不外連。詳見 [[TencentCloud-Octop]]。

- **LibreChat** → 用 Docker Compose 自架多使用者聊天與 Agent 平台；應用自架與模型本地推論是兩件事，外部 API、MCP 和程式執行仍需設定資料及權限邊界。詳見 [[danny-avila-LibreChat]]。

- **Ever Gauzy** → Docker／Server／Desktop 企業管理平台，demo 與正式部署的秘密值及基礎設施需求不同。
  👉 詳見 [[ever-co-ever-gauzy]]
- **DeskcommCRM** → VPS 部署 WhatsApp AI CRM；主要安裝流程仍依賴 Supabase 與模型 API，自架不等於離線。
  👉 詳見 [[melgarafael-DeskcommCRM]]

- **Sonarr** → 自架劇集 PVR，需管理下載器與媒體庫之間的路徑、群組權限及內容授權。
  👉 詳見 [[Sonarr-Sonarr]]

- **Magnitude** → 依本機硬體推薦與調校 GGUF 模型，讓既有 Coding Agent 以離線推論服務執行
  👉 詳見 [[magnitudedev-magnitude\|Magnitude]]
- **prompts.chat** → 以 Docker Compose 自架可搜尋的 Prompt 網站、資料與 Agent 存取介面
  👉 詳見 [[f-prompts.chat\|prompts.chat]]
- **FreeLLMAPI** → 在本機以 Docker、桌面 App 或 Node.js 執行多供應商 Gateway，供應商金鑰加密存於本地 SQLite
  👉 詳見 [[tashfeenahmed-freellmapi\|FreeLLMAPI]]
- **claude-obsidian** → 把知識留在使用者擁有的 Markdown vault，網路外連與遠端模型能力需明確同意
  👉 詳見 [[AgriciDaniel-claude-obsidian\|claude-obsidian]]
- **Open WebUI** → 自架 LLM 平台，Docker 一鍵部署，整合 Ollama 本地模型
  👉 詳見 [[open-webui-open-webui\|Open WebUI]]
- **Jellyfin** → 開源媒體串流伺服器，自架電影、音樂、電視節目
  👉 詳見 [[jellyfin-jellyfin\|Jellyfin]]
- **Paperless-ngx** → 自架文件管理系統，OCR 自動分類歸檔
  👉 詳見 [[paperless-ngx-paperless-ngx\|Paperless-ngx]]
- **Plane** → 開源專案管理，Jira 替代品，Docker/K8s 自架
  👉 詳見 [[makeplane-plane\|Plane]]
- **Frigate NVR** → 自架 NVR 監控系統，邊緣 AI 物件偵測
  👉 詳見 [[blakeblackshear-frigate\|Frigate NVR]]
- **FreeDomain** → 免費域名資源，降低自架服務的基礎設施門檻
  👉 詳見 [[DigitalPlatDev-FreeDomain\|FreeDomain]]
- **oMLX** → 在 Apple Silicon Mac 自架 OpenAI/Anthropic-compatible LLM endpoint，並以本機選單列與 Web 管理台營運
  👉 詳見 [[jundot-omlx\|oMLX]]
- **Ghost** → 可用 Ghost CLI 自架專業出版、會員與 newsletter 平台，也可改用官方代管
  👉 詳見 [[TryGhost-Ghost\|Ghost]]
- **Sub2API** → 以 Docker Compose 或 systemd 自架訂閱配額型 AI API Gateway
  👉 詳見 [[Wei-Shaw-sub2api\|Sub2API]]
- **free-for.dev** → 提供代管免費層清單，可用來比較 SaaS 與自行架設的成本界線
  👉 詳見 [[ripienaar-free-for-dev\|free-for.dev]]
- **Vaultwarden** → 以輕量 Rust 伺服器相容 Bitwarden clients，自行掌控密碼庫資料、更新與備份
  👉 詳見 [[dani-garcia-vaultwarden\|Vaultwarden]]
- **Hister** → 在本機或自有伺服器保存瀏覽網頁與檔案全文索引，並提供 Web、CLI 與 MCP 搜尋
  👉 詳見 [[asciimoo-hister]]

- **Nitter** → 以 Nim、Valkey／Redis、Docker 與反向代理自架隱私 Twitter／X 前端；目前已封存
  👉 詳見 [[zedeus-nitter]]

- **VoiceStudio** → 將語音模型、專案、輸出與 API 預設保留在本機的語音工作站
  👉 詳見 [[debpalash-VoiceStudio\|VoiceStudio]]
- **portless** → 本機管理 reverse proxy、可信 CA 與具名開發路由
  👉 詳見 [[vercel-labs-portless\|portless]]
- **Strata** → 免帳號在自己電腦跑大型 MoE 模型，提供 OpenAI／Anthropic 相容 API 給 Coding Agent。
  👉 詳見 [[Niko1221-Strata]]
- **wacrm** → fork 後自架的 WhatsApp CRM 模板，資料放自己的 Supabase；WhatsApp 仍走 Meta 官方 Cloud API。
  👉 詳見 [[ArnasDon-wacrm]]
- **Trivy** → 自架 AI 服務上線前掃描容器映像的 CVE、錯誤設定與外洩 secrets
  👉 詳見 [[aquasecurity-trivy\|Trivy]]
- **Fiber** → Express 風格的 Go Web 框架，內建 SSE／WebSocket／限流，適合寫模型服務前的輕量 API 層
  👉 詳見 [[gofiber-fiber\|Fiber]]
- **echo-dot-assist** → 本地 Home Assistant 語音衛星，簽章 OTA 更新＋自測失敗自動回滾
  👉 詳見 [[Gamer92000-echo-dot-assist\|echo-dot-assist]]
- **Arman VPN** → Linux Core 版提供 SOCKS5／HTTP proxy、Web 面板與 Docker 映像
  👉 詳見 [[armanlife-arman-vpn-client\|Arman VPN]]

## 相關概念

- [[toeverything-AFFiNE]] — 整合文件、無邊畫布與 AI 的 local-first 知識工作空間。
- [[nginx-nginx]] — 提供 Web、反向代理、負載平衡與快取的基礎設施，非 LLM 專用工具。
- [[XiaoYouChR-Ghost-Downloader-3]] — 多協議、跨平台的下載工具，可支援知識素材蒐集但不是 LLM 框架。

- [[self-hosted\|自架 AI 平台]] — 專注於 AI 服務的自架
- [[open-source-business\|開源商業模式]] — 開源專案的商業化策略
- [[privacy\|隱私]] — 自架的核心驅動力
- [[free-domain\|免費域名]] — 降低自架服務對外存取門檻
- [[media-streaming\|媒體串流]] — 自架娛樂基礎設施
- [[TryGhost-Ghost\|Ghost]] — 兼具自架控制權與官方 SaaS 的出版平台
- [[asciimoo-hister]] — 自架個人全文搜尋與瀏覽歷史索引
- [[magnitudedev-magnitude\|Magnitude]] — 硬體感知、可離線的本地模型推論服務
- [[f-prompts.chat\|prompts.chat]] — 可自行部署的開源 Prompt 資料庫

- [[prometheus-prometheus]] — 以多維時間序列、PromQL 與 HTTP 拉取模型進行系統監控。
- [[helm-helm]] — Kubernetes 套件管理器，用 Chart 安裝、升級與回滾自架服務。
- [[goharbor-harbor]] — 自架 OCI 映像倉庫，含 RBAC、弱點掃描與跨倉庫同步。
- [[grafana-loki]] — 只索引 label 的自架日誌聚合系統。
- [[rancher-rancher]] — 多叢集 Kubernetes 管理平台。

- [[rails-rails]] — 以 MVC 組織資料庫驅動 Web 應用的 Ruby 全端框架。
- [[langbot-app-LangBot]] — 自架多平台 IM AI 機器人，一行安裝或 Docker Compose。
- [[PurpleDoubleD-locally-uncensored]] — 免 Docker 的一站式本地 AI 桌面 App（聊天／生圖影片／Coding Agent）。

## 來源

- [[amadeusprotocol-node\|Amadeus Protocol Node]] — 在 Linux 主機自行建置、調校並以 systemd 維運實驗性節點

- 自架專案頁面彙整
- Awesome Self-Hosted 列表
- Docker 部署實務