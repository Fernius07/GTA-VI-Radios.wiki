# Player Bar (`PlayerBar`)

`src/components/PlayerBar.tsx` is the persistent audio control center. It adapts cleanly across viewports.

## Mobile (< md)

Single-row floating mini-player positioned above the bottom navigation bar, styled with a gradient derived from the station's accent color and `backdrop-blur-xl`:
- `xs` artwork (`StationArtwork`) and `MarqueeText` showing the track title or station name.
- Live indicator (pulsing green dot `animate-pulse`) paired with artist and station name.
- Compact controls: previous, next, and play/pause/buffering.
- Bottom 2 px accent line that glows while playing.

## Desktop (>= md)

Three-column grid (`max-w-[1800px]`):
1. **Left:** `sm` artwork, live badge, and scrolling marquees for track and station.
2. **Center:** shuffle/random, previous, play/pause, next, and live/progress indicators.
3. **Right:** volume slider, mute toggle, FM static toggle (`onToggleFmStatic`), and favorite toggle (`onToggleFavorite`).

## Props and Volume

`PlayerBarProps` connects `App.tsx` and `useRadioPlayer` to the presentation layer. Effective volume accounts for mute state and selects between `VolumeX`, `Volume1`, or `Volume2` icons.

## Subcomponents

- `StationArtwork` — station covers with size presets and pulsing equalizer animation.
- `MarqueeText` — scrolls overflowing text; its `watchKey` prop (station ID, track/artist, language, and playback state) forces re-measurement and resets scroll position.
- Localized strings sourced from `UI_TEXT[lang].player` and `UI_TEXT[lang].hero` (see [Internationalization](https://github.com/Fernius07/GTA-VI-Radios/wiki/Internationalization)).
