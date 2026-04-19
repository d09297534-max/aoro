# AORO CORE — Website

Marketing site for **AORO CORE, Inc.** — the operating system for critical
infrastructure (energy, defense, finance, government).

- Live domain: `www.aorocore.com`
- Entity: AORO CORE, Inc. — Delaware, USA (C-Corp)

## Stack

Static site — zero build step.

- `index.html` — markup / content
- `styles.css` — design system (dark, mission-grade aesthetic)
- `script.js` — mobile nav + minor enhancements
- `assets/` — favicon + static assets

## Local preview

Any static server works, e.g.:

```
python3 -m http.server 8080
```

Then open http://localhost:8080.

## Deploy

Upload the repo root to any static host (Cloudflare Pages, Netlify,
Vercel, S3 + CloudFront, GitHub Pages). Point `www.aorocore.com` at the host.

## Structure of the page

1. Hero — positioning statement
2. Platform — the AORO CORE substrate (Connect / Reason / Act / Defend)
3. Products — OS, OS CRM, Sentinel Governance, Sentinel Grid, MONEY, Defense, Gov
4. Industries
5. Manifesto
6. Company (Delaware Inc. details)
7. Contact form
8. Footer
