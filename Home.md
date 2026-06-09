# Wiki del proyecto: Análisis global de la industria fitness y gimnasios 2000-2026

## Descripción general

Este repositorio corresponde al proyecto **Análisis global de la industria fitness y gimnasios 2000-2026**, desarrollado en el marco del ABP del curso **MCDI500 — Herramientas de software científico**.

El proyecto tiene como propósito analizar la evolución global de la industria fitness y gimnasios entre los años 2000 y 2026, identificando la relación entre el crecimiento del sector, el acceso a gimnasios, las condiciones económicas de los países y los indicadores de salud pública.

Durante la **Fase 1** se implementó la base técnica del proyecto, considerando la definición de la problemática, la organización del dataset, la creación del repositorio, la estructura inicial de carpetas, el notebook reproducible, el archivo de dependencias, la estrategia de ramas, la validación automática mediante GitHub Actions y el apoyo documental mediante GitHub Models.

Durante la **Fase 2** se incorpora el notebook de obtención, limpieza, depuración, transformación y validación técnica del dataset. Esta fase complementa el trabajo realizado en la Fase 1, avanzando desde la definición inicial y la exploración preliminar hacia la preparación técnica del conjunto de datos para análisis posteriores.

El proceso de Fase 2 mantiene la trazabilidad entre el archivo original ubicado en `data/raw/clean_gym_data.csv` y el archivo procesado generado en `data/processed/gym_data_processed.csv`, asegurando que las transformaciones aplicadas sean reproducibles, documentadas y verificables.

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
| Dataset procesado | `data/processed/gym_data_processed.csv` |
| Notebook Fase 1 | `notebooks/F1_Definicion.ipynb` |
| Notebook Fase 1 v2 | `notebooks/F1_Definicion_v2.ipynb` |
| Notebook Fase 2 | `notebooks/F2_Limpieza_Transformacion.ipynb` |
| Dependencias | `requirements.txt` |
| Workflow CI/CD | `.github/workflows/main.yml` |
| Workflow GitHub Models | `.github/workflows/ai-pr-summary.yml` |
| Documentación | `docs/` |
| Informe y evidencias Fase 1 | `reports/fase1/` |
| Informe y evidencias Fase 2 | `reports/fase2/` |

---

## Páginas de la Wiki

- [Contexto del proyecto](Contexto-del-proyecto)
- [Dataset y variables](Dataset-y-variables)
- [Flujo reproducible](Flujo-reproducible)
- [Estructura del repositorio](Estructura-del-repositorio)
- [Notebook Fase 1](Notebook-Fase-1)
- [Notebook Fase 2](Notebook-Fase-2)
- [Pipeline de limpieza y transformación](Pipeline-de-limpieza-y-transformacion)
- [Control de versiones y ramas](Control-de-versiones-y-ramas)
- [CI/CD con GitHub Actions](CI-CD-con-GitHub-Actions)
- [GitHub Models](GitHub-Models)
- [Evidencias y anexos](Evidencias-y-anexos)
- [Evidencias Fase 2](Evidencias-Fase-2)
- [Riesgos, limitaciones y decisiones técnicas](https://github.com/GRUPO3MCDI500/gym-fitness-analytics/wiki/Riesgos,-limitaciones-y-decisiones-t%C3%A9cnicas)
- [Referencias](Referencias)

---

## Organización por fases

| Fase | Propósito | Productos principales | Páginas relacionadas |
|---|---|---|---|
| Fase 1 | Definir la problemática, organizar el entorno reproducible, documentar el dataset y establecer la base técnica del proyecto. | `F1_Definicion.ipynb`, `F1_Definicion_v2.ipynb`, `README.md`, estructura del repositorio, CI/CD inicial. | [Notebook Fase 1](Notebook-Fase-1), [Flujo reproducible](Flujo-reproducible), [Evidencias y anexos](Evidencias-y-anexos) |
| Fase 2 | Implementar el pipeline de obtención, limpieza, depuración, transformación, validación y exportación del dataset procesado. | `F2_Limpieza_Transformacion.ipynb`, `gym_data_processed.csv`, validaciones técnicas, evidencias F2. | [Notebook Fase 2](Notebook-Fase-2), [Pipeline de limpieza y transformación](Pipeline-de-limpieza-y-transformacion), [Evidencias Fase 2](Evidencias-Fase-2) |
| Fase 3 | Ejecutar análisis exploratorio, visualizaciones y comparación de patrones entre países, regiones y periodos. | Por definir. | Por actualizar. |
| Fase 4 | Consolidar resultados, conclusiones, comunicación final y posibles modelos analíticos. | Por definir. | Por actualizar. |

---

## Estado actual del proyecto

El proyecto se encuentra en la **Fase 2**, orientada a la obtención, limpieza, transformación y validación técnica del dataset.

Entre los avances acumulados de Fase 1 se encuentran:

- Definición de la problemática.
- Identificación del dataset y variables principales.
- Creación del repositorio GitHub.
- Organización inicial de carpetas.
- Creación del notebook `F1_Definicion.ipynb`.
- Incorporación de la versión complementaria `F1_Definicion_v2.ipynb`.
- Documentación inicial mediante `README.md`.
- Registro de dependencias en `requirements.txt`.
- Configuración de GitHub Actions.
- Ejecución automática del notebook mediante CI/CD.
- Implementación de resumen automático de Pull Requests con GitHub Models.
- Definición de ramas `feature/` para organizar el trabajo colaborativo.

Entre los avances incorporados en Fase 2 se encuentran:

- Creación del notebook `F2_Limpieza_Transformacion.ipynb`.
- Carga reproducible del dataset original desde `data/raw/`.
- Validación de columnas principales esperadas.
- Diagnóstico inicial de calidad de datos.
- Revisión de tipos de datos, valores nulos y duplicados.
- Limpieza y estandarización de nombres de columnas.
- Conversión de variables numéricas y categóricas.
- Validación de rangos para tasas, porcentajes y variables no negativas.
- Revisión de consistencia temporal.
- Revisión de consistencia país-región.
- Creación de variables derivadas.
- Normalización min-max de variables seleccionadas.
- Exportación del dataset procesado a `data/processed/gym_data_processed.csv`.
- Validación final del dataset procesado.
- Actualización del CI/CD para ejecutar automáticamente el notebook de Fase 2.
- Organización de evidencias específicas para Fase 2.

---

## Propósito de la Wiki

Esta Wiki tiene como objetivo documentar de manera ordenada el desarrollo técnico del proyecto. A diferencia del README, que funciona como presentación general del repositorio, la Wiki permite profundizar en las decisiones metodológicas, técnicas y organizativas adoptadas durante cada fase del ABP.

La documentación aquí registrada busca fortalecer la reproducibilidad, la trazabilidad y la comprensión del flujo de trabajo científico utilizado por el equipo.

En la Fase 1, la Wiki explica cómo se estructuró el proyecto, cómo se organizó el repositorio, qué herramientas se seleccionaron y cómo se configuró el entorno reproducible.

En la Fase 2, la Wiki profundiza en el proceso de obtención, limpieza, depuración, transformación y validación del dataset, explicando el pipeline implementado, las funciones utilizadas, los criterios de limpieza, las variables derivadas, la exportación del dataset procesado y las evidencias técnicas asociadas.

---

## Flujo general del proyecto

```text
Definición del problema
        ↓
Selección y descripción del dataset
        ↓
Organización del repositorio
        ↓
Configuración del entorno reproducible
        ↓
Notebook Fase 1
        ↓
Validaciones iniciales
        ↓
Notebook Fase 2
        ↓
Limpieza y transformación de datos
        ↓
Exportación del dataset procesado
        ↓
Validación automática mediante CI/CD
        ↓
Análisis exploratorio en fases posteriores