<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Evidencias Fase 2</h1><h2>Propósito de la página</h2><p>Esta página define y organiza las evidencias asociadas a la <strong>Fase 2</strong> del proyecto <strong>Análisis global de la industria fitness y gimnasios 2000-2026</strong>.</p><p>La Fase 2 se centra en la obtención, limpieza, depuración, transformación y validación técnica del dataset. Por ello, las evidencias deben demostrar que el equipo implementó un pipeline reproducible, documentado y verificable.</p><p>Las evidencias deben almacenarse preferentemente en:</p><pre><code class="language-text">reports/fase2/evidencias/
</code></pre><hr><h2>Relación de evidencias con la Fase 2</h2><p>Las evidencias de esta fase deben demostrar que el equipo realizó correctamente los siguientes procesos:</p><ul><li><p>Carga reproducible del dataset.</p></li><li><p>Validación de columnas esperadas.</p></li><li><p>Diagnóstico inicial de calidad.</p></li><li><p>Revisión de valores nulos.</p></li><li><p>Revisión de duplicados.</p></li><li><p>Conversión de tipos de datos.</p></li><li><p>Limpieza de nombres de columnas.</p></li><li><p>Validación de rangos.</p></li><li><p>Creación de variables derivadas.</p></li><li><p>Normalización de variables.</p></li><li><p>Exportación del dataset procesado.</p></li><li><p>Validación final del archivo generado.</p></li><li><p>Ejecución automática del notebook mediante GitHub Actions.</p></li><li><p>Trazabilidad mediante commits, ramas y Pull Requests.</p></li></ul><hr><h2>Carpeta recomendada para evidencias</h2><p>La estructura recomendada para almacenar evidencias es:</p><pre><code class="language-text">reports/
└── fase2/
    ├── informe_tecnico_fase2.pdf
    └── evidencias/
        ├── 01_notebook_f2_ejecutado.png
        ├── 02_diagnostico_inicial.png
        ├── 03_validacion_columnas.png
        ├── 04_revision_nulos.png
        ├── 05_revision_duplicados.png
        ├── 06_variables_derivadas.png
        ├── 07_exportacion_dataset_procesado.png
        ├── 08_validacion_final.png
        ├── 09_github_actions_f2.png
        ├── 10_pull_request_f2.png
        └── 11_resumen_github_models.png
</code></pre><p>El nombre de los archivos debe ser claro, sin tildes, sin espacios y preferentemente numerado para mantener orden.</p><hr><h2>Evidencias mínimas recomendadas</h2>
Evidencia | Descripción | Archivo sugerido
-- | -- | --
Notebook Fase 2 ejecutado | Captura del notebook ejecutado sin errores. | 01_notebook_f2_ejecutado.png
Diagnóstico inicial | Captura de tipos de datos, valores nulos y valores únicos. | 02_diagnostico_inicial.png
Validación de columnas | Evidencia de columnas esperadas presentes. | 03_validacion_columnas.png
Revisión de nulos | Evidencia del conteo de nulos antes y después. | 04_revision_nulos.png
Revisión de duplicados | Evidencia de duplicados detectados y tratados. | 05_revision_duplicados.png
Variables derivadas | Evidencia de creación de nuevas variables. | 06_variables_derivadas.png
Dataset procesado | Evidencia de exportación a data/processed/. | 07_exportacion_dataset_procesado.png
Validación final | Evidencia de dataset procesado válido. | 08_validacion_final.png
GitHub Actions | Captura del workflow ejecutado exitosamente. | 09_github_actions_f2.png
Pull Request Fase 2 | Evidencia del PR creado para integrar cambios. | 10_pull_request_f2.png
GitHub Models | Evidencia del resumen automático del PR. | 11_resumen_github_models.png

<hr><h2>Evidencia 1: Notebook Fase 2 ejecutado</h2><p>Esta evidencia debe mostrar que el notebook:</p><pre><code class="language-text">F2_Limpieza_Transformacion.ipynb
</code></pre><p>se ejecuta correctamente.</p><p>La captura puede incluir:</p><ul><li><p>Título del notebook.</p></li><li><p>Celdas ejecutadas.</p></li><li><p>Ausencia de errores.</p></li><li><p>Resultado final de exportación del dataset procesado.</p></li></ul><p>Esta evidencia demuestra que el pipeline puede ejecutarse de forma completa.</p><hr><h2>Evidencia 2: Diagnóstico inicial</h2><p>Esta evidencia debe mostrar el estado inicial del dataset antes del procesamiento.</p><p>Debe incluir información como:</p><ul><li><p>Cantidad de filas.</p></li><li><p>Cantidad de columnas.</p></li><li><p>Tipos de datos.</p></li><li><p>Valores nulos.</p></li><li><p>Porcentaje de nulos.</p></li><li><p>Valores únicos por columna.</p></li></ul><p>Esta evidencia permite justificar las decisiones de limpieza aplicadas posteriormente.</p><hr><h2>Evidencia 3: Validación de columnas esperadas</h2><p>Esta evidencia debe mostrar que el dataset contiene las columnas principales requeridas para el proyecto.</p><p>Las columnas esperadas son:</p><pre><code class="language-text">country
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
</code></pre><p>La captura ideal debe mostrar que no existen columnas faltantes.</p><hr><h2>Evidencia 4: Revisión de valores nulos</h2><p>Esta evidencia debe mostrar el conteo de nulos antes y después del tratamiento.</p><p>El tratamiento aplicado en el notebook es:</p><ul><li><p>Variables categóricas: reemplazo por <code inline="">No especificado</code>.</p></li><li><p>Variables numéricas: reemplazo por la mediana.</p></li><li><p>Variable <code inline="">year</code>: no se imputa.</p></li></ul><p>Esta evidencia permite demostrar que el proceso de limpieza fue controlado y documentado.</p><hr><h2>Evidencia 5: Revisión de duplicados</h2><p>Esta evidencia debe mostrar:</p><ul><li><p>Cantidad de duplicados detectados.</p></li><li><p>Cantidad de filas antes del tratamiento.</p></li><li><p>Cantidad de filas después del tratamiento.</p></li><li><p>Cantidad de duplicados eliminados.</p></li></ul><p>La revisión de duplicados es importante porque registros repetidos podrían alterar resultados posteriores.</p><hr><h2>Evidencia 6: Variables derivadas</h2><p>Esta evidencia debe mostrar las nuevas variables generadas durante la Fase 2:</p><pre><code class="language-text">memberships_per_100k
gyms_per_100k
revenue_per_membership_usd
periodo
</code></pre><p>También puede mostrar algunas columnas normalizadas con sufijo <code inline="">_norm</code>.</p><p>Esta evidencia demuestra que el equipo no solo limpió el dataset, sino que también lo enriqueció para análisis posteriores.</p><hr><h2>Evidencia 7: Exportación del dataset procesado</h2><p>Esta evidencia debe mostrar que el notebook genera correctamente el archivo:</p><pre><code class="language-text">data/processed/gym_data_processed.csv
</code></pre><p>La captura puede incluir el mensaje de exportación, la ruta del archivo, la cantidad de filas y la cantidad de columnas exportadas.</p><hr><h2>Evidencia 8: Validación final del dataset procesado</h2><p>Esta evidencia debe mostrar que el dataset procesado:</p><ul><li><p>Tiene filas.</p></li><li><p>Tiene columnas.</p></li><li><p>No contiene duplicados exactos.</p></li><li><p>Puede cargarse correctamente.</p></li><li><p>Contiene las variables derivadas esperadas.</p></li></ul><p>Esta validación final demuestra que el archivo procesado es utilizable para fases posteriores.</p><hr><h2>Evidencia 9: GitHub Actions Fase 2</h2><p>Esta evidencia debe mostrar el workflow principal ejecutado correctamente.</p><p>El workflow esperado es:</p><pre><code class="language-text">CI - Validacion Fases 1 y 2
</code></pre><p>La captura debe mostrar que los pasos relacionados con Fase 2 pasaron correctamente, especialmente:</p><ul><li><p>Verificar estructura del repositorio.</p></li><li><p>Ejecutar notebook Fase 2.</p></li><li><p>Verificar salida procesada Fase 2.</p></li><li><p>Verificar dataset procesado Fase 2.</p></li></ul><p>Esta evidencia es clave para demostrar reproducibilidad en un entorno externo al computador local.</p><hr><h2>Evidencia 10: Pull Request Fase 2</h2><p>Esta evidencia debe mostrar el Pull Request utilizado para integrar los cambios de Fase 2 a <code inline="">main</code>.</p><p>El PR debería estar asociado a la rama:</p><pre><code class="language-text">feature/fase2-limpieza-transformacion
</code></pre><p>Debe mostrar:</p><ul><li><p>Título del Pull Request.</p></li><li><p>Archivos modificados.</p></li><li><p>Estado de validaciones.</p></li><li><p>Comentarios o revisión.</p></li><li><p>Relación con Issues si corresponde.</p></li></ul><hr><h2>Evidencia 11: GitHub Models</h2><p>Esta evidencia debe mostrar el resumen automático generado por GitHub Models en el Pull Request.</p><p>El resumen permite demostrar que el equipo incorporó herramientas de apoyo para documentar técnicamente los cambios realizados.</p><p>El resumen debería incluir:</p><ul><li><p>Tipo de cambio detectado.</p></li><li><p>Archivos modificados.</p></li><li><p>Impacto técnico.</p></li><li><p>Relación con Fase 2.</p></li><li><p>Riesgos o puntos de atención.</p></li><li><p>Validaciones recomendadas.</p></li></ul><hr><h2>Relación con el informe técnico</h2><p>Las evidencias de esta carpeta deben ser utilizadas como respaldo para el informe técnico de Fase 2.</p><p>El informe puede hacer referencia a estas evidencias en secciones como:</p><ul><li><p>Metodología.</p></li><li><p>Diseño de soluciones algorítmicas eficientes.</p></li><li><p>Notebooks ejecutables.</p></li><li><p>Repositorio GitHub.</p></li><li><p>Validaciones técnicas.</p></li><li><p>Anexos.</p></li></ul><p>Cada evidencia debe apoyar una afirmación del informe. Por ejemplo, si el informe dice que el notebook genera un dataset procesado, debe existir una captura o evidencia del archivo generado.</p><hr><h2>Buenas prácticas para evidencias</h2><p>Para mantener orden y claridad, se recomienda:</p><ul><li><p>Usar nombres de archivo descriptivos.</p></li><li><p>Evitar tildes, espacios y caracteres especiales.</p></li><li><p>Numerar las evidencias.</p></li><li><p>Guardar capturas en formato PNG.</p></li><li><p>No subir imágenes innecesariamente pesadas.</p></li><li><p>Mantener relación directa entre evidencia e informe.</p></li><li><p>Revisar que las capturas sean legibles.</p></li><li><p>Incluir evidencia de ejecución local y de ejecución en GitHub Actions.</p></li></ul><hr><h2>Resultado esperado</h2><p>Al finalizar la Fase 2, la carpeta de evidencias debe demostrar claramente que el equipo implementó un proceso reproducible de limpieza y transformación de datos, validó técnicamente el dataset procesado y mantuvo trazabilidad mediante GitHub, Pull Requests, GitHub Actions y GitHub Models.</p></body></html><!--EndFragment-->
</body>
</html>