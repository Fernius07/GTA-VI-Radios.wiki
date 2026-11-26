# App Bootstrap (App Shell and Entry Point)

## `index.html`

Initial HTML template:
- Viewport configured with `viewport-fit=cover` and Apple web app capabilities.
- Favicon and preconnected Google Fonts (**Inter** and **Oswald**).
- Dark mode enabled by default (`class="dark"`) with `#09090b` base background.
- `#root` mount container and `src/main.tsx` entry script.

## `src/main.tsx`

1. Imports `StrictMode`, `createRoot`, Vercel Analytics components, and `initProductionGuard`.
2. Calls `initProductionGuard()` **before** rendering.
3. Mounts `App` inside `#root`, wrapped in `StrictMode` alongside `<Analytics />`.

## Production Protection (`src/lib/antiInspect.ts`)

`initProductionGuard()` is a no-op if `import.meta.env.PROD` is false or `window` is undefined. When active, it registers three event listeners:

1. **Context menu:** prevents the `contextmenu` (right-click) event.
2. **Image dragging:** prevents dragging `IMG` elements to discourage casual saving of station artwork.
3. **DevTools shortcuts:** intercepts in the capture phase `F12`, `Ctrl+Shift+I`, `Ctrl+Shift+J`, `Ctrl+Shift+C`, `Ctrl+U`, and their macOS equivalents.

> This acts as a deterrent against casual inspection rather than a true security boundary.

## Public Assets and Environment

- `public/` contains the favicon (`favicon.webp`), logo (`gta6-logo.webp`), and station covers (`public/covers/*`), served from the root path.
- `src/vite-env.d.ts` types `ImportMetaEnv`, including the optional `VITE_AUDIO_BASE_URL` key.
