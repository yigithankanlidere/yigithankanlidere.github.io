# Yigithan Kanlıdere — Personal Site & Honest Blog

Single-file editorial personal website and **Honest Blog** built with zero frameworks, no build step, and pure HTML/CSS/JS.

## Overview

- **Home**: Asymmetric 12-column Swiss editorial dossier presenting the Turkey–EU B2B commercial corridor (`BURSA, TÜRKİYE · 40.18°N / WARSAW, PL · 52.23°N`), a geometric SVG corridor route schematic, an expandable commercial track record ledger (`Estella Sp. z o.o.`, `Hardtank`, `Anemos Ltd.`), capabilities & education strip, and a dark contact dossier footer with one-click copy buttons.
- **Honest Blog**: Magazine-index view with category filters (`All`, `Sales & Export`, `Rebuilding`, `AI Without Hype`), two editable starter drafts persisted in `localStorage`, a slide-over reading drawer with reading time, `Copy for LinkedIn`, `Edit`, and two-step `Delete`, plus a `+ Write New Post` composer modal.

## Run Locally

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## Notes

- All blog posts and edits are stored locally in the browser under `localStorage` key `yk_honest_blog_posts_v1`.
- LinkedIn links currently point to a LinkedIn people search URL for Yigithan Kanlıdere; replace with your exact `/in/...` profile URL before publishing if preferred.
- Fonts (`Instrument Serif`, `Inter`, `JetBrains Mono`) load from Google Fonts with clean local fallbacks.
