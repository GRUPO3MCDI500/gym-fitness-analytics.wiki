# Evidencias y anexos

## Propósito de las evidencias

Las evidencias permiten demostrar que el proyecto no solo fue planificado, sino también implementado técnicamente dentro del repositorio.

En el contexto de la **Fase 1**, las evidencias cumplen una función importante porque respaldan visualmente y documentalmente el avance realizado por el equipo. Estas evidencias permiten comprobar que existe una estructura de repositorio, un notebook reproducible, validaciones automáticas, control de versiones, Pull Requests, documentación técnica y uso de GitHub Models.

En el contexto de la **Fase 2**, las evidencias permiten demostrar que el equipo implementó un pipeline reproducible de obtención, limpieza, depuración, transformación y validación técnica del dataset. También permiten comprobar que se generó un dataset procesado, que el notebook de Fase 2 se ejecuta correctamente y que el workflow de GitHub Actions valida automáticamente el nuevo proceso.

La documentación de evidencias fortalece la trazabilidad del proyecto, ya que permite vincular lo descrito en el informe, README, Wiki y notebooks con elementos concretos implementados en GitHub.

---

## Ubicación recomendada para evidencias

Las evidencias del proyecto deben organizarse por fase.

Para Fase 1:

```text
reports/fase1/
reports/fase1/evidencias/
```

Para Fase 2:

```text
reports/fase2/
reports/fase2/evidencias/
```

Esta organización permite mantener separados los respaldos de cada entrega y facilita la revisión del avance del proyecto.

---

## Estructura sugerida de evidencias

La estructura recomendada es:

```text
reports/
├── fase1/
│   ├── informe_tecnico_fase1.pdf
│   └── evidencias/
│       ├── repositorio_github.png
│       ├── readme_actualizado.png
│       ├── notebook_fase1_ejecutado.png
│       ├── github_actions_fase1_ok.png
│       ├── ejecucion_notebook_fase1_ci.png
│       ├── pull_request_fase1.png
│       ├── github_models_resumen_fase1.png
│       ├── historial_commits_fase1.png
│       └── ramas_feature_fase1.png
│
└── fase2/
    ├── informe_tecnico_fase2.pdf
    └── evidencias/
        ├── notebook_fase2_ejecutado.png
        ├── diagnostico_inicial_dataset.png
        ├── validacion_columnas_f2.png
        ├── revision_nulos_f2.png
        ├── revision_duplicados_f2.png
        ├── validacion_rangos_f2.png
        ├── variables_derivadas_f2.png
        ├── normalizacion_variables_f2.png
        ├── exportacion_dataset_procesado.png
        ├── validacion_dataset_procesado.png
        ├── github_actions_fase2_ok.png
        ├── pull_request_fase2.png
        └── github_models_resumen_fase2.png
```

Esta estructura permite mantener el informe y sus respaldos dentro de una misma sección del repositorio.

---

## Evidencias recomendadas para Fase 1

| Evidencia | Descripción | Ubicación sugerida |
|---|---|---|
| Mapa conceptual final | Imagen o PDF del mapa conceptual técnico del proyecto. | `docs/` |
| Informe técnico Fase 1 | Documento formal del entregable. | `reports/fase1/` |
| Captura del repositorio | Evidencia de la estructura del repositorio en GitHub. | `reports/fase1/evidencias/` |
| Captura del README | Evidencia de la documentación principal del proyecto. | `reports/fase1/evidencias/` |
| Captura del notebook Fase 1 | Evidencia del archivo `F1_Definicion.ipynb`. | `reports/fase1/evidencias/` |
| Captura del notebook Fase 1 ejecutado | Evidencia de que el notebook corre sin errores. | `reports/fase1/evidencias/` |
| Captura de GitHub Actions Fase 1 | Evidencia del workflow `CI - Validacion Fase 1`. | `reports/fase1/evidencias/` |
| Captura del paso `Ejecutar notebook Fase 1` | Evidencia de ejecución automática del notebook en CI. | `reports/fase1/evidencias/` |
| Captura de Pull Request Fase 1 | Evidencia del flujo de revisión antes del merge. | `reports/fase1/evidencias/` |
| Captura del resumen de GitHub Models | Evidencia del comentario automático generado por IA. | `reports/fase1/evidencias/` |
| Captura del historial de commits | Evidencia del control de versiones. | `reports/fase1/evidencias/` |
| Captura de ramas implementadas | Evidencia de la estrategia de ramas `feature/`. | `reports/fase1/evidencias/` |

---

## Evidencias recomendadas para Fase 2

| Evidencia | Descripción | Ubicación sugerida |
|---|---|---|
| Notebook Fase 2 ejecutado | Evidencia de que `F2_Limpieza_Transformacion.ipynb` se ejecuta sin errores. | `reports/fase2/evidencias/` |
| Diagnóstico inicial del dataset | Evidencia de revisión de filas, columnas, tipos de datos, nulos y valores únicos. | `reports/fase2/evidencias/` |
| Validación de columnas F2 | Evidencia de que las columnas esperadas están presentes. | `reports/fase2/evidencias/` |
| Revisión de valores nulos | Evidencia del conteo de nulos antes y después del tratamiento. | `reports/fase2/evidencias/` |
| Revisión de duplicados | Evidencia de duplicados detectados y tratados. | `reports/fase2/evidencias/` |
| Validación de rangos | Evidencia de revisión de rangos válidos para tasas, porcentajes y variables no negativas. | `reports/fase2/evidencias/` |
| Variables derivadas | Evidencia de creación de `memberships_per_100k`, `gyms_per_100k`, `revenue_per_membership_usd` y `periodo`. | `reports/fase2/evidencias/` |
| Normalización de variables | Evidencia de columnas normalizadas con sufijo `_norm`. | `reports/fase2/evidencias/` |
| Exportación del dataset procesado | Evidencia de generación de `data/processed/gym_data_processed.csv`. | `reports/fase2/evidencias/` |
| Validación del dataset procesado | Evidencia de carga y revisión final del archivo procesado. | `reports/fase2/evidencias/` |
| GitHub Actions Fase 2 | Evidencia del workflow `CI - Validacion Fases 1 y 2` ejecutado correctamente. | `reports/fase2/evidencias/` |
| Pull Request Fase 2 | Evidencia del proceso de integración desde `feature/fase2-limpieza-transformacion` hacia `main`. | `reports/fase2/evidencias/` |
| GitHub Models Fase 2 | Evidencia del resumen automático generado en el Pull Request de Fase 2. | `reports/fase2/evidencias/` |

---

## Anexos sugeridos para el informe de Fase 1

Los anexos del informe técnico de Fase 1 pueden organizarse de la siguiente manera:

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

## Anexos sugeridos para el informe de Fase 2

Los anexos del informe técnico de Fase 2 pueden organizarse de la siguiente manera:

| Anexo | Contenido |
|---|---|
| Anexo A | Evidencia del notebook `F2_Limpieza_Transformacion.ipynb`. |
| Anexo B | Evidencia del diagnóstico inicial del dataset. |
| Anexo C | Evidencia de validación de columnas esperadas. |
| Anexo D | Evidencia de revisión de valores nulos. |
| Anexo E | Evidencia de revisión de duplicados. |
| Anexo F | Evidencia de validación de rangos. |
| Anexo G | Evidencia de creación de variables derivadas. |
| Anexo H | Evidencia de normalización de variables seleccionadas. |
| Anexo I | Evidencia de exportación de `gym_data_processed.csv`. |
| Anexo J | Evidencia de validación final del dataset procesado. |
| Anexo K | Evidencia de GitHub Actions ejecutando Fase 2. |
| Anexo L | Evidencia del Pull Request de Fase 2. |
| Anexo M | Evidencia del resumen automático generado por GitHub Models. |

Estos anexos permiten demostrar que la Fase 2 no solo fue descrita, sino también implementada, ejecutada, validada y documentada.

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

Para Fase 2, también se recomienda una captura donde se visualicen:

- `notebooks/F2_Limpieza_Transformacion.ipynb`.
- `data/processed/`.
- `reports/fase2/`.
- `.github/workflows/main.yml`.

Ejemplo de archivo sugerido:

```text
reports/fase2/evidencias/repositorio_fase2.png
```

Esta evidencia demuestra que el repositorio fue creado y organizado de acuerdo con la estructura planificada.

---

## Evidencia del README

La captura del README debe mostrar que el documento principal contiene información sobre:

- Descripción del proyecto.
- Problemática.
- Objetivos.
- Dataset.
- Dataset procesado.
- Variables derivadas de Fase 2.
- Herramientas utilizadas.
- Estructura del repositorio.
- Reproducibilidad.
- Ramas.
- CI/CD.
- GitHub Models.
- Estado actual del proyecto.

Ejemplo de archivo sugerido:

```text
reports/fase2/evidencias/readme_actualizado_fase2.png
```

Esta evidencia permite demostrar que el repositorio cuenta con documentación clara, actualizada y coherente con el avance de Fase 2.

---

## Evidencia del notebook Fase 1

La evidencia del notebook Fase 1 debe mostrar el archivo:

```text
notebooks/F1_Definicion.ipynb
```

o la versión complementaria:

```text
notebooks/F1_Definicion_v2.ipynb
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
reports/fase1/evidencias/notebook_fase1_ejecutado.png
```

Esta evidencia permite demostrar que el notebook no es solo un archivo vacío, sino que integra documentación, código y resultados iniciales.

---

## Evidencia del notebook Fase 2

La evidencia del notebook Fase 2 debe mostrar el archivo:

```text
notebooks/F2_Limpieza_Transformacion.ipynb
```

Se recomienda capturar:

- Título del notebook.
- Celdas Markdown explicativas.
- Carga del dataset original.
- Funciones auxiliares implementadas.
- Diagnóstico inicial.
- Validación de columnas.
- Tratamiento de duplicados.
- Tratamiento de valores nulos.
- Creación de variables derivadas.
- Normalización de variables.
- Exportación del dataset procesado.
- Validación final.

Ejemplo de archivo sugerido:

```text
reports/fase2/evidencias/notebook_fase2_ejecutado.png
```

Esta evidencia permite demostrar que el notebook de Fase 2 implementa el pipeline técnico requerido para la entrega.

---

## Evidencia del diagnóstico inicial

El diagnóstico inicial permite demostrar que el equipo revisó el estado del dataset antes de aplicar transformaciones.

La captura debe mostrar elementos como:

- Cantidad de filas.
- Cantidad de columnas.
- Tipos de datos.
- Valores nulos.
- Porcentaje de valores nulos.
- Valores únicos por columna.

Ejemplo de archivo sugerido:

```text
reports/fase2/evidencias/diagnostico_inicial_dataset.png
```

Esta evidencia respalda las decisiones de limpieza aplicadas posteriormente.

---

## Evidencia de validación de columnas Fase 2

La evidencia de validación de columnas debe mostrar que el dataset contiene las columnas principales esperadas:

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

La captura ideal debe mostrar que no existen columnas faltantes.

Ejemplo de archivo sugerido:

```text
reports/fase2/evidencias/validacion_columnas_f2.png
```

Esta evidencia demuestra que el pipeline trabaja sobre una estructura de datos coherente con el proyecto.

---

## Evidencia de revisión de valores nulos

La evidencia de valores nulos debe mostrar:

- Nulos antes del tratamiento.
- Regla aplicada para variables categóricas.
- Regla aplicada para variables numéricas.
- Nulos después del tratamiento.

Criterios aplicados:

| Tipo de variable | Tratamiento |
|---|---|
| Variables categóricas | Reemplazo por `No especificado`. |
| Variables numéricas | Reemplazo por la mediana. |
| Variable `year` | No se imputa. |

Ejemplo de archivo sugerido:

```text
reports/fase2/evidencias/revision_nulos_f2.png
```

Esta evidencia permite demostrar que el tratamiento de nulos fue controlado y documentado.

---

## Evidencia de revisión de duplicados

La evidencia de duplicados debe mostrar:

- Cantidad de duplicados detectados.
- Cantidad de filas antes del tratamiento.
- Cantidad de filas después del tratamiento.
- Cantidad de duplicados eliminados.

Ejemplo de archivo sugerido:

```text
reports/fase2/evidencias/revision_duplicados_f2.png
```

Esta evidencia demuestra que el equipo verificó si existían registros repetidos que pudieran afectar los análisis posteriores.

---

## Evidencia de validación de rangos

La evidencia de validación de rangos debe mostrar que se revisaron límites razonables para las variables numéricas.

Variables de tasa o porcentaje validadas entre 0 y 1:

```text
fitness_participation_rate
gym_penetration_rate
urban_population_percentage
obesity_rate
insufficient_physical_activity_pct
```

Variables no negativas:

```text
gym_memberships
total_health_club_revenue_usd
number_of_gyms
gdp_per_capita_usd
population_total
average_membership_cost_usd
```

También debe validarse que `year` se encuentre dentro del rango:

```text
2000-2026
```

Ejemplo de archivo sugerido:

```text
reports/fase2/evidencias/validacion_rangos_f2.png
```

Esta evidencia permite demostrar que el dataset fue revisado técnicamente antes de exportar la versión procesada.

---

## Evidencia de variables derivadas

La evidencia de variables derivadas debe mostrar la creación de:

```text
memberships_per_100k
gyms_per_100k
revenue_per_membership_usd
periodo
```

Ejemplo de archivo sugerido:

```text
reports/fase2/evidencias/variables_derivadas_f2.png
```

Estas variables son relevantes porque permiten comparar países con tamaños poblacionales diferentes y analizar el dataset por periodos temporales.

---

## Evidencia de normalización de variables

La evidencia de normalización debe mostrar columnas con sufijo `_norm`.

Ejemplos:

```text
gym_memberships_norm
total_health_club_revenue_usd_norm
number_of_gyms_norm
gdp_per_capita_usd_norm
population_total_norm
average_membership_cost_usd_norm
memberships_per_100k_norm
gyms_per_100k_norm
revenue_per_membership_usd_norm
```

Ejemplo de archivo sugerido:

```text
reports/fase2/evidencias/normalizacion_variables_f2.png
```

Esta evidencia demuestra que el equipo preparó variables comparables en una escala común sin reemplazar los valores originales.

---

## Evidencia de exportación del dataset procesado

La evidencia de exportación debe mostrar que el notebook genera correctamente el archivo:

```text
data/processed/gym_data_processed.csv
```

La captura puede incluir:

- Mensaje de exportación correcta.
- Ruta del archivo.
- Cantidad de filas exportadas.
- Cantidad de columnas exportadas.

Ejemplo de archivo sugerido:

```text
reports/fase2/evidencias/exportacion_dataset_procesado.png
```

Esta evidencia demuestra que el pipeline produce una salida concreta para fases posteriores.

---

## Evidencia de validación final del dataset procesado

La evidencia de validación final debe mostrar que el dataset procesado:

- Existe.
- Puede cargarse con Pandas.
- Tiene filas.
- Tiene columnas.
- No contiene duplicados exactos.
- Contiene variables derivadas esperadas.

Ejemplo de archivo sugerido:

```text
reports/fase2/evidencias/validacion_dataset_procesado.png
```

Esta evidencia permite comprobar que el archivo procesado es utilizable y técnicamente consistente.

---

## Evidencia de GitHub Actions

La evidencia de GitHub Actions debe mostrar el workflow:

```text
CI - Validacion Fases 1 y 2
```

La captura debe mostrar estado exitoso, idealmente con color verde o mensaje de finalización correcta.

Ejemplo de archivo sugerido:

```text
reports/fase2/evidencias/github_actions_fase2_ok.png
```

Esta evidencia demuestra que el proyecto fue validado automáticamente por GitHub Actions.

---

## Evidencia de ejecución del notebook Fase 2 en CI

Además de capturar el workflow general, se recomienda capturar específicamente el paso:

```text
Ejecutar notebook Fase 2
```

Esta evidencia es importante porque demuestra que el notebook de Fase 2 fue ejecutado automáticamente mediante `nbconvert`, y no solo revisado manualmente.

La captura debe mostrar que el paso terminó correctamente.

Ejemplo de archivo sugerido:

```text
reports/fase2/evidencias/ejecucion_notebook_fase2_ci.png
```

Esta evidencia fortalece la reproducibilidad técnica, ya que confirma que el notebook puede ejecutarse en un entorno limpio de GitHub Actions.

---

## Evidencia de salida procesada en CI

El workflow de GitHub Actions debe verificar que se genere el archivo:

```text
data/processed/gym_data_processed.csv
```

La captura recomendada debe mostrar el paso:

```text
Verificar salida procesada Fase 2
```

Ejemplo de archivo sugerido:

```text
reports/fase2/evidencias/salida_procesada_ci.png
```

Esta evidencia demuestra que el pipeline de Fase 2 genera efectivamente el dataset procesado dentro del entorno de CI/CD.

---

## Evidencia de Pull Requests

La evidencia de Pull Requests debe mostrar:

- Rama de origen.
- Rama de destino `main`.
- Título del Pull Request.
- Estado de validaciones.
- Comentarios o revisión.
- Si fue fusionado o está pendiente.

Para Fase 2, la rama esperada puede ser:

```text
feature/fase2-limpieza-transformacion
```

Ejemplo de archivo sugerido:

```text
reports/fase2/evidencias/pull_request_fase2.png
```

Esta evidencia demuestra que los cambios no se integran directamente a `main`, sino que pasan por un proceso de revisión.

---

## Evidencia de GitHub Models

La evidencia de GitHub Models debe mostrar el comentario automático generado en un Pull Request.

El comentario puede incluir:

- Tipo de cambio detectado.
- Archivos modificados.
- Impacto técnico.
- Relación con Fase 2.
- Validaciones recomendadas.
- Riesgos o puntos de atención.
- Checklist automático.

Ejemplo de archivo sugerido:

```text
reports/fase2/evidencias/github_models_resumen_fase2.png
```

También puede utilizarse como evidencia el artifact generado:

```text
resumen-ai-pr
```

Esta evidencia demuestra que el proyecto incorpora documentación automática de cambios mediante GitHub Models.

---

## Evidencia del historial de commits

La captura del historial de commits debe mostrar mensajes descriptivos.

Ejemplos de commits esperados para Fase 1:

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

Ejemplos de commits esperados para Fase 2:

```text
Agregar notebook de limpieza y transformacion Fase 2
Generar dataset procesado de Fase 2
Actualizar CI para validar Fase 2
Actualizar README con documentacion de Fase 2
Documentar notebook Fase 2 en Wiki
Documentar pipeline de limpieza en Wiki
Agregar evidencias de Fase 2
```

Ejemplo de archivo sugerido:

```text
reports/fase2/evidencias/historial_commits_fase2.png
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
feature/fase2-limpieza-transformacion
```

Ejemplo de archivo sugerido:

```text
reports/fase2/evidencias/ramas_feature_fase2.png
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
- Evitar capturas duplicadas o innecesarias.
- Mantener una relación directa con el criterio que se quiere demostrar.

---

## Relación entre evidencias y trazabilidad

Las evidencias permiten conectar los distintos componentes del proyecto:

| Componente | Evidencia asociada |
|---|---|
| Repositorio | Captura de estructura en GitHub. |
| Dataset original | Captura de `data/raw/clean_gym_data.csv`. |
| Dataset procesado | Captura de `data/processed/gym_data_processed.csv`. |
| Notebook Fase 1 | Captura de `F1_Definicion.ipynb` o `F1_Definicion_v2.ipynb`. |
| Notebook Fase 2 | Captura de `F2_Limpieza_Transformacion.ipynb`. |
| Dependencias | Captura de `requirements.txt`. |
| CI/CD | Captura de GitHub Actions. |
| Notebook en CI | Captura del paso `Ejecutar notebook Fase 1` o `Ejecutar notebook Fase 2`. |
| Control de versiones | Captura de commits y ramas. |
| Pull Requests | Captura de PR hacia `main`. |
| GitHub Models | Captura del resumen automático. |
| Informe Fase 1 | PDF en `reports/fase1/`. |
| Informe Fase 2 | PDF en `reports/fase2/`. |

---

## Relación con la documentación científica

Las evidencias no reemplazan la explicación técnica del informe, pero la respaldan.

Por ejemplo:

- Si el informe afirma que el notebook Fase 1 se ejecuta en CI, debe existir una captura del paso exitoso.
- Si el informe afirma que el notebook Fase 2 genera un dataset procesado, debe existir evidencia de `data/processed/gym_data_processed.csv`.
- Si el informe afirma que se crean variables derivadas, debe existir una captura del notebook mostrando esas columnas.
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
- Separar evidencias de Fase 1 y Fase 2.
- Utilizar nombres de archivo sin tildes, espacios ni caracteres especiales.

Ejemplo para Fase 1:

```text
Anexo F: Evidencia de ejecución del notebook en CI

La imagen muestra el paso "Ejecutar notebook Fase 1" dentro del workflow "CI - Validacion Fase 1". Este paso finaliza correctamente, lo que demuestra que el notebook puede ejecutarse automáticamente en GitHub Actions mediante nbconvert.
```

Ejemplo para Fase 2:

```text
Anexo K: Evidencia de ejecución del notebook Fase 2 en CI

La imagen muestra el paso "Ejecutar notebook Fase 2" dentro del workflow "CI - Validacion Fases 1 y 2". Este paso finaliza correctamente, lo que demuestra que el pipeline de limpieza y transformación puede ejecutarse automáticamente en GitHub Actions mediante nbconvert.
```

---

## Justificación técnica

La gestión de evidencias permite demostrar que el flujo reproducible fue implementado de manera real y no solo descrito. Cada captura o artifact respalda una parte del proceso técnico: organización del repositorio, ejecución de notebooks, control de versiones, validaciones automáticas, documentación de cambios y generación de resultados procesados.

En Fase 1, las evidencias demuestran la construcción de la base técnica del proyecto.

En Fase 2, las evidencias demuestran la implementación del pipeline de datos, la creación del dataset procesado, la validación técnica de transformaciones y la integración del notebook al flujo de CI/CD.

Esto fortalece la transparencia del proyecto y permite que otra persona pueda revisar cómo se construyó, validó y documentó el trabajo durante cada fase.

---

## Resultado esperado

Al finalizar la Fase 1, el proyecto debería contar con evidencias suficientes para demostrar:

- Existencia del repositorio.
- Estructura organizada.
- Dataset ubicado correctamente.
- Notebook Fase 1 implementado.
- Dependencias declaradas.
- Workflow de CI/CD funcionando.
- Notebook ejecutado automáticamente.
- Ramas y Pull Requests utilizados.
- Resumen automático de PR con GitHub Models.
- Informe y anexos guardados en `reports/fase1/`.

Al finalizar la Fase 2, el proyecto debería contar con evidencias suficientes para demostrar:

- Existencia del notebook `F2_Limpieza_Transformacion.ipynb`.
- Ejecución correcta del notebook Fase 2.
- Diagnóstico inicial del dataset.
- Validación de columnas esperadas.
- Tratamiento de valores nulos.
- Revisión de duplicados.
- Validación de rangos.
- Creación de variables derivadas.
- Normalización de variables seleccionadas.
- Exportación del dataset procesado.
- Existencia de `data/processed/gym_data_processed.csv`.
- Validación del dataset procesado.
- Ejecución automática del notebook Fase 2 en GitHub Actions.
- Pull Request de Fase 2.
- Resumen automático de PR con GitHub Models.
- Informe y anexos guardados en `reports/fase2/`.

Estas evidencias permiten respaldar la entrega y demostrar un avance técnico coherente con un flujo reproducible de ciencia de datos.