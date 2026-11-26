# Internationalization (i18n)

Bilingual support: **Spanish (`es`, default)** and **English (`en`)**.

## `src/lib/i18n.ts`

- `Language = 'es' | 'en'` type.
- Persisted in `localStorage` under the key `gta6_radio_lang_v1`.
- **`loadInitialLanguage()`** — reads the saved language; if none exists, inspects `navigator.language`: returns `es` if it starts with `es`, otherwise `en` (with `es` as the ultimate fallback).
- **`saveLanguage(lang)`** — saves the user preference and updates `document.documentElement.lang`.

## Dictionaries

- **`GENRE_LABELS`** — translates each `GenreCategory` (for example `Todas` → `All`, `Hip-Hop & Urbano` → `Hip-Hop & Urban`).
- **`UI_TEXT`** — nested object holding all UI copy, grouped by section: `nav`, `header`, `hero`, `grid`, `dial`, `player`, and `audioError`.

## English Station Metadata (`src/data/stationsEn.ts`)

Base station data (slugs, audio filenames, tracklists) lives in `stations.ts`; English descriptive copy is overridden from `STATIONS_EN`, a dictionary keyed by slug (`'flash-fm'`, `'vice-city-fm'`, `'emotion-98-3'`, etc.) conforming to the `StationTranslation` interface. When `lang` is `'en'`, components query this dictionary and swap descriptions, hosts, and tags without duplicating audio or tracklist logic.
