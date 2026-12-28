# SUBDERE — División Político Administrativa (límites comunales)

Polígonos de las **comunas de Chile** con sus códigos CUT y los nombres oficiales de región,
provincia y comuna, en GeoParquet, más la tabla de cambios de la DPA desde 1992 y la equivalencia con los códigos de comuna del SII y de la Tesorería. El notebook
`demo.ipynb` compara la foto de **2000-05-08** (13 regiones) con la base **2018-09-06**
(16 regiones) y explica cada diferencia con la ley que la produjo.

## Notas sobre los datos

**Ruta S3:**
```
s3://do-datopia/categoria=geografia-social/pais=cl/fuente=subdere/
├── tipo=division-territorial/version=v1/
│   ├── snapshot_date=YYYY-MM-DD/part-<run_id>-00000.parquet   ← una foto por fecha (342–346 comunas)
│   └── manifest.json                                         ← partes vigentes, filas y bytes por foto
├── tipo=division-territorial-cambios/version=v1/
│   ├── part-<run_id>-00000.parquet                           ← tabla de cambios (plana)
│   └── manifest.json
└── tipo=division-territorial-codigos/version=v1/
    ├── snapshot_date=YYYY-MM-DD/part-<run_id>-00000.parquet ← códigos SII y Tesorería (347 filas por foto)
    └── manifest.json
```

**Fotos.** La base es `snapshot_date=2018-09-06` (edición DPA 2023 de geoportal.cl; su último
cambio es la creación de Ñuble). Las fotos `2000-05-08`, `2001-05-26`, `2004-03-13`, `2004-04-22`,
`2004-07-21`, `2007-10-02`, `2007-10-08` y `2010-03-11` se reconstruyen desde la base revirtiendo los
cambios de la tabla `division-territorial-cambios`. La foto de una fecha ya incluye los cambios
vigentes ese día.

**Leer desde el manifiesto.** El nombre de cada parte lleva el id de la ejecución que la escribió.
Para leer siempre la publicación vigente, tomar las rutas de `manifest.json` (campo `parts[].file`);
con un glob, usar `snapshot_date=*/part-*.parquet` y no el prefijo completo (ahí también está
`manifest.json`).

**GeoParquet 2.0.** Los archivos de esta tabla declaran GeoParquet 2.0 (verificado el 2026-12-03 en las nueve
fotos; se comprueba con `parquet_kv_metadata`, clave `geo`): la geometría usa el tipo `GEOMETRY` nativo de Parquet. La leen DuckDB ≥1.4
(con `spatial`), GeoPandas ≥1.1, pyarrow ≥20 y GDAL ≥3.11. **Polars todavía no** (falla al abrir el
archivo aunque no se pida la geometría), y DuckDB <1.4 con `spatial` cargado da error.

**Peso.** Cada foto pesa ~90 MB, casi todo en `geometry` (polígonos de alta resolución). Las
consultas sobre atributos (`cut_*`, `nom_*`, `superficie`, `bbox_*`) no leen la geometría. Para
mapas nacionales conviene simplificar en DuckDB (`ST_Simplify(geometry, 0.003)`) antes de pasar a
GeoPandas.

**Códigos y nombres.** `cut_reg` (2 dígitos), `cut_prov` (3) y `cut_com` (5) son texto con ceros a
la izquierda. Los nombres son los oficiales, con tildes, iguales en todas las fotos: parten de la
tabla del Decreto 1.115 de 2018 y, donde las leyes escriben otro nombre, usan el de la ley
(`Ránquil`, `Paihuano`, `Región del Libertador General Bernardo O'Higgins`; abreviatura `AyP`). La tabla de cambios, en cambio, escribe los nombres tal como la ley (con erratas, p. ej.
`Hulapén`): para mostrar nombres, unir por código con una foto.

**Cambios de código.** Al crear una región, sus comunas cambian de código (Valdivia `10501` →
`14101`). Comparar fotos por `cut_com` sin la tabla de cambios confunde estos traslados con comunas
nuevas; el notebook arma el puente de códigos 2000 → 2018 con los `traslado` de la tabla.

**Superficie.** `superficie` (km²) es la cifra oficial de la fuente; `area_m2` se calcula sobre la
geometría publicada y no coincide exactamente. En DuckDB, para reproyectar:
`ST_Transform(geometry, 'EPSG:4326', 'EPSG:32719', always_xy := true)` (sin `always_xy` los ejes
quedan invertidos).

**Antártica Chilena** (`12202`) está en todas las fotos sin geometría ni superficie.

**Versión única.** `division-territorial` se publica solo como `v1`: la antigua `v2` (GeoParquet 2.0) se
fusionó en ella y el catálogo público solo declara `v1`. Cualquier ruta con `version=v2` o columnas antiguas
(`cod_comuna`, `nombre_comuna`…) está desactualizada.

**Relación con otras tablas.** Las columnas de código llevan el mismo nombre en todo el lakehouse: `cut_com`
del censo (INE), de `establecimientos-salud` (DEIS) y de `division-territorial-censal` apuntan al `cut_com` de
`division-territorial` (unir siempre por `cut_com` **y** `snapshot_date` cuando importa la vigencia).

**Códigos del SII y de la Tesorería.** `division-territorial-codigos` (sección 10 del notebook) traduce los códigos de comuna del
SII (`cut_com_conara_sii`, 5 dígitos) y de la Tesorería (`cut_com_tesoreria`, 3 dígitos) al CUT (`cut_com`); `nom_com_conara_sii` es el
nombre como lo escribe el SII. Hay una copia por foto de la DPA, en la partición `snapshot_date` (`2010-03-11` y `2018-09-06`):
solo cambian los CUT de las 21 comunas de Ñuble. Filtrar o unir siempre por esa fecha.

> **Advertencia: Santiago se repite.** El SII divide la comuna de Santiago en tres códigos (`13101`, `13134` Santiago Oeste y `13135`
> Santiago Sur), todos con `cut_com` `13101`. Unir por `cut_com` con `division-territorial` repite tres veces la comuna y su polígono, y
> triplica sus sumas, conteos y áreas. Para una fila por comuna, excluir `13134` y `13135`; si los datos vienen por código
> del SII, agregarlos antes por `cut_com` (excluirlos perdería datos).

Licencia de los datos: CC BY-NC-SA 4.0 (`division-territorial-codigos` no declara licencia propia: rige la del catálogo por defecto).
