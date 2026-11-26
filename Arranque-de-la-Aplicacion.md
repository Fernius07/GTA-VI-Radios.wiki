# Arranque de la aplicación (App Shell y Bootstrap)

## `index.html`

Plantilla HTML inicial:
- Viewport con `viewport-fit=cover` y capacidades de web app para dispositivos Apple.
- Favicon y fuentes de Google Fonts precargadas (**Inter** y **Oswald**).
- Modo oscuro por defecto (`class="dark"`) y fondo base `#09090b`.
- Contenedor `#root` y script de entrada `src/main.tsx`.

## `src/main.tsx`

1. Importa `StrictMode`, `createRoot`, los componentes de Vercel Analytics y `initProductionGuard`.
2. Llama a `initProductionGuard()` **antes** de renderizar.
3. Monta `App` en `#root`, dentro de `StrictMode` y junto a `<Analytics />`.

## Protección en producción (`src/lib/antiInspect.ts`)

`initProductionGuard()` no hace nada si `import.meta.env.PROD` es falso o si no existe `window`. Cuando está activa registra tres escuchas:

1. **Menú contextual:** cancela el evento `contextmenu` (clic derecho).
2. **Arrastre de imágenes:** impide arrastrar elementos `IMG` para proteger las carátulas.
3. **Atajos de herramientas de desarrollo:** bloquea en fase de captura `F12`, `Ctrl+Shift+I`, `Ctrl+Shift+J`, `Ctrl+Shift+C`, `Ctrl+U` y las variantes de macOS.

> Es una disuasión contra la inspección casual, no una medida de seguridad real.

## Activos públicos y entorno

- `public/` contiene favicon (`favicon.webp`), logo (`gta6-logo.webp`) y carátulas (`public/covers/*`), servidos desde la raíz.
- `src/vite-env.d.ts` tipa `ImportMetaEnv`, incluida la clave opcional `VITE_AUDIO_BASE_URL`.
