# Allekirjoitus.fi V3 Landing Page

## Overview
Redesigned enterprise-focused landing page for the Allekirjoitus.fi e-signature platform. Static HTML site — no framework, no build step. Serves as webmaster handover package.

## Stack
| Layer | Technology |
|-------|-----------|
| Frontend | Static HTML + inline CSS + vanilla JS |
| Fonts | Metropolis (local OTF) + Barlow Condensed (Google Fonts CDN) |
| Hosting | Vercel (static) |
| Repo | github.com/keeltekool/allekirjoitus-fi-v3 |

## Services
| Service | Purpose | Cost |
|---------|---------|------|
| Vercel | Static hosting | Free |
| Google Fonts | Barlow Condensed CDN | Free |

## URLs
- **Live:** https://allekirjoitus-fi-v3.vercel.app
- **GitHub:** https://github.com/keeltekool/allekirjoitus-fi-v3

## Features
- Full enterprise landing page (hero, explainer, capabilities, pricing, FAQ, contact)
- Enterprise tier (€275/mo) + Basic tier (S/M/L packages) pricing display
- AES/SES/QES signing method explainer cards
- Client logo showcase (LähiTapiola, Aktia, KPMG, Keyloop, Fennia)
- SK ID Solutions credibility section with stats
- Resources section with downloadable PDFs
- FAQ accordion (7 items)
- Contact form (HTML only — no backend)
- Responsive design (mobile/tablet/desktop)
- Complete webmaster handover docs (HANDOVER.md)

## Gotchas
- Contact form has no backend — needs wiring for production
- Language switcher FI link points to `../` — needs update when Finnish version exists
- Metropolis font is NOT on Google Fonts — must be served locally via @font-face

## Environment Variables
None — fully static site.

## Last updated
2026-05-05
