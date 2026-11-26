# Motor de radio

El motor mantiene una emisión continua y persistente en las 25 emisoras mediante simulación de tiempo en el cliente, persistencia en `localStorage` y derivación dinámica de pistas. Vive en `src/lib/radioEngine.ts`.

## Estado de sesión (`RadioSessionState`)

| Campo | Descripción |
|---|---|
| `anchorTimestamp` | Marca de tiempo Unix (ms) del momento en que se creó el «mundo de radio». Todas las emisoras avanzan desde ese punto |
| `stationOffsets` | Desfase inicial aleatorio (segundos) por emisora |
| `currentStationId` | Emisora activa o última seleccionada |
| `favorites` | IDs de emisoras favoritas |
| `volume` | Volumen entre `0` y `1` |
| `fmStaticEnabled` | Si suena el ruido FM al cambiar de emisora |
| `lastSeenAt` | Marca de tiempo de la sesión anterior, para calcular el tiempo de ausencia |

`SessionInitResult` indica si es la primera visita y cuántos segundos han pasado desde la última interacción (`awaySeconds`).

## Ciclo de vida y persistencia

La sesión se guarda en `localStorage` con la clave `gta6_radio_live_session_v1`.

- **`createFreshSession()`** — genera un `anchorTimestamp` con `Date.now()`, desfases aleatorios (`generateRandomOffsets()`), una emisora inicial aleatoria (`pickRandomStationId()`) y valores por defecto (`volume: 0.8`, `fmStaticEnabled: true`).
- **`loadOrInitSession()`** — lee y valida el JSON guardado, asigna desfases a emisoras nuevas, calcula `awaySeconds`, actualiza `lastSeenAt` y recurre a `createFreshSession()` si falla el parseo.
- **`saveSession()`** — serializa el estado y actualiza `lastSeenAt`, con `try/catch` frente a cuotas de almacenamiento o navegación privada.

## Tiempo simulado en directo

`getLivePositionSeconds()` calcula la posición exacta de cualquier emisora:

1. **Duración:** usa la duración real del audio o, si no hay, `station.durationSeconds`.
2. **Tiempo transcurrido:** segundos de reloj desde `anchorTimestamp`.
3. **Módulo:** suma el desfase base de la emisora y aplica `% duración`, de modo que la emisión se repite sin cortes aunque pasen horas o días.

Así las emisoras «siguen sonando» aunque el usuario esté pausado o haya cerrado el navegador.

## Listas de pistas y «ahora suena»

Las emisoras musicales tienen su lista en `src/data/tracklists.ts` (`STATION_TRACKLISTS`).

- **`getCurrentTrack()`** — busca la pista cuyo inicio es menor o igual que la posición en directo y devuelve la pista actual, tiempo transcurrido (`trackElapsed`), duración (`trackDuration`), índice y siguiente pista (`nextTrack`). Las emisoras de tertulia (sin lista) devuelven `null`.
- **`formatBroadcastTime()`** — formatea segundos como `HH:MM:SS` o `MM:SS`.

Ver también [Controlador useRadioPlayer](https://github.com/Fernius07/GTA-VI-Radios/wiki/Controlador-useRadioPlayer) y [Glosario](https://github.com/Fernius07/GTA-VI-Radios/wiki/Glosario).
