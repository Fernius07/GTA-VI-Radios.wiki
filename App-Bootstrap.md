# App Bootstrap

Startup flow across `index.html`, `src/main.tsx`, and `src/lib/antiInspect.ts`.

## `index.html`

- Sets `<html lang="es" class="dark">` and `viewport-fit=cover` with iOS web app meta tags.
- Loads `Plus Jakarta Sans` (weights 400, 500, 600, 700) and `JetBrains Mono` (weights 400, 500) from Google Fonts.
- Applies `bg-[var(--surface-base)]` (`#0f0f10` from `src/index.css`) and `text-[var(--text-primary)]` on `<body>`.
- Mounts `#root` via `/src/main.tsx`.

## `src/main.tsx`

Calls `initProductionGuard()` before rendering `<StrictMode><App /><Analytics /></StrictMode>` into `#root`.

## Production inspection deterrent (`src/lib/antiInspect.ts`)

`initProductionGuard()` exits immediately outside production (`!import.meta.env.PROD` or missing `window`). In production builds it disables:

1. Context menu (`contextmenu` events).
2. Dragging `<img>` elements (`dragstart` when target is `IMG`).
3. Common DevTools and view-source shortcuts in the capture phase (`F12`, `Ctrl/Cmd+Shift+I/J/C`, `Ctrl/Cmd+U`, `Cmd+Option+I/J/U`).

This only discourages casual inspection in the browser; it is not a security boundary.

## Static assets and env typing

- `public/` holds `favicon.webp`, `gta6-logo.webp`, and `public/covers/*`.
- `src/vite-env.d.ts` adds TypeScript definitions for `ImportMetaEnv`, including `VITE_AUDIO_BASE_URL`.
