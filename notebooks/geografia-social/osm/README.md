# OpenStreetMap — Chile

**OpenStreetMap** de Chile como fotos fechadas del extracto de Chile de Geofabrik, en GeoParquet 1.1, más la
tabla de cambios entre fotos consecutivas de cada capa. Cuatro notebooks, todos con la misma estructura (poda
espacial, resumen por comuna con los nombres de `division-territorial` de SUBDERE, evolución desde 2014, tablas de
cambios y mapas):

| Notebook | Capas (`tipo=`) | Categoría en S3 |
|---|---|---|
| `demo.ipynb` | Puntos de interés (`puntos-interes`) | `geografia-social` |
| `edificios-direcciones.ipynb` | Edificios y direcciones (`edificios`, `direcciones`) | `geografia-social` |
| `infraestructura.ipynb` | Calles y ferrocarriles (`red-vial`, `red-ferroviaria`); red eléctrica y elementos puntuales (`red-electrica`, `elementos-puntuales`) | `transporte` y `geografia-social` |
| `territorio-natural.ipynb` | Uso de suelo, cobertura natural, áreas protegidas y cursos de agua (`uso-suelo`, `cobertura-natural`, `areas-protegidas`, `cursos-agua`) | `medio-fisico` |

Cada capa tiene su tabla `<tipo>-cambios`. Las rutas de abajo son las de los puntos de interés; las demás capas
siguen el mismo patrón con su `tipo=` y su categoría.

## Notas sobre los datos

**Ruta S3:**
```
s3://do-datopia/categoria=geografia-social/pais=cl/fuente=osm/
├── tipo=puntos-interes/version=v1/
│   ├── snapshot_date=YYYY-MM-DD/part-<run_id>-00000.parquet   ← una foto completa por fecha
│   └── manifest.json                                         ← partes vigentes, filas y conteos por foto
└── tipo=puntos-interes-cambios/version=v1/
    ├── snapshot_date=YYYY-MM-DD/part-<run_id>-00000.parquet   ← cambios entre la foto anterior y esta
    └── manifest.json
```

**Fotos.** Anuales (1 de enero) desde 2014-01-01 hasta 2026-01-01 y mensuales desde 2026-09-01
(actualización mensual). Cada foto es el estado completo del mapa en esa fecha: **filtrar siempre por
`snapshot_date`** y no sumar fotos. Leer las rutas desde `manifest.json` (`parts[].file`), o un glob
`snapshot_date=<fecha>/*.parquet` por fecha.

**Qué es un punto de interés.** Nodos, vías cerradas y multipolígonos con alguna de las claves `amenity`,
`shop`, `emergency`, `public_transport`, `tourism`, `leisure`, `healthcare`, `office`, `historic`, `craft`,
`place` o `man_made` (cualquier valor), algunos valores de `natural`, `highway=bus_stop` y algunos de
`railway` y `aeroway`. Las áreas se publican como un punto interior, con su área original en `area_origen_m2`.
`clave_principal` es la primera de esas claves presente (en un orden fijo); todas las etiquetas están en
`tags` (JSON: `tags->>'opening_hours'` en DuckDB).

**Comunas.** `cut_reg`, `cut_prov` y `cut_com` (texto con ceros) son los de la foto de `division-territorial`
vigente en cada fecha (`dpa_snapshot_date`). Para traer nombres, unir por `cut_com` **y**
`dpa_snapshot_date = snapshot_date` de `division-territorial`. Las tablas de cambios traen las mismas columnas
(`cut_com` y `dpa_snapshot_date`) y se unen igual.

**Medidas.** En líneas y polígonos, `length_m`, `area_m2` y `perimeter_m` se miden por elemento en su zona UTM (desde el
2026-12-09; antes, una sola zona para todo el país, con sesgo de 1,4 a 9 %) y coinciden dentro de unos 0,2 % con las
medidas geodésicas y de igual área (`length_geod_m`, `perimeter_geod_m`, `area_ea_m2`), que son las de referencia.

**Cambios.** `puntos-interes-cambios` guarda la diferencia neta entre dos fotos (`alta`, `baja`,
`modificacion`, con `motivo`, `tags_diff` y una marca heurística de re-mapeo en los puntos de interés; las demás capas no traen `motivo`, sino banderas de qué cambió). Los intervalos no son
uniformes: normalizar por `dias_entre_snapshots`.

**Lo mapeado, no lo existente.** Los conteos reflejan la actividad de la comunidad de OSM (campañas de
mapeo, re-etiquetados masivos), no solo cambios en el territorio.

## Licencia

Contiene información de OpenStreetMap. **© OpenStreetMap contributors, ODbL 1.0,
https://www.openstreetmap.org/copyright**. Los datos de OSM no se fusionan con otros datasets del
catálogo: los cruces se hacen en notebooks, y todo resultado derivado debe llevar este aviso (y, si se
publica como base de datos, la misma licencia).
