---
title: "00GameDevs VFX Library"
slug: 00vchannel-00GameDevs-VFX-Library
created: 2026-12-31
updated: 2026-12-31
stars: 315
language: JavaScript
topics:
  - game-assets
  - gamedev
  - threejs
  - vfx
  - web-games
  - webgl
  - glsl
  - particles
  - procedural
  - react-three-fiber
  - shaders
---

# 00GameDevs VFX Library

> ⭐315 · 109 個 three.js 程序化 3D 特效（火球、光束、爆炸、護盾、傳送門、地霧、衝擊格…）：零貼圖、零 GLB，純 MIT JavaScript 模組，一行 CLI 就能把單一特效複製進專案。

## 快速導航

- 🎮 [[ai-game-development|AI 遊戲開發]] — 讓 Agent 做的 Web 遊戲有「打擊感」與招式特效
- 🧊 [[mrdoob-three.js|three.js]] — 所有特效都是 three.js 物件與 GLSL shader
- ⚛️ [[pmndrs-react-three-fiber|React Three Fiber]] — 官方附 R3F 接法
- 🖌 [[seraseraqqq-vfxsmith-skill|VFXSmith]] — 同批收錄的 VFX skill，可對照

## 是什麼

00GameDevs VFX 是一個**程序化 three.js 特效庫**：每個特效都是一小段程式，網格、ribbon、程序化資料貼圖與 GLSL shader 都在執行期合成，不需要 PNG 貼圖、Blender 匯出或外部下載。目前 10 個分類共 109 個特效：projectiles 12、beams 11、area 49、explosions 18、vortices 5、smoke 5、shields 5、portals 1、environment 1、screen 2；每個都附 TypeScript 型別與 GPU 負載評級（low／medium／high）。

它刻意「只管畫面」：特效提供 `update(dt)`、`hit()`、`stop()`、`reset()`、`seek()`、`dispose()`，不偷開自己的動畫迴圈，也不碰傷害、碰撞或鏡頭震動，所以能乾淨地插進任何遊戲迴圈。武器拖尾用 `attachWeapon(mesh, { base, tip })` 綁到模型上、互動地霧用 `setTerrain(heightAt)` 貼合地形、漫畫衝擊格接在 `EffectComposer` 的 `OutputPass` 之前。

收錄原因：Agent 做 Web 遊戲時，VFX 通常是最粗糙的環節——不是一顆發光球就是亂噴粒子。這個庫提供可調參數（色盤、大小、速度、密度、數量、擴散，`fx.setOptions(...)`）的成品特效，Agent 只要挑選、調色、接到命中事件就能大幅提升戰鬥手感；GPU 負載評級也幫助 Agent 依手機／桌機做效能取捨。另有 `llms.txt` 方便 Agent 讀取。限制：專案很新（2026-11 建立）、星數少，評級只是粗估，實際幀時間取決於螢幕覆蓋、同時實例數與硬體（特別是行動裝置 WebGL）；部分發光／折射特效需改呼叫 `fx.render(renderer, scene, camera)`。

## 核心特色

- **109 個特效、10 類**：投射物、光束、範圍技、爆炸、旋風、煙霧、護盾、傳送門、環境（隨風草地）、畫面衝擊格。
- **零資產管線**：無貼圖、無 GLB、無執行期相依；38 個共用 runtime 模組去重（解壓約 6 MB，取代 40+ MB 重複打包），Vite／Rollup／webpack／esbuild 都能 tree-shake。
- **你的迴圈你作主**：統一 `update/hit/stop/reset/seek/dispose` 介面，不碰遊戲邏輯，易於和物理、傷害系統對接。
- **執行期可調**：`fx.setOptions(...)` 調色盤與尺寸、速度、細節、密度——Agent 可依遊戲美術風格統一特效色調。
- **零相依 CLI**：`add`／`list`／`search`／`info` 指令，可只複製單一 `.js`＋`.d.ts` 進專案。
- **GPU 負載評級**：low 適合頻繁命中、medium 適合一般技能、high 留給大招與多層光學扭曲。
- **授權**：所有程式與特效 MIT，個人與商業遊戲皆可、署名選擇性；00gamedevs.com 網站 UI 與品牌不在授權範圍內（見 NOTICE.md）。

## 怎麼用

```bash
npm i github:00vchannel/00GameDevs-VFX-Library

# 或只複製單一特效到專案
npx github:00vchannel/00GameDevs-VFX-Library add fireball --dir ./src/vfx
npx github:00vchannel/00GameDevs-VFX-Library search lightning
```

```js
import * as THREE from 'three';
import createBlackHole from '00gamedevs-vfx/effects/black-hole';

const fx = createBlackHole({ size: 1.2, speed: 1.0 });
scene.add(fx.group);

// 在既有的動畫迴圈中：
fx.update(deltaSeconds);
renderer.render(scene, camera);

if (fx.finished) {
  scene.remove(fx.group);
  fx.dispose();
}
```

React Three Fiber：

```jsx
export function BlackHoleEffect({ size = 1.2, speed = 1.0 }) {
  const fx = useMemo(() => createBlackHole({ size, speed }), []);
  useEffect(() => () => fx.dispose(), [fx]);
  useFrame((_, delta) => fx.update(Math.min(delta, 0.05)));
  return <primitive object={fx.group} />;
}
```

clone repo 後可 `npm run preview` 開離線切換器瀏覽全部特效；線上圖庫在 https://00gamedevs.com/en/ 。依官方 README 整理，收錄時未在本機實際執行。

## 跟其他方案的關係

| 方案 | 定位 | 與 00GameDevs VFX 的差異 |
|---|---|---|
| 00GameDevs VFX Library | three.js 程序化特效成品庫 | 直接 import 的程式模組，零資產 |
| [[seraseraqqq-vfxsmith-skill\|VFXSmith]] | VFX 製作 skill | 教 Agent 生成特效；本庫提供現成特效 |
| [[gamedev-skills-awesome-gamedev-agent-skills\|Awesome GameDev Agent Skills]] | 遊戲開發 skills | `game-visuals`、`shader-programming` 教原理，本庫給成品 |
| [[mrdoob-three.js\|three.js]] | 底層引擎 | 本庫是 three.js 上的特效層 |
| [[arjun988-blender-skills\|Blender Skills]] | 3D 資產管線（含 vfx-fx skill） | 在 Blender 端做預烘特效；本庫在瀏覽器即時合成 |

此比較為依各專案公開說明整理的編輯分析，非實測。最適合的用法是：Agent 用 three.js／R3F 做出玩法後，從本庫挑對應招式特效接到 `hit()` 事件，再依 GPU 評級控制同時數量。

## 相關概念

← [[ai-game-development]] · [[mrdoob-three.js]] · [[pmndrs-react-three-fiber]] · [[seraseraqqq-vfxsmith-skill]] · [[gamedev-skills-awesome-gamedev-agent-skills]]

## 來源

- GitHub：https://github.com/00vchannel/00GameDevs-VFX-Library
- 線上圖庫：https://00gamedevs.com/en/
- Raw 檔案：`raw/2026-12-31-00vchannel-00GameDevs-VFX-Library.md`
- API metadata：`raw/2026-12-31-00vchannel-00GameDevs-VFX-Library.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/00vchannel/00GameDevs-VFX-Library |
| **Stars** | ⭐315（2026-12-31 快照） |
| **License** | MIT License（網站 UI 與品牌除外） |
| **Language** | JavaScript |
| **最新版本** | v1.0.0（2026-12-20） |
| **收錄日期** | 2026-12-31 |
