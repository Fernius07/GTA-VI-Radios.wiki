# Project Configuration

Package scripts, dependencies, TypeScript settings, and audio URL resolution.

## NPM scripts (`package.json`)

| Script | Command | Purpose |
|---|---|---|
| `dev` | `vite` | Runs Vite development server on port 5173 |
| `typecheck` | `tsc -b` | Runs strict TypeScript type checking across `src/` |
| `build` | `tsc -b && vite build` | Type-checks and builds the production bundle into `dist/` |
| `preview` | `vite preview` | Serves `dist/` with the local audio range middleware |

## Dependencies

Runtime packages: `react` and `react-dom` (v19.1.0), `lucide-react` (icons), and `@vercel/analytics` (page view tracking).

Dev packages: `@tailwindcss/vite` and `tailwindcss` (v4.1.4), `typescript` (v5.8.3), `vite` (v6.3.3), `@vitejs/plugin-react`, and `javascript-obfuscator` (production JS obfuscation).

## TypeScript (`tsconfig.json`)

- `target`: `ES2022`
- `module`: `ESNext` with `moduleResolution: "bundler"`
- `jsx`: `react-jsx`
- `strict`, `noUnusedLocals`, `noUnusedParameters`, `noFallthroughCasesInSwitch`: enabled
- `include`: `["src"]`

## Audio resolution and `VITE_AUDIO_BASE_URL`

The 25 station `.mp3` files total roughly 7.3 GB, named after each station's `audioFile` slug (for example `flash-fm.mp3`, `v-rock.mp3`).

- **Production (`VITE_AUDIO_BASE_URL`)**: Points to the public Cloudflare R2 bucket URL (without a trailing slash). `getAudioUrl()` resolves audio to `${VITE_AUDIO_BASE_URL}/${station.audioFile}` so the browser streams bytes directly over HTTPS without bundling multi-hundred-MB files into Git or Vercel.
- **Development fallback**: When `VITE_AUDIO_BASE_URL` is empty, `getAudioUrl()` returns `/audio/${station.audioFile}`, handled by `localAudioPlugin` in `vite.config.ts` with `206 Partial Content` byte-range support (see [Build and Deployment](https://github.com/Fernius07/GTA-VI-Radios/wiki/Build-and-Deployment)).
