# Build, Audio Hosting, and Deployment

## `vite.config.ts`

Plugins: `react()`, `tailwindcss()`, `localAudioPlugin()`, and `productionObfuscatorPlugin()`.

### `localAudioPlugin`
Development/preview middleware serving `/audio/*` from `./local-audio`. It guards against path traversal, reads file stats, parses the `Range` header, and streams byte ranges via `fs.createReadStream` (`206 Partial Content` responses). This enables instant seeking inside large MP3s without bundling 7.3 GB into `public/`.

### `productionObfuscatorPlugin`
Runs in the `generateBundle` hook (`enforce: 'post'`) to obfuscate JS chunks using `javascript-obfuscator`: hexadecimal identifiers, string array rotation and shuffling, base64 encoding, string splitting, and disabled console output.

### Additional Configuration

| Section | Setting | Value |
|---|---|---|
| `esbuild` | `drop` | `['console', 'debugger']` |
| `esbuild` | `legalComments` | `'none'` |
| `build` | `sourcemap` | `false` |
| `build` | `minify` | `'esbuild'` |
| `server` | `port` | `5173` |

## Audio Hosting

The 25 MP3 files total roughly 7.3 GB (71 MB to 690 MB each), so `local-audio/` is listed in `.gitignore` (GitHub enforces a 100 MB per-file limit) and excluded from static deployments.

### Cloudflare R2
1. Create a public bucket (e.g., `gta6-radio-audio`).
2. Enable the *Public Development URL* or attach a custom domain.
3. Upload all 25 `.mp3` files to the bucket root using each station's exact slug (`flash-fm.mp3`, `v-rock.mp3`, etc.).
4. Configure CORS to allow `GET`, `HEAD`, and the `Range` header.

### `VITE_AUDIO_BASE_URL`
Left empty in local development; set in Vercel to the bucket's public URL **without a trailing slash**.

## Vercel (`vercel.json`)

- **Security headers:** `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, strict referrer policy, and disabled camera, microphone, and geolocation permissions.
- **SPA rewrites:** `/(.*)` → `/index.html`.

See also [Getting Started](https://github.com/Fernius07/GTA-VI-Radios/wiki/Getting-Started) and [Station Catalog](https://github.com/Fernius07/GTA-VI-Radios/wiki/Station-Catalog).
