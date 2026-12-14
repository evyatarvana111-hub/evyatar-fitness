# EVYATAR FITNESS V2.0
Static mobile-first Hebrew RTL supplement tracker. All health journal data is local to the browser; no analytics, backend, account, cloud sync or notifications. Export JSON backups or CSV. Never upload journal backups to a public repository. The existing v1 localStorage key is retained for migration on the same origin.

## GitHub Pages deployment
Create a new repository (or use the existing fitness repository). Upload the contents of this folder directly to the root. In Settings > Pages choose Deploy from a branch, main, / (root), and Save. The public URL is displayed in Pages. Open it in Safari on iPhone, Share > Add to Home Screen. The app has a manifest, icons, and offline service worker. Offline installation needs HTTPS and has not been verified on a real iPhone.

## Features
30-day program; exercise/rest modes; pre/with/post meal timing; linked collagen/vitamin C/HA; Kaged or California Gold BCAA option; Jarrow Meriva with separate AM/PM tracking only after medical clearance and dose entry; protein calculator; water, shoulder pain, sleep, physio notes; weekly and monthly history; export/import.

## Validation
Chromium mobile viewport test using locally injected HTML and simulated storage passed daily toggles, product options, curcumin approval, linked nutrients, protein/water, rest mode, monthly calendar, and state restoration. No JavaScript errors in those flows. Actual hosted storage, offline service worker and Safari installation are not yet verified.

Sources: NIH ODS, manufacturer labels, NCCIH; links inside the app. No supplement has been demonstrated to repair shoulder tears. BCAA is optional. Curcumin requires medical clearance.
