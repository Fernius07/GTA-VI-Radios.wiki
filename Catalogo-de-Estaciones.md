# Catálogo de estaciones

Definido en `src/data/stations.ts`, es la base de datos de todas las emisoras.

## Modelo `RadioStation`

Interfaz TypeScript con los metadatos de cada emisora: identificador (slug), nombre, frecuencia, eslogan, descripción, presentadores, géneros, nombre del archivo de audio, duración, rutas de carátula y colores del tema (por ejemplo `accentColor`). También incluye `fullBleed`, un booleano que indica que la carátula es cuadrada y debe llenar la tarjeta sin relleno.

## `GenreCategory`

Tipo unión con las categorías válidas para filtrar (por ejemplo `'Pop & 80s'`, `'Rock & Metal'`, `'Todas'`). `Todas` es la categoría comodín («todas las emisoras»).

## `STATIONS`

Array maestro con todas las emisoras registradas. Cada entrada enlaza con una carátula en `public/covers/` (por ejemplo `/covers/flash-fm.webp`, `/covers/vice-city-fm.webp`, `/covers/v-rock.webp`) y con su archivo MP3 (`flash-fm.mp3`, `vice-city-fm.mp3`…).

## Resolución de la URL de audio

`getAudioUrl` resuelve la URL del audio en tiempo de ejecución según `VITE_AUDIO_BASE_URL`: si está definida, apunta al bucket remoto; si no, a rutas locales (ver [Primeros pasos](https://github.com/Fernius07/GTA-VI-Radios/wiki/Primeros-Pasos) y [Build y despliegue](https://github.com/Fernius07/GTA-VI-Radios/wiki/Build-y-Despliegue)).

Las traducciones de las descripciones están en [Internacionalización](https://github.com/Fernius07/GTA-VI-Radios/wiki/Internacionalizacion).
