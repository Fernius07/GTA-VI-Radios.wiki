# Componentes compartidos y estilos

## `StationArtwork`

Renderiza la carátula de forma uniforme, con seis tamaños y modo `full-bleed`.

| Preset | Contexto | Clases |
|---|---|---|
| `xs` | Lista compacta / mini-reproductor | `w-11 h-11 rounded-md p-1.5` |
| `sm` | Barra lateral / vista compacta | `w-14 h-14 rounded-lg p-2` |
| `mobileHero` | Banner móvil | `w-20 h-20 rounded-xl p-2.5` |
| `md` | Tarjeta de la cuadrícula | `w-full aspect-square rounded-xl p-3.5 sm:p-5` |
| `lg` | Vista destacada / hero | `w-44 h-44 sm:w-52 sm:h-52 rounded-2xl p-6` |
| `xl` | Vista de detalle | `w-64 h-64 lg:w-[312px] lg:h-[312px] rounded-2xl p-8` |

Con `station.fullBleed`, se quita el relleno y la imagen usa `object-cover`; si no, se superpone un degradado radial diagonal para simular un estuche de CD/vinilo. En tamaños `xs` y `sm` activos aparece un ecualizador animado.

## `MarqueeText`

Mide el desbordamiento (`scrollWidth` vs `clientWidth`; hay desbordamiento si la diferencia supera 2 px), re-mide al cambiar `watchKey` y con un `ResizeObserver`, y anima el desplazamiento si hace falta. Duración, acotada entre 7 y 24 s:

`duración = max(7, min(24, overflowPx / 35 × 2 + 4.5))`

Usa las variables CSS `--marquee-distance` y `--marquee-duration` y la máscara `.marquee-fade`.

## Hoja de estilos global (`src/index.css`)

- Tailwind CSS v4 (`@import "tailwindcss";`).
- `color-scheme: dark`, fondo `#09090b`, texto `#fafafa`, sin desbordamiento horizontal ni resaltado táctil.
- Scrollbars minimalistas y utilidad `.no-scrollbar`.
- **Ecualizador:** `@keyframes eq-bounce` (escala vertical 0.25–1), clase `.eq-bar` y variantes `.eq-bar-1` (0 s / 0.72 s), `.eq-bar-2` (0.2 s / 0.58 s), `.eq-bar-3` (0.35 s / 0.82 s).
- **Slider** `.spotify-slider`: pista de 4 px redondeada y pulgar blanco de 12 px con sombra y escala al pasar el ratón.
- **Dial:** variables de `.dial-stage` (ver [Vista Dial](https://github.com/Fernius07/GTA-VI-Radios/wiki/Vista-Dial)).
