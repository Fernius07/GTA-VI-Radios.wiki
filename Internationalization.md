# Internationalization

The app supports Spanish (`es`, default fallback) and English (`en`), switchable at runtime via the `ES` / `EN` toggle in the header.

## Language selection (`src/lib/i18n.ts`)

- `Language = 'es' | 'en'`
- Stored in `localStorage` under `gta6_radio_lang_v1`.
- `loadInitialLanguage()` checks `localStorage` first; if nothing is saved, it checks `navigator.language` (`es*` maps to `'es'`, anything else maps to `'en'`, falling back to `'es'`).
- `saveLanguage(lang)` writes to `localStorage` and updates `document.documentElement.lang`.

## UI dictionaries

- `GENRE_LABELS` translates every `GenreCategory` into Spanish and English (for example `Todas` to `All`, `Country & Sur` to `Country & South`).
- `UI_TEXT` stores all interface copy grouped by area (`nav`, `header`, `hero`, `grid`, `dial`, `player`, and `audioError`).

## Station translations (`src/data/stationsEn.ts`)

Station IDs, frequencies, artwork paths, and audio filenames stay in `src/data/stations.ts`. `STATIONS_EN` maps station slugs to `StationTranslation` objects (`tagline`, `description`, `hosts?`, `styles`).

`localizeStation(station, lang)` returns the base `RadioStation` when `lang === 'es'`, or returns a merged copy with English fields when `lang === 'en'`. `src/App.tsx` memoizes the localized list (`localizedStations`) whenever `lang` changes and passes it to child components.
