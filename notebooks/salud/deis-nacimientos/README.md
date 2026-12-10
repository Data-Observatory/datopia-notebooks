# DEIS — Nacimientos

Nacidos vivos registrados en Chile (estadísticas vitales del Registro Civil, INE y **DEIS**, Ministerio de
Salud): una fila por nacimiento, con datos del recién nacido, de la madre y del padre. Cobertura 1992 → 2023,
unos 7,6 millones de filas.

## Notas sobre los datos

**Ruta S3:**
```
s3://do-datopia/
├── categoria=salud/pais=cl/fuente=deis/tipo=nacimientos/version=v1/
│   ├── part-<run_id>-00000.parquet        ← tabla de hechos (~31 MB)
│   └── manifest.json                      ← filas, rango de fechas y series de la fuente
├── categoria=sociologia/pais=cl/fuente=deis/tipo=ocupacion-ciuo88-deis/version=v1/   ← ocupación (20 filas)
└── categoria=geografia-social/pais=cl/fuente=subdere/tipo=division-territorial/...    ← nombres de región
```

**Sin particiones.** Un archivo ordenado por año y mes. El catálogo aún no publica `dataset.json` de este dataset.

**Formato ancho.** Una fila por nacido vivo: `year`, `month_nacimiento`, `sexo`, `rango_peso_g`, `talla_cm`,
`semanas_gestacion`, `tipo_parto`, `tipo_profesional_parto`, `lugar_parto`, `cut_reg` (región de residencia de
la madre) y, para la madre y el padre, grupo de edad, escolaridad, situación laboral, ocupación y categoría
laboral (la madre también nacionalidad y estado civil). No hay comuna ni establecimiento.

**Dimensión de ocupación.** `ocupacion-ciuo88-deis` (`categoria=sociologia`) es el libro de códigos de DEIS: la
ocupación depende de la situación laboral (gran grupo CIUO-88 si es activa, códigos DEIS si es inactiva), así
que la llave es compuesta: (`cod_situacion_laboral_madre`, `ocupacion_madre`) → (`cod_situacion_laboral`,
`ocupacion`), y lo mismo para el padre. **Llave parcial:** 60.793 nacimientos de la madre y 697.965 del padre
traen combinaciones que el diccionario no define (por ejemplo, activa con ocupación `X`) y no tienen fila.

**No deduplicado.** Hay unas 65 mil filas idénticas; los totales por año calzan así con las cifras oficiales.

**Problemas del dato publicado** (vistos al armar el notebook): en **2007** casi todas las madres y padres vienen
como inactivos y su ocupación se lee con el libro de los inactivos (22.634 "rentistas", 17.509 "jubiladas"); en
**2014-2015** casi todas las madres vienen como chilenas (164 y 257 extranjeras, frente a 8.886 en 2013). No usar
esas variables en esos años.

**Rendimiento.** Cualquier conteo sobre la tabla completa toma pocos segundos.

## Archivos

| Archivo | Descripción |
|---------|-------------|
| `demo.ipynb` | Autenticación, manifiesto, columnas, la dimensión de ocupación (y sus pares sin fila), una función para contar con cualquier corte (`nacimientos_por`), y cuatro casos: nacimientos por año y región 1992-2023, situación laboral y ocupación CIUO-88 de las madres, bajo peso y prematurez según la edad de la madre, e hijos de madres extranjeras |
