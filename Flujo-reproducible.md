# Flujo reproducible

## Propósito del flujo reproducible

El flujo reproducible del proyecto organiza las etapas técnicas y metodológicas necesarias para analizar el dataset de la industria fitness y gimnasios de forma ordenada, trazable y verificable.

La reproducibilidad no depende solamente de utilizar herramientas como Python, Jupyter Notebook, GitHub o GitHub Actions. También requiere definir procedimientos concretos sobre cómo se organizarán los datos, cómo se ejecutará el análisis, cómo se documentarán las decisiones, cómo se controlarán los cambios y cómo se verificará que el proyecto pueda ser reproducido por cualquier integrante del equipo.

En este proyecto, el flujo reproducible busca asegurar que el análisis no dependa únicamente del computador local de una persona, sino que pueda ser ejecutado y revisado desde el repositorio mediante una estructura común, dependencias declaradas, notebook documentado y validaciones automáticas.

---

## Secuencia metodológica general

El flujo de trabajo del proyecto se organiza en la siguiente secuencia:

```text
Definición del problema
        ↓
Adquisición y organización del dataset
        ↓
Exploración inicial
        ↓
Limpieza y preparación de datos
        ↓
Análisis exploratorio
        ↓
Visualización de resultados
        ↓
Interpretación y documentación
        ↓
Versionamiento y validación automática
```

Esta secuencia permite avanzar desde la comprensión inicial de la problemática hasta la generación de resultados verificables en fases posteriores del ABP.

---

## Descripción de cada etapa del flujo

| Etapa | Descripción | Herramientas asociadas |
|---|---|---|
| Definición del problema | Se formula la problemática, el objetivo general, los objetivos específicos y las preguntas de análisis. | README, Wiki, informe, notebook |
| Adquisición y organización del dataset | Se incorpora el archivo `clean_gym_data.csv` en la carpeta `data/raw/`, manteniéndolo como fuente original sin modificaciones. | GitHub, estructura del repositorio |
| Exploración inicial | Se revisan dimensiones, columnas, tipos de datos, valores nulos, duplicados, rangos y primeros patrones del dataset. | Python, Pandas, Jupyter Notebook |
| Limpieza y preparación | Se definirán criterios para tratar valores nulos, duplicados, formatos inconsistentes y valores atípicos. | Python, Pandas |
| Análisis exploratorio | Se estudiarán tendencias temporales, diferencias entre países, diferencias regionales y relaciones entre variables económicas, fitness y salud pública. | Python, Pandas, Matplotlib |
| Visualización de resultados | Se generarán gráficos y tablas para comunicar hallazgos relevantes. | Matplotlib, `outputs/figures/`, `outputs/tables/` |
| Interpretación y documentación | Se relacionarán los resultados con la problemática, preguntas de análisis y limitaciones del dataset. | Notebook, informe, Wiki |
| Versionamiento y validación automática | Se registrarán cambios mediante commits, ramas, Pull Requests y validaciones automáticas. | Git, GitHub, GitHub Actions, GitHub Models |

---

## Etapa 1: Definición del problema

En esta etapa se delimita el fenómeno que se desea estudiar: la evolución global de la industria fitness y gimnasios entre 2000 y 2026.

Se definen:

- Problemática.
- Objetivo general.
- Objetivos específicos.
- Preguntas centrales del análisis.
- Alcance de la Fase 1.
- Relación del proyecto con fases posteriores.

Esta etapa se documenta principalmente en:

```text
README.md
notebooks/F1_Definicion.ipynb
Wiki del proyecto
Informe técnico
```

La definición del problema es fundamental porque orienta la selección de variables, el tipo de análisis esperado y los criterios metodológicos que se utilizarán en las fases posteriores.

---

## Etapa 2: Adquisición y organización del dataset

El dataset utilizado corresponde al archivo:

```text
data/raw/clean_gym_data.csv
```

La decisión de almacenar el dataset en `data/raw/` responde a una práctica de reproducibilidad: mantener una versión original sin modificar. Esto permite que cualquier transformación futura pueda compararse con la fuente inicial.

En esta etapa se verifica:

- Que el archivo exista.
- Que esté ubicado en la ruta correcta.
- Que pueda ser leído por Pandas.
- Que contenga filas y columnas.
- Que incluya las columnas principales esperadas.

Estas verificaciones se realizan tanto en el notebook como en el workflow de GitHub Actions.

---

## Etapa 3: Exploración inicial

Durante la exploración inicial se busca comprender la estructura del dataset antes de realizar limpieza, transformación o análisis profundo.

Las acciones principales son:

- Cargar el dataset con Pandas.
- Revisar cantidad de filas y columnas.
- Revisar nombres de columnas.
- Revisar tipos de datos.
- Identificar valores nulos.
- Detectar registros duplicados.
- Revisar el rango de años disponibles.
- Revisar cantidad de países y regiones.
- Analizar estadísticas descriptivas iniciales.
- Observar posibles valores atípicos.
- Generar visualizaciones preliminares.

Esta etapa se desarrolla en:

```text
notebooks/F1_Definicion.ipynb
```

La exploración inicial permite detectar problemas tempranos que podrían afectar el análisis, como columnas faltantes, valores inconsistentes, datos incompletos o rangos no esperados.

---

## Etapa 4: Limpieza y preparación de datos

La limpieza completa del dataset se desarrollará en fases posteriores. Sin embargo, desde la Fase 1 se definen criterios preliminares para orientar ese proceso.

Los criterios considerados son:

- No modificar directamente el dataset original ubicado en `data/raw/`.
- Guardar versiones procesadas en `data/processed/`.
- Documentar cada transformación aplicada.
- Justificar la eliminación de registros o columnas.
- Revisar si los valores nulos deben imputarse, mantenerse o excluirse.
- Detectar valores atípicos antes de decidir su tratamiento.
- Validar rangos razonables de variables numéricas.
- Revisar consistencia entre país, región y año.
- Mantener trazabilidad entre dato original y dato procesado.

Ejemplos de decisiones futuras:

| Situación detectada | Decisión esperada |
|---|---|
| Valores nulos en una variable clave | Analizar porcentaje de nulos antes de eliminar o imputar. |
| Duplicados por país y año | Revisar si corresponden a errores o registros válidos. |
| Valores extremos en ingresos o membresías | Evaluar si son outliers reales o errores de carga. |
| Diferencias entre regiones | Verificar consistencia antes de comparar. |
| Cambios bruscos en años COVID-19 | Analizar por separado como posible comportamiento atípico. |

---

## Etapa 5: Análisis exploratorio

En fases posteriores, el análisis exploratorio permitirá estudiar relaciones entre variables y responder las preguntas iniciales del proyecto.

Algunos análisis esperados son:

- Evolución de membresías de gimnasio por año.
- Comparación de penetración de gimnasios entre países.
- Comparación de indicadores fitness por región.
- Relación entre PIB per cápita y penetración de gimnasios.
- Relación entre urbanización y cantidad de gimnasios.
- Relación entre obesidad, inactividad física y participación fitness.
- Análisis del periodo pre-COVID, COVID y post-COVID.
- Identificación de países o regiones con comportamientos atípicos.

Estos análisis deberán estar acompañados por explicaciones en Markdown dentro del notebook, evitando que el proyecto sea solo una ejecución de código sin interpretación.

---

## Etapa 6: Visualización de resultados

Las visualizaciones permitirán comunicar de forma clara los patrones detectados en el dataset.

Se proyecta generar gráficos como:

- Series temporales de membresías.
- Comparaciones regionales.
- Barras por país o región.
- Gráficos de dispersión entre variables económicas y fitness.
- Visualizaciones para observar valores atípicos.
- Gráficos comparativos antes y después del periodo COVID-19.

Las salidas generadas podrán almacenarse en:

```text
outputs/figures/
outputs/tables/
```

Esta separación permite mantener orden entre código, datos y resultados.

---

## Etapa 7: Interpretación y documentación

La interpretación busca conectar los resultados con la problemática del proyecto.

Cada hallazgo deberá documentarse indicando:

- Qué variable se analizó.
- Qué resultado se observó.
- Qué posible explicación tiene.
- Qué limitación debe considerarse.
- Qué decisión metodológica se tomó.
- Qué relación tiene con las preguntas de análisis.

La documentación se registrará en:

| Elemento | Función |
|---|---|
| `README.md` | Presentación general del proyecto. |
| Wiki | Documentación técnica ampliada y decisiones metodológicas. |
| Notebook | Código, resultados, interpretación y bitácora técnica. |
| Commits | Registro de cambios específicos. |
| Pull Requests | Revisión e integración de cambios. |
| GitHub Models | Resumen automático del impacto de cada Pull Request. |
| Informe | Síntesis formal del avance del proyecto. |

---

## Etapa 8: Versionamiento y validación automática

El versionamiento permite mantener trazabilidad sobre la evolución del proyecto. Para ello se utiliza:

- Git.
- GitHub.
- Ramas `feature/`.
- Commits descriptivos.
- Pull Requests hacia `main`.

La validación automática se realiza mediante GitHub Actions.

El workflow principal valida:

- Estructura del repositorio.
- Instalación de dependencias.
- Existencia del dataset.
- Carga del dataset con Pandas.
- Presencia de columnas principales.
- Existencia del notebook.
- Ejecución automática del notebook mediante `nbconvert`.

Además, GitHub Models genera un resumen automático de los Pull Requests, ayudando a documentar el impacto de cada cambio.

---

## Relación entre problema, datos, herramientas y procesos

| Componente | Función dentro del flujo |
|---|---|
| Problema | Define qué se quiere comprender sobre la industria fitness y gimnasios. |
| Dataset | Proporciona las variables necesarias para analizar el fenómeno. |
| Python | Lenguaje utilizado para ejecutar el análisis. |
| Pandas | Permite cargar, explorar y transformar los datos. |
| Matplotlib | Permite generar visualizaciones iniciales. |
| Jupyter Notebook | Integra código, narrativa técnica, resultados e interpretación. |
| Git | Registra cambios locales mediante commits. |
| GitHub | Centraliza el repositorio y facilita colaboración. |
| GitHub Actions | Valida automáticamente estructura, dependencias, dataset y notebook. |
| GitHub Models | Genera resúmenes automáticos de Pull Requests. |
| Wiki | Documenta decisiones técnicas, metodología y evidencias. |

---

## Criterios para avanzar entre etapas

Antes de pasar de una etapa a otra, el equipo debe verificar ciertos criterios mínimos.

| Transición | Criterio de avance |
|---|---|
| Definición → Exploración | Problemática, objetivos y preguntas definidos. |
| Exploración → Limpieza | Dataset cargado, columnas revisadas y problemas iniciales identificados. |
| Limpieza → Análisis | Transformaciones documentadas y dataset procesado disponible. |
| Análisis → Visualización | Variables clave seleccionadas y resultados iniciales interpretables. |
| Visualización → Informe | Gráficos y tablas acompañados de interpretación. |
| Cambios → Integración a `main` | Pull Request creado y GitHub Actions en estado exitoso. |

---

## Justificación técnica del flujo

Este flujo se diseñó para reducir errores y facilitar que el análisis pueda ser reproducido por cualquier integrante del equipo.

La combinación de:

- Rutas relativas.
- Dataset original protegido.
- Dependencias declaradas.
- Notebook ejecutable.
- Estructura estable de carpetas.
- Control de versiones.
- Pull Requests.
- Validaciones automáticas.
- Documentación en Wiki.

permite asegurar que el proyecto no dependa exclusivamente del entorno local de una persona.

Además, el flujo permite registrar no solo los resultados finales, sino también las decisiones que llevaron a ellos. Esto es clave en ciencia de datos, ya que las conclusiones dependen directamente de las decisiones de limpieza, selección de variables, transformación e interpretación.

---

## Resultado esperado del flujo reproducible

Al aplicar este flujo, el equipo debería poder:

- Clonar el repositorio.
- Instalar dependencias desde `requirements.txt`.
- Ejecutar el notebook sin errores.
- Cargar el dataset desde la ruta definida.
- Revisar las validaciones automáticas.
- Comprender las decisiones técnicas mediante README, Wiki y notebook.
- Integrar cambios mediante ramas y Pull Requests.
- Mantener trazabilidad entre datos, código, resultados y documentación.

De esta manera, el proyecto queda preparado para avanzar hacia fases posteriores de limpieza, análisis exploratorio, visualización e interpretación de resultados.