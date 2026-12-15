# Build and Deployment

## Vite setup (`vite.config.ts`)

Plugins registered in `defineConfig`: `react()`, `tailwindcss()`, `localAudioPlugin()`, and `productionObfuscatorPlugin()`.

### `localAudioPlugin`

Attaches Connect middleware to both `vite` dev (`configureServer`) and `vite preview` (`configurePreviewServer`) for requests starting with `/audio/`:
- Rejects path traversal (`..`, `/`, `\` in filenames) with `400 Bad request`.
- Sets `Accept-Ranges: bytes`, `Content-Type: audio/mpeg`, and `Cache-Control: public, max-age=3600`.
- Parses `Range: bytes=start-end` headers and streams slices with `fs.createReadStream(filePath, { start, end })` returning `206 Partial Content` (or `416` on invalid byte ranges).

### Chunk splitting and `productionObfuscatorPlugin`

In `rollupOptions.output.manualChunks`, Vite splits React packages (`react-vendor`), remaining `node_modules` (`vendor`), and tracklist data (`tracklists`).

During `vite build` (`apply: 'build'`, `enforce: 'post'`), `productionObfuscatorPlugin` skips `react-vendor` and `vendor` chunks and obfuscates app chunks using `javascript-obfuscator` (hexadecimal identifiers, shuffled/rotated base64 string array, split strings, `disableConsoleOutput: true`). `esbuild` drops `console` calls, `debugger` statements, and legal comments (`sourcemap: false`, `minify: 'esbuild'`).

## Audio hosting with Cloudflare R2

Because the 25 station MP3s total roughly 7.3 GB (~71 MB to ~690 MB per file), `local-audio/` is gitignored and hosted in Cloudflare R2 for production:

1. Create a public R2 bucket and enable its Public Development URL (or attach a custom domain).
2. Upload all 25 MP3 files to the bucket root using each station's `audioFile` slug (`flash-fm.mp3`, `v-rock.mp3`, etc.).
3. Configure an R2 CORS policy so browsers can send byte-range requests and read range headers:

```json
[
  {
    "AllowedOrigins": [
      "https://gta-vi-radios.vercel.app",
      "http://localhost:5173"
    ],
    "AllowedMethods": ["GET", "HEAD"],
    "AllowedHeaders": ["Range"],
    "ExposeHeaders": ["Content-Range", "Content-Length", "Accept-Ranges"],
    "MaxAgeSeconds": 86400
  }
]
```

4. Set `VITE_AUDIO_BASE_URL` in Vercel project environment variables to the public bucket base URL without a trailing slash.

## Vercel configuration (`vercel.json`)

- Security headers applied on `/(.*)`: `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, and `Permissions-Policy: camera=(), microphone=(), geolocation=()`.
- Serves `/.well-known/discord` with `Content-Type: text/plain; charset=utf-8`.
- Rewrites `/(.*)` to `/index.html` for client-side SPA routing.

## GitHub Actions (`.github/workflows/`)

- `ci.yml`: runs on `push` and `pull_request` targeting `main` using Node 22 (`npm ci`, `npm run typecheck`, `npm run build`).
- `osv-scanner.yml`: runs Google's `osv-scanner` reusable workflows on pushes to `main`, pull requests, merge groups, and a weekly cron schedule to check dependencies for known vulnerabilities.
