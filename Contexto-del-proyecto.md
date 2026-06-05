# Contexto del proyecto

## Título del proyecto

**Análisis global de la industria fitness y gimnasios 2000-2026**

---

## Contexto general

La industria fitness y de gimnasios ha experimentado cambios importantes durante las últimas décadas. Entre los años 2000 y 2026, distintos países y regiones han mostrado niveles desiguales de crecimiento en membresías, cantidad de gimnasios, ingresos del sector, participación fitness y acceso a servicios relacionados con la actividad física.

Este fenómeno puede estar relacionado con múltiples factores, tales como el nivel de desarrollo económico, la urbanización, el costo de las membresías, la disponibilidad de gimnasios, los hábitos de actividad física de la población y los indicadores de salud pública.

El proyecto se enfoca en estudiar esta evolución global utilizando un dataset que integra variables de la industria fitness, variables económicas y variables asociadas a salud pública.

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