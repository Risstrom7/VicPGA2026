[README.md](https://github.com/user-attachments/files/36134690/README.md)
# Victorian PGA Championship – Live scores

Live scoring site for the 2026 Victorian PGA Championship (OCS tournament 1061),
Moonah Links (Open and Legends courses), 10–13 December 2026.

`index.html` is the whole site – one self-contained file. It reads live data from the
PGA of Australia OCS feeds (`api.aus.ocs-software.com`) and refreshes every 20 seconds.

## Tabs
Overview · Full Leaderboard · On course – Open / On course – Legends (Rounds 1–2) · On course (Rounds 3–4) · Team · Draw · Stats · Scoring Centre · Playoff (only shown during a playoff)

## Updating
Replace `index.html` with the new version and commit. The site updates once GitHub Pages / Netlify redeploys.
The current build is shown in the top bar (e.g. "Build 10 Dec 13:55").

## Settings (top of each tab's script inside index.html)
- `SEASON`, `TOURN`, `START_DATE` – event to show
- `MINUTES` (On course) – minutes allowed per hole for each course, used for pace of play
- `PACE_GRACE_SEC` – buffer before a group card turns orange (180 = 3 minutes)
- `MARQUEE_PLAYERS` (Overview) – names exactly as they appear in the feed
