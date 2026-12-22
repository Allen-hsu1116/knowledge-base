---
title: 3FS（Fire-Flyer File System）
slug: deepseek-ai-3FS
created: '2026-12-22'
updated: '2026-12-22'
stars: 11604
language: zh-TW
topics:
- kv-cache
- 模型推論與部署
- self-hosted
- LLM
---

# 3FS（Fire-Flyer File System）

> ⭐11.6k · DeepSeek 開源的 AI 專用分散式檔案系統：以 SSD＋RDMA 組成解耦式共享儲存，CRAQ 強一致性，同時扛訓練資料載入、checkpoint 與推論 KVCache；vnext 分支新增 erasure coding 與專用 KVCache 客戶端。

## 快速導航

- 🧠 [[kv-cache]] — 把 KVCache 從 DRAM 下放到 SSD 叢集，300 節點存 ~100 PiB
- 🚀 [[模型推論與部署]] — DeepSeek 正式服務的底層儲存，TTFT 與成本的關鍵
- 🏠 [[self-hosted]] — 可用 Docker／systemd 自建，但門檻是資料中心等級硬體
- 🤖 [[LLM]] — 支撐大模型訓練、後訓練與評測的資料層

## 是什麼

3FS（Fire-Flyer File System）是 DeepSeek 在 2025 年 2 月「開源週」釋出的高效能分散式檔案系統，MIT 授權，以 C++ 為主、部分元件（chunk engine、WebUI、trash CLI）用 Rust。它的設計目標很直接：讓成千上萬顆 SSD 的吞吐量與數百台儲存節點的網路頻寬，以「不在乎資料在哪台機器」（locality-oblivious）的方式提供給 AI 訓練與推論工作負載使用。

架構上採**解耦式設計**：元資料服務是無狀態的，後端交給 FoundationDB 這類交易式 KV store；資料面以 Chain Replication with Apportioned Queries（CRAQ）達成強一致性，讓應用端程式碼可以照一般檔案語意思考。介面同時提供 FUSE 掛載、USRBIO（使用者空間 ring-based I/O，繞過 FUSE 開銷）、原生 filesystem／blob 客戶端與 Python 綁定。目前預設分支 `vnext` 相比 `main` 新增了 **erasure coding（EC）** 與直接走 chunk API 的 **KVCache client**，不再把 KVCache 當成一般檔案存放。

它在知識庫中的價值是「LLM 推論成本背後的儲存層」：DeepSeek 公開的數據顯示，一個 300 節點的專用 3FS 存了約 100 PiB 的 KVCache，平均讀取 6.3 TiB/s、中位延遲 14.7 ms，讓 DeepSeek-V4-Flash／Pro 的 KVCache 命中率維持在 95%～97.6%、TTL 達數天——這正是 DeepSeek API「快取命中折扣」得以成立的基礎。不過這是一套資料中心基礎設施，不是個人或小團隊能隨手部署的工具。

## 核心特色

- **解耦式架構**：數千顆 SSD 與數百節點的頻寬整合成單一共享儲存池，計算節點不需關心資料位置。
- **強一致性（CRAQ）**：鏈式複製＋分攤查詢，讀可以分散到鏈上各節點，寫保持強一致，簡化應用邏輯。
- **熟悉的檔案介面**：無狀態元資料服務＋FoundationDB，不用學新的儲存 API；另有 USRBIO 高效能 I/O 與 blob KV 客戶端。
- **四種 AI 工作負載**：資料前處理（大量中間產物）、Dataloader（免預取／shuffle 的隨機存取）、高吞吐平行 checkpoint、推論 KVCache（取代昂貴 DRAM 快取）。
- **Erasure Coding（vnext）**：相較純副本更省容量，KVCache demo 同時展示鏈式複製與 EC 兩種寫法。
- **實測數據**：240 節點生產叢集平均讀 0.96 TiB/s、峰值 4.67 TiB/s；checkpoint 每 20 分鐘寫入爆發約 3 TiB/s。
- **完整維運工具**：Grafana＋ClickHouse 監控、WebUI、trash CLI、資料擺放（data placement）規劃工具、元件化 Docker image。

## 怎麼用

```bash
# 取得原始碼（預設分支 vnext，含 EC 與 KVCache client）
git clone https://github.com/deepseek-ai/3FS.git
cd 3FS
git submodule update --init --recursive

# 建議用官方 Docker 建置環境（Ubuntu 24.04、clang-18、Rust）
docker build -f docker/Dockerfile.build-env -t 3fs-build-env:dev docker
docker run --rm -it -v "$PWD":/workspace -w /workspace 3fs-build-env:dev bash

# 在容器內建置（約需 32 GiB RAM、60 GiB 磁碟）
jobs=8
cmake -S . -B build \
      -DCMAKE_CXX_COMPILER=clang++-18 -DCMAKE_C_COMPILER=clang-18 \
      -DCMAKE_BUILD_TYPE=RelWithDebInfo \
      -DHF3FS_DEPENDENCY_BUILD_JOBS="$jobs" \
      -DHF3FS_SHUFFLE_METHOD=g++10 \
      -DBUILD_TESTING=OFF
cmake --build build -j "$jobs"

# 打包各元件 runtime image
docker/build-components.sh --build-dir build --tag dev
```

使用要點：

- 硬體需求：x86_64 需 SSE4.2＋AVX2，或 ARMv8-A＋LSE；真正發揮效能需要 RDMA 網卡與 NVMe SSD 叢集。
- 部署可選：單機 FUSE demo（`deploy/demo/fs`）、KVCache demo（`deploy/demo/kvcache`）、Docker Compose 或 systemd 裸機部署。
- `HF3FS_SHUFFLE_METHOD` 一旦選定就要固定，不同 `std::shuffle` 實作編出的 binary 可能彼此不相容。
- FoundationDB 需另外以官方 image 跑（x86_64 用 7.1.11、ARM64 用 7.3.68）。

## 跟其他方案的關係

| 方案 | Stars | 定位 | KVCache 角色 | 適用規模 |
|------|-------|------|--------------|----------|
| **3FS** | ⭐11.6k | AI 專用分散式檔案系統 | SSD 叢集層的超大容量 KVCache 儲存 | 資料中心（數百節點） |
| [[LMCache-LMCache\|LMCache]] | ⭐8.6k | 推論引擎 KV Cache 層 | 跨實例共享、分層卸載（可接各種後端） | 單機到叢集 |
| [[sgl-project-sglang\|SGLang]] | ⭐27.6k | LLM 推論引擎 | RadixAttention 前綴快取（GPU 記憶體內） | 單機到叢集 |
| [[kvcache-ai-ktransformers\|KTransformers]] | ⭐18.7k | CPU/GPU 異質推論 | 本機記憶體卸載 | 單機 |
| [[rustfs-rustfs\|RustFS]] | ⭐33.2k | S3 相容物件儲存 | 無（通用資料湖） | 通用 |

簡單說：LMCache／SGLang 決定「KV Cache 怎麼重用」，3FS 解決「重用不完的 KV Cache 放哪裡才夠大又夠快」。一般開發者不會直接部署 3FS，但理解它有助於看懂為何 DeepSeek 的長上下文與快取命中價格能壓這麼低。

← [[kv-cache]] · [[模型推論與部署]] · [[self-hosted]] · [[LLM]] · [[LMCache-LMCache]] · [[deepseek-ai-DeepGEMM]]

## 來源

- GitHub: <https://github.com/deepseek-ai/3FS>
- 論文 PDF：<https://github.com/deepseek-ai/3FS/blob/vnext/docs/3fs_paper.pdf>
- KVCache Client SDK：<https://github.com/deepseek-ai/3FS/blob/vnext/src/client/kvcache/lib/README.md>
- 原始 README（vnext 分支）: `raw/2026-12-22-deepseek-ai-3FS.md`

---

| 項目 | 值 |
|------|-----|
| GitHub | [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) |
| Stars | ⭐11,604（2026-12-22 快照） |
| License | MIT |
| Language | C++（部分 Rust） |
| 版本 | vnext 預設分支（無正式 release） |
| 收錄日期 | 2026-12-22 |
