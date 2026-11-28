# RidgeGuard Dashboard — client demo

Static site, no build step, no login. Upload the contents of this folder to the root of
https://github.com/Ayush0345/Ridgeguard-Dashboard (keep `.nojekyll` — without it GitHub Pages
hides the `_ds/` folder).

Settings → Pages → Deploy from a branch → `main`, `/ (root)`.
Live at https://ayush0345.github.io/Ridgeguard-Dashboard/

- `index.html` — the dashboard
- `data/ridgeguard.json` — pipeline output, slimmed from `ridgeguard_data.json` (7.8 MB → 3.3 MB)
- `support.js`, `_ds/` — runtime and styles
- `assets/mark.svg` — logo / favicon

To refresh data: re-run the pipeline, then regenerate `data/ridgeguard.json` with the same slimming
step (ask Claude), and push.
