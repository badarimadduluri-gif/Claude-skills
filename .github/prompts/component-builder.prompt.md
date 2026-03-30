# Component Builder — Reusable UI Components

Use this when building individual UI components: buttons, cards, navbars, modals, forms, tables, etc.

## Component Architecture Rules

Every component must follow this pattern:

```tsx
// 1. Named export (not default)
// 2. TypeScript interface for props
// 3. Variant system via cva() or manual className logic
// 4. Forward ref when wrapping native elements
// 5. Composed with cn() utility

import { cn } from "@/lib/utils"
import { motion } from "framer-motion"
import { cva, type VariantProps } from "class-variance-authority"

const buttonVariants = cva(
  // base classes always applied
  "inline-flex items-center justify-center rounded-lg font-semibold transition-all focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring disabled:pointer-events-none disabled:opacity-50",
  {
    variants: {
      variant: {
        default:   "bg-primary text-primary-foreground hover:bg-primary/90 active:scale-[0.98]",
        outline:   "border border-border bg-transparent hover:bg-accent hover:text-accent-foreground",
        ghost:     "hover:bg-accent hover:text-accent-foreground",
        destructive: "bg-destructive text-destructive-foreground hover:bg-destructive/90",
        glow:      "bg-primary text-primary-foreground shadow-[0_0_20px_rgba(99,102,241,0.5)] hover:shadow-[0_0_30px_rgba(99,102,241,0.8)]",
      },
      size: {
        sm:   "h-8 px-3 text-sm",
        md:   "h-10 px-4 text-sm",
        lg:   "h-12 px-6 text-base",
        xl:   "h-14 px-8 text-lg",
        icon: "h-10 w-10",
      }
    },
    defaultVariants: { variant: "default", size: "md" }
  }
)
```

## Card Component Variants

```tsx
// Glass Card
<div className="rounded-2xl backdrop-blur-xl bg-white/10 border border-white/20 p-6 shadow-xl">

// Bordered Card
<div className="rounded-xl border border-border bg-card p-6 shadow-sm hover:shadow-md transition-shadow">

// Elevated Card
<div className="rounded-2xl bg-card p-6 shadow-[0_8px_30px_rgb(0,0,0,0.12)] hover:-translate-y-1 transition-transform">

// Gradient Border Card
<div className="rounded-xl p-[1px] bg-gradient-to-br from-primary via-accent to-secondary">
  <div className="rounded-xl bg-background p-6">

// Bento Card (variable size grid)
<div className="rounded-2xl bg-card border border-border p-6 col-span-2 row-span-2">
```

## Form Components

```tsx
// Input with floating label
<div className="relative">
  <input
    className="peer h-12 w-full rounded-lg border border-border bg-background px-4 pt-4 text-sm placeholder-transparent focus:outline-none focus:ring-2 focus:ring-primary"
    placeholder="Email"
  />
  <label className="absolute left-4 top-1 text-xs text-muted-foreground transition-all peer-placeholder-shown:top-3.5 peer-placeholder-shown:text-sm peer-focus:top-1 peer-focus:text-xs peer-focus:text-primary">
    Email
  </label>
</div>

// Select dropdown (shadcn)
// Always use shadcn/ui Select, never native <select>

// Checkbox with custom styling
<div className="flex items-center gap-2">
  <div className="h-5 w-5 rounded border-2 border-primary bg-primary flex items-center justify-center">
    <Check className="h-3 w-3 text-white" />
  </div>
  <label className="text-sm">Accept terms</label>
</div>
```

## Navigation Components

### Sticky Navbar Pattern
```tsx
"use client"
import { useEffect, useState } from "react"
import { motion } from "framer-motion"

export function Navbar() {
  const [scrolled, setScrolled] = useState(false)

  useEffect(() => {
    const onScroll = () => setScrolled(window.scrollY > 20)
    window.addEventListener("scroll", onScroll)
    return () => window.removeEventListener("scroll", onScroll)
  }, [])

  return (
    <motion.header
      initial={{ y: -100 }}
      animate={{ y: 0 }}
      className={cn(
        "fixed top-0 z-50 w-full transition-all duration-300",
        scrolled
          ? "backdrop-blur-xl bg-background/80 border-b border-border shadow-sm"
          : "bg-transparent"
      )}
    >
      <nav className="mx-auto flex h-16 max-w-7xl items-center justify-between px-4 md:px-8">
        {/* Logo */}
        {/* Nav Links — hidden on mobile */}
        {/* CTA Button */}
        {/* Mobile Hamburger */}
      </nav>
    </motion.header>
  )
}
```

### Mobile Menu Pattern
```tsx
const [mobileOpen, setMobileOpen] = useState(false)

<motion.div
  initial={{ opacity: 0, height: 0 }}
  animate={{ opacity: mobileOpen ? 1 : 0, height: mobileOpen ? "auto" : 0 }}
  className="overflow-hidden md:hidden"
>
  <div className="flex flex-col gap-4 p-4 border-t border-border">
    {navLinks.map(link => (
      <a key={link.href} href={link.href} className="text-sm font-medium hover:text-primary transition-colors">
        {link.label}
      </a>
    ))}
  </div>
</motion.div>
```

## Hero Section Patterns

### SaaS Hero
```tsx
<section className="relative min-h-screen flex items-center justify-center overflow-hidden">
  {/* Background gradient blob */}
  <div className="absolute inset-0 -z-10">
    <div className="absolute top-1/4 left-1/4 w-96 h-96 bg-primary/20 rounded-full blur-3xl" />
    <div className="absolute bottom-1/4 right-1/4 w-96 h-96 bg-accent/20 rounded-full blur-3xl" />
  </div>

  <div className="text-center max-w-4xl mx-auto px-4">
    {/* Eyebrow */}
    <motion.div initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }}>
      <span className="inline-flex items-center gap-2 rounded-full border border-primary/20 bg-primary/10 px-4 py-1.5 text-xs font-semibold uppercase tracking-widest text-primary">
        ✦ New · v2.0 just launched
      </span>
    </motion.div>

    {/* H1 */}
    <motion.h1
      initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }} transition={{ delay: 0.1 }}
      className="mt-6 text-5xl md:text-7xl font-bold leading-none tracking-tight"
    >
      Build faster.<br />
      <span className="bg-gradient-to-r from-primary to-accent bg-clip-text text-transparent">
        Ship better.
      </span>
    </motion.h1>

    {/* Subtext */}
    <motion.p
      initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }} transition={{ delay: 0.2 }}
      className="mt-6 text-lg text-muted-foreground max-w-2xl mx-auto"
    >
      Your value proposition here. Keep it under 20 words. Focus on the outcome, not the feature.
    </motion.p>

    {/* CTAs */}
    <motion.div
      initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }} transition={{ delay: 0.3 }}
      className="mt-8 flex flex-col sm:flex-row gap-4 justify-center"
    >
      <Button size="lg">Get started free →</Button>
      <Button size="lg" variant="outline">See demo</Button>
    </motion.div>

    {/* Social proof */}
    <motion.p
      initial={{ opacity: 0 }} animate={{ opacity: 1 }} transition={{ delay: 0.4 }}
      className="mt-4 text-sm text-muted-foreground"
    >
      Join 10,000+ teams · No credit card required
    </motion.p>
  </div>
</section>
```

## Pricing Cards Pattern
```tsx
// Always 3 tiers: Basic, Pro (highlighted), Enterprise
// Pro tier gets: scale-105, ring-2, "Most Popular" badge

<div className="grid grid-cols-1 md:grid-cols-3 gap-6 max-w-5xl mx-auto">
  {plans.map((plan, i) => (
    <motion.div
      key={plan.name}
      variants={cardVariants}
      className={cn(
        "rounded-2xl border p-8 flex flex-col",
        plan.featured
          ? "border-primary ring-2 ring-primary ring-offset-2 bg-primary/5 scale-105"
          : "border-border bg-card"
      )}
    >
      {plan.featured && (
        <span className="self-start rounded-full bg-primary px-3 py-1 text-xs font-semibold text-primary-foreground mb-4">
          Most Popular
        </span>
      )}
      <h3 className="text-xl font-bold">{plan.name}</h3>
      <div className="mt-4 flex items-baseline gap-1">
        <span className="text-4xl font-bold">${plan.price}</span>
        <span className="text-muted-foreground">/mo</span>
      </div>
      <ul className="mt-6 flex-1 space-y-3">
        {plan.features.map(f => (
          <li key={f} className="flex items-center gap-2 text-sm">
            <Check className="h-4 w-4 text-primary flex-shrink-0" />
            {f}
          </li>
        ))}
      </ul>
      <Button className="mt-8 w-full" variant={plan.featured ? "default" : "outline"}>
        Get started
      </Button>
    </motion.div>
  ))}
</div>
```

## Modification Protocol

When asked to change a component:
1. Only change what was asked — don't rebuild the whole component
2. Preserve all animation variants
3. Keep TypeScript types intact
4. Maintain variant system — add new variants rather than replacing
5. Test all states still work after change
