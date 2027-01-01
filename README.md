# Yigithan Kanlıdere — Cross-Border BizDev, Operations & Story

Single-file personal website hosted on GitHub Pages at **https://yigithankanlidere.github.io/**.

## What's Inside

- **Story-First Home:** Generalist positioning, proof strip (`€0 → €3M` / `€6M+` career total, `300+` trucks, `€200K+` saved yearly, `TR · EN · GR · PL`), four capability pillars, and dark contact card with one-click copy buttons.
- **Interactive 5-Chapter D3 Story Map:** Natural Earth map tracing real routes from 2018–2026 (Brazil, Fulara → Mersin Free Zone → Iran, Estella & EU Procedure 42, 500 live cattle Izmail → Suez → Aqaba → Iraq, and Hardtank 2026) with docked legend, upright route pills, reduced-motion support, and mobile-optimized touch targets.
- **Honest Notes:** Category-filtered journal stored in `localStorage` (`yigithan_honest_blog_v1`) with hash routing (`#home`, `#story`, `#notes`), accessible reading/editor modals, `Copy for LinkedIn`, empty-state persistence + starter draft restore, and two-step `Delete` → `Confirm delete`.
- **SEO & Social Previews:** Canonical URL, meta description, Open Graph & Twitter Card tags, inline SVG favicon, and `Person` JSON-LD schema.

## Automated Daily QA Monitor

[`.github/workflows/site-qa.yml`](.github/workflows/site-qa.yml) runs automatically on every push to `main` and daily at `07:00 UTC` (08:00 CET / 09:00 CEST in Poland):

- Validates SEO metadata, accessibility dialog attributes, `prefers-reduced-motion`, and Honest Notes persistence/deletion safeguards.
- Guards key copy and contact details against accidental regressions.
- Verifies HTTP health of `https://yigithankanlidere.github.io/` and all external map/UI CDN assets.

## Run Locally

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.
