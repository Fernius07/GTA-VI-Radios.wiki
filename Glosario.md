# Glosario

## Sesión y tiempo
- **`anchorTimestamp`** — instante (ms Unix) en que nació el mundo de radio del oyente; referencia de todas las emisoras.
- **`stationOffsets`** — desfase inicial aleatorio por emisora, generado con `generateRandomOffsets()`.
- **`awaySeconds`** — segundos reales desde `lastSeenAt` hasta la carga actual (`loadOrInitSession()`).
- **Posición en directo / simulated live** — punto de reproducción calculado con `getLivePositionSeconds()`.
- **Session reset** — nuevo `anchorTimestamp`, desfases nuevos y emisora inicial aleatoria.

## Datos de emisoras y pistas
- **`RadioStation`** — interfaz con los metadatos de una emisora.
- **`GenreCategory`** — tipo unión de géneros de filtrado.
- **`Todas`** — categoría «todas».
- **`fullBleed`** — la carátula llena la tarjeta sin relleno.
- **`CurrentTrackInfo`** — pista actual con índices y tiempos; `null` en tertulias.
- **Slug local / `VITE_AUDIO_BASE_URL`** — nombre de archivo en `local-audio/<slug>.mp3` y URL base del audio alojado.
- **HTTP Range** — permite saltar en el audio sin descargarlo entero.

## Reproducción y efectos
- **`fmStaticEnabled`** — preferencia de ruido FM al cambiar de emisora.
- **`playFmTuningBurst`** — sintetiza esa ráfaga de ruido.
- **`getStationLockscreenArtwork`** — PNG 512×512 opaco para pantalla de bloqueo / coche.

## Interfaz
- **Dial Mode** — modo de rueda de sintonización con gestos y cálculo circular.
- **Hero Banner** — banner de emisora destacada.
- **`MarqueeText`** — texto con desplazamiento cuando desborda.
- **`watchKey`** — prop de `MarqueeText` que fuerza la re-medición cuando cambia la emisora, la pista, el idioma o el estado de reproducción. *(No es un mecanismo de atajos de teclado; los atajos están en `App.tsx`.)*
- **`favorites`** — IDs de emisoras favoritas guardadas en la sesión.
- **`SidebarTab`** — `'home' | 'favorites' | 'dial'`.

## Localización y seguridad
- **`UI_TEXT`** — diccionario bilingüe de la interfaz.
- **`GENRE_LABELS`** — traducciones de géneros.
- **`STATIONS_EN`** — traducciones al inglés de las emisoras.
- **Anti-Inspect Guard** — `initProductionGuard()`; ver [Arranque de la aplicación](https://github.com/Fernius07/GTA-VI-Radios/wiki/Arranque-de-la-Aplicacion).
