# Vista Dial

`src/components/DialView.tsx` es una rueda horizontal de selección inspirada en el dial de radio de GTA VI. Muestra el catálogo como un array circular con la emisora activa en el centro y las vecinas más pequeñas a los lados.

## Geometría y cálculo circular

Para `n` emisoras, se calcula la distancia angular más corta (`delta`) entre el índice de cada emisora y el de la activa. Si la distancia absoluta supera `n / 2`, se «envuelve» por el borde para que el giro sea continuo en ambos sentidos.

## Posiciones según `absDelta`

| absDelta | Desplazamiento X | Escala | z-index | Opacidad / interacción |
|---|---|---|---|---|
| 0 (centro) | `0px` | 1.0 | 30 | `opacity-100 cursor-pointer` |
| 1 | `±var(--dial-x1)` | 0.72 | 20 | `opacity-70 hover:opacity-95` |
| 2 | `±var(--dial-x2)` | 0.56 | 10 | `opacity-0 md:opacity-45 md:hover:opacity-75` |
| 3+ | `±var(--dial-x3)` | 0.45 | 1–5 | `opacity-0 pointer-events-none` |

## Variables CSS (`.dial-stage`, en `src/index.css`)

| Viewport | `--dial-x1` | `--dial-x2` | `--dial-x3` |
|---|---|---|---|
| Móvil (por defecto) | 148px | 265px | 360px |
| ≥ 640px | 176px | 315px | 430px |
| ≥ 768px | 198px | 350px | 475px |

## Gestos

Deslizamiento táctil: se captura en `handleTouchStart` y se evalúa en `handleTouchEnd`. Cuenta como swipe si `|dx| >= 32` px y `|dx| > |dy|`, para no interferir con el scroll vertical. También hay flechas (`onPrev`, `onNext`).

## Accesibilidad

- `tabIndex`: `0` si `absDelta <= 2`, `-1` en el resto.
- `aria-hidden`: `absDelta > 2`.
- `aria-label`: nombre de la emisora.
- Clic en la central → `onTogglePlay`; clic en una vecina visible → `onSelectStation`.
