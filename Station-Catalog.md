# Station Catalog

Station definitions live in `src/data/stations.ts`.

## `RadioStation` interface

| Field | Type | Notes |
|---|---|---|
| `id` | `string` | URL-safe slug (`flash-fm`, `v-rock`, etc.) |
| `name` | `string` | Display name |
| `frequency` | `string` | Dial frequency (`92.4 FM`, `AM 1050`, etc.) |
| `tagline` | `string` | Short Spanish tagline |
| `description` | `string` | Station summary |
| `hosts` | `string?` | Optional host names |
| `styles` | `string[]` | Subgenre tags shown in Hero and cards |
| `category` | `Exclude<GenreCategory, 'Todas'>` | Filter category |
| `cover` | `string` | Path under `public/` (e.g. `/covers/flash-fm.webp`) |
| `audioFile` | `string` | MP3 filename (e.g. `flash-fm.mp3`) |
| `durationSeconds` | `number` | Broadcast duration used for offset generation and modulo fallback |
| `songCount` | `number?` | Optional metadata count |
| `cardBg` | `string` | Background CSS color or gradient behind transparent emblems |
| `accentColor` | `string` | Hex color for station theming (also used in lock screen artwork canvas) |
| `fullBleed` | `boolean?` | When true, artwork fills the tile edge-to-edge without padding |

## `GenreCategory`

Union of filter tabs (`GENRE_CATEGORIES`):
`'Todas'`, `'Pop & 80s'`, `'Hip-Hop & Urbano'`, `'Rock & Metal'`, `'Electrónica & Club'`, `'Latina, Caribe & África'`, `'Jazz, Soul & Blues'`, `'Country & Sur'`, `'Talk & Clásica'`.

`'Todas'` matches all 25 stations in `STATIONS`.

## Audio URL resolution

`getAudioUrl(station)` checks `import.meta.env.VITE_AUDIO_BASE_URL` (trailing slashes stripped):
- When set: returns `${AUDIO_BASE_URL}/${station.audioFile}`.
- When empty: returns `/audio/${station.audioFile}` for local Vite middleware serving.

English metadata overrides are stored separately in `src/data/stationsEn.ts`; see [Internationalization](https://github.com/Fernius07/GTA-VI-Radios/wiki/Internationalization).
