# App Structure and Navigation

`src/App.tsx` owns UI state (`lang`, `activeTab`, `selectedGenre`, `searchQuery`, `mobileMenuOpen`, `mobileSearchOpen`) and connects user actions to `useRadioPlayer`.

## Layout and navigation

- `Sidebar` (`src/components/Sidebar.tsx`) is fixed on desktop (`lg` and up) and acts as a slide-over drawer on smaller viewports when `mobileMenuOpen` is true. It receives the memoized `localizedStations` array from `App` via its `stations` prop rather than re-localizing on every render.
- `MobileNav` (`src/components/MobileNav.tsx`) renders a 3-button bottom bar (`Home`, `GTA Dial`, `Favorites`) on viewports below `md`, with a badge showing `favoritesCount` when above zero.
- Header controls include a live search input (collapsible icon toggle on mobile), the `ES` / `EN` language switch, the `Explore` / `GTA Dial` view switcher, and the `New session` reset button.

`SidebarTab` is shared across `App`, `Sidebar`, and `MobileNav`: `'home' | 'favorites' | 'dial'`.

## Filtering (`filteredStations`)

Computed with `useMemo` from `localizedStations`:
1. If `activeTab === 'favorites'`, keeps only stations whose `id` is in `player.session.favorites`.
2. If `selectedGenre !== 'Todas'`, filters by `base.category`.
3. If `searchQuery` is non-empty, matches lowercase substrings across station `name`, `description`, `tagline`, `hosts`, translated genre label, base category, `frequency`, and both base and localized `styles`.

## Keyboard shortcuts

`App.tsx` attaches one `keydown` listener on `window`, depending only on the destructured stable player callbacks (`togglePlay`, `nextStation`, `prevStation`, `toggleMute`, `tuneRandomStation`). Events targeting `<input>`, `<textarea>`, or `contentEditable` elements are ignored.

| Key | Handler |
|---|---|
| `Space` | `togglePlay()` |
| `ArrowRight` | `nextStation()` |
| `ArrowLeft` | `prevStation()` |
| `M` | `toggleMute()` |
| `R` | `tuneRandomStation()` |
