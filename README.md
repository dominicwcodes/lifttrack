# LiftTrack — simple weight-lifting tracker

A local-first workout tracker (PWA). No accounts, no coaching, no socials.

## Features
- **Library** — add/edit/delete exercises (name, muscle group, equipment, notes/cues). Searchable.
- **Workouts** — build workouts from your library, each exercise with target sets × reps and default weight. Reorder/remove, add notes.
- **Log a session** — start a workout, log weight × reps per set (weight optional), per-set and per-exercise notes, rest timer. "Last time" hints pre-fill your previous numbers.
- **History** — every completed session, view full set details, delete sessions.
- **Progress** — personal records (best weight per exercise) + totals.
- **Backup** — export/import a JSON file you keep in your own cloud drive. Completely private, stored only on-device (localStorage).

## How to install on Android
1. Serve this folder over HTTPS (any static host — Netlify, GitHub Pages, Vercel, etc.).
2. Open the URL in Chrome on your phone.
3. Tap the ⋮ menu → **Add to Home screen** (or use the install prompt).
4. It now runs full-screen and works **offline** (service worker caches the app; data is yours, on-device).

Alternative (no hosting, quick test): open `index.html` directly as a file in your browser — every feature works except offline caching / add-to-home-screen.

## Data & backup
- All data is in your browser's `localStorage` (key `lifttrack.v1`).
- **Export backup** (settings ⚙️) downloads a `.json` file. Keep it in Google Drive/Files.
- On a new device, **Import backup** restores everything.
