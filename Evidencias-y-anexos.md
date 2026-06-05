# Evidencias y anexos

## Propósito de las evidencias

Las evidencias permiten demostrar que el proyecto no solo fue planificado, sino también implementado técnicamente dentro del repositorio.

En el contexto de la Fase 1, las evidencias cumplen una función importante porque respaldan visualmente y documentalmente el avance realizado por el equipo. Estas evidencias permiten comprobar que existe una estructura de repositorio, un notebook reproducible, validaciones automáticas, control de versiones, Pull Requests, documentación técnica y uso de GitHub Models.

La documentación de evidencias fortalece la trazabilidad del proyecto, ya que permite vincular lo descrito en el informe, README y Wiki con elementos concretos implementados en GitHub.

---

## Ubicación recomendada para evidencias

Las evidencias del proyecto deben organizarse preferentemente en la carpeta:

```text
reports/fase1/
```

También se recomienda crear una subcarpeta específica para capturas:

```text
reports/fase1/evidencias/
```

La estructura sugerida sería:

```text
reports/
└── fase1/
    ├── informe_tecnico_fase1.pdf
    └── evidencias/
        ├── repositorio_github.png
        ├── readme_actualizado.png
        ├── notebook_ejecutado.png
        ├── github_actions_ok.png
        ├── ejecucion_notebook_ci.png
        ├── pull_request.png
        ├── github_models_resumen.png
        ├── historial_commits.png
        └── ramas_feature.png
```

Esta organización permite mantener el informe y sus respaldos dentro de una misma sección del repositorio.

---

## Evidencias actuales recomendadas

| Evidencia | Descripción | Ubicación sugerida |
|---|---|---|
| Mapa conceptual final | Imagen o PDF del mapa conceptual técnico del proyecto. | `docs/` |
| Informe técnico Fase 1 | Documento formal del entregable. | `reports/fase1/` |
| Captura del repositorio | Evidencia de la estructura del repositorio en GitHub. | `reports/fase1/evidencias/` |
| Captura del README | Evidencia de la documentación principal del proyecto. | `reports/fase1/evidencias/` |
| Captura del notebook | Evidencia del archivo `F1_Definicion.ipynb`. | `reports/fase1/evidencias/` |
| Captura del notebook ejecutado | Evidencia de que el notebook corre sin errores. | `reports/fase1/evidencias/` |
| Captura de GitHub Actions | Evidencia del workflow `CI - Validacion Fase 1`. | `reports/fase1/evidencias/` |
| Captura del paso `Ejecutar notebook Fase 1` | Evidencia de ejecución automática del notebook en CI. | `reports/fase1/evidencias/` |
| Captura de Pull Request | Evidencia del flujo de revisión antes del merge. | `reports/fase1/evidencias/` |
| Captura del resumen de GitHub Models | Evidencia del comentario automático generado por IA. | `reports/fase1/evidencias/` |
| Captura del historial de commits | Evidencia del control de versiones. | `reports/fase1/evidencias/` |
| Captura de ramas implementadas | Evidencia de la estrategia de ramas `feature/`. | `reports/fase1/evidencias/` |

---

## Anexos sugeridos para el informe

Los anexos del informe técnico pueden organizarse de la siguiente manera:

| Anexo | Contenido |
|---|---|
| Anexo A | Mapa conceptual técnico. |
| Anexo B | Evidencia del repositorio GitHub. |
| Anexo C | Evidencia del README actualizado. |
| Anexo D | Evidencia del notebook `F1_Definicion.ipynb`. |
| Anexo E | Evidencia del workflow `CI - Validacion Fase 1`. |
| Anexo F | Evidencia de ejecución automática del notebook en CI. |
| Anexo G | Evidencia de commits descriptivos. |
| Anexo H | Evidencia de ramas y Pull Requests. |
| Anexo I | Evidencia del resumen automático generado por GitHub Models. |
| Anexo J | Evidencia de estructura de carpetas del repositorio. |

Estos anexos permiten respaldar cada componente técnico implementado durante la Fase 1.

---

## Evidencia del mapa conceptual

El mapa conceptual debe estar almacenado en la carpeta:

```text
docs/
```

Ejemplo de archivo:

```text
docs/mapa_conceptual.pdf
```

o

```text
docs/mapa_conceptual.png
```

Esta evidencia representa visualmente el flujo reproducible, la relación entre problemática, dataset, herramientas científicas, documentación, control de versiones y fases posteriores del proyecto.

---

## Evidencia del repositorio GitHub

La captura del repositorio debe mostrar:

- Nombre del repositorio.
- Archivos principales.
- Carpetas principales.
- Estructura general.
- Presencia de `README.md`.
- Presencia de `requirements.txt`.
- Presencia de carpetas como `data/`, `notebooks/`, `docs/`, `reports/` y `.github/`.

Ejemplo de archivo sugerido:

```text
reports/fase1/evidencias/repositorio_github.png
```

Esta evidencia demuestra que el repositorio fue creado y organizado de acuerdo con la estructura planificada.

---

## Evidencia del README

La captura del README debe mostrar que el documento principal contiene información sobre:

- Descripción del proyecto.
- Problemática.
- Objetivos.
- Dataset.
- Herramientas utilizadas.
- Estructura del repositorio.
- Reproducibilidad.
- Ramas.
- CI/CD.
- GitHub Models.

Ejemplo de archivo sugerido:

```text
reports/fase1/evidencias/readme_actualizado.png
```

Esta evidencia permite demostrar que el repositorio cuenta con documentación inicial clara y actualizada.

---

## Evidencia del notebook

La evidencia del notebook debe mostrar el archivo:

```text
notebooks/F1_Definicion.ipynb
```

Se recomienda capturar:

- Título del notebook.
- Secciones Markdown.
- Carga de librerías.
- Carga del dataset.
- Revisión de columnas.
- Revisión de valores nulos.
- Alguna salida ejecutada.

Ejemplo de archivo sugerido:

```text
reports/fase1/evidencias/notebook_ejecutado.png
```

Esta evidencia permite demostrar que el notebook no es solo un archivo vacío, sino que integra documentación, código y resultados iniciales.

---

## Evidencia de GitHub Actions

La evidencia de GitHub Actions debe mostrar el workflow:

```text
CI - Validacion Fase 1
```

La captura debe mostrar estado exitoso, idealmente con color verde o mensaje de finalización correcta.

Ejemplo de archivo sugerido:

```text
reports/fase1/evidencias/github_actions_ok.png
```

Esta evidencia demuestra que el proyecto fue validado automáticamente por GitHub Actions.

---

## Evidencia de ejecución del notebook en CI

Además de capturar el workflow general, se recomienda capturar específicamente el paso:

```text
Ejecutar notebook Fase 1
```

Esta evidencia es importante porque demuestra que el notebook fue ejecutado automáticamente mediante `nbconvert`, y no solo revisado manualmente.

La captura debe mostrar que el paso terminó correctamente.

Ejemplo de archivo sugerido:

```text
reports/fase1/evidencias/ejecucion_notebook_ci.png
```

Esta evidencia fortalece la reproducibilidad técnica, ya que confirma que el notebook puede ejecutarse en un entorno limpio de GitHub Actions.

---

## Evidencia de Pull Requests

La evidencia de Pull Requests debe mostrar:

- Rama de origen.
- Rama de destino `main`.
- Título del Pull Request.
- Estado de validaciones.
- Comentarios o revisión.
- Si fue fusionado o está pendiente.

Ejemplo de archivo sugerido:

```text
reports/fase1/evidencias/pull_request.png
```

Esta evidencia demuestra que los cambios no se integran directamente a `main`, sino que pasan por un proceso de revisión.

---

## Evidencia de GitHub Models

La evidencia de GitHub Models debe mostrar el comentario automático generado en un Pull Request.

El comentario puede incluir:

- Tipo de cambio detectado.
- Archivos modificados.
- Impacto técnico.
- Relación con Fase 1.
- Validaciones recomendadas.
- Checklist automático.

Ejemplo de archivo sugerido:

```text
reports/fase1/evidencias/github_models_resumen.png
```

También puede utilizarse como evidencia el artifact generado:

```text
resumen-ai-pr
```

Esta evidencia demuestra que el proyecto incorpora documentación automática de cambios mediante GitHub Models.

---

## Evidencia del historial de commits

La captura del historial de commits debe mostrar mensajes descriptivos.

Ejemplos de commits esperados:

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

Ejemplo de archivo sugerido:

```text
reports/fase1/evidencias/historial_commits.png
```

Esta evidencia respalda el uso de control de versiones y trazabilidad.

---

## Evidencia de ramas implementadas

La captura de ramas debe mostrar las ramas `feature/` utilizadas por el equipo.

Ejemplos:

```text
main
feature/actualizar-notebook-f1
feature/actualizar-readme
feature/documentacion-fase1
feature/ci-cd
feature/dataset-validacion
feature/github-models-pr-summary
```

Ejemplo de archivo sugerido:

```text
reports/fase1/evidencias/ramas_feature.png
```

Esta evidencia permite demostrar la estrategia de trabajo colaborativo y separación de responsabilidades.

---

## Criterios para capturas de evidencia

Para que las evidencias sean útiles, las capturas deben cumplir los siguientes criterios:

- Ser claras y legibles.
- Mostrar el nombre del repositorio o archivo.
- Mostrar la ruta o contexto cuando sea posible.
- Mostrar estado exitoso si corresponde.
- No estar recortadas de forma que se pierda información importante.
- Tener nombres de archivo descriptivos.
- Estar guardadas en la carpeta correspondiente.
- Estar referenciadas en el informe o anexos.

---

## Relación entre evidencias y trazabilidad

Las evidencias permiten conectar los distintos componentes del proyecto:

| Componente | Evidencia asociada |
|---|---|
| Repositorio | Captura de estructura en GitHub. |
| Dataset | Captura de `data/raw/clean_gym_data.csv`. |
| Notebook | Captura de `F1_Definicion.ipynb`. |
| Dependencias | Captura de `requirements.txt`. |
| CI/CD | Captura de GitHub Actions. |
| Notebook en CI | Captura del paso `Ejecutar notebook Fase 1`. |
| Control de versiones | Captura de commits y ramas. |
| Pull Requests | Captura de PR hacia `main`. |
| GitHub Models | Captura del resumen automático. |
| Informe | PDF en `reports/fase1/`. |

---

## Relación con la documentación científica

Las evidencias no reemplazan la explicación técnica del informe, pero la respaldan.

Por ejemplo:

- Si el informe afirma que el notebook se ejecuta en CI, debe existir una captura del paso exitoso.
- Si el informe afirma que se usa GitHub Models, debe existir una captura del comentario automático.
- Si el informe afirma que se usan ramas, debe existir una captura de ramas o Pull Requests.
- Si el informe afirma que hay trazabilidad, debe existir evidencia del historial de commits.

Esto permite que la documentación sea verificable.

---

## Buenas prácticas para anexos

Al incorporar evidencias al informe, se recomienda:

- Nombrar cada anexo de forma clara.
- Insertar una breve explicación antes o después de cada captura.
- No incluir capturas innecesarias o repetidas.
- Asegurar que las imágenes sean legibles.
- Mantener un orden lógico.
- Relacionar cada evidencia con una sección del informe.

Ejemplo:

```text
Anexo F: Evidencia de ejecución del notebook en CI

La imagen muestra el paso "Ejecutar notebook Fase 1" dentro del workflow "CI - Validacion Fase 1". Este paso finaliza correctamente, lo que demuestra que el notebook puede ejecutarse automáticamente en GitHub Actions mediante nbconvert.
```

---

## Justificación técnica

La gestión de evidencias permite demostrar que el flujo reproducible fue implementado de manera real y no solo descrito. Cada captura o artifact respalda una parte del proceso técnico: organización del repositorio, ejecución del notebook, control de versiones, validaciones automáticas y documentación de cambios.

Esto fortalece la transparencia del proyecto y permite que otra persona pueda revisar cómo se construyó, validó y documentó el trabajo durante la Fase 1.

---

## Resultado esperado

Al finalizar la Fase 1, el proyecto debería contar con evidencias suficientes para demostrar:

- Existencia del repositorio.
- Estructura organizada.
- Dataset ubicado correctamente.
- Notebook implementado.
- Dependencias declaradas.
- Workflow de CI/CD funcionando.
- Notebook ejecutado automáticamente.
- Ramas y Pull Requests utilizados.
- Resumen automático de PR con GitHub Models.
- Informe y anexos guardados en `reports/fase1/`.

Estas evidencias permiten respaldar la entrega y demostrar un avance técnico coherente con un flujo reproducible de ciencia de datos.