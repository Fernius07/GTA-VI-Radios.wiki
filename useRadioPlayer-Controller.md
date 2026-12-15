# `useRadioPlayer` Controller

`src/hooks/useRadioPlayer.ts` bridges the React UI and [Radio Engine](https://github.com/Fernius07/GTA-VI-Radios/wiki/Radio-Engine), managing a single `HTMLAudioElement`, Media Session metadata, lock screen artwork caching, and the FM tuning burst.

## `RadioPlayerController`

Returned state and actions:
- State: `session`, `currentStation`, `currentTrack`, `isPlaying`, `isBuffering`, `audioError`, `isMuted`
- Actions: `selectStation`, `togglePlay`, `nextStation`, `prevStation`, `tuneRandomStation`, `toggleFavorite`, `setVolume`, `toggleMute`, `toggleFmStatic`, `resetSessionRandomly`

## Audio lifecycle and live sync

- A single `Audio` instance (`audioRef`) is mounted once with `preload="metadata"`, `loop=true`, `playsinline`, and `x-webkit-airplay="allow"`.
- On station load (`loadStationInAudio`), `needsInitialSeekRef` is flagged. Once `loadedmetadata` or `canplay` fires, `applyLiveSeekAndPlay` seeks `audio.currentTime` to `getLivePositionSeconds(...)` and calls `audio.play()` if `wantPlayRef.current` is true.
- Whenever playback resumes from pause (`togglePlay` or clicking the active station again), it re-seeks to `getLivePositionSeconds(...)` so playback stays synchronized to the live clock.
- A 1-second `setInterval` checks the current track via `syncCurrentTrack(station, pos, dur)` using either `audio.currentTime` (when playing) or `getLivePositionSeconds(...)` (when paused). It compares a `"stationId:trackIndex:trackStart"` ref (`trackKeyRef`) and only calls `setCurrentTrack` when the active station or track changes, preventing per-second full-app re-renders.

## Document title, Media Session, and lock screen artwork

- While playing, `document.title` updates to `"<Track Title> · <Station Name> — GTA VI Radio"` (or `"<Station Name> — GTA VI Radio"` on talk stations).
- On station changes, `getStationLockscreenArtwork` (`src/lib/mediaArtwork.ts`) draws the station background gradient and cover artwork onto a 512x512 offscreen `<canvas>` and exports an opaque PNG data URL. Results are memoized in `artworkCache`, and concurrent requests share promises via `inFlightCache`. Full-bleed square covers crop-fill the canvas (`fullBleed`), while transparent logos fit inside 68% of the canvas with a subtle drop shadow. This prevents `.webp` and transparency rendering failures on iOS Lock Screen, Android, and Apple CarPlay.
- `navigator.mediaSession.setPositionState({ duration: Infinity })` instructs iOS Lock Screen and CarPlay to show a live indicator instead of the multi-hour MP3 duration. If a browser throws on `Infinity`, the catch block computes fresh elapsed track time via `getCurrentTrack(...)` against `currentTrackDuration`.
- `seekto`, `seekbackward`, and `seekforward` action handlers are set to `null`, while `previoustrack` and `nexttrack` call `prevStation()` and `nextStation()`.

## FM static burst (`src/lib/fmStatic.ts`)

`playFmTuningBurst(volume)` reuses a lazily created singleton `AudioContext` (`sharedCtx`), resuming it if suspended, and generates a 160ms white-noise buffer shaped by a sine envelope. The buffer routes through a `bandpass` `BiquadFilterNode` (`Q = 1.4`) sweeping exponentially from `1600 Hz` to `2800 Hz` with gain scaled softly by the current player volume.
