---
title: "AURETH DUSK 3D 視覺懶人包"
slug: samioo-aureth-dusk-guide
created: 2026-12-31
updated: 2026-12-31
stars: 0
language: JavaScript
topics:
  - ai-game-development
  - three-js
  - vfx
  - prompt-template
  - webgl
  - game-dev-guide
---

# AURETH DUSK 3D 視覺懶人包

> —（網頁指南）· 逐砂（samioo）把自己的 Three.js 沙漠動作遊戲《AURETH DUSK》v129 拆解成一份繁中網頁指南：17 種視覺效果 A/B 對照＋可直接複製的 Agent Prompt、6 個延伸套件互動範例、37 筆「沙丘實際用到」的技術速查，以及巨艦解體、沙蟲、跟拍鏡頭等實戰案例的做法。

## 快速導航

- 🎮 [[ai-game-development|AI 遊戲開發]] — 屬於「3D 視覺、VFX、效能」環節的實戰說明書與 prompt 範本
- 🧊 [[mrdoob-three.js|three.js]] — 全部範例都以 Three.js 0.185.1（延伸範例 r181）為底
- 🎨 [[frontend-design]] — 網頁 3D 與 CSS 視覺效果（含 backdrop-filter 毛玻璃）
- ✨ [[seraseraqqq-vfxsmith-skill|VFXSmith]] — 另一份把特效寫成 Agent 能力的資源
- ⚛️ [[pmndrs-react-three-fiber|react-three-fiber]] — 同屬 pmndrs 生態（postprocessing 套件）

## 是什麼

這是一個**沒有公開原始碼 repo 的網頁指南**（https://aureth-guide.samioo.chatgpt.site/），作者逐砂用自己做的瀏覽器 3D 動作遊戲《AURETH DUSK》（可在 https://aureth.samuel-ai.com/breach/ 體驗）當教材，回答「這個效果要用什麼做、該怎麼跟 AI 說」。每個效果都有三件事：**沙丘裡實際長什麼樣**、**A/B 兩張對照圖或互動版**、**一段可以整段貼給 Coding Agent 的 Prompt**（分「改我現有作品」與「從零做出範例」兩種寫法）。

指南特別誠實地區分「套件」與「自己寫的規則」：核對 v129（2026/12/30）的相依清單，和 3D 畫面直接相關的只有 **Three.js 0.185.1**（建模、材質、光影、相機、動作）、**postprocessing 6.39.4**（引擎噴口柔光與 Kawase 模糊）、**three.quarks 0.18.0**（巨艦解體的煙、火球、金屬碎片）。沙蟲分節動作、艦體變形、貼地沙塵、跟拍鏡頭全是 Three.js + 自寫規則；Rapier、camera-controls、Tween.js、Troika Text、three-mesh-bvh 不在遊戲裡，只作為「下一個作品可以加什麼」的延伸範例；Blender 只在製作角色時使用。

收錄原因：這是少見**用真實上線遊戲反推、附可複製 Prompt 的繁中 3D 視覺手冊**，讓 Agent 做網頁 3D 遊戲時在 **材質（PBR／粗糙度／法線）、光影（陰影、AO、體積光、Bloom）、VFX（粒子、破壞、碰撞碎石）、相機跟拍、效能（物件池、LOD、BVH、固定步進）** 都能下得更精準的指令。Prompt 的寫法本身就是範本：指定 API 名稱與起始參數、要求保留現有物件與鏡位、要求 A/B 開關與前後預覽、要求桌機與手機寬度各試一次、明確寫出「不可穿地／不可跳位／不可立刻消失」等驗收條件。限制：無原始碼可讀；固定步進影片與模擬測試**不代表手機實際 FPS**；授權僅見頁面附的第三方套件授權清單（three、quarks、Rapier Apache-2.0、Noto Sans TC OFL 等），指南本身未標示授權。

## 核心特色

**17 種視覺效果 A/B 範例與 Prompt 重點**（16 個用 Three.js，毛玻璃只用 CSS）：

| # | 效果 | 分類 | 沙丘用到？ | 實作方式 | Prompt 關鍵參數／驗收條件 |
|---|---|---|---|---|---|
| 1 | 金屬反光（PBR） | 視覺技術 | ✅ 運輸艦 | `MeshStandardMaterial`＋環境貼圖 | metalness 0.96／roughness 0.28（金球範例）；沙丘版磨痕 0.37／0.67，`onBeforeCompile` 讀磨損遮罩，範圍 0.45–0.79；轉視角時窗框倒影沿弧面移動 |
| 2 | 體積光（Volumetric Lighting） | 視覺技術 | ✅ 城門光柱 | `ShaderMaterial`＋`DepthTexture`＋GLSL 分段取樣 | 桌機取樣 7 次、手機 4 次，遇牆停止；沙塵濃度隨高度降低；光不能穿牆 |
| 3 | 陰影貼圖（Shadow Mapping） | 視覺技術 | ✅ 沙蟲落影 | 低角度 `DirectionalLight`、castShadow／receiveShadow | 陰影圖從 2048×2048 起調，調 normalBias 防黑點；影子沿沙坡彎曲 |
| 4 | PCF 陰影過濾 | 視覺技術 | ✅ | `THREE.PCFShadowMap` | 提供 Basic／PCF 切換，放大邊緣確認鋸齒減少但小縫隙仍在 |
| 5 | 環境遮蔽（自寫 AO） | 視覺技術 | ✅ 牆腳 | `DepthTexture`＋自訂 GLSL 成對取樣 | 牆腳石縫兩側成對取樣、遠方淡出；避免發灰與黑邊；先不要疊 GTAO／SSAO |
| 6 | 玻璃折射 | 視覺技術（延伸） | — | `MeshPhysicalMaterial`＋`LatheGeometry` | transmission 1、ior 1.5、roughness 0.035、thickness 0.06（杯壁 3mm） |
| 7 | LOD 遠近切換 | 視覺技術（延伸） | — | `THREE.LOD` | 球 14×7 vs 320×180 分段，距離 16 切換、hysteresis 0.09，顯示 168／114,560 三角形 |
| 8 | GTAOPass | 視覺技術（延伸） | — | `EffectComposer`＋`GTAOPass`＋`OutputPass` | radius 0.74、thickness 0.4、samples 24、scale 1.5；不與 SSAO 同開 |
| 9 | SSAOPass | 視覺技術（延伸） | — | `EffectComposer`＋`SSAOPass` | 32 樣本、kernelRadius 0.62、minDistance 0.00012、maxDistance 0.022 |
| 10 | 泛光（UnrealBloomPass） | 視覺技術（延伸） | —（沙丘改用 postprocessing） | HDR 緩衝＋`UnrealBloomPass` | emissiveIntensity 3.5；threshold 1、strength 0.54、radius 0.37；保留噴口暗色中心 |
| 11 | 位移貼圖（Displacement） | 視覺技術（延伸） | — | 灰階高度圖沿法線推頂點 | 先試半徑 4%，重算法線，可切純黑剪影確認輪廓有起伏 |
| 12 | 毛玻璃（Backdrop Filter） | 瀏覽器內建（CSS） | — | `backdrop-filter: blur()` | 0／8／16px 三段切換，加 `-webkit-backdrop-filter`；單檔 HTML |
| 13 | 粗糙度（Roughness） | 材質設定 | ✅ 艙板、沙蟲 | `roughness`＋`onBeforeCompile` 分區 | 0.67 起，磨亮邊緣 ~0.45、積沙 ~0.79，遮罩固定在物件表面 |
| 14 | 金屬度（Metalness） | 材質設定 | ✅ 運輸艦 | 只改 `metalness` | 0.37 起，0–1 滑桿，固定光與粗糙度只比較烤漆→裸金屬 |
| 15 | 底色貼圖（Base Color Map） | 材質設定 | ✅ 沙蟲甲殼 | `CanvasTexture`→`map` | 色彩空間 `SRGBColorSpace`；斑紋固定在甲殼上 |
| 16 | 法線貼圖（Normal Map） | 材質設定 | ✅ 沙蟲甲殼 | 程式生成高度差→切線空間法線 | normalScale (0.78, 0.78)，搭 roughnessMap，資料貼圖用 `NoColorSpace` |
| 17 | 高度圖轉法線（艙板刻線） | 材質設定（延伸） | —（飛船靠程式算接縫） | 512px 高度圖→`normalMap` | 每 128px 畫 10px 凹線＋鉚釘，側燈左右移動比較 |

**v129 用到的自寫技術**（Three.js 負責畫，行為由專案自己決定）：

| 技術 | 用在哪 | 做法重點 |
|---|---|---|
| Procedural Fracture 程序式破壞 | 巨艦裝甲逐段脫落 | 模型預先分成面板／支架／主結構，`THREE.Group` 管理；依撞點、方向、相對速度決定折角與脫落順序；先扭轉再分離並保留世界座標；碎片受重力、角速度、地面摩擦，停下回收；不用 Rapier |
| Collision Detection＋撞擊碎石 | 沙蟲撞城牆 | 檢查上一幀到這一幀走過的路徑防穿牆；斜擦沿牆滑、正撞減速；依法向速度決定碎石量，兩組 `InstancedMesh`（碎石／灰塵） |
| Points＋InstancedMesh 粒子 | 坐騎揚沙 | `Points` 畫沙粒、`InstancedMesh` 共用 PlaneGeometry 畫沙霧；透明混合、保留深度測試、關深度寫入；世界座標更新、回收重用 |
| Object Pooling 物件池 | 沙暴粒子 | 固定容量 472（標準）／96（減少動態效果），`Points`＋`ShaderMaterial`；避免每幀 new／dispose，用 `renderer.info` 量繪製呼叫 |
| Procedural Animation 程序式動畫 | 沙蟲分節身體 | 每節依速度與動作階段旋轉縮放，相位依節段索引錯開並衰減；蓄力／伸展／回彈用不同曲線；局部柔性用 Vertex Shader |
| Camera Follow 動態跟拍 | 騎乘與躍出鏡頭 | `PerspectiveCamera`，`alpha = 1 - exp(-k * deltaTime)` 平滑插值；跳躍拉遠＋微調 FOV；沿視線取樣地面高度防穿地；橫式 16:9／直式 9:16 分開構圖 |
| Fixed Time Step 固定步進 | 驗證與錄影 | accumulator 以 1/60 秒更新物理與粒子，限制最大子步數、畫面插值；在 16／30／60／120 Hz 下比較結果一致 |

**其他重點**

- **6 個延伸套件互動範例**：camera-controls 3.1.2（點零件鏡頭移過去，`setLookAt(..., true)`）、Tween.js（城門開到一半可反向，`Easing.Cubic.InOut`）、three.quarks（火把火星，`BatchedRenderer`、熄火只停新粒子）、Rapier（抽底箱疊箱倒塌，固定 1/60 步進）、Troika Text（城門繁中招牌，記得 `sync()`／`dispose()` 與含中文的授權字型）、three-mesh-bvh（20 萬三角形先量 Raycaster 耗時，確定瓶頸才加 BVH）。
- **37 筆技術速查**：另含 GLTFLoader、SkeletonUtils.clone（同一角色多份獨立骨架）、MeshoptDecoder、AnimationMixer `crossFadeTo` 0.3 秒、Blender 披風骨架（守星人 74 根骨頭）等，可勾選「只看沙丘用到的」。
- **Prompt 寫法可直接複用**：先說「沿用現有專案、保留其他物件和鏡位」，再指定 API 與起始數值，最後要求 A/B 開關、慢速重播與桌機／手機驗收，並寫出失敗條件。

## 怎麼用

依官方網頁整理，收錄時未在本機實際執行。

1. 開 https://aureth-guide.samioo.chatgpt.site/ ，從「這個效果要用什麼？」依分類（3D 程式庫、額外套件、建模軟體、視覺技術、材質設定、自行實作的效果）找到要的效果，先看 A/B 對照或互動版。
2. 複製該效果的 Prompt，把「我的運輸艦／沙蟲」換成自己的物件名稱後貼給 Coding Agent。例如固定步進：

```text
請把我的 Three.js 動畫與遊戲邏輯拆成固定時間步進（Fixed Time Step）的模擬和 requestAnimationFrame 的畫面更新。
使用 accumulator，每次以 1/60 秒更新速度、重力、碰撞和粒子，限制單幀累積時間與最大子步數，畫面在相鄰狀態間插值。
設計同一段輸入，在 16、30、60、120 Hz 的模擬渲染頻率下比較到達位置與事件結果，確認沒有穿透或重複觸發。
另量實際裝置的 FPS 和幀時間，不把模擬通過當成效能保證。
```

3. 要加延伸套件時，照 v129 的版本鎖定：

```sh
npm install three@0.185.1 postprocessing@6.39.4 three.quarks@0.18.0
```

## 跟其他方案的關係

| 方案 | 定位 | 與 AURETH 指南的差異 |
|---|---|---|
| AURETH DUSK 3D 視覺懶人包 | 真實遊戲反推的效果＋Prompt 手冊 | 無原始碼；強在「該用什麼、怎麼下指令、怎麼驗收」 |
| [[mrdoob-three.js\|three.js]] | 底層 3D 程式庫 | 官方文件與範例；AURETH 告訴你在遊戲裡怎麼組合 |
| [[seraseraqqq-vfxsmith-skill\|VFXSmith]] | 特效 Agent skill | 可安裝的 skill；AURETH 是可複製 prompt 的網頁 |
| [[00vchannel-00GameDevs-VFX-Library\|00GameDevs VFX Library]] | 特效範例庫 | 偏特效素材與範例；AURETH 涵蓋材質、光影、相機、效能 |
| [[xikhar-shadeland\|Shadeland]] | 純 WebGL 2 手繪島嶼 | 不用 Three.js、全自寫 shader；可對照「自寫到什麼程度」 |

此比較為依各專案公開說明整理的編輯分析，非實測。AURETH 最適合當 Agent 的「視覺效果 prompt 庫」：先在這裡選對技術與參數，再交給 Three.js 專案或 VFX skill 實作。

## 相關概念

← [[ai-game-development|AI 遊戲開發]] · [[mrdoob-three.js]] · [[pmndrs-react-three-fiber]] · [[frontend-design]] · [[seraseraqqq-vfxsmith-skill]] · [[00vchannel-00GameDevs-VFX-Library]] · [[visualization]]

## 來源

- 網頁指南：https://aureth-guide.samioo.chatgpt.site/
- 遊戲體驗：https://aureth.samuel-ai.com/breach/
- Raw 檔案：`raw/2026-12-31-samioo-aureth-dusk-guide.md`

---

| 項目 | 值 |
|---|---|
| **網站** | https://aureth-guide.samioo.chatgpt.site/（無公開原始碼 repo） |
| **Stars** | —（網頁指南） |
| **License** | 未標示（頁面僅列出所用第三方套件授權：three／quarks／camera-controls 等 MIT、Rapier Apache-2.0、Noto Sans TC OFL） |
| **Language** | JavaScript（Three.js 0.185.1） |
| **版本** | 遊戲 v129（套件清單核對日 2026/12/30） |
| **收錄日期** | 2026-12-31 |
