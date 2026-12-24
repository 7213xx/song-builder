# Song Builder (`song-builder`)

**English** | [简体中文](./README.zh-CN.md)

An all-in-one **Product Logic × Visual Aesthetics × Fluid Motion** Agent Skill for indie developers and product builders.

Song Builder combines **JTBD / Shape Up / Simple and Usable / Laws of UX / Hooked / Microcopy** product methodology, **Refactoring UI** visual engineering principles, and **Apple Fluid Interfaces / Emil Kowalski** motion guidelines to turn an app idea or page description into ready-to-code product, UI, design token, and motion specifications.

## Structure

```text
song-builder/
├── SKILL.md                          # Core methodology, 10 rules across 3 layers, and 7 output modules
└── references/
    ├── product-ux-laws.md            # Product logic, JTBD, 4-strategy simplification, and Laws of UX guardrails
    ├── style-archetypes.md           # Style archetypes, color temperature, and personality calibration
    ├── page-patterns.md              # Information architecture and component recipes by page type
    └── motion-guidelines.md          # Fluid motion principles, easing/spring tokens, and library picks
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

1. **App Type / Page Content**: e.g., subscription manager, habit tracker, AI podcast reader, paywall, personal profile, analytics dashboard, settings form.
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
