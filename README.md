# Archery Pro

A simple practice tracker for indoor archery competition prep. Score each end as you shoot, watch your session average update live, and see how your average changes across practice sessions.

It runs entirely in the browser as a static site (GitHub Pages friendly) and keeps your data in the browser's local storage.

## Features

- Start a practice session with a date, distance (18, 30, 60 or 72 m), target size (40, 60, 80 or 120 cm), target position and optional notes. The last setup you used is pre-selected.
- Take notes while you practice: "＋ End note" adds a note to the end you are shooting (or the next one), and "Session notes" covers the whole session. Notes show in the Ends table, as flags on the end-by-end graph and the Progress graph, in the session list and in shared scores, so you can see whether a change helped.
- Only know the total? "Add totals only" (under Start session) records a session with just the date, setup, target position (top, bottom or mixed), total score, number of arrows and notes. Its average per arrow counts on Progress like any other session and shows as an open circle on the graph. Mixed sessions only count in the Combined view. Use Edit in the session list to change one.
- Ends can have any number of arrows: tap arrows in, then **End done** (or Enter on a keyboard) to close the end. The current end has room for 12 arrows without moving the keypad. Undo removes the last arrow and reopens its end.
- Big tap-friendly keypad coloured like a 10-ring indoor face: X, 10–1 and M (miss). X counts as 10 and is tracked separately.
- A Tally card under the keypad shows tally marks (in gates of five) and a count for every score from M up to X.
- Live session stats: average per arrow, average per end, total, arrows shot, ends shot, 10s and Xs.
- Each end in the Ends table shows its own average per arrow, and a chart under it plots that average end by end, with a dashed line for the session average. Open any past session from the Progress tab to see its chart.
- Top / bottom target: pick a target position when starting a session and switch with the **Top target / Bottom target** toggle above the end at any time. Each end remembers where it was shot (shown as T or B in the Ends table).
- Archery Pro Lite (`lite.html`): a separate page for the archer that only takes raw scores. It has the same setup, keypad, top/bottom toggle and End done button, and lists each end's arrows, but never shows a total, average or graph, before or after the session. A Tally section, folded away until the archer taps it, shows the tally marks for the session. Its sessions are stored separately from the main app. When a session is finished it goes straight to sending: share sheet, email, .txt download, copy, or a .json data file the coach can load into the main app with Import backup. Add it to the archer's home screen on its own (it installs as "Archery Lite").
- Share scores: from a session in the main app (or the Share button on the Progress tab), get the raw scores as plain text with the date, distance, target size, top/bottom per end and every arrow. Share it through the phone's share sheet, send it by email, download it as a .txt file, or copy it.
- Progress tab with a chart of average arrow score per session, overall stats and a list of all sessions you can reopen or delete. Pick a distance and target size combination at the top to see progress for that setup; only setups you've shot appear. Below that, choose **Combined**, **Top** or **Bottom** to see progress for all ends, or only the ends shot on that target. Sessions recorded before positions existed only count towards Combined.
- Export and import a JSON backup.
- Light / dark mode switch in the header. It follows your device setting until you tap it, then remembers your choice.
- Keyboard scoring on desktop: `x`, `1`–`9`, `0` for 10, `m` for miss, Enter for End done, Backspace to undo.

## Offline use and installing on a phone

After the app has been opened once with an internet connection, it works with no connection: a service worker (`sw.js`) keeps a copy of every app file on the device. When the device is online, the app quietly downloads updates in the background and uses them the next time it opens.

To install it like an app:

- **iPhone / iPad (Safari):** open the site, tap the Share button, then **Add to Home Screen**.
- **Android (Chrome):** open the site, tap the ⋮ menu, then **Install app** (or **Add to Home screen**).

On iPhone, the home-screen app keeps its own data, separate from Safari, so start using it from the home-screen icon. Use Export / Import backup to move existing sessions across.

When changing app files, bump `CACHE` in `sw.js` (and the `?v=` numbers in `index.html` / `js/app.js`) so installed copies pick up the new files.

## Running locally

It is plain HTML, CSS and JavaScript modules with no build step. Serve the folder with any static server, for example:

```sh
python3 -m http.server 8000
```

then open http://localhost:8000.

## Deploying to GitHub Pages

In the repository settings, open **Pages**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.

## Adding a backend later

All persistence goes through `js/storage.js`, which exposes an async interface (`listSessions`, `getSession`, `saveSession`, `deleteSession`, `getActiveSessionId`, `setActiveSessionId`, `exportAll`, `importAll`). To use a database, write an adapter with the same methods that calls your API and export it as `storage`. Existing browser data can be moved over with the JSON export.

## Data model

`arrowsPerEnd` is 0 for all new sessions (ends are closed with End done); older sessions may have a fixed count, which switches to 0 when they're reopened. Each end stores its own arrows, so ends can differ in length. `endOpen` says whether the last end is still being shot. Sessions without `distanceM` / `targetCm` (saved before setups existed) count as 18m / 40cm.

```json
{
  "id": "uuid",
  "date": "2026-10-10",
  "notes": "18m, 40cm triple spot",
  "distanceM": 18,
  "targetCm": 40,
  "position": "top",
  "arrowsPerEnd": 0,
  "ends": [["X", "10", "9"], ["10", "9", "8", "7", "9", "10"]],
  "endPositions": ["top", "bottom"],
  "endOpen": false,
  "completed": true,
  "createdAt": "ISO timestamp",
  "updatedAt": "ISO timestamp"
}
```
