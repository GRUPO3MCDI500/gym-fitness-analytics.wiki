<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Flujo reproducible</h1><h2>Propósito del flujo reproducible</h2><p>El flujo reproducible del proyecto organiza las etapas técnicas y metodológicas necesarias para analizar el dataset de la industria fitness y gimnasios de forma ordenada, trazable y verificable.</p><p>La reproducibilidad no depende solamente de utilizar herramientas como Python, Jupyter Notebook, GitHub o GitHub Actions. También requiere definir procedimientos concretos sobre cómo se organizarán los datos, cómo se ejecutará el análisis, cómo se documentarán las decisiones, cómo se controlarán los cambios y cómo se verificará que el proyecto pueda ser reproducido por cualquier integrante del equipo.</p><p>En este proyecto, el flujo reproducible busca asegurar que el análisis no dependa únicamente del computador local de una persona, sino que pueda ser ejecutado y revisado desde el repositorio mediante una estructura común, dependencias declaradas, notebooks documentados, separación entre datos originales y procesados, y validaciones automáticas.</p><p>Durante la <strong>Fase 1</strong>, el flujo reproducible permitió definir la problemática, organizar el repositorio, documentar el dataset, crear el notebook inicial y validar la carga de datos. Durante la <strong>Fase 2</strong>, este flujo se amplía incorporando un pipeline de obtención, limpieza, depuración, transformación, validación y exportación del dataset procesado.</p><hr><h2>Secuencia metodológica general</h2><p>El flujo de trabajo del proyecto se organiza en la siguiente secuencia:</p><pre><code class="language-text">Definición del problema
        ↓
Adquisición y organización del dataset
        ↓
Exploración inicial
        ↓
Limpieza y preparación de datos
        ↓
Transformación del dataset
        ↓
Exportación del dataset procesado
        ↓
Análisis exploratorio
        ↓
Visualización de resultados
        ↓
Interpretación y documentación
        ↓
Versionamiento y validación automática
</code></pre><p>Esta secuencia permite avanzar desde la comprensión inicial de la problemática hasta la generación de resultados verificables en fases posteriores del ABP.</p><hr><h2>Flujo general por fases</h2>
Fase | Enfoque principal | Producto técnico
-- | -- | --
Fase 1 | Definición del proyecto, organización del repositorio, exploración inicial y validación base. | notebooks/F1_Definicion.ipynb, notebooks/F1_Definicion_v2.ipynb
Fase 2 | Obtención, limpieza, depuración, transformación, validación y exportación del dataset procesado. | notebooks/F2_Limpieza_Transformacion.ipynb, data/processed/gym_data_processed.csv
Fase 3 | Análisis exploratorio, visualizaciones y comparación entre países, regiones y periodos. | Por definir.
Fase 4 | Interpretación final, conclusiones, comunicación de resultados y posible modelación. | Por definir.

<hr><h2>Justificación técnica del flujo</h2><p>Este flujo se diseñó para reducir errores y facilitar que el análisis pueda ser reproducido por cualquier integrante del equipo.</p><p>La combinación de:</p><ul><li><p>Rutas relativas.</p></li><li><p>Dataset original protegido.</p></li><li><p>Dataset procesado separado.</p></li><li><p>Dependencias declaradas.</p></li><li><p>Notebooks ejecutables.</p></li><li><p>Estructura estable de carpetas.</p></li><li><p>Control de versiones.</p></li><li><p>Pull Requests.</p></li><li><p>Validaciones automáticas.</p></li><li><p>Documentación en Wiki.</p></li><li><p>Exportación controlada de resultados.</p></li></ul><p>permite asegurar que el proyecto no dependa exclusivamente del entorno local de una persona.</p><p>Además, el flujo permite registrar no solo los resultados finales, sino también las decisiones que llevaron a ellos. Esto es clave en ciencia de datos, ya que las conclusiones dependen directamente de las decisiones de limpieza, selección de variables, transformación e interpretación.</p><hr><h2>Resultado esperado del flujo reproducible</h2><p>Al aplicar este flujo, el equipo debería poder:</p><ul><li><p>Clonar el repositorio.</p></li><li><p>Instalar dependencias desde <code inline="">requirements.txt</code>.</p></li><li><p>Ejecutar los notebooks sin errores.</p></li><li><p>Cargar el dataset original desde la ruta definida.</p></li><li><p>Generar el dataset procesado desde el notebook Fase 2.</p></li><li><p>Revisar las validaciones automáticas.</p></li><li><p>Comprender las decisiones técnicas mediante README, Wiki y notebooks.</p></li><li><p>Integrar cambios mediante ramas y Pull Requests.</p></li><li><p>Mantener trazabilidad entre datos, código, resultados y documentación.</p></li></ul><p>De esta manera, el proyecto queda preparado para avanzar hacia fases posteriores de análisis exploratorio, visualización e interpretación de resultados.</p></body></html><!--EndFragment-->
</body>
</html>