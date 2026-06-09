# Contexto del proyecto

## Título del proyecto

**Análisis global de la industria fitness y gimnasios 2000-2026**

---

## Contexto general

La industria fitness y de gimnasios ha experimentado cambios importantes durante las últimas décadas. Entre los años 2000 y 2026, distintos países y regiones han mostrado niveles desiguales de crecimiento en membresías, cantidad de gimnasios, ingresos del sector, participación fitness y acceso a servicios relacionados con la actividad física.

Este fenómeno puede estar relacionado con múltiples factores, tales como el nivel de desarrollo económico, la urbanización, el costo de las membresías, la disponibilidad de gimnasios, los hábitos de actividad física de la población y los indicadores de salud pública.

El proyecto se enfoca en estudiar esta evolución global utilizando un dataset que integra variables de la industria fitness, variables económicas y variables asociadas a salud pública.

Desde una perspectiva técnica, el proyecto se desarrolla bajo un flujo reproducible de ciencia de datos, utilizando herramientas como GitHub, Jupyter Notebook, Python, Pandas, GitHub Actions, GitHub Models, README, Wiki y control de versiones mediante ramas `feature/`.

---

## Problemática

La industria fitness y de gimnasios ha crecido de manera desigual a nivel mundial entre 2000 y 2026. Existen diferencias importantes entre países y regiones en cuanto a membresías, cantidad de gimnasios, ingresos del sector, acceso a servicios fitness y participación de la población en actividades físicas.

Estas diferencias pueden estar relacionadas con factores económicos, territoriales y de salud pública. Por ejemplo, países con mayor PIB per cápita podrían presentar mayor acceso a gimnasios, mientras que países con menor urbanización o mayores costos de membresía podrían presentar menor penetración de servicios fitness.

Además, variables como obesidad, inactividad física y participación fitness permiten analizar el fenómeno desde una mirada más amplia, vinculando el crecimiento de la industria con indicadores asociados al bienestar y los hábitos de actividad física de la población.

A partir de esta situación, el proyecto busca comprender qué factores económicos, de acceso y de salud pública se relacionan con el crecimiento y adopción de la industria fitness a nivel global.

---

## Objetivo general

Analizar la evolución global de la industria fitness y gimnasios entre 2000 y 2026, identificando la relación entre el crecimiento del sector, el acceso a gimnasios, las condiciones económicas de los países y los indicadores de salud pública, mediante un flujo de trabajo reproducible apoyado en herramientas científicas colaborativas.

---

## Objetivos específicos

- Identificar las variables principales del dataset y su relación con la problemática del proyecto.
- Organizar una estructura de repositorio que permita mantener trazabilidad y reproducibilidad.
- Implementar un notebook inicial de Fase 1 con carga, exploración y revisión preliminar del dataset.
- Implementar un notebook de Fase 2 orientado a la obtención, limpieza, depuración, transformación y validación técnica del dataset.
- Separar el dataset original del dataset procesado mediante las carpetas `data/raw/` y `data/processed/`.
- Generar una versión procesada del dataset en `data/processed/gym_data_processed.csv`.
- Crear variables derivadas que permitan mejorar la comparabilidad entre países y periodos.
- Validar columnas esperadas, tipos de datos, duplicados, valores nulos y rangos de variables.
- Documentar el proceso técnico mediante README, notebooks, Wiki y archivos de apoyo.
- Utilizar Git y GitHub para registrar avances mediante commits descriptivos.
- Trabajar mediante ramas `feature/` y Pull Requests para mantener una rama `main` estable.
- Configurar validaciones automáticas mediante GitHub Actions.
- Ejecutar automáticamente los notebooks en CI para comprobar su reproducibilidad.
- Utilizar GitHub Models como apoyo documental para resumir Pull Requests.
- Preparar la base técnica para las siguientes fases del proyecto ABP.

---

## Preguntas de análisis

El proyecto busca responder preguntas relacionadas con la evolución de la industria fitness, las diferencias regionales, los factores económicos y los indicadores de salud pública.

Preguntas principales:

- ¿Cómo ha evolucionado la cantidad de membresías de gimnasio entre 2000 y 2026?
- ¿Qué países o regiones presentan mayor penetración de gimnasios?
- ¿Existe relación entre PIB per cápita y tasa de penetración de gimnasios?
- ¿Cómo se relacionan la obesidad y la inactividad física con la participación fitness?
- ¿Qué cambios se observan en la industria fitness antes, durante y después del periodo COVID-19?
- ¿Qué variables podrían ser útiles para predecir la penetración de gimnasios en fases posteriores?

Preguntas complementarias incorporadas a partir de Fase 2:

- ¿Qué países presentan mayor cantidad de membresías por cada 100.000 habitantes?
- ¿Qué regiones presentan mayor disponibilidad de gimnasios por cada 100.000 habitantes?
- ¿Cómo cambia la comparación entre países al usar variables ajustadas por población?
- ¿Qué diferencias se observan entre los periodos `pre_covid`, `covid` y `post_covid`?
- ¿Qué variables requieren normalización para facilitar comparaciones entre escalas distintas?
- ¿Qué tan consistente es el dataset luego de aplicar limpieza, transformación y validación?

---

## Dataset utilizado

El proyecto utiliza el dataset:

```text
World Gym & Fitness Trends 2000-2026
```

Archivo original:

```text
data/raw/clean_gym_data.csv
```

Archivo procesado generado en Fase 2:

```text
data/processed/gym_data_processed.csv
```

El dataset contiene variables relacionadas con:

- País.
- Región.
- Año.
- Membresías de gimnasio.
- Participación fitness.
- Ingresos del sector.
- Cantidad de gimnasios.
- Penetración de gimnasios.
- Urbanización.
- Obesidad.
- PIB per cápita.
- Población total.
- Costo promedio de membresía.
- Actividad física insuficiente.

Durante la Fase 2, el dataset original se transforma en una versión procesada mediante el notebook:

```text
notebooks/F2_Limpieza_Transformacion.ipynb
```

---

## Variables principales del dataset

Las variables principales utilizadas en el proyecto son:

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

Estas variables permiten estudiar la industria fitness desde tres dimensiones:

| Dimensión | Variables relacionadas |
|---|---|
| Industria fitness | `gym_memberships`, `fitness_participation_rate`, `total_health_club_revenue_usd`, `number_of_gyms`, `gym_penetration_rate`, `average_membership_cost_usd` |
| Economía y territorio | `gdp_per_capita_usd`, `urban_population_percentage`, `population_total`, `country`, `region`, `year` |
| Salud pública | `obesity_rate`, `insufficient_physical_activity_pct`, `fitness_participation_rate` |

---

## Variables derivadas de Fase 2

Durante la Fase 2 se crean variables derivadas para mejorar el análisis posterior.

| Variable derivada | Descripción |
|---|---|
| `memberships_per_100k` | Membresías de gimnasio por cada 100.000 habitantes. |
| `gyms_per_100k` | Cantidad de gimnasios por cada 100.000 habitantes. |
| `revenue_per_membership_usd` | Ingreso estimado por membresía. |
| `periodo` | Clasificación temporal en `pre_covid`, `covid` o `post_covid`. |

Estas variables permiten comparar países con distintos tamaños poblacionales y analizar los cambios del sector fitness en periodos relevantes.

---

## Alcance de la Fase 1

La Fase 1 se concentra en definir la problemática, organizar el entorno técnico, documentar las decisiones iniciales y preparar una base reproducible para las siguientes fases del ABP.

En esta fase se trabaja principalmente sobre:

- Definición del problema.
- Objetivo general.
- Objetivos específicos.
- Preguntas de análisis.
- Identificación del dataset.
- Revisión inicial de variables.
- Organización de carpetas.
- Creación del README.
- Creación de la Wiki.
- Creación del notebook `F1_Definicion.ipynb`.
- Incorporación del notebook `F1_Definicion_v2.ipynb`.
- Configuración inicial de GitHub Actions.
- Uso de GitHub Models para apoyo documental en Pull Requests.

La Fase 1 permite establecer las condiciones técnicas necesarias para que el análisis posterior pueda realizarse de forma ordenada, trazable y reproducible.

---

## Alcance de la Fase 2

La Fase 2 se concentra en la obtención, limpieza, depuración, transformación y validación técnica del dataset.

En esta fase se trabaja principalmente sobre:

- Carga reproducible del dataset original.
- Creación de copia de trabajo.
- Diagnóstico inicial del dataset.
- Validación de columnas esperadas.
- Limpieza de nombres de columnas.
- Conversión de tipos de datos.
- Revisión de duplicados.
- Tratamiento de valores nulos.
- Validación de rangos.
- Revisión de consistencia temporal.
- Revisión de consistencia país-región.
- Creación de variables derivadas.
- Normalización de variables seleccionadas.
- Comparación antes y después del procesamiento.
- Exportación del dataset procesado.
- Validación final del archivo exportado.
- Actualización del CI/CD para ejecutar el notebook Fase 2.
- Documentación ampliada en README y Wiki.

El producto principal de esta fase es:

```text
data/processed/gym_data_processed.csv
```

Este archivo será utilizado como base para análisis exploratorio, visualización e interpretación en fases posteriores.

---

## Relación con las fases posteriores

| Fase | Propósito esperado | Producto principal |
|---|---|---|
| Fase 1 | Definir la problemática, organizar el entorno reproducible y documentar decisiones iniciales. | `F1_Definicion.ipynb`, `F1_Definicion_v2.ipynb` |
| Fase 2 | Realizar obtención, limpieza, depuración, transformación y validación del dataset. | `F2_Limpieza_Transformacion.ipynb`, `gym_data_processed.csv` |
| Fase 3 | Ejecutar análisis exploratorio, visualizaciones y comparaciones entre países, regiones y periodos. | Gráficos, tablas y análisis exploratorio. |
| Fase 4 | Interpretar resultados, elaborar conclusiones y evaluar posibles modelos predictivos. | Informe final, conclusiones y posibles modelos. |

---

## Flujo técnico general

El flujo técnico del proyecto puede resumirse de la siguiente forma:

```text
Definición de la problemática
        ↓
Selección y organización del dataset
        ↓
Exploración inicial en Fase 1
        ↓
Limpieza y transformación en Fase 2
        ↓
Generación del dataset procesado
        ↓
Validación automática con GitHub Actions
        ↓
Análisis exploratorio en fases posteriores
        ↓
Visualización, interpretación y comunicación de resultados
```

Este flujo permite conectar la planificación metodológica con la implementación técnica del proyecto.

---

## Justificación técnica inicial

El proyecto requiere un flujo reproducible porque el análisis involucra múltiples variables, etapas y archivos. Sin una estructura clara, sería difícil identificar qué datos fueron utilizados, qué transformaciones se aplicaron, qué versión del notebook generó determinados resultados y qué cambios fueron incorporados por cada integrante.

Por esta razón, se decidió trabajar con:

- GitHub como repositorio remoto.
- Git como sistema de control de versiones.
- Jupyter Notebook como entorno de análisis reproducible.
- Python como lenguaje principal.
- Pandas para carga, exploración, limpieza y transformación de datos.
- NumPy para operaciones numéricas.
- Matplotlib para visualizaciones iniciales y de control.
- `requirements.txt` para declarar dependencias.
- GitHub Actions para validaciones automáticas.
- GitHub Models para documentación automática de Pull Requests.
- README para documentación principal.
- Wiki para documentación técnica ampliada.
- Ramas `feature/` para organizar el trabajo colaborativo.
- Carpetas `data/raw/` y `data/processed/` para separar datos originales y procesados.

Estas decisiones permiten que el trabajo sea verificable, colaborativo y reproducible.

---

## Justificación de la Fase 2

La Fase 2 es necesaria porque el análisis de datos no debe realizarse directamente sobre el archivo original sin una revisión técnica previa.

Antes de analizar tendencias, generar visualizaciones o construir modelos, es necesario validar la calidad del dataset, revisar su estructura, tratar valores nulos, controlar duplicados, transformar variables y generar una versión procesada.

La Fase 2 permite convertir el archivo original:

```text
data/raw/clean_gym_data.csv
```

en una versión preparada para análisis:

```text
data/processed/gym_data_processed.csv
```

Este proceso fortalece la trazabilidad porque cada transformación queda documentada en el notebook `F2_Limpieza_Transformacion.ipynb`.

---

## Resultado esperado del proyecto

El resultado esperado es construir un flujo reproducible de ciencia de datos que permita analizar la evolución global de la industria fitness y gimnasios entre 2000 y 2026.

Al finalizar las primeras dos fases, el proyecto debe contar con:

- Problemática definida.
- Objetivos y preguntas de análisis documentadas.
- Dataset original organizado.
- Dataset procesado generado.
- Notebooks reproducibles por fase.
- README actualizado.
- Wiki técnica ampliada.
- Dependencias declaradas.
- CI/CD funcionando.
- GitHub Models integrado.
- Ramas y Pull Requests utilizados.
- Evidencias organizadas por fase.

Con esta base, el proyecto queda preparado para avanzar hacia análisis exploratorio, visualización, interpretación de resultados y posibles modelos predictivos en las fases posteriores.