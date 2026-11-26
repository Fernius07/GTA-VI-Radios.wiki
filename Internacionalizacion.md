# Internacionalización (i18n)

Soporte bilingüe: **español (`es`, por defecto)** e **inglés (`en`)**.

## `src/lib/i18n.ts`

- Tipo `Language = 'es' | 'en'`.
- Persistencia en `localStorage` con la clave `gta6_radio_lang_v1`.
- **`loadInitialLanguage()`** — lee el idioma guardado; si no existe, mira `navigator.language`: si empieza por `es` devuelve `es`, en caso contrario `en` (con `es` como valor final por defecto).
- **`saveLanguage(lang)`** — guarda la preferencia y actualiza `document.documentElement.lang`.

## Diccionarios

- **`GENRE_LABELS`** — traduce cada `GenreCategory` (por ejemplo `Todas` → `All`, `Hip-Hop & Urbano` → `Hip-Hop & Urban`).
- **`UI_TEXT`** — objeto anidado con todas las cadenas de la interfaz, agrupadas por zona: `nav`, `header`, `hero`, `grid`, `dial`, `player` y `audioError`.

## Metadatos de emisoras en inglés (`src/data/stationsEn.ts`)

Los datos base (slugs, audio, listas de pistas) están en `stations.ts`; los textos descriptivos en inglés se sobrescriben desde `STATIONS_EN`, un diccionario indexado por slug (`'flash-fm'`, `'vice-city-fm'`, `'emotion-98-3'`…) con la interfaz `StationTranslation`. Con el idioma en `en`, los componentes consultan ese diccionario y sustituyen descripciones, presentadores y etiquetas sin duplicar la lógica de audio ni de pistas.
