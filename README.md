# IPL Auction Arena 🏏

A fan-made, browser-based IPL auction simulator. Pick the franchises you and your friends will represent, then run a live mock auction — Marquee sets, right-to-match, an auctioneer console with going-once/going-twice/sold/unsold, and online rooms for friends on different devices.

**Live demo:** [https://nikhil-vemula20.github.io/fan-ipl-auction-arena/](https://nikhil-vemula20.github.io/fan-ipl-auction-arena/)

## Features
- Official 2027 retained squads, purses, and the 3 December auction list (282 players, 39 sets)
- Animated team-selection carousel with squad previews
- Pass-and-play on one device, or online rooms with separate links for friends and the auctioneer
- Auctioneer console (going once / going twice / sold / unsold), with sound effects and win celebrations
- Random or official lot order, Right-to-Match handling, live standings

## Tech
Single self-contained `index.html` — vanilla JavaScript, Tailwind (compiled), no build step. Online rooms use Firebase (Firestore + Anonymous Auth), configured at runtime through the in-app setup dialog — no secrets are committed to this repo.

## Run it locally
Just open `index.html` in a browser, or serve the folder with any static file server:
```bash
npx serve .
```

## Deploy
- **Netlify / Cloudflare Pages:** drag this folder onto Netlify Drop, or connect this repo for auto-deploys. The included `_headers` file sets security headers (Netlify/Cloudflare only).
- **GitHub Pages:** Settings → Pages → Deploy from branch → `main` → `/ (root)`.

## Disclaimer
Fan-made project for entertainment. Not affiliated with, endorsed by, or connected to the BCCI, the Indian Premier League, Tata, or any franchise. All names, logos and trademarks belong to their respective owners.
