# Getting Started

Local setup, scripts, TypeScript settings, and where the audio files live.

## Scripts (`package.json`)

| Script | What it runs |
|---|---|
| `npm run dev` | Starts Vite dev server on port 5173 |
| `npm run build` | Type-checks with `tsc -b` and builds `dist/` with `vite build` |
| `npm run preview` | Serves `dist/` locally with the local audio range middleware enabled |

## Dependencies

Runtime packages: `react` and `react-dom` (v19.1.0), `lucide-react` (icons), and `@vercel/analytics` (page view tracking).

Dev packages: `@tailwindcss/vite` and `tailwindcss` (v4.1.4), `typescript` (v5.8.3), `vite` (v6.3.3), `@vitejs/plugin-react`, and `javascript-obfuscator` (production JS obfuscation).

## TypeScript (`tsconfig.json`)

- `target`: `ES2022`
- `module`: `ESNext` with `moduleResolution: "bundler"`
- `jsx`: `react-jsx`
- `strict`, `noUnusedLocals`, `noUnusedParameters`, `noFallthroughCasesInSwitch`: enabled
- `include`: `["src"]`

## Audio files and `VITE_AUDIO_BASE_URL`

There are 25 station `.mp3` files totaling roughly 7.3 GB, named after each station's `audioFile` slug (for example `flash-fm.mp3`, `v-rock.mp3`).

In local development:
1. Create a `local-audio/` directory in the repo root (`local-audio/` is ignored by Git).
2. Put the MP3 files inside `local-audio/`.
3. Run `npm install` and `npm run dev`.

`localAudioPlugin` in `vite.config.ts` serves `/audio/<file>.mp3` from `local-audio/` with `206 Partial Content` byte-range support, so jumping into any timestamp inside a multi-hundred-MB MP3 works immediately.

In production, audio is hosted in Cloudflare R2 because the asset size exceeds Git and Vercel limits. Set `VITE_AUDIO_BASE_URL` in Vercel (without a trailing slash, see `.env.example` and [Build and Deployment](https://github.com/Fernius07/GTA-VI-Radios/wiki/Build-and-Deployment)). Leaving `VITE_AUDIO_BASE_URL` empty makes the app fall back to `/audio/<file>.mp3`.
