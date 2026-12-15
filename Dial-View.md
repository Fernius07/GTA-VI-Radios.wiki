# Dial View

`src/components/DialView.tsx` renders an interactive horizontal station wheel modeled after the in-game radio dial.

## Circular shortest-arc positioning

Given `n` stations in `STATIONS`, each station computes its signed distance `delta = idx - activeIdx`. When `delta > n / 2`, `n` is subtracted; when `delta < -n / 2`, `n` is added so items wrap around the array smoothly in both directions.

| `absDelta` | Horizontal offset | Scale | `z-index` | Visibility / interaction |
|---|---|---|---|---|
| `0` (center) | `0px` | `1.0` | `30` | `opacity-100`, clickable to play/pause |
| `1` | `±var(--dial-x1)` | `0.72` | `20` | `opacity-70` (`hover:opacity-95`), clickable |
| `2` | `±var(--dial-x2)` | `0.56` | `10` | `opacity-0 md:opacity-45` (`md:hover:opacity-75`), clickable on `md+` |
| `3+` | `±var(--dial-x3)` | `0.45` | `1–5` | `opacity-0 pointer-events-none` |

Visible items (`absDelta <= 3`) animate `transform` (`380ms var(--ease-out-ui)`) and `opacity` (`340ms var(--ease-out-ui)`). Non-visible items use `transition: none` to wrap around offscreen cleanly.

## Responsive `.dial-stage` variables (`src/index.css`)

| Breakpoint | `--dial-x1` | `--dial-x2` | `--dial-x3` |
|---|---|---|---|
| Default (`< 640px`) | `148px` | `265px` | `360px` |
| `min-width: 640px` | `176px` | `315px` | `430px` |
| `min-width: 768px` | `198px` | `350px` | `475px` |

## Controls, touch swipe, and spacing

- **Container**: solid `--surface-panel` card with `--border-hairline` border and compact vertical padding (`py-4 sm:py-8`) so the bottom play/pause button stays clear of `PlayerBar` on desktop and mobile viewports without scrolling.
- **Arrow bar**: previous/next `ChevronLeft` / `ChevronRight` buttons alongside a progress bar indicating `(activeIdx + 1) / n`.
- **Touch swipe**: `handleTouchStart` and `handleTouchEnd` trigger `onNext` / `onPrev` when horizontal movement satisfies `|dx| >= 32` and `|dx| > |dy|`, preserving vertical page scroll (`touch-pan-y`).
- **Accessibility**: `tabIndex={absDelta <= 2 ? 0 : -1}`, `aria-hidden={absDelta > 2}`, and `aria-label={station.name}` on each wheel item.
