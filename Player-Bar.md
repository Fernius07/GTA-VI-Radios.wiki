# Player Bar

`src/components/PlayerBar.tsx` renders the persistent bottom transport bar in two responsive layouts.

## Mobile mini-player (`< md`)

Rendered on matte `--surface-base` with a top hairline border (`--border-hairline`) and a 2px green live bar along the bottom edge when playing:
- Left side: `xs` `StationArtwork` (with active equalizer bars when playing) and two stacked `MarqueeText` lines (track title or station name above artist/station status with a pulsing live dot when playing).
- Right side: compact `SkipBack`, `SkipForward`, and `Play`/`Pause` buttons.

## Desktop player (`>= md`)

Uses a full-width 3-column grid (`grid w-full grid-cols-[minmax(0,1fr)_minmax(280px,448px)_minmax(0,1fr)] items-center gap-4`) inside a `px-6 py-3` footer so the station block stays anchored 24px from the left edge and volume stays 24px from the right edge regardless of viewport width:

1. **Left column**: `sm` `StationArtwork`, a `min-w-0` text block containing the track/station `MarqueeText` lines and `Directo` / `Live` status pill, and the favorite `Heart` button placed directly beside the text (`flex min-w-0 items-center gap-1.5`, `shrink-0 p-1.5`) so it stays close to the text rather than stretching across the column.
2. **Center column**: `Shuffle`, `SkipBack`, `Play`/`Pause`, `SkipForward`, and the `FM` static toggle (`onToggleFmStatic`), centered above a live signal bar with status text on the left and `font-mono-meta` frequency on the right.
3. **Right column**: mute button (`VolumeX`, `Volume1`, or `Volume2` based on level) and the volume `<input type="range">` (`spotify-slider h-1 min-w-0 flex-1 rounded-full`) inside a `w-36` container so `min-w-0` prevents Chromium's default range width from overflowing the container.

See also [Shared Components and Styling](https://github.com/Fernius07/GTA-VI-Radios/wiki/Shared-Components-and-Styling).
