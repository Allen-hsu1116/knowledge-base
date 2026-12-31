---
title: "React Three Fiber"
slug: pmndrs-react-three-fiber
created: 2026-12-31
updated: 2026-12-31
stars: 34825
language: TypeScript
topics:
  - react
  - threejs
  - fiber
  - renderer
  - 3d
  - animation
---

# React Three Fiber

> ⭐34.8k · pmndrs 的 three.js React renderer：用 JSX 元件宣告 3D 場景，`<mesh />` 直接對應 `new THREE.Mesh()`；搭配 drei、rapier、postprocessing 等生態，是 React 專案做 Web 3D 遊戲的主流選擇。

## 快速導航

- 🎮 [[ai-game-development|AI 遊戲開發]] — Agent 用 React 元件拼 3D 遊戲場景、物理與特效
- 🧊 [[mrdoob-three.js|three.js]] — R3F 底下跑的就是 three.js，所有 three.js 功能都能用
- 🎨 [[frontend-design]] — 既有 React 網站加 3D 互動的最短路徑
- ✨ [[00vchannel-00GameDevs-VFX-Library|00GameDevs VFX]] — 官方 README 附 R3F 接法的特效庫

## 是什麼

React Three Fiber（R3F）是一個 **React renderer**，地位跟 react-dom、react-native 一樣，只是輸出目標是 three.js 場景。你用可重用、自帶狀態、能接使用者輸入的元件組場景；JSX 元素一對一轉成 three.js 物件，所以 three.js 新版功能不用等 R3F 更新就能用。官方主張沒有額外開銷：元件在 React 之外渲染，大規模時還能靠 React 排程（startTransition）分散重負載、維持幀率。版本必須配對 React 主版本：`@react-three/fiber@8` ↔ React 18、`@9` ↔ React 19；文件提到 **v10 alpha 帶來 WebGPU 支援與新的 frame-loop 排程器**。

R3F 真正的價值在 **pmndrs 生態**：`@react-three/drei`（大量現成 helper：控制器、`useGLTF`、環境光、文字…）、`@react-three/rapier`（Rapier 3D 物理）、`@react-three/postprocessing`、`gltfjsx`（把 glTF 轉成 JSX 元件）、`@react-three/xr`、`@react-three/uikit`、`@react-three/test-renderer`（Node 單元測試），以及 zustand、react-spring、leva、miniplex（ECS）等。

收錄原因：Agent 很擅長寫 React，用 R3F 能把 3D 遊戲切成小元件、各自測試。但要做得精細，Agent 必須遵守官方「效能陷阱」：**快速更新在 `useFrame` 裡直接改 ref、用 delta 而非固定值、不要在迴圈或 `useFrame` 裡 setState、共用幾何與材質、用 instancing、用 `useLoader` 快取資產、靜態場景用 `frameloop="demand"`**——否則畫面會卡、速度隨螢幕更新率漂移。MIT 授權。

## 核心特色

- **宣告式 three.js**：`<mesh>`、`<boxGeometry>`、`<meshStandardMaterial>` 等所有 three.js 匯出都是原生 JSX 元素，事件（`onClick`、`onPointerOver`）直接掛在物件上。
- **`useFrame` 每元件渲染迴圈**：每個元件訂閱自己的 frame 更新；`useThree` 取 renderer／camera／`invalidate`。
- **遊戲生態**：drei（helpers）、rapier／cannon／p2（物理）、postprocessing（後處理）、gltfjsx（模型轉元件、共用幾何材質）、miniplex（ECS）、zustand（遊戲狀態，在 `useFrame` 裡 `getState()` 讀取不觸發重渲染）。
- **效能工具**：按需渲染 `frameloop="demand"`＋`invalidate()`、`useLoader` 自動快取、instancing、React 併發排程避免掉幀。
- **多平台**：`@react-three/fiber/native` 支援 React Native（Expo），`@react-three/offscreen` 支援 Worker canvas。
- **限制**：要先懂 React 與 three.js 兩邊；版本需與 React 主版本配對；WebGPU 支援目前在 v10 alpha，正式版 v9 仍以 WebGL 為主。

## 怎麼用

```bash
npm install three @types/three @react-three/fiber
# 常見遊戲組合
npm install @react-three/drei @react-three/rapier @react-three/postprocessing zustand
```

```jsx
import { createRoot } from 'react-dom/client'
import { useRef, useState } from 'react'
import { Canvas, useFrame } from '@react-three/fiber'

function Box(props) {
  const ref = useRef()
  const [hovered, hover] = useState(false)
  // 快速更新：直接改 ref、用 delta，不要 setState
  useFrame((state, delta) => (ref.current.rotation.x += delta))
  return (
    <mesh {...props} ref={ref}
      onPointerOver={() => hover(true)} onPointerOut={() => hover(false)}>
      <boxGeometry args={[1, 1, 1]} />
      <meshStandardMaterial color={hovered ? 'hotpink' : 'orange'} />
    </mesh>
  )
}

createRoot(document.getElementById('root')).render(
  <Canvas>
    <ambientLight intensity={Math.PI / 2} />
    <pointLight position={[10, 10, 10]} decay={0} intensity={Math.PI} />
    <Box position={[-1.2, 0, 0]} />
    <Box position={[1.2, 0, 0]} />
  </Canvas>,
)
```

靜態或回合制場景可改 `<Canvas frameloop="demand">`，有變動時呼叫 `invalidate()`。依官方 README 與 r3f.docs.pmnd.rs（Introduction、Scaling performance、Performance pitfalls）整理，收錄時未在本機實際執行。

## 跟其他方案的關係

| 方案 | 定位 | 與 R3F 的差異 |
|---|---|---|
| React Three Fiber | three.js 的 React renderer | 元件化、生態豐富，適合 React 專案與 Agent 分元件生成 |
| [[mrdoob-three.js\|three.js]] | 底層 Web 3D 函式庫 | 命令式、零框架；R3F 能做的 three.js 都能做 |
| [[shinyobjectz-raea\|raea]] | React 寫法 → Bevy GPU 渲染 | 同樣用 React 描述，但輸出到 Rust／Bevy 而非瀏覽器 three.js |
| [[00vchannel-00GameDevs-VFX-Library\|00GameDevs VFX]] | three.js 程序化特效 | 以 `<primitive object={fx.group} />`＋`useFrame` 掛進 R3F |
| [[gamedev-skills-awesome-gamedev-agent-skills\|Awesome GameDev Agent Skills]] | 遊戲開發 skills | 有 three.js skills 但沒有專門的 R3F skill，R3F 陷阱需自行補充給 Agent |

此比較為依各專案公開說明整理的編輯分析，非實測。若專案本來就是 React／Next.js，R3F＋drei＋rapier＋zustand 是最順的 Web 3D 遊戲堆疊；若是單檔 HTML 小遊戲，直接用 three.js 更簡單。

## 相關概念

← [[ai-game-development]] · [[mrdoob-three.js]] · [[frontend-design]] · [[visualization]] · [[00vchannel-00GameDevs-VFX-Library]] · [[shinyobjectz-raea]]

## 來源

- GitHub：https://github.com/pmndrs/react-three-fiber
- 官方文件：https://r3f.docs.pmnd.rs/getting-started/introduction
- 效能文件：https://r3f.docs.pmnd.rs/advanced/scaling-performance 、https://r3f.docs.pmnd.rs/advanced/pitfalls（原文附於 raw 檔）
- Raw 檔案：`raw/2026-12-31-pmndrs-react-three-fiber.md`
- API metadata：`raw/2026-12-31-pmndrs-react-three-fiber.metadata.json`

---

| 項目 | 值 |
|---|---|
| **GitHub** | https://github.com/pmndrs/react-three-fiber |
| **Stars** | ⭐34,825（2026-12-31 快照） |
| **License** | MIT License |
| **Language** | TypeScript |
| **最新版本** | v9.8.2（2026-10-15） |
| **收錄日期** | 2026-12-31 |
