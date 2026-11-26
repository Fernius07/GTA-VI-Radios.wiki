# Station Catalog

Defined in `src/data/stations.ts`, this module serves as the central database of all radio stations.

## `RadioStation` Model

TypeScript interface holding each station's metadata: identifier (`slug`), name, frequency, tagline/slogan, description, hosts, genres, audio filename, duration, cover image paths, and theme colors (such as `accentColor`). It also includes `fullBleed`, a boolean indicating that the artwork is square and should fill the card edge-to-edge without padding.

## `GenreCategory`

Union type defining valid filter categories (for example `'Pop & 80s'`, `'Rock & Metal'`, `'Todas'`). `'Todas'` acts as the wildcard category ("all stations").

## `STATIONS`

Master array containing all registered stations. Each entry references a cover image in `public/covers/` (such as `/covers/flash-fm.webp`, `/covers/vice-city-fm.webp`, `/covers/v-rock.webp`) and its corresponding MP3 file (`flash-fm.mp3`, `vice-city-fm.mp3`, etc.).

## Audio URL Resolution

`getAudioUrl` resolves the audio URL at runtime based on `VITE_AUDIO_BASE_URL`: if set, it points to the remote bucket; otherwise, it falls back to local paths (see [Getting Started](https://github.com/Fernius07/GTA-VI-Radios/wiki/Getting-Started) and [Build and Deployment](https://github.com/Fernius07/GTA-VI-Radios/wiki/Build-and-Deployment)).

English metadata translations are covered in [Internationalization](https://github.com/Fernius07/GTA-VI-Radios/wiki/Internationalization).
