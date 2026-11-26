# Barra del reproductor (`PlayerBar`)

`src/components/PlayerBar.tsx` es el centro de control de audio persistente. Se adapta al viewport.

## Móvil (< md)

Mini-reproductor flotante de una fila sobre la navegación inferior, con degradado derivado del color de acento y `backdrop-blur-xl`:
- Carátula `xs` (`StationArtwork`) y `MarqueeText` con título de pista o nombre de emisora.
- Indicador live (punto verde `animate-pulse`) con artista y emisora.
- Controles compactos: anterior, siguiente y play/pausa/buffering.
- Línea de acento de 2 px abajo que brilla al reproducir.

## Escritorio (>= md)

Rejilla de tres columnas (`max-w-[1800px]`):
1. **Izquierda:** carátula `sm`, insignia live y marquesinas de pista y emisora.
2. **Centro:** aleatorio, anterior, play/pausa, siguiente e indicadores de progreso/directo.
3. **Derecha:** volumen, silencio, alternar efecto FM (`onToggleFmStatic`) y favorito (`onToggleFavorite`).

## Props y volumen

`PlayerBarProps` conecta `App.tsx` y `useRadioPlayer` con la presentación. El volumen efectivo depende del silencio y elige el icono `VolumeX`, `Volume1` o `Volume2`.

## Subcomponentes

- `StationArtwork` — carátulas con presets de tamaño y animación de pulso.
- `MarqueeText` — desplaza el texto desbordado; su prop `watchKey` (ID de emisora, pista/artista, idioma y estado de reproducción) fuerza a remedir y reiniciar el scroll.
- Textos localizados con `UI_TEXT[lang].player` y `UI_TEXT[lang].hero` (ver [Internacionalización](https://github.com/Fernius07/GTA-VI-Radios/wiki/Internacionalizacion)).
