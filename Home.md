# GTA VI Radios — Wiki

**GTA VI Radios** es un simulador web hecho con **React 19 + Vite + Tailwind CSS v4** de 25 emisoras de radio continuas, inspirado en el paisaje sonoro de Grand Theft Auto VI. Ofrece una interfaz estilo Spotify, un modo opcional de sintonizador «Dial» al estilo GTA, reproducción «simulada en directo» que persiste entre sesiones del navegador y soporte bilingüe (español e inglés).

## Índice

**Primeros pasos**
- [Primeros pasos](https://github.com/Fernius07/GTA-VI-Radios/wiki/Primeros-Pasos) — instalación, scripts, TypeScript, variables de entorno y audio local
- [Arranque de la aplicación](https://github.com/Fernius07/GTA-VI-Radios/wiki/Arranque-de-la-Aplicacion) — `index.html`, `main.tsx`, protección en producción

**Motor de radio**
- [Motor de radio](https://github.com/Fernius07/GTA-VI-Radios/wiki/Motor-de-Radio) — sesión, tiempo simulado en directo y listas de pistas
- [Controlador useRadioPlayer](https://github.com/Fernius07/GTA-VI-Radios/wiki/Controlador-useRadioPlayer) — hook de audio, Media Session y efecto FM

**Datos y localización**
- [Catálogo de estaciones](https://github.com/Fernius07/GTA-VI-Radios/wiki/Catalogo-de-Estaciones) — modelo `RadioStation` y `STATIONS`
- [Internacionalización](https://github.com/Fernius07/GTA-VI-Radios/wiki/Internacionalizacion) — español/inglés

**Interfaz de usuario**
- [Estructura y navegación](https://github.com/Fernius07/GTA-VI-Radios/wiki/Estructura-y-Navegacion) — `App.tsx`, Sidebar, MobileNav, filtros y atajos de teclado
- [Vistas de estaciones](https://github.com/Fernius07/GTA-VI-Radios/wiki/Vistas-de-Estaciones) — `HeroBanner` y `StationCard`
- [Vista Dial](https://github.com/Fernius07/GTA-VI-Radios/wiki/Vista-Dial) — rueda de sintonización
- [Barra del reproductor](https://github.com/Fernius07/GTA-VI-Radios/wiki/Barra-del-Reproductor) — `PlayerBar`
- [Componentes compartidos y estilos](https://github.com/Fernius07/GTA-VI-Radios/wiki/Componentes-Compartidos-y-Estilos) — `StationArtwork`, `MarqueeText`, `index.css`

**Build y despliegue**
- [Build y despliegue](https://github.com/Fernius07/GTA-VI-Radios/wiki/Build-y-Despliegue) — Vite, plugins, Cloudflare R2 y Vercel

**Referencia**
- [Glosario](https://github.com/Fernius07/GTA-VI-Radios/wiki/Glosario)

## Arquitectura de un vistazo

`index.html` monta `src/main.tsx`, que renderiza `src/App.tsx`. `App` delega la reproducción y la sesión en el hook `useRadioPlayer`, apoyado en el motor `radioEngine`, y se alimenta de datos estáticos de estaciones (`stations.ts`) y listas de pistas (`tracklists.ts`).

```mermaid
flowchart LR
  A[index.html] --> B[main.tsx] --> C[App.tsx]
  C --> D[useRadioPlayer] --> E[radioEngine]
  C --> F[stations.ts]
  C --> G[tracklists.ts]
```

> Esta wiki se ha generado a partir de la documentación de DeepWiki del repositorio (commit `ab6bed47`). Si el código cambia, conviene revisarla.
