# After Hours — Minroukagenou's Anime Index

A fast, static editorial anime archive and taste-prediction engine built from **MyAnimeList (`Minroukagenou`)** + **AniList** cross-site data.

## Features
- **453 MAL entries** (`251 Completed`, `173 Plan to Watch`, `18 On-Hold`, `11 Dropped`) + **6 Featured Picks**
- **Learned Taste DNA & Match Engine** — scores every Plan-to-Watch title using franchise/sequel links, AniList collaborative recommendation votes, Bayesian-shrunk genre/tag/studio affinities, and MAL + AniList consensus scores
- **Cinematic Full-Bleed Transitions** — clicking any show transitions its artwork smoothly into the background behind honest, spoiler-free late-night notes
- **Fast Client-Side Navigation** — sticky status tabs, debounced search, sorting, length toggle, verdict filters, genre chips, and lazy chunked rendering

## Files
- `index.html` — complete UI, styles, filtering, and cinematic detail scene
- `data.js` — `TASTE_PROFILE`, `FEATURED_PICKS`, and `ANIME_LIBRARY` (edit freely!)
- `images/` — local cover and banner artwork for the 6 featured spotlights
- `.nojekyll` — ensures clean static serving on GitHub Pages

## Deploy on GitHub Pages
1. Create a public repository on GitHub (e.g., `after-hours-anime`).
2. Upload these files (or push this local repo to your remote URL).
3. Go to **Settings → Pages → Source: Deploy from a branch (`main` / `/ (root)`) → Save**.
4. Open your live link at `https://<your-username>.github.io/<repo-name>/`.
