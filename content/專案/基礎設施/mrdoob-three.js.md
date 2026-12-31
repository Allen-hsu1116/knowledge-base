---
title: "three.js"
slug: mrdoob-three.js
created: 2026-12-31
updated: 2026-12-31
stars: 123629
language: JavaScript
topics:
  - javascript
  - 3d
  - webgl
  - webgl2
  - webgpu
  - webxr
  - virtual-reality
  - augmented-reality
---

# three.js

> ⭐123.6k · 最主流的 JavaScript 3D 函式庫：場景、相機、材質、燈光、動畫、glTF 載入一應俱全，內建 WebGL 與 WebGPU 兩種渲染器；Agent 做瀏覽器 3D 遊戲時最常落地的引擎。

## 快速導航

- 🎮 [[ai-game-development|AI 遊戲開發]] — Web 3D 遊戲的底層引擎，Agent 產出的單檔 HTML 遊戲多半跑在它上面
- 🎨 [[frontend-design]] — 3D 互動網頁、產品展示、landing page 的常用技術
- 📊 [[visualization]] — 3D 資料視覺化
- ⚛️ [[pmndrs-react-three-fiber|React Three Fiber]] — 用 React 元件寫 three.js
- ✨ [[00vchannel-00GameDevs-VFX-Library|00GameDevs VFX]] — 109 個 three.js 程序化特效

## 是什麼

three.js 是 mrdoob 在 2010 年開始的開源 3D 函式庫，目標是「好用、輕量、跨瀏覽器、通用」。它提供場景圖（Scene／Object3D）、相機、幾何、材質、燈光、陰影、動畫系統與各種載入器，目前主 build 內含 `WebGLRenderer` 與 `WebGPURenderer`，SVG 與 CSS3D 渲染器則以 addon 提供。它不是完整遊戲引擎：沒有內建物理、輸入映射、場景編輯器或資產管線，這些要靠 addons 或第三方套件補。

近年重心轉到 **WebGPURenderer**：它在支援 WebGPU 的瀏覽器用 WebGPU，否則自動退回 WebGL 2 後端；搭配新的 node material 與 **TSL（three.js shading language）**，用 JavaScript 寫一次 shader 就能轉譯成 WGSL 或 GLSL，並有支援 MRT 的新後處理堆疊（含 SSGI、SSS、新 DoF）。官方手冊也坦白：WebGPURenderer 仍屬實驗性，部分場景可能缺功能或反而比 WebGL 慢；WebGLRenderer 持續維護但不會再加大型功能。

收錄原因：Agent 最容易「一次做出能玩的東西」的就是單檔 HTML＋three.js。要做得精細，Agent 需要知道 **addons 匯入方式、glTF＋DRACO／KTX2 壓縮、色彩管理與 tone mapping、陰影、instancing、資源 dispose、後處理**等細節；[[gamedev-skills-awesome-gamedev-agent-skills|Awesome GameDev Agent Skills]] 就以 three.js r188 寫了 scene-setup、glTF 載入、材質打光三個 skill。MIT 授權，商用無虞。

## 核心特色

- **兩套渲染器**：`WebGLRenderer`（穩定，純 WebGL 2 專案仍推薦）與 `WebGPURenderer`（從 `three/webgpu` 匯入，非同步初始化，建議用 `setAnimationLoop()`，無 WebGPU 時自動退回 WebGL 2）。
- **TSL 與 node material**：用 JS 寫平台中立 shader，轉譯成 WGSL／GLSL；讓 Agent 寫溶解、描邊、fresnel 等效果時不必分兩套。
- **Addons 生態**：`three/addons/` 下有 OrbitControls 等控制器、GLTFLoader／DRACOLoader／KTX2Loader、後處理、SkeletonUtils 等，不需另外安裝、但要分開 import。
- **遊戲必備章節**：手冊有「Start making a Game」、物理、拾取（picking）、大量物件最佳化、OffscreenCanvas／Web Worker、資源釋放、WebXR 等專章。
- **效能重點**：InstancedMesh／合併幾何減少 draw call、按需渲染、共用材質與幾何、記得 `dispose()`——這是 Agent 做 Web 3D 遊戲最常漏掉的精細度。
- **版本變動快**：每月一個 r 版本（目前 r188），API 常有遷移；Agent 應鎖定版本並對照 Migration Guide，CDN／import map 須全部同版本同來源。

## 怎麼用

```bash
npm install --save three
npx vite   # 官方手冊建議用 Vite 之類的建置工具開發
```

WebGL 版最小範例（官方 README）：

```javascript
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';

const camera = new THREE.PerspectiveCamera(70, innerWidth / innerHeight, 0.01, 10);
camera.position.z = 1;
const scene = new THREE.Scene();
const mesh = new THREE.Mesh(new THREE.BoxGeometry(0.2, 0.2, 0.2), new THREE.MeshNormalMaterial());
scene.add(mesh);

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(innerWidth, innerHeight);
renderer.setAnimationLoop((time) => {
  mesh.rotation.x = time / 2000;
  mesh.rotation.y = time / 1000;
  renderer.render(scene, camera);
});
document.body.appendChild(renderer.domElement);
```

改用 WebGPURenderer（官方手冊）：

```javascript
import * as THREE from 'three/webgpu';

const renderer = new THREE.WebGPURenderer({ antialias: true });
renderer.setPixelRatio(window.devicePixelRatio);
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setAnimationLoop(render);   // 自動等待非同步初始化
document.body.appendChild(renderer.domElement);
```

注意：WebGPURenderer 不支援舊的 `EffectComposer`，後處理要改用 TSL 節點組合。clone 整個 repo 約 2 GB，可用 `git clone --depth=1`。依官方 README 與 threejs.org/manual 整理，收錄時未在本機實際執行。

## 跟其他方案的關係

| 方案 | 定位 | 與 three.js 的差異 |
|---|---|---|
| three.js | 通用 Web 3D 函式庫 | 底層、自由度高；物理／輸入／編輯器需自行組合 |
| [[pmndrs-react-three-fiber\|React Three Fiber]] | three.js 的 React renderer | 同一套 three.js，用宣告式元件與 drei／rapier 生態加速開發 |
| [[00vchannel-00GameDevs-VFX-Library\|00GameDevs VFX]] | three.js 程序化 VFX 模組 | 疊在 three.js 上的特效庫 |
| [[shinyobjectz-raea\|raea]] | React→Bevy GPU 渲染影片／遊戲 | 原生 Rust／Bevy 路線；three.js 走瀏覽器 |
| [[gamedev-skills-awesome-gamedev-agent-skills\|Awesome GameDev Agent Skills]] | 遊戲開發 skills | 提供 three.js r188 的 scene／glTF／材質打光 skills，教 Agent 正確用法 |

此比較為依各專案公開說明整理的編輯分析，非實測。three.js 是這批 Web 3D 資源的共同地基：R3F 是它的 React 介面、00GameDevs VFX 是它的特效模組、[[arjun988-blender-skills|Blender Skills]] 匯出的 glTF 由它載入。

## 相關概念

← [[ai-game-development]] · [[frontend-design]] · [[visualization]] · [[pmndrs-react-three-fiber]] · [[00vchannel-00GameDevs-VFX-Library]] · [[gamedev-skills-awesome-gamedev-agent-skills]]

## 來源

- GitHub：https://github.com/mrdoob/three.js
- 官方手冊：https://threejs.org/manual/（Installation、WebGPURenderer 兩頁原文附於 raw 檔）
- Migration Guide：https://github.com/mrdoob/three.js/wiki/Migration-Guide
- Raw 檔案：`raw/2026-12-31-mrdoob-three.js.md`
- API metadata：`raw/2026-12-31-mrdoob-three.js.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/mrdoob/three.js |
| **Stars** | ⭐123,629（2026-12-31 快照） |
| **License** | MIT License |
| **Language** | JavaScript |
| **最新版本** | r188（2026-12-21） |
| **收錄日期** | 2026-12-31 |
