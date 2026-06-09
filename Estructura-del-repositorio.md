# Estructura del repositorio

## Propósito de la estructura

La estructura del repositorio fue diseñada para mantener orden, trazabilidad y reproducibilidad durante el desarrollo del proyecto **Análisis global de la industria fitness y gimnasios 2000-2026**.

Cada carpeta y archivo cumple una función específica dentro del flujo de trabajo. Esta organización permite separar datos originales, datos procesados, notebooks, documentación, resultados, reportes, evidencias y automatizaciones.

El objetivo principal de esta estructura es evitar desorden técnico, facilitar la colaboración entre integrantes y permitir que el proyecto pueda ser reproducido en otros entornos sin depender de rutas locales o configuraciones personales.

Durante la **Fase 1**, la estructura permitió organizar la definición inicial del proyecto, el notebook base, el dataset original, el README, las dependencias, el mapa conceptual y las primeras evidencias.

Durante la **Fase 2**, la estructura se amplía para incorporar el notebook de obtención, limpieza y transformación, el dataset procesado, las evidencias de Fase 2 y la validación automática del nuevo pipeline de datos.

---

## Arquitectura actual del repositorio

La estructura actual del repositorio es la siguiente:

```text
gym-fitness-analytics/
│
├── README.md
├── requirements.txt
├── .gitignore
├── .gitattributes
│
├── .github/
│   └── workflows/
│       ├── main.yml
│       └── ai-pr-summary.yml
│
├── data/
│   ├── raw/
│   │   └── clean_gym_data.csv
│   └── processed/
│       ├── .gitkeep
│       └── gym_data_processed.csv
│
├── notebooks/
│   ├── F1_Definicion.ipynb
│   ├── F1_Definicion_v2.ipynb
│   └── F2_Limpieza_Transformacion.ipynb
│
├── src/
│   └── .gitkeep
│
├── outputs/
│   ├── figures/
│   │   └── .gitkeep
│   └── tables/
│       └── .gitkeep
│
├── docs/
│   └── mapa_conceptual.pdf
│
└── reports/
    ├── fase1/
    │   ├── informe_tecnico_fase1.pdf
    │   └── evidencias/
    │
    └── fase2/
        ├── informe_tecnico_fase2.pdf
        └── evidencias/
```

---

## Descripción de archivos principales

| Archivo | Función |
|---|---|
| `README.md` | Documento principal del repositorio. Resume el proyecto, problemática, objetivos, dataset, herramientas, estructura, reproducibilidad, ramas, CI/CD, GitHub Models y avances por fase. |
| `requirements.txt` | Archivo que declara las dependencias necesarias para instalar el entorno de ejecución. |
| `.gitignore` | Define qué archivos o carpetas no deben ser incluidos en el control de versiones. |
| `.gitattributes` | Permite configurar el tratamiento de ciertos archivos dentro de Git, por ejemplo finales de línea LF. |

---

## Descripción de carpetas principales

| Carpeta | Función |
|---|---|
| `.github/workflows/` | Contiene los workflows de GitHub Actions utilizados para CI/CD y GitHub Models. |
| `data/raw/` | Contiene el dataset original sin modificaciones. |
| `data/processed/` | Contiene versiones limpias o transformadas del dataset generadas durante la Fase 2. |
| `notebooks/` | Contiene notebooks reproducibles del análisis. |
| `src/` | Guardará scripts reutilizables en fases futuras. |
| `outputs/figures/` | Guardará gráficos generados durante el análisis. |
| `outputs/tables/` | Guardará tablas derivadas del análisis. |
| `docs/` | Contiene documentos de apoyo, mapa conceptual y referencias técnicas. |
| `reports/fase1/` | Contiene informe técnico, anexos y evidencias de la Fase 1. |
| `reports/fase2/` | Contiene informe técnico, anexos y evidencias de la Fase 2. |

---

## Carpeta `.github/workflows/`

Esta carpeta contiene los archivos de automatización del proyecto.

Actualmente se consideran dos workflows principales:

```text
.github/workflows/main.yml
.github/workflows/ai-pr-summary.yml
```

### `main.yml`

Este archivo contiene el workflow principal de validación automática del proyecto. Su función es verificar que la estructura del repositorio sea correcta, que las dependencias puedan instalarse, que el dataset original exista, que pueda cargarse con Pandas, que las columnas principales estén presentes, que los notebooks puedan ejecutarse mediante `nbconvert` y que el dataset procesado de Fase 2 sea generado correctamente.

En Fase 2, este workflow valida además:

- Existencia de `notebooks/F2_Limpieza_Transformacion.ipynb`.
- Ejecución automática del notebook Fase 2.
- Generación de `data/processed/gym_data_processed.csv`.
- Carga del dataset procesado.
- Presencia de columnas derivadas creadas durante Fase 2.

### `ai-pr-summary.yml`

Este archivo contiene el workflow de apoyo basado en GitHub Models. Su función es generar un resumen automático de los Pull Requests, indicando el tipo de cambio, archivos modificados, impacto técnico, riesgos y validaciones recomendadas.

Este workflow complementa la revisión técnica porque documenta automáticamente los cambios realizados en ramas `feature/` antes de integrarlos a `main`.

---

## Carpeta `data/`

La carpeta `data/` contiene los datos utilizados en el proyecto.

Se divide en:

```text
data/raw/
data/processed/
```

### `data/raw/`

Contiene el archivo original:

```text
data/raw/clean_gym_data.csv
```

Esta carpeta debe conservar el dataset sin modificaciones. Su propósito es mantener una fuente original estable para que cualquier transformación futura pueda ser comparada y reproducida.

El archivo ubicado en `data/raw/` se considera la fuente base del proyecto. Por eso, las transformaciones no se aplican directamente sobre este archivo, sino sobre una copia de trabajo dentro de los notebooks.

### `data/processed/`

Esta carpeta contiene versiones limpias, transformadas o preparadas del dataset.

Durante la Fase 2 se genera el archivo:

```text
data/processed/gym_data_processed.csv
```

Este archivo corresponde al resultado del notebook:

```text
notebooks/F2_Limpieza_Transformacion.ipynb
```

La separación entre `raw` y `processed` permite mantener trazabilidad entre la fuente original y las versiones derivadas.

| Archivo | Descripción |
|---|---|
| `data/raw/clean_gym_data.csv` | Dataset original sin modificaciones. |
| `data/processed/gym_data_processed.csv` | Dataset procesado generado en Fase 2. |
| `data/processed/.gitkeep` | Archivo auxiliar para mantener la carpeta en Git cuando está vacía. |

---

## Carpeta `notebooks/`

La carpeta `notebooks/` contiene los notebooks del proyecto.

Actualmente se consideran los siguientes archivos:

```text
notebooks/F1_Definicion.ipynb
notebooks/F1_Definicion_v2.ipynb
notebooks/F2_Limpieza_Transformacion.ipynb
```

### `F1_Definicion.ipynb`

Corresponde al notebook inicial de Fase 1. Documenta la problemática, objetivos, preguntas de análisis, descripción del dataset, carga inicial, revisión de estructura y primeras decisiones metodológicas.

### `F1_Definicion_v2.ipynb`

Corresponde a una versión complementaria o mejorada del notebook de Fase 1. Integra mayor documentación metodológica, validaciones adicionales, relación con CI/CD, GitHub Models y proyección hacia fases posteriores.

### `F2_Limpieza_Transformacion.ipynb`

Corresponde al notebook principal de Fase 2. Implementa el pipeline de obtención, limpieza, depuración, transformación, validación y exportación del dataset procesado.

Este notebook toma como entrada:

```text
data/raw/clean_gym_data.csv
```

y genera como salida:

```text
data/processed/gym_data_processed.csv
```

---

## Carpeta `src/`

La carpeta `src/` está destinada a almacenar scripts reutilizables en fases futuras.

Actualmente se mantiene con:

```text
src/.gitkeep
```

Su uso proyectado incluye:

- Funciones de limpieza reutilizables.
- Funciones de transformación.
- Funciones de visualización.
- Funciones auxiliares para carga y validación de datos.
- Scripts de análisis o procesamiento que puedan separarse del notebook.

En Fase 2, las funciones principales se encuentran dentro del notebook `F2_Limpieza_Transformacion.ipynb`. En fases posteriores, estas funciones podrían trasladarse a `src/` para mejorar la modularidad del proyecto.

---

## Carpeta `outputs/`

La carpeta `outputs/` está destinada a almacenar resultados generados durante el análisis.

Se divide en:

```text
outputs/figures/
outputs/tables/
```

### `outputs/figures/`

Esta carpeta almacenará gráficos generados durante el análisis exploratorio o visualizaciones finales.

Ejemplos de posibles salidas:

```text
outputs/figures/evolucion_membresias.png
outputs/figures/penetracion_por_region.png
outputs/figures/pib_vs_penetracion.png
```

### `outputs/tables/`

Esta carpeta almacenará tablas derivadas del análisis.

Ejemplos de posibles salidas:

```text
outputs/tables/resumen_por_region.csv
outputs/tables/top_paises_membresias.csv
outputs/tables/comparacion_periodos.csv
```

Esta separación permite diferenciar los datos originales, los datos procesados y los productos analíticos derivados.

---

## Carpeta `docs/`

La carpeta `docs/` contiene documentos de apoyo del proyecto.

Actualmente incluye:

```text
docs/mapa_conceptual.pdf
```

El mapa conceptual permite representar visualmente la relación entre problemática, dataset, herramientas científicas, flujo reproducible, documentación, control de versiones, CI/CD y evidencias.

En fases posteriores, esta carpeta también puede almacenar:

- Diagramas del pipeline.
- Documentación técnica adicional.
- Material complementario.
- Referencias metodológicas.
- Capturas o esquemas explicativos.

---

## Carpeta `reports/`

La carpeta `reports/` contiene informes técnicos y evidencias del proyecto.

Se organiza por fases:

```text
reports/
├── fase1/
└── fase2/
```

### `reports/fase1/`

Esta carpeta contiene los productos formales de la Fase 1.

Ejemplos:

```text
reports/fase1/informe_tecnico_fase1.pdf
reports/fase1/evidencias/
```

Las evidencias de Fase 1 pueden incluir capturas del repositorio, notebook ejecutado, README, GitHub Actions, Pull Requests, GitHub Models y mapa conceptual.

### `reports/fase2/`

Esta carpeta contiene los productos formales de la Fase 2.

Ejemplos:

```text
reports/fase2/informe_tecnico_fase2.pdf
reports/fase2/evidencias/
```

Las evidencias de Fase 2 pueden incluir capturas del notebook de limpieza, diagnóstico inicial, validación de columnas, revisión de nulos, revisión de duplicados, variables derivadas, exportación del dataset procesado, GitHub Actions y Pull Request de Fase 2.

---

## Relación entre carpetas y flujo reproducible

La estructura del repositorio se relaciona directamente con el flujo reproducible del proyecto.

| Etapa del flujo | Carpeta o archivo asociado |
|---|---|
| Definición del problema | `README.md`, Wiki, `notebooks/F1_Definicion.ipynb` |
| Dataset original | `data/raw/clean_gym_data.csv` |
| Exploración inicial | `notebooks/F1_Definicion.ipynb`, `notebooks/F1_Definicion_v2.ipynb` |
| Limpieza y transformación | `notebooks/F2_Limpieza_Transformacion.ipynb` |
| Dataset procesado | `data/processed/gym_data_processed.csv` |
| Resultados gráficos | `outputs/figures/` |
| Resultados tabulares | `outputs/tables/` |
| Documentación técnica | `README.md`, Wiki, `docs/` |
| Informes y evidencias | `reports/fase1/`, `reports/fase2/` |
| Automatización | `.github/workflows/` |
| Código reutilizable futuro | `src/` |

---

## Relación entre estructura y trazabilidad

La trazabilidad del proyecto se logra al separar claramente los elementos del flujo de trabajo.

| Elemento | Cómo aporta trazabilidad |
|---|---|
| `data/raw/` | Conserva la fuente original sin modificaciones. |
| `data/processed/` | Guarda resultados de limpieza y transformación. |
| `notebooks/` | Documenta código, decisiones y resultados intermedios. |
| `reports/` | Organiza evidencias e informes por fase. |
| `.github/workflows/` | Registra automatizaciones de validación. |
| `README.md` | Resume el estado general del proyecto. |
| Wiki | Explica en detalle decisiones metodológicas y técnicas. |
| Git commits | Registran cambios específicos en el tiempo. |
| Pull Requests | Permiten revisar cambios antes de integrarlos. |

---

## Relación con Fase 1

Durante la Fase 1, la estructura permitió organizar:

- Dataset original.
- Notebook inicial.
- README.
- Dependencias.
- Mapa conceptual.
- Informe técnico.
- Evidencias.
- Workflow de CI/CD.
- Workflow de GitHub Models.

El foco de Fase 1 fue construir la base técnica del proyecto y dejar preparada la estructura para fases posteriores.

---

## Relación con Fase 2

Durante la Fase 2, la estructura se amplía para incluir:

- Notebook de limpieza y transformación.
- Dataset procesado.
- Carpeta de evidencias Fase 2.
- Informe técnico de Fase 2.
- Validaciones adicionales en CI/CD.
- Documentación ampliada en Wiki.
- Actualización del README.

El foco de Fase 2 es preparar técnicamente el dataset para análisis posteriores, manteniendo trazabilidad entre el archivo original y el archivo procesado.

---

## Buenas prácticas de organización

Para mantener el repositorio ordenado, se recomienda:

- No guardar archivos temporales innecesarios.
- No modificar directamente archivos en `data/raw/`.
- Guardar datos transformados en `data/processed/`.
- Usar nombres de archivo claros y sin caracteres especiales.
- Evitar espacios, tildes y letras `ñ` en nombres de archivos.
- Mantener notebooks dentro de `notebooks/`.
- Guardar evidencias por fase dentro de `reports/`.
- Usar commits descriptivos.
- Validar cambios mediante Pull Requests.
- Confirmar que GitHub Actions pase antes de fusionar a `main`.

---

## Resultado esperado de la estructura

La estructura del repositorio debe permitir que cualquier integrante pueda:

- Identificar rápidamente el propósito de cada carpeta.
- Ubicar el dataset original.
- Ubicar el dataset procesado.
- Ejecutar notebooks por fase.
- Revisar documentación técnica.
- Encontrar informes y evidencias.
- Reproducir el flujo desde datos originales hasta datos procesados.
- Validar automáticamente el proyecto mediante GitHub Actions.
- Continuar el trabajo en fases posteriores sin desorden técnico.

Esta organización convierte al repositorio en una base técnica clara, trazable y escalable para el desarrollo completo del proyecto ABP.