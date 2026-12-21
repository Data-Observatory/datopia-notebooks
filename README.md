# Datopia Notebooks

[![Licencia](https://img.shields.io/badge/licencia-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.10%2B-blue.svg)]()
[![Datasets](https://img.shields.io/badge/datasets-10-green.svg)]()
[![Actualización](https://img.shields.io/badge/actualización-diaria-brightgreen.svg)]()
[![Región](https://img.shields.io/badge/AWS-us--west--2-orange.svg)]()

Notebooks públicos de acceso y análisis de datos del **Datopia Lakehouse**, operado por
[Data Observatory](https://dataobservatory.net).

Los datos se consumen directamente desde S3 con credenciales temporales, sin descarga de archivos,
sin infraestructura propia. Compatible con Google Colab y entornos locales.

---

## Datasets disponibles

| Categoría | Fuente | Cobertura | Notebook |
|---|---|---|---|
| Transporte | DTPM — transporte público RM: posiciones GPS de RED Movilidad y horarios/recorridos GTFS | Posiciones: sep 2025 → hoy (diario; sin datos 2026-07-07 a 2026-08-27). GTFS: 2014 → hoy (todos los feeds; revisión diaria) | Posiciones GPS: [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Data-Observatory/datopia-notebooks/blob/main/notebooks/transporte/dtpm/posiciones.ipynb)<br>GTFS: [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Data-Observatory/datopia-notebooks/blob/main/notebooks/transporte/dtpm/demo.ipynb) |
| Medio físico | SINCA (calidad del aire) | 1971 → hoy (+200 estaciones) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Data-Observatory/datopia-notebooks/blob/main/notebooks/medio-fisico/sinca/demo.ipynb) |
| Salud | DEIS — Resumen Estadístico Mensual (REM) | 2009 → hoy (mensual, red pública) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Data-Observatory/datopia-notebooks/blob/main/notebooks/salud/deis-rem/demo.ipynb) |
| Salud | DEIS — Atenciones de Urgencia | 2008 → hoy (diario, red pública) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Data-Observatory/datopia-notebooks/blob/main/notebooks/salud/deis-atenciones-urgencia/demo.ipynb) |
| Salud | DEIS — Egresos Hospitalarios (microdatos) | 2001 → 2025 (anual, establecimientos públicos y privados) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Data-Observatory/datopia-notebooks/blob/main/notebooks/salud/deis-egresos-hospitalarios/demo.ipynb) |
| Salud | DEIS — Defunciones (microdatos, CIE-9 y CIE-10) | 1990 → hoy (oficiales hasta 2023, después preliminares semanales) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Data-Observatory/datopia-notebooks/blob/main/notebooks/salud/deis-defunciones/demo.ipynb) |
| Salud | DEIS — Defunciones Fetales (microdatos) | 2001 → 2023 (anual) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Data-Observatory/datopia-notebooks/blob/main/notebooks/salud/deis-defunciones-fetales/demo.ipynb) |
| Salud | DEIS — Nacimientos (microdatos) | 1992 → 2023 (anual) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Data-Observatory/datopia-notebooks/blob/main/notebooks/salud/deis-nacimientos/demo.ipynb) |
| Sociología | INE — Censos de Población y Vivienda | Censos 2017 y 2024 (microdatos por vivienda, hogar y persona) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Data-Observatory/datopia-notebooks/blob/main/notebooks/sociologia/ine/demo.ipynb) |
| Geografía social | SUBDERE — División Político Administrativa (límites comunales) | Fotos de 2000-05-08 a 2018-09-06 (346 comunas, 16 regiones) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Data-Observatory/datopia-notebooks/blob/main/notebooks/geografia-social/subdere/demo.ipynb) |
| Geografía social | OpenStreetMap — Chile: puntos de interés, edificios y direcciones, calles, ferrocarriles y red eléctrica, uso de suelo, cobertura natural, áreas protegidas y cursos de agua (© OpenStreetMap contributors, ODbL 1.0) | Fotos anuales desde 2014, mensuales desde 2026-09 (mensual), más los cambios entre fotos. Cuatro notebooks en la carpeta | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Data-Observatory/datopia-notebooks/blob/main/notebooks/geografia-social/osm/demo.ipynb) |
| Geografía social | SII — Catastro de bienes raíces: predios, puntos de rol, áreas homogéneas (valor unitario de suelo) y registro oficial de roles (avalúo fiscal) | Cartografía del semestre vigente (semestral); registro de roles desde 2018-01-01 (18 semestres) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Data-Observatory/datopia-notebooks/blob/main/notebooks/geografia-social/sii/demo.ipynb) |
| Interoperabilidad | Aire y salud — demo de interoperabilidad (SINCA × DEIS REM × INE Censos × SUBDERE) | Aire: 1971 → hoy (diario). Salud: 2009 → hoy (mensual). Población: censo 2024 | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Data-Observatory/datopia-notebooks/blob/main/notebooks/interoperabilidad/aire-salud/demo.ipynb) |

El catálogo de notebooks está disponible en formato JSON (ES/EN) en
[`index.json`](index.json), también en
`https://raw.githubusercontent.com/Data-Observatory/datopia-notebooks/main/index.json`.

---

## Cómo usar

### Google Colab

Haz clic en el badge **Abrir en Colab** de la tabla anterior. Solo necesitas tus credenciales de
acceso al Lakehouse. Las dependencias se instalan automáticamente.

### Local

```bash
git clone https://github.com/Data-Observatory/datopia-notebooks.git
cd datopia-notebooks
cp config.example.json config.json   # completar con tus credenciales
pip install duckdb requests pandas matplotlib
jupyter notebook
```

`config.json` nunca se commitea (está en `.gitignore`).

---

## Requisitos

| Paquete | Versión mínima | Uso |
|---|---|---|
| `duckdb` | 0.10+ | Consultas SQL sobre Parquet en S3 |
| `requests` | 2.28+ | Autenticación contra la API |
| `pandas` | 1.5+ | Manipulación de resultados |
| `matplotlib` | 3.5+ | Visualizaciones |

---

## Arquitectura

```
Google Colab / Jupyter local
        │
        ▼
  API de Datopia (HTTPS)
  ├── POST /auth/login          → JWT access token
  └── POST /auth/session/s3    → credenciales STS temporales (1 h)
        │
        ▼
  Amazon S3  (us-west-2)
  └── s3://do-datopia/
      └── categoria=transporte/pais=cl/fuente=dtpm/...
              └── year=YYYY/month=MM/day=DD/part-N.parquet
```

DuckDB lee los archivos Parquet directamente desde S3 usando las credenciales STS.
No se descarga ningún archivo localmente.

---

## Acceso

Los notebooks requieren una cuenta en el Datopia Lakehouse.
Para solicitar acceso, contacta a [Data Observatory](https://dataobservatory.net).

---

## Licencia

[MIT](LICENSE) · Datos servidos por Data Observatory
