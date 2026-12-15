# `useRadioPlayer` Controller

`src/hooks/useRadioPlayer.ts` bridges the React UI and [Radio Engine](https://github.com/Fernius07/GTA-VI-Radios/wiki/Radio-Engine), managing a single `HTMLAudioElement`, Media Session metadata, and the FM tuning burst.

## `RadioPlayerController`

Returned fields and callbacks:
- State: `session`, `currentStation`, `currentTrack`, `isPlaying`, `isBuffering`, `audioError`, `isMuted`
- Actions: `selectStation`, `togglePlay`, `nextStation`, `prevStation`, `tuneRandomStation`, `toggleFavorite`, `setVolume`, `toggleMute`, `toggleFmStatic`, `resetSessionRandomly`

## Audio lifecycle and live sync

- A single `Audio` instance (`audioRef`) is mounted once with `preload="metadata"`, `loop=true`, `playsinline`, and `x-webkit-airplay="allow"`.
- On station load (`loadStationInAudio`), `needsInitialSeekRef` is flagged. Once `loadedmetadata` or `canplay` fires, `applyLiveSeekAndPlay` seeks `audio.currentTime` to `getLivePositionSeconds(...)` and calls `audio.play()` if `wantPlayRef.current` is true.
- Whenever playback starts from pause (`togglePlay` or re-clicking the active station), it re-seeks to the current `getLivePositionSeconds(...)` so the audio stays synced to the live clock.
- A 1-second `setInterval` checks the current track via `syncCurrentTrack(station, pos, dur)` using either `audio.currentTime` (when actively playing) or `getLivePositionSeconds(...)` (when paused). It compares a `"stationId:trackIndex:trackStart"` ref and only calls `setCurrentTrack` when the station or track changes, avoiding per-second full-tree re-renders.

## Document title, Media Session, and lock screen artwork

- When playing, `document.title` updates to `"<Track Title> · <Station Name> — GTA VI Radio"` (or `"<Station Name> — GTA VI Radio"` on talk stations).
- When `currentStation` changes, `getStationLockscreenArtwork` (`src/lib/mediaArtwork.ts`) draws the station background and cover logo onto a 512x512 offscreen `<canvas>` and exports an opaque PNG data URL. This avoids `.webp` and transparency rendering issues on iOS lock screens, Android, and Apple CarPlay.
- `navigator.mediaSession.setPositionState({ duration: Infinity })` tells iOS Lock Screen and CarPlay to show a live indicator instead of the multi-hour MP3 length. If a browser rejects `Infinity`, a fallback block computes fresh `getCurrentTrack(...)` elapsed time against `currentTrackDuration`.
- `seekto`, `seekbackward`, and `seekforward` action handlers are explicitly cleared (`null`), while `previoustrack` and `nexttrack` call `prevStation()` and `nextStation()`.

## FM static burst

`playFmTuningBurst(volume)` in `src/lib/fmStatic.ts` generates a short Web Audio API filtered noise burst whenever switching stations while `session.fmStaticEnabled` is true and audio is not muted.
