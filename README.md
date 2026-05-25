# Learning Tracker

A simple Progressive Web App for tracking long-term learning schedules anchored to a Hebrew calendar date — for example, a yearly cycle of daf yomi, mishnayos, or any goal you want to finish by a specific date in the Jewish year.

Live demo: _[add your URL here]_

## Features

- **Hebrew calendar–aware deadlines.** Pick a day and month on the Hebrew calendar (e.g. 1 Tishrei). The app finds the most recent past occurrence and the next future occurrence relative to today, no matter what Gregorian year you're in.
- **Weekly pace tracking.** Set a per-week amount (e.g. 2 daf/week), a total goal, and what you've completed so far. See at a glance whether you're on schedule, ahead, or behind.
- **Schedule band.** "On schedule" is a one-week window — you're considered on track anywhere from "just starting this week's quota" to "finished this week's quota."
- **Expected completion date.** Based on your current pace, projects when you'll finish — shown in both Hebrew and Gregorian dates, with a marker on the timeline.
- **Minimum-pace planner.** Tells you the smallest constant weekly amount (rounded up to half-units) needed to finish on time.
- **Installable on Android & iOS.** Add to home screen for a standalone app experience, with full offline support after the first load.
- **No external dependencies at runtime.** Hebrew calendar math is implemented directly in the page — no CDN calls except for web fonts (which are cached after first load).

## Files

- `index.html` — the entire app (HTML, CSS, JS, Hebrew calendar math)
- `manifest.json` — PWA manifest (name, icons, theme)
- `sw.js` — service worker for offline caching
- `icon-192.png` / `icon-512.png` — app icons

## Hosting

Drop all five files into the root of any static host:

- **GitHub Pages** — enable Pages on the repo, point it at the main branch root.
- **Netlify Drop** — drag the folder onto [app.netlify.com/drop](https://app.netlify.com/drop).
- **Cloudflare Pages**, **Vercel**, or any other static host.

HTTPS is required for the PWA "Install app" prompt to appear in Chrome.

## Installing on Android

1. Open the hosted URL in Chrome.
2. Tap the ⋮ menu → **Install app** (or **Add to Home screen**).
3. The app launches in its own window with no browser chrome.

## Updating

The service worker uses a network-first strategy for HTML, so content changes pushed to the server appear on next launch. For service worker changes, bump `CACHE_VERSION` in `sw.js` so clients pick up the new SW automatically.

## License

MIT. See [LICENSE](LICENSE).
