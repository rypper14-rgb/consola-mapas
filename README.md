# Mapas sin internet de la consola de tonos

Paquetes por región que descarga la consola (Radio → Mapa). Cada mes se publica una release `mapas-AAAA-MM`; la consola lee siempre
`https://github.com/rypper14-rgb/consola-mapas/releases/latest/download/indice.json`.

| Archivo | Contenido |
|---|---|
| `mapa-<region>-<AAAA-MM>.zip` | Fondo del mapa (mbtiles), grafo de rutas, y por comuna: calles, números, lugares, cuarteles y grifos (comuna + 1 km) |
| `motor-rutas-<version>.zip` | Java 21 portátil y GraphHopper (una sola vez) |
| `indice.json` | Archivos disponibles, tamaño, sha256 y versión mínima de la consola |
| `regiones_chile.json` | Todas las regiones y comunas |

## Licencias

- Datos: © colaboradores de OpenStreetMap, [ODbL 1.0](https://www.openstreetmap.org/copyright).
- Fondo: esquema [OpenMapTiles](https://openmaptiles.org), © OpenMapTiles.
- Rutas: [GraphHopper](https://www.graphhopper.com) (Apache 2.0). Java: [Eclipse Temurin](https://adoptium.net).
