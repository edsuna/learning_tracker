# Learning Tracker

A simple Progressive Web App for tracking long-term learning schedules anchored to a Hebrew calendar date — for example, a yearly cycle of daf yomi, mishnayos, or any goal you want to finish by a specific date in the Jewish year.

Live demo: https://edsuna.github.io/learning_tracker/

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

HTTPS is required for the PWA "Install app" prompt to appear in Chrome.

## Installing on Android

1. Open the hosted URL in **Chrome**.
2. Tap the ⋮ menu → **Install app** (or **Add to Home screen**).
3. The app launches in its own window with no browser chrome.

After installation, future updates push automatically — Chrome will fetch the latest `index.html` on each launch.

## Installing on iPhone / iPad

iOS supports PWAs, but installation works differently from Android:

1. Open the hosted URL in **Safari** (this is required — Chrome and other browsers on iOS can't install PWAs).
2. Tap the **Share** button (square with up-arrow) at the bottom of the screen.
3. Scroll down in the share sheet and tap **Add to Home Screen**.
4. Confirm the name and tap **Add** in the top right.

A few iOS-specific notes:

- **Safari only.** Chrome and Firefox on iOS use Apple's WebKit engine but don't expose the install option. The "Add to Home Screen" path is the only way to get a true standalone app.
- **No automatic install prompt.** iOS deliberately doesn't trigger the in-app install banner — users have to go through the share sheet.
- **Offline caching is more aggressive about eviction.** If you don't open the app for several weeks, the cache may be purged. The next launch will need internet, then re-cache.
- **Updating the installed app.** If the app feels stuck on an old version after you push changes, the cleanest fix is to remove the home-screen icon (long-press → Remove App → Remove from Home Screen) and re-add it via Safari.

## Updating

The service worker uses a network-first strategy for HTML, so content changes pushed to the server appear on next launch. For service worker changes, bump `CACHE_VERSION` in `sw.js` so clients pick up the new SW automatically.

## License

MIT. See [LICENSE](LICENSE).
