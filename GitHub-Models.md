# GitHub Models

## Propósito de GitHub Models en el proyecto

El proyecto incorpora **GitHub Models** como una mejora complementaria al flujo de trabajo reproducible. Su función principal es apoyar la documentación automática de los cambios realizados mediante Pull Requests.

Mientras el workflow principal de CI/CD valida técnicamente el proyecto, GitHub Models ayuda a generar una explicación automática del impacto de cada cambio. Esto fortalece la trazabilidad, ya que cada Pull Request queda acompañado por un resumen técnico que indica qué archivos fueron modificados, qué tipo de cambio se realizó y qué validaciones se recomiendan antes de integrar los cambios a `main`.

GitHub Models no reemplaza la revisión del equipo ni las validaciones de GitHub Actions. Su rol es complementar el proceso de revisión colaborativa mediante una síntesis generada automáticamente.

---

## Workflow asociado

El workflow asociado a GitHub Models se encuentra en:

```text
.github/workflows/ai-pr-summary.yml
```

Nombre del workflow:

```text
AI - Resumen de Pull Request
```

Este archivo define el proceso automático que se ejecuta cuando se abre, actualiza o reabre un Pull Request hacia la rama `main`.

---

## Cuándo se ejecuta

El workflow se ejecuta cuando ocurre alguno de estos eventos en un Pull Request hacia `main`:

```yaml
on:
  pull_request:
    branches:
      - main
    types:
      - opened
      - synchronize
      - reopened
```

| Evento | Descripción |
|---|---|
| `opened` | Se ejecuta cuando se abre un Pull Request hacia `main`. |
| `synchronize` | Se ejecuta cuando se suben nuevos commits a un Pull Request ya existente. |
| `reopened` | Se ejecuta cuando se vuelve a abrir un Pull Request previamente cerrado. |

Esto permite que el resumen se genere o actualice automáticamente durante el ciclo de revisión del Pull Request.

---

## Permisos utilizados

El workflow requiere permisos específicos para funcionar correctamente:

```yaml
permissions:
  contents: read
  pull-requests: write
  issues: write
  models: read
```

| Permiso | Propósito |
|---|---|
| `contents: read` | Permite leer archivos del repositorio. |
| `pull-requests: write` | Permite interactuar con Pull Requests. |
| `issues: write` | Permite publicar o actualizar comentarios en el Pull Request. |
| `models: read` | Permite utilizar GitHub Models desde GitHub Actions. |

Estos permisos son necesarios para que el workflow pueda leer los cambios, generar el resumen y publicarlo como comentario dentro del Pull Request.

---

## Funcionamiento general

El workflow sigue esta secuencia:

```text
Pull Request hacia main
        ↓
GitHub Actions ejecuta AI - Resumen de Pull Request
        ↓
Se descargan los archivos del repositorio
        ↓
Se identifican los archivos modificados
        ↓
Se clasifica el tipo de cambio
        ↓
Se construye un contexto técnico del proyecto
        ↓
GitHub Models genera un resumen automático
        ↓
Se agrega un checklist de revisión
        ↓
El resumen se guarda como artifact
        ↓
El resumen se publica o actualiza como comentario en el Pull Request
```

Este proceso permite que cada Pull Request quede documentado automáticamente.

---

## Identificación de archivos modificados

El workflow obtiene los archivos modificados en el Pull Request mediante un comando similar a:

```bash
git diff --name-only origin/main...HEAD | tee cambios.txt
```

El archivo temporal `cambios.txt` contiene la lista de archivos modificados.

Ejemplo:

```text
README.md
notebooks/F1_Definicion.ipynb
.github/workflows/main.yml
```

Este archivo no queda guardado en el repositorio, ya que se genera temporalmente dentro del entorno de GitHub Actions.

---

## Clasificación automática del tipo de cambio

El workflow clasifica el Pull Request según los archivos modificados.

| Tipo de cambio | Archivos o carpetas consideradas |
|---|---|
| Notebook | `notebooks/` |
| Documentación | `README.md` |
| Dataset | `data/` |
| CI/CD | `.github/workflows/` |
| Documentación técnica | `docs/` |
| Informe o evidencias | `reports/` |
| Mixto | Cuando se modifican archivos de más de una categoría. |

Esta clasificación permite orientar la revisión del Pull Request.

Por ejemplo:

- Si se modifica `notebooks/F1_Definicion.ipynb`, el cambio se clasifica como `notebook`.
- Si se modifica `.github/workflows/main.yml`, el cambio se clasifica como `ci-cd`.
- Si se modifican `README.md` y `notebooks/F1_Definicion.ipynb`, el cambio se clasifica como `mixto`.

---

## Contexto enviado al modelo

Antes de llamar a GitHub Models, el workflow construye un contexto técnico del proyecto. Este contexto incluye:

- Nombre del proyecto.
- Objetivo del proyecto.
- Tipo de cambio detectado.
- Archivos modificados.
- Estructura esperada del repositorio.
- Ramas utilizadas.
- Indicaciones sobre qué debe analizar el modelo.

Este contexto permite que el resumen generado sea específico al proyecto y no una respuesta genérica.

---

## Modelo utilizado

El workflow utiliza un modelo disponible mediante GitHub Models, por ejemplo:

```yaml
model: openai/gpt-4o-mini
```

El modelo analiza el contexto del Pull Request y genera un resumen técnico en español.

---

## Contenido del resumen automático

El resumen generado por GitHub Models incluye las siguientes secciones:

```text
Resumen automatico del Pull Request
Tipo de cambio detectado
Archivos modificados
Impacto tecnico
Relacion con Fase 1
Riesgos o puntos de atencion
Validaciones recomendadas
Observacion final
Checklist automatico de revision
```

---

## Ejemplo de estructura del resumen

El comentario generado puede tener una estructura similar a:

```markdown
## Resumen automatico del Pull Request

**Tipo de cambio detectado:** notebook

**Archivos modificados:**
- `notebooks/F1_Definicion.ipynb`

**Impacto tecnico:**
Se actualiza el notebook principal de Fase 1, incorporando ajustes en la carga del dataset y documentación metodológica inicial. Este cambio afecta la reproducibilidad porque el notebook forma parte central del flujo ejecutable del proyecto.

**Relacion con Fase 1:**
El cambio aporta a la implementación inicial del entorno reproducible y a la documentación técnica del proceso.

**Riesgos o puntos de atencion:**
Se debe verificar que el notebook mantenga rutas relativas y que se ejecute correctamente mediante GitHub Actions.

**Validaciones recomendadas:**
- Revisar que el workflow `CI - Validacion Fase 1` pase correctamente.
- Ejecutar el notebook si fue modificado.
- Revisar que el README y la Wiki sigan alineados.

**Observacion final:**
El Pull Request parece seguro para fusionarse a `main`, siempre que las validaciones pasen.
```

---

## Checklist automático

Además del resumen generado por el modelo, el workflow agrega un checklist automático de revisión.

Ejemplo:

```markdown
## Checklist automatico de revision

- [ ] El workflow principal CI - Validacion Fase 1 esta en verde.
- [ ] El Pull Request fue revisado antes de fusionarse a main.
- [ ] Los cambios son coherentes con el objetivo de Fase 1.
- [ ] La estructura del repositorio se mantiene ordenada.
- [ ] Se ejecuto el notebook F1_Definicion.ipynb sin errores, si fue modificado.
- [ ] Se reviso que el README mantenga formato y contenido actualizado, si fue modificado.
- [ ] Se verifico que el dataset mantenga columnas y estructura esperada, si fue modificado.
```

Este checklist ayuda al equipo a revisar los aspectos mínimos antes de fusionar cambios.

---

## Dónde se puede ver el resumen

El resumen generado por GitHub Models puede revisarse en tres lugares:

| Ubicación | Descripción |
|---|---|
| Comentario en el Pull Request | El workflow publica o actualiza un comentario dentro del Pull Request. |
| Logs de GitHub Actions | El resumen aparece en el paso donde se muestra el archivo `resumen_ai.md`. |
| Artifact descargable | El resumen se guarda como artifact con el nombre `resumen-ai-pr`. |

---

## Comentario único actualizado

El workflow utiliza un marcador interno para evitar comentarios duplicados:

```text
<!-- ai-pr-summary -->
```

Esto permite que, si el Pull Request se actualiza con nuevos commits, el workflow no cree un comentario nuevo cada vez. En su lugar, busca el comentario anterior y lo actualiza.

Esto mantiene el Pull Request más ordenado y evita acumulación de comentarios automáticos.

---

## Artifact generado

El workflow guarda el resumen en un archivo temporal:

```text
resumen_ai.md
```

Luego lo sube como artifact bajo el nombre:

```text
resumen-ai-pr
```

Este artifact puede descargarse desde la ejecución del workflow en la pestaña **Actions** de GitHub.

El artifact sirve como evidencia del proceso de revisión automática.

---

## Resumen de respaldo

El workflow incluye un mecanismo de respaldo en caso de que GitHub Models falle.

Si el modelo no responde por permisos, límites o un error temporal, se genera un resumen básico basado en los archivos modificados. Esto evita que el workflow quede sin salida documental.

El resumen de respaldo incluye:

- Tipo de cambio detectado.
- Archivos modificados.
- Impacto técnico básico.
- Relación con Fase 1.
- Validaciones recomendadas.
- Observación final.

---

## Relación con el CI/CD principal

GitHub Models no reemplaza al workflow principal de CI/CD.

| Workflow | Archivo | Función |
|---|---|---|
| CI/CD principal | `.github/workflows/main.yml` | Valida estructura, dependencias, dataset, columnas y notebook. |
| GitHub Models | `.github/workflows/ai-pr-summary.yml` | Genera resumen automático del Pull Request. |

Ambos workflows se complementan:

- `main.yml` responde si el proyecto funciona técnicamente.
- `ai-pr-summary.yml` explica qué cambió y qué se debe revisar.

---

## Relación con la trazabilidad

GitHub Models fortalece la trazabilidad porque cada Pull Request queda acompañado por una explicación automática del cambio.

Esto permite registrar:

- Qué archivos fueron modificados.
- Qué tipo de cambio se realizó.
- Qué impacto técnico podría tener.
- Qué validaciones deben revisarse.
- Qué riesgos deben considerarse.

De esta manera, el historial del proyecto no queda limitado solo a commits, sino que también incluye explicaciones automáticas de los cambios.

---

## Relación con la documentación científica

En un proyecto de ciencia de datos reproducible, la documentación no solo debe describir resultados, sino también decisiones y cambios técnicos.

GitHub Models aporta a esta documentación porque ayuda a registrar automáticamente el contexto de cada Pull Request.

Por ejemplo, si se modifica el notebook, el resumen puede indicar que se debe revisar la ejecución, las rutas del dataset y la coherencia metodológica. Si se modifica el dataset, puede recomendar validar columnas y estructura.

---

## Riesgos o consideraciones

Aunque GitHub Models es útil, su resultado debe revisarse manualmente.

Consideraciones:

- El resumen puede ser incompleto o demasiado general.
- No reemplaza la validación técnica.
- No debe aprobar cambios automáticamente.
- No interpreta completamente el contenido del notebook.
- Depende de permisos y disponibilidad del servicio.
- Debe usarse como apoyo, no como decisión final.

---

## Justificación técnica

Se incorporó GitHub Models porque permite mejorar la documentación automática del flujo colaborativo. Cada Pull Request queda acompañado por una explicación técnica generada en función de los archivos modificados y del contexto del proyecto.

Esta integración permite responder a tres necesidades:

1. Mejorar la trazabilidad de los cambios.
2. Facilitar la revisión colaborativa.
3. Documentar el impacto técnico de cada modificación.

Al combinar GitHub Actions con GitHub Models, el proyecto no solo valida que los archivos funcionen, sino que también documenta qué cambió y por qué ese cambio debe revisarse.

---

## Resultado esperado

Con este workflow, cada Pull Request hacia `main` debería generar:

- Un resumen técnico automático.
- Una clasificación del tipo de cambio.
- Una lista de archivos modificados.
- Recomendaciones de validación.
- Un checklist de revisión.
- Un artifact descargable.
- Un comentario actualizado en el Pull Request.

Esto fortalece la documentación, la revisión colaborativa y la trazabilidad del proyecto.