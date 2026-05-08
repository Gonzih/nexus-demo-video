# PLAN — Nexus Suite HyperFrames Composition

## Task
Build a 90-second, 1920×1080 HyperFrames video composition (`index.html`) that demos the Nexus suite, matching the nexus-souls design system. Animate with GSAP. Render to `nexus-demo.mp4`.

## Approach
Single `index.html` with one root `data-composition-id="nexus-demo"` wrapper. Six absolutely-positioned scene divs with `data-start`/`data-duration`. One GSAP master timeline registered as `window.__timelines["nexus-demo"]`.

## Scene timing
| Scene | Start | Duration |
|-------|-------|----------|
| 1 Cold Open | 0 | 6 |
| 2 Problem cards | 6 | 18 |
| 3 Problem statement | 24 | 6 |
| 4 Architecture | 30 | 30 |
| 5 Case study | 60 | 16 |
| 6 Closing | 76 | 14 |

## Files to touch
- `index.html` (create)
- `PLAN.md` (this)
- `TODO.md`

## Risks
- GSAP CDN properties limited to: opacity, x, y, scale, scaleX, scaleY, rotation, width, height, visibility
- No `color`, `backgroundColor`, `borderColor` — all styling must be pre-set in CSS, GSAP only drives geometric/opacity props
- `class="clip"` required on timed elements
