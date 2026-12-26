---
title: "Arman VPN"
slug: armanlife-arman-vpn-client
created: 2026-12-26
updated: 2026-12-26
stars: 2489
language: Go
topics: ["privacy", "self-hosted", "vpn", "censorship-circumvention"]
---

# Arman VPN

> ⭐2.5k · 非官方 Firefox VPN 客戶端：用自己的 Mozilla 帳號，走 Mozilla 在 Fastly 上的伺服器，以 HTTP/1.1／2／3（MASQUE）通道翻牆；Android／Windows／macOS／Linux、每帳號每月 50 GB 免費，附 uTLS 偽裝、分流、TLS 分段與 Docker 伺服器版；非 LLM。

## 快速導航

- 🔒 [[privacy]] — 加密 DNS（DoH）、帳號密碼與 token 只留在裝置上
- 🏠 [[self-hosted]] — Linux Core 版可當 SOCKS5／HTTP proxy 伺服器，附 Web 管理面板與 Docker 映像
- 🌐 [[tailscale-tailcat|Tailcat]] — 同屬網路連線工具，但定位是私有網路而非出口 VPN

## 是什麼

Arman VPN 是一個**獨立的非官方客戶端**，讓使用者用自己的 Firefox（Mozilla）帳號連上 Mozilla 的 VPN 伺服器，而那些伺服器跑在 Fastly 的基礎設施上。流量透過安全的 HTTP/1.1、HTTP/2、HTTP/3 通道傳送（topics 標示為 MASQUE，也就是把 VPN 封包包在 HTTP/QUIC 裡），每個 Firefox 帳號每月有 50 GB 免費額度，沒有廣告。作者明確聲明它不是 Mozilla 產品，Mozilla 與 Fastly 都沒有參與。

從致謝清單（Iran-v2ray-rules、iran-hosted-domains）、波斯文 README 與 Telegram 社群可以看出，它主要服務**網路審查嚴格地區**的使用者。所以除了一般 VPN 功能，它花很多力氣在「連得上」：連線 Mozilla 時以 uTLS 模擬 Firefox 自己的 TLS 指紋、網路封鎖時可用 TLS 分段、上游 SOCKS5 proxy 或自架 relay 伺服器。

架構上是 Flutter 介面＋Go 核心（quic-go、uTLS、sing-tun、gVisor、hev-socks5-tunnel）。桌面與手機用 App；Linux 伺服器則有 Core 版，提供 Web 面板（`http://SERVER-IP:10820/app/`）與 SOCKS5／HTTP proxy（port 10810），也能透過 `sudo arman-vpn` 終端選單或 Docker 管理，還支援 OpenWrt 路由器。

## 核心特色

- **跨平台**：Android（含 Android TV 遙控器操作）、Windows、macOS、Linux（AppImage／deb／rpm）、OpenWrt、Docker。
- **免費 Mozilla 伺服器**：每帳號每月 50 GB，可 ping 測試選國家或自動選最佳節點，多帳號管理。
- **HTTP/1.1／2／3 通道**：MASQUE 式傳輸，看起來像一般 HTTPS／QUIC 流量。
- **抗封鎖**：uTLS 模擬 Firefox 指紋、TLS fragmentation、上游 SOCKS5、自架 relay。
- **智慧分流**：指定網站與 App 不走 VPN（split tunneling），內建伊朗本地網域規則。
- **進階網路設定**：IPv4／IPv6／雙堆疊、自訂 MTU、DNS over HTTPS。
- **伺服器版**：Web 面板、SOCKS5／HTTP proxy、帳號與設定一鍵備份匯入、自動更新、15 種語言。

## 怎麼用

桌面／手機直接從 Release 下載對應安裝檔（Android 不確定就選 Universal APK）。Linux／macOS 一行安裝：

```bash
curl -fsSL https://raw.githubusercontent.com/armanlife/arman-vpn-client/main/install.sh | bash
sudo arman-vpn             # 開啟管理選單
sudo arman-vpn add-account # 加入 Firefox 帳號
```

伺服器用 Docker：

```bash
docker run -d --name arman-vpn --restart unless-stopped \
  -p 10820:10820 -p 127.0.0.1:10810:10810 \
  -v arman-vpn:/var/lib/arman-vpn \
  ghcr.io/armanlife/arman-vpn-client:latest
```

⚠️ 限制：Mozilla 伺服器 TCP 只放行 80／443／8080／8443（郵件、SSH 22 不通，GitHub SSH 走 443 例外），UDP 只放行 80、443、3478、8080、8443 與 49152–65534。使用非官方客戶端連 Mozilla 服務可能違反其服務條款，帳號額度與可用性由 Mozilla 決定；`curl | bash` 安裝前請先讀過腳本。本頁依 README 整理，未實機測試。

## 跟其他方案的關係

| 方案 | 定位 | 與 Arman VPN 的差異 |
|---|---|---|
| Arman VPN | 非官方 Mozilla VPN 客戶端 | 免費借用 Mozilla／Fastly 出口，主打抗審查 |
| Mozilla VPN（官方） | 付費 VPN（WireGuard／Mullvad 節點） | 官方訂閱制；Arman 用 Firefox 帳號免費額度 |
| v2ray／sing-box 類工具 | 通用代理核心 | 需要自己準備伺服器；Arman 直接用 Mozilla 伺服器 |
| [[tailscale-tailcat\|Tailcat]]／Tailscale | 私有 mesh 網路 | 解決「連回自己的設備」，不是對外翻牆 |
| [[privacy]] 類工具 | 隱私保護 | Arman 只換出口，不提供匿名性保證 |

← [[privacy]] · [[self-hosted]] · [[tailscale-tailcat]]

## 來源

- GitHub：https://github.com/armanlife/arman-vpn-client
- Docker 指南：https://github.com/armanlife/arman-vpn-client/blob/main/docs/DOCKER.md
- OpenWrt 指南：https://github.com/armanlife/arman-vpn-client/blob/main/docs/OPENWRT.md
- Raw 檔案：`raw/2026-12-26-armanlife-arman-vpn-client.md`
- API metadata：`raw/2026-12-26-armanlife-arman-vpn-client.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/armanlife/arman-vpn-client |
| **Stars** | ⭐2,489 |
| **License** | GPL-3.0 |
| **Language** | Go（核心）＋ Flutter（介面） |
| **最新版本** | v1.0.24（2026-12-09） |
| **收錄日期** | 2026-12-26 |
