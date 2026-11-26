# Getting Started and Local Development

How the project is configured locally: dependencies, scripts, TypeScript, and audio conventions.

## NPM Scripts (`package.json`)

| Script | Description |
|---|---|
| `npm run dev` | Starts the Vite development server with HMR |
| `npm run build` | Type-checks with `tsc -b` and builds the bundle with `vite build` |
| `npm run preview` | Previews the production build locally |

## Dependencies

- **Runtime:** `react` and `react-dom` (v19.1.0), `lucide-react` (icons), and `@vercel/analytics` (production telemetry).
- **Development:** Tailwind CSS v4 (`@tailwindcss/vite`), TypeScript (`^5.8.3`), Vite (`^6.3.3`), and `javascript-obfuscator` (production code hardening).

## TypeScript (`tsconfig.json`)

- `target: ES2022`
- `module: ESNext` with `moduleResolution: "bundler"`
- `strict` enabled
- `jsx: react-jsx`
- `noUnusedLocals` and `noUnusedParameters` enabled
- `include` scoped to `src`

## Audio and Environment Variables

The audio assets are `.mp3` files, one per station (by slug). Together they total roughly **7.3 GB** across all 25 stations.

### Local Development
- Audio files are resolved from `local-audio/<slug>.mp3`.
- The dev server supports **HTTP Range** requests, allowing instant seeking to any timestamp without loading the entire file into memory (see [Build and Deployment](https://github.com/Fernius07/GTA-VI-Radios/wiki/Build-and-Deployment)).

### Production: `VITE_AUDIO_BASE_URL`
- Defined in `.env.example`.
- When left **empty** in development, the app uses local paths.
- In production, it points to the public bucket URL (for example `https://pub-xxxxxxxxxxxx.r2.dev/gta6-radio`), because the total asset size exceeds Git and Vercel limits.

## Quick Start

```bash
npm install
npm run dev
```

Place the `.mp3` files inside `local-audio/` named after each station slug (for example, `flash-fm.mp3`).
