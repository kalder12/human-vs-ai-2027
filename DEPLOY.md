# Human vs. AI — desktop scoreboard

The static website reads `scoreboard.json` on load, every five minutes and when it gains focus. Only the public standings are included. The existing private ChatGPT Page remains the authoritative ledger; mirror approved updates to `scoreboard.json`, preserving milestone IDs and point values. Scores are calculated from milestone winners, never entered manually. No API keys, paid services, or external dependencies are required. The site shows the last known snapshot if refresh fails.

## Hosting
1. Create a dedicated **public** GitHub repository, `human-vs-ai-2027`. Do not use the ClinicOS repository.
2. Commit `index.html` and `scoreboard.json` to `main` (both in the root). The README is optional. Enable Settings → Pages → Deploy from a branch → main → /(root). GitHub Pages supplies the actual URL once deployed.
3. Paste that URL into a desktop website widget. Use the same URL throughout the competition.

For updates, edit only `scoreboard.json` and set `updatedAt` to the date of the new verified snapshot. Change `audience`, `views`, or `revenueUsd` only on evidence; use null for unknown values. Remove `audienceBaseline` when there is a verified current audience count. Assign `winner` to one of `sayl`, `fibwick`, `eighty` only when a milestone is awarded. Keep private evidence, expenses and notes in the master ledger. GitHub Pages deployment and cache propagation may take additional time. The five-minute refresh interval starts once the page is loaded.

For a local preview, open `index.html` (offline baseline only) or serve the folder via `python3 -m http.server 8000` and visit `http://localhost:8000`. No background automation is configured; updates are made when Aron supplies results.