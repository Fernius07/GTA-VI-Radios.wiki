# Radio Engine

The engine maintains continuous, persistent broadcasting across all 25 stations using client-side time simulation, `localStorage` persistence, and dynamic track derivation. It lives in `src/lib/radioEngine.ts`.

## Session State (`RadioSessionState`)

| Field | Description |
|---|---|
| `anchorTimestamp` | Unix timestamp (ms) when the listener's "radio world" was created. All stations advance from this point |
| `stationOffsets` | Initial random offset (in seconds) per station |
| `currentStationId` | Active or last selected station ID |
| `favorites` | Array of favorite station IDs |
| `volume` | Volume level between `0` and `1` |
| `fmStaticEnabled` | Whether FM static noise plays when switching stations |
| `lastSeenAt` | Timestamp from the previous session, used to calculate elapsed away time |

`SessionInitResult` indicates whether this is the user's first visit and how many seconds have elapsed since their last interaction (`awaySeconds`).

## Lifecycle and Persistence

The session is stored in `localStorage` under the key `gta6_radio_live_session_v1`.

- **`createFreshSession()`** — generates an `anchorTimestamp` with `Date.now()`, random station offsets (`generateRandomOffsets()`), a random initial station (`pickRandomStationId()`), and defaults (`volume: 0.8`, `fmStaticEnabled: true`).
- **`loadOrInitSession()`** — reads and validates the saved JSON, assigns offsets to any newly added stations, computes `awaySeconds`, updates `lastSeenAt`, and falls back to `createFreshSession()` if parsing fails.
- **`saveSession()`** — serializes state and updates `lastSeenAt`, wrapped in `try/catch` to handle storage quotas or private browsing restrictions.

## Simulated Live Time

`getLivePositionSeconds()` computes the exact playback position of any station:

1. **Duration:** uses the actual audio element duration or, if unavailable, `station.durationSeconds`.
2. **Elapsed time:** wall-clock seconds elapsed since `anchorTimestamp`.
3. **Modulo wrap:** adds the station's base offset and applies `% duration`, so the broadcast loops seamlessly even across hours or days away.

This makes stations "keep playing" even while the user is paused or has closed the browser.

## Tracklists and "Now Playing"

Music stations define their tracklists in `src/data/tracklists.ts` (`STATION_TRACKLISTS`).

- **`getCurrentTrack()`** — finds the track whose start time is less than or equal to the current live position and returns the active track, elapsed time (`trackElapsed`), duration (`trackDuration`), index, and upcoming track (`nextTrack`). Talk stations (without a tracklist) return `null`.
- **`formatBroadcastTime()`** — formats seconds as `HH:MM:SS` or `MM:SS`.

See also [useRadioPlayer Controller](https://github.com/Fernius07/GTA-VI-Radios/wiki/useRadioPlayer-Controller) and [Glossary](https://github.com/Fernius07/GTA-VI-Radios/wiki/Glossary).
