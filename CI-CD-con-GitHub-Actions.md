# CI/CD con GitHub Actions

## Propósito del CI/CD

El proyecto utiliza **GitHub Actions** para implementar un flujo de integración continua orientado a validar automáticamente la estructura del repositorio, las dependencias, el dataset y el notebook principal de la Fase 1.

El objetivo del CI/CD no es reemplazar la revisión del equipo, sino funcionar como una capa automática de control técnico. Cada vez que se realiza un cambio en el repositorio, el workflow permite comprobar si el proyecto mantiene las condiciones mínimas de reproducibilidad.

Esto es importante porque un proyecto de ciencia de datos puede funcionar correctamente en el computador de un integrante, pero fallar en otro entorno por diferencias en rutas, dependencias, kernels o archivos faltantes. GitHub Actions ayuda a detectar estos problemas de forma temprana.

---

## Workflow principal

El workflow principal se encuentra en:

```text
.github/workflows/main.yml
```

Nombre del workflow:

```text
CI - Validacion Fase 1
```

Job principal:

```text
validar-proyecto
```

Este workflow valida la base técnica del proyecto cada vez que se actualiza el repositorio o se crea un Pull Request hacia la rama principal.

---

## Eventos de ejecución

El workflow se ejecuta automáticamente en los siguientes casos:

```yaml
on:
  push:
    branches:
      - main
      - "feature/**"
  pull_request:
    branches:
      - main
```

Esto significa que se ejecuta cuando ocurre alguno de estos eventos:

| Evento | Descripción |
|---|---|
| Push a `main` | Se valida la versión estable del proyecto. |
| Push a ramas `feature/**` | Se validan cambios en ramas de trabajo antes de integrarlos. |
| Pull Request hacia `main` | Se valida el cambio propuesto antes del merge. |

Esta configuración permite validar tanto la rama principal como las ramas secundarias utilizadas por el equipo.

---

## Funciones principales del workflow

El workflow `CI - Validacion Fase 1` realiza las siguientes acciones:

1. Descarga el repositorio.
2. Muestra la estructura inicial de carpetas.
3. Configura Python 3.11.
4. Instala las dependencias desde `requirements.txt`.
5. Ejecuta el notebook `F1_Definicion.ipynb` mediante `nbconvert`.
6. Verifica la existencia de archivos clave.
7. Verifica la existencia de carpetas principales.
8. Carga el dataset con Pandas.
9. Comprueba que el dataset tenga filas y columnas.
10. Valida que existan las columnas principales esperadas.

---

## Estructura general del workflow

El workflow sigue esta secuencia:

```text
Descargar repositorio
        ↓
Mostrar estructura inicial
        ↓
Configurar Python 3.11
        ↓
Instalar dependencias
        ↓
Ejecutar notebook Fase 1
        ↓
Verificar estructura del repositorio
        ↓
Verificar carga del dataset
        ↓
Verificar columnas principales
```

Esta secuencia permite validar primero el entorno, luego el notebook y finalmente el dataset.

---

## Configuración de Python

El workflow utiliza Python 3.11:

```yaml
- name: Configurar Python
  uses: actions/setup-python@v5
  with:
    python-version: "3.11"
    cache: "pip"
```

La configuración de Python permite que el entorno de ejecución sea consistente dentro de GitHub Actions.

El uso de `cache: "pip"` ayuda a optimizar la instalación de dependencias en futuras ejecuciones.

---

## Instalación de dependencias

El workflow instala las dependencias mediante el archivo:

```text
requirements.txt
```

Comando utilizado:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

El archivo `requirements.txt` contiene las librerías necesarias para ejecutar el notebook y validar el dataset.

---

## Dependencias del proyecto

El archivo `requirements.txt` contiene:

```text
pandas>=2.0.0
numpy>=1.24.0
matplotlib>=3.7.0
jupyter>=1.0.0
notebook>=7.0.0
ipykernel>=6.0.0
nbconvert>=7.0.0
```

| Dependencia | Uso dentro del proyecto |
|---|---|
| `pandas` | Carga y exploración del dataset. |
| `numpy` | Apoyo en operaciones numéricas. |
| `matplotlib` | Visualización inicial de datos. |
| `jupyter` | Ecosistema de notebooks. |
| `notebook` | Ejecución y gestión de notebooks. |
| `ipykernel` | Kernel de Python para notebooks. |
| `nbconvert` | Ejecución automática del notebook en CI. |

---

## Ejecución automática del notebook

Una de las validaciones más importantes del workflow es la ejecución automática del notebook principal:

```text
notebooks/F1_Definicion.ipynb
```

El paso configurado es:

```yaml
- name: Ejecutar notebook Fase 1
  working-directory: notebooks
  run: |
    jupyter nbconvert --to notebook --execute F1_Definicion.ipynb --output F1_Definicion_ejecutado.ipynb --ExecutePreprocessor.timeout=300 --ExecutePreprocessor.kernel_name=python3
```

---

## Justificación de la ejecución del notebook

Ejecutar el notebook en CI permite comprobar que:

- El notebook existe.
- Las dependencias están instaladas.
- El dataset se encuentra en la ruta esperada.
- Las rutas relativas funcionan.
- Las celdas se ejecutan en orden.
- No existen errores de código.
- El notebook no depende del computador local de un integrante.

Esta validación fortalece la reproducibilidad porque el notebook se prueba en un entorno limpio de GitHub Actions.

---

## Uso de `working-directory: notebooks`

El paso de ejecución del notebook usa:

```yaml
working-directory: notebooks
```

Esto significa que el comando se ejecuta desde la carpeta `notebooks/`.

Esta decisión es necesaria porque el notebook carga el dataset mediante la ruta relativa:

```python
DATA_PATH = Path("../data/raw/clean_gym_data.csv")
```

Al ejecutarse desde `notebooks/`, la ruta `../data/raw/clean_gym_data.csv` apunta correctamente al archivo ubicado en:

```text
data/raw/clean_gym_data.csv
```

---

## Uso del kernel `python3`

El workflow fuerza el uso del kernel:

```text
python3
```

mediante el parámetro:

```bash
--ExecutePreprocessor.kernel_name=python3
```

Esto se utiliza porque el notebook puede haber sido creado localmente con un kernel de Anaconda u otro entorno, por ejemplo:

```text
conda-base-py
```

Ese kernel puede no existir en GitHub Actions. Al forzar `python3`, se evita que el workflow falle por depender de un kernel local.

---

## Uso de timeout

El comando incluye:

```bash
--ExecutePreprocessor.timeout=300
```

Esto permite que cada celda tenga un tiempo máximo de ejecución de 300 segundos.

El timeout evita que el workflow quede detenido indefinidamente si una celda tarda demasiado o entra en un proceso no esperado.

---

## Verificación de estructura del repositorio

El workflow verifica la existencia de archivos y carpetas clave.

Archivos validados:

```text
README.md
requirements.txt
data/raw/clean_gym_data.csv
notebooks/F1_Definicion.ipynb
```

Carpetas validadas:

```text
data
notebooks
docs
reports
```

Si alguno de estos archivos o carpetas no existe, el workflow falla.

Esto permite detectar errores como:

- Dataset eliminado accidentalmente.
- Notebook movido o renombrado.
- Falta de README.
- Falta de carpeta `docs`.
- Falta de carpeta `reports`.

---

## Verificación de carga del dataset

El workflow valida que el archivo CSV pueda cargarse con Pandas:

```python
import pandas as pd
from pathlib import Path

data_path = Path("data/raw/clean_gym_data.csv")

if not data_path.exists():
    raise FileNotFoundError("No se encontro el dataset en data/raw/clean_gym_data.csv")

df = pd.read_csv(data_path)
```

Luego revisa:

```python
df.shape[0]
df.shape[1]
```

Esto permite comprobar que el dataset:

- Existe.
- Puede ser leído.
- Tiene filas.
- Tiene columnas.

---

## Verificación de columnas principales

El workflow también valida que existan las columnas esperadas:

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

Esta validación es importante porque el análisis depende de esas variables. Si el archivo se reemplaza por otro dataset, si cambia la estructura o si se eliminan columnas, el workflow detectará el problema.

---

## Qué ocurre si falla el workflow

Si el workflow falla:

1. GitHub Actions marca la ejecución como fallida.
2. El Pull Request queda con una validación en rojo.
3. El equipo debe revisar el log del error.
4. Se corrige el problema en la misma rama.
5. Se hace un nuevo commit.
6. Se hace push.
7. GitHub Actions vuelve a ejecutarse automáticamente.

Esto permite resolver errores antes de integrar los cambios a `main`.

---

## Ejemplos de errores que puede detectar

| Error | Cómo lo detecta el workflow |
|---|---|
| Falta `README.md` | Falla la verificación de estructura. |
| Falta `requirements.txt` | Falla la instalación o verificación. |
| Falta el dataset | Falla la verificación del archivo o la carga con Pandas. |
| Dataset vacío | Falla la revisión de filas y columnas. |
| Columnas renombradas | Falla la validación de columnas principales. |
| Notebook con error de código | Falla la ejecución con `nbconvert`. |
| Kernel local inexistente | Se evita usando `python3`. |
| Ruta incorrecta al dataset | Falla la ejecución del notebook o la carga del dataset. |
| Dependencia faltante | Falla la instalación o ejecución del notebook. |

---

## Relación con ramas y Pull Requests

El CI/CD se integra directamente con la estrategia de ramas.

Cuando se trabaja en una rama como:

```text
feature/actualizar-notebook-f1
feature/ci-cd
feature/dataset-validacion
```

el workflow se ejecuta automáticamente al hacer push.

Cuando se crea un Pull Request hacia `main`, el workflow vuelve a ejecutarse para validar que el cambio pueda integrarse sin romper la estructura o reproducibilidad del proyecto.

---

## Relación con GitHub Models

El workflow principal se complementa con el workflow de GitHub Models:

```text
.github/workflows/ai-pr-summary.yml
```

Mientras `main.yml` valida técnicamente el proyecto, `ai-pr-summary.yml` genera un resumen automático del Pull Request.

| Workflow | Función |
|---|---|
| `main.yml` | Valida estructura, dependencias, dataset, columnas y notebook. |
| `ai-pr-summary.yml` | Genera resumen automático del Pull Request con GitHub Models. |

Ambos workflows fortalecen la trazabilidad y la revisión colaborativa.

---

## Evidencias del CI/CD

Las evidencias del CI/CD pueden registrarse como capturas en:

```text
reports/fase1/evidencias/
```

Evidencias recomendadas:

- Captura del workflow `CI - Validacion Fase 1`.
- Captura del job `validar-proyecto`.
- Captura del paso `Ejecutar notebook Fase 1`.
- Captura de la validación del dataset.
- Captura de la validación de columnas principales.
- Captura del estado exitoso del Pull Request.

---

## Justificación técnica

GitHub Actions permite validar el proyecto en un entorno externo al computador de los integrantes. Esto es fundamental para la reproducibilidad, porque asegura que el proyecto no depende únicamente de configuraciones locales.

La ejecución automática del notebook mediante `nbconvert` permite comprobar que el análisis inicial es ejecutable y que las rutas, dependencias y datos están correctamente configurados.

La validación del dataset y sus columnas principales permite detectar cambios accidentales en la fuente de datos. A su vez, la validación de estructura asegura que el repositorio mantiene una organización coherente con el flujo reproducible.

---

## Resultado esperado

Con este workflow, el equipo puede asegurar que cada cambio importante sea validado automáticamente antes de integrarse a `main`.

El resultado esperado es que, ante cada push o Pull Request, GitHub Actions confirme que:

- La estructura del repositorio es correcta.
- Las dependencias se instalan correctamente.
- El dataset está disponible.
- El dataset puede cargarse.
- Las columnas principales están presentes.
- El notebook se ejecuta sin errores.
- El proyecto mantiene condiciones mínimas de reproducibilidad.

De esta forma, el CI/CD se convierte en una herramienta central para mantener calidad técnica, trazabilidad y reproducibilidad durante el desarrollo del proyecto.