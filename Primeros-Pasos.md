# Primeros pasos y desarrollo local

Cómo se configura el proyecto en local: dependencias, scripts, TypeScript y convenciones de audio.

## Scripts de NPM (`package.json`)

| Script | Qué hace |
|---|---|
| `npm run dev` | Lanza el servidor de desarrollo de Vite con HMR |
| `npm run build` | Comprueba tipos con `tsc -b` y construye el bundle con `vite build` |
| `npm run preview` | Previsualiza en local la build de producción |

## Dependencias

- **Runtime:** `react` y `react-dom` (v19.1.0), `lucide-react` (iconos) y `@vercel/analytics` (telemetría en producción).
- **Desarrollo:** Tailwind CSS v4 (`@tailwindcss/vite`), TypeScript (`^5.8.3`), Vite (`^6.3.3`) y `javascript-obfuscator` (endurecimiento del código en producción).

## TypeScript (`tsconfig.json`)

- `target: ES2022`
- `module: ESNext` con `moduleResolution: "bundler"`
- `strict` activado
- `jsx: react-jsx`
- `noUnusedLocals` y `noUnusedParameters` activados
- `include` limitado a `src`

## Audio y variables de entorno

El audio son archivos `.mp3`, uno por emisora (slug). En total ocupan unos **7,3 GB** para las 25 emisoras.

### Desarrollo local
- Los archivos se buscan en `local-audio/<slug>.mp3`.
- El servidor de desarrollo admite peticiones **HTTP Range**, de modo que se puede saltar a cualquier punto sin cargar el archivo entero en memoria (ver [Build y despliegue](https://github.com/Fernius07/GTA-VI-Radios/wiki/Build-y-Despliegue)).

### Producción: `VITE_AUDIO_BASE_URL`
- Definida en `.env.example`.
- Si se deja **vacía** en desarrollo, la app usa rutas locales.
- En producción apunta al bucket público (por ejemplo `https://pub-xxxxxxxxxxxx.r2.dev/gta6-radio`), porque el tamaño supera los límites de Git y Vercel.

## Puesta en marcha rápida

```bash
npm install
npm run dev
```

Coloca los `.mp3` en `local-audio/` con el nombre de cada slug (por ejemplo `flash-fm.mp3`).
