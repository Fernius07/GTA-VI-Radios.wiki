# Estructura de la app, navegación y filtros

`src/App.tsx` es el componente raíz: conecta las entradas del usuario (pestañas, búsqueda, géneros, atajos) con el motor de reproducción (`useRadioPlayer`).

## Estado y composición

`App` gestiona el idioma (`lang`), la pestaña activa (`activeTab`: `'home' | 'favorites' | 'dial'`), el género (`selectedGenre`) y la búsqueda (`searchQuery`). Compone `Sidebar`, los paneles principales (`HeroBanner`, cuadrícula de `StationCard`, `DialView`) y, abajo, `PlayerBar` y `MobileNav`.

## Navegación

Ambos componentes comparten el tipo `SidebarTab`:

- **`Sidebar`** — barra lateral fija en escritorio (cajón deslizante en móvil cuando `mobileOpen` es true). Incluye logo, botones con insignias (por ejemplo, nº de favoritas) y una biblioteca de emisoras con scroll al estilo Spotify.
- **`MobileNav`** — barra inferior fija para pantallas menores que `md`, con iconos e insignias.

## Búsqueda y filtrado

`filteredStations` se calcula con `useMemo` en tres pasos:

1. **Pestaña:** en `'favorites'` se descartan las emisoras que no están en `player.session.favorites`.
2. **Género:** si `selectedGenre` no es `'Todas'`, solo se mantienen las de esa categoría.
3. **Búsqueda:** si hay texto, se busca como subcadena en nombre, descripción, eslogan, presentadores, género, frecuencia y etiquetas de estilo (en el idioma activo).

## Atajos de teclado

Un único listener `keydown` en `window` (ignora `INPUT`, `TEXTAREA` y elementos editables):

| Tecla | Acción |
|---|---|
| `Espacio` | Reproducir / pausar |
| `→` | Siguiente emisora |
| `←` | Emisora anterior |
| `M` | Silenciar / activar sonido |
| `R` | Sintonizar emisora aleatoria |
