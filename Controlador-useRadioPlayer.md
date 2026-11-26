# Controlador `useRadioPlayer`

El hook `useRadioPlayer` (`src/hooks/useRadioPlayer.ts`) es el puente de React entre la interfaz y el [Motor de radio](https://github.com/Fernius07/GTA-VI-Radios/wiki/Motor-de-Radio). Expone la interfaz `RadioPlayerController`.

## Responsabilidades

- Gestiona un único `HTMLAudioElement` persistente (`audioRef`).
- Controla la intención de reproducir (`wantPlayRef`), el buffering, la selección de emisora, el volumen/silencio y el reinicio de sesión.
- Sincroniza el audio con la posición simulada: `needsInitialSeekRef` y `applyLiveSeekAndPlay` alinean el stream con la línea de tiempo en directo al cambiar de emisora o empezar a reproducir.

## Contrato `RadioPlayerController`

Da acceso a la sesión (`RadioSessionState`), la emisora activa, la pista actual (`CurrentTrackInfo`), la posición en directo (`livePosition`), métricas de duración y las funciones `selectStation`, `togglePlay`, `nextStation`, `prevStation`, `setVolume`, `toggleMute`, `tuneRandomStation`, etc.

## Media Session y carátula de pantalla de bloqueo

Para pantallas de bloqueo móviles, Apple CarPlay y estéreos Bluetooth, `src/lib/mediaArtwork.ts` genera con un `<canvas>` fuera de pantalla una **imagen PNG opaca de 512×512** (data URL) que combina el degradado de la emisora y su logo (`getStationLockscreenArtwork`). Así se evitan los problemas de dispositivos que rechazan logos `.webp` o transparentes. Se asigna a `navigator.mediaSession.artwork`.

## Efecto de estática FM

`src/lib/fmStatic.ts` sintetiza una breve ráfaga de ruido analógico (`playFmTuningBurst`) al cambiar de emisora o sintonizar por primera vez. Se controla con la preferencia `fmStaticEnabled` de la sesión.

## Aviso de ausencia

Si `awaySeconds` es de 5 segundos o más, la app puede mostrar un aviso indicando que el usuario ha estado fuera.
