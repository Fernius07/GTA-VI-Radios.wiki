# Dial View

`src/components/DialView.tsx` is a horizontal selection wheel inspired by the GTA VI radio dial. It renders the catalog as a circular array with the active station centered and neighboring stations scaled down to the sides.

## Geometry and Circular Math

For `n` stations, the shortest signed angular distance (`delta`) between each station's index and the active station's index is computed. If the absolute distance exceeds `n / 2`, it wraps around the boundary so rotation feels continuous in both directions.

## Positioning by `absDelta`

| absDelta | X Offset | Scale | z-index | Opacity / Interaction |
|---|---|---|---|---|
| 0 (center) | `0px` | 1.0 | 30 | `opacity-100 cursor-pointer` |
| 1 | `±var(--dial-x1)` | 0.72 | 20 | `opacity-70 hover:opacity-95` |
| 2 | `±var(--dial-x2)` | 0.56 | 10 | `opacity-0 md:opacity-45 md:hover:opacity-75` |
| 3+ | `±var(--dial-x3)` | 0.45 | 1–5 | `opacity-0 pointer-events-none` |

## CSS Variables (`.dial-stage` in `src/index.css`)

| Viewport | `--dial-x1` | `--dial-x2` | `--dial-x3` |
|---|---|---|---|
| Mobile (default) | 148px | 265px | 360px |
| ≥ 640px | 176px | 315px | 430px |
| ≥ 768px | 198px | 350px | 475px |

## Gestures

Touch swipe support: captured in `handleTouchStart` and evaluated in `handleTouchEnd`. Triggers a swipe when `|dx| >= 32` px and `|dx| > |dy|` so vertical scrolling is unaffected. Arrow buttons (`onPrev`, `onNext`) are also provided.

## Accessibility

- `tabIndex`: `0` when `absDelta <= 2`, `-1` otherwise.
- `aria-hidden`: `absDelta > 2`.
- `aria-label`: station name.
- Clicking the center station triggers `onTogglePlay`; clicking a visible neighbor triggers `onSelectStation`.
