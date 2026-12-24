# Song Builder (`song-builder`)

独立产品与工程化 UI / 动效一体化设计准则引擎 Agent Skill。

融合 **JTBD / Shape Up / 简约至上 / Laws of UX / Hooked / Microcopy** 产品方法论、**Refactoring UI** 视觉工程法则与 **Apple Fluid Interfaces / Emil Kowalski** 流体动效原则，打通「产品逻辑（Why & What）→ 视觉系统（Look）→ 流体动效（Feel）」三层闭环，直接产出可写进代码的完整产品与设计规格。

## 目录结构

```text
song-builder/
├── SKILL.md                          # 核心方法论、三层 10 条铁律与 7 大输出模块定义
└── references/
    ├── product-ux-laws.md            # 产品逻辑、JTBD、简约四刀法与 Laws of UX 量化红线
    ├── style-archetypes.md           # 风格原型与色温/性格校准参考（含宋式清冷等）
    ├── page-patterns.md              # 常见页型信息架构与组件配方
    └── motion-guidelines.md          # 流体动效原则、曲线参数与多技术栈动效库选型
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

1. **APP 类型 / 页面内容**：如订阅管理 App、习惯打卡、Paywall 付费墙、数据看板等
2. **风格 / 产品性格**：如极客工具、温暖生活、极简静奢、暗黑先锋、宋式清冷（汝窑天青）等
3. **目标技术栈（可选）**：Web/React、Vue、iOS SwiftUI、React Native、Flutter

Skill 将按 7 大模块输出：产品逻辑与交互体检、产品性格基调卡片、完整配色方案、可直接复制的设计与动效 Token、页面布局与组件方案、微交互动效配方与动效库选型、发布前速检清单。
