<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Wiki del proyecto: Análisis global de la industria fitness y gimnasios 2000-2026</h1><h2>Descripción general</h2><p>Este repositorio corresponde al proyecto <strong>“Análisis global de la industria fitness y gimnasios 2000-2026”</strong>, desarrollado en el marco de la Fase 1 del ABP para el curso <strong>MCDI500 — Herramientas de software científico</strong>.</p><p>El proyecto tiene como propósito analizar la evolución global de la industria fitness y gimnasios entre los años 2000 y 2026, identificando la relación entre el crecimiento del sector, el acceso a gimnasios, las condiciones económicas de los países y los indicadores de salud pública.</p><p>Durante la Fase 1 se implementó la base técnica del proyecto, considerando la definición de la problemática, la organización del dataset, la creación del repositorio, la estructura inicial de carpetas, el notebook reproducible, el archivo de dependencias, la estrategia de ramas, la validación automática mediante GitHub Actions y el apoyo documental mediante GitHub Models.</p><hr><h2>Integrantes</h2><ul><li><p>Wilson Arévalo</p></li><li><p>Luis Espinosa</p></li><li><p>Mauricio Ortega</p></li><li><p>Eduardo Garrido</p></li></ul><hr><h2>Componentes principales del proyecto</h2>
Componente | Ubicación
-- | --
README principal | README.md
Dataset original | data/raw/clean_gym_data.csv
Notebook Fase 1 | notebooks/F1_Definicion.ipynb
Dependencias | requirements.txt
Workflow CI/CD | .github/workflows/main.yml
Workflow GitHub Models | .github/workflows/ai-pr-summary.yml
Documentación | docs/
Informe y evidencias | reports/fase1/

<hr><h2>Páginas de la Wiki</h2><ul><li><p><a href="https://chatgpt.com/g/g-p-69dbd3f87e3c819183687dc9c7590b01-asd/c/Contexto-del-proyecto">Contexto del proyecto</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-69dbd3f87e3c819183687dc9c7590b01-asd/c/Dataset-y-variables">Dataset y variables</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-69dbd3f87e3c819183687dc9c7590b01-asd/c/Flujo-reproducible">Flujo reproducible</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-69dbd3f87e3c819183687dc9c7590b01-asd/c/Estructura-del-repositorio">Estructura del repositorio</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-69dbd3f87e3c819183687dc9c7590b01-asd/c/Notebook-Fase-1">Notebook Fase 1</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-69dbd3f87e3c819183687dc9c7590b01-asd/c/Control-de-versiones-y-ramas">Control de versiones y ramas</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-69dbd3f87e3c819183687dc9c7590b01-asd/c/CI-CD-con-GitHub-Actions">CI/CD con GitHub Actions</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-69dbd3f87e3c819183687dc9c7590b01-asd/c/GitHub-Models">GitHub Models</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-69dbd3f87e3c819183687dc9c7590b01-asd/c/Evidencias-y-anexos">Evidencias y anexos</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-69dbd3f87e3c819183687dc9c7590b01-asd/c/Riesgos-limitaciones-y-decisiones-tecnicas">Riesgos, limitaciones y decisiones técnicas</a></p></li><li><p><a href="https://chatgpt.com/g/g-p-69dbd3f87e3c819183687dc9c7590b01-asd/c/Referencias">Referencias</a></p></li></ul><hr><h2>Estado actual del proyecto</h2><p>El proyecto se encuentra en la <strong>Fase 1</strong>, orientada a la definición y orientación de la situación. En esta etapa se construyó la base técnica reproducible que permitirá avanzar hacia las siguientes fases del ABP.</p><p>Entre los avances actuales se encuentran:</p><ul><li><p>Definición de la problemática.</p></li><li><p>Identificación del dataset y variables principales.</p></li><li><p>Creación del repositorio GitHub.</p></li><li><p>Organización inicial de carpetas.</p></li><li><p>Creación del notebook <code inline="">F1_Definicion.ipynb</code>.</p></li><li><p>Documentación inicial mediante <code inline="">README.md</code>.</p></li><li><p>Registro de dependencias en <code inline="">requirements.txt</code>.</p></li><li><p>Configuración de GitHub Actions.</p></li><li><p>Ejecución automática del notebook mediante CI/CD.</p></li><li><p>Implementación de resumen automático de Pull Requests con GitHub Models.</p></li><li><p>Definición de ramas <code inline="">feature/</code> para organizar el trabajo colaborativo.</p></li></ul><hr><h2>Propósito de la Wiki</h2><p>Esta Wiki tiene como objetivo documentar de manera ordenada el desarrollo técnico del proyecto. A diferencia del README, que funciona como presentación general del repositorio, la Wiki permite profundizar en las decisiones metodológicas, técnicas y organizativas adoptadas durante la Fase 1.</p><p>La documentación aquí registrada busca fortalecer la reproducibilidad, la trazabilidad y la comprensión del flujo de trabajo científico utilizado por el equipo.</p></body></html><!--EndFragment-->
</body>
</html># Wiki del proyecto: Análisis global de la industria fitness y gimnasios 2000-2026

## Descripción general

Este repositorio corresponde al proyecto **“Análisis global de la industria fitness y gimnasios 2000-2026”**, desarrollado en el marco de la Fase 1 del ABP para el curso **MCDI500 — Herramientas de software científico**.

El proyecto tiene como propósito analizar la evolución global de la industria fitness y gimnasios entre los años 2000 y 2026, identificando la relación entre el crecimiento del sector, el acceso a gimnasios, las condiciones económicas de los países y los indicadores de salud pública.

Durante la Fase 1 se implementó la base técnica del proyecto, considerando la definición de la problemática, la organización del dataset, la creación del repositorio, la estructura inicial de carpetas, el notebook reproducible, el archivo de dependencias, la estrategia de ramas, la validación automática mediante GitHub Actions y el apoyo documental mediante GitHub Models.

---

## Integrantes

* Wilson Arévalo
* Luis Espinosa
* Mauricio Ortega
* Eduardo Garrido

---

## Componentes principales del proyecto

| Componente             | Ubicación                             |
| ---------------------- | ------------------------------------- |
| README principal       | `README.md`                           |
| Dataset original       | `data/raw/clean_gym_data.csv`         |
| Notebook Fase 1        | `notebooks/F1_Definicion.ipynb`       |
| Dependencias           | `requirements.txt`                    |
| Workflow CI/CD         | `.github/workflows/main.yml`          |
| Workflow GitHub Models | `.github/workflows/ai-pr-summary.yml` |
| Documentación          | `docs/`                               |
| Informe y evidencias   | `reports/fase1/`                      |

---

## Páginas de la Wiki

* [[Contexto del proyecto](https://chatgpt.com/g/g-p-69dbd3f87e3c819183687dc9c7590b01-asd/c/Contexto-del-proyecto)](Contexto-del-proyecto)
* [[Dataset y variables](https://chatgpt.com/g/g-p-69dbd3f87e3c819183687dc9c7590b01-asd/c/Dataset-y-variables)](Dataset-y-variables)
* [[Flujo reproducible](https://chatgpt.com/g/g-p-69dbd3f87e3c819183687dc9c7590b01-asd/c/Flujo-reproducible)](Flujo-reproducible)
* [[Estructura del repositorio](https://chatgpt.com/g/g-p-69dbd3f87e3c819183687dc9c7590b01-asd/c/Estructura-del-repositorio)](Estructura-del-repositorio)
* [[Notebook Fase 1](https://chatgpt.com/g/g-p-69dbd3f87e3c819183687dc9c7590b01-asd/c/Notebook-Fase-1)](Notebook-Fase-1)
* [[Control de versiones y ramas](https://chatgpt.com/g/g-p-69dbd3f87e3c819183687dc9c7590b01-asd/c/Control-de-versiones-y-ramas)](Control-de-versiones-y-ramas)
* [[CI/CD con GitHub Actions](https://chatgpt.com/g/g-p-69dbd3f87e3c819183687dc9c7590b01-asd/c/CI-CD-con-GitHub-Actions)](CI-CD-con-GitHub-Actions)
* [[GitHub Models](https://chatgpt.com/g/g-p-69dbd3f87e3c819183687dc9c7590b01-asd/c/GitHub-Models)](GitHub-Models)
* [[Evidencias y anexos](https://chatgpt.com/g/g-p-69dbd3f87e3c819183687dc9c7590b01-asd/c/Evidencias-y-anexos)](Evidencias-y-anexos)
* [[Riesgos, limitaciones y decisiones técnicas](https://chatgpt.com/g/g-p-69dbd3f87e3c819183687dc9c7590b01-asd/c/Riesgos-limitaciones-y-decisiones-tecnicas)](Riesgos-limitaciones-y-decisiones-tecnicas)
* [[Referencias](https://chatgpt.com/g/g-p-69dbd3f87e3c819183687dc9c7590b01-asd/c/Referencias)](Referencias)

---

## Estado actual del proyecto

El proyecto se encuentra en la **Fase 1**, orientada a la definición y orientación de la situación. En esta etapa se construyó la base técnica reproducible que permitirá avanzar hacia las siguientes fases del ABP.

Entre los avances actuales se encuentran:

* Definición de la problemática.
* Identificación del dataset y variables principales.
* Creación del repositorio GitHub.
* Organización inicial de carpetas.
* Creación del notebook `F1_Definicion.ipynb`.
* Documentación inicial mediante `README.md`.
* Registro de dependencias en `requirements.txt`.
* Configuración de GitHub Actions.
* Ejecución automática del notebook mediante CI/CD.
* Implementación de resumen automático de Pull Requests con GitHub Models.
* Definición de ramas `feature/` para organizar el trabajo colaborativo.

---

## Propósito de la Wiki

Esta Wiki tiene como objetivo documentar de manera ordenada el desarrollo técnico del proyecto. A diferencia del README, que funciona como presentación general del repositorio, la Wiki permite profundizar en las decisiones metodológicas, técnicas y organizativas adoptadas durante la Fase 1.

La documentación aquí registrada busca fortalecer la reproducibilidad, la trazabilidad y la comprensión del flujo de trabajo científico utilizado por el equipo.