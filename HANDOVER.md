# Allekirjoitus.fi V3 — Webmaster Handover

**Version:** 3.0
**Date:** 2026-05-05
**Status:** Ready for production deployment

---

## What's in This Repo

This repository contains the complete, self-contained V3 redesign of the Allekirjoitus.fi landing page. Everything needed for deployment is included — no external dependencies, no build step required.

### File Inventory

```
allekirjoitus-fi-v3/
├── index.html                              # Production-ready landing page (EN)
├── HANDOVER.md                             # This file
├── assets/
│   ├── fonts/                              # Metropolis font family (5 weights)
│   │   ├── Metropolis-Light.otf            # Weight 300
│   │   ├── Metropolis-Regular.otf          # Weight 400
│   │   ├── Metropolis-Medium.otf           # Weight 500
│   │   ├── Metropolis-SemiBold.otf         # Weight 600
│   │   └── Metropolis-Bold.otf             # Weight 700
│   ├── logos/                              # Client reference logos (5 companies)
│   │   ├── LaTaplogo1_RGB.png              # LähiTapiola
│   │   ├── aktia-logo-green-rgb-download.png  # Aktia
│   │   ├── KPMG-blue-logo-RGB-logo_white-background-279.jpg  # KPMG
│   │   ├── keyloop.png                     # Keyloop
│   │   └── Fennia_Logotype_Black_RGB.png   # Fennia
│   ├── icons/                              # Brand icons from design system
│   │   ├── 01_contract_handshake.png
│   │   ├── 02_mobile_scheduling.png
│   │   ├── 03_global_security.png
│   │   ├── 04_verified_process.png
│   │   ├── 05_secure_signing.png
│   │   └── 06_international_trust.png
│   ├── illustrations/                      # Character illustrations
│   │   ├── 01_man_laptop_signing.png       # Used in contact section
│   │   ├── 02_woman_document_approved.png
│   │   ├── 03_woman_signing_screen.png
│   │   └── 04_man_mobile_approval.png
│   ├── photos/                             # Photography elements
│   │   ├── 01_phone_signing_hero.png       # Hero section image
│   │   ├── 02_laptop_hands.png
│   │   └── 03_phone_closeup.png
│   └── brand/                              # Core brand assets
│       ├── allekirjoitus-logo.svg          # Full logo (SVG)
│       ├── allekirjoitus-icon.svg          # Icon mark (SVG)
│       └── hero-background.png            # Hero section background pattern
└── docs/
    ├── WEBSITE_COPY.md                     # All page copy extracted (for editing without touching HTML)
    ├── DESIGN_SYSTEM.md                    # Colors, typography, components reference
    ├── CONTEXT_SUMMARY.md                  # Design system summary
    └── CONTENT_BRIEF_V2.md                 # Content structure & pricing data
```

---

## How to Deploy

### Static file hosting (any server)

The page is a single HTML file with all CSS inline. No build step, no Node.js, no framework.

1. Upload `index.html` and the entire `assets/` folder to your web server
2. Ensure the directory structure is preserved (assets must be at the same level as index.html)
3. Done — the page is live

### Vercel / Netlify / GitHub Pages

Push this repo to any of these services. Zero configuration needed — they serve static files by default.

### WordPress integration

To integrate into the existing WordPress site at allekirjoitus.fi:
1. Upload all files from `assets/` to the WordPress media library or a dedicated directory (e.g., `/wp-content/themes/your-theme/allekirjoitus-v3/assets/`)
2. Update the asset paths in `index.html` to match the upload location
3. Use the HTML as a custom page template or paste into a full-width page

---

## Font Licensing

| Font | Source | License |
|------|--------|---------|
| **Metropolis** | Included locally (`.otf` files) | Open-source (SIL Open Font License) |
| **Barlow Condensed** | Google Fonts CDN | Open-source (SIL Open Font License) |

Barlow Condensed loads from `https://fonts.googleapis.com`. If the site must work fully offline, download the font files and add local `@font-face` declarations.

---

## External Dependencies

**None.** All assets are local. The only external request is Barlow Condensed from Google Fonts CDN (non-critical — headings fall back to Helvetica/Arial).

---

## Page Sections (line references in index.html)

| Section | ID | Line | Description |
|---------|----|------|-------------|
| Header | — | ~1886 | Logo, navigation, login button, language switcher |
| Hero | — | ~1905 | Main headline, subtitle, CTA, hero photo |
| Service Explainer | `#what` | ~1923 | Send → Sign → Done flow with icon cards |
| Client Logos | `#clients` | ~1984 | Trusted by section (5 logos, grayscale hover) |
| Platform Capabilities | `#platform` | ~2010 | 4 enterprise feature cards |
| Pricing | `#pricing` | ~2068 | Enterprise tier + 3 portal packages (S/M/L) |
| SK Credibility | — | ~2182 | SK ID Solutions stats bar |
| Resources & FAQ | `#resources` | ~2208 | Document downloads + 7 FAQ accordions |
| Contact | `#contact` | ~2346 | Contact form + company address |
| Footer | — | ~2388 | Copyright |

---

## Asset Replacement Guide

### Swapping client logos
Replace files in `assets/logos/`. Keep filenames the same, or update the `<img src="...">` paths in the Client Logos section (~line 1990–2003).

### Changing hero image
Replace `assets/photos/01_phone_signing_hero.png`. No HTML changes needed.

### Changing hero background pattern
Replace `assets/brand/hero-background.png`. Referenced in the CSS `background-image` property.

### Updating copy/text
All text content is directly in `index.html`. Use the section map above to find the right area. Key areas:
- **Hero headline:** ~line 1910
- **Pricing:** ~lines 2068–2178
- **FAQ answers:** ~lines 2262–2340
- **Contact info:** ~lines 2346–2384

---

## Color & Typography Quick Reference

### Colors
```css
--allekirjoitus-orange: #ef4224;       /* Primary brand */
--allekirjoitus-orange-alt: #e23013;   /* Buttons/CTAs */
--allekirjoitus-orange-hover: #bd2605; /* Hover states */
--allekirjoitus-black: #231f20;        /* Logo text */
--allekirjoitus-text: #010101;         /* Body text */
--allekirjoitus-gray-light: #f2f2f2;  /* Section backgrounds */
```

### Typography
- **Headings:** Barlow Condensed (400–700)
- **Body text:** Metropolis (300–700)
- **Base size:** 17px, line-height 1.65

---

## Contact Form

The contact form at the bottom of the page is **HTML only** — it has no backend processing. To make it functional:
- Connect to a form handling service (Formspree, Netlify Forms, etc.)
- Or wire it to the existing WordPress form handler
- Or integrate with the CRM/email system

---

## Notes

- Page is responsive (mobile, tablet, desktop breakpoints at 544px, 768px, 900px, 1024px)
- All SVG icons are inline in the HTML (no external SVG files to manage)
- Client logos display in grayscale with color on hover
- FAQ uses vanilla JS accordion (no library dependencies)
- Language switcher FI link currently points to `../` — update when Finnish version is ready
