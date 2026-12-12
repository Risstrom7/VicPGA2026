# Victorian PGA Championship – Live scores

Live scoring site for the 2026 Victorian PGA Championship (OCS tournament 1061),
Moonah Links (Open and Legends courses), 10–13 December 2026.

`index.html` is the whole site – one self-contained file. It reads live data from the
PGA of Australia OCS feeds (`api.aus.ocs-software.com`) and refreshes every 20 seconds.

## Tabs
Overview · Full Leaderboard · On course – Open / On course – Legends (Rounds 1–2) · On course (Rounds 3–4) · Team Leaderboard · Draw · Stats · Scoring Centre · Playoff (only shown during a playoff)

## Updating
Replace `index.html` with the new version and commit. The site updates once GitHub Pages / Netlify redeploys.
The current build is shown in the top bar (e.g. "Build 12 Dec 14:05").

## Settings (top of each tab's script inside index.html)
- `SEASON`, `TOURN`, `START_DATE` – event to show
- `MINUTES` (On course) – minutes allowed per hole for each course, used for pace of play
- `PACE_GRACE_SEC` – buffer before a group card turns orange (180 = 3 minutes)
- `MARQUEE_PLAYERS` (Overview) – names exactly as they appear in the feed


## TV leaderboard (tv.html)

A separate page for a TV. There's nothing to click: it updates every 20 seconds, scrolls through the field 12 players at a time (3-second scroll, then 15 seconds still) (15 seconds a page), and rotates the side panel every 12 seconds.

Link: add `tv.html` to the end of your site address, for example `https://risstrom7.github.io/<repository-name>/tv.html`.

To show it on a TV:
1. Open the link in Chrome or Edge on the laptop connected to the TV.
2. Press F11 for full screen.
3. Mirror or extend the screen to the TV.
4. Turn off the laptop's screen saver and sleep.

Smart TV: open the same link in the TV's own browser. This is usually more reliable than casting a browser tab.

Player photos: built into tv.html, so there's no photos folder to upload. Included: Daniel Gale, Justin Warren, Lachlan Barker, Ben Eccles, Matt Jager, Brett Rankin, Will Florimo, David Micheluzzi, Connor McDade, Andre Lautee, James Marchesani, Marc Leishman, Josh Armstrong, Nathan Barbieri, Brett Coletta, Jake McLeod. Players without a photo show initials. To add more, send the photos: a new index.html (Overview leader strip) and tv.html will be made, and both need uploading.


## Photos
Player photos live in the `photos/` folder (named by member number, e.g. `photos/009822.jpg`). Upload the folder once; index.html and tv.html load photos from it.
