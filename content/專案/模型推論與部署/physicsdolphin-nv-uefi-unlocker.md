---
title: nv-uefi-unlocker
slug: physicsdolphin-nv-uefi-unlocker
created: 2026-12-31
updated: 2026-12-31
stars: 5890
language: Rust
topics:
  - 模型推論與部署
  - gpu-unlock
  - nvidia-gpu
  - uefi
  - tensor-core
  - self-hosted
---

# nv-uefi-unlocker

> ⭐5.9k · 開機前（UEFI 預驅動階段）解開 NVIDIA GeForce 的「FP32 累加張量半速」限制：從 U 盤開機、跑完自動接回 Windows／Linux，不刷 VBIOS、斷電即復原；社群實測 FP16／BF16／TF32 張量吞吐 1.5–2×，本地生圖、生影片、LLM prefill 都變快。

## 快速導航

- 🧠 [[模型推論與部署]] — 本地推論的硬體與引擎地圖
- 🖼 [[Comfy-Org-ComfyUI]] — 社群最多實測的應用場景（擴散模型生圖）
- 🦙 [[llama-cpp]] — 本地 LLM 推論引擎，受益於 prefill 加速
- 🏠 [[self-hosted]] — 用消費級顯卡自架 AI 的整體脈絡
- ⚡ [[Niko1221-Strata]] — 同樣是「讓消費級硬體跑更大／更快模型」的路線

## 是什麼

nv-uefi-unlocker（中文副標「老黃刀法回退器」）是 physicsdolphin 與同學做的學生研究專案，用 Rust 寫成 UEFI 程式。NVIDIA 的 GeForce RTX 20／30／40 卡在出廠時，把「FP16／BF16／TF32／FP8 輸入、FP32 累加」這條張量核心路徑鎖成半速（專業卡與資料中心卡沒鎖），這是產品區隔的「刀法」。這個工具在作業系統和驅動載入**之前**，透過 SEC2 scrubber → FWSEC／WPR2 → NVIDIA 簽章的 Booter → 自製 falcgen payload 這條鏈，在 GPU 安全層內寫入暫存的設定暫存器，解除限速，然後自動鏈式引導回原本的系統。

所有修改都是揮發性的：不刷 VBIOS、不動永久熔絲，完全斷電就恢復出廠狀態，所以每次冷開機都要重跑一次。除了張量限速，它還能做 ReBAR／大 BAR1 擴窗、回收健康但被關掉的 TPC／GPC（「開核」，GTX 16／RTX 20 最完整，RTX 40 只能救特定切口）、以及開啟 Quadro 專業 OpenGL 硬體路徑。支援 GTX 16、RTX 20／30／40 系（桌機與筆電），Pascal 以前、GA100、Hopper 與 RTX 50 不支援。

收錄原因：GitHub Trending，且直接關係到「用便宜消費級卡跑本地 AI」的性價比。README 實測數據：FP16／BF16／TF32 張量吞吐最高約 2.6×、FP8 約 1.9×、圖像／影片生成 +14–75%、DirectML 推論算子最高 +94%、LLM 推論 prefill 最高 +19%（decode 只有 +5%，因為 decode 主要卡在記憶體頻寬，不是算力）。這類工具有風險，作者也強調要自行評估散熱、供電與相容性。

## 核心特色

- **預驅動解鎖、免刷 BIOS**：從 FAT32 U 盤（或內建盤的非開機 FAT32 分區）開機執行，完成後鏈回 Windows／Linux／Hackintosh 等任何 EFI 系統；斷電即還原，失敗時拔掉 U 盤冷開機就回到原狀。
- **張量半速解除**：RTX 20／30／40 的 FP32 累加張量路徑（FP16／BF16／TF32，40 系含 FP8）理論 2×；FP16 累加、INT8、FP32、FP64 本來就是全速，不在範圍內。CMP 礦卡有 ÷32 全路鉗制，理論上限 32×。
- **大量社群實測**：README 收錄數十張卡的 A/B 數據，例如 RTX 2080 Ti FP16（FP32 累加）58.7 → 95.0 TFLOPS、RTX 3070 Ti 2.14×、RTX 4060 Laptop FP8 1.76×；也有 ComfyUI 出圖時間 55 秒 → 33 秒的應用層實例。
- **開核與 ReBAR**：`tpc_unlock`／`gpc_unlock` 回收健康 `[OFF]` TPC（如 GTX 1650 14 → 16 SM、RTX 2060 30 → 44 SM）；Turing 可補 ReBAR，BAR1 最大 64 GiB。
- **讀回驗證紀律**：每個寫入路徑都有讀回、`loader.log` 記錄、canary 檢查；系統內用 `ssdiag`（Windows）或 `tools/diag-unlock.py`（Linux）確認 `UNLOCKED` 狀態，並提供只讀 `--inventory` 預檢。
- **開發向工具鏈**：`falcgen` 從解密 booter 明文自動合成 payload（「寫鏈進、payload 出」）；`pe-sbat` 幫未簽章 loader 補 `.sbat`，支援 Secure Boot 自簽路線。
- **給 Agent 的部署指南**：提供 `AGENTS.deploy.md`，可直接請 Coding Agent 照文件幫你制盤與驗證。

## 怎麼用

### 1. 預檢（只讀，不寫入）

```bash
# Linux（免 root）
python3 tools/diag-unlock.py --inventory
# Windows：執行 release 頁另附的 ssdiag-x86_64-windows.exe --inventory
```

### 2. 製作開機 U 盤（在目標機的解壓目錄執行）

```bash
# Linux / WSL / Git Bash：自動偵測顯卡世代並下載、校驗所需 NVIDIA 韌體
bash make-usbroot.sh
# 在別台機器制盤時指定世代，例如 30 + 40 系混插：
bash make-usbroot.sh --family 30,40
```

```powershell
# Windows PowerShell
.\make-usbroot.ps1
.\make-usbroot.ps1 -Family 40
```

把產生的 `usbroot/` **裡面的內容**複製到 FAT32 U 盤根目錄（`EFI/BOOT/BOOTX64.EFI` ＋ 韌體 `.bin` 檔）。目標機要用 UEFI 開機，並關閉 Secure Boot（或依 FAQ 自簽）。

### 3. 開機、驗證

1. 從主機板一次性開機選單選 U 盤，版本畫面按空白鍵或 Enter 執行。
2. 等工具跑完自動回到原系統，日誌在 U 盤根目錄 `loader.log`。
3. 系統內用 `ssdiag` 或 `sudo python3 tools/diag-unlock.py` 確認狀態，並用相同負載比較前後效能。

### 自行建置（可選）

```bash
rustup target add x86_64-unknown-uefi
cargo build --release
cargo efi-tx
```

> 本頁指令依官方 README 整理，收錄時未在本機實際執行。官方提醒：遇到 STOP 或黑屏不要同次重試，要完全斷電後再處理；S3 睡眠可能讓解鎖失效，筆電混合輸出機型需每次開機重跑。

## 跟其他方案的關係

| 方案 | 作用層級 | 對本地 AI 的效果 | 持久性 |
|------|---------|----------------|--------|
| **nv-uefi-unlocker** | 開機前 GPU 安全層暫存器 | 解除 FP32 累加張量半速（1.5–2×），利於生圖與 prefill | 揮發，斷電還原 |
| nvoc（Skyworks-Neo） | 系統內功耗／電壓／超頻 | 拉高功耗牆與時脈，可與本工具疊加 | 系統內設定 |
| 刷改版 VBIOS | 顯示卡韌體 | 改功耗牆等，無法解張量限速 | 永久，有變磚風險 |
| [[llama-cpp\|llama.cpp]]／[[ggml-org-ggml\|ggml]] | 推論軟體（量化、kernel） | 降低記憶體需求、提升 decode | 軟體層 |
| [[Niko1221-Strata\|Strata]] | 推論引擎（GPU／RAM／SSD 分工） | 讓大型 MoE 在消費級機器跑得動 | 軟體層 |
| [[NVIDIA-TensorRT-LLM\|TensorRT-LLM]] | NVIDIA 官方推論最佳化 | 圖最佳化、FP8 等 kernel | 軟體層 |

此比較為依各專案公開說明整理的編輯分析，非實測。nv-uefi-unlocker 是少見的「硬體層」加速：它不改模型也不改推論引擎，而是把卡本身被鎖住的算力放出來，所以能跟 [[llama-cpp]]、[[Comfy-Org-ComfyUI]] 等軟體最佳化疊加。但對 LLM 來說效益偏向 prefill（算力密集），decode 階段仍受記憶體頻寬限制，增益有限。

← [[模型推論與部署]] · [[Comfy-Org-ComfyUI]] · [[llama-cpp]] · [[self-hosted]] · [[Niko1221-Strata]] · [[diffusion-model]]

## 來源

- GitHub: <https://github.com/physicsdolphin/nv-uefi-unlocker>
- 理論解鎖上限天梯圖：<https://physicsdolphin.github.io/nv-uefi-unlocker/tools/tflops-ceiling.html>
- 相容性矩陣：<https://github.com/physicsdolphin/nv-uefi-unlocker/blob/main/docs/compatibility.md>
- 原始 README: `raw/2026-12-31-physicsdolphin-nv-uefi-unlocker.md`
- Metadata: `raw/2026-12-31-physicsdolphin-nv-uefi-unlocker.metadata.json`

---

| 項目 | 值 |
|------|-----|
| GitHub | [physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker) |
| Stars | ⭐5,890（2026-12-31 快照） |
| License | GPL-2.0 |
| Language | Rust |
| 最新版本 | v2.2.1（2026-12-07 正式版；README 標示 v2.3.0-rc7） |
| 支援 | GTX 16／RTX 20／30／40（桌機＋筆電）；不支援 Pascal 以前、GA100、Hopper、RTX 50 |
| 收錄日期 | 2026-12-31 |
