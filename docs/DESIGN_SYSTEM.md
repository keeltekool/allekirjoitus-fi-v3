# Allekirjoitus.fi V3 — Design System Reference

## Brand Colors

| Token | Hex | Usage |
|-------|-----|-------|
| `--allekirjoitus-orange` | `#ef4224` | Primary brand color |
| `--allekirjoitus-orange-alt` | `#e23013` | Buttons, CTAs, borders |
| `--allekirjoitus-orange-hover` | `#bd2605` | Hover/active states |
| `--allekirjoitus-black` | `#231f20` | Logo text color |
| `--allekirjoitus-text` | `#010101` | Body text |
| `--text-black` | `#000000` | Headings |
| `--allekirjoitus-white` | `#ffffff` | Backgrounds |
| `--allekirjoitus-gray` | `#bebdbd` | Secondary elements, ".fi" text |
| `--allekirjoitus-gray-light` | `#f2f2f2` | Alternate section backgrounds |
| `--gray-border` | `#e5e5e5` | Borders, dividers |
| `--gray-400` | `#9ca3af` | Language switcher separator |
| `--gray-500` | `#6b7280` | Muted text, labels |
| `--gray-600` | `#4b5563` | Secondary text |

## Typography

### Font Families
- **Headings:** `'Barlow Condensed', Helvetica, Arial, sans-serif` (Google Fonts)
- **Body:** `'Metropolis', 'Helvetica Neue', Helvetica, Arial, sans-serif` (local OTF)

### Type Scale

| Element | Font | Size | Weight | Line-height |
|---------|------|------|--------|-------------|
| H1 (Hero) | Barlow Condensed | 68px (desktop) / 52px (mobile) | 500 | 1.1 |
| H2 (Section title) | Barlow Condensed | 51px | 500 | 1.2 |
| H2 (About) | Barlow Condensed | 36px | 400 | 1.2 |
| H3 (Benefits) | Barlow Condensed | 30px | 400 | 1.3 |
| H3 (Pricing card) | Barlow Condensed | 20px | 600 | 1.3 |
| Body | Metropolis | 17px | 400 | 1.65 |
| Small/labels | Metropolis | 14px | 500 | 1.45 |

## Layout

| Token | Value |
|-------|-------|
| `--container-max` | 1200px |
| `--container-narrow` | 750px |
| Container padding | 0 1rem |

## Button Styles

| Class | Style |
|-------|-------|
| `.btn-outline` | Orange border, transparent bg, rounded (30px), hover fills orange |
| `.btn-filled-sm` | Solid orange bg, white text, rounded |
| `.btn-outline-sm` | Smaller outline variant for pricing cards |
| `.btn-submit` | Solid orange, 4px radius (forms) |
| `.btn-text-link` | Text-only with arrow icon |
| `.login-btn` | Header login — outline, 40px radius |

## Responsive Breakpoints

| Breakpoint | Target |
|------------|--------|
| 544px | Small mobile |
| 768px | Tablet / large mobile |
| 900px | Process flow collapse |
| 1024px | Desktop |

## Component Patterns

### Section alternation
White (`.section-white`) and gray (`.section-gray`) backgrounds alternate.

### Cards
Rounded corners (16–20px), subtle border (`1.6px solid #e5e5e5`), hover adds orange border + shadow.

### Client logos
Grayscale filter with 0.6 opacity, full color on hover. `mix-blend-mode: multiply` removes white backgrounds.

### FAQ accordion
Vanilla JS, single-open behavior (opening one closes others). Nested inside a collapsible "FAQ" toggle.

## Icon System
All section icons are inline SVGs in the HTML. Brand icons from the design system are PNGs in `assets/icons/`.
