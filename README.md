# MY WORLD SPEAKS | عالمي يتكلم — v1.5.2

© 2026 WALEED SHARAF. All Rights Reserved. | © 2026 وليد شرف. جميع الحقوق محفوظة.

A browser game for communication (AAC), voice discovery and learning, in Arabic, with six characters to choose from. English is kept in the source but switched off.
Live: https://myworldspeaks.vercel.app

## What is in this folder
- `index.html` — the whole game in one file (code, 3D character, fonts, recorded Arabic voice; the other five characters are in `char-*.js`).
- `sw.js`, `manifest.webmanifest`, icons — installable PWA that works offline after the first visit.
- `LICENSE.txt`, `COPYRIGHT.txt`, `THIRD_PARTY_NOTICES.txt`.

## Run locally
Any static server works, for example: `npx serve .` then open http://localhost:3000.
The microphone needs HTTPS or localhost.

## Build (from the source project)
`python3 build.py` → outputs `dist/pwa`, `dist/standalone`, `dist/artifact`.
Source = `src/index.html` (markup and base styles) + `src/design.css` (the v1.4.0 design layer) + `photo/cut3d` (pictures; `photo/slice3d.py` cuts them from `photo/art3d`) + `src/js/*.js` (concatenated in order) + `src/voice.js`.

## Bring English back
Set `ENGLISH = true` in `src/js/02-core.js` and put the English recordings back: they are kept with the 1.4.4 files (`english-backup/README.md`). Test with `EN=1`.

## Characters
`photo/chars.py` cuts the pictures of the five other children into `src/chars/<id>.js`. `src/js/02z-who.js` holds the characters and the feminine wording rules, `02y-fem.js` the wording, `18-who.js` the chooser.

## Test
Needs Chrome and the `playwright` npm package (set `CHROME` to the browser path if it is not `/usr/bin/google-chrome`).
`node tests/measure.test.js` (answers, support levels, progress rules), `tests/mic.test.js` (privacy, microphone),
`OLD=<folder of the v1.1.9 PWA> node tests/data.test.js` (older saves, backups), `tests/sweep.test.js` (all screens, sizes, offline, no WebGL),
`tests/play.test.js` (plays every activity to the end, leftover sound, keyboard).

## Deploy
Copy `dist/pwa/*` into the public repository and push to `main`; Vercel deploys automatically.
Change the service-worker cache name in `build.py` for every release.

## Local data (stays on the device)
- `localStorage["mws.v1"]` — settings, progress, event log, family word list, `famVoice` map, `seenVersion`.
- IndexedDB `mws-media` — family photos (`img:*`), family word audio, family voice overrides (`fv:<word>`), optional saved tries (`rec:*`), copies of older saves.
- `mws.v1.bak-before-m2`, `mws.v1.bak-prev`, `mws.v1.unreadable` — safety copies of `mws.v1`.
Backups (Parents → Privacy & data) exclude photos and recordings by design.
