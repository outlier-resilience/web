# Website, https://outlierresilience.com

Static HTML in `index.html`, no build step. **A push to `main` deploys it** (Cloudflare Pages), so show Zach a preview
first: `python3 -m http.server 8000`.

- It says "Driving AI you own, proven by design" (2026-11-08). Still true to the plan, but it does not mention open
  source, Level 2 or low cost. Rewrite it after the new pitch deck.
- Later: a public demo per driving function, each with proven range, computing and energy.
- `tools/build-assets.py` draws the logos from `assets/wordmark-outlines.json`. `assets/og.png` is a 1200x630
  headless-Chrome screenshot of `tools/og.html`.

Shared rules: `../company/CLAUDE.md`.
