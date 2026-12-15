# GTA VI Radios Wiki

GTA VI Radios is a React 19, Vite 6, and Tailwind CSS v4 web radio player featuring 25 stations inspired by Grand Theft Auto VI. Station playback positions advance continuously across sessions using a stored clock anchor in `localStorage`, and large MP3 streams load on demand over HTTP byte ranges.

- Live app: [gta-vi-radios.vercel.app](https://gta-vi-radios.vercel.app)
- Repository: [Fernius07/GTA-VI-Radios](https://github.com/Fernius07/GTA-VI-Radios)

## Pages

### Setup and startup
- [Getting Started](https://github.com/Fernius07/GTA-VI-Radios/wiki/Getting-Started): dependencies, npm scripts, TypeScript configuration, local audio files, and `VITE_AUDIO_BASE_URL`
- [App Bootstrap](https://github.com/Fernius07/GTA-VI-Radios/wiki/App-Bootstrap): `index.html`, `src/main.tsx`, and `initProductionGuard`

### Playback and timing
- [Radio Engine](https://github.com/Fernius07/GTA-VI-Radios/wiki/Radio-Engine): `RadioSessionState`, live offset math, and tracklist lookup
- [useRadioPlayer Controller](https://github.com/Fernius07/GTA-VI-Radios/wiki/useRadioPlayer-Controller): audio lifecycle, 1-second track sync loop, Media Session artwork, and FM static

### Data and localization
- [Station Catalog](https://github.com/Fernius07/GTA-VI-Radios/wiki/Station-Catalog): `RadioStation`, genre categories, and audio URL resolution
- [Internationalization](https://github.com/Fernius07/GTA-VI-Radios/wiki/Internationalization): Spanish and English dictionaries and station metadata overrides

### Interface
- [App Structure and Navigation](https://github.com/Fernius07/GTA-VI-Radios/wiki/App-Structure-and-Navigation): `App.tsx`, `Sidebar`, `MobileNav`, filtering, and keyboard shortcuts
- [Station Views](https://github.com/Fernius07/GTA-VI-Radios/wiki/Station-Views): `HeroBanner` and `StationCard`
- [Dial View](https://github.com/Fernius07/GTA-VI-Radios/wiki/Dial-View): circular wheel geometry, responsive CSS offsets, and touch swipe
- [Player Bar](https://github.com/Fernius07/GTA-VI-Radios/wiki/Player-Bar): desktop footer layout and mobile mini-player
- [Shared Components and Styling](https://github.com/Fernius07/GTA-VI-Radios/wiki/Shared-Components-and-Styling): `StationArtwork`, `MarqueeText`, and `src/index.css` tokens

### Build and reference
- [Build and Deployment](https://github.com/Fernius07/GTA-VI-Radios/wiki/Build-and-Deployment): `vite.config.ts`, `javascript-obfuscator`, Cloudflare R2, and Vercel
- [Glossary](https://github.com/Fernius07/GTA-VI-Radios/wiki/Glossary): quick reference of codebase symbols and terms

## High-level flow

`index.html` mounts `src/main.tsx`, which initializes `initProductionGuard()` and renders `src/App.tsx`. `App.tsx` connects UI state (selected tab, search query, genre filter, active language) to `useRadioPlayer`, which reads session data and live timestamps from `src/lib/radioEngine.ts` while reading station definitions (`src/data/stations.ts`), English overrides (`src/data/stationsEn.ts`), and tracklists (`src/data/tracklists.ts`).

```mermaid
flowchart LR
  A[index.html] --> B[main.tsx] --> C[App.tsx]
  C --> D[useRadioPlayer] --> E[radioEngine]
  C --> F[stations.ts]
  C --> G[tracklists.ts]
```
