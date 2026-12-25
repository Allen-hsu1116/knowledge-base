---
title: Monty
slug: pydantic-monty
created: '2026-12-25'
updated: '2026-12-25'
stars: 9860
language: Rust
topics:
- sandbox
- AI-Agent
- MCP
- harness-engineering
---

# Monty

> ⭐9.9k · Pydantic 用 Rust 重寫的「給 AI 寫的程式碼專用」安全 Python 直譯器：沙箱裡沒有檔案系統、環境變數與網路，只能呼叫你傳進去的函式；從預熱池取一個沙箱 <1 ms（容器沙箱服務約 1500 ms），是 Pydantic AI「Code Mode」的執行底座。

## 快速導航

- 🧱 [[sandbox]] — 語言層級沙箱：不靠容器或 VM，而是直譯器本身就沒有危險能力
- 🤖 [[AI-Agent]] — 讓 Agent 用寫 Python 取代一連串 tool call（Code Mode）
- 🧰 [[harness-engineering]] — 「讓模型寫程式碼來呼叫工具」是 harness 設計的重要選項
- 🛡 [[anthropics-sandbox-runtime\|Sandbox Runtime]] · [[cubesandbox\|CubeSandbox]] — OS 層與 MicroVM 層的沙箱對照

## 是什麼

Monty 是 Pydantic 團隊（就是做 Pydantic 驗證庫、Pydantic AI、Logfire 的那家）開源的 Python 子集直譯器，用 Rust 撰寫，專門執行 LLM 生成的程式碼。它的出發點是：Agent 越來越常「寫一段程式碼來完成任務」，但為此開一個 Docker 容器或呼叫雲端沙箱服務，延遲、複雜度與成本都太高。

Monty 的安全模型是**能力為零、明確授權**：沙箱裡根本不存在檔案系統、環境變數和網路，程式碼只能透過宿主傳進去的函式（`external_lookup`）與掛載點接觸外界。例如模型寫 `nutrition('chocolate bar')`，這個函式實際在宿主執行，沙箱只看得到回傳值。再加上資源限制與快照（snapshot）機制，就能在同一程序內安全、快速地跑大量 AI 程式碼。

它有兩種形態：**OSS Monty**（MIT，支援 Python 3.15 語法子集，以 Python／JavaScript／Rust 套件發佈）與 **Agent Sandboxes**（同一套 worker 託管在 Pydantic Logfire，網路來回約 20 ms，每次執行都有 trace）。社群也做了 Go（gomonty）與 Dart／Flutter（dart_monty）綁定。

## 核心特色

- **極低延遲**：從執行中的 pool 取沙箱 <1 ms；託管版約 20 ms；對比容器型沙箱服務約 1500 ms。
- **預設什麼都不能做**：沒有 FS、env、network，宿主只透過函式與 mounts 暴露必要能力，攻擊面極小。
- **三語言套件**：`uv add pydantic-monty`、`npm install @pydantic/monty`、`cargo add monty`，可直接嵌進 Python／Node／Rust 應用。
- **資源限制與快照**：可限制執行資源，並把執行狀態存成 snapshot 後續接著跑（適合「暫停等外部函式結果」的 Agent 流程）。
- **Code Mode 引擎**：在 [Pydantic AI](https://github.com/pydantic/pydantic-ai) 中讓模型一次寫一段程式組合多個工具，取代多輪 tool call 來回。
- **Python 子集**：不是完整 CPython，有明確的語法／標準庫限制清單，換來可控與安全。

## 怎麼用

```bash
uv add pydantic-monty        # Python
npm install @pydantic/monty  # JavaScript / TypeScript
cargo add monty              # Rust
```

```python
from pydantic_monty import Monty

code = """
kcal = nutrition('chocolate bar')['kcal']
hours = kcal * 4184 / (bulb_watts * 3600)
print(f'a chocolate bar powers a {bulb_watts} W bulb for {hours:.1f} hours')
"""

with Monty() as pool:                 # 預熱的沙箱池
    with pool.checkout() as session:  # 取一個 <1 ms
        session.feed_run(
            code,
            inputs={'bulb_watts': 10},                              # 注入變數
            external_lookup={'nutrition': lambda food: {'kcal': 230}},  # 在宿主跑的函式
        )
        #> a chocolate bar powers a 10 W bulb for 26.7 hours
```

使用要點：

- 它只跑 **Python 子集**；要 `pip install` 任意套件、跑完整系統指令的情境，仍要用容器／VM 沙箱。
- 安全邊界在「你傳進去的函式」：函式本身若能寫檔、打網路，等於把能力交給模型，要自己做權限檢查。
- 官方文件有安全模型、資源限制、snapshot 與替代方案比較：<https://pydantic.dev/docs/monty/>

## 跟其他方案的關係

| 方案 | Stars | 隔離層級 | 啟動延遲 | 能跑什麼 | 特點 |
|------|-------|----------|----------|----------|------|
| **Monty** | ⭐9.9k | 語言／直譯器層 | <1 ms | Python 子集＋宿主函式 | 零能力預設、Code Mode、Rust |
| [[anthropics-sandbox-runtime\|Sandbox Runtime]] | ⭐8.4k | OS 層（Seatbelt／bubblewrap） | 毫秒級 | 任意程序 | 檔案＋網路白名單，Claude Code 在用 |
| [[cubesandbox\|CubeSandbox]] | ⭐5.2k | KVM MicroVM＋eBPF | <60 ms | 完整 OS | 強隔離、可大規模 |
| [[volcengine-OpenSandbox\|OpenSandbox]] | ⭐10.4k | Docker／K8s 容器 | 秒級 | 完整環境 | 多語言 SDK |
| [[NVIDIA-OpenShell\|OpenShell]] | ⭐10.6k | 容器＋執行期政策 | 秒級 | Agent 整個工作環境 | 憑證代理、政策審查 |

簡單說：沙箱可以分三層——**語言層**（Monty：直譯器本身沒危險能力，最快最輕，但只能跑受限 Python）、**OS 層**（Sandbox Runtime：真程序，但檔案與網路被限制）、**VM／容器層**（CubeSandbox、OpenSandbox：完整環境，最重最強）。如果 Agent 只是要「寫一段程式碼組合幾個工具、算點東西」，Monty 這種輕量方案的延遲與成本優勢非常明顯。

## 相關概念

← [[sandbox]] · [[AI-Agent]] · [[harness-engineering]] · [[MCP]] · [[prompt-security]]

## 來源

- GitHub: <https://github.com/pydantic/monty>
- 文件：<https://pydantic.dev/docs/monty/>
- 原始 README: `raw/2026-12-25-pydantic-monty.md`
- Metadata: `raw/2026-12-25-pydantic-monty.metadata.json`

---

| 項目 | 值 |
|------|-----|
| GitHub | [pydantic/monty](https://github.com/pydantic/monty) |
| Stars | ⭐9,860（2026-12-25 快照） |
| License | MIT |
| Language | Rust |
| 最新版本 | v1.7.0（2026-11-24） |
| 建立日期 | 2023-05-28（repo 建立時間） |
| 收錄日期 | 2026-12-25 |
