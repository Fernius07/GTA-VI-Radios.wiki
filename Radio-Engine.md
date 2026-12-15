# Radio Engine

`src/lib/radioEngine.ts` handles session persistence in `localStorage`, continuous live position calculation across all 25 stations, and active track resolution.

## Session state (`RadioSessionState`)

| Field | Purpose |
|---|---|
| `anchorTimestamp` | Unix timestamp (ms) created when the listener session starts |
| `stationOffsets` | Map of station ID to initial random offset in seconds |
| `currentStationId` | Currently or last selected station ID |
| `favorites` | Saved favorite station IDs |
| `volume` | Volume from `0` to `1` |
| `fmStaticEnabled` | Whether FM tuning static plays on station changes |
| `lastSeenAt` | Timestamp updated periodically and on tab hide/unload |

## Lifecycle and storage

State is stored under key `gta6_radio_live_session_v1`.

- `createFreshSession(existingPrefs?)` sets `anchorTimestamp` to `Date.now()`, picks random offsets for every station via `generateRandomOffsets()`, selects a random initial station via `pickRandomStationId()`, and defaults `volume` to `0.8` and `fmStaticEnabled` to `true` (preserving passed preferences on a manual reset).
- `loadOrInitSession()` reads and validates stored JSON and returns `RadioSessionState` directly. If new stations have been added since the session was saved, it assigns random offsets for the missing IDs. If parsing fails or `currentStationId` is invalid, it initializes a fresh session.
- `saveSession(state)` writes the serialized JSON with an updated `lastSeenAt`, wrapped in `try/catch` for environments where storage is blocked or full.

## Live position calculation

`getLivePositionSeconds(station, session, actualDuration?)` returns the current broadcast second:

1. Uses `actualDuration` from the loaded audio element when valid and greater than 0, otherwise falls back to `station.durationSeconds`.
2. Takes elapsed seconds since `session.anchorTimestamp`.
3. Computes `(offset + elapsed) % duration` so every station wraps cleanly and continues advancing even while paused or while the browser is closed.

## Tracklists and active track lookup

Track timestamps for music stations live in `src/data/tracklists.ts` (`STATION_TRACKLISTS`).

`getCurrentTrack(stationId, positionSeconds, totalDuration)` returns a `CurrentTrackInfo` object containing:
- `track` (title, artist, start time)
- `nextTrack`
- `trackElapsed` and `trackDuration`
- `index` and `total`

Talk stations without entries in `STATION_TRACKLISTS` return `null`. If `positionSeconds` comes in higher than a file's nominal duration or wraps near the loop boundary, it is normalized modulo the effective duration before finding the matching entry.

See also [useRadioPlayer Controller](https://github.com/Fernius07/GTA-VI-Radios/wiki/useRadioPlayer-Controller).
