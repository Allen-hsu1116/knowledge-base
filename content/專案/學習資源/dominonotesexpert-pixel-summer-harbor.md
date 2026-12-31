---
title: "Summer Harbor 像素水面實驗（Pixel Summer Harbor）"
slug: dominonotesexpert-pixel-summer-harbor
created: 2026-12-31
updated: 2026-12-31
stars: 56
language: HTML
topics:
  - ai-game-development
  - pixel-art
  - water-shader
  - webgl2
  - glsl
  - buoyancy
---

# Summer Harbor 像素水面實驗（Pixel Summer Harbor）

> ⭐56 · 把固定 42° 正交視角像素港灣裡的一片平板青色水面，用 6 層像素鎖定 shader 疊成會發光、會起漣漪、有倒影與船尾浪的夏日港口——不跑流體模擬；附 60 FPS WebGL2 互動實驗室（逐層開關、A/B 拉桿、一鍵複製 GLSL）與 C++17 離線參考渲染器。

## 快速導航

- 🎮 [[ai-game-development|AI 遊戲開發]] — 屬於「像素美術 shader／水面 VFX」環節的參考實作
- 🎨 [[augusto-scarvalho-tare.tools.pxl|tare.tools.pxl]] — 同為像素美術工具，偏素材處理
- 🌊 [[WhiteTowerAI-ohmygame-skills|ohmygame skills]] — 含像素液體 GIF 等遊戲特效 skill
- 🧊 [[mrdoob-three.js|three.js]] — 對照：本專案不用引擎，直接手寫 WebGL2
- 📊 [[visualization]] — 逐層拆解、Wipe 分割對比的教學型視覺化

## 是什麼

Summer Harbor 是一份**「水面怎麼從平板變活」的可拆解教材**。作者把一張固定 42° 正交視角的像素港灣（576×576、最近鄰放大）當成底圖，只在水面區域疊加 6 層像素鎖定的著色層：深度與 Voronoi 焦散、像素小波與太陽閃光、隨漣漪扭曲的倒影、岸邊與木樁的泡沫環、四點浮力、沿航跡彎曲的船尾浪與水花。整個船尾浪不靠流體 PDE，而是用歷史航跡折線＋解析式波瓣，GPU 成本很小而且結果確定。

浮力與航跡直接使用 [Cozywater](https://github.com/LeanEntropy/cozywater) 0.3.3（MIT）的 `Floater` 與 `WakeState`：船頭、船尾、左右舷四點取樣共享的三正弦湧浪，再加轉向傾斜；航跡點從 Cozywater 預設 20 點（1.0 m 間距）擴充到 160 點（0.20 m），讓急轉彎時尾浪不會出現折角。即時版把每段航跡的側向波瓣以 **1 個 instanced draw call** 寫進 288×288 的 `WakeField`，用硬體 `gl.MAX` 疊加，避免 360° 迴轉與自交時的 Voronoi 接縫。

收錄原因：它讓 Agent 做像素風遊戲時在 **水面 shader 的分層思路、像素色階量化（`crush()` 5–12 階）、焦散、倒影與船隻物理感** 變精細，而且每一層都能單獨開關、有 A/B 拉桿可證明「為什麼這樣做」，非常適合叫 Agent 讀完 `shaders/summer_harbor_water.frag` 再移植到自己的專案。限制：相機**固定 42°**，岸線與碼頭來自 2D 底圖，自由旋轉需改成 3D 岸線距離場；尾浪是解析式，不會真的在木樁或岩石上反彈。授權：GitHub API 顯示「Other」，實際 LICENSE 檔為 **MIT**，並附註 `vendor/` 內三個檔案來自 Cozywater 0.3.3（MIT, Ohad Barzilay / Civax）。

## 核心特色

- **6 層像素水面分解**：

| 步驟 | 圖層 | 關鍵技術 |
|---|---|---|
| 01 | 深度與 Voronoi 焦散 | 由岸線輪廓分淺／深水，先刷掉底圖烤死的靜態高光；扭曲雙相 Voronoi 脊（`sqrt(d2) - sqrt(d1)`）投出焦散網 |
| 02 | 像素小波與太陽閃光 | 多尺度 value-noise 小波量化成 6 階明暗，200+ 顆各自淡入淡出的像素閃光 |
| 03 | 動態倒影 | 湖床折射用短波偏移；碼頭、岸線與倒置相機的 3D 小艇倒影沿漣漪拉長 |
| 04 | 岸邊與木樁泡沫環 | 對 51 點岸線折線、4 根木樁與船體輪廓算歐氏距離，解析式同心拍岸波與碎泡沫，不需流體網格 |
| 05 | 四點浮力 | Cozywater `Floater`（半徑 1.04 m、tilt 0.82、ease 0.155）在船頭尾與左右舷取樣三正弦湧浪，加轉向傾斜 |
| 06 | 沿航跡彎曲的尾浪與水花 | `WakeState` 160 點／0.20 m；288×288 `WakeField` 單次 instanced 繪製、`gl.MAX` 疊加；從歷史船姿噴出彈道水滴 |

- **互動實驗室**：Wipe 分割（`W`）逐像素比較 Base Water vs Living Harbor；Auto Cruise（等弧長 Catmull-Rom 路徑）；Steer Boat（WASD／點水面）自己開船；`0`–`6` 逐步疊加、`1`–`6` 單層開關、`P` 顯示浮力探針；`?donut=1` 壓測自交迴轉。
- **兩個工程 A/B 拉桿**：Trail Budget（20 ↔ 160 點，看折角出現與消失）、Pixel Stepping（0% ↔ 100%，看量化色階為何能保住像素銳利）；另有湧浪、尾浪強度、模擬速度滑桿。
- **程序式 3D 小艇**：272 行程序生成的上漆木船，正常＋鏡像倒影兩個 pass，自動 1px 像素描邊。
- **單檔零依賴**：`index.html` 約 804 KB，576×576 無損底圖內嵌，可離線開；一鍵複製完整 WebGL2 fragment shader。
- **C++17 離線參考渲染器**：`render.sh` 產出 1152×1152 @ 60fps、12 秒（720 幀）教學影片，`verify.sh` 檢查編碼、船姿連續性與 12 格分解圖（離線幀率不代表瀏覽器效能）。

## 怎麼用

依官方 README 整理，收錄時未在本機實際執行。

- 直接開 https://dominonotesexpert.github.io/pixel-summer-harbor/ ，或下載 `index.html` 離線開啟（桌機／手機 WebGL2 瀏覽器皆可）。
- 重現離線參考影片（需 Node.js 24+、npm、C++17 編譯器、ImageMagick 7、ffmpeg／ffprobe）：

```bash
git clone https://github.com/dominonotesexpert/pixel-summer-harbor.git
cd pixel-summer-harbor
bash render.sh   # 跑 src/helm.mjs、編譯 src/main.cpp、輸出 renders/Summer-Harbor-v01.mp4 並執行 verify.sh
bash verify.sh   # 驗證 720 幀編碼、船姿連續性、主視覺幀與 12 格分解圖
```

- 給 Agent 當參考實作的建議 prompt（編輯建議，非官方）：

```text
讀 pixel-summer-harbor 的 shaders/summer_harbor_water.frag 與 README 的 6 層表，
在我的像素遊戲水面上依序實作 01→06 層，每層做成獨立 uniform 開關，
保留 crush() 色階量化，並提供和原始平板水面的 wipe 對比。
```

## 跟其他方案的關係

| 方案 | 定位 | 與 Summer Harbor 的差異 |
|---|---|---|
| Summer Harbor | 像素水面 6 層 shader 教材＋互動實驗室 | 固定視角、解析式尾浪；每層可拆解驗證 |
| Cozywater（上游） | 3D 水面／浮力／尾浪函式庫 | 有 3D 岸線距離場與自由相機；本專案取其 `Floater`／`WakeState` 移植到像素風 |
| [[xikhar-shadeland\|Shadeland]] | 純 WebGL 2 手繪風熱帶島嶼 | 同樣零依賴手寫 shader，但為可編輯 3D 地形＋繪畫風海浪 |
| [[WhiteTowerAI-ohmygame-skills\|ohmygame skills]] | 遊戲特效 skills（含像素液體） | 是可安裝 skill；本專案是可讀原始碼的參考實作 |
| [[samioo-aureth-dusk-guide\|AURETH 視覺懶人包]] | Three.js 3D 效果 prompt 手冊 | 3D 寫實取向；本專案專攻 2D 像素水面 |

此比較為依各專案公開說明整理的編輯分析，非實測。若遊戲是像素風、俯視或等角視角，Summer Harbor 的分層方式（先去除烤死高光 → 焦散 → 量化小波 → 倒影 → 泡沫 → 浮力／尾浪）可以直接當 Agent 的水面 shader 施工順序。

## 相關概念

← [[ai-game-development|AI 遊戲開發]] · [[visualization]] · [[augusto-scarvalho-tare.tools.pxl]] · [[WhiteTowerAI-ohmygame-skills]] · [[xikhar-shadeland]] · [[samioo-aureth-dusk-guide]]

## 來源

- GitHub：https://github.com/dominonotesexpert/pixel-summer-harbor
- 互動實驗室：https://dominonotesexpert.github.io/pixel-summer-harbor/
- 上游 Cozywater：https://github.com/LeanEntropy/cozywater
- Raw 檔案：`raw/2026-12-31-dominonotesexpert-pixel-summer-harbor.md`（README＋互動頁擷取）
- API metadata：`raw/2026-12-31-dominonotesexpert-pixel-summer-harbor.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/dominonotesexpert/pixel-summer-harbor |
| **Stars** | ⭐56（2026-12-31 快照） |
| **License** | MIT（GitHub 顯示 Other，LICENSE 檔確認為 MIT；`vendor/` 為 Cozywater 0.3.3 MIT） |
| **Language** | HTML（WebGL2／GLSL＋C++17／Node.js） |
| **收錄日期** | 2026-12-31 |
