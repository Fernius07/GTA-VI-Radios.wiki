# App Structure, Navigation, and Filtering

`src/App.tsx` is the root component: it connects user inputs (tabs, search, genre filters, keyboard shortcuts) to the playback engine (`useRadioPlayer`).

## State and Composition

`App` manages the active language (`lang`), active tab (`activeTab`: `'home' | 'favorites' | 'dial'`), selected genre (`selectedGenre`), and search query (`searchQuery`). It composes `Sidebar`, the main panels (`HeroBanner`, the `StationCard` grid, `DialView`), and at the bottom, `PlayerBar` and `MobileNav`.

## Navigation

Both navigation components share the `SidebarTab` type:

- **`Sidebar`** — fixed desktop sidebar (slide-over drawer on mobile when `mobileOpen` is true). Includes the logo, navigation buttons with badges (such as favorites count), and a scrollable Spotify-style station library.
- **`MobileNav`** — fixed bottom navigation bar for viewports smaller than `md`, featuring icons and badges.

## Search and Filtering

`filteredStations` is computed via `useMemo` in three stages:

1. **Tab:** when `'favorites'` is active, stations not present in `player.session.favorites` are filtered out.
2. **Genre:** if `selectedGenre` is not `'Todas'`, only stations matching that category are kept.
3. **Search:** when a query is entered, performs a substring match across station name, description, slogan, hosts, genre, frequency, and style tags (in the active language).

## Keyboard Shortcuts

A single `keydown` listener on `window` (ignores `INPUT`, `TEXTAREA`, and editable elements):

| Key | Action |
|---|---|
| `Space` | Play / pause |
| `→` | Next station |
| `←` | Previous station |
| `M` | Mute / unmute |
| `R` | Tune random station |
