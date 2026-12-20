---
title: Knolo
slug: HiveForensics-AI-knolo-core
created: '2026-12-20'
updated: '2026-12-20'
stars: 463
language: zh-TW
topics:
- llm-knowledge-base
- MCP
- rag
- Context-Database
- AI-Agent
---

# Knolo

> ⭐463 · 讓 AI Agent 彼此分享知識的開源框架：把知識打包成可攜、可驗證的「Knowledge Image」，以 digest 釘選、透過 MCP 在本機掛載，查詢附收據證明用了哪些證據；本地優先、確定性、不需向量資料庫。

## 快速導航

- 📚 [[llm-knowledge-base]] — 把知識庫變成可檢查、可遷移的資產，而非鎖在應用程式裡的 context
- 🔌 [[MCP]] — `@knolo/mcp` 以唯讀 stdio MCP 伺服器提供釘選的 Knowledge Image
- 🔎 [[rag]] — 確定性詞彙檢索＋「最小證據集」檢索（KAR），取代不透明的 embedding 召回
- 🗄 [[Context-Database]] — 以 commit、root、snapshot 管理 Agent 的知識狀態

## 是什麼

Knolo 由 Hive Forensics AI 開發、Apache-2.0 授權。核心想法是：一個 Agent 把知識打包成檔案（Knowledge Image），另一個 Agent 在自己的機器上掛載它；「釘選」就是這個檔案的 digest。每次查詢回傳一個 receipt id 與 state root，收據留在執行查詢的機器上，下一個 Agent 可以比對掛載的映像是否與釘選值一致。Knolo 本身**不呼叫模型、也不執行 Agent**——模型推論、網路、憑證、外部副作用都由宿主應用負責。

V5 Knowledge Image 是一個有界的位元組容器：雙 superblock 與世代式還原、不可變的物件／事件段、記錄 parent／object／event／policy／runtime 等 root 的 commit、每段的邊界與 SHA-256 digest，並且對截斷、偏移錯誤、重疊段、digest 不符等情況「fail-closed」。V1–V4 舊格式可先驗證，再確定性遷移成 V5 genesis image 並產出遷移收據。

V6（目前 6.2.x）在其上加入 **KAR**：針對一個命題，在宣告的計畫下取回「最小適用證據集」，把支持、反對、限定、時間適用性與權威分類型化，結果可重播。官方特別強調語意界線：`SATISFIED` 只代表宣告的證據需求被滿足，**不代表命題被證明**；驗證通過也不代表答案為真。6.1 加入可驗證的知識組合（composition），6.2 加入 Cortex（附可驗證 trace 的有界證據檢索）。

## 核心特色

- **可攜的 Knowledge Image**：把來源、chunk、claim、agent、metadata 打包成單一可複製、可比對的檔案，而非專有資料庫匯出。
- **可驗證狀態**：確定性 CBOR 編碼、domain-separated `knolo:<domain>:v1` SHA-256 root、commit 歷史；TypeScript 與 Rust 共用 golden vectors。
- **可追溯回答**：查詢保留來源／chunk／claim／引用身分，輸出確定性收據（`knolo receipt export / verify / cite`）。
- **KAR 最小證據檢索**：Committed Evidence Graph（由 CEG Source 編譯）＋證據覆蓋率報告，標出哪些需求已滿足、哪些是缺口。
- **MCP 掛載**：`claude mcp add knolo -- npx -y @knolo/mcp@0.2.5 --config ...` 即可讓 Claude Code 等客戶端唯讀查詢釘選映像。
- **Knolo Hub**：`knolo search / add / publish` 發佈與安裝知識包，安裝前驗證 manifest、Blob bytes、digest 與結構，記錄於 `knolo.lock.json`。
- **Reflex 行為包**：`@knolo/reflex` 把程序、限制與 context 選擇打包成可驗證的 behavior pack，回傳選取 ID 與 token 計量收據。
- **多 runtime**：TypeScript（完整）、Rust（V5 驗證與 KAR 評估）、Python（唯讀驗證／查詢）、LangChain／LlamaIndex 轉接器、Ollama 本地語意外掛。

## 怎麼用

### 建立應用與檢查映像

```bash
npx create-knolo-app my-knowledge-app
cd my-knowledge-app && npm install && npm run dev

npm run knolo -- v5 info ./dist/knowledge.v5
npm run knolo -- v5 health ./dist/knowledge.v5
```

### 從 Hub 安裝知識包並提問

```bash
npm install -g @knolo/cli
knolo search "refund policy"
knolo add acme/refund-policy@1.2.0
knolo ask "what is the refund window?" --model llama3.2   # 預設走本機 Ollama
knolo ask "..." --evidence                                # 只印出引用片段、不呼叫模型
```

### 以 MCP 掛到 Claude Code

```bash
claude mcp add knolo -- npx -y @knolo/mcp@0.2.5 --config /absolute/knolo-mcp.json
```

### 使用界線

- 專案仍很新（463 stars），套件版本線複雜（core 6.2.6、CLI 6.2.12、Rust／ICP 停在 5.5.1），採用前先確認各套件版本支援的功能。
- Domain Packs（合約、政策、營運）成熟度標為 `review-required`，需人工審核才能視為有效語意。
- 收據是**完整性檢查**，不是事實查核；最終正確性仍須人工或其他驗證流程把關。

## 跟其他方案的關係

| 方案 | Stars | 類型 | 檢索方式 | 可驗證性 |
|------|-------|------|----------|----------|
| **Knolo** | ⭐463 | 可攜知識映像＋證據收據 | 確定性詞彙＋KAR 最小證據集 | digest 釘選、state root、收據 |
| [[volcengine-OpenViking\\|OpenViking]] | ⭐26.6k | 檔案系統式 Context DB | L0/L1/L2 分層載入＋語意 | 無密碼學驗證 |
| [[garrytan-gbrain\\|GBrain]] | ⭐32k | 跨 Agent 記憶 | keyless 檢索＋合成 | 可溯源、可修正 |
| [[hindsightai-hindsight\\|Hindsight]] | ⭐68k | 會學習的 Agent 記憶 | retain／recall／reflect | 保留證據的 observations |
| [[ragflow\\|RAGFlow]] | ⭐84.8k | RAG 引擎 | 向量＋全文混合 | 引用溯源，非確定性 |
| [[upstash-context7\\|Context7]] | ⭐54.8k | MCP 文件查詢 | 托管索引 | 無 |

Knolo 的差異在於把「知識」當成像容器映像一樣的**可版本化、可簽章、可重播產物**，適合合規、離線、多 Agent 交接等需要證明「用了哪份知識」的情境；若只要快速語意搜尋，傳統 RAG／向量資料庫更簡單。

← [[llm-knowledge-base]] · [[MCP]] · [[rag]] · [[Context-Database]] · [[AI-Agent]] · [[volcengine-OpenViking]] · [[garrytan-gbrain]]

## 來源

- GitHub: <https://github.com/HiveForensics-AI/knolo-core>
- 官網：<https://knolo.org>
- KAR-1 論文（預印本）：ResearchGate「KAR-1: Frontier-Constrained Minimum Evidence Retrieval over Committed Knowledge Images」
- 原始 README: `raw/2026-12-20-HiveForensics-AI-knolo-core.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | [HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core) |
| Stars | ⭐463（2026-12-20 快照） |
| License | Apache-2.0 |
| Language | JavaScript／TypeScript（另有 Rust、Python） |
| 版本 | Knolo 6.2.0（@knolo/core 6.2.6）；GitHub 最新 release tag v5.5.1 |
| 收錄日期 | 2026-12-20 |
