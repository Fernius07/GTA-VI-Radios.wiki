# Shared Components and Styling

## `StationArtwork` (`src/components/StationArtwork.tsx`)

Renders square cover tiles consistently across the UI with six size presets:

| Preset | Dimensions & radius | Padding |
|---|---|---|
| `xs` | `w-11 h-11 rounded-md` | `p-2` |
| `sm` | `w-14 h-14 rounded-lg` | `p-2` |
| `mobileHero` | `w-20 h-20 rounded-lg` | `p-2` |
| `md` | `w-full aspect-square rounded-lg` | `p-4` |
| `lg` | `w-44 h-44 sm:w-52 sm:h-52 rounded-xl` | `p-6` |
| `xl` | `w-64 h-64 lg:w-[312px] lg:h-[312px] rounded-xl` | `p-8` |

Notes:
- Applies `station.cardBg` behind transparent logos and strips padding (`!p-0`) with `object-cover` when `station.fullBleed` is true.
- Renders a subtle `ring-1 ring-white/[0.08]` border.
- Shows a 3-bar CSS equalizer overlay (`.eq-bar-1`, `.eq-bar-2`, `.eq-bar-3`) only for `xs` and `sm` tiles when `isPlaying` is true.

## `MarqueeText` (`src/components/MarqueeText.tsx`)

Measures `content.scrollWidth - container.clientWidth` inside `useLayoutEffect` whenever `watchKey` changes, and observes container resizes with a single `ResizeObserver` mounted once (`[]`).

When overflow exceeds 2px (`overflowPx > 2`), it sets `--marquee-distance` (`-${overflowPx + 8}px`) and `--marquee-duration` (`7s` to `24s` proportional to overflow), applies `.marquee-fade` horizontal edge masking, and animates back and forth smoothly (`prefers-reduced-motion: reduce` disables animation).

## Global CSS & theme tokens (`src/index.css`)

- Tailwind CSS v4 (`@import "tailwindcss";`) with `color-scheme: dark`.
- Surface and border tokens: `--surface-base: #0f0f10`, `--surface-panel: #141415`, `--surface-card: #19191b`, `--surface-hover: #232325`, `--border-hairline: rgba(255, 255, 255, 0.08)`, `--border-strong: rgba(255, 255, 255, 0.14)`.
- Text tokens: `--text-primary: #ededed`, `--text-secondary: #a1a1a6`, `--text-muted: #85858b`.
- Accent and motion tokens: `--accent-primary: #1ed760`, `--ease-out-ui: cubic-bezier(0.22, 1, 0.36, 1)`.
- Typography classes: `body` uses `'Plus Jakarta Sans'`, `.font-display` uses `'Plus Jakarta Sans'` with `-0.025em` tracking, and `.font-mono-meta` uses `'JetBrains Mono'` with `font-variant-numeric: tabular-nums`.
- `.spotify-slider` customizes the 4px track and 12px thumb transition (`0.14s var(--ease-out-ui)`).
