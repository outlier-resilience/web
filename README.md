# Outlier Resilience website

The site at https://outlierresilience.com. It is static HTML in `index.html`, with no build
step. Cloudflare Pages serves it from this repository, so a push to `main` deploys it.

```bash
python3 -m http.server 8000     # then open http://localhost:8000
```

`assets/` holds the logo, font, picture and social images. `tools/build-assets.py` draws
the logo SVGs from `assets/wordmark-outlines.json`.

## What the site says

**Driving AI you own, proven by design**, written 2026-11-08. It still fits the plan of record
(`company/PLAN.md`, version 7, 2026-12-30: cheaper, faster open source AI with mathematical proof, Level 2
first), but it does not yet say open source, Level 2 or low cost. Rewrite it after the new pitch deck, and
show Zach a preview first: a push deploys it. Never "certified safe". "Prove more, simulate less" does not come back.

**Next: demos of actual AV features.** Each demo is an AI model that handles one real
driving scenario (for example, braking at dusk, a large animal at speed, a detector trained
with lidar labels), shown with the same three numbers: proven range, compute (watts and
latency) and energy. Add them to the page as they become public, replacing the schematic
map with a real one. Basic, older models are free
and open source, commercial use allowed (`company/PLAN.md` section 5).

`assets/og.png` is a 1200x630 screenshot of `tools/og.html`:

    google-chrome --headless=new --hide-scrollbars --window-size=1200,630 \
      --screenshot=assets/og.png "file://$PWD/tools/og.html"
