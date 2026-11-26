# Glossary

## Session & Time
- **`anchorTimestamp`** — Unix timestamp (ms) marking when the listener's radio world began; reference point for all stations.
- **`stationOffsets`** — initial random offset per station generated via `generateRandomOffsets()`.
- **`awaySeconds`** — real-world seconds elapsed between `lastSeenAt` and the current load (`loadOrInitSession()`).
- **Live position / simulated live** — playback position calculated via `getLivePositionSeconds()`.
- **Session reset** — generates a fresh `anchorTimestamp`, new random offsets, and a random initial station.

## Station & Track Data
- **`RadioStation`** — interface describing a station's metadata.
- **`GenreCategory`** — union type of genre filter categories.
- **`Todas`** — wildcard category representing all stations.
- **`fullBleed`** — flag indicating cover artwork fills the card edge-to-edge without padding.
- **`CurrentTrackInfo`** — active track details with indices and timestamps; `null` for talk radio stations.
- **Local slug / `VITE_AUDIO_BASE_URL`** — local filename under `local-audio/<slug>.mp3` and remote audio base URL.
- **HTTP Range** — protocol mechanism enabling instant audio seeking without downloading the entire file.

## Playback & Effects
- **`fmStaticEnabled`** — preference controlling FM static noise when switching stations.
- **`playFmTuningBurst`** — synthesizes the FM static burst.
- **`getStationLockscreenArtwork`** — opaque 512×512 PNG generator for lock screens and car displays.

## Interface
- **Dial Mode** — circular tuning wheel mode with touch swipe gestures and shortest-arc math.
- **Hero Banner** — featured station header banner.
- **`MarqueeText`** — auto-scrolling text component for overflowing labels.
- **`watchKey`** — `MarqueeText` prop that triggers re-measurement when station, track, language, or playback state changes. *(Not related to keyboard shortcuts; shortcuts are handled in `App.tsx`.)*
- **`favorites`** — array of favorite station IDs persisted in the session.
- **`SidebarTab`** — `'home' | 'favorites' | 'dial'`.

## Localization & Security
- **`UI_TEXT`** — bilingual UI copy dictionary.
- **`GENRE_LABELS`** — translated genre category labels.
- **`STATIONS_EN`** — English translations for station metadata.
- **Anti-Inspect Guard** — `initProductionGuard()`; see [App Bootstrap](https://github.com/Fernius07/GTA-VI-Radios/wiki/App-Bootstrap).
