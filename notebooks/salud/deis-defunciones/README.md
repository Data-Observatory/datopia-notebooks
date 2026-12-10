# DEIS — Defunciones

Defunciones registradas en Chile (estadísticas vitales del Registro Civil, INE y **DEIS**, Ministerio de Salud):
una fila por fallecido, con causa básica y causa externa. Cobertura 1990 → hoy (cifras oficiales hasta el último
anuario del INE, hoy 2023; preliminares semanales después), unos 3,5 millones de filas.

## Notas sobre los datos

**Ruta S3:**
```
s3://do-datopia/
├── categoria=salud/pais=cl/
│   ├── fuente=deis/tipo=defunciones/version=v1/
│   │   ├── part-<run_id>-00000.parquet    ← tabla de hechos (~12 MB)
│   │   └── manifest.json                  ← filas, fechas y archivos de la fuente (oficial y preliminar)
│   ├── fuente=deis/tipo=diagnosticos-cie10/version=v1/            ← dimensión CIE-10 (1997 en adelante)
│   ├── fuente=fonasa/tipo=diagnosticos-cie9/version=v1/           ← dimensión CIE-9 (1990-1996)
│   └── fuente=fonasa/tipo=correspondencia-cie9-cie10/version=v1/  ← puente CIE-9 → CIE-10 (un par por fila)
└── categoria=geografia-social/pais=cl/fuente=subdere/tipo=division-territorial/...   ← nombres de comuna y región
```

**Sin particiones.** Un archivo ordenado por año, fecha y comuna (oficiales primero). El catálogo aún no publica
`dataset.json` de este dataset.

**Dos clasificaciones.** 1990-1996 en CIE-9 (`cod_subcategoria_enfermedad_cie9`, `cod_subcategoria_causa_externa_cie9`
→ `diagnosticos-cie9`); desde 1997 en CIE-10 (`cod_subcategoria_enfermedad`, `cod_subcategoria_causa_externa` →
`diagnosticos-cie10`). En una muerte por lesión, la causa básica es la lesión (`s00-t98`) y la causa externa
(`v01-y98`: accidente, agresión, lesión autoinfligida) va en la otra columna.

**Llaves.** CIE-10 verificada (todos los códigos tienen fila). CIE-9 **parcial**: 49 códigos de causa básica (61
defunciones) y 23 de causa externa (57) tienen una subcategoría que la CIE-9 no define; se unen por su categoría
(3 caracteres). La correspondencia tiene un destino CIE-10 para la mitad de los códigos CIE-9 y varios para la
otra mitad (sin decir cuál elegir); 6 destinos (`q31.4`, `q35.x`) no tienen fila en `diagnosticos-cie10`.

**Serie armonizada.** El notebook lleva 1990-1996 a capítulos CIE-10: el 81,6 % de esas defunciones tiene todos
sus destinos en un mismo capítulo; el 18,4 % se reparte entre capítulos en proporción al uso de cada destino
como causa básica en 1997-1999 (supuesto declarado). El empalme 1996-1997 queda continuo en los capítulos grandes.

**No deduplicado.** Unas 1.700 filas idénticas; los totales por año calzan así con el INE.

**Cifras preliminares** (2024 en adelante): DEIS las actualiza cada semana y pueden cambiar. **2018:** las muertes
por diabetes (`e11`, `e14`) caen ~35 % de golpe; viene así en la fuente (probable cambio de codificación).

## Archivos

| Archivo | Descripción |
|---------|-------------|
| `demo.ipynb` | Autenticación, manifiesto (cifras oficiales y preliminares), columnas, las tres dimensiones de diagnóstico y la división territorial, búsqueda paso a paso (`buscar_cie10`, `defunciones_por`), y cuatro casos: causas por capítulo CIE-10 desde 1997, 1990-1996 en CIE-9 (con la llave parcial), una serie por capítulo 1990 → hoy a través del cambio CIE-9 → CIE-10 con la tabla de correspondencia, y causas por región (más las lesiones autoinfligidas en la causa externa) |
