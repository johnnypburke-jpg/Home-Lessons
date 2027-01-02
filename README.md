# Learning Projects — iPad PWA + Google Drive Sync

Unified offline-first iPad PWA for all three tracks (**First Grade(ish)**, **Kindergarten(ish)**, and **Three(ish)**), with IndexedDB persistence, JSON backup/restore, and automatic Google Sheet + Google Drive sync.

## Structure
- `index.html` — Unified iPad PWA hub (3 track cards, Family Science card, Drive Sync & Backup dialog)
- `manifest.json`, `sw.js`, `icon.svg` — Offline PWA shell for Safari **Add to Home Screen** + iPadOS **Guided Access**
- `apps/first-grade/index.html`, `apps/kindergarten/index.html`, `apps/three/index.html` — Self-contained single-file lesson apps (pre-seeded with Dec 18 results, IndexedDB + localStorage + Drive sync, Quick Score for hands-on blocks, End early, sibling prep strip, print CSS)
- `drive-sync/Code.gs` & `drive-sync/SETUP.md` — Google Apps Script to sync results to `Progress & Checkpoint Tracker` and back up JSON to Google Drive
- `drive-sync/LIVE-SYNC-SETUP.md` — 2-minute Firebase RTDB setup for 3-screen live control (`?role=parent` on Phone, `?role=kid` on iPad, `?role=tv` on Google TV 4K)
- `curriculum/` & `progress/` — Source-of-truth v2 plans, decisions log, and exported results

## Hosting on Cloudflare Workers (private repo, free HTTPS for iPad PWA)
The site is served by a Cloudflare Worker named `home-lessons` at `https://home-lessons.johnny-p-burke.workers.dev`, so this repo can stay private.
- `wrangler.jsonc` serves the repo root as static files. `.assetsignore` keeps `AGENTS.md`, `curriculum/`, `progress/`, `drive-sync/` and other notes off the web.
- `_headers` and `robots.txt` ask search engines not to index the site.
- Connect the repo in **Cloudflare → Workers & Pages → Create → Import a repository** (deploy command `npx wrangler deploy`) so every push to `main` deploys.
- Manual deploy: `npm install` then `npm run deploy`.

Saved progress lives in each device's browser storage for the site's address. After moving from the old GitHub Pages address, use **Export JSON** on the old site and **Import JSON** on the new one on each iPad, and re-enter the Drive Sync and Live Room settings.

## Local testing
Serve the folder over localhost (required for Service Worker + clean origin storage):
```powershell
npx -y http-server . -p 8080
```
Then open `http://localhost:8080/index.html`.
