# OpenStreetMap — Puntos de interés de Chile

Puntos de interés (POI) de Chile en **OpenStreetMap**, como fotos fechadas del extracto de Chile de
Geofabrik, en GeoParquet 1.1 (puntos), más la tabla de cambios entre fotos consecutivas. El notebook
`demo.ipynb` lee una foto con poda espacial, cuenta puntos por clase y por comuna (con los nombres de
`division-territorial` de SUBDERE), sigue la evolución desde 2014, recorre la tabla de cambios y dibuja los
nuevos puntos de salud de una comuna.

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
`dpa_snapshot_date = snapshot_date` de `division-territorial`.

**Cambios.** `puntos-interes-cambios` guarda la diferencia neta entre dos fotos (`alta`, `baja`,
`modificacion`, con `motivo`, `tags_diff` y una marca heurística de re-mapeo). Los intervalos no son
uniformes: normalizar por `dias_entre_snapshots`.

**Lo mapeado, no lo existente.** Los conteos reflejan la actividad de la comunidad de OSM (campañas de
mapeo, re-etiquetados masivos), no solo cambios en el territorio.

## Licencia

Contiene información de OpenStreetMap. **© OpenStreetMap contributors, ODbL 1.0,
https://www.openstreetmap.org/copyright**. Los datos de OSM no se fusionan con otros datasets del
catálogo: los cruces se hacen en notebooks, y todo resultado derivado debe llevar este aviso (y, si se
publica como base de datos, la misma licencia).
