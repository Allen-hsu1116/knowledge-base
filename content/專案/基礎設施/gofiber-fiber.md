---
title: Fiber
slug: gofiber-fiber
created: 2026-12-17
updated: 2026-12-17
stars: 40688
language: Go
topics:
  - go
  - web-framework
  - rest-api
  - express
  - sse
---

# Fiber

> ⭐40.7k · 受 Express.js 啟發、建在 fasthttp 上的 Go Web 框架：追求極致效能與零配置記憶體，API 對 Node.js 開發者很親切，內建路由、middleware、WebSocket、SSE 與限流；屬通用後端基礎設施，非 LLM 專用工具。

## 快速導航

- 🔗 [[JetBrains-go-modern-guidelines]] — 讓 Coding Agent 寫出現代 Go 的 Skill
- 🔗 [[weave-os-router]] — 同樣用 Go 寫的 LLM 模型路由代理
- 🔗 [[nginx-nginx]] — 常放在 Fiber 服務前的反向代理
- 🔗 [[caddyserver-caddy]] — 自動 HTTPS 的 Go 反向代理
- 🔗 [[self-hosted]] — 自架 AI 服務的 API 層選擇

## 是什麼

Fiber 是 gofiber 組織維護的 Go Web 框架，靈感直接來自 Node.js 生態最流行的 Express。官方的設計哲學是「極簡、遵循 UNIX 之道」，目標是讓從 Node.js 轉到 Go 的開發者幾乎不用重新學習：`app.Get("/", handler)`、`app.Use(middleware)`、`c.Next()` 這些寫法都跟 Express 很像，同時享有 Go 的原生效能。

效能是 Fiber 的招牌。它底層使用 fasthttp 而非標準庫 `net/http`，並強調 **Zero Allocation**：`fiber.Ctx` 回傳的值預設不是 immutable，會在請求之間被重複使用，所以只能在 handler 內使用、不能保留參照——這是換取低記憶體與高吞吐的代價。官方引用 TechEmpower benchmark（plaintext、JSON）展示其表現。目前主線是 v3（需 Go 1.26 以上），提供 Fiber CLI 的 `fiber migrate --to v3` 協助從 v2 升級，v3 也會自動轉接常見的 `net/http` handler 形狀，另有 adaptor middleware 橋接整個 `net/http` app。

收錄原因是它在 GitHub Trending。對 LLM 應用來說，Fiber 是寫 API gateway、Agent 後端或 OpenAI 相容代理的常見選擇之一：內建 Server-Sent Events 支援（LLM 串流輸出常用 SSE）、WebSocket、Rate Limiter 等 middleware，加上 Go 單一 binary 好部署，很適合做模型服務前面那層薄而快的 API。

## 核心特色

- **Express 風格 API**：路由、群組、middleware、`Next()` 與 Express 幾乎一致，Node.js 開發者上手快。
- **極致效能與低記憶體**：基於 fasthttp，Zero Allocation 設計，官方以 TechEmpower benchmark 展示吞吐。
- **豐富內建 middleware**：Logger、CORS、Recover、Limiter（限流）、Static、Trusted Proxy 等，另有外部 middleware 與 contrib 生態。
- **即時通訊**：WebSocket、Socket.io 與 Server-Sent Events，可直接做 LLM 串流回應。
- **模板引擎**：透過 gofiber/template 支援多種 view engine。
- **`net/http` 相容**：v3 自動轉接常見 `net/http` handler，搭配 adaptor middleware 可橋接現有生態。
- **升級工具**：Fiber CLI `fiber migrate --to v3` 自動遷移 v2 專案。

## 怎麼用

### 安裝

```bash
# 需要 Go 1.26 以上
go mod init github.com/your/repo
go get -u github.com/gofiber/fiber/v3
```

### Hello World

```go
package main

import (
    "log"

    "github.com/gofiber/fiber/v3"
)

func main() {
    app := fiber.New()

    app.Get("/", func(c fiber.Ctx) error {
        return c.SendString("Hello, World 👋!")
    })

    log.Fatal(app.Listen(":3000"))
}
```

### 從 v2 升級

```bash
go install github.com/gofiber/cli/fiber@latest
fiber migrate --to v3
```

> 本頁指令依官方 README 整理，收錄時未在本機實際執行。注意 Zero Allocation：handler 回傳後不可保留從 `fiber.Ctx` 取得的值。

## 跟其他方案的關係

| 方案 | 語言 | HTTP 底層 | 定位 |
|------|------|----------|------|
| **Fiber** | Go | fasthttp | Express 風格、極致效能 |
| Gin | Go | net/http | 最普及的 Go Web 框架，生態最大 |
| Echo | Go | net/http | 精簡高效、內建 middleware 豐富 |
| Express | Node.js | Node http | Fiber 的靈感來源 |
| FastAPI | Python | ASGI（Starlette） | Python AI 服務最常見的 API 框架 |

此比較為依各專案公開說明整理的編輯分析，非實測。Fiber 走 fasthttp 換取效能，代價是與 `net/http` 生態並非完全相容、且有 Zero Allocation 的使用限制；Gin／Echo 相容性較好。若 AI 服務本身用 Python 寫，FastAPI 仍是主流；Fiber 較適合用 Go 寫 gateway、代理或高併發的周邊服務。

← [[self-hosted]] · [[JetBrains-go-modern-guidelines]] · [[weave-os-router]] · [[nginx-nginx]] · [[caddyserver-caddy]]

## 來源

- GitHub: <https://github.com/gofiber/fiber>
- 官網：<https://gofiber.io>
- 文件：<https://docs.gofiber.io>
- 原始 README: `raw/2026-12-17-gofiber-fiber.md`
- Metadata: `raw/2026-12-17-gofiber-fiber.metadata.json`

---

| 項目 | 值 |
|------|-----|
| GitHub | [gofiber/fiber](https://github.com/gofiber/fiber) |
| Stars | ⭐40,688（2026-12-17 快照） |
| License | MIT |
| Language | Go |
| 最新版本 | v3.8.0（2026-12-14） |
| 收錄日期 | 2026-12-17 |
