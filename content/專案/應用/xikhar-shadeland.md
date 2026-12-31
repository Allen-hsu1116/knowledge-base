---
title: "Shadeland（手繪熱帶島嶼）"
slug: xikhar-shadeland
created: 2026-12-31
updated: 2026-12-31
stars: 242
language: JavaScript
topics:
  - ai-game-development
  - webgl2
  - procedural-generation
  - terrain-editor
  - painterly-rendering
  - water-shader
---

# Shadeland（手繪熱帶島嶼）

> ⭐242 · 一座可以在瀏覽器裡邊看邊捏的手繪風熱帶島嶼：地形、植物、會動的海全部由程式生成、用 WebGL 2 shader 畫出來——沒有框架、沒有函式庫、沒有任何圖片或模型檔；可雕塑、上色、擺放物件、復原、存檔與用種子長出新島。

## 快速導航

- 🎮 [[ai-game-development|AI 遊戲開發]] — 屬於「程序式地形、場景美術風格、水面 shader」的參考實作
- 🧊 [[mrdoob-three.js|three.js]] — 對照：Shadeland 刻意不用 Three.js，全部自寫 WebGL 2
- 🌊 [[dominonotesexpert-pixel-summer-harbor|Summer Harbor]] — 另一個零依賴手寫水面 shader 的教材
- 🗺 [[Return7-T-hd2d-world-builder|HD-2D 地圖工坊]] — 同屬場景／地圖環節，偏動線驗證
- 🎨 [[frontend-design]] — 純瀏覽器、無建置步驟的互動作品

## 是什麼

Shadeland（xikhar）是一個**純 WebGL 2、零依賴的「繪畫風」場景渲染＋地形編輯器**。打開網頁就是一座有懸崖、沙灘、棕櫚樹的熱帶島，左側有雕塑工具：抬高、壓低、推、平滑、整平地面、拉出懸崖、挖池塘；海浪、泡沫、陰影和植物會跟著新地形重新長好。也能塗沙地／草地／裸岩，擺石頭、海蝕柱、棕櫚、樹、灌木與貝殼。

讀原始碼可以看到它的技術做法很完整（約 40 個 ES module，按 `core/`、`world/`、`render/`、`water/`、`props/`、`ui/` 分層）：`world/island.js` 用海岸 spline、懸崖遮罩、山脊折線、海盆與沙灣口袋描述島嶼「平面圖」，Catmull-Rom 放大高度場避免網格摺痕、限制坡度讓只有懸崖會陡；`core/chunks.js` 是共用 GLSL 片段——「永不用完的細節」（遠近自動淡入的自相似筆觸紋理）、筆刷中的筆刷、細胞裂紋、B-spline 濾波高度、帶筆觸抖動的陰影比較，以及「三段平塗＋乾筆邊緣」的明暗分色；`render/post.js` 做冷壓水彩紙紋、依距離加深的空氣透視、從 G-buffer 找出輪廓／剪影／摺痕的「鋼筆線」。海由 `water/` 下的 water、shore、swash（沖刷）、foam、caustics、ripples、spray 分模組組成，色彩直接「從參考畫作量測」，海面網格是視點周圍均勻格再往地平線幾何級數放大的環。

收錄原因：它讓 Agent 做遊戲場景時在 **一致的手繪美術風格、程序式地形與植被分佈、海岸與海浪細節、可編輯關卡工具（undo／存檔）** 變精細，而且全部是可讀的原生 WebGL 2 程式碼，很適合當 Agent 的參考實作——例如請 Agent 參考 `chunks.js` 的筆觸紋理與 `post.js` 的描線做法，移植到自己的引擎。限制：只支援**桌面瀏覽器**且需要 WebGL 2 與 float render target；README 很短，技術細節要靠讀程式碼註解；是場景／編輯器展示而非遊戲框架。

## 核心特色

- **零資產、零函式庫**：所有地形、植物、海、紙紋都由程式生成；`gl.js` 自帶 Program／Target／blit 等極簡 WebGL 2 封裝，`frame.js` 用 std140 uniform block 讓每支 program 共享每幀資料。
- **繪畫風渲染管線**：自相似筆觸紋理隨距離淡入（遠處不取樣、近處最多四層）、乾筆邊緣的三段平塗明暗、陰影邊緣跟著筆刷紋理抖動「看起來是畫的不是濾波的」、空氣透視、水彩紙紋與 G-buffer 鋼筆描線（遠處只留輪廓）。
- **模組化海洋**：開放海湧浪（頂點位移與片段光照共用）、隨岸線方向的碎浪與沖刷、留在濕沙上的泡沫、焦散、漣漪與水花，各自成檔。
- **即時雕塑與擺放**：雕塑後海浪、泡沫、陰影、植被自動跟隨；`world/scatter.js` 負責植被與石頭分佈，`props/` 下各有棕櫚、樹、草、岩石、魚、沙灘物件的程序式生成。
- **完整編輯器狀態**：`world/history.js` 只記錄每次筆劃改變的矩形區域做 undo／redo，存檔用行預測變長整數壓縮（平滑地面約每樣本 1 byte），載入前全面驗證、壞檔不改任何狀態；可存瀏覽器、下載檔案或用種子產生新島。
- **穩定性防護**：可選效果（漣漪、岩石、棕櫚、樹、草、天空、水花等）若讓顯示驅動崩潰可被關閉；`rescue.js` 處理 WebGL context 遺失。

## 怎麼用

依官方 README 整理，收錄時未在本機實際執行。

- 直接開 https://xikhar.github.io/shadeland/ （桌機、支援 WebGL 2 的瀏覽器）。
- 操作：拖曳旋轉、Shift＋右鍵拖曳平移、滾輪拉近、雙擊飛到該點再飛回。
- 本機執行（只需 Node.js，無需安裝或建置）：

```sh
git clone https://github.com/xikhar/shadeland.git
cd shadeland
node serve.mjs   # 開啟它印出的網址
```

- 給 Agent 當參考實作的建議 prompt（編輯建議，非官方）：

```text
參考 xikhar/shadeland 的 src/core/chunks.js（筆觸紋理、三段平塗明暗、筆觸陰影）
與 src/render/post.js（紙紋、空氣透視、G-buffer 描線），
把我的 WebGL／Three.js 場景改成同樣的手繪風，保留現有幾何與相機，
提供原畫面與手繪風的切換開關。
```

## 跟其他方案的關係

| 方案 | 定位 | 與 Shadeland 的差異 |
|---|---|---|
| Shadeland | 純 WebGL 2 手繪島嶼＋地形編輯器 | 零依賴、零資產，繪畫風渲染與可雕塑地形 |
| [[mrdoob-three.js\|three.js]] | 通用 3D 程式庫 | 提供場景圖與材質；Shadeland 全部自己寫 |
| [[dominonotesexpert-pixel-summer-harbor\|Summer Harbor]] | 像素水面 6 層 shader | 固定視角像素風；Shadeland 是自由相機繪畫風 |
| [[Return7-T-hd2d-world-builder\|HD-2D 地圖工坊]] | 地圖動線與白模 skill | 重通行驗證；Shadeland 重地形與美術風格 |
| [[samioo-aureth-dusk-guide\|AURETH 視覺懶人包]] | Three.js 效果 prompt 手冊 | 套件＋prompt 取向；Shadeland 示範自寫 shader 能做到的程度 |

此比較為依各專案公開說明整理的編輯分析，非實測。Shadeland 適合當「美術風格一致性」與「程序式海岸／植被」的程式碼範本；要做成遊戲仍需另外加上角色、碰撞與遊戲邏輯。

## 相關概念

← [[ai-game-development|AI 遊戲開發]] · [[mrdoob-three.js]] · [[frontend-design]] · [[visualization]] · [[dominonotesexpert-pixel-summer-harbor]] · [[Return7-T-hd2d-world-builder]] · [[samioo-aureth-dusk-guide]]

## 來源

- GitHub：https://github.com/xikhar/shadeland
- 線上版：https://xikhar.github.io/shadeland/
- Raw 檔案：`raw/2026-12-31-xikhar-shadeland.md`
- API metadata：`raw/2026-12-31-xikhar-shadeland.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/xikhar/shadeland |
| **Stars** | ⭐242（2026-12-31 快照） |
| **License** | MIT |
| **Language** | JavaScript（WebGL 2／GLSL） |
| **收錄日期** | 2026-12-31 |
