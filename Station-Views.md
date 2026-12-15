# Station Views

Explore and Favorites modes use `HeroBanner` above a responsive station grid of `StationCard` items.

## `HeroBanner` (`src/components/HeroBanner.tsx`)

Displays the currently tuned station when `activeTab === 'home'` and search is empty.

Props: `station`, `currentTrack`, `isPlaying`, `isBuffering`, `isFavorite`, `lang`, `onTogglePlay`, `onToggleFavorite`, `onRandomStation`.

Layout and styling:
- Sits on solid `--surface-panel` with a 1px `--border-hairline` border so the station artwork provides the visual color without a colored background wash.
- `< md`: stacked card with `mobileHero` artwork, live/paused status with `font-mono-meta` frequency, station title, tagline, optional hosts, description, scrolling `MarqueeText` track box (`Now playing`), styles row, and play / random / favorite buttons.
- `>= md`: horizontal layout with `xl` artwork, live status + frequency + genre label, station heading (`font-display`), tagline, hosts, description, track strip, styles, and primary action buttons.

## `StationCard` (`src/components/StationCard.tsx`)

Grid card for each station, marked up as a focusable `role="button"` with `Enter` / `Space` keyboard support.

Elements inside each card:
- Square `StationArtwork` (`size="md"`).
- Active badge at top-left when `isActive`, showing a green dot if playing or muted gray dot if paused.
- Heart favorite button at top-right (always visible if favorited, otherwise shown on desktop card hover).
- Bottom-right play/pause button revealed when active or hovered.
- Station name, `font-mono-meta` frequency badge, up to 3 style tags, 2-line clamped description, and genre footer on desktop (`sm` and up).
