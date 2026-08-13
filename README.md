# RevBnB Video Asset Pack — Harbor Deep (Aug 2026)

Everything needed to produce a high-quality RevBnB product video.

## 3d/
- **RevBnB 3D Logo.html** — interactive 3D logo: open in a browser, orbit/zoom, and use the toolbar to export **GLB** or **OBJ+MTL** yourself (Blender, C4D, AE via plugins, Spline all import GLB).
- **revbnb-logo.glb** — ready-to-import binary glTF (named parts: tile, bars, sand arrow).
- **revbnb-logo.obj / .mtl** — universal geometry + material colors.

- **RevBnB 3D Wordmark.html** — interactive 3D "revBnB" text logo (real Nunito 800 letterforms); same GLB/OBJ export toolbar.
- **revbnb-wordmark.glb / .obj / .mtl** — the wordmark, ready to import ("rev" white, "BnB" cyan, per-glyph parts).

## logo/
- revbnb-icon.svg — full app-tile icon (cyan gradient, sand arrow)
- revbnb-mark-transparent.svg — bars + sand arrow only, for overlaying on footage
- revbnb-mark-white.svg — all-white mono mark (watermarks, dark footage)
- revbnb-lockup-dark-bg.svg / revbnb-lockup-light-bg.svg — icon + "revBnB" wordmark (needs Nunito installed)
- png/ — 2048px renders (icon, transparent mark)

## brand/
- brand-for-video.md — palette, type, motion language, safe areas, encode specs
- revbnb-brand.css — the site's design tokens (source of truth)

## Motion sources (in the design project, already rebranded)
- reel/reel-instagram.html (1080×1920, 20s) + reel/reel-linkedin.html (1080×1080, 15s) — animated product reels; screen-record or use the built-in MP4 encoder
- reel/cover.html, reel/linkedin.html — still cards; content/carousels.html — carousel posts with per-slide download
- reel/shots/*.png — product screenshots (NOTE: still previous-brand UI; re-capture after the product UI rebrand)
