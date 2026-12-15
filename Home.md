# GTA VI Radios Wiki

Technical reference for GTA VI Radios, a React 19, Vite 6, and Tailwind CSS v4 web radio player simulating 25 synchronized broadcasts inspired by Grand Theft Auto VI. Station timelines advance continuously via a client-side clock anchored in `localStorage`, and MP3 audio streams on demand over HTTP `206 Partial Content` byte ranges.

- Live app: [gta-vi-radios.vercel.app](https://gta-vi-radios.vercel.app)
- Repository: [Fernius07/GTA-VI-Radios](https://github.com/Fernius07/GTA-VI-Radios)

## Documentation Map

### Configuration and startup

| Page | Covers |
|---|---|
| [Project Configuration](https://github.com/Fernius07/GTA-VI-Radios/wiki/Project-Configuration) | Dependencies, npm scripts, TypeScript config, and `VITE_AUDIO_BASE_URL` |
| [App Bootstrap](https://github.com/Fernius07/GTA-VI-Radios/wiki/App-Bootstrap) | `index.html`, `src/main.tsx`, static assets, and `initProductionGuard` |

### Playback and timing

| Page | Covers |
|---|---|
| [Radio Engine](https://github.com/Fernius07/GTA-VI-Radios/wiki/Radio-Engine) | `RadioSessionState`, modulo live position math, and `getCurrentTrack` |
| [useRadioPlayer Controller](https://github.com/Fernius07/GTA-VI-Radios/wiki/useRadioPlayer-Controller) | Single `HTMLAudioElement`, `syncCurrentTrack`, Media Session canvas PNGs, and FM static |

### Data and localization

| Page | Covers |
|---|---|
| [Station Catalog](https://github.com/Fernius07/GTA-VI-Radios/wiki/Station-Catalog) | `RadioStation` model, genre categories, `STATIONS`, and `getAudioUrl` |
| [Internationalization](https://github.com/Fernius07/GTA-VI-Radios/wiki/Internationalization) | Spanish/English detection, UI dictionaries, and `STATIONS_EN` overrides |

### Interface

| Page | Covers |
|---|---|
| [App Structure and Navigation](https://github.com/Fernius07/GTA-VI-Radios/wiki/App-Structure-and-Navigation) | `App.tsx`, `Sidebar`, `MobileNav`, filtering pipeline, and keyboard shortcuts |
| [Station Views](https://github.com/Fernius07/GTA-VI-Radios/wiki/Station-Views) | `HeroBanner` and `StationCard` layout and states |
| [Dial View](https://github.com/Fernius07/GTA-VI-Radios/wiki/Dial-View) | Shortest-arc wheel math, CSS `--dial-x*` offsets, and touch swipe |
| [Player Bar](https://github.com/Fernius07/GTA-VI-Radios/wiki/Player-Bar) | Desktop full-width 3-column grid and mobile mini-player |
| [Shared Components and Styling](https://github.com/Fernius07/GTA-VI-Radios/wiki/Shared-Components-and-Styling) | `StationArtwork`, `MarqueeText`, and `src/index.css` graphite tokens |

### Build and reference

| Page | Covers |
|---|---|
| [Build and Deployment](https://github.com/Fernius07/GTA-VI-Radios/wiki/Build-and-Deployment) | `vite.config.ts`, `javascript-obfuscator`, Cloudflare R2 CORS, Vercel, and GitHub Actions |
| [Glossary](https://github.com/Fernius07/GTA-VI-Radios/wiki/Glossary) | Quick reference of key functions, types, and CSS variables |

## Architecture Diagram

[![Architecture diagram](https://gitdiagram.com/diagram-badge.svg)](https://gitdiagram.com/fernius07/gta-vi-radios?utm_source=wiki&utm_medium=badge)

[![Architecture diagram of fernius07/gta-vi-radios](https://gitdiagram.com/fernius07/gta-vi-radios/diagram.png)](https://gitdiagram.com/fernius07/gta-vi-radios?utm_source=wiki&utm_medium=picture)

`index.html` mounts `src/main.tsx`, which runs `initProductionGuard()` and renders `src/App.tsx`. `App.tsx` connects navigation tabs, genre filters, search, language switching, and keyboard shortcuts to `useRadioPlayer`. Playback timing and track lookups live in `src/lib/radioEngine.ts` backed by `src/data/stations.ts`, `src/data/stationsEn.ts`, and `src/data/tracklists.ts`.
