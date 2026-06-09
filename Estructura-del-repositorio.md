# Estructura del repositorio

## Propósito de la estructura

La estructura del repositorio fue diseñada para mantener orden, trazabilidad y reproducibilidad durante el desarrollo del proyecto **Análisis global de la industria fitness y gimnasios 2000-2026**.

Cada carpeta y archivo cumple una función específica dentro del flujo de trabajo. Esta organización permite separar datos originales, datos procesados, notebooks, documentación, resultados, reportes, evidencias y automatizaciones.

El objetivo principal de esta estructura es evitar desorden técnico, facilitar la colaboración entre integrantes y permitir que el proyecto pueda ser reproducido en otros entornos sin depender de rutas locales o configuraciones personales.

Durante la **Fase 1**, la estructura permitió organizar la definición inicial del proyecto, el notebook base, el dataset original, el README, las dependencias, el mapa conceptual y las primeras evidencias.

Durante la **Fase 2**, la estructura se amplía para incorporar el notebook de obtención, limpieza y transformación, el dataset procesado, las evidencias de Fase 2 y la validación automática del nuevo pipeline de datos.

---

## Arquitectura actual del repositorio

La estructura actual del repositorio es la siguiente:

```text
gym-fitness-analytics/
│
├── README.md
├── requirements.txt
├── .gitignore
├── .gitattributes
│
├── .github/
│   └── workflows/
│       ├── main.yml
│       └── ai-pr-summary.yml
│
├── data/
│   ├── raw/
│   │   └── clean_gym_data.csv
│   └── processed/
│       ├── .gitkeep
│       └── gym_data_processed.csv
│
├── notebooks/
│   ├── F1_Definicion.ipynb
│   ├── F1_Definicion_v2.ipynb
│   └── F2_Limpieza_Transformacion.ipynb
│
├── src/
│   └── .gitkeep
│
├── outputs/
│   ├── figures/
│   │   └── .gitkeep
│   └── tables/
│       └── .gitkeep
│
├── docs/
│   └── mapa_conceptual.pdf
│
└── reports/
    ├── fase1/
    │   ├── informe_tecnico_fase1.pdf
    │   └── evidencias/
    │
    └── fase2/
        ├── informe_tecnico_fase2.pdf
        └── evidencias/