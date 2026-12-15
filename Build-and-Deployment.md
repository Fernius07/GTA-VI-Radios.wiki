# Build and Deployment

## Vite setup (`vite.config.ts`)

Plugins registered in `defineConfig`: `react()`, `tailwindcss()`, `localAudioPlugin()`, and `productionObfuscatorPlugin()`.

### `localAudioPlugin`

Attaches Connect middleware to both `vite` dev (`configureServer`) and `vite preview` (`configurePreviewServer`) for requests starting with `/audio/`:
- Rejects path traversal (`..`, `/`, `\` inside the filename) with `400 Bad request`.
- Sets `Accept-Ranges: bytes`, `Content-Type: audio/mpeg`, and `Cache-Control: public, max-age=3600`.
- Parses `Range: bytes=start-end` headers and streams slices with `fs.createReadStream(filePath, { start, end })` returning `206 Partial Content` (or `416` on invalid ranges).

### `productionObfuscatorPlugin` and Rollup chunks

In `rollupOptions.output.manualChunks`, Vite splits third-party React (`react-vendor`), other `node_modules` (`vendor`), and tracklist data (`tracklists`).

During `vite build` (`apply: 'build'`, `enforce: 'post'`), `productionObfuscatorPlugin` skips `react-vendor` and `vendor` chunks and obfuscates app JS chunks with `javascript-obfuscator` (hexadecimal identifiers, shuffled/rotated base64 string array, split strings, `disableConsoleOutput: true`). `esbuild` also strips `console`, `debugger`, and legal comments (`sourcemap: false`, `minify: 'esbuild'`).

## Audio hosting with Cloudflare R2

Because the 25 station MP3s total ~7.3 GB (between ~71 MB and ~690 MB per file), `local-audio/` is gitignored and stored in Cloudflare R2 for production:

1. Create a public R2 bucket and enable its Public Development URL (or custom domain).
2. Upload the 25 MP3 files to the bucket root named by each station's `audioFile` slug (`upload-to-r2.ps1` in the repo root automates uploading from `local-audio/`).
3. Configure R2 CORS to permit `GET`, `HEAD`, and the `Range` request header (and expose `Content-Range` / `Content-Length` / `Accept-Ranges`).
4. Set `VITE_AUDIO_BASE_URL` in Vercel environment variables to the public bucket base URL without a trailing slash.

## Vercel configuration (`vercel.json`)

- Adds security headers on `/(.*)`: `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, and `Permissions-Policy: camera=(), microphone=(), geolocation=()`.
- Serves `/.well-known/discord` with `Content-Type: text/plain; charset=utf-8`.
- Rewrites all routes (`/(.*)`) to `/index.html` for SPA routing.
