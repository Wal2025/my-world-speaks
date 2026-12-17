# MY WORLD SPEAKS | عالمي يتكلم — v1.0.0

© 2026 WALEED SHARAF. All Rights Reserved. | © 2026 وليد شرف. جميع الحقوق محفوظة.

A browser game for communication (AAC), voice discovery and learning, Arabic first with optional English.
Live: https://myworldspeaks.vercel.app

## What is in this folder
- `index.html` — the whole game in one file (code, 3D character, fonts, recorded Arabic voice).
- `sw.js`, `manifest.webmanifest`, icons — installable PWA that works offline after the first visit.
- `LICENSE.txt`, `COPYRIGHT.txt`, `THIRD_PARTY_NOTICES.txt`.

## Run locally
Any static server works, for example: `npx serve .` then open http://localhost:3000.
The microphone needs HTTPS or localhost.

## Build (from the source project)
`python3 build.py && node icons.js` → outputs `dist/pwa`, `dist/standalone`, `dist/artifact`.
Source = `src/index.html` (styles/markup) + `src/js/01..12-*.js` (concatenated in order) + `src/voice.js`.

## Test
`node test.js dist/pwa` (headless Chrome: every world/activity, AAC, reload persistence, layout overflow)
plus the V3 phone/desktop script (games by touch and fake microphone, record/replay/delete, pain board, stop, family voices, About/What's New).

## Deploy
Copy `dist/pwa/*` into the public repository and push to `main`; Vercel deploys automatically.
Change the service-worker cache name in `build.py` for every release.

## Local data (stays on the device)
- `localStorage["mws.v1"]` — settings, progress, event log, family word list, `famVoice` map, `seenVersion`.
- IndexedDB `mws-media` — family photos (`img:*`), family word audio, family voice overrides (`fv:<word>`), optional saved tries (`rec:*`).
Backups (Parents → Privacy & data) exclude photos and recordings by design.
