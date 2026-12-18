# tbi-games

Static site behind **games.thebolditalic.com** — The Bold Italic's games hub.

Deployed to Vercel (project `tbi-games`). No build step; files are served as-is from the repo root.

## Structure
- `index.html` — games hub / landing page
- `crosswords/` — daily crossword game
- `fog_city_frenzy/` — Fog City Frenzy
- `assets/` — shared images + fonts
- `vercel.json` — routing (ads.txt redirect to the main site)

## Adding a game
Add a folder with its own `index.html`, drop a card/link into `index.html`, commit. Vercel auto-deploys on push to `main`.

<!-- git-backed 2026-07-11T23:18:23Z -->

## The Trolley Problem
Full systems + build doc (architecture, cadence, pipeline, image sizing, Supabase, banner iframe): [`trolley_problem/TROLLEY-BUILD.md`](trolley_problem/TROLLEY-BUILD.md). Any Claude working on this game should read it first.

## The footer
The hub and each game's page end with the same footer as thebolditalic.com (logo, Quick Links, newsletter box). It is not
kept here: one line in each page's `<head>` loads `https://events.thebolditalic.com/assets/tbi-footer.js` (repo
`tbi-events-frontend`), which draws it as the last thing in `#wrapper`. Under `/la/` it draws the Los Angeles footer.
A new game page gets the footer by copying that line. How it works and how to change it: MAINTENANCE.md in that repo.
