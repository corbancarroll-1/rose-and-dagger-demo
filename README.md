# Rose & Dagger Coffee Co.: demo site

1005 S Rock St, Georgetown TX 78626 · (512) 966-3529 · 4.8 Google (64)

No-build static site (HTML/CSS/JS). Open `index.html` through any static server to preview.

## Pain points it fixes
- Instagram only; no hours anywhere (listings say 'check profile')
- Food trucks rotate through The Grounds with no posted schedule
- No indoor seating, so people need to know before they go
- Just moved into the yellow house (Sept 2026) and search doesn't know yet

## Look
Gloock + Instrument Sans. Cream, pecan green, house yellow, rose. Today-in-The-Grounds lineup (data/trucks.json), drinks grid, story timeline.

## Owner edits
- Hours: `data/hours.json` (live open/closed pill and today's row work it out in Central Time).
- Truck lineup: `data/trucks.json`.

## To confirm with the owner (tagged on the page)
- Hours
- Drink prices and descriptions (Cracken, Dagger, Islander)
- Which trucks come on which days

## Built in
- Strict CSP (no inline JS/CSS, no third-party hosts), security headers in `_headers` and `vercel.json`, self-hosted OFL fonts.
- WCAG AA: semantic landmarks, skip link, keyboard tabs and menu, labelled forms with inline errors, axe-core: 0 violations. All motion off under `prefers-reduced-motion`.
- Forms are demo only (client-side checks + honeypot, nothing sent). Wire to a real endpoint and validate server-side before launch.
- Photos: none yet. Real photos from the business's Google/Facebook listing get added next.
