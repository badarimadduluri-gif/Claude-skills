# Claude Skills — Design Intelligence Library

A personal library of AI prompts and skills for building production-grade websites, UIs, and design systems.

Works with:
- **Claude Code CLI** (home computer) — skills activate automatically
- **GitHub Copilot in VS Code** (work computer, zero installs needed) — use `.prompt.md` files

---

## Setup — Work Computer (VS Code + Copilot, No Install)

**1. Clone this repo anywhere on your machine:**
```bash
git clone https://github.com/badarimadduluri-gif/Claude-skills.git
```

**2. Open the cloned folder in VS Code** (or copy `.github/` folder into your project)

**3. Enable prompt files** — open VS Code User Settings JSON (`Ctrl+Shift+P` → "Open User Settings JSON") and add:
```json
{
  "chat.promptFiles": true,
  "chat.promptFilesLocations": {
    ".github/prompts": true
  }
}
```

**4. Open Copilot Chat** (`Ctrl+Shift+I`) and use `#` to reference any prompt:
```
#website-designer build me a SaaS landing page for a project management tool, dark glassmorphism style
```

That's it. No npm, no CLI, no admin rights needed.

---

## Setup — Home Computer (Claude Code CLI)

Clone into your skills directory:

```bash
# Mac/Linux
git clone https://github.com/badarimadduluri-gif/Claude-skills.git ~/.claude/skills

# Windows
git clone https://github.com/badarimadduluri-gif/Claude-skills.git "$env:USERPROFILE\.claude\skills"
```

Skills activate automatically. Invoke manually with `/website-designer`, `/ui-ux-pro-max`, etc.

---

## Available Prompts (VS Code Copilot)

| Use in chat | File | What it does |
|-------------|------|-------------|
| `#website-designer` | `.github/prompts/website-designer.prompt.md` | Full website builder — structure, file layout, 6 aesthetic styles, animations, section checklists |
| `#ui-ux` | `.github/prompts/ui-ux.prompt.md` | 20 color palettes, 15 font pairings, spacing scale, accessibility rules, component quality checklist |
| `#component-builder` | `.github/prompts/component-builder.prompt.md` | Individual components — buttons, cards, navbars, heroes, pricing sections, forms |

### Always-On Context
`.github/copilot-instructions.md` is **automatically read by Copilot** in any workspace — it sets the baseline quality bar (animations, mobile-first, dark mode, accessibility) without you needing to reference it.

---

## Usage Examples

### Build a full website
```
#website-designer create a landing page for a fintech startup called "Vaultly" that helps
freelancers manage invoices. Dark neon aesthetic, with pricing section, testimonials,
and a dashboard preview mockup in the hero.
```

### Build a specific component
```
#component-builder build me a pricing section — 3 tiers: Basic $9, Pro $29 (featured),
Enterprise (custom). Glassmorphism style, framer-motion stagger on load.
```

### Get design guidance
```
#ui-ux I'm building a wellness app for Gen Z. What color palette, font pairing, and
layout style should I use? Give me the exact Tailwind values.
```

### Modify existing work
```
The hero feels too plain. Add animated gradient blobs and a subtle grid overlay.
Keep everything else the same.
```

### Change the aesthetic
```
Switch the whole site from glassmorphism to brutalism — update colors, fonts, shadows,
borders. Don't touch the layout or component structure.
```

---

## Claude Code Skills (CLI)

| Skill | Description |
|-------|-------------|
| `website-designer` | Full-stack website design — framer-motion, Magic MCP, shadcn/ui |
| `ui-ux-pro-max` | 50+ styles, 161 palettes, 57 font pairings, full UI/UX intelligence |
| `designer` | Production-grade frontend interfaces |
| `design` | Logo, brand identity, icons |
| `design-system` | Token architecture, CSS variables, component specs |
| `ui-styling` | shadcn/ui + Tailwind + dark mode + accessible components |
| `brand` | Brand voice, visual identity, style guides |
| `banner-design` | Social media, ads, hero banners |
| `slides` | HTML presentations with Chart.js |

---

## Tech Stack Used in All Builds

- **Next.js 14+** (App Router) or React + Vite
- **Tailwind CSS** — utility-first styling
- **shadcn/ui** — accessible component primitives (Radix UI)
- **framer-motion** — all animations and transitions
- **lucide-react** — icon library
- **Google Fonts** — curated pairings per project

---

## Repo Structure

```
Claude-skills/
├── .github/
│   ├── copilot-instructions.md        ← Always-on Copilot context (auto-loaded)
│   └── prompts/
│       ├── website-designer.prompt.md ← Full website builder
│       ├── ui-ux.prompt.md            ← Design intelligence
│       └── component-builder.prompt.md← UI components
├── website-designer/SKILL.md          ← Claude Code CLI version
├── ui-ux-pro-max/SKILL.md
├── designer/SKILL.md
├── ui-styling/SKILL.md
├── design-system/SKILL.md
├── brand/SKILL.md
├── banner-design/SKILL.md
└── slides/SKILL.md
```
