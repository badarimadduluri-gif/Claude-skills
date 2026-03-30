# UI/UX Intelligence — Design System & Visual Decision Engine

Use this prompt when you need to make design decisions: choosing colors, fonts, spacing, layouts, interaction patterns, or accessibility rules.

## Color Palette System — 20 Curated Palettes

### Dark / Tech Palettes
| Name | Primary | Accent | Background | Text |
|------|---------|--------|------------|------|
| Midnight Indigo | #6366f1 | #a5b4fc | #0f0f1a | #e2e8f0 |
| Neon Emerald | #10b981 | #34d399 | #020c07 | #d1fae5 |
| Cyber Violet | #8b5cf6 | #c4b5fd | #0d0b14 | #ede9fe |
| Blood Orange | #f97316 | #fb923c | #100803 | #fff7ed |
| Arctic Cyan | #06b6d4 | #67e8f9 | #050f12 | #cffafe |

### Light / SaaS Palettes
| Name | Primary | Accent | Background | Text |
|------|---------|--------|------------|------|
| Cloud Blue | #3b82f6 | #60a5fa | #f8fafc | #1e293b |
| Sage Green | #059669 | #34d399 | #f0fdf4 | #052e16 |
| Rose Gold | #f43f5e | #fb7185 | #fff1f2 | #881337 |
| Warm Amber | #d97706 | #fbbf24 | #fffbeb | #451a03 |
| Slate Pro | #475569 | #94a3b8 | #f8fafc | #0f172a |

### Luxury / Editorial Palettes
| Name | Primary | Accent | Background | Text |
|------|---------|--------|------------|------|
| Champagne | #b8860b | #d4af37 | #faf9f6 | #1a1209 |
| Obsidian | #1c1c1e | #c0c0c0 | #ffffff | #1c1c1e |
| Forest & Fog | #2d5016 | #8bc34a | #f5f5f0 | #1a2e0d |
| Navy Ivory | #0a1628 | #c9a84c | #fefdf8 | #0a1628 |
| Plum Silk | #6b21a8 | #d8b4fe | #faf5ff | #3b0764 |

### Gradient Combos (for hero backgrounds)
```css
/* Electric */         background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
/* Sunset */           background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
/* Ocean */            background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
/* Dark Matter */      background: linear-gradient(135deg, #0c0c0c 0%, #1a1a2e 50%, #16213e 100%);
/* Aurora */           background: linear-gradient(135deg, #a18cd1 0%, #fbc2eb 100%);
```

## Typography Pairings — 15 Curated Combos

| # | Style | Display Font | Body Font | Use Case |
|---|-------|-------------|-----------|----------|
| 1 | Modern SaaS | Space Grotesk 700 | DM Sans 400 | Tech startups, dashboards |
| 2 | Editorial | Playfair Display 800 | Source Serif 4 400 | Magazines, portfolios |
| 3 | Minimal | Syne 800 | Inter 400 | Agencies, product |
| 4 | Luxury | Cormorant Garamond 600 | Nunito Sans 300 | Fashion, premium brands |
| 5 | Bold | Clash Display 700 | Satoshi 400 | Creative agencies |
| 6 | Technical | JetBrains Mono 700 | IBM Plex Sans 400 | Dev tools, fintech |
| 7 | Warm | Fraunces 700 | Lato 400 | Food, lifestyle, wellness |
| 8 | Geometric | Raleway 800 | Open Sans 400 | Corporate, consulting |
| 9 | Expressive | Bebas Neue | Montserrat 400 | Sports, entertainment |
| 10 | Refined | EB Garamond 600 | Libre Baskerville 400 | Law, finance, editorial |

## Spacing Scale (Use These Exact Values)

```
xs:  4px   (0.25rem)  — icon gap, badge padding
sm:  8px   (0.5rem)   — input padding, tight spacing
md:  16px  (1rem)     — default element spacing
lg:  24px  (1.5rem)   — card padding, section dividers
xl:  40px  (2.5rem)   — section gap on mobile
2xl: 64px  (4rem)     — section gap on tablet
3xl: 96px  (6rem)     — section gap on desktop
4xl: 128px (8rem)     — hero padding, big sections
```

## Layout Grid Rules

- **12-column grid** always — never fixed pixel widths on containers
- Max content width: `1280px` — wider feels disconnected
- Sidebar layouts: `240px` fixed sidebar, rest fluid
- Hero: full-viewport-height `min-h-screen`
- Card grids: `grid-cols-1 md:grid-cols-2 lg:grid-cols-3` default

## Interaction & Touch Rules

- Minimum touch target: **44×44px** — never smaller for clickables
- Hover transitions: **150-200ms** ease-out (fast = snappy)
- Page transitions: **300-400ms** ease-in-out
- Loading states: skeleton screens > spinners for content areas
- Feedback within **100ms** of user action

## Accessibility Rules (Non-Negotiable)

```
Contrast ratio:     4.5:1 minimum for body text
                    3:1 minimum for large text (18px+ bold or 24px+)
Focus indicators:   2px solid ring, visible on all interactive elements
Alt text:           all <img> tags, all icon-only buttons
ARIA labels:        navigation, main, footer landmark regions
Keyboard nav:       Tab order logical, skip-to-content link at top
Error messages:     inline, specific, not just red border
```

## Component Quality Checklist

Every component must have these states designed:
- [ ] Default
- [ ] Hover
- [ ] Focus (keyboard)
- [ ] Active/pressed
- [ ] Disabled
- [ ] Loading (where applicable)
- [ ] Error (for form inputs)
- [ ] Empty (for data lists)

## 10 Common Anti-Patterns to Avoid

1. **Emoji as structural icons** — use lucide-react icons instead
2. **Inconsistent border-radius** — pick one value and use it everywhere
3. **Poor dark mode contrast** — always check text on dark backgrounds
4. **Layout shift on hover** — never change layout, only visual styling
5. **All-caps body text** — only for eyebrows/labels (6+ words max)
6. **Centered long paragraphs** — center only short text (< 3 lines)
7. **Missing loading states** — every async action needs visual feedback
8. **Generic stock photography** — use abstract gradients or illustrations
9. **Too many font weights** — max 3 weights per project
10. **Inconsistent spacing** — always use the spacing scale above

## Pre-Delivery Checklist

Run this before calling anything complete:
- [ ] Responsive at 375px, 768px, 1024px, 1280px
- [ ] All interactive states (hover, focus, active) implemented
- [ ] Dark mode doesn't break any components
- [ ] All images have alt text
- [ ] No console errors
- [ ] Animations don't trigger on page load (use `whileInView`)
- [ ] No layout shift during animations
- [ ] CLS score acceptable (no elements jumping)
