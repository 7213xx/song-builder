# Song Builder (`song-builder`)

[English](./README.md) | **简体中文**

[![License: MIT](https://img.shields.io/badge/License-MIT-4D7370.svg)](./LICENSE)
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2F7213xx%2Fsong-builder)

独立产品与工程化 UI / 动效一体化设计准则引擎 Agent Skill。

融合 **JTBD / Shape Up / 简约至上 / Laws of UX / Hooked / Microcopy** 产品方法论、**Refactoring UI** 视觉工程法则与 **Apple Fluid Interfaces / Emil Kowalski** 流体动效原则，打通「产品逻辑（Why & What）→ 视觉系统（Look）→ 流体动效（Feel）」三层闭环，直接产出可写进代码的完整产品与设计规格。

## 在线风格示例（`demo/`）

已免费托管于 Vercel，点击可直接体验：**[song-builder-beige.vercel.app](https://song-builder-beige.vercel.app)**

| 示例名称 | 页面类型 | 风格原型 | 在线预览 | 源码路径 | 核心设计亮点 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **寒山听雨录** | 个人 Blog | **宋式清冷 / 汝窑天青** | [在线预览 ↗](https://song-builder-beige.vercel.app/blog) | [`demo/blog.html`](./demo/blog.html) | 80% 烟雨月白 · 15% 松烟淡墨 · 5% 汝窑天青；生宣纸微纤维肌理、边角冰裂纹与远山暗纹；Grid `0fr → 1fr` 静谧展开阅读与「天青烟雨 / 寒潭夜雪」昼夜切换 |
| **素物集** | 个人商品电商 | **温暖生活 / 日常治愈** | [在线预览 ↗](https://song-builder-beige.vercel.app/shop) | [`demo/shop.html`](./demo/shop.html) | 暖米白画布（`#FAF7F2`）配暖炭双层顶光阴影、等宽数字标价（`tabular-nums`）、希克定律 ≤4 分类胶囊、iOS 曲线侧边购物袋抽屉与消虑微文案 |

### 对应调用 Prompt 示例

**1. 个人 Blog（宋式清冷风）**
```text
/song-builder 个人独立博客，主打长文随笔与器物观察，风格：宋式清冷（汝窑天青），技术栈：纯 HTML/CSS
```

**2. 个人商品电商（温暖生活风）**
```text
/song-builder 个人手作器物小店（单人电商品牌），需要分类筛选与侧边购物袋，风格：温暖生活治愈风，技术栈：纯 HTML/CSS
```

## 目录结构

```text
song-builder/
├── SKILL.md                          # 核心方法论、三层 10 条铁律与 7 大输出模块定义
├── references/
│   ├── product-ux-laws.md            # 产品逻辑、JTBD、简约四刀法与 Laws of UX 量化红线
│   ├── style-archetypes.md           # 风格原型与色温/性格校准参考（含宋式清冷等）
│   ├── page-patterns.md              # 常见页型信息架构与组件配方
│   └── motion-guidelines.md          # 流体动效原则、曲线参数与多技术栈动效库选型
├── demo/
│   ├── index.html                    # 示例总览入口页
│   ├── blog.html                     # 示例 1：个人 Blog（宋式清冷风）
│   └── shop.html                     # 示例 2：个人商品电商（温暖生活风）
├── vercel.json                       # Vercel 静态托管配置（输出 demo/ 并开启 cleanUrls）
└── LICENSE                           # MIT 开源协议
```

## 安装方式

### 全局安装（Antigravity / Claude Code / Codex 等 Agent Skills）

```bash
git clone https://github.com/7213xx/song-builder.git ~/.agents/skills/song-builder
```

如需在 Antigravity 全局配置目录中显式链接：

```bash
ln -sfn ~/.agents/skills/song-builder ~/.gemini/config/skills/song-builder
```

## 使用方式

在对话中调用 `song-builder`（或 `/song-builder`），提供：

1. **APP 类型 / 页面内容**：如个人 Blog、独立电商品牌店、订阅管理 App、习惯打卡、AI 播客精读页、Paywall 付费墙、数据看板等。
2. **风格 / 产品性格**：如极客工具、温暖生活、俏皮活力、优雅阅读、极简静奢、暗黑先锋、**宋式清冷（汝窑天青）**，或自定义风格/主色。
3. **目标技术栈（可选）**：Web/React、纯 CSS/Vue、iOS SwiftUI、React Native、Flutter。

### 7 大输出模块

0. **产品逻辑与交互体检**：一句话 JTBD、面包板流转骨架、简约四刀法减法清单、Laws of UX 校验与人话微文案。
1. **产品性格与视觉基调卡片**：中性灰色温、圆角梯度、字体选型、图标库、动效物理性格与微文案语气。
2. **完整配色方案**：8 档带色温中性灰、5 档主品牌色阶、3 组语义状态色与深色模式表面亮度分层。
3. **设计与动效 Token 代码**：开箱即用的 CSS Variables（或对应框架语法）及 `prefers-reduced-motion` 兜底。
4. **页面布局与核心组件方案**：信息架构、非线性 8pt 间距分配、`tabular-nums` 与三级按钮规格、空状态与异常态设计。
5. **微交互动效配方与动效库选型**：按技术栈推荐主力动效库、关键交互节点参数表与零动效禁区声明。
6. **发布前速检清单**：涵盖产品逻辑、视觉细节与动效手感的 `❌ 常见翻车点 → ✅ 验收标准` 对照表。

## 开源协议

本项目基于 [MIT](./LICENSE) 协议开源。
