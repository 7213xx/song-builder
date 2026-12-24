# Song Builder (`song-builder`)

**English** | [简体中文](./README.zh-CN.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-4D7370.svg)](./LICENSE)
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2F7213xx%2Fsong-builder)

An all-in-one **Product Logic × Visual Aesthetics × Fluid Motion** Agent Skill for indie developers and product builders.

Song Builder combines **JTBD / Shape Up / Simple and Usable / Laws of UX / Hooked / Microcopy** product methodology, **Refactoring UI** visual engineering principles, and **Apple Fluid Interfaces / Emil Kowalski** motion guidelines to turn an app idea or page description into ready-to-code product, UI, design token, and motion specifications.

## Live Examples (`demo/`)

Live showcase hosted on Vercel: **[song-builder-beige.vercel.app](https://song-builder-beige.vercel.app)**

| Example | Page Type | Style Archetype | Live Demo | Source | Key Highlights |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **寒山听雨录** | Personal Blog | **Song Dynasty Cool Minimalist** (`宋式清冷 · 汝窑天青`) | [Live Preview ↗](https://song-builder-beige.vercel.app/blog) | [`demo/blog.html`](./demo/blog.html) | 80% misty white / 15% pine-soot ink / 5% Ru-ware celadon, subtle xuan-paper grain & corner ice-crackle SVG, Grid `0fr → 1fr` calm expansion, day/night toggle |
| **素物集** | Personal E-Commerce Store | **Warm Cozy Lifestyle** (`温暖生活 · 日常治愈`) | [Live Preview ↗](https://song-builder-beige.vercel.app/shop) | [`demo/shop.html`](./demo/shop.html) | Warm rice-paper canvas (`#FAF7F2`), dual-layer warm charcoal shadows, `tabular-nums` pricing, Hick's Law ≤4 category pills, iOS-curve slide-over shopping bag drawer & reassuring microcopy |

### Example Prompts

**1. Personal Blog (Song Dynasty Cool Minimalist)**
```text
/song-builder 个人独立博客，主打长文随笔与器物观察，风格：宋式清冷（汝窑天青），技术栈：纯 HTML/CSS
```

**2. Personal E-Commerce Store (Warm Cozy Lifestyle)**
```text
/song-builder 个人手作器物小店（单人电商品牌），需要分类筛选与侧边购物袋，风格：温暖生活治愈风，技术栈：纯 HTML/CSS
```

## Structure

```text
song-builder/
├── SKILL.md                          # Core methodology, 10 rules across 3 layers, and 7 output modules
├── references/
│   ├── product-ux-laws.md            # Product logic, JTBD, 4-strategy simplification, and Laws of UX guardrails
│   ├── style-archetypes.md           # Style archetypes, color temperature, and personality calibration
│   ├── page-patterns.md              # Information architecture and component recipes by page type
│   └── motion-guidelines.md          # Fluid motion principles, easing/spring tokens, and library picks
├── demo/
│   ├── index.html                    # Showcase hub linking to both live examples
│   ├── blog.html                     # Example 1: Personal Blog (Song Dynasty Cool Minimalist)
│   └── shop.html                     # Example 2: Personal E-Commerce Store (Warm Cozy Lifestyle)
├── vercel.json                       # Vercel static hosting config (serves demo/ with clean URLs)
└── LICENSE                           # MIT License
```

## Installation

### Global installation (Antigravity / Claude Code / Codex / Agent Skills)

```bash
git clone https://github.com/7213xx/song-builder.git ~/.agents/skills/song-builder
```

To explicitly link it in Antigravity's global configuration directory:

```bash
ln -sfn ~/.agents/skills/song-builder ~/.gemini/config/skills/song-builder
```

## Usage

Invoke `song-builder` (or `/song-builder`) in your AI coding agent and provide:

1. **App Type / Page Content**: e.g., personal blog, indie store, subscription manager, habit tracker, AI podcast reader, paywall, analytics dashboard.
2. **Style / Product Personality**: e.g., geek tool, warm lifestyle, playful & vibrant, editorial reading, quiet luxury, dark avant-garde, Song-dynasty celadon minimalism (`宋式清冷`), or a custom brand color.
3. **Target Stack (optional)**: Web/React, CSS/Vue, iOS SwiftUI, React Native, or Flutter.

### What It Outputs (7 Modules)

0. **Product & UX Blueprint**: 1-sentence JTBD, breadboarding flow, simplification checklist, Laws of UX audit, and microcopy.
1. **Personality Profile**: Visual tone, neutral color temperature, radius scale, typography, icon set, motion feel, and copy voice.
2. **Complete Color System**: 8-step tinted neutrals, 5-step brand scale, paired semantic states, and dark-mode elevation rules.
3. **Design & Motion Tokens**: Copy-paste CSS variables (or framework-specific tokens) with `prefers-reduced-motion` fallbacks.
4. **Layout & Component Blueprint**: Information hierarchy, 8pt spacing table, component specs (`tabular-nums`, button hierarchy), and empty/error states.
5. **Motion & Library Blueprint**: Recommended motion library, per-interaction timing/curve specs, and zero-motion zones.
6. **Pre-Ship Audit Checklist**: Tailored `❌ Common Pitfall → ✅ Acceptance Standard` checklist covering product, visual, and motion details.

## License

[MIT](./LICENSE) © 2026 7213xx
