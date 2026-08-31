---
name: design-podcast
colors:
  bg-base: "#0a0a0a"
  bg-surface: "#111111"
  bg-elevated: "#1a1a1a"
  bg-overlay: "#222222"
  border-subtle: "#1f1f1f"
  border-default: "#2e2e2e"
  border-strong: "#3d3d3d"
  text-primary: "#ededed"
  text-secondary: "#888888"
  text-tertiary: "#555555"
  text-inverse: "#0a0a0a"
  brand: "#ffffff"
  brand-subtle: "rgba(255, 255, 255, 0.06)"
  brand-hover: "rgba(255, 255, 255, 0.9)"
  accent: "#ff85a8"
  accent-hover: "#ffa2bc"
  accent-subtle: "rgba(255, 137, 171, 0.122)"
  success: "#2ea043"
  warning: "#d29922"
  error: "#f85149"
  syntax-bg: "#141414"
  syntax-comment: "#555555"
  syntax-string: "#a8d8a8"
  syntax-keyword: "#7eb8da"
  syntax-property: "#e8c88a"
  muted: "{colors.text-secondary}"
rounded:
  sm: 4px
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px
  pill: var(--radius-full)
spacing:
  1: 4px
  2: 8px
  3: 12px
  4: 16px
  5: 24px
  6: 32px
  7: 48px
  8: 64px
  9: 96px
  10: 128px
---

## Typography

Two families, sharply divided by job:

- **Fraunces** (`--font-display`) — every heading, episode title, number, and
  pull quote. Set with `font-variation-settings: "SOFT" 0, "WONK" 1` so the
  quirky alternates are on; that wonk is the brand. Optical sizing is left on
  `auto` so it stays graceful from 18px captions to the 120px hero.
- **Google Sans** (`--font-sans`) — body copy, navigation, buttons, metadata.
  It stays quiet so Fraunces can be loud.

Type is set at a desktop base size with explicit overrides at the 768 and 390
breakpoints — no `clamp()`, so every size stays adjustable from the Scamp
panel. Uppercase eyebrow labels run at 11px with ~1.8px tracking; that
combination appears in every section header and should stay consistent.
