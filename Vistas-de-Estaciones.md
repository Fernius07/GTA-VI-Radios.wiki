# Vistas de exploración de emisoras

## `HeroBanner`

Destaca la emisora seleccionada: metadatos, pista actual, carátula, etiquetas y controles de transporte.

**Props principales:** `station`, `currentTrack` (o `null` en tertulias), `isPlaying`, `isBuffering`, `isFavorite`, `isFirstVisit`, `lang`, `onTogglePlay`, `onToggleFavorite`, `onRandomStation`.

**Estilo:** el fondo se calcula con el `accentColor` de la emisora más un aura radial.

**Layout responsive:**
- `< md`: tarjeta compacta apilada (carátula `mobileHero`, píldora «live» con pulso, rótulo de pista en marquesina).
- `>= md`: diseño horizontal con carátula `xl`, datos del presentador, géneros y controles ampliados.

## `StationCard`

Tarjeta de la cuadrícula. La raíz funciona como botón accesible mediante roles ARIA y manejadores de teclado.

Indicadores superpuestos:
- **Píldora live** cuando `isActive` (punto verde pulsante al reproducir, gris si solo está sintonizada).
- **Botón de favorito:** siempre visible si es favorita; si no, aparece al pasar el ratón.
- **Botón de play flotante** estilo Spotify: aparece al pasar el ratón o si la tarjeta está activa.

Los datos provienen de `App.tsx` (ver [Estructura y navegación](https://github.com/Fernius07/GTA-VI-Radios/wiki/Estructura-y-Navegacion)).
