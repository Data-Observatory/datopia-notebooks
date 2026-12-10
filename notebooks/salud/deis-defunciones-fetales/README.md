# DEIS — Defunciones Fetales

Defunciones fetales registradas en Chile (estadísticas vitales del Registro Civil, INE y **DEIS**, Ministerio de
Salud): una fila por muerte fetal, con su causa básica en CIE-10. Cobertura 2001 → 2023, unas 44 mil filas.

## Notas sobre los datos

**Ruta S3:**
```
s3://do-datopia/
├── categoria=salud/pais=cl/fuente=deis/
│   ├── tipo=defunciones-fetales/version=v1/
│   │   ├── part-<run_id>-00000.parquet    ← tabla de hechos (~110 KB)
│   │   └── manifest.json
│   ├── tipo=diagnosticos-cie10/version=v1/  ← dimensión CIE-10
│   └── tipo=nacimientos/version=v1/         ← nacidos vivos (denominador de la tasa de mortinatalidad)
└── categoria=geografia-social/pais=cl/fuente=subdere/tipo=division-territorial/...   ← nombres de región
```

**Sin particiones.** Un archivo chico: se puede cargar entero en memoria. El catálogo aún no publica
`dataset.json` de este dataset.

**Formato ancho.** `year`, `month_defuncion`, `sexo` (`indeterminado` es una categoría real, ~17 % desde 2003),
`rango_peso_g`, `rango_gestacion`, `grupo_etario_madre`, `cut_reg` (región de residencia de la madre),
`es_localidad_urbana`, `lugar_defuncion` y `cod_subcategoria_enfermedad` (causa básica CIE-10 → `diagnosticos-cie10`,
llave verificada).

**Menos de 22 semanas.** Son ~38 % de las filas y crecen con los años (33 en 2001, 1.219 en 2023: más registro
de pérdidas tempranas). La tasa de mortinatalidad del INE usa las de 22 semanas o más; el notebook la calcula con
los nacidos vivos de `nacimientos`.

**No deduplicado**, como los demás microdatos de estadísticas vitales. `es_localidad_urbana` vacía en 2001, 2007 y
parte de 2005. En 2006 la causa no especificada (`p95`) salta a un tercio de las muertes de 22 semanas o más.

## Archivos

| Archivo | Descripción |
|---------|-------------|
| `demo.ipynb` | Autenticación, manifiesto, columnas y defunciones por año y gestación, la dimensión CIE-10, búsqueda paso a paso (`buscar_cie10`, `fetales_por`), y dos casos: las causas (bloques y categorías CIE-10) de las muertes de 22 semanas o más, y la tasa de mortinatalidad nacional y por región cruzando con los nacimientos |
