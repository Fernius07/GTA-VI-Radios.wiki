# Station Exploration Views

## `HeroBanner`

Highlights the currently selected station: metadata, active track, cover artwork, genre tags, and transport controls.

**Key props:** `station`, `currentTrack` (or `null` for talk stations), `isPlaying`, `isBuffering`, `isFavorite`, `isFirstVisit`, `lang`, `onTogglePlay`, `onToggleFavorite`, `onRandomStation`.

**Styling:** the background dynamically derives from the station's `accentColor` paired with a radial glow.

**Responsive layout:**
- `< md`: compact stacked card (`mobileHero` artwork, pulsing "live" pill, marquee track ticker).
- `>= md`: horizontal layout with `xl` artwork, host details, genres, and expanded controls.

## `StationCard`

Grid item card. Its root element behaves as an accessible button via ARIA roles and keyboard handlers.

Overlay indicators:
- **Live pill** when `isActive` (pulsing green dot while playing, gray when tuned in but paused).
- **Favorite button:** always visible when favorited; otherwise revealed on hover.
- **Floating play button** (Spotify-style): appears on hover or when the card is active.

Data is passed down from `App.tsx` (see [App Structure and Navigation](https://github.com/Fernius07/GTA-VI-Radios/wiki/App-Structure-and-Navigation)).
