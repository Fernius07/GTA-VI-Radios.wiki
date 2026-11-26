# `useRadioPlayer` Controller

The `useRadioPlayer` hook (`src/hooks/useRadioPlayer.ts`) acts as the React bridge between the UI and the [Radio Engine](https://github.com/Fernius07/GTA-VI-Radios/wiki/Radio-Engine). It exposes the `RadioPlayerController` interface.

## Responsibilities

- Manages a single persistent `HTMLAudioElement` (`audioRef`).
- Handles playback intent (`wantPlayRef`), buffering state, station selection, volume/mute controls, and session resets.
- Synchronizes audio playback with the simulated live timeline: `needsInitialSeekRef` and `applyLiveSeekAndPlay` align the stream to the live broadcast position whenever switching stations or starting playback.

## `RadioPlayerController` Contract

Exposes the session (`RadioSessionState`), active station, current track (`CurrentTrackInfo`), live position (`livePosition`), duration metrics, and actions such as `selectStation`, `togglePlay`, `nextStation`, `prevStation`, `setVolume`, `toggleMute`, `tuneRandomStation`, and more.

## Media Session and Lock Screen Artwork

For mobile lock screens, Apple CarPlay, and Bluetooth car stereos, `src/lib/mediaArtwork.ts` uses an offscreen `<canvas>` to render an **opaque 512×512 PNG** (data URL) combining the station's gradient and logo (`getStationLockscreenArtwork`). This avoids compatibility issues on devices that reject `.webp` or transparent artwork. The generated image is assigned to `navigator.mediaSession.artwork`.

## FM Static Effect

`src/lib/fmStatic.ts` synthesizes a brief analog noise burst (`playFmTuningBurst`) when changing stations or tuning in for the first time. Controlled via the `fmStaticEnabled` session preference.

## Away Notice

When `awaySeconds` is 5 seconds or greater, the app can display a banner notifying the user of how long they were away while the stations continued broadcasting.
