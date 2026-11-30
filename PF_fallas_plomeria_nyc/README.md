# Fallas de plomería en viviendas – Nueva York 2025

**Área:** Vivienda · **Materia:** Tópicos de Big Data · **Proyecto final**

**Integrantes:**
- Miguel Ángel Chávez Elías
- Saulo Francisco Michell Romero Díaz

## Planteamiento del problema
¿Cómo variaron los problemas de plomería en 2025 y qué relación territorial guardan con las violaciones de mantenimiento?

## Objetivos
1. Analizar la variación mensual de las quejas de plomería en 2025.
2. Identificar los distritos comunitarios con más quejas.
3. Clasificar las violaciones de mantenimiento por tipo y gravedad (clase A, B, C).
4. Comparar quejas y violaciones por distrito y medir su relación (correlación de Pearson).

## Fuentes de datos
| Fuente | Enlace | Filtro | Registros |
|---|---|---|---|
| NYC 311 Service Requests | https://data.cityofnewyork.us/d/erm2-nwe9 | `complaint_type = PLUMBING`, creadas en 2025 | 69,559 |
| HPD Housing Maintenance Code Violations | https://data.cityofnewyork.us/d/wvxf-dwi5 | Inspección en 2025 | 917,974 |

Periodo: 01/01/2025 – 31/12/2025. Llave territorial común: borough + distrito comunitario (ej. `BROOKLYN 05`).

## Arquitectura
```
API NYC Open Data ──► Volumen raw (CSV) ──► Bronze (Delta) ──► Silver (limpias) ──► Gold (4 tablas) ──► CSV ──► Tableau
                      └──────────────────── Databricks: PySpark + SQL ────────────────────┘
```
- **Almacenamiento:** Unity Catalog → catálogo `workspace`, esquema `plomeria`, volumen `raw`, tablas Delta.
- **Procesamiento:** batch con PySpark y SQL (arquitectura Lakehouse, capas bronze → silver → gold).
- **Visualización:** Tableau Public con los datos ya agregados en Databricks.

## Estructura de la carpeta
```
PF_fallas_plomeria_nyc/
├── notebooks/      Notebook de Databricks exportado (.ipynb y .html)
├── tableau/        4 CSV gold y el libro de Tableau (.twbx)
├── presentacion/   Presentación del proyecto
├── data/           (ignorada por Git) datos crudos locales
├── requirements.txt
└── README.md
```

## Tablas analíticas (gold)
| Tabla | Visualización | Filas |
|---|---|---|
| `gold_quejas_mes` | 1. Quejas por mes | 440 |
| `gold_top_distritos` | 2. Distritos con más quejas | 59 |
| `gold_tipos_violacion` | 3. Tipos de violación | 1,925 |
| `gold_comparacion_distrital` | 4. Comparación distrital | 59 |

## Principales hallazgos
- Las quejas son estacionales: máximo en enero (7,409) y mínimo en agosto (4,747).
- El Bronx concentra 7 de los 15 distritos con más quejas; Manhattan 12 encabeza con 3,971.
- 124,661 violaciones son de plomería y agua (13.6%); el 30.2% son clase C (inmediatamente peligrosas).
- Correlación de Pearson entre quejas y violaciones de plomería por distrito: **r = 0.967** (R² = 0.935, p < 0.0001).
- Los picos de violaciones de junio (plagas) y noviembre (administrativas) son emisiones masivas ajenas a la plomería; por eso la comparación usa violaciones de plomería.

**Limitación:** correlación no implica causalidad. HPD suele inspeccionar a raíz de quejas al 311, y los conteos no están normalizados por población o viviendas.

## Dashboard
Tableau Public: https://public.tableau.com/views/Libro1_17960565149820/Dashboard1

## Cómo reproducir
1. Importar el notebook de `notebooks/` en Databricks (Free Edition) y ejecutar las celdas en orden. La ingesta descarga los datos directamente de la API.
2. Descargar los CSV de `/Volumes/workspace/plomeria/raw/tableau/` y abrirlos en Tableau Public.
3. Entorno local (opcional):
   ```powershell
   py -m venv .venv
   .venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```
