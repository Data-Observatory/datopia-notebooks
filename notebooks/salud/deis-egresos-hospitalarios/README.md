# DEIS — Egresos Hospitalarios

Egresos hospitalarios de Chile informados al **DEIS** (Departamento de Estadísticas e Información de
Salud, Ministerio de Salud): una fila por paciente que sale de un hospital (vivo o fallecido), con su
diagnóstico principal en CIE-10. Cobertura 2001 → 2025, más de 40 millones de filas; la fuente se revisa
cada mes.

## Notas sobre los datos

**Ruta S3:**
```
s3://do-datopia/
├── categoria=salud/pais=cl/fuente=deis/
│   ├── tipo=egresos-hospitalarios/version=v1/
│   │   ├── part-<run_id>-00000.parquet    ← tabla de hechos: todos los años en un archivo (~75 MB)
│   │   └── manifest.json                  ← filas, años y orden del archivo
│   └── tipo=diagnosticos-cie10/version=v1/part-<run_id>-00000.parquet   ← dimensión CIE-10 (~38 mil códigos)
└── categoria=geografia-social/pais=cl/fuente=subdere/
    └── tipo=division-territorial/version=v1/snapshot_date=2018-09-06/   ← nombres de comuna y región
```

**Sin particiones.** Un archivo `part-<run_id>-NNNNN.parquet` ordenado por `year`, diagnóstico y comuna, con
*row groups* de 75.000 filas que no mezclan años: filtrar por `year` lee solo ese tramo. Leer con el glob
`part-*.parquet` (o el nombre de `manifest.json`). El catálogo aún no publica `dataset.json` de este dataset.

**Formato ancho.** Una fila por egreso: `year`, `sexo`, `grupo_etario` (decenal), `es_local`/`nacionalidad`,
`es_de_pueblo_originario`, `cut_com` (comuna de residencia), `prevision` (texto: `fonasa`, `isapre`,
`capredena`, `dipreca`, `sisa`, `ninguna`), `cod_subcategoria_diagnostico` (CIE-10), `cod_subcategoria_diagnostico_2`
(causa externa), `dias_hospitalizacion`, `vive`, cirugía/procedimiento y `tiene_error` (solo 2025).

**Dimensiones.** `diagnosticos-cie10` traduce el diagnóstico (`a00.9`) a categoría, bloque y capítulo (llave
verificada: todos los diagnósticos tienen fila). El rango de capítulo trae variantes de edición (`c00-d48` /
`c00-d49`): el notebook las unifica por nombre. `division-territorial` (foto base 2018-09-06) da los nombres de
comuna y región por `cut_com`. **No hay id de establecimiento**: no se puede unir a `establecimientos-salud`.

**No deduplicado.** La fuente no trae id y hay egresos idénticos en todas las columnas (~30 % en 2001); cada
fila es un egreso. Contar filas, nunca `DISTINCT`.

**Cuidado.** 2012 y 2021 vienen con otra codificación y se armonizaron (en esos años los mayores de 85 van en
`85 y más`). Cobertura desigual: nacionalidad desde 2008, pueblo originario desde 2007, procedimiento solo
2018-2020. Filas suprimidas por la fuente traen solo comuna, diagnóstico y días. `dias_hospitalizacion` trae
negativos y valores muy altos (usar la mediana).

**Rendimiento.** Contar un año agrupando por diagnóstico toma un par de segundos; los 25 años, unos segundos más.

## Archivos

| Archivo | Descripción |
|---------|-------------|
| `demo.ipynb` | Autenticación, manifiesto y egresos por año (pie del Parquet), columnas, las dimensiones CIE-10 y división territorial, búsqueda paso a paso (`buscar_diagnosticos`, `egresos`), y tres casos: egresos por capítulo CIE-10 2001-2025 (con la caída de 2020 y COVID-19), los diagnósticos más frecuentes de 2025 con su letalidad hospitalaria y días de estada, y la previsión de salud por región de residencia |
