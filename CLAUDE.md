# CLAUDE.md

Guía para Claude Code al trabajar en este repositorio.

## Qué es este repositorio

Notebooks públicos de acceso a datos del **DO Datopia Lakehouse** — lakehouse de producción en AWS
operado por Data Observatory (Chile). Dirigido a analistas de datos, no a ingenieros de
infraestructura.

**Idioma obligatorio: español** — toda documentación, comentarios de código, mensajes al usuario,
texto en celdas markdown y nombres de variables descriptivas deben estar en español. Sin excepciones.
El código técnico (nombres de funciones de librerías, parámetros de API, SQL, etc.) permanece en
inglés porque es la convención de cada herramienta.

---

## Estructura del repositorio

```
do-datopia-notebooks/
├── CLAUDE.md
├── README.md
├── config.example.json
├── index.json                  ← catálogo para el sitio (generado)
├── snippets.json               ← snippets para el sitio, todos los idiomas (generado)
├── notebooks/
│   ├── transporte/
│   │   └── dtpm/               ← todo el transporte público RM: una carpeta, dos notebooks
│   │       ├── demo.ipynb      ← horarios y recorridos GTFS (el que apunta index.json en `path`)
│   │       └── posiciones.ipynb ← posiciones GPS de RED Movilidad (listado en `notebooks` de index.json)
│   ├── medio-fisico/
│   │   └── sinca/
│   ├── salud/
│   │   ├── deis-rem/
│   │   ├── deis-egresos-hospitalarios/
│   │   ├── deis-defunciones/
│   │   ├── deis-defunciones-fetales/
│   │   ├── deis-nacimientos/
        └── deis-atenciones-urgencia/
│   ├── sociologia/
│   │   └── ine/
│   ├── geografia-social/
│   │   ├── subdere/
│   │   ├── osm/                ← OpenStreetMap de Chile (ODbL): cuatro notebooks (POI, edificios, infraestructura, territorio natural)
│   │   └── sii/                ← catastro del SII: predios, puntos de rol, áreas homogéneas, registro de roles
│   ├── interoperabilidad/        ← demo que une 4 fuentes (sin datos propios)
│   │   ├── aire-salud/
│   │   └── grafo/                ← notebook del grafo de datasets (el grafo y su generador viven en datopia-docs)
│   └── <categoria>/            ← nuevas categorías se agregan aquí
│       └── <fuente>/
│           └── demo.ipynb
├── snippets/                   ← fuente de los snippets (un archivo por herramienta)
├── scripts/
└── docs/
```

Guía para agentes: ver `AGENTS.md` (y `<dir>/AGENTS.md` donde exista).

Cada dataset vive en `notebooks/<categoria>/<fuente>/`. Al agregar un nuevo dataset:
1. Crear la carpeta `notebooks/<categoria>/<fuente>/`.
2. Copiar la estructura de `notebooks/transporte/dtpm/posiciones.ipynb` como plantilla.
3. Actualizar `README.md` raíz con el nuevo badge "Open in Colab".
4. Registrar el dataset en la sección **Datasets disponibles** de este archivo.
5. Crear `meta.json` junto al notebook (copiar uno existente) y correr
   `python scripts/build_index.py`; commitear `index.json` junto con el resto.
6. Opcional, si el texto de `coverage` usa cifras reales: agregar una función en
   `scripts/compute_stats.py` y correr `python scripts/compute_stats.py <fuente>`.
7. **Grafo de datasets**: ya no se hace en este repositorio. El grafo, su generador y `relaciones-objetivo.json` viven
   en `datopia-docs` (`scripts/grafo/`, sección "Grafo de datasets" de su `CLAUDE.md`) desde el 2026-12-08; ahí, después
   de que el dataset esté en el modelo público, se quita de `relaciones-objetivo.json` lo que el modelo ya declara y se
   agregan las relaciones que faltan y, si hay un notebook real que une datasets, una entrada en `ejemplos`.
8. **Documentación pública** (repo `datopia-docs`, rama `main`): una página del dataset en `es` y en `en`
   (`src/content/docs/<idioma>/datasets/<fuente>.md`, mismo nombre de archivo en ambos), registrarla en la pestaña
   *Datasets* de `astro.config.mjs` (grupo *Familias de datos*), sumar la fila en `datasets/index.md`, el notebook en
   `notebooks/index`, una entrada en `recursos/novedades` y el dataset en las páginas que listan datasets a mano. Si la
   licencia no es la habitual, el aviso de atribución va en la página del dataset (como en `datasets/osm.md`); las
   páginas `legal/` son de sus responsables y no se tocan. Reutilizar los hechos verificados de esta guía, sin copiar
   cifras que ya da el catálogo. `npm run build` debe pasar antes de commitear; después de subir a `main` hay que
   correr a mano el workflow `Deploy` de ese repo para que el sitio cambie (detalle en el `CLAUDE.md` de ese repo).
9. Verificar antes de commitear: `python scripts/build_index.py --check`, `python scripts/build_snippets.py --check` y
    `python scripts/check_moved.py`; y correr el notebook completo.

### Enlaces antiguos (notebooks que se movieron)

GitHub no redirige archivos movidos. Los notebooks vivían en `<categoria>/<fuente>/` y ahora están en
`notebooks/<categoria>/<fuente>/` (la categoría no cambia: carpeta, S3 y OCDE usan el mismo nombre).
Los `demo.ipynb` mínimos que quedaban en las rutas antiguas se eliminaron el 2026-11-13: los enlaces
antiguos `<categoria>/<fuente>/demo.ipynb` (y sus badges de Colab) ya no funcionan; usar siempre la ruta
`notebooks/<categoria>/<fuente>/demo.ipynb`. **No** crear carpetas nuevas fuera de `notebooks/`.
`scripts/check_moved.py` (CI) sigue como guarda: falla si aparece un `*/*/demo.ipynb` fuera de `notebooks/`
(sin stub vigente no hay nada más que verificar, y con cero stubs pasa).

### Snippets de conexión

`snippets/` tiene el código (un archivo por herramienta y escenario). `snippets.json` (todos los
idiomas en un solo archivo) lo consume el sitio y sale de `python scripts/build_snippets.py` (CI corre
`--check`). Nunca editarlo a mano; ver `snippets/README.md`.

### Índice y cifras generadas

- `index.json` (raíz) lo lee el sitio web. **Nunca editarlo a mano**: sale de `meta.json` +
  `stats.json` vía `scripts/build_index.py` (solo biblioteca estándar, sin red). CI corre
  `--check` en cada PR y push a `main`.
- `meta.json` (`format`, `es`, `en`) es la fuente de los textos. `id` y `path` los deriva el script
  del nombre de carpeta (`path` siempre apunta a `demo.ipynb`). Opcional: `notebooks` (lista de
  `{"file", "es": {"name"}, "en": {"name"}}`, cada `file` debe existir en la carpeta) para carpetas con más de un
  notebook (hoy solo `dtpm`); el script lo emite tal cual como campo extra `notebooks` de la entrada (con `path`
  de cada uno), sin cambiar los campos existentes.
- Cifras que cambian (estaciones, años, fechas) **no se escriben a mano**: `coverage` puede llevar
  campos `{entre_llaves}` que se rellenan desde `stats.json`, y `coverage_fallback` (obligatorio si
  hay campos) con texto aproximado ("+200 estaciones") que se usa si falta el `stats.json`.
- `stats.json` lo genera `scripts/compute_stats.py` con consultas baratas (listados S3, footers de
  Parquet, tablas chicas; **nunca** tablas de hechos). Credenciales: `config.json` o
  `DATOPIA_EMAIL`/`DATOPIA_PASSWORD`. Correrlo a mano cuando se quiera refrescar y commitear
  `stats.json` + `index.json`.
- En notebooks y READMEs, evitar cifras exactas que envejecen ("212 estaciones"): usar redondeos
  estables ("más de 200") o cifras con fecha.

---

## Autenticación (igual para todos los datasets)

```
POST /auth/login          → { access_token, id_token, refresh_token }
POST /auth/session/s3     → { access_key_id, secret_access_key, session_token,
                               bucket, region, expires_at, hints }
```

Credenciales STS temporales (1 h por defecto). Renovar 5 min antes de expirar
(`hints.refresh_before_seconds = 300`).

URL de la API (base; los endpoints se agregan a esta URL): `https://api.datopia.dataobservatory.net/api`
Región AWS: `us-west-2`
Bucket S3: `do-datopia`

---

## Patrón DuckDB estándar

```python
import duckdb, requests

token = requests.post(f"{API_URL}/auth/login",
    json={"email": EMAIL, "password": PASSWORD}).json()["id_token"]

creds = requests.post(f"{API_URL}/auth/session/s3",
    headers={"Authorization": f"Bearer {token}"}).json()

con = duckdb.connect()
con.execute(f"""
    CREATE OR REPLACE SECRET s3 (
        TYPE S3,
        KEY_ID        '{creds["access_key_id"]}',
        SECRET        '{creds["secret_access_key"]}',
        SESSION_TOKEN '{creds["session_token"]}',
        REGION        '{creds["region"]}'
    )
""")
```

---

## GeoParquet: versiones y lectores

Los datasets espaciales se publican como GeoParquet con geometría WKB en EPSG:4326. La versión que declara
cada archivo está en su metadato `geo` (clave `version`; en DuckDB: `parquet_kv_metadata(archivo)` con
`key = 'geo'`) y, en los datasets nuevos, en el `schema_version` de su `manifest.json`.

- **1.1 es el valor por defecto de los datasets nuevos** (p. ej. las paradas y los trazados del GTFS del DTPM,
  verificado el 2026-11-12). **2.0 solo lo usa hoy `division-territorial`** (`geografia-social`, publicada solo como
  `version=v1`: la antigua `v2` se fusionó en ella; sus nueve fotos declaran 2.0.0, verificado el 2026-12-03). Los datos
  de las posiciones (`fuente=dtpm`) declaran 1.0.0 (verificado en los 377 archivos diarios).
- Un mismo árbol puede mezclar 1.x y 2.0: se lee sin problema.
- **Lectores que abren 2.0:** pyarrow ≥ 20, geopandas ≥ 1.1, GDAL 3.11+ y DuckDB ≥ 1.4. **No lo abren Polars
  (≤ 2.1.0) ni pyarrow ≤ 19**; DuckDB 1.3 sin `spatial` lee la geometría de un archivo 2.0 como BLOB, y con
  `spatial` cargado y DuckDB < 1.4 da error.
- **Predicados espaciales en SQL** (`ST_Intersects`, `ST_Contains`…): con DuckDB y su extensión `spatial`.
- **Proyecciones en DuckDB:** escribir siempre `ST_Transform(geometry, 'EPSG:4326', 'EPSG:32719', always_xy := true)`;
  sin `always_xy` los ejes salen intercambiados (en 1.x y en 2.0) y la forma corta falla en archivos 2.0.
  No envolver vistas en `ST_SetCRS`.
- Los datasets espaciales traen columnas para filtrar sin decodificar la geometría: `lon`/`lat` (puntos) o
  `bbox_xmin`…`bbox_ymax` (líneas y polígonos). Usarlas antes del predicado exacto.

---

## Datasets disponibles

### transporte / dtpm

Todo el transporte público de la Región Metropolitana vive en una sola carpeta, `notebooks/transporte/dtpm/`, con dos
notebooks. `meta.json`/`index.json` tienen una única entrada `dtpm` (`path` = `demo.ipynb`, el GTFS) y listan ambos
notebooks en el campo opcional `notebooks`.

#### Posiciones GPS diarias (RED Movilidad) — notebook `posiciones.ipynb`

Notebook: `notebooks/transporte/dtpm/posiciones.ipynb`. Las posiciones viven en `fuente=dtpm` (antes `fuente=red-movilidad`; el id del dataset
pasó a `transporte_cl_dtpm_posicion_diaria_v1`).

**Ruta S3:**
```
s3://do-datopia/categoria=transporte/pais=cl/fuente=dtpm/tipo=posicion-diaria/version=v1/
```

**Particiones:** `year=YYYY/month=MM/day=DD/part-N.parquet`, por día en hora de Chile (columna `fecha`)
**Cobertura:** 2025-09-09 → ayer (actualización diaria, antes de las 08:00 UTC)
**Formato:** GeoParquet — geometría WKB, requiere DuckDB con `spatial`. Los 377 archivos diarios declaran
GeoParquet 1.0.0 en su metadato `geo` (verificado el 2026-11-12); ver "GeoParquet: versiones y lectores"
**Escala:** ~7–13 M filas/día · ~7 000–7 500 vehículos/día · ~140–260 MB/día

**Columnas:**

| Columna | Tipo | Descripción |
|---|---|---|
| `timestamp_utc` | timestamp | Tiempo GPS (UTC). Sort key primario. |
| `fecha` | date | Día en hora de Chile (`America/Santiago`) de `timestamp_utc`. |
| `timestamp_insertion_utc` | timestamp | Inserción en base DTP (UTC). |
| `plate` | string | Patente del bus, ej. `BJFP-93`. Sort key secundario. |
| `way` | string | Sentido: `I`=Ida, `R`=Retorno, vacío=sin sentido. |
| `bus_route_consle` | string | Código interno de servicio del DTPM que declara la consola del bus, ej. `T201 00I`. |
| `bus_route_assigned` | string | Código interno de servicio del DTPM asignado al bus, ej. `T201 03I`. |
| `operator_name` | string | Código de ruta o servicio (no el nombre de una empresa), hermano de `operator_number`. |
| `speed` | float | Velocidad instantánea (km/h). |
| `direction` | int | Rumbo 0–8: 1=NE 2=E 3=SE 4=S 5=SW 6=W 7=NW 8=N; 0 sin rumbo consistente. Significado inferido del movimiento de los buses; la fuente no publica la tabla. |
| `operator_number` | int | Identifica la concesión o unidad; lo fija la familia del código de servicio. |
| `geometry` | binary | WKB Point EPSG:4326. Predicados espaciales solo vía DuckDB. |

No existe columna `hour` — usar `EXTRACT(HOUR FROM timestamp_utc AT TIME ZONE 'America/Santiago')::INTEGER` (hora de Chile).
`bus_route_assigned` y `bus_route_consle` son códigos internos de servicio del DTPM: `T` + id del servicio + modificador opcional
+ variante de 2 dígitos + letra de sentido (`I` = `direction_id` 0 del GTFS, `R` = 1); `T<n>TS` = sin servicio asignado. Ninguna
clave del GTFS une las posiciones con las rutas del GTFS.
La clave de particiones en `dataset.json` puede aparecer como `partition_keys` o `partitioned_by` según
el despliegue — al leer el catálogo, aceptar ambas: `meta.get("partitioned_by") or meta.get("partition_keys")`.

#### Horarios y recorridos (GTFS del DTPM) — notebook `demo.ipynb`

Notebook: `notebooks/transporte/dtpm/demo.ipynb`.
Aún no figuran en el catálogo (`datamodel.json`): el notebook lee las rutas directamente.

**Ruta S3:** `s3://do-datopia/categoria=transporte/pais=cl/fuente=dtpm/tipo=gtfs-<nombre>/version=v1/`

**15 tablas** (las 6 por feed con una partición `year`, las otras 9 planas): `gtfs-feeds`, `gtfs-vigencia`, `gtfs-agency`, `gtfs-routes`, `gtfs-trips`,
`gtfs-stop-times`, `gtfs-stops`, `gtfs-shapes`, `gtfs-shapes-lineas`, `gtfs-frequencies`, `gtfs-calendar`,
`gtfs-calendar-dates`, `gtfs-pathways`, `gtfs-levels`, `gtfs-transfers`. Todas llevan `feed_id`; las columnas GTFS
conservan su nombre. Espaciales (GeoParquet 1.1): `gtfs-stops` (puntos; `geometry`, `lon`, `lat`) y
`gtfs-shapes-lineas` (una línea por `shape_id`; `bbox_*`, `length_m`).
**Cobertura:** todos los feeds publicados desde 2014 (147 al 2026-11-12), el vigente se revisa a diario.
**Archivos:** las tablas por feed (`trips`, `stop-times`, `stops`, `shapes`, `shapes-lineas`, `frequencies`) guardan un
archivo por año, `year=AAAA/part-<ejecución>-00000.parquet`, con todos los feeds cuyo `feed_start_date` cae en ese año
(13 años, 2014–2026; los feeds de cada archivo van en orden de `feed_id`); las demás, un solo archivo (`*.parquet`).
`year` es una clave de almacenamiento, **no una fecha de servicio**: un feed que parte en diciembre rige en enero y vive
en el año anterior. Regla: **siempre `feed_id`; `year` solo para leer menos archivos; nunca `year` solo.** El `year` de un
feed es `year(feed_start_date)` de `gtfs-feeds`. En DuckDB, con un join entre dos tablas por feed, pon el literal `year` en
cada tabla (y una columna de cada lado en el SELECT) para que el plan del MCP cuente un archivo por tabla.
**Escala:** `stop-times` ≈114 M filas, `shapes` ≈61 M; `trips`, `stops` y `frequencies` ≈2 M; el resto son tablas chicas.

**Trampas:**
- **Siempre filtrar por `feed_id`** antes de tocar `stop-times` o `shapes`: cada feed es una copia completa, sin
  deduplicar. Con `feed_id` conocido, abrir directo el archivo de su año (`year=AAAA/`) y filtrar por `feed_id` (más rápido que
  glob + `WHERE`, que abre el footer de los 13 archivos).
  Contar filas de toda la tabla solo lee los footers.
- La clave es `feed_id`, **no `feed_version`** (se repite: `V125.20240706` rotula tres feeds distintos).
- Resolver "qué feed rige un día" **solo con `gtfs-vigencia`** (`fecha_servicio` = día calendario de Santiago), no con
  `feed_start_date`/`feed_end_date` ni `fecha_inicio`/`fecha_fin`. Hay feeds de evento especial (maratón,
  elecciones) que rigen un solo día, y fechas sin feed (261 al 2026-11-12, en cinco tramos). Dentro del feed,
  `gtfs-calendar` y `gtfs-calendar-dates` deciden qué servicios corren.
- Horas: texto `HH:MM:SS` más su versión en segundos `*_s` desde el inicio del día de servicio. `24:00:00` solo
  aparece en `frequencies.end_time`. Las horas de `stop-times` de buses son plantillas (desplazamientos desde 00:00
  más frecuencia con `exact_times = 0`).
- `gtfs-transfers` une tres esquemas de columnas (solo 2024-10 a 2026-02) y no tiene clave primaria.
- Datos tal como se publicaron: `GTFS_20200926` tiene `stop_times` con 3 887 filas que apuntan a 136 paradas
  inexistentes; `GTFS_20180922` repite la parada `PG1142`; `GTFS_20241109` tiene una parada sin `stop_id`.
- Las posiciones GPS (`fuente=dtpm`) se particionan por día de Santiago; su columna `fecha` se cruza directamente con
  `fecha_servicio`.

### salud / deis-rem

**Ruta S3 (hechos):**
```
s3://do-datopia/categoria=salud/pais=cl/fuente=deis/tipo=resumen-estadistico-mensual/version=v1/
```

**Particiones:** `year=YYYY/part-00000.parquet` (una por año, 2009-2026).
**Diccionario:** dataset hermano `tipo=codigos-rem/version=v1/part-00000.parquet` (columna `year`), no
un subdirectorio de los hechos. Hermanos: `codigos-rem-prestaciones`, `codigos-rem-col-numericas`,
`establecimientos-salud`, `establecimientos-salud-historial` (todos `version=v1`).
**Cobertura:** 2009 → 2026 (mensual)
**Escala:** ~1 930 M filas en total · 55–240 MB por año

**Columnas (hechos):** `year`, `month`, `tipo_serie` (`a`/`bs`/`bm`/`d`/`p`), `id_establecimiento`,
`cod_prestacion`, `cod_col_numerica`, `cantidad`, `flags_procesamiento`.

**`codigos-rem`** traduce los códigos por año: `cod_hoja`/`nombre_hoja` → `nombre_seccion` →
`cod_prestacion`/`nombre_prestacion` → `cod_col_numerica`/`nombre_col_numerica`. Etiquetas con
formato `dimensión| valor; dimensión| valor`. `cod_prestacion` va en minúscula en ambas tablas.
Unir por (`year`, `tipo_serie`, `cod_prestacion`, `cod_col_numerica`): el mismo código puede existir en más de una
serie y sin `tipo_serie` la unión duplica filas.

- Buscar por texto en `codigos-rem` y bajar por la jerarquía hoja → sección → prestación → columna.
- Filtrar siempre por `year` y `cod_prestacion`; `SET threads=128` acelera la lectura remota.

### salud / deis-egresos-hospitalarios, deis-defunciones, deis-defunciones-fetales, deis-nacimientos

Microdatos DEIS en formato **ancho**, una fila por evento, **sin particiones** y **no deduplicados** (filas
idénticas son eventos distintos: contar filas, nunca `DISTINCT`). Un archivo `part-<run_id>-NNNNN.parquet` por
dataset más `manifest.json`; leer con el glob `part-*.parquet` y `hive_partitioning=false`. Aún sin
`dataset.json` en S3 ni entrada en `_meta/datamodel.json` (verificado 2026-12-09): el esquema se lee del Parquet.

| Dataset (`categoria=salud/pais=cl/fuente=deis/tipo=...` · `version=v1`) | Cobertura | Filas | Dimensiones |
|---|---|---|---|
| `egresos-hospitalarios` | 2001 → 2025 | ~40 M | `diagnosticos-cie10`, `division-territorial` (`cut_com`) |
| `defunciones` | 1990 → hoy (oficial hasta 2023, preliminar después) | ~3,5 M | `diagnosticos-cie9` + `correspondencia-cie9-cie10` (1990-1996), `diagnosticos-cie10` (1997 →), `division-territorial` |
| `defunciones-fetales` | 2001 → 2023 | ~44 mil | `diagnosticos-cie10`, `division-territorial` (`cut_reg`); tasa con `nacimientos` |
| `nacimientos` | 1992 → 2023 | ~7,6 M | `ocupacion-ciuo88-deis`, `division-territorial` (`cut_reg`) |

**Dimensiones:** `salud/cl/deis/diagnosticos-cie10`; `salud/cl/fonasa/diagnosticos-cie9` y
`salud/cl/fonasa/correspondencia-cie9-cie10` (un par por fila, varios destinos para la mitad de los códigos);
`sociologia/cl/deis/ocupacion-ciuo88-deis` (llave compuesta situación laboral + ocupación). Todas `version=v1`.
Ningún dataset trae id de establecimiento (no se unen a `establecimientos-salud`).

- CIE-10: el rango de capítulo trae variantes de edición (`c00-d48`/`c00-d49`); unificar por nombre.
- CIE-9 (defunciones 1990-1996): 49 códigos de causa básica sin fila; unir por categoría (3 caracteres).
- Ocupación: 60.793 madres y 697.965 padres con un par que el diccionario no define.
- Problemas del dato: nacimientos 2007 (situación laboral) y 2014-2015 (nacionalidad de la madre);
  defunciones fetales 2006 (`p95`); defunciones 2018 (diabetes).

### salud / deis-atenciones-urgencia

**Ruta S3 (hechos):**
```
s3://do-datopia/categoria=salud/pais=cl/fuente=deis/tipo=atenciones-urgencia/version=v1/
```

**Sin particiones:** todos los años en `partNNNNN.parquet` (hoy uno, ~110 MB), ordenados por `fecha`,
`id_establecimiento`, `id_causa`, `rango_etario`; leer con el glob `part*.parquet`. Filtrar siempre por un rango de
`fecha` (DuckDB salta los bloques de otras fechas). Filas por año: `parquet_metadata` (cada mes cierra su row group).
**Diccionario:** dataset hermano `tipo=causas-atencion-urgencia/version=v1/part-00000.parquet` (35 causas:
`nombre_causa`, `grupo_diagnostico`, `tipo_prestacion`, `codigo_cie10`). Establecimientos: `establecimientos-salud`
(compartido con el REM; región = dos primeros dígitos de `cut_com`).
**Cobertura:** 2008 → hoy (diario; la fuente se revisa cada semana y reescribe años anteriores)
**Escala:** ~425 M filas

**Columnas (hechos):** `year`, `semana`, `fecha`, `id_establecimiento`, `id_causa`, `rango_etario` (5 valores fijos),
`atenciones`, `tipo_campana`, `flags_procesamiento` (`33` = clave repetida en la fuente colapsada).

Trampas:
- No sumar todas las causas: `34` (*total demanda*) es el total de consultas; `07`/`22`/`23` (*total*) son totales de
  hospitalización por grupo; `28` es parte de `27`. Sumar causas de un mismo `tipo_prestacion`.
- `34`, COVID-19 (`30`-`33`), salud mental (`37`-`42`) y `35` existen desde 2020; `43` desde 2025.
- `semana` va de domingo a sábado y los últimos días de diciembre pueden ser semana 1 con `year` del año anterior: para
  series semanales usar el año del miércoles de la semana (`anio_epi` en el notebook).

### sociologia / ine

**Ruta S3 (base):** `s3://do-datopia/categoria=sociologia/pais=cl/fuente=ine/` — cuatro tablas:

| `tipo=` / `version=` | Contenido | Escala |
|---|---|---|
| `censos-poblacionales/version=v1w` | Microdatos Censos 2017 y 2024, formato **ancho** (una columna por variable) | ~62 M filas |
| `censos-poblacionales/version=v1l` | Los mismos registros, formato **largo** (`pregunta`, `respuesta`) | ~1 360 M filas |
| `division-territorial-censal/version=v1` | Geografía censal (2017: zona/localidad; 2024: comuna) | ~16 mil filas |
| `preguntas-respuestas-censo/version=v1` | Diccionario de preguntas y respuestas (`descripcion_pregunta` = `pregunta` del largo) | ~1 200 filas |

**Particiones (solo `censos-poblacionales`):** `year=YYYY/tipo_registro=<viviendas|hogares|personas>/part-NNNNN.parquet`.
Las otras dos tablas no tienen particiones (`part-00000.parquet`).
**Cobertura:** censos 2017 y 2024 (estático; sin actualización periódica).
**Cada año y cada `tipo_registro` guarda solo sus columnas**: leer con `hive_partitioning=true,
union_by_name=true` (lo ausente queda nulo). El `dataset.json` del ancho describe las ~100 columnas.

**Unir unidades (trampas):**
- Solo `viviendas` trae `cut_com`; hogares y personas llegan a la comuna por su vivienda.
- 2017: los ids son relativos a la zona → vivienda = (`id_zona_censal_local`, `id_vivienda`); `id_vivienda`
  solo no es único. 2024: `id_vivienda` es global. Unir con `IS NOT DISTINCT FROM` sobre
  `id_zona_censal_local` sirve para ambos años.
- Hogar = vivienda + `id_hogar`; persona = hogar + `id_persona`.
- `division-territorial-censal` en 2017 tiene una fila por zona: para comuna → región usar
  `SELECT DISTINCT cut_com, ..., cut_reg, nom_reg` (346 comunas, 16 regiones).
- `tipo_registro` va en plural en los microdatos y en singular en el diccionario.

Otras notas: `grupo_etario` es texto (ordenar a mano: `'5-9'` queda tras `'45-49'`); nombres de región/comuna
vienen en minúscula y sin tildes; las etiquetas cambian entre censos (`departamento en edificio` 2017 →
`departamento` 2024); el largo de 2024 omite respuestas vacías pero el de 2017 trae filas con `respuesta` nula
(filtrar `respuesta IS NOT NULL` al comparar años); el diccionario da 10 preguntas de vivienda, 2 de hogar y 15 de persona con el mismo texto en ambos censos
(el largo de 2017 trae datos de 8 de las 10 de vivienda); misma pregunta ≠ mismas etiquetas de respuesta; **no recorrer `personas` largo completo** (>1 100 M filas).

### geografia-social / subdere

**Ruta S3 (base):** `s3://do-datopia/categoria=geografia-social/pais=cl/fuente=subdere/` — tres tablas:

| `tipo=` / `version=` | Contenido | Escala |
|---|---|---|
| `division-territorial/version=v1` | Comunas con polígono (los archivos declaran GeoParquet **2.0**), códigos CUT y nombres oficiales | 342–346 filas por foto, ~90 MB por foto |
| `division-territorial-cambios/version=v1` | Un registro por unidad cambiada por cada ley/decreto, con `norma_url` | ~900 filas |
| `division-territorial-codigos/version=v1` | Códigos de comuna del SII (`cut_com_conara_sii`) y de la Tesorería (`cut_com_tesoreria`), nombre del SII (`nom_com_conara_sii`) y su `cut_com`; partición `snapshot_date=` (`2010-03-11`, `2018-09-06`) | 347 filas por foto |

**Particiones (solo `division-territorial`):** `snapshot_date=YYYY-MM-DD/part-<run_id>-00000.parquet`. Base
`2018-09-06`; fotos reconstruidas `2000-05-08` … `2010-03-11`. Leer las rutas de `manifest.json` (`parts[].file`),
o glob `snapshot_date=*/part-*.parquet` (no el prefijo completo).
**Columnas:** `cut_reg`, `cut_prov`, `cut_com` (texto con ceros), `nom_reg`, `abr_reg`, `nom_prov`, `nom_com`,
`superficie` (km² oficial), `geometry`, `bbox_*`, `area_m2`, `perimeter_m`.
**Cobertura:** estático (sin actualización periódica).
**Versión única:** el catálogo público solo declara `v1` (la antigua `v2` se fusionó en ella). Cualquier ruta con
`version=v2` o columnas antiguas (`cod_comuna`, `nombre_comuna`, `cod_region`…) está desactualizada: los nombres vigentes
son los de arriba (`cut_*`, `nom_*`, `abr_reg`). Un test rápido: `parquet_kv_metadata(archivo)` con `key = 'geo'` da la versión
de GeoParquet de cada foto.

Trampas:
- GeoParquet 2.0 (así declaran hoy las nueve fotos de `v1`): requiere DuckDB ≥1.4 con `spatial` (con <1.4 falla); Polars no lo abre.
- La geometría es pesada: no traerla entera a pandas; `ST_Simplify(geometry, 0.003)` en DuckDB para mapas
  (`ST_SimplifyPreserveTopology` es ~30 veces más lento).
- Al crear una región sus comunas cambian de código: comparar fotos con el puente de `traslado` de la tabla de cambios.
- La tabla de cambios escribe los nombres como la ley (con erratas); los nombres oficiales salen de las fotos.
- Antártica Chilena (`12202`) sin geometría ni superficie.
- `division-territorial-codigos`: filtrar o unir siempre por `snapshot_date` (sin eso, dos filas por código). **Santiago está tres veces** (`13101`, `13134`,
  `13135`, todos con `cut_com` `13101`): unir por `cut_com` con los límites triplica sus sumas y áreas. Una fila por comuna: excluir `13134` y `13135`; datos por
  código del SII: agregar antes por `cut_com`.
- `ST_Transform(geometry, 'EPSG:4326', 'EPSG:32719', always_xy := true)` (sin `always_xy` los ejes se invierten).

### geografia-social / osm

Una sola carpeta, `notebooks/geografia-social/osm/`, con **cuatro notebooks** (una entrada `osm` en `meta.json`/`index.json`,
`path` = `demo.ipynb`, y los cuatro en el campo opcional `notebooks`). Las tablas viven en **tres categorías** de S3, todas
bajo `fuente=osm`:

| Notebook | Tablas (`tipo=`, todas `version=v1`, cada una con su `<tipo>-cambios`) | Categoría en S3 |
|---|---|---|
| `demo.ipynb` | `puntos-interes` | `geografia-social` |
| `edificios-direcciones.ipynb` | `edificios`, `direcciones` | `geografia-social` |
| `infraestructura.ipynb` | `red-vial`, `red-ferroviaria` | `transporte` |
| `infraestructura.ipynb` | `red-electrica`, `elementos-puntuales` | `geografia-social` |
| `territorio-natural.ipynb` | `uso-suelo`, `cobertura-natural`, `areas-protegidas`, `cursos-agua` | `medio-fisico` |

Ruta: `s3://do-datopia/categoria=<categoria>/pais=cl/fuente=osm/tipo=<tipo>/version=v1/`. Escala orientativa: ~410 mil filas
de puntos de interés la foto más reciente; `red-vial` ~2,8 M de filas de cambios; `cobertura-natural` ~2 M de filas
sumando las 17 fotos.

**Particiones:** `snapshot_date=YYYY-MM-DD/part-<run_id>-00000.parquet` (en cambios, la fecha es la foto **nueva**
del intervalo; 2014-01-01 no tiene partición de cambios). Leer rutas desde `manifest.json` (`parts[].file`; trae
`row_count`, `bytes` y, en las tablas de fotos, `dpa_snapshot_date` y `cut_com_share`).
**Cobertura:** fotos anuales (1 de enero) 2014-01-01 → 2026-01-01, mensuales desde 2026-09-01 (actualización mensual).
**Formato:** GeoParquet 1.1; los archivos van ordenados por Hilbert con row groups de 75 000 filas, así que un filtro por
caja (`bbox_xmin <= lon_max AND bbox_xmax >= lon_min`, igual en y; `lon`/`lat` en puntos) salta bloques enteros.
**Licencia:** ODbL 1.0, «© OpenStreetMap contributors» (https://www.openstreetmap.org/copyright).

Trampas:
- **Siempre filtrar por `snapshot_date`** (o leer la ruta de una foto): cada foto es una copia completa; no sumar fotos.
- Intervalos no uniformes (365/366, 243 para 2026-01-01 → 2026-09-01, ~30): normalizar por `dias_entre_snapshots`.
- `cut_*` son de la DPA vigente en la fecha (`dpa_snapshot_date`: 2010-03-11 hasta 2018-01-01, 2018-09-06 después):
  unir con `division-territorial` (v1) por `cut_com` **y** `dpa_snapshot_date = snapshot_date` (con `hive_partitioning`,
  `snapshot_date` de la DPA llega como DATE: castear a texto). En líneas y polígonos, cada elemento se asigna **entero** a
  **una** comuna (no se recorta); `metodo_comuna` es `dentro`, `cercano` o `sin_comuna` (los parques marinos no tienen comuna).
  Las 11 tablas `-cambios` traen también `cut_com` y `dpa_snapshot_date` (relación compuesta `comuna`: `cut_com`,
  `dpa_snapshot_date` → `division-territorial` `cut_com`, `snapshot_date`); se unen igual que las fotos.
- La clave es `(osm_type, osm_id)`; `tags` es JSON en texto (`tags->>'clave'`); `tags_diff` es
  `{"agregados", "eliminados", "modificados"}`.
- Superficie y largo: usar `area_ea_m2` y `perimeter_geod_m` / `length_geod_m` (referencia). Desde el 2026-12-09 `area_m2`,
  `perimeter_m` y `length_m` se miden por elemento en su propia zona UTM y coinciden con ellas dentro de unos 0,2 % (antes,
  una sola zona para todo el país, con sesgo de 1,4 a 9 %). El `area_m2` de `division-territorial` sigue con una sola zona UTM
  y sigue sesgado.
- Las tablas de cambios nuevas (todas menos `puntos-interes-cambios`) **no traen `motivo`**: traen
  `tipo_cambio`, las banderas `cambio_geometria` / `cambio_nombre` / `cambio_clase` / `cambio_tags`, `tags_diff` y las
  columnas `*_anterior`. Una carga masiva se reconoce por el mes de `osm_timestamp_utc` de las altas.
- `cobertura-natural` mezcla clases de cobertura con accidentes geográficos de polígonos enormes (`bay`, `peninsula`,
  `coastline`): filtrar las clases de cobertura. `natural=wood` (cobertura) y `landuse=forest` (uso de suelo) son criterios
  distintos y no se suman. Las superficies de `areas-protegidas` se superponen entre sí (parques marinos, reservas de la
  biósfera): no sumarlas.
- Las tablas se superponen entre sí (un bosque dentro de un parque, atravesado por un río): no sumar superficies entre tablas.
- `posible_remapeo` (en `puntos-interes-cambios`) es heurístico (pares baja/alta, mismo nombre, ≤ 25 m); `distancia_m` es
  entre puntos representativos.
- DuckDB 2.x en Jupyter sin `ipywidgets` falla en `SET enable_progress_bar=false`: envolverlo en `try/except duckdb.Error`
  (los cuatro notebooks de OSM lo hacen; los demás notebooks aún no).
- Los datos de OSM **no se fusionan con otros datasets**; los cruces viven en notebooks y lo derivado lleva el aviso ODbL.

### geografia-social / sii

Catastro de bienes raíces del Servicio de Impuestos Internos. Notebook `notebooks/geografia-social/sii/demo.ipynb` (una carpeta, un
notebook; `format` = `GeoParquet`). Cuatro tablas, todas `version=v1`:

**Ruta S3:** `s3://do-datopia/categoria=geografia-social/pais=cl/fuente=sii/tipo=<tipo>/version=v1/`

| `tipo=` | Geometría | Partición (solo en la ruta) | Escala orientativa |
|---|---|---|---|
| `predios` | MultiPolígono (GeoParquet 1.1) | `snapshot_date=YYYY-MM-DD` | ~6 M filas por semestre, ~850 MB, 5 partes |
| `roles-puntos` | Punto (GeoParquet 1.1) | `snapshot_date=` | ~9,4 M filas por semestre, ~230 MB, 4 partes |
| `areas-homogeneas` | MultiPolígono (GeoParquet 1.1) | `sni=2022` o `sni=2025_SNE` (versión del sistema, no una fecha) | ~38 mil polígonos en total, ~130 MB |
| `roles-historicos` | ninguna (Parquet) | `snapshot_date=` (18 semestres, 2018-01-01 → 2026-07-01) | ~157 M filas en total, ~9,7 M y ~108 MB por semestre |

**Particiones:** `snapshot_date` es la **fecha de vigencia del semestre** (`2026_2` = `2026-07-01`; `AAAA-01-01` el semestre 1, `AAAA-07-01` el 2), no la de
publicación; `snapshot_date` y `sni` están solo en la ruta (leer con `hive_partitioning=true`). Archivos `part-<run_id>-NNNNN.parquet`; leer las rutas de
`manifest.json` (`parts[].file`, con `snapshot_date`, `periodo` y, en el registro, `dpa_snapshot_date`).
**Cobertura:** la cartografía (`predios`, `roles-puntos`, `areas-homogeneas`) publica el semestre vigente (una foto se publica solo cuando las 347 comunas están en él); el
registro (`roles-historicos`) tiene los 18 semestres desde `2018-01-01`. Actualización semestral.
**Orden:** `predios` y `roles-puntos` van ordenados por comuna (código del SII) y por curva de Hilbert dentro de ella, en bloques de 75 000 filas: un filtro por
`cut_com_conara_sii` o por caja (`bbox_*`, `lon`/`lat`) salta bloques. Medidas: `area_ea_m2` y `perimeter_geod_m` de referencia (`area_m2` y `perimeter_m` por zona UTM, ~0,2 %).

**Columnas clave:** `cut_com_conara_sii` (código del SII, 5 dígitos, texto), `cut_com` y `dpa_snapshot_date` (CUT y foto de `division-territorial`, texto ISO), `manzana` y
`predio` (enteros), `cod_destino` (una letra); registro: `year`, `semestre`, `avaluo_total`, `avaluo_exento`, `contribucion_semestral`, `cuota_trimestral`, `sup_terreno_m2`, `serie`
(`A`/`N`), `cod_ubicacion` (`U`/`R`), `en_rol_cobro`, `direccion`; puntos: `direccion`, `avaluo_total`, `lon`/`lat`; áreas: `ah_codigo`, `valor_unitario`,
`superficie` (texto), `superficie_min`/`superficie_max`.

Trampas:
- **El código de comuna del SII no es el CUT** (`05101` Isla de Pascua → CUT `05201`; `15128` La Florida → `13110`; 335 de 347 códigos difieren) y **tres sectores del SII
  (`13101`, `13134`, `13135`) comparten el CUT `13101`**. La llave del rol es `(cut_com_conara_sii, manzana, predio, snapshot_date)`, nunca `cut_com`. La equivalencia SII → CUT está en
  `division-territorial-codigos` (`cut_com_conara_sii`, partición `snapshot_date`); para nombres y regiones, `division-territorial` por `cut_com` **y** `dpa_snapshot_date`; `dpa_snapshot_date` es texto (castear `snapshot_date` de `division-territorial` a texto al unir).
  2018 usa la foto `2010-03-11` de la DPA y desde 2019 la base `2018-09-06`.
- **Siempre filtrar por `snapshot_date`.** El rol **no es único** en `predios` ni en `roles-puntos` (2026_2: 6 092 805 filas para 5 776 985 roles; 9 405 129 filas para 8 951 355
  roles); sí lo es en `roles-historicos` (9 655 566 filas, una por rol). Contar roles = roles distintos o el registro. En `predios` hay 390 filas con `geometry` y `bbox_*` nulos
  (medido en 2026_2); filtrar con `bbox_xmin IS NOT NULL` (más barato que mirar la geometría).
- Registro y cartografía no se corresponden 1 a 1: roles sin polígono (departamentos dentro de un mismo predio; en La Florida, más de la mitad) y sin punto (Isla de Pascua:
  242 de 967); todos los puntos y casi todos los polígonos tienen fila de registro, con el mismo avalúo.
- `K` en `cod_destino` y `E` en `cod_ubicacion` aparecen en los datos y no están en la documentación del SII; en la serie agrícola, `P` es casa patronal.
- `areas-homogeneas`: `ah_codigo` se repite en polígonos disjuntos; `superficie` es texto con el punto como separador de miles; las dos versiones (`sni`) son particiones distintas
  y no se suman. En la publicación del 2026-12 casi todas las zonas de `2025_SNE` valen 1,26 veces las de `2022` (98 % entre 1,255 y 1,265) y `2025_SNE` tiene más polígonos (23 630
  frente a 14 292) con casi las mismas zonas.
- Los avalúos son los del SII, no precios de mercado, y están en pesos de cada semestre (sin deflactar); el registro no trae el motivo de un cambio de avalúo. `fecha_publicacion`
  es siempre nula en el registro.
- No recorrer `roles-historicos` sin filtro: leer las 18 rutas del manifiesto en una sola consulta con filtro por `cut_com_conara_sii` (o por rol) o agregar un semestre.

### interoperabilidad / aire-salud

**No es un dataset propio**: es la demo de interoperabilidad del lakehouse (notebook `demo.ipynb` +
`meta.json`, sin `stats.json` porque `coverage` no usa `{campos}`). Responde "¿suben las consultas
respiratorias de una comuna cuando sube el MP2,5?" uniendo los otros cuatro dominios:

- **SINCA**: `tipo=medicion-diaria` (MP2,5 = `variable_fk` 13, promedio diario = `periodicidad_fk` 1) ×
  `tipo=estaciones` (`lon`/`lat`). `fecha` es el día en hora de Chile (el instante es `timestamp_utc`).
- **DEIS**: hechos × `establecimientos-salud` (`cut_com`) × `codigos-rem` (prestaciones respiratorias
  `03020201` SBO, `03020301` neumonía, `03020401` otras, `03020402` asma; `col01` = total ambos sexos).
- **INE**: censo 2024 (`version=v1w`), población comunal = `SUM(total_personas)` de `viviendas` filtrado por `cut_com`
  (suma lo mismo que contar `personas` ⨝ `viviendas`, verificado en La Florida: 374 836, y evita leer `personas`).
- **SUBDERE**: `division-territorial/version=v1`, foto base `2018-09-06`, `ST_Contains(polígono, ST_Point(lon, lat))` para asignar estación → comuna.

Trampas:
- `ST_Intersects` sobre la geometría WKB de SINCA no calza; usar `ST_Point(e.lon, e.lat)` con `ST_Contains`.
- Los nombres de comuna difieren entre fuentes: resolver nombre → CUT contra `division-territorial-censal`
  del INE (normalizando tildes/minúsculas), nunca hardcodear (`13109` es La Cisterna, no La Florida).
- El REM publica con uno o dos meses de rezago (al 2026-12-09 llega hasta octubre de 2026); la demo usa años calendario
  completos.
- Unir al diccionario DEIS sin incluir `cod_col_numerica` duplica cada hecho × decenas de columnas.
- El nombre de un código REM puede cambiar entre años (`03020402`: «asma» en 2022, «exacerbación asma» desde 2023): agrupar
  por `cod_prestacion`, no por nombre (si no, la serie se parte). Inicio de 2022 con consultas respiratorias ~2× lo normal
  (rebrote COVID): la demo usa 2023–2024. Leer hechos del REM con lista de `year=AAAA/` (no glob completo) y filtrar
  establecimientos por semi-join contra `establecimientos-salud.cut_com` (con cero: `09101`).
- Comuna sin estación PM2,5: fallback a la más cercana (haversine al centroide del polígono).


### interoperabilidad / grafo

**No es un dataset propio**: notebook (`demo.ipynb` + `meta.json`) que recorre cómo se construye el grafo de conexiones
entre datasets. **El grafo ya no vive aquí**: desde el 2026-12-08 el módulo `grafo_datasets.py`, la plantilla `visor.html`
y `relaciones-objetivo.json` están en el repositorio `datopia-docs` (`scripts/grafo/`), que genera el visor desde el modelo
público en cada publicación y lo sirve en `https://datopia.dataobservatory.net/docs/grafo/`. Las reglas de mantenimiento
(entre ellas, **quitar de `relaciones-objetivo.json` lo que el modelo público ya declara**) están en la sección
"Grafo de datasets" del `CLAUDE.md` de ese repositorio.

- El notebook descarga los tres archivos desde `https://datopia.dataobservatory.net/docs/grafo/fuente/` (copia que publica
  el sitio) a una carpeta temporal; no hay copias en este repositorio.
- `grafo-datopia.html` es solo un aviso de traslado (redirige al grafo publicado) para que los enlaces antiguos de
  GitHub sigan llevando al grafo. No volver a poner el grafo aquí.

---

## Convenciones de notebooks

- **Idioma:** español en todo el texto visible al usuario.
- **Celdas de setup:** usar `# @title Título descriptivo` — Colab las colapsa; localmente es solo un comentario.
- **Detección de entorno:**
  ```python
  IN_COLAB = "google.colab" in sys.modules or os.path.exists("/content")
  ```
- **Config local:** leer `../../../config.json` (copiado de `config.example.json`).
- **Config Colab:** `input()` para URL y email, `getpass.getpass()` para contraseña.
- **Nunca** comitear URLs reales, passwords ni tokens.
- **Estilo profesional:** badges en la primera celda markdown (ver abajo).
- **Glob completo** (`**/*.parquet`) solo en análisis de cobertura total — advertir que es lento.
- **Consultas multi-período:** combinar varios meses/días en una sola query (`GROUP BY` sobre una
  lista de rutas) en vez de un loop de `con.execute()` por período — reduce el tiempo total
  notablemente y evita superar timeouts de ejecución no interactiva (nbconvert/CI).

### Badges estándar para cada notebook

Primera celda markdown del notebook:

```markdown
[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Data-Observatory/datopia-notebooks/blob/main/notebooks/<categoria>/<fuente>/demo.ipynb)
[![Licencia](https://img.shields.io/badge/licencia-MIT-blue.svg)](../../../LICENSE)
[![Dataset](https://img.shields.io/badge/dataset-<fuente>-green.svg)]()
[![Actualización](https://img.shields.io/badge/actualización-diaria-brightgreen.svg)]()
[![Python](https://img.shields.io/badge/python-3.10%2B-blue.svg)]()
```

---

## Usuarios de prueba (Cognito `us-west-2_8RadTvuRS`)

| Usuario | Email |
|---|---|
| usm | `usm@localhost` |
| test | `do-lakehouse-datopia@dataobservatory.net` |

Contraseñas en gestión interna — nunca en este repo.
