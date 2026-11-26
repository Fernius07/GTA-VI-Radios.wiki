# GTA VI Radios — Wiki

**GTA VI Radios** is a web radio simulator built with **React 19 + Vite + Tailwind CSS v4** featuring 25 continuous radio stations inspired by the soundscape of Grand Theft Auto VI. It offers a Spotify-inspired interface, an optional GTA-style "Dial" tuner mode, simulated live playback that persists across browser sessions, and bilingual support (Spanish and English).

- **Live App:** [gta-vi-radios.vercel.app](https://gta-vi-radios.vercel.app)
- **Repository:** [Fernius07/GTA-VI-Radios](https://github.com/Fernius07/GTA-VI-Radios)

## Table of Contents

**Getting Started**
- [Getting Started](https://github.com/Fernius07/GTA-VI-Radios/wiki/Getting-Started) — installation, scripts, TypeScript, environment variables, and local audio
- [App Bootstrap](https://github.com/Fernius07/GTA-VI-Radios/wiki/App-Bootstrap) — `index.html`, `main.tsx`, and production guard

**Radio Engine**
- [Radio Engine](https://github.com/Fernius07/GTA-VI-Radios/wiki/Radio-Engine) — session state, simulated live time, and tracklists
- [useRadioPlayer Controller](https://github.com/Fernius07/GTA-VI-Radios/wiki/useRadioPlayer-Controller) — audio hook, Media Session, and FM static effect

**Data & Localization**
- [Station Catalog](https://github.com/Fernius07/GTA-VI-Radios/wiki/Station-Catalog) — `RadioStation` model and `STATIONS`
- [Internationalization](https://github.com/Fernius07/GTA-VI-Radios/wiki/Internationalization) — Spanish/English support

**User Interface**
- [App Structure and Navigation](https://github.com/Fernius07/GTA-VI-Radios/wiki/App-Structure-and-Navigation) — `App.tsx`, Sidebar, MobileNav, filters, and keyboard shortcuts
- [Station Views](https://github.com/Fernius07/GTA-VI-Radios/wiki/Station-Views) — `HeroBanner` and `StationCard`
- [Dial View](https://github.com/Fernius07/GTA-VI-Radios/wiki/Dial-View) — circular tuning wheel
- [Player Bar](https://github.com/Fernius07/GTA-VI-Radios/wiki/Player-Bar) — `PlayerBar`
- [Shared Components and Styling](https://github.com/Fernius07/GTA-VI-Radios/wiki/Shared-Components-and-Styling) — `StationArtwork`, `MarqueeText`, `index.css`

**Build & Deployment**
- [Build and Deployment](https://github.com/Fernius07/GTA-VI-Radios/wiki/Build-and-Deployment) — Vite, plugins, Cloudflare R2, and Vercel

**Reference**
- [Glossary](https://github.com/Fernius07/GTA-VI-Radios/wiki/Glossary)

## Architecture at a Glance

`index.html` mounts `src/main.tsx`, which renders `src/App.tsx`. `App` delegates playback and session management to the `useRadioPlayer` hook backed by the `radioEngine` module, and consumes static station metadata (`stations.ts`) and tracklists (`tracklists.ts`).

```mermaid
flowchart LR
  A[index.html] --> B[main.tsx] --> C[App.tsx]
  C --> D[useRadioPlayer] --> E[radioEngine]
  C --> F[stations.ts]
  C --> G[tracklists.ts]
```

> This wiki was generated from the repository's DeepWiki documentation (commit `ab6bed47`). If the codebase changes, consider reviewing it.
