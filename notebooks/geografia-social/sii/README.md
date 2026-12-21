# SII — Catastro de bienes raíces

El **catastro de bienes raíces del Servicio de Impuestos Internos (SII)**: los predios (polígonos), la ubicación de cada
rol (puntos), las áreas homogéneas con su valor unitario de suelo y el **registro oficial semestral de roles** (avalúo
fiscal, destino, contribuciones) desde 2018, en GeoParquet 1.1 y Parquet. El notebook `demo.ipynb` recorre las cinco
tablas: cómo se unen, una comuna en el mapa (Isla de Pascua), el avalúo por destino, comuna y región, la evolución de un rol
y de varias comunas entre semestres, y el valor unitario de las áreas homogéneas de La Florida en sus dos versiones.

## Notas sobre los datos

**Ruta S3:**
```
s3://do-datopia/categoria=geografia-social/pais=cl/fuente=sii/
├── tipo=predios/version=v1/             snapshot_date=YYYY-MM-DD/part-<run_id>-NNNNN.parquet   (MultiPolígono)
├── tipo=roles-puntos/version=v1/        snapshot_date=YYYY-MM-DD/part-<run_id>-NNNNN.parquet   (Punto)
├── tipo=areas-homogeneas/version=v1/    sni=2022 | sni=2025_SNE/part-<run_id>-NNNNN.parquet    (MultiPolígono)
├── tipo=roles-historicos/version=v1/    snapshot_date=YYYY-MM-DD/part-<run_id>-NNNNN.parquet   (Parquet, sin geometría)
└── tipo=comunas-sii/version=v1/         part-<run_id>-00000.parquet                            (estática)
```
Cada tabla tiene su `manifest.json` con las partes vigentes, filas y bytes: leer las rutas desde ahí.

**Semestres.** `snapshot_date` es la **fecha de vigencia del semestre** (`2026_2` es `2026-07-01`), no la de publicación.
`predios` y `roles-puntos` publican el semestre vigente (se publica solo cuando las 347 comunas están en él);
`roles-historicos` tiene los 18 semestres desde `2018-01-01`. **Filtrar siempre por `snapshot_date`.**

**Particiones solo en la ruta.** `snapshot_date` y `sni` no son columnas de los archivos: para tenerlas hay que leer con
`hive_partitioning=true`. `areas-homogeneas` se parte por `sni` (versión del sistema de áreas: `2022` y `2025_SNE`), no por fecha.

**El código de comuna del SII no es el CUT.** `comuna_sii` es la numeración del SII (Isla de Pascua `05101`, La Florida `15128`);
`cut_com` es el CUT de SUBDERE (`05201`, `13110`). Tres sectores del SII (`13101`, `13134`, `13135`) comparten el CUT `13101`, así que
**`cut_com` nunca identifica un rol**. La tabla estática `comunas-sii` trae la equivalencia por cada foto de `division-territorial`
(`dpa_snapshot_date`; 2010-03-11 para 2018 y 2018-09-06 desde 2019), con el nombre oficial (`nom_com`).

**Llave del rol.** `(comuna_sii, manzana, predio, snapshot_date)`: identifica una fila en `roles-historicos`; en `predios` y
`roles-puntos` el rol **no es único** (varios polígonos o puntos por rol). Algunos predios tienen `geometry` nula (con `bbox_*` nulos).

**Comunas y SUBDERE.** `cut_com` + `dpa_snapshot_date` (texto ISO) apuntan a `division-territorial` (`cut_com`, `snapshot_date`); al unir
con `snapshot_date` leído como `DATE` hay que castear a texto.

**Medidas.** `area_ea_m2` y `perimeter_geod_m` (igual área y geodésico) son las de referencia; `area_m2` y `perimeter_m` se miden en la zona UTM
de cada elemento y coinciden dentro de ~0,2 %. Los archivos van ordenados por comuna y por curva de Hilbert dentro de ella, en bloques de
75 000 filas: filtrar por `comuna_sii` o por caja (`bbox_*`, `lon`/`lat`) salta bloques enteros.

**Destinos.** `cod_destino` es una letra (`H` habitacional, `C` comercio, `A` agrícola…); `K` aparece en los datos y no está en la tabla del SII.

## Licencia

Código del notebook: [MIT](../../../LICENSE). La licencia de los datos es la que declara el catálogo público de Datopia
(`_meta/datamodel.json`). Fuente: Servicio de Impuestos Internos (SII), Chile.
