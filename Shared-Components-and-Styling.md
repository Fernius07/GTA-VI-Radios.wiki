# Shared Components and Styling

## `StationArtwork`

Renders station artwork consistently across six size presets and `full-bleed` mode.

| Preset | Context | Classes |
|---|---|---|
| `xs` | Compact list / mini-player | `w-11 h-11 rounded-md p-1.5` |
| `sm` | Sidebar / compact view | `w-14 h-14 rounded-lg p-2` |
| `mobileHero` | Mobile hero banner | `w-20 h-20 rounded-xl p-2.5` |
| `md` | Grid card | `w-full aspect-square rounded-xl p-3.5 sm:p-5` |
| `lg` | Featured / hero view | `w-44 h-44 sm:w-52 sm:h-52 rounded-2xl p-6` |
| `xl` | Detail view | `w-64 h-64 lg:w-[312px] lg:h-[312px] rounded-2xl p-8` |

When `station.fullBleed` is true, padding is removed and the image uses `object-cover`; otherwise, a diagonal radial gradient overlay creates a CD/vinyl sleeve aesthetic. Active `xs` and `sm` instances display an animated equalizer.

## `MarqueeText`

Measures text overflow (`scrollWidth` vs `clientWidth`; considered overflowing when difference exceeds 2 px), re-measures when `watchKey` changes or via `ResizeObserver`, and animates scrolling when needed. Duration is clamped between 7 and 24 seconds:

`duration = max(7, min(24, overflowPx / 35 × 2 + 4.5))`

Uses CSS custom properties `--marquee-distance` and `--marquee-duration` along with the `.marquee-fade` mask.

## Global Stylesheet (`src/index.css`)

- Tailwind CSS v4 (`@import "tailwindcss";`).
- `color-scheme: dark`, background `#09090b`, foreground `#fafafa`, horizontal overflow suppressed, and tap highlight disabled.
- Minimal scrollbars and `.no-scrollbar` utility.
- **Equalizer:** `@keyframes eq-bounce` (vertical scale 0.25–1), `.eq-bar` base class, and variants `.eq-bar-1` (0 s / 0.72 s), `.eq-bar-2` (0.2 s / 0.58 s), `.eq-bar-3` (0.35 s / 0.82 s).
- **Slider** `.spotify-slider`: 4 px rounded track with a 12 px white thumb that scales with a shadow on hover.
- **Dial:** `.dial-stage` variables (see [Dial View](https://github.com/Fernius07/GTA-VI-Radios/wiki/Dial-View)).
