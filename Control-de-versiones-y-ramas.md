# Control de versiones y ramas

## Propósito del control de versiones

El control de versiones permite registrar la evolución del proyecto, identificar qué cambios se realizaron, cuándo se hicieron y con qué propósito fueron incorporados.

En este proyecto se utiliza **Git** como sistema de control de versiones local y **GitHub** como plataforma remota de colaboración. Esto permite que el equipo trabaje de manera organizada, manteniendo trazabilidad sobre el desarrollo del repositorio, el notebook, la documentación, el dataset y los workflows de automatización.

El control de versiones no solo sirve para guardar cambios, sino también para justificar técnicamente cómo avanza el proyecto y cómo se protege la rama principal frente a modificaciones no validadas.

---

## Rama principal

La rama principal del repositorio es:

```text
main
```

| Rama | Uso |
|---|---|
| `main` | Contiene la versión estable del proyecto. Solo debe recibir cambios revisados, documentados y validados. |

La rama `main` representa el estado confiable del proyecto. Por esta razón, no se recomienda trabajar directamente sobre ella. Los cambios deben desarrollarse primero en ramas secundarias y luego integrarse mediante Pull Requests.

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
└── feature/github-models-pr-summary
```

---

## Ramas implementadas

| Rama | Propósito | Archivos o carpetas asociadas |
|---|---|---|
| `feature/actualizar-notebook-f1` | Modificar y validar el notebook principal de la Fase 1. | `notebooks/F1_Definicion.ipynb` |
| `feature/actualizar-readme` | Actualizar la documentación principal del repositorio. | `README.md` |
| `feature/documentacion-fase1` | Incorporar mapa conceptual, informe, anexos y evidencias. | `docs/`, `reports/fase1/` |
| `feature/ci-cd` | Configurar y ajustar workflows de GitHub Actions. | `.github/workflows/main.yml` |
| `feature/dataset-validacion` | Revisar dataset, estructura y validaciones asociadas. | `data/`, `data/raw/clean_gym_data.csv` |
| `feature/github-models-pr-summary` | Implementar resumen automático de Pull Requests con GitHub Models. | `.github/workflows/ai-pr-summary.yml` |

---

## Uso de cada rama

### `feature/actualizar-notebook-f1`

Esta rama se utiliza para trabajar sobre el notebook principal:

```text
notebooks/F1_Definicion.ipynb
```

Uso esperado:

- Agregar o corregir celdas Markdown.
- Actualizar problemática, objetivos o preguntas de análisis.
- Corregir carga del dataset.
- Agregar revisión de columnas, tipos de datos, nulos o duplicados.
- Incorporar visualizaciones preliminares.
- Verificar que el notebook se ejecute sin errores.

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
- Mantener coherencia entre README, notebook y Wiki.

Validaciones asociadas:

- Existencia del archivo `README.md`.
- Coherencia con la estructura del repositorio.
- Revisión del contenido antes de integrar a `main`.

---

### `feature/documentacion-fase1`

Esta rama se utiliza para documentos, anexos y evidencias.

Carpetas asociadas:

```text
docs/
reports/fase1/
```

Uso esperado:

- Agregar mapa conceptual.
- Incorporar informe técnico.
- Guardar capturas de GitHub Actions.
- Guardar evidencias del notebook ejecutado.
- Incorporar capturas de Pull Requests.
- Guardar evidencias de GitHub Models.
- Preparar anexos para la entrega.

Validaciones asociadas:

- Existencia de carpetas `docs` y `reports`.
- Organización correcta de evidencias.
- Coherencia con el informe técnico.

---

### `feature/ci-cd`

Esta rama se utiliza para trabajar sobre los workflows de automatización.

Archivo principal:

```text
.github/workflows/main.yml
```

Uso esperado:

- Configurar validaciones automáticas.
- Ajustar ejecución en ramas `feature/**`.
- Instalar dependencias desde `requirements.txt`.
- Ejecutar el notebook mediante `nbconvert`.
- Validar dataset, columnas y estructura.
- Corregir errores del pipeline.

Validaciones asociadas:

- Revisión de sintaxis YAML.
- Ejecución correcta de GitHub Actions.
- Validación de estructura del proyecto.
- Validación de dataset.
- Ejecución del notebook en CI.

---

### `feature/dataset-validacion`

Esta rama se utiliza para revisar el dataset y sus validaciones.

Archivo principal:

```text
data/raw/clean_gym_data.csv
```

Uso esperado:

- Confirmar que el dataset está en la ruta correcta.
- Validar que el archivo puede cargarse con Pandas.
- Revisar columnas esperadas.
- Verificar que el dataset no esté vacío.
- Preparar futuras reglas de limpieza o validación.

Validaciones asociadas:

- Existencia del archivo CSV.
- Carga correcta mediante Pandas.
- Presencia de columnas principales.
- Validación de filas y columnas.

---

### `feature/github-models-pr-summary`

Esta rama se utiliza para implementar el resumen automático de Pull Requests mediante GitHub Models.

Archivo principal:

```text
.github/workflows/ai-pr-summary.yml
```

Uso esperado:

- Crear workflow de resumen automático.
- Clasificar cambios del Pull Request.
- Generar comentario automático en el PR.
- Guardar resumen como artifact.
- Incorporar checklist automático de revisión.

Validaciones asociadas:

- Sintaxis correcta del workflow.
- Permisos para `models: read`.
- Generación de resumen en Pull Requests.
- Comentario automático dentro del PR.

---

## Flujo de trabajo recomendado

El flujo de trabajo definido para el equipo es:

```text
Actualizar main
        ↓
Crear rama feature
        ↓
Realizar cambios
        ↓
Commit descriptivo
        ↓
Push origin
        ↓
Crear Pull Request hacia main
        ↓
GitHub Actions valida
        ↓
GitHub Models resume el cambio
        ↓
Revisión del equipo
        ↓
Merge a main si todo está correcto
```

---

## Procedimiento paso a paso

### 1. Actualizar `main`

Antes de crear una nueva rama, se debe asegurar que `main` esté actualizada.

En GitHub Desktop:

```text
Current Branch → main
Fetch origin
Pull origin
```

Esto evita trabajar sobre una versión antigua del repositorio.

---

### 2. Crear una rama `feature/`

La nueva rama debe crearse desde `main`.

Ejemplos:

```text
feature/actualizar-notebook-f1
feature/actualizar-readme
feature/ci-cd
```

La rama debe tener un nombre claro que indique su propósito.

---

### 3. Realizar cambios

Cada rama debe enfocarse en un tipo de cambio específico.

Ejemplo:

| Rama | Cambios esperados |
|---|---|
| `feature/actualizar-notebook-f1` | Solo cambios en el notebook. |
| `feature/actualizar-readme` | Solo cambios en README. |
| `feature/ci-cd` | Cambios en workflows. |
| `feature/documentacion-fase1` | Documentos, anexos o evidencias. |

Esto ayuda a reducir conflictos y facilita la revisión.

---

### 4. Hacer commit descriptivo

Los commits deben ser breves, claros y asociados a cambios específicos.

Ejemplos:

```text
Crear estructura inicial del repositorio
Agregar dataset original de gimnasios
Crear notebook inicial de Fase 1
Actualizar README del proyecto
Agregar workflow de CI para Fase 1
Ejecutar notebook en CI
Corregir kernel de ejecucion del notebook en CI
Agregar resumen automatico de PR con GitHub Models
Documentar estrategia de ramas en README
```

---

### 5. Hacer push de la rama

Después del commit, se debe subir la rama a GitHub:

```text
Push origin
```

Esto permite crear el Pull Request.

---

### 6. Crear Pull Request hacia `main`

El Pull Request debe tener:

- Título claro.
- Descripción del cambio.
- Archivos modificados.
- Relación con la Fase 1.
- Validaciones realizadas o esperadas.

Ejemplo de título:

```text
Actualizar notebook Fase 1
```

Ejemplo de descripción:

```text
Este Pull Request actualiza el notebook F1_Definicion.ipynb, incorporando mejoras en la carga del dataset, revisión de columnas y documentación metodológica inicial.
```

---

### 7. Esperar validaciones

Al crear o actualizar un Pull Request, se ejecutan los workflows configurados.

Validaciones principales:

```text
CI - Validacion Fase 1
AI - Resumen de Pull Request
```

El workflow principal valida técnicamente el proyecto. El workflow de GitHub Models genera una explicación automática del cambio.

---

### 8. Revisar resultados

Antes de hacer merge, se debe revisar:

- Que GitHub Actions esté en verde.
- Que el notebook se ejecute correctamente.
- Que no existan conflictos.
- Que el resumen de GitHub Models sea coherente.
- Que el cambio corresponda realmente a la rama utilizada.

---

### 9. Integrar a `main`

Si todo está correcto, el Pull Request puede fusionarse con `main`.

Después del merge, `main` queda actualizada con una versión validada del proyecto.

---

## Convención de nombres de ramas

Se recomienda usar el siguiente formato:

```text
feature/nombre-del-cambio
```

Ejemplos:

```text
feature/actualizar-notebook-f1
feature/documentacion-fase1
feature/ci-cd
feature/dataset-validacion
```

El nombre debe ser descriptivo y estar relacionado con el propósito del cambio.

---

## Convención de commits

Los commits deben cumplir tres condiciones:

1. Ser breves.
2. Ser descriptivos.
3. Indicar una acción concreta.

Ejemplos correctos:

```text
Actualizar notebook Fase 1
Agregar validacion de dataset
Corregir ruta del dataset
Documentar uso de GitHub Models
Ejecutar notebook en CI
```

Ejemplos poco recomendados:

```text
cambios
arreglo
update
cosas nuevas
final
```

---

## Pull Requests

Los Pull Requests permiten revisar los cambios antes de integrarlos a `main`.

Un buen Pull Request debe responder:

| Pregunta | Respuesta esperada |
|---|---|
| ¿Qué se modificó? | Describir archivos o secciones cambiadas. |
| ¿Por qué se modificó? | Justificar la necesidad del cambio. |
| ¿Qué impacto tiene? | Indicar si afecta notebook, dataset, README, CI/CD o evidencias. |
| ¿Fue validado? | Confirmar si GitHub Actions pasó correctamente. |
| ¿Debe revisarse algo manualmente? | Indicar si se requiere revisar notebook, dataset o documentación. |

---

## Conflictos entre ramas

Un conflicto puede ocurrir cuando el mismo archivo fue editado en dos ramas diferentes.

Ejemplos de archivos propensos a conflicto:

```text
README.md
.github/workflows/main.yml
.github/workflows/ai-pr-summary.yml
notebooks/F1_Definicion.ipynb
```

Para reducir conflictos:

- Crear ramas desde `main` actualizada.
- Evitar editar el mismo archivo en varias ramas al mismo tiempo.
- Separar cambios por propósito.
- Hacer Pull Request pequeños y específicos.
- Resolver conflictos antes de hacer merge.

---

## Relación con CI/CD

El control de versiones está conectado directamente con GitHub Actions.

Cuando se hace push a una rama `feature/**` o se abre un Pull Request hacia `main`, el workflow valida automáticamente:

- Estructura del repositorio.
- Instalación de dependencias.
- Existencia del dataset.
- Carga del dataset.
- Columnas esperadas.
- Ejecución del notebook.

Esto evita integrar cambios que rompan la reproducibilidad del proyecto.

---

## Relación con GitHub Models

Cuando se crea un Pull Request hacia `main`, el workflow de GitHub Models genera un resumen automático.

Ese resumen indica:

- Tipo de cambio.
- Archivos modificados.
- Impacto técnico.
- Relación con Fase 1.
- Riesgos o puntos de atención.
- Validaciones recomendadas.
- Checklist automático.

Esto ayuda a mejorar la documentación del proceso de revisión.

---

## Justificación técnica

La estrategia de ramas, commits y Pull Requests fortalece la trazabilidad del proyecto porque permite reconstruir la historia de los cambios.

Cada modificación importante queda asociada a:

- Una rama.
- Un commit.
- Un Pull Request.
- Una validación automática.
- Un resumen generado por GitHub Models.

Esto permite demostrar que el proyecto no solo fue desarrollado, sino también controlado, revisado y documentado.

---

## Resultado esperado

Con esta estrategia, el equipo puede:

- Trabajar de forma paralela sin afectar `main`.
- Registrar cambios con claridad.
- Validar automáticamente el proyecto.
- Reducir errores antes del merge.
- Mantener documentación de cada cambio.
- Fortalecer la reproducibilidad y trazabilidad del análisis.

La rama `main` debe mantenerse como la versión estable y validada del proyecto.