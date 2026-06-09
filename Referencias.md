# Referencias

## Propósito de la página

Esta página reúne las referencias utilizadas durante el desarrollo del proyecto **Análisis global de la industria fitness y gimnasios 2000-2026**.

Las referencias permiten respaldar el uso del dataset, las herramientas de software científico, las decisiones metodológicas, el flujo reproducible, el control de versiones, la integración continua, la documentación técnica y el trabajo con notebooks.

El objetivo de esta página es mantener una base bibliográfica ordenada, trazable y coherente con el desarrollo del proyecto en sus distintas fases.

---

## Uso de referencias en el proyecto

Las referencias se utilizan para respaldar los siguientes aspectos:

- Uso de Python como lenguaje de programación para ciencia de datos.
- Uso de Pandas para carga, exploración, limpieza y transformación de datos.
- Uso de NumPy para operaciones numéricas.
- Uso de Matplotlib para visualización de datos.
- Uso de Jupyter Notebook como entorno reproducible.
- Uso de Git y GitHub para control de versiones y colaboración.
- Uso de GitHub Actions para validación automática.
- Uso de GitHub Models como apoyo documental para Pull Requests.
- Uso de buenas prácticas de reproducibilidad en ciencia de datos.
- Descripción y tratamiento del dataset utilizado en el proyecto.
- Documentación de las fases del ABP.

---

## Referencias principales del proyecto

### Dataset utilizado

Kaggle. (s. f.). *World Gym & Fitness Trends 2000-2026* [Dataset]. Kaggle.

> Esta referencia corresponde al dataset base utilizado en el proyecto. El archivo utilizado en el repositorio es `clean_gym_data.csv`, almacenado en `data/raw/`.

---

### Python

Python Software Foundation. (s. f.). *Python documentation*. https://docs.python.org/3/

> Python se utiliza como lenguaje principal para ejecutar el análisis, cargar datos, realizar transformaciones y desarrollar notebooks reproducibles.

---

### Pandas

The pandas development team. (s. f.). *Pandas documentation*. https://pandas.pydata.org/docs/

> Pandas se utiliza para cargar el archivo CSV, explorar el dataset, revisar columnas, tratar valores nulos, detectar duplicados, transformar variables y exportar el dataset procesado.

---

### NumPy

NumPy Developers. (s. f.). *NumPy documentation*. https://numpy.org/doc/

> NumPy se utiliza como apoyo para operaciones numéricas, cálculos condicionales y transformaciones dentro del pipeline de Fase 2.

---

### Matplotlib

Matplotlib Development Team. (s. f.). *Matplotlib documentation*. https://matplotlib.org/stable/

> Matplotlib se utiliza para generar visualizaciones preliminares y gráficos de control durante el análisis del dataset.

---

### Jupyter Notebook

Project Jupyter. (s. f.). *Jupyter documentation*. https://docs.jupyter.org/

> Jupyter Notebook se utiliza como entorno principal para combinar código, texto explicativo, resultados, visualizaciones y decisiones técnicas dentro del flujo reproducible del proyecto.

---

### nbconvert

Project Jupyter. (s. f.). *nbconvert documentation*. https://nbconvert.readthedocs.io/

> nbconvert se utiliza dentro de GitHub Actions para ejecutar automáticamente los notebooks y validar que puedan reproducirse en un entorno limpio.

---

### Git

Git. (s. f.). *Git documentation*. https://git-scm.com/doc

> Git se utiliza para registrar cambios, mantener trazabilidad, trabajar con commits descriptivos y organizar el desarrollo del proyecto.

---

### GitHub

GitHub Docs. (s. f.). *GitHub documentation*. https://docs.github.com/

> GitHub se utiliza como plataforma colaborativa para alojar el repositorio, gestionar ramas, Pull Requests, Wiki, Issues, Projects y evidencias del proyecto.

---

### GitHub Actions

GitHub Docs. (s. f.). *GitHub Actions documentation*. https://docs.github.com/actions

> GitHub Actions se utiliza para validar automáticamente la estructura del repositorio, instalar dependencias, cargar el dataset, ejecutar notebooks y comprobar la generación del dataset procesado.

---

### GitHub Models

GitHub Docs. (s. f.). *GitHub Models documentation*. https://docs.github.com/en/github-models

> GitHub Models se utiliza como apoyo documental para generar resúmenes automáticos de Pull Requests y fortalecer la trazabilidad del trabajo colaborativo.

---

## Referencias metodológicas sobre ciencia de datos reproducible

### Reproducibilidad en ciencia de datos

National Academies of Sciences, Engineering, and Medicine. (2019). *Reproducibility and replicability in science*. The National Academies Press. https://doi.org/10.17226/25303

> Esta referencia respalda la importancia de documentar procesos, conservar datos originales, registrar transformaciones y permitir que los análisis puedan repetirse.

---

### Buenas prácticas en análisis de datos

McKinney, W. (2018). *Python for data analysis: Data wrangling with pandas, NumPy, and IPython* (2nd ed.). O’Reilly Media.

> Esta referencia respalda el uso de Python, Pandas y NumPy para manipulación, limpieza y análisis de datos.

---

### Visualización de datos

VanderPlas, J. (2016). *Python data science handbook: Essential tools for working with data*. O’Reilly Media.

> Esta referencia respalda el uso del ecosistema científico de Python para análisis exploratorio, transformación y visualización de datos.

---

## Referencias internas del proyecto

Además de las fuentes externas, el proyecto utiliza documentación interna generada por el equipo.

| Documento interno | Ubicación | Propósito |
|---|---|---|
| README principal | `README.md` | Presentar el proyecto, problemática, objetivos, dataset, estructura, herramientas y fases. |
| Notebook Fase 1 | `notebooks/F1_Definicion.ipynb` | Documentar definición, exploración inicial y revisión preliminar del dataset. |
| Notebook Fase 1 v2 | `notebooks/F1_Definicion_v2.ipynb` | Complementar la definición inicial con mayor detalle técnico y metodológico. |
| Notebook Fase 2 | `notebooks/F2_Limpieza_Transformacion.ipynb` | Implementar el pipeline de limpieza, transformación, validación y exportación del dataset procesado. |
| Dataset original | `data/raw/clean_gym_data.csv` | Fuente base del análisis. |
| Dataset procesado | `data/processed/gym_data_processed.csv` | Versión limpia, transformada y validada generada durante Fase 2. |
| Workflow CI/CD | `.github/workflows/main.yml` | Validar estructura, dependencias, notebooks y datasets. |
| Workflow GitHub Models | `.github/workflows/ai-pr-summary.yml` | Generar resúmenes automáticos de Pull Requests. |
| Wiki del proyecto | GitHub Wiki | Documentar decisiones técnicas, metodología, evidencias y fases del proyecto. |
| Informe Fase 1 | `reports/fase1/` | Presentar formalmente el avance de la primera fase. |
| Informe Fase 2 | `reports/fase2/` | Presentar formalmente el avance de limpieza, transformación y validación del dataset. |

---

## Relación entre referencias y fases del proyecto

| Fase | Referencias más relevantes |
|---|---|
| Fase 1 | Git, GitHub, Jupyter Notebook, Python, Pandas, GitHub Actions, GitHub Models, documentación interna del proyecto. |
| Fase 2 | Pandas, NumPy, nbconvert, GitHub Actions, documentación sobre reproducibilidad, dataset de Kaggle, notebook de limpieza y transformación. |
| Fase 3 | Pandas, Matplotlib, visualización de datos, análisis exploratorio, documentación interna del dataset procesado. |
| Fase 4 | Reproducibilidad, interpretación de resultados, posibles modelos, comunicación científica y documentación final. |

---

## Formato bibliográfico utilizado

Las referencias se presentan en formato **APA 7**, priorizando claridad y consistencia.

Cuando una fuente corresponde a documentación web sin fecha específica, se utiliza la abreviatura:

```text
s. f.
```

que significa **sin fecha**.

Ejemplo:

```text
GitHub Docs. (s. f.). GitHub Actions documentation. https://docs.github.com/actions
```

---

## Observaciones sobre el dataset

El dataset utilizado proviene de Kaggle y se trabaja localmente dentro del repositorio como archivo CSV.

Archivo original:

```text
data/raw/clean_gym_data.csv
```

Archivo procesado generado en Fase 2:

```text
data/processed/gym_data_processed.csv
```

El proyecto mantiene separación entre datos originales y procesados para conservar trazabilidad. Las transformaciones aplicadas al dataset están documentadas en:

```text
notebooks/F2_Limpieza_Transformacion.ipynb
```

---

## Resultado esperado

Esta página permite respaldar bibliográficamente el proyecto y demostrar que las decisiones técnicas se apoyan en herramientas y prácticas reconocidas dentro del ecosistema de ciencia de datos.

Las referencias permiten justificar:

- El uso de Python y notebooks.
- El uso de Pandas y NumPy para procesamiento de datos.
- El uso de Matplotlib para visualización.
- El uso de Git y GitHub para trazabilidad.
- El uso de GitHub Actions para reproducibilidad.
- El uso de GitHub Models para documentación automática.
- La separación entre datos originales y procesados.
- La documentación metodológica del flujo de trabajo.
- La importancia de conservar evidencias y trazabilidad por fase.