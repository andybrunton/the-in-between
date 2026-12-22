# The In-Between

Math-driven curve and joint behaviours between your existing controls — interactive recipe cards for exploring and specifying "tween rig" maths.

Each card in `Cards/` pairs a live SVG demo with the underlying formula and pseudocode. The Maya / mGear Shifter component implementations (`tween_*`) live in [`ab-maya-scripts/mgear_bits/components`](https://github.com/andybrunton/ab-maya-scripts).

## View locally

This site loads card HTML via `fetch()`, so serve it over HTTP (not `file://`):

- **Python:** `python -m http.server 8080` then open `http://localhost:8080`
- **VS Code / Cursor:** Live Server on `index.html`

## Cards

- `Cards/Muscle_Curve.html` — Muscle Curve
- `Cards/3D_Volume.html` — 3D Volume Preservation
- `Cards/Angle_Push.html` — Angle Push
- `Cards/Wave_Billow.html` — Wave Billow
- `Cards/Skin_Wrinkle.html` — Skin Wrinkle
- `Cards/Bounded_Bow.html` — Bounded Bow

## Publish on GitHub Pages

1. Push this repo to GitHub (public).
2. **Settings → Pages** → deploy from branch `main`, folder `/ (root)`.
3. Site URL: `https://andybrunton.github.io/the-in-between/`
