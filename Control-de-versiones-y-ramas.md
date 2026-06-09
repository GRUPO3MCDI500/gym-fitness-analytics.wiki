# Control de versiones y ramas

## Propósito del control de versiones

El control de versiones permite registrar la evolución del proyecto, identificar qué cambios se realizaron, cuándo se hicieron y con qué propósito fueron incorporados.

En este proyecto se utiliza **Git** como sistema de control de versiones local y **GitHub** como plataforma remota de colaboración. Esto permite que el equipo trabaje de manera organizada, manteniendo trazabilidad sobre el desarrollo del repositorio, los notebooks, la documentación, el dataset, las evidencias y los workflows de automatización.

El control de versiones no solo sirve para guardar cambios, sino también para justificar técnicamente cómo avanza el proyecto y cómo se protege la rama principal frente a modificaciones no validadas.

Durante la **Fase 1**, el control de versiones permitió organizar la creación inicial del repositorio, la incorporación del dataset, el notebook base, la documentación, el README, los workflows de CI/CD y GitHub Models.

Durante la **Fase 2**, el control de versiones permite registrar la incorporación del notebook de limpieza y transformación, el dataset procesado, la actualización del README, la actualización de la Wiki, los cambios del workflow principal y las evidencias asociadas al pipeline de datos.

---

## Rama principal

La rama principal del repositorio es:

```text
main
```

| Rama | Uso |
|---|---|
| `main` | Contiene la versión estable del proyecto. Solo debe recibir cambios revisados, documentados y validados. |

La rama `main` representa el estado confiable del proyecto. Por esta razón, no se recomienda trabajar directamente sobre ella.

Los cambios deben desarrollarse primero en ramas secundarias, validarse mediante GitHub Actions y luego integrarse a `main` mediante Pull Request.

---

## Estrategia de ramas

Para organizar el trabajo colaborativo, se definió una estrategia basada en ramas `feature/`.

Cada rama `feature/` se utiliza para un tipo específico de cambio. Esto permite separar responsabilidades, evitar conflictos innecesarios y facilitar la revisión antes de integrar los cambios a `main`.

La estructura general es:

```text
main
│
├── feature/actualizar-notebook-f1
├── feature/actualizar-readme
├── feature/documentacion-fase1
├── feature/ci-cd
├── feature/dataset-validacion
├── feature/github-models-pr-summary
└── feature/fase2-limpieza-transformacion
```

---

## Ramas implementadas

| Rama | Propósito | Archivos o carpetas asociadas |
|---|---|---|
| `feature/actualizar-notebook-f1` | Modificar y validar el notebook principal de la Fase 1. | `notebooks/F1_Definicion.ipynb`, `notebooks/F1_Definicion_v2.ipynb` |
| `feature/actualizar-readme` | Actualizar la documentación principal del repositorio. | `README.md` |
| `feature/documentacion-fase1` | Incorporar mapa conceptual, informe, anexos y evidencias de Fase 1. | `docs/`, `reports/fase1/` |
| `feature/ci-cd` | Configurar y ajustar workflows de GitHub Actions. | `.github/workflows/main.yml` |
| `feature/dataset-validacion` | Revisar dataset, estructura y validaciones asociadas. | `data/`, `data/raw/clean_gym_data.csv` |
| `feature/github-models-pr-summary` | Implementar resumen automático de Pull Requests con GitHub Models. | `.github/workflows/ai-pr-summary.yml` |
| `feature/fase2-limpieza-transformacion` | Implementar el notebook, pipeline, validaciones, dataset procesado y documentación de Fase 2. | `notebooks/F2_Limpieza_Transformacion.ipynb`, `data/processed/`, `reports/fase2/`, `README.md`, Wiki |

---

## Uso de cada rama

### `feature/actualizar-notebook-f1`

Esta rama se utiliza para trabajar sobre los notebooks de Fase 1:

```text
notebooks/F1_Definicion.ipynb
notebooks/F1_Definicion_v2.ipynb
```

Uso esperado:

- Agregar o corregir celdas Markdown.
- Actualizar problemática, objetivos o preguntas de análisis.
- Corregir carga del dataset.
- Agregar revisión de columnas, tipos de datos, nulos o duplicados.
- Incorporar visualizaciones preliminares.
- Verificar que el notebook se ejecute sin errores.
- Mejorar la documentación metodológica de la Fase 1.

Validaciones asociadas:

- Existencia del notebook.
- Ejecución automática mediante `nbconvert`.
- Carga correcta del dataset.
- Uso del kernel `python3` en GitHub Actions.
- Validación de dependencias desde `requirements.txt`.

---

### `feature/actualizar-readme`

Esta rama se utiliza para modificar el archivo:

```text
README.md
```

Uso esperado:

- Mejorar la descripción del proyecto.
- Documentar problemática, objetivos y dataset.
- Explicar estructura del repositorio.
- Agregar instrucciones de instalación y ejecución.
- Documentar ramas, Pull Requests, CI/CD y GitHub Models.
- Mantener coherencia entre README, notebooks y Wiki.
- Incorporar el avance de Fase 2 sin eliminar la documentación de Fase 1.

Validaciones asociadas:

- Existencia del archivo `README.md`.
- Coherencia con la estructura del repositorio.
- Revisión del contenido antes de integrar a `main`.

---

### `feature/documentacion-fase1`

Esta rama se utiliza para documentos, anexos y evidencias asociados a la Fase 1.

Archivos o carpetas asociadas:

```text
docs/
reports/fase1/
```

Uso esperado:

- Agregar mapa conceptual.
- Incorporar informe técnico.
- Agregar evidencias del notebook.
- Agregar evidencias de GitHub Actions.
- Agregar evidencias de Pull Requests.
- Organizar capturas y documentos de apoyo.

Validaciones asociadas:

- Los archivos deben estar en carpetas correctas.
- Los nombres de archivos deben ser claros.
- Se deben evitar tildes, espacios y caracteres especiales en nombres de archivo.
- Las evidencias deben estar relacionadas con los criterios de evaluación.

---

### `feature/ci-cd`

Esta rama se utiliza para trabajar sobre el workflow principal:

```text
.github/workflows/main.yml
```

Uso esperado:

- Configurar validaciones automáticas.
- Revisar instalación de dependencias.
- Ejecutar notebooks mediante `nbconvert`.
- Validar dataset original.
- Validar columnas principales.
- Incorporar validaciones de Fase 2.
- Verificar generación del dataset procesado.
- Corregir errores de kernel, rutas o dependencias.

Validaciones asociadas:

- El workflow debe ejecutarse en `main`, `feature/**` y Pull Requests hacia `main`.
- Debe instalar dependencias desde `requirements.txt`.
- Debe validar el dataset original.
- Debe ejecutar notebooks de Fase 1 y Fase 2.
- Debe validar la generación de `data/processed/gym_data_processed.csv`.

---

### `feature/dataset-validacion`

Esta rama se utiliza para revisar la ubicación, estructura y validación del dataset.

Archivos asociados:

```text
data/raw/clean_gym_data.csv
data/processed/
```

Uso esperado:

- Confirmar que el dataset original esté en `data/raw/`.
- Validar que el archivo pueda cargarse con Pandas.
- Revisar columnas principales.
- Verificar filas y columnas.
- Confirmar estructura esperada del archivo.
- Mantener el dataset original sin modificaciones.
- Generar o revisar el dataset procesado en Fase 2.

Validaciones asociadas:

- Existencia de `data/raw/clean_gym_data.csv`.
- Carga correcta con Pandas.
- Presencia de columnas esperadas.
- Generación de `data/processed/gym_data_processed.csv` luego de ejecutar Fase 2.

---

### `feature/github-models-pr-summary`

Esta rama se utiliza para trabajar sobre el workflow de resumen automático de Pull Requests:

```text
.github/workflows/ai-pr-summary.yml
```

Uso esperado:

- Generar resúmenes automáticos de PR.
- Clasificar el tipo de cambio.
- Documentar impacto técnico.
- Identificar archivos modificados.
- Proponer validaciones recomendadas.
- Apoyar la trazabilidad de cambios.

Validaciones asociadas:

- El workflow debe ejecutarse en Pull Requests hacia `main`.
- Debe comentar el resumen en el Pull Request.
- Debe mantener coherencia con el proyecto.
- No debe mencionar despliegues si el proyecto no despliega una aplicación.

---

### `feature/fase2-limpieza-transformacion`

Esta rama se utiliza para el desarrollo principal de la Fase 2.

Archivos y carpetas asociadas:

```text
notebooks/F2_Limpieza_Transformacion.ipynb
data/processed/
reports/fase2/
README.md
.github/workflows/main.yml
Wiki
```

Uso esperado:

- Agregar el notebook de Fase 2.
- Implementar el pipeline de obtención, limpieza, depuración y transformación.
- Crear variables derivadas.
- Normalizar variables seleccionadas.
- Validar el dataset procesado.
- Exportar `data/processed/gym_data_processed.csv`.
- Actualizar README con documentación de Fase 2.
- Actualizar Wiki con páginas de Fase 2.
- Actualizar CI/CD para ejecutar el notebook F2.
- Incorporar evidencias de Fase 2.

Validaciones asociadas:

- Existencia de `notebooks/F2_Limpieza_Transformacion.ipynb`.
- Ejecución automática del notebook F2.
- Generación de `data/processed/gym_data_processed.csv`.
- Validación de columnas derivadas.
- Pull Request hacia `main`.
- GitHub Actions en estado exitoso.

---

## Flujo recomendado de trabajo

El flujo recomendado para trabajar con ramas es:

```text
Actualizar main
        ↓
Crear rama feature
        ↓
Realizar cambios
        ↓
Revisar cambios localmente
        ↓
Hacer commit descriptivo
        ↓
Hacer push de la rama
        ↓
Crear Pull Request hacia main
        ↓
Esperar validaciones de GitHub Actions
        ↓
Revisar resumen de GitHub Models
        ↓
Corregir errores si existen
        ↓
Fusionar a main solo si todo está validado
```

Este flujo evita que cambios incompletos lleguen directamente a la rama estable del proyecto.

---

## Relación entre ramas, commits y Pull Requests

Las ramas, commits y Pull Requests cumplen funciones distintas dentro del control de versiones.

| Elemento | Función |
|---|---|
| Rama | Aísla un conjunto de cambios relacionados con una tarea específica. |
| Commit | Registra un cambio concreto con un mensaje descriptivo. |
| Pull Request | Permite revisar, validar y discutir los cambios antes de integrarlos a `main`. |
| GitHub Actions | Valida automáticamente que el cambio no rompa la reproducibilidad. |
| GitHub Models | Genera un resumen técnico automático del cambio. |

La combinación de estos elementos permite mantener una trazabilidad clara del avance del proyecto.

---

## Commits recomendados

Los commits deben ser descriptivos, claros y relacionados con una tarea específica.

### Ejemplos de commits de Fase 1

```text
Crear estructura inicial del repositorio
Agregar dataset original de gimnasios
Crear notebook inicial de Fase 1
Actualizar README del proyecto
Agregar archivo de dependencias iniciales
Agregar mapa conceptual técnico
Agregar workflow de CI para Fase 1
Ejecutar notebook en CI
Corregir kernel de ejecucion del notebook en CI
Agregar resumen automatico de PR con GitHub Models
Agregar informe tecnico de Fase 1
Documentar Wiki del proyecto
```

### Ejemplos de commits de Fase 2

```text
Crear rama de trabajo para Fase 2
Agregar notebook de limpieza y transformacion Fase 2
Agregar pipeline de limpieza y validacion de datos
Generar dataset procesado de Fase 2
Actualizar CI para validar Fase 2
Actualizar README con documentacion de Fase 2
Documentar notebook Fase 2 en Wiki
Documentar pipeline de limpieza en Wiki
Agregar evidencias de Fase 2
Actualizar estructura del repositorio para Fase 2
```

---

## Commit recomendado para notebook Fase 2

Cuando se incorpora el notebook `F2_Limpieza_Transformacion.ipynb`, se recomienda usar:

```text
Agregar notebook de limpieza y transformacion Fase 2
```

Descripción:

```text
Se incorpora el notebook F2_Limpieza_Transformacion.ipynb con el pipeline de obtencion, limpieza, depuracion, transformacion, validacion y exportacion del dataset procesado para la Fase 2.
```

---

## Commit recomendado para README Fase 2

Cuando se actualiza el README agregando la Fase 2, se recomienda usar:

```text
Actualizar README con documentacion de Fase 2
```

Descripción:

```text
Se complementa el README manteniendo la documentacion de Fase 1 e incorporando el avance de Fase 2, incluyendo notebook de limpieza y transformacion, dataset procesado, variables derivadas, criterios de limpieza, validaciones tecnicas, CI/CD, evidencias y estado actual del proyecto.
```

---

## Commit recomendado para CI/CD Fase 2

Cuando se actualiza el workflow principal para validar Fase 2, se recomienda usar:

```text
Actualizar CI para validar Fase 2
```

Descripción:

```text
Se actualiza el workflow principal para validar la estructura de Fase 2, ejecutar el notebook F2_Limpieza_Transformacion.ipynb y verificar la generacion del dataset procesado.
```

---

## Commit recomendado para Wiki Fase 2

Cuando se agregan o actualizan páginas de Wiki relacionadas con Fase 2, se recomienda usar:

```text
Documentar Fase 2 en Wiki
```

Descripción:

```text
Se agregan y actualizan paginas de Wiki para documentar el notebook de Fase 2, el pipeline de limpieza y transformacion, el dataset procesado, las validaciones tecnicas, las evidencias y las decisiones metodologicas del proyecto.
```

---

## Pull Requests

Los Pull Requests permiten revisar cambios antes de integrarlos a `main`.

Cada Pull Request debe tener:

- Título claro.
- Descripción del cambio.
- Relación con la fase del proyecto.
- Archivos modificados.
- Validaciones realizadas.
- Riesgos o puntos de atención.
- Resultado esperado.
- Checks de GitHub Actions en estado exitoso.

---

## Pull Request recomendado para Fase 2

Título sugerido:

```text
Agregar pipeline de limpieza y transformacion Fase 2
```

Descripción sugerida:

```markdown
## Descripción

Este Pull Request incorpora el avance correspondiente a la Fase 2 del proyecto, centrado en la obtención, limpieza, depuración, transformación y validación técnica del dataset.

## Cambios principales

- Se agrega el notebook `F2_Limpieza_Transformacion.ipynb`.
- Se implementa un pipeline reproducible de limpieza y transformación.
- Se generan variables derivadas para análisis posteriores.
- Se exporta el dataset procesado en `data/processed/gym_data_processed.csv`.
- Se actualiza el README con documentación de Fase 2.
- Se actualiza la Wiki con documentación técnica ampliada.
- Se ajusta el workflow principal para validar Fase 2.

## Validaciones

- El dataset original carga correctamente.
- El notebook Fase 1 se ejecuta mediante CI.
- El notebook Fase 2 se ejecuta mediante CI.
- Se genera el dataset procesado.
- El dataset procesado contiene columnas derivadas.
- GitHub Actions finaliza correctamente.

## Resultado esperado

El proyecto queda preparado para avanzar hacia análisis exploratorio y visualizaciones en fases posteriores, manteniendo trazabilidad entre dataset original, notebook de transformación y dataset procesado.
```

---

## Uso de Issues y GitHub Projects

Además de ramas y Pull Requests, el proyecto puede utilizar Issues y GitHub Projects para organizar el trabajo.

### Issues

Los Issues permiten registrar tareas específicas.

Ejemplos de Issues para Fase 2:

```text
Crear notebook de limpieza y transformacion Fase 2
Actualizar CI para ejecutar notebook Fase 2
Documentar variables derivadas en Wiki
Agregar evidencias de Fase 2
Actualizar README con avance de Fase 2
```

Cada Issue puede incluir:

- Descripción de la tarea.
- Responsable.
- Checklist.
- Criterio de cierre.
- Relación con un Pull Request.

### GitHub Projects

GitHub Projects puede utilizarse como tablero de seguimiento.

Columnas recomendadas:

```text
Backlog
Por hacer
En progreso
En revisión
Validación CI/CD
Finalizado
```

Esto permite visualizar el avance del equipo y conectar tareas con Issues, Pull Requests y evidencias.

---

## Criterios para integrar cambios a `main`

Antes de fusionar un Pull Request a `main`, se deben cumplir estos criterios:

- El cambio pertenece a una rama `feature/`.
- El commit tiene un mensaje descriptivo.
- El Pull Request explica claramente el cambio.
- GitHub Actions finaliza correctamente.
- El notebook correspondiente se ejecuta sin errores.
- El dataset se carga correctamente.
- Si corresponde, el dataset procesado se genera correctamente.
- La documentación fue actualizada.
- No existen conflictos de merge.
- El equipo revisó el cambio.

---

## Relación con CI/CD

El control de versiones se conecta directamente con GitHub Actions.

Cada vez que se hace push a una rama `feature/**` o se abre un Pull Request hacia `main`, el workflow principal valida automáticamente el proyecto.

En Fase 2, esta validación incluye:

- Verificar estructura del repositorio.
- Instalar dependencias.
- Validar dataset original.
- Ejecutar notebook Fase 1.
- Ejecutar notebook Fase 2.
- Verificar generación de `data/processed/gym_data_processed.csv`.
- Validar columnas derivadas.

Esto permite detectar errores antes de integrar cambios a `main`.

---

## Relación con GitHub Models

GitHub Models se utiliza para generar resúmenes automáticos de Pull Requests.

Esto complementa el control de versiones porque ayuda a documentar:

- Qué cambió.
- Qué archivos fueron modificados.
- Qué impacto técnico tiene el cambio.
- Qué relación tiene con la fase del proyecto.
- Qué validaciones se recomiendan.
- Qué riesgos deben revisarse.

En Fase 2, GitHub Models es especialmente útil para documentar cambios relacionados con notebooks, dataset procesado, CI/CD, README, Wiki y evidencias.

---

## Buenas prácticas de control de versiones

Para mantener un repositorio ordenado y profesional, se recomienda:

- No trabajar directamente sobre `main`.
- Crear ramas `feature/` para cada cambio importante.
- Usar nombres de ramas claros.
- Hacer commits pequeños y descriptivos.
- Evitar commits genéricos como `cambios`, `actualizacion` o `fix`.
- Revisar archivos modificados antes de hacer commit.
- No subir archivos temporales innecesarios.
- No modificar directamente el dataset original.
- Crear Pull Requests para integrar cambios.
- Esperar que GitHub Actions pase correctamente.
- Resolver conflictos antes del merge.
- Mantener README y Wiki actualizados.
- Documentar evidencias por fase.

---

## Resultado esperado del control de versiones

El resultado esperado es que el repositorio mantenga una historia clara, ordenada y verificable del avance del proyecto.

Esto permite:

- Saber qué cambió.
- Saber quién trabajó en cada parte.
- Saber cuándo se hicieron los cambios.
- Revisar el propósito de cada modificación.
- Recuperar versiones anteriores si es necesario.
- Validar técnicamente los cambios antes de integrarlos.
- Mantener una rama `main` estable.
- Demostrar trazabilidad ante la evaluación del proyecto.