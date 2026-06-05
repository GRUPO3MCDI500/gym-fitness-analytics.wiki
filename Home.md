<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Página: Home</h1><pre><code class="language-markdown"># Wiki del proyecto: Análisis global de la industria fitness y gimnasios 2000-2026

## Descripción general

Este repositorio corresponde al proyecto **Análisis global de la industria fitness y gimnasios 2000-2026**, desarrollado en el marco de la Fase 1 del ABP para el curso **MCDI500 — Herramientas de software científico**.

El proyecto tiene como propósito analizar la evolución global de la industria fitness y gimnasios entre los años 2000 y 2026, identificando la relación entre el crecimiento del sector, el acceso a gimnasios, las condiciones económicas de los países y los indicadores de salud pública.

Durante la Fase 1 se implementó la base técnica del proyecto, considerando la definición de la problemática, la organización del dataset, la creación del repositorio, la estructura inicial de carpetas, el notebook reproducible, el archivo de dependencias, la estrategia de ramas, la validación automática mediante GitHub Actions y el apoyo documental mediante GitHub Models.

---

## Integrantes

- Wilson Arévalo
- Luis Espinosa
- Mauricio Ortega
- Eduardo Garrido

---

## Componentes principales del proyecto

| Componente | Ubicación |
|---|---|
| README principal | `README.md` |
| Dataset original | `data/raw/clean_gym_data.csv` |
| Notebook Fase 1 | `notebooks/F1_Definicion.ipynb` |
| Dependencias | `requirements.txt` |
| Workflow CI/CD | `.github/workflows/main.yml` |
| Workflow GitHub Models | `.github/workflows/ai-pr-summary.yml` |
| Documentación | `docs/` |
| Informe y evidencias | `reports/fase1/` |

---

## Páginas de la Wiki

- [Contexto del proyecto](Contexto-del-proyecto)
- [Dataset y variables](Dataset-y-variables)
- [Flujo reproducible](Flujo-reproducible)
- [Estructura del repositorio](Estructura-del-repositorio)
- [Notebook Fase 1](Notebook-Fase-1)
- [Control de versiones y ramas](Control-de-versiones-y-ramas)
- [CI/CD con GitHub Actions](CI-CD-con-GitHub-Actions)
- [GitHub Models](GitHub-Models)
- [Evidencias y anexos](Evidencias-y-anexos)
- [Riesgos, limitaciones y decisiones técnicas](Riesgos-limitaciones-y-decisiones-tecnicas)
- [Referencias](Referencias)

---

## Estado actual del proyecto

El proyecto se encuentra en la **Fase 1**, orientada a la definición y orientación de la situación. En esta etapa se construyó la base técnica reproducible que permitirá avanzar hacia las siguientes fases del ABP.

Entre los avances actuales se encuentran:

- Definición de la problemática.
- Identificación del dataset y variables principales.
- Creación del repositorio GitHub.
- Organización inicial de carpetas.
- Creación del notebook `F1_Definicion.ipynb`.
- Documentación inicial mediante `README.md`.
- Registro de dependencias en `requirements.txt`.
- Configuración de GitHub Actions.
- Ejecución automática del notebook mediante CI/CD.
- Implementación de resumen automático de Pull Requests con GitHub Models.
- Definición de ramas `feature/` para organizar el trabajo colaborativo.

---

## Propósito de la Wiki

Esta Wiki tiene como objetivo documentar de manera ordenada el desarrollo técnico del proyecto. A diferencia del README, que funciona como presentación general del repositorio, la Wiki permite profundizar en las decisiones metodológicas, técnicas y organizativas adoptadas durante la Fase 1.

La documentación aquí registrada busca fortalecer la reproducibilidad, la trazabilidad y la comprensión del flujo de trabajo científico utilizado por el equipo.
</code></pre><hr><h1>Página: Contexto del proyecto</h1><pre><code class="language-markdown"># Contexto del proyecto

## Título del proyecto

**Análisis global de la industria fitness y gimnasios 2000-2026**

---

## Contexto general

La industria fitness y de gimnasios ha experimentado cambios importantes durante las últimas décadas. Entre los años 2000 y 2026, distintos países y regiones han mostrado niveles desiguales de crecimiento en membresías, cantidad de gimnasios, ingresos del sector, participación fitness y acceso a servicios relacionados con la actividad física.

Este fenómeno puede estar relacionado con múltiples factores, tales como el nivel de desarrollo económico, la urbanización, el costo de las membresías, la disponibilidad de gimnasios, los hábitos de actividad física de la población y los indicadores de salud pública.

El proyecto se enfoca en estudiar esta evolución global utilizando un dataset que integra variables de la industria fitness, variables económicas y variables asociadas a salud pública. Esto permite formular preguntas de análisis orientadas a comprender qué factores se relacionan con la adopción de gimnasios y servicios fitness a nivel internacional.

---

## Problemática

La industria fitness y de gimnasios ha crecido de manera desigual a nivel mundial entre 2000 y 2026. Existen diferencias importantes entre países y regiones en cuanto a membresías, cantidad de gimnasios, ingresos del sector, acceso a servicios fitness y participación de la población en actividades físicas.

A partir de esta situación, el proyecto busca comprender qué factores económicos, de acceso y de salud pública se relacionan con el crecimiento y adopción de la industria fitness a nivel global.

---

## Objetivo general

Analizar la evolución global de la industria fitness y gimnasios entre 2000 y 2026, identificando la relación entre el crecimiento del sector, el acceso a gimnasios, las condiciones económicas de los países y los indicadores de salud pública, mediante un flujo de trabajo reproducible apoyado en herramientas científicas colaborativas.

---

## Objetivos específicos

- Identificar las variables principales del dataset y su relación con la problemática del proyecto.
- Organizar una estructura inicial de repositorio que permita mantener trazabilidad y reproducibilidad.
- Implementar un notebook inicial de Fase 1 con carga, exploración y revisión preliminar del dataset.
- Documentar el proceso técnico mediante README, notebook, Wiki y archivos de apoyo.
- Utilizar Git y GitHub para registrar avances mediante commits descriptivos.
- Configurar validaciones automáticas mediante GitHub Actions.
- Ejecutar automáticamente el notebook en CI para comprobar su reproducibilidad.
- Preparar la base técnica para las siguientes fases del proyecto ABP.

---

## Preguntas de análisis

- ¿Cómo ha evolucionado la cantidad de membresías de gimnasio entre 2000 y 2026?
- ¿Qué países o regiones presentan mayor penetración de gimnasios?
- ¿Existe relación entre PIB per cápita y tasa de penetración de gimnasios?
- ¿Cómo se relacionan la obesidad y la inactividad física con la participación fitness?
- ¿Qué cambios se observan en la industria fitness antes, durante y después del periodo COVID-19?
- ¿Qué variables podrían ser útiles para predecir la penetración de gimnasios en fases posteriores?

---

## Alcance de la Fase 1

En esta fase no se desarrolla el análisis completo del dataset. El alcance se concentra en definir la problemática, organizar el entorno técnico, documentar las decisiones iniciales y preparar una base reproducible para las siguientes fases del ABP.

La Fase 1 permite establecer las condiciones técnicas necesarias para que el análisis posterior pueda realizarse de forma ordenada, trazable y reproducible.

---

## Relación con las fases posteriores

| Fase | Propósito esperado |
|---|---|
| Fase 1 | Definir la problemática, organizar el entorno reproducible y documentar decisiones iniciales. |
| Fase 2 | Realizar limpieza, preparación y transformación del dataset. |
| Fase 3 | Ejecutar análisis exploratorio, visualizaciones y comparaciones entre países o regiones. |
| Fase 4 | Interpretar resultados, elaborar conclusiones y evaluar posibles modelos predictivos. |

---

## Justificación técnica inicial

El proyecto requiere un flujo reproducible porque el análisis involucra múltiples variables, etapas y archivos. Sin una estructura clara, sería difícil identificar qué datos fueron utilizados, qué transformaciones se aplicaron, qué versión del notebook generó determinados resultados y qué cambios fueron incorporados por cada integrante.

Por esta razón, se decidió trabajar con GitHub, Jupyter Notebook, GitHub Actions, `requirements.txt`, ramas `feature/` y documentación complementaria en Wiki. Estas decisiones permiten que el trabajo sea verificable, colaborativo y reproducible.
</code></pre><hr><h1>Página: Dataset y variables</h1><pre><code class="language-markdown"># Dataset y variables

## Dataset utilizado

El proyecto utiliza el dataset **World Gym &amp; Fitness Trends 2000-2026**, disponible en formato CSV bajo el archivo `clean_gym_data.csv`.

Este dataset contiene información relacionada con la industria fitness y gimnasios a nivel internacional, incorporando variables de membresías, participación fitness, ingresos, cantidad de gimnasios, penetración de gimnasios, economía, urbanización, obesidad e inactividad física.

---

## Ubicación del dataset en el repositorio

El archivo se almacena en la siguiente ruta:

```text
data/raw/clean_gym_data.csv
</code></pre><p>La carpeta <code inline="">data/raw/</code> se utiliza para conservar el dataset original sin modificaciones. Esta decisión permite proteger la fuente base del análisis y evitar que el archivo original sea alterado accidentalmente durante las fases posteriores.</p><hr><h2>Descripción general</h2>
Elemento | Descripción
-- | --
Nombre del dataset | World Gym & Fitness Trends 2000-2026
Archivo utilizado | clean_gym_data.csv
Fuente | Kaggle
Periodo de análisis | 2000-2026
Unidad de análisis | Países y regiones
Formato | CSV
Carpeta del repositorio | data/raw/

<hr><h2>Relación entre variables y problemática</h2><p>Las variables del dataset permiten estudiar la problemática desde tres dimensiones principales.</p><h3>1. Dimensión de industria fitness</h3><p>Incluye variables como:</p><ul><li><p><code inline="">gym_memberships</code></p></li><li><p><code inline="">number_of_gyms</code></p></li><li><p><code inline="">gym_penetration_rate</code></p></li><li><p><code inline="">fitness_participation_rate</code></p></li><li><p><code inline="">total_health_club_revenue_usd</code></p></li><li><p><code inline="">average_membership_cost_usd</code></p></li></ul><p>Estas variables permiten analizar el crecimiento del sector, el acceso a gimnasios, la participación de la población en actividades fitness y los ingresos asociados a la industria.</p><h3>2. Dimensión económica y territorial</h3><p>Incluye variables como:</p><ul><li><p><code inline="">gdp_per_capita_usd</code></p></li><li><p><code inline="">urban_population_percentage</code></p></li><li><p><code inline="">population_total</code></p></li><li><p><code inline="">region</code></p></li><li><p><code inline="">country</code></p></li></ul><p>Estas variables permiten comparar países y regiones, observando si las condiciones económicas o urbanas se relacionan con una mayor adopción de servicios fitness.</p><h3>3. Dimensión de salud pública</h3><p>Incluye variables como:</p><ul><li><p><code inline="">obesity_rate</code></p></li><li><p><code inline="">insufficient_physical_activity_pct</code></p></li></ul><p>Estas variables permiten estudiar si existen relaciones entre la industria fitness, la obesidad y la actividad física insuficiente.</p><hr><h2>Criterios iniciales de revisión</h2><p>Durante la exploración inicial del dataset se revisarán los siguientes aspectos:</p><ul><li><p>Cantidad de filas y columnas.</p></li><li><p>Nombres de columnas.</p></li><li><p>Tipos de datos.</p></li><li><p>Valores nulos.</p></li><li><p>Registros duplicados.</p></li><li><p>Rango de años disponibles.</p></li><li><p>Distribución de países y regiones.</p></li><li><p>Valores mínimos y máximos de variables numéricas.</p></li><li><p>Posibles valores atípicos.</p></li><li><p>Coherencia entre país, región y año.</p></li></ul><hr><h2>Criterios futuros de limpieza</h2><p>En fases posteriores, la limpieza del dataset deberá considerar:</p><ul><li><p>Tratamiento de valores nulos.</p></li><li><p>Revisión de duplicados.</p></li><li><p>Validación de rangos numéricos.</p></li><li><p>Identificación de valores atípicos.</p></li><li><p>Estandarización de formatos.</p></li><li><p>Revisión de consistencia temporal.</p></li><li><p>Registro de cada transformación aplicada.</p></li></ul><p>No se eliminarán registros o columnas sin justificar previamente el motivo técnico y el impacto sobre el análisis.</p><hr><h2>Riesgos y limitaciones iniciales del dataset</h2><p>El dataset puede presentar algunos desafíos metodológicos:</p><ul><li><p>Puede contener datos estimados o modelados para años recientes.</p></li><li><p>La calidad de la información puede variar entre países.</p></li><li><p>Las variables económicas y de salud pública pueden provenir de distintas fuentes.</p></li><li><p>Pueden existir valores atípicos asociados al periodo COVID-19.</p></li><li><p>La comparación entre países puede verse afectada por diferencias demográficas.</p></li><li><p>La correlación entre variables no implica causalidad directa.</p></li></ul><p>Estos riesgos serán considerados en las fases posteriores mediante revisión exploratoria, documentación de decisiones y validaciones reproducibles.</p><hr><h2>Justificación técnica</h2><p>El dataset es adecuado para la problemática porque permite relacionar variables de crecimiento de la industria fitness con indicadores económicos y de salud pública. Además, su estructura por país, región y año permite realizar análisis temporales, comparaciones regionales y posibles modelos predictivos en fases posteriores.</p><p>La decisión de mantener el archivo original en <code inline="">data/raw/</code> responde a una buena práctica de ciencia de datos: conservar siempre una copia sin modificar de la fuente inicial, de manera que cualquier transformación posterior pueda ser trazada y reproducida.</p><pre><code></code></pre></body></html><!--EndFragment-->
</body>
</html>