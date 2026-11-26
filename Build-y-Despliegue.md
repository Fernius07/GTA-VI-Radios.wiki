# Build, alojamiento de audio y despliegue

## `vite.config.ts`

Plugins: `react()`, `tailwindcss()`, `localAudioPlugin()` y `productionObfuscatorPlugin()`.

### `localAudioPlugin`
Middleware de desarrollo/preview que atiende `/audio/*` desde `./local-audio`, valida contra *path traversal*, lee estadísticas del archivo, interpreta la cabecera `Range` y envía el rango con `fs.createReadStream` (respuestas `206 Partial Content`). Permite saltar a cualquier punto de MP3 enormes sin meter los 7,3 GB en `public/`.

### `productionObfuscatorPlugin`
En el hook `generateBundle` (`enforce: 'post'`) ofusca los chunks JS con `javascript-obfuscator`: identificadores hexadecimales, rotación y barajado del array de cadenas, codificación base64, división de cadenas y salida de consola desactivada.

### Resto de configuración

| Bloque | Ajuste | Valor |
|---|---|---|
| `esbuild` | `drop` | `['console', 'debugger']` |
| `esbuild` | `legalComments` | `'none'` |
| `build` | `sourcemap` | `false` |
| `build` | `minify` | `'esbuild'` |
| `server` | `port` | `5173` |

## Alojamiento del audio

Los 25 MP3 pesan unos 7,3 GB (de 71 MB a 690 MB cada uno), así que están en `.gitignore` (GitHub limita a 100 MB por archivo) y no van en el despliegue estático.

### Cloudflare R2
1. Crear un bucket público (por ejemplo `gta6-radio-audio`).
2. Activar la *Public Development URL* o un dominio propio.
3. Subir los 25 `.mp3` a la raíz con el nombre exacto de su slug (`flash-fm.mp3`, `v-rock.mp3`…).
4. Configurar CORS para permitir `GET`, `HEAD` y la cabecera `Range`.

### `VITE_AUDIO_BASE_URL`
Vacía en local; en Vercel se fija a la URL pública del bucket **sin barra final**.

## Vercel (`vercel.json`)

- **Cabeceras de seguridad:** `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, política de referrer restrictiva y desactivación de cámara, micrófono y geolocalización.
- **Rewrites SPA:** `/(.*)` → `/index.html`.

Ver también [Primeros pasos](https://github.com/Fernius07/GTA-VI-Radios/wiki/Primeros-Pasos) y [Catálogo de estaciones](https://github.com/Fernius07/GTA-VI-Radios/wiki/Catalogo-de-Estaciones).
