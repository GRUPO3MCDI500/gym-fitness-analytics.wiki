# Dataset y variables

## Dataset utilizado

El proyecto utiliza el dataset **World Gym & Fitness Trends 2000-2026**, disponible en formato CSV bajo el archivo `clean_gym_data.csv`.

Este conjunto de datos contiene información relacionada con la industria fitness y gimnasios a nivel internacional. Incluye variables asociadas a membresías de gimnasio, participación fitness, ingresos del sector, cantidad de gimnasios, penetración de gimnasios, economía, urbanización, obesidad e inactividad física.

El dataset permite estudiar la evolución global del sector fitness y analizar posibles relaciones entre el crecimiento de la industria, las condiciones económicas de los países, el acceso a servicios fitness y ciertos indicadores de salud pública.

---

## Ubicación del dataset en el repositorio

El archivo principal del dataset se almacena en la siguiente ruta:

```text
data/raw/clean_gym_data.csv
```

La carpeta `data/raw/` se utiliza para conservar el dataset original sin modificaciones. Esta decisión permite proteger la fuente base del análisis y evita que el archivo original sea alterado accidentalmente durante las fases posteriores del proyecto.

En caso de realizar transformaciones, limpieza o generación de nuevas versiones del dataset, estas deberán guardarse en:

```text
data/processed/
```

De esta forma se mantiene una separación clara entre:

| Tipo de dato | Ubicación | Propósito |
|---|---|---|
| Dato original | `data/raw/` | Mantener la fuente inicial sin modificaciones. |
| Dato procesado | `data/processed/` | Guardar versiones limpias o transformadas en fases posteriores. |

---

## Descripción general del dataset

| Elemento | Descripción |
|---|---|
| Nombre del dataset | World Gym & Fitness Trends 2000-2026 |
| Archivo utilizado | `clean_gym_data.csv` |
| Fuente | Kaggle |
| Periodo de análisis | 2000-2026 |
| Unidad de análisis | Países y regiones |
| Formato | CSV |
| Carpeta del repositorio | `data/raw/` |
| Uso dentro del proyecto | Análisis exploratorio, comparación regional, análisis temporal y posible modelación predictiva en fases posteriores. |

---

## Variables principales

| Variable | Descripción |
|---|---|
| `country` | País registrado en el dataset. |
| `region` | Región geográfica asociada al país. |
| `year` | Año del registro. |
| `gym_memberships` | Cantidad de membresías de gimnasio registradas. |
| `fitness_participation_rate` | Tasa de participación de la población en actividades fitness. |
| `total_health_club_revenue_usd` | Ingresos totales de la industria fitness o clubes de salud, expresados en dólares. |
| `number_of_gyms` | Cantidad de gimnasios registrados. |
| `gym_penetration_rate` | Tasa de penetración de gimnasios en la población. |
| `urban_population_percentage` | Porcentaje de población urbana. |
| `obesity_rate` | Tasa de obesidad registrada. |
| `gdp_per_capita_usd` | Producto Interno Bruto per cápita expresado en dólares. |
| `population_total` | Población total del país. |
| `average_membership_cost_usd` | Costo promedio de membresía de gimnasio en dólares. |
| `insufficient_physical_activity_pct` | Porcentaje de población con actividad física insuficiente. |

---

## Dimensiones de análisis del dataset

Las variables del dataset permiten estudiar la problemática desde tres dimensiones principales: industria fitness, economía y salud pública.

### 1. Dimensión de industria fitness

Esta dimensión permite analizar el desarrollo del sector fitness y la disponibilidad de servicios asociados a gimnasios.

Variables relacionadas:

- `gym_memberships`
- `fitness_participation_rate`
- `total_health_club_revenue_usd`
- `number_of_gyms`
- `gym_penetration_rate`
- `average_membership_cost_usd`

Estas variables permiten responder preguntas como:

- ¿Cómo han evolucionado las membresías de gimnasio en el tiempo?
- ¿Qué países presentan mayor adopción de gimnasios?
- ¿Existe relación entre cantidad de gimnasios y participación fitness?
- ¿El costo promedio de membresía afecta la penetración de gimnasios?
- ¿Qué regiones concentran mayores ingresos del sector fitness?

---

### 2. Dimensión económica y territorial

Esta dimensión permite estudiar si las condiciones económicas y demográficas de los países se relacionan con el crecimiento de la industria fitness.

Variables relacionadas:

- `gdp_per_capita_usd`
- `urban_population_percentage`
- `population_total`
- `country`
- `region`
- `year`

Estas variables permiten responder preguntas como:

- ¿Existe relación entre PIB per cápita y tasa de penetración de gimnasios?
- ¿Los países con mayor urbanización presentan mayor acceso a gimnasios?
- ¿Existen diferencias importantes entre regiones?
- ¿La población total influye en la cantidad absoluta de gimnasios o membresías?
- ¿El crecimiento del sector fitness se comporta de forma similar entre países desarrollados y emergentes?

---

### 3. Dimensión de salud pública

Esta dimensión permite analizar indicadores asociados a salud y actividad física de la población.

Variables relacionadas:

- `obesity_rate`
- `insufficient_physical_activity_pct`
- `fitness_participation_rate`
- `gym_penetration_rate`

Estas variables permiten responder preguntas como:

- ¿Cómo se relaciona la obesidad con la participación fitness?
- ¿Existe relación entre inactividad física y penetración de gimnasios?
- ¿Los países con mayor participación fitness presentan menores niveles de actividad física insuficiente?
- ¿El crecimiento de la industria fitness se relaciona con mejoras en indicadores de salud pública?

---

## Relación entre variables y problemática

La problemática del proyecto se centra en comprender el crecimiento desigual de la industria fitness y gimnasios a nivel mundial entre 2000 y 2026.

El dataset es adecuado para abordar esta problemática porque combina variables de mercado, acceso, economía y salud pública. Esto permite analizar no solo el crecimiento del sector fitness, sino también los factores que podrían estar relacionados con dicho crecimiento.

| Relación posible | Variables involucradas | Propósito del análisis |
|---|---|---|
| Crecimiento del sector fitness en el tiempo | `year`, `gym_memberships`, `number_of_gyms`, `total_health_club_revenue_usd` | Observar tendencias temporales de la industria. |
| Acceso a gimnasios y condiciones económicas | `gym_penetration_rate`, `gdp_per_capita_usd`, `average_membership_cost_usd` | Evaluar si los países con mayor ingreso presentan mayor adopción de gimnasios. |
| Urbanización y disponibilidad de gimnasios | `urban_population_percentage`, `number_of_gyms`, `gym_penetration_rate` | Analizar si la concentración urbana se relaciona con mayor acceso fitness. |
| Salud pública y participación fitness | `obesity_rate`, `insufficient_physical_activity_pct`, `fitness_participation_rate` | Explorar vínculos entre actividad física, obesidad y participación en fitness. |
| Comparación regional | `region`, `country`, `year` | Identificar diferencias entre regiones y países. |

---

## Criterios iniciales de revisión del dataset

Durante la exploración inicial del dataset se revisarán los siguientes aspectos:

- Cantidad de filas y columnas.
- Nombres de columnas.
- Tipos de datos.
- Valores nulos.
- Registros duplicados.
- Rango de años disponibles.
- Cantidad de países representados.
- Cantidad de regiones representadas.
- Distribución temporal de los registros.
- Valores mínimos y máximos de variables numéricas.
- Posibles valores atípicos.
- Coherencia entre país, región y año.
- Consistencia de columnas esperadas.

Estas revisiones permiten conocer la estructura inicial del dataset antes de ejecutar procesos de limpieza, transformación o análisis.

---

## Validaciones técnicas actuales

Dentro del flujo de CI/CD, el dataset es validado automáticamente mediante GitHub Actions.

El workflow principal verifica que exista el archivo:

```text
data/raw/clean_gym_data.csv
```

Además, se comprueba que el archivo pueda cargarse correctamente con Pandas:

```python
import pandas as pd
from pathlib import Path

df = pd.read_csv(Path("data/raw/clean_gym_data.csv"))
```

También se valida que el dataset:

- Exista en la ruta esperada.
- Pueda ser leído por Python y Pandas.
- Contenga filas.
- Contenga columnas.
- Incluya las columnas principales esperadas.

---

## Columnas esperadas en la validación automática

El workflow de GitHub Actions revisa la presencia de las siguientes columnas:

```text
country
region
year
gym_memberships
fitness_participation_rate
total_health_club_revenue_usd
number_of_gyms
gym_penetration_rate
urban_population_percentage
obesity_rate
gdp_per_capita_usd
population_total
average_membership_cost_usd
insufficient_physical_activity_pct
```

Esta validación permite detectar errores tempranos si el archivo fue reemplazado, modificado o cargado con una estructura incorrecta.

---

## Criterios futuros de limpieza

En fases posteriores, la limpieza del dataset deberá considerar criterios explícitos y documentados.

Los principales criterios serán:

- No modificar directamente el archivo original ubicado en `data/raw/`.
- Guardar versiones procesadas en `data/processed/`.
- Documentar cada transformación aplicada en el notebook.
- Justificar cualquier eliminación de filas o columnas.
- Revisar si los valores nulos pueden imputarse o deben excluirse.
- Identificar valores atípicos antes de decidir su tratamiento.
- Validar rangos razonables para variables numéricas.
- Revisar consistencia temporal por país y año.
- Revisar coherencia entre país y región.
- Mantener trazabilidad entre dataset original y dataset procesado.

No se eliminarán registros o columnas sin justificar previamente el motivo técnico y el impacto sobre el análisis.

---

## Posibles transformaciones futuras

En fases posteriores del proyecto podrían generarse variables derivadas o versiones procesadas del dataset.

| Transformación | Propósito |
|---|---|
| Normalizar ingresos por población | Comparar países de distinto tamaño poblacional. |
| Calcular crecimiento anual de membresías | Medir evolución del sector fitness por país. |
| Crear categorías de ingreso según PIB per cápita | Comparar países por nivel económico. |
| Agrupar años en periodos pre-COVID, COVID y post-COVID | Analizar impacto temporal de la pandemia. |
| Calcular indicadores por región | Comparar comportamiento entre zonas geográficas. |
| Detectar valores atípicos | Identificar países o años con comportamientos extremos. |

Estas transformaciones deberán registrarse en el notebook y, si generan nuevos archivos, almacenarse en `data/processed/`.

---

## Riesgos y limitaciones iniciales del dataset

El dataset puede presentar algunos desafíos metodológicos que deben considerarse antes de interpretar resultados.

### Riesgos identificados

- Puede contener datos estimados o modelados para años recientes.
- La calidad de la información puede variar entre países.
- Las variables económicas y de salud pública pueden provenir de distintas fuentes.
- Pueden existir valores atípicos asociados al periodo COVID-19.
- La comparación entre países puede verse afectada por diferencias demográficas.
- La correlación entre variables no implica causalidad directa.
- Algunos países podrían tener registros incompletos o inconsistentes.
- Los costos de membresía pueden depender de diferencias de moneda, mercado o poder adquisitivo.

### Implicancias metodológicas

Estos riesgos implican que el análisis debe realizarse con cautela. Por ejemplo, si se identifica una relación entre PIB per cápita y penetración de gimnasios, esta relación no debe interpretarse automáticamente como causal. También será necesario revisar si los años cercanos al periodo COVID-19 presentan comportamientos atípicos que deban analizarse por separado.

---

## Estrategia de trazabilidad del dataset

Para mantener trazabilidad sobre el uso del dataset, se aplicarán las siguientes prácticas:

| Práctica | Descripción |
|---|---|
| Conservación del original | El archivo base permanece en `data/raw/`. |
| Versiones procesadas | Toda versión transformada se guardará en `data/processed/`. |
| Registro en notebook | Cada transformación será explicada en celdas Markdown y ejecutada en celdas de código. |
| Commits descriptivos | Cambios relacionados con datos se registrarán en Git. |
| Validación automática | GitHub Actions verificará estructura y columnas principales. |
| Documentación en Wiki | Las decisiones metodológicas se describirán en esta página. |

---

## Justificación técnica

El dataset es adecuado para la problemática porque permite relacionar variables de crecimiento de la industria fitness con indicadores económicos y de salud pública. Además, su estructura por país, región y año permite realizar análisis temporales, comparaciones regionales y posibles modelos predictivos en fases posteriores.

La decisión de mantener el archivo original en `data/raw/` responde a una buena práctica de ciencia de datos: conservar siempre una copia sin modificar de la fuente inicial, de manera que cualquier transformación posterior pueda ser trazada y reproducida.

La validación automática del dataset mediante GitHub Actions fortalece la reproducibilidad, ya que permite verificar que el archivo utilizado por el equipo conserva la estructura esperada y puede ser cargado correctamente en un entorno limpio.