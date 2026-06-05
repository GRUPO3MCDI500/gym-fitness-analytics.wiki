# Notebook Fase 1

## Archivo principal

El notebook principal del proyecto se encuentra en la siguiente ruta:

```text
notebooks/F1_Definicion.ipynb
```

Este archivo corresponde a la implementación inicial del proyecto durante la Fase 1.

---

## Propósito del notebook

El notebook `F1_Definicion.ipynb` tiene como propósito documentar la definición inicial del proyecto y ejecutar una primera revisión técnica del dataset.

En esta fase, el notebook no busca desarrollar el análisis completo, sino preparar una base reproducible que permita:

- Presentar la problemática del proyecto.
- Definir objetivos y preguntas de análisis.
- Describir el dataset utilizado.
- Cargar las librerías principales.
- Cargar el archivo `clean_gym_data.csv`.
- Revisar la estructura inicial del dataset.
- Documentar decisiones técnicas iniciales.
- Preparar el trabajo para fases posteriores del ABP.

El notebook funciona como una bitácora técnica, ya que combina código ejecutable, texto explicativo, resultados preliminares y decisiones metodológicas.

---

## Rol del notebook dentro del flujo reproducible

Dentro del flujo reproducible, el notebook cumple una función central porque conecta:

| Componente | Relación con el notebook |
|---|---|
| Problemática | Se documenta el contexto y la situación que se desea analizar. |
| Dataset | Se carga y revisa el archivo `clean_gym_data.csv`. |
| Código | Se ejecutan instrucciones en Python para revisar datos. |
| Documentación | Se utilizan celdas Markdown para explicar decisiones y resultados. |
| Resultados | Se muestran salidas preliminares, tablas y visualizaciones iniciales. |
| Reproducibilidad | Puede ejecutarse nuevamente si se respetan dependencias y rutas. |
| CI/CD | Se ejecuta automáticamente mediante GitHub Actions. |

---

## Contenido esperado del notebook

El notebook debe contener, como mínimo, las siguientes secciones:

1. Título del proyecto.
2. Integrantes.
3. Contexto general.
4. Problemática.
5. Objetivo general.
6. Objetivos específicos.
7. Preguntas de análisis.
8. Descripción del dataset.
9. Herramientas utilizadas.
10. Carga de librerías.
11. Definición de ruta del dataset.
12. Carga del dataset con Pandas.
13. Revisión de dimensiones.
14. Revisión de columnas.
15. Revisión de tipos de datos.
16. Revisión de valores nulos.
17. Revisión de duplicados.
18. Resumen estadístico inicial.
19. Visualizaciones preliminares.
20. Decisiones técnicas iniciales.
21. Vinculación con el mapa conceptual.
22. Proyección para fases posteriores.

---

## Librerías utilizadas

El notebook utiliza librerías del ecosistema científico de Python:

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from pathlib import Path
```

| Librería | Función dentro del notebook |
|---|---|
| `pandas` | Cargar, explorar y manipular el dataset. |
| `numpy` | Apoyar operaciones numéricas. |
| `matplotlib` | Generar visualizaciones iniciales. |
| `pathlib` | Manejar rutas relativas de forma más robusta. |

---

## Ruta del dataset

El dataset se carga desde la siguiente ruta relativa:

```python
from pathlib import Path

DATA_PATH = Path("../data/raw/clean_gym_data.csv")
```

Esta ruta se utiliza porque el notebook se encuentra en:

```text
notebooks/
```

y el dataset se encuentra en:

```text
data/raw/
```

Por lo tanto, `../data/raw/clean_gym_data.csv` permite subir un nivel desde `notebooks/` y acceder correctamente a la carpeta `data/raw/`.

---

## Importancia de usar rutas relativas

El uso de rutas relativas es una decisión técnica importante para la reproducibilidad.

No se recomienda usar rutas absolutas como:

```text
C:\Users\usuario\Documents\GitHub\gym-fitness-analytics\data\raw\clean_gym_data.csv
```

porque esa ruta solo funcionaría en el computador de una persona.

En cambio, la ruta relativa:

```text
../data/raw/clean_gym_data.csv
```

puede funcionar en cualquier equipo siempre que se mantenga la estructura del repositorio.

Esto permite que el notebook sea ejecutable por otros integrantes y por GitHub Actions.

---

## Carga del dataset

La carga del dataset se realiza con Pandas:

```python
df = pd.read_csv(DATA_PATH)
```

Luego se pueden revisar dimensiones iniciales:

```python
df.shape
```

También se pueden revisar las primeras filas:

```python
df.head()
```

Estas operaciones permiten confirmar que el archivo fue cargado correctamente y que tiene una estructura tabular válida.

---

## Revisión inicial del dataset

Durante la Fase 1, el notebook debe revisar aspectos básicos del dataset:

### Dimensiones

```python
df.shape
```

Permite conocer la cantidad de filas y columnas.

### Columnas

```python
df.columns
```

Permite revisar los nombres de las variables disponibles.

### Tipos de datos

```python
df.dtypes
```

Permite identificar si las variables están correctamente interpretadas como texto, números o fechas.

### Valores nulos

```python
df.isna().sum()
```

Permite identificar columnas con valores faltantes.

### Duplicados

```python
df.duplicated().sum()
```

Permite detectar registros repetidos.

### Resumen estadístico

```python
df.describe()
```

Permite obtener estadísticas iniciales de las variables numéricas.

---

## Visualizaciones preliminares

El notebook puede incluir primeras visualizaciones para observar tendencias o patrones generales.

Ejemplos:

```python
df.groupby("year")["gym_memberships"].sum().plot()
plt.title("Evolución global de membresías de gimnasio")
plt.xlabel("Año")
plt.ylabel("Membresías")
plt.show()
```

También se podrían generar gráficos para:

- Evolución de membresías por año.
- Cantidad de gimnasios por región.
- Relación entre PIB per cápita y penetración de gimnasios.
- Comparación de obesidad e inactividad física.
- Distribución de participación fitness por región.

Estas visualizaciones deben considerarse preliminares, ya que el análisis completo se desarrollará en fases posteriores.

---

## Celdas Markdown

Las celdas Markdown cumplen una función clave dentro del notebook porque permiten documentar:

- Qué se está haciendo.
- Por qué se realiza cada paso.
- Qué se observa en los resultados.
- Qué decisiones se tomarán en fases posteriores.
- Qué limitaciones se detectan.
- Qué relación tiene cada revisión con la problemática.

Ejemplo de celda Markdown:

```markdown
### Revisión de valores nulos

En esta sección se revisan los valores faltantes del dataset. Esta revisión permite identificar variables que podrían requerir limpieza, imputación o exclusión en fases posteriores. No se eliminarán registros en esta etapa sin justificar previamente el impacto metodológico.
```

---

## Decisiones técnicas documentadas en el notebook

El notebook debe dejar registro de decisiones como:

| Decisión | Justificación |
|---|---|
| Mantener dataset original en `data/raw/` | Permite conservar la fuente base sin modificaciones. |
| Usar rutas relativas | Facilita la ejecución en distintos equipos y en CI/CD. |
| Utilizar Pandas para carga de datos | Es una herramienta estándar para análisis tabular en Python. |
| Usar Markdown para explicaciones | Permite integrar narrativa técnica con código. |
| No limpiar datos en Fase 1 | La Fase 1 se enfoca en definición, orientación y base técnica. |
| Ejecutar notebook en CI | Permite validar reproducibilidad en un entorno externo. |

---

## Ejecución local del notebook

Para ejecutar el notebook localmente:

1. Clonar el repositorio.
2. Instalar dependencias:

```bash
pip install -r requirements.txt
```

3. Abrir Jupyter Notebook o JupyterLab.
4. Entrar a la carpeta:

```text
notebooks/
```

5. Abrir:

```text
F1_Definicion.ipynb
```

6. Ejecutar las celdas en orden.

---

## Ejecución automática en GitHub Actions

El notebook también se ejecuta automáticamente dentro del workflow principal de GitHub Actions mediante `nbconvert`.

El comando utilizado es:

```bash
jupyter nbconvert --to notebook --execute F1_Definicion.ipynb --output F1_Definicion_ejecutado.ipynb --ExecutePreprocessor.timeout=300 --ExecutePreprocessor.kernel_name=python3
```

Este comando se ejecuta desde la carpeta `notebooks/`, por lo que la ruta relativa al dataset funciona correctamente.

---

## Por qué se utiliza `nbconvert`

`nbconvert` permite ejecutar notebooks desde la línea de comandos. Esto es necesario para que GitHub Actions pueda validar automáticamente si el notebook se ejecuta sin errores.

Si una celda falla, si falta una librería, si el dataset no existe o si la ruta es incorrecta, el workflow falla. Esto permite detectar errores antes de integrar cambios a la rama `main`.

---

## Por qué se fuerza el kernel `python3`

El notebook puede haber sido creado localmente con un kernel de Anaconda u otro entorno, por ejemplo:

```text
conda-base-py
```

Ese kernel puede no existir en GitHub Actions.

Para evitar errores por diferencias entre entornos locales y remotos, el workflow fuerza la ejecución con:

```text
--ExecutePreprocessor.kernel_name=python3
```

Esto permite que el notebook se ejecute usando el kernel disponible en el entorno de CI configurado con Python 3.11.

---

## Qué valida la ejecución automática del notebook

La ejecución automática permite validar:

- Que el notebook existe.
- Que las dependencias están instaladas.
- Que el dataset se encuentra en la ruta esperada.
- Que el archivo CSV puede cargarse correctamente.
- Que las celdas se ejecutan sin errores.
- Que las rutas relativas funcionan.
- Que el notebook no depende de un entorno local específico.
- Que el análisis inicial puede reproducirse en un entorno limpio.

---

## Relación con GitHub Actions

El notebook forma parte del workflow de validación del proyecto.

El workflow principal:

```text
.github/workflows/main.yml
```

incluye un paso llamado:

```text
Ejecutar notebook Fase 1
```

Este paso complementa otras validaciones como:

- Verificación de estructura del repositorio.
- Instalación de dependencias.
- Verificación de existencia del dataset.
- Carga del dataset con Pandas.
- Validación de columnas principales.

---

## Relación con GitHub Models

Cuando se modifica el notebook y se crea un Pull Request hacia `main`, el workflow de GitHub Models puede detectar que hubo cambios en:

```text
notebooks/F1_Definicion.ipynb
```

En ese caso, el resumen automático del Pull Request indicará que el cambio afecta al notebook y recomendará revisar que:

- El notebook se haya ejecutado sin errores.
- El workflow principal esté en verde.
- La documentación del notebook sea coherente.
- Las rutas y dependencias se mantengan correctas.

---

## Buenas prácticas para modificar el notebook

Al trabajar sobre el notebook, se recomienda:

- Ejecutar las celdas en orden antes de guardar.
- Evitar rutas absolutas.
- Agregar explicaciones en Markdown.
- No eliminar secciones importantes de contexto.
- Documentar cualquier decisión metodológica.
- Revisar que el dataset siga cargando correctamente.
- Hacer commit con un mensaje descriptivo.
- Crear Pull Request hacia `main`.
- Esperar que GitHub Actions valide la ejecución.

---

## Riesgos asociados al notebook

Algunos riesgos técnicos asociados al notebook son:

| Riesgo | Consecuencia | Mitigación |
|---|---|---|
| Uso de rutas absolutas | El notebook solo funciona en un computador. | Usar rutas relativas. |
| Kernel local no disponible en CI | Falla la ejecución automática. | Forzar kernel `python3`. |
| Dependencias no declaradas | Falla en otro entorno. | Registrar librerías en `requirements.txt`. |
| Celdas desordenadas | Resultados no reproducibles. | Ejecutar celdas en orden. |
| Falta de Markdown | Poca claridad metodológica. | Documentar cada etapa. |
| Cambios no validados | Errores llegan a `main`. | Usar Pull Requests y GitHub Actions. |

---

## Resultado esperado

Al finalizar la Fase 1, el notebook debe permitir que cualquier integrante pueda:

- Comprender la problemática del proyecto.
- Identificar el dataset utilizado.
- Ejecutar la carga inicial de datos.
- Revisar la estructura del dataset.
- Consultar las decisiones metodológicas iniciales.
- Reproducir la exploración preliminar.
- Validar que el archivo funciona mediante GitHub Actions.

De esta forma, `F1_Definicion.ipynb` se transforma en un componente central del ecosistema reproducible del proyecto.