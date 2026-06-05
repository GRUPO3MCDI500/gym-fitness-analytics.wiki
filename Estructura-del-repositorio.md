# Estructura del repositorio

## Propósito de la estructura

La estructura del repositorio fue diseñada para mantener orden, trazabilidad y reproducibilidad durante el desarrollo del proyecto **Análisis global de la industria fitness y gimnasios 2000-2026**.

Cada carpeta y archivo cumple una función específica dentro del flujo de trabajo. Esta organización permite separar datos originales, datos procesados, notebooks, documentación, resultados, reportes, evidencias y automatizaciones.

El objetivo principal de esta estructura es evitar desorden técnico, facilitar la colaboración entre integrantes y permitir que el proyecto pueda ser reproducido en otros entornos sin depender de rutas locales o configuraciones personales.

---

## Arquitectura actual del repositorio

La estructura base del repositorio es la siguiente:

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
│       └── .gitkeep
│
├── notebooks/
│   └── F1_Definicion.ipynb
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
    └── fase1/
        └── informe_tecnico_fase1.pdf
```

---

## Descripción de archivos principales

| Archivo | Función |
|---|---|
| `README.md` | Documento principal del repositorio. Resume el proyecto, problemática, objetivos, dataset, herramientas, estructura, reproducibilidad, ramas, CI/CD y GitHub Models. |
| `requirements.txt` | Archivo que declara las dependencias necesarias para instalar el entorno de ejecución. |
| `.gitignore` | Define qué archivos o carpetas no deben ser incluidos en el control de versiones. |
| `.gitattributes` | Permite configurar el tratamiento de ciertos archivos dentro de Git. |

---

## Descripción de carpetas principales

| Carpeta | Función |
|---|---|
| `.github/workflows/` | Contiene los workflows de GitHub Actions utilizados para CI/CD y GitHub Models. |
| `data/raw/` | Contiene el dataset original sin modificaciones. |
| `data/processed/` | Guardará versiones limpias o transformadas del dataset en fases posteriores. |
| `notebooks/` | Contiene notebooks reproducibles del análisis. |
| `src/` | Guardará scripts reutilizables en fases futuras. |
| `outputs/figures/` | Guardará gráficos generados durante el análisis. |
| `outputs/tables/` | Guardará tablas derivadas del análisis. |
| `docs/` | Contiene documentos de apoyo, mapa conceptual y referencias técnicas. |
| `reports/fase1/` | Contiene el informe técnico, anexos y evidencias de la Fase 1. |

---

## Carpeta `.github/workflows/`

Esta carpeta contiene los archivos de automatización del proyecto.

Actualmente se consideran dos workflows principales:

```text
.github/workflows/main.yml
.github/workflows/ai-pr-summary.yml
```

### `main.yml`

Este archivo contiene el workflow principal de validación automática del proyecto. Su función es verificar que la estructura del repositorio sea correcta, que las dependencias puedan instalarse, que el dataset exista, que pueda cargarse con Pandas y que el notebook pueda ejecutarse mediante `nbconvert`.

### `ai-pr-summary.yml`

Este archivo contiene el workflow de apoyo basado en GitHub Models. Su función es generar un resumen automático de los Pull Requests, indicando el tipo de cambio, archivos modificados, impacto técnico, riesgos y validaciones recomendadas.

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

### `data/processed/`

Esta carpeta se utilizará en fases posteriores para almacenar versiones limpias o transformadas del dataset.

Ejemplos de posibles archivos futuros:

```text
data/processed/gym_data_clean.csv
data/processed/gym_data_by_region.csv
data/processed/gym_data_pre_post_covid.csv
```

La separación entre `raw` y `processed` permite mantener trazabilidad entre la fuente original y las versiones derivadas.

---

## Carpeta `notebooks/`

La carpeta `notebooks/` contiene los notebooks del proyecto.

Actualmente el archivo principal es:

```text
notebooks/F1_Definicion.ipynb
```

Este notebook documenta la problemática, objetivos, preguntas de análisis, descripción del dataset, carga inicial, revisión de estructura y primeras decisiones metodológicas.

El notebook se ejecuta automáticamente dentro del workflow principal de GitHub Actions, lo que permite validar que el archivo no dependa únicamente del entorno local de un integrante.

---

## Carpeta `src/`

La carpeta `src/` está destinada a scripts reutilizables en fases posteriores.

Actualmente puede contener un archivo `.gitkeep` para mantener la carpeta dentro del repositorio.

En fases futuras podría incluir scripts como:

```text
src/load_data.py
src/clean_data.py
src/visualizations.py
src/utils.py
```

El uso de `src/` permitirá separar funciones reutilizables del notebook, evitando duplicación de código y facilitando mantenimiento.

---

## Carpeta `outputs/`

La carpeta `outputs/` almacena resultados generados por el análisis.

Se divide en:

```text
outputs/figures/
outputs/tables/
```

### `outputs/figures/`

Se utilizará para guardar gráficos generados durante el análisis.

Ejemplos futuros:

```text
outputs/figures/memberships_by_year.png
outputs/figures/gym_penetration_by_region.png
outputs/figures/gdp_vs_gym_penetration.png
```

### `outputs/tables/`

Se utilizará para guardar tablas derivadas del análisis.

Ejemplos futuros:

```text
outputs/tables/summary_by_region.csv
outputs/tables/top_countries_memberships.csv
outputs/tables/missing_values_report.csv
```

Separar resultados en `outputs/` permite mantenerlos diferenciados del dataset original y del código.

---

## Carpeta `docs/`

La carpeta `docs/` contiene documentación de apoyo.

Actualmente puede incluir:

```text
docs/mapa_conceptual.pdf
```

En fases posteriores también puede contener:

```text
docs/referencias.md
docs/criterios_limpieza.md
docs/bitacora_decisiones.md
```

Esta carpeta permite mantener documentos técnicos complementarios que no necesariamente forman parte del informe final, pero sí apoyan la trazabilidad del proyecto.

---

## Carpeta `reports/`

La carpeta `reports/` contiene informes, anexos y evidencias del proyecto.

Actualmente se considera:

```text
reports/fase1/
```

Dentro de esta carpeta se deben guardar elementos como:

```text
reports/fase1/informe_tecnico_fase1.pdf
reports/fase1/evidencias/
```

Ejemplos de evidencias:

```text
reports/fase1/evidencias/github_actions_ok.png
reports/fase1/evidencias/notebook_ejecutado.png
reports/fase1/evidencias/resumen_github_models.png
reports/fase1/evidencias/historial_commits.png
```

Esta organización facilita ubicar los elementos que respaldan el avance presentado en la Fase 1.

---

## Uso de `.gitkeep`

Algunas carpetas pueden contener archivos `.gitkeep`.

Git no registra carpetas vacías. Por eso, cuando se necesita mantener una carpeta dentro del repositorio aunque aún no tenga contenido real, se utiliza un archivo `.gitkeep`.

Ejemplos:

```text
data/processed/.gitkeep
src/.gitkeep
outputs/figures/.gitkeep
outputs/tables/.gitkeep
```

Estos archivos pueden mantenerse hasta que las carpetas tengan contenido propio.

---

## Justificación de la estructura

La estructura del repositorio fue definida para responder a tres necesidades principales:

### 1. Orden técnico

Cada archivo tiene una ubicación específica. Esto evita mezclar datos, notebooks, reportes y resultados en una misma carpeta.

### 2. Reproducibilidad

El uso de rutas relativas, carpetas estables y dependencias declaradas permite que el proyecto pueda ejecutarse en distintos equipos o en GitHub Actions.

### 3. Trazabilidad

La separación entre datos originales, datos procesados, código, resultados y evidencias permite reconstruir el proceso de análisis desde la fuente inicial hasta los productos finales.

---

## Relación con GitHub Actions

La estructura del repositorio también es importante para el workflow de CI/CD.

El archivo `.github/workflows/main.yml` valida la existencia de elementos clave como:

```text
README.md
requirements.txt
data/raw/clean_gym_data.csv
notebooks/F1_Definicion.ipynb
data/
notebooks/
docs/
reports/
```

Si alguno de estos elementos falta, el workflow falla. Esto permite detectar errores tempranos en la organización del proyecto.

---

## Relación con el notebook

El notebook `F1_Definicion.ipynb` carga el dataset usando una ruta relativa:

```python
from pathlib import Path

DATA_PATH = Path("../data/raw/clean_gym_data.csv")
```

Esto funciona porque el notebook está ubicado en:

```text
notebooks/
```

y el dataset en:

```text
data/raw/
```

Por esta razón, respetar la estructura del repositorio es necesario para que el notebook pueda ejecutarse correctamente tanto localmente como en GitHub Actions.

---

## Relación con la documentación científica

La estructura también facilita documentar decisiones y resultados:

| Elemento | Documentación asociada |
|---|---|
| `README.md` | Resumen general del proyecto. |
| Wiki | Explicación técnica ampliada. |
| `notebooks/` | Código, resultados y narrativa metodológica. |
| `docs/` | Documentos de apoyo y mapa conceptual. |
| `reports/` | Informe formal y evidencias. |
| `.github/workflows/` | Validaciones automáticas y documentación de procesos. |

---

## Criterios para mantener la estructura

Para mantener el repositorio ordenado, se deben seguir estos criterios:

- No guardar datasets modificados en `data/raw/`.
- No guardar archivos temporales del sistema.
- No subir archivos innecesarios generados por Jupyter o Python.
- Guardar notebooks únicamente en `notebooks/`.
- Guardar gráficos en `outputs/figures/`.
- Guardar tablas en `outputs/tables/`.
- Guardar informes y evidencias en `reports/`.
- Documentar cambios relevantes en README, Wiki o notebook.
- Usar commits descriptivos cuando se agreguen o modifiquen archivos importantes.

---

## Resultado esperado

Con esta estructura, cualquier integrante del equipo debería poder:

- Clonar el repositorio.
- Identificar rápidamente el dataset.
- Abrir el notebook principal.
- Instalar dependencias desde `requirements.txt`.
- Ejecutar el notebook.
- Revisar documentación en README y Wiki.
- Ver evidencias en `reports/fase1/`.
- Comprender cómo se validan cambios mediante GitHub Actions.

Esta organización constituye la base técnica del flujo reproducible del proyecto.