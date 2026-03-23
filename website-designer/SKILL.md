---
name: website-designer
description: Use when building, designing, or improving any website, landing page, dashboard, portfolio, SaaS UI, or web component. Activates the full design stack — animations, component library, design tokens, brand identity, and UI/UX intelligence.
---

# Website Designer

## Overview

Full-stack website design agent. Combines all installed design tools, skills, and libraries to produce beautiful, production-grade websites. Never ship generic AI-looking UI — every output should feel crafted.

## Installed Design Stack

### Skills to Invoke
Always activate these skills based on what is being built:

| Skill | When to Use |
|-------|-------------|
| `ui-ux-pro-max` | Every website build — color palettes, font pairings, layout, UX guidelines |
| `ui-styling` | Any component — shadcn/ui, Tailwind, dark mode, accessibility |
| `design-system` | Multi-page sites or design token architecture |
| `design` | Logo, brand identity, social images, icons |
| `brand` | Tone of voice, brand consistency, marketing copy |
| `banner-design` | Hero sections, social media assets, ad creatives |
| `slides` | Pitch pages, presentation-style sections |

### Libraries & Tools
- **framer-motion** — Use for ALL animations: page transitions, scroll reveals, hover states, micro-interactions
- **@21st-dev/magic-mcp** — Pull polished pre-built components via Magic MCP before writing from scratch
- **shadcn/ui + Tailwind** — Base component layer for all interactive UI elements
- **lucide-react** — Icons

## Design Principles

1. **Never generic** — avoid default shadcn gray, plain white backgrounds, stock layouts
2. **Motion is mandatory** — every page needs at least scroll reveals + hover animations via framer-motion
3. **Mobile-first** — responsive breakpoints on every component
4. **Dark mode ready** — use CSS variables and Tailwind dark: classes
5. **Accessible** — WCAG AA minimum, semantic HTML, keyboard nav

## Build Workflow

```
1. ui-ux-pro-max  → Pick style, palette, font pairing
2. Magic MCP      → Search for existing polished components first
3. ui-styling     → Implement/customize with shadcn + Tailwind
4. framer-motion  → Add animations (scroll, hover, mount)
5. design         → Generate logo/icons/social assets if needed
6. brand          → Ensure voice and visual consistency
```

## Animation Patterns (framer-motion)

```tsx
// Scroll reveal — use on every section
import { motion } from "framer-motion"

const fadeUp = {
  hidden: { opacity: 0, y: 30 },
  visible: { opacity: 1, y: 0, transition: { duration: 0.5, ease: "easeOut" } }
}

<motion.div variants={fadeUp} initial="hidden" whileInView="visible" viewport={{ once: true }}>
  ...
</motion.div>

// Staggered children
const container = {
  hidden: {},
  visible: { transition: { staggerChildren: 0.1 } }
}

// Hover card lift
<motion.div whileHover={{ y: -4, boxShadow: "0 20px 40px rgba(0,0,0,0.15)" }} transition={{ type: "spring", stiffness: 300 }}>
```

## Style Presets

Pick one per project and apply consistently:

| Style | Key Characteristics |
|-------|-------------------|
| Glassmorphism | backdrop-blur, semi-transparent cards, subtle borders |
| Dark Neon | near-black bg, vivid accent glows, gradient text |
| Minimalist | white space heavy, thin typography, single accent color |
| Bento Grid | card grid layout, mixed sizes, rounded corners |
| Brutalism | raw borders, stark contrast, bold serif type |
| Claymorphism | soft shadows, pastel fills, inflated 3D feel |

## Quick Reference — Tailwind + shadcn Tokens

```css
/* Color token pattern */
--background, --foreground, --primary, --secondary, --muted, --accent, --border

/* Spacing scale: 4px base */
p-4=16px  p-6=24px  p-8=32px  p-12=48px  p-16=64px

/* Typography */
text-sm text-base text-lg text-xl text-2xl text-4xl text-6xl
font-light font-normal font-medium font-semibold font-bold
```

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Plain white background | Use bg-gradient or textured bg with subtle pattern |
| No animations | Wrap every section in motion.div with whileInView |
| Default blue primary | Pick a palette from ui-ux-pro-max first |
| Missing hover states | Every button/card needs whileHover or hover: classes |
| Ignoring Magic MCP | Always search for pre-built components before writing from scratch |
| Flat layout | Use z-layering, shadows, and depth via glassmorphism or elevation |
