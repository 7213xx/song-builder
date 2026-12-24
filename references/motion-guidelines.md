# 工程化动效设计原则与动效库选型指南 (Motion Guidelines & Libraries Reference)

本参考库融合 **Apple WWDC《Designing Fluid Interfaces》**、**Emil Kowalski（Linear / Vercel / Vaul / Sonner 作者）工程动效法则** 以及 **Material Design 3 Motion Tokens**，用于指导 `song-design` 生成兼具响应速度与高级手感的微交互与转场方案。

---

## 一、 跨平台优秀动效库选型矩阵 (Top Motion Libraries by Stack)

根据用户的目标技术栈精准推荐，遵循**“原生优先、物理驱动、UI 线程不掉帧”**原则：

| 平台 / 技术栈 | 首选主力方案（90% UI 交互） | 进阶 / 特定场景方案 | 选型理由与适用边界 |
| :--- | :--- | :--- | :--- |
| **Web (React / Next.js)** | **Motion**（原 Framer Motion，`motion.dev`） | • **Vaul** / **Sonner** / **Radix**（抽屉/通知/弹层原语）<br>• **GSAP**（复杂时间轴与滚动叙事 ScrollTrigger）<br>• **View Transitions API**（原生跨路由无缝共享元素） | `Motion` 的 `layoutId`（共享布局动画）、`AnimatePresence`（退场挂载控制）与弹簧物理是 React 生态事实标准。 |
| **Web (纯 CSS / Vue / 轻量项目)** | **CSS Transitions + 标准贝塞尔变量** + **View Transitions API** | • **Motion One / JS API**（轻量 Web Animations API 封装）<br>• **AutoAnimate**（一行代码搞定列表增删排序过渡） | 80% 的按钮按压、折叠面板（`grid-template-rows: 0fr → 1fr`）、悬停状态纯 CSS 即可满帧运行，零包体积负担。 |
| **iOS 原生 (SwiftUI)** | **SwiftUI 原生动画体系**（`.snappy` / `.smooth` / `.bouncy`） | • `matchedGeometryEffect`（卡片展开全屏共享几何）<br>• `symbolEffect`（SF Symbols 原生图标微动效）<br>• `PhaseAnimator` / `KeyframeAnimator` | iOS 17+ 原生弹簧默认支持手势速度继承与中途打断（Interruptible），无需引入第三方库即可做出 Apple Design Award 质感。 |
| **React Native / Expo** | **React Native Reanimated 3/4** + **Gesture Handler** | • **Moti**（基于 Reanimated 的声明式 API，写法近似 Framer Motion）<br>• **Layout Animations**（内置 Entering / Exiting 预设） | 动画逻辑编译为 Worklet 直接运行在原生 UI 线程，彻底规避 JS Bridge 卡顿，稳跑 60/120fps。 |
| **Flutter** | **内置隐式动画 (`Animated*`)** + **`flutter_animate`** | • `Hero`（跨页共享元素）<br>• `animations` 官方包（Material 容器转换 `OpenContainer`） | `flutter_animate` 提供极清爽的链式组合（`.fadeIn().scale().moveY()`），开发效率与可读性极佳。 |
| **全平台通用矢量 / 状态机** | **Rive**（交互式状态机动效） | • **Lottie**（纯播放型 AE 矢量动画，适合空状态/庆祝彩蛋） | **Rive 优于 Lottie 的核心**：内置状态机（State Machine），包体小且能实时响应用户点击、拖拽数值变化（如动态表情、开关、进度反馈）。 |

---

## 二、 工程化 UI 动效 8 大铁律 (Core Motion Rules)

### 1. 300ms 速度铁律与“快退慢进”（Keep It Snappy）
UI 动效不是拍电影，**慢 = 卡顿感**。常规界面交互必须控制在 **300ms 以内**：
* **微交互反馈**（按钮按压 `active`、开关 Toggle、复选框）：`100ms – 150ms`
* **轻量浮层**（Tooltip、右键菜单、下拉列表 Popover）：`140ms – 200ms`
* **模态框与桌面抽屉**（Modal / Dialog）：`200ms – 280ms`
* **移动端底部抽屉与页面转场**（Bottom Sheet / Page Push，位移距离大）：`320ms – 450ms`（优先用弹簧或 iOS Sheet 曲线）
* **退场加速法则**：**关闭/消失动画必须比出现快 20%–25%**（例如入场 `220ms`，退场 `160ms`），用户点关闭时界面必须立刻让路。

### 2. 高频操作“零动效”禁区（The Frequency Rule）
如果一个动作用户每天要触发几十上百次（例如：键盘上下键切换列表焦点、高频表格筛选、IDE 命令面板高亮、密集导航悬停），**果断设为 `0ms` 或不超过 `80ms` 的纯色变，绝对不要加位移和缩放动画**。高频重复的动画会在 3 分钟内从“精致”变成“折磨”。

### 3. 缓动曲线铁律：默认强减速 `ease-out`，严禁入场用 `ease-in`
* **元素入场 / 弹出（90% 场景）**：必须用**起手极快、收尾柔顺的强 `ease-out`**，确保手指/鼠标点击后 `0ms` 就有明显像素变化：
  * 通用干脆入场 `--ease-out-quart`: `cubic-bezier(0.165, 0.84, 0.44, 1)`
  * 高级丝滑减速 `--ease-out-expo`: `cubic-bezier(0.16, 1, 0.3, 1)`
  * **iOS 原生抽屉/大面板神级曲线** `--ease-ios-sheet`: `cubic-bezier(0.32, 0.72, 0, 1)`（Vaul / Apple Sheet 同款）
* **屏幕上已有元素从 A 移到 B**（如分段控制器滑块移动、卡片重排）：使用先加速后减速的 `--ease-in-out`: `cubic-bezier(0.45, 0, 0.55, 1)`。
* **绝对禁忌**：入场动画严禁用 `linear`（机械僵硬）或 `ease-in`（前 100ms 几乎不动，主观体感像掉帧延迟）。

### 4. 严禁从 `scale(0)` 开始缩放（Never Scale from Zero）
弹窗、菜单、提示卡出现时，若写 `scale(0) → scale(1)` 会像从针眼里炸出来一样突兀廉价。
* **标准配方**：从 **`scale(0.95) ~ scale(0.97)` + `opacity: 0`** 过渡到 **`scale(1)` + `opacity: 1`**（可按需叠加轻微位移 `translateY(4px → 0)`）。
* **按钮物理按压手感**：`active` 态缩小到 **`scale(0.97) ~ scale(0.98)`**（耗时 `100ms`），绝不要缩到 `0.85` 这么夸张。

### 5. 源点感知变形（Origin-Aware Transforms）
下拉菜单、气泡提示绝不能在原地呆板居中放大——**谁触发了它，它就从谁的方向“长”出来**：
* 右上角按钮点击弹出的菜单 → `transform-origin: top right;`
* 底部工具栏向上弹出的气泡 → `transform-origin: bottom center;`

### 6. 弹簧物理与可中断性（Springs & Interruptibility）
* 涉及**手势拖拽、底部抽屉跟手回弹、胶囊滑块切换（Shared Indicator）、灵动展开**时，优先采用弹簧物理（Spring）而非固定毫秒数。
* **克制阻尼**：除“俏皮活力风”外，弹簧必须接近**临界阻尼（Critically Damped）**，几乎不出现肉眼可见的来回弹跳（SwiftUI `.smooth(duration: 0.32)` 或 `.spring(response: 0.32, dampingFraction: 0.86)`；Motion `{ type: "spring", stiffness: 420, damping: 34 }`）。
* **随时可打断**：用户动画播到一半反向操作时，必须从当前位置平滑折返，严禁闪现跳回起点。

### 7. 满帧性能红线（GPU Compositor Only）
* 只允许动画化 **`transform` (`translate3d`, `scale`, `rotate`)** 和 **`opacity`**（现代设备可少量辅以 `clip-path` 或微弱 `filter: blur(4px → 0)`）。
* **严禁直接动画化 `height`、`width`、`top`、`left`、`margin`、`padding`**。遇到手风琴折叠展开，CSS 用 `grid-template-rows: 0fr → 1fr`，React 用 Motion `layout`。

### 8. 风格性格同频 & 无障碍降级（Personality Sync & Accessibility）
不同风格的动效“性格参数”必须与视觉基调一致：

| 风格原型 | 动效节奏与物理性格 | 推荐参数特征 |
| :--- | :--- | :--- |
| **极客工具风** | 极快、精准、零回弹 | `120–180ms`，`--ease-out-quart`，`bounce: 0`，高频列表零动画 |
| **温暖生活风** | 温润、绵密、柔和落定 | `220–320ms`，柔和无过冲弹簧 `dampingFraction: 0.88`，微小纵向上浮 `6px` |
| **俏皮活力风** | 轻快弹性、高反馈活力 | 允许轻微过冲回弹 `dampingFraction: 0.68–0.75`（`bounce: 0.2`），成功态配 Rive/Lottie 微庆祝 |
| **优雅阅读风** | 沉静、无感、纸页呼吸 | `200–280ms`，以 `opacity` 交叉溶解为主，位移控制在 `4px` 内，**严禁弹跳干扰视线** |
| **极简静奢风** | 丝滑阻尼、高重量感 | `240–360ms`，`--ease-out-expo`，数字滚动采用平滑插值 + `tabular-nums` |
| **暗黑先锋风** | 灵动微光、空间景深 | 配合 `blur(6px → 0)` + `scale(0.96 → 1)` + 顶光微亮渐显，营造光学对焦感 |
| **宋式清冷风** | 极静、淡墨轻晕、画卷徐展 | `260–320ms`，`cubic-bezier(0.22, 1, 0.36, 1)`，以 `opacity` 淡入与 Grid `0fr → 1fr` 无声展开为主，**严禁弹跳与夸张缩放** |

* **强制无障碍兜底**：任何动效 Token 必须附带 `@media (prefers-reduced-motion: reduce)`（或系统 `accessibilityReduceMotion` 判断），关闭位移与缩放，仅保留短促透明度切换。
