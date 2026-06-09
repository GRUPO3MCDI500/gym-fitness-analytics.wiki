<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Pipeline de limpieza y transformación</h1><h2>Propósito de la página</h2><p>Esta página describe en profundidad el pipeline de limpieza y transformación implementado durante la <strong>Fase 2</strong> del proyecto <strong>Análisis global de la industria fitness y gimnasios 2000-2026</strong>.</p><p>El objetivo es explicar de forma clara, ordenada y trazable cómo el dataset original se transforma en una versión procesada, lista para análisis posteriores.</p><p>El pipeline se encuentra implementado en el notebook:</p><pre><code class="language-text">notebooks/F2_Limpieza_Transformacion.ipynb
</code></pre><p>y genera como resultado:</p><pre><code class="language-text">data/processed/gym_data_processed.csv
</code></pre><hr><h2>Rol del pipeline dentro del proyecto</h2><p>El pipeline de limpieza y transformación cumple una función central dentro del proyecto, ya que conecta la exploración inicial de la Fase 1 con los análisis más avanzados que se realizarán en fases posteriores.</p><p>La Fase 1 permitió identificar la estructura general del dataset, sus variables principales y su relación con la problemática del proyecto. La Fase 2 toma esa base y aplica procedimientos técnicos para mejorar la consistencia y utilidad del conjunto de datos.</p><p>En términos prácticos, el pipeline permite:</p><ul><li><p>Preparar el dataset para análisis exploratorio.</p></li><li><p>Reducir errores derivados de tipos de datos incorrectos.</p></li><li><p>Controlar duplicados.</p></li><li><p>Tratar valores nulos de forma documentada.</p></li><li><p>Crear variables derivadas.</p></li><li><p>Normalizar variables relevantes.</p></li><li><p>Validar la estructura final del dataset.</p></li><li><p>Exportar una versión procesada trazable.</p></li></ul><hr><h2>Flujo general del pipeline</h2><p>El flujo general de procesamiento es el siguiente:</p><pre><code class="language-text">1. Configuración de rutas
2. Carga del dataset original
3. Creación de copia de trabajo
4. Diagnóstico inicial
5. Validación de columnas esperadas
6. Limpieza de nombres de columnas
7. Conversión de tipos de datos
8. Eliminación de duplicados
9. Tratamiento de valores nulos
10. Validación de rangos
11. Revisión de consistencia temporal
12. Revisión de consistencia país-región
13. Creación de variables derivadas
14. Normalización de variables seleccionadas
15. Validación final
16. Comparación antes/después
17. Exportación del dataset procesado
18. Verificación del archivo exportado
</code></pre><p>Cada etapa tiene un propósito específico y se ejecuta en orden para mantener coherencia técnica, trazabilidad y reproducibilidad.</p><hr><h2>1. Configuración de rutas</h2><p>El pipeline define rutas relativas para acceder a los archivos del proyecto.</p><p>Las rutas principales son:</p><pre><code class="language-text">../data/raw/clean_gym_data.csv
../data/processed/
../data/processed/gym_data_processed.csv
</code></pre><p>El uso de rutas relativas es importante porque permite ejecutar el notebook en distintos entornos, como:</p><ul><li><p>Computador local de los integrantes.</p></li><li><p>GitHub Codespaces.</p></li><li><p>Entorno de GitHub Actions.</p></li><li><p>Otro equipo que clone el repositorio.</p></li></ul><p>No se utilizan rutas absolutas como:</p><pre><code class="language-text">C:/Users/usuario/...
</code></pre><p>porque impedirían reproducir el proyecto en otros ambientes.</p><hr><h2>2. Carga del dataset original</h2><p>El dataset original se carga desde:</p><pre><code class="language-text">data/raw/clean_gym_data.csv
</code></pre><p>La carga se realiza mediante Pandas. Antes de cargar el archivo, el pipeline verifica que exista. Si el archivo no está disponible, se genera un error controlado que indica la ruta esperada.</p><p>Esta validación evita errores silenciosos y permite detectar problemas de estructura del repositorio.</p><p>El archivo ubicado en <code inline="">data/raw/</code> se considera la fuente original del proyecto, por lo que no debe modificarse directamente.</p><hr><h2>3. Creación de copia de trabajo</h2><p>Luego de cargar el dataset original, el pipeline crea una copia de trabajo.</p><p>Esta decisión es importante porque el archivo original debe mantenerse intacto. Todas las transformaciones se aplican sobre una copia en memoria.</p><p>La separación conceptual es:</p>
Objeto | Función
-- | --
df_raw | Dataset original cargado desde data/raw/.
df_work | Copia de trabajo para diagnóstico y limpieza.
df_clean | Dataset luego de limpieza básica.
df_transformed | Dataset con variables derivadas.
df_processed | Dataset final procesado y listo para exportar.

<p>Esta comparación sirve como evidencia de trazabilidad, ya que muestra cómo cambió el dataset después del procesamiento.</p><hr><h2>17. Exportación del dataset procesado</h2><p>El dataset procesado se exporta a:</p><pre><code class="language-text">data/processed/gym_data_processed.csv
</code></pre><p>El archivo exportado representa el resultado final de la Fase 2.</p><p>Este archivo será utilizado como entrada para futuras fases, especialmente para:</p><ul><li><p>Análisis exploratorio.</p></li><li><p>Visualizaciones.</p></li><li><p>Comparación entre regiones.</p></li><li><p>Análisis temporal.</p></li><li><p>Posibles modelos predictivos.</p></li></ul><hr><h2>18. Verificación del archivo exportado</h2><p>Después de exportar el archivo, el notebook vuelve a cargarlo para verificar que fue creado correctamente.</p><p>Esta revisión confirma que:</p><ul><li><p>La ruta existe.</p></li><li><p>El archivo puede leerse con Pandas.</p></li><li><p>El archivo contiene filas.</p></li><li><p>El archivo contiene columnas.</p></li><li><p>La exportación no generó errores.</p></li></ul><p>Esta etapa cierra el pipeline y confirma que el producto final de Fase 2 es utilizable.</p><hr><h2>Criterios técnicos del pipeline</h2><p>El pipeline fue diseñado bajo los siguientes criterios:</p><ul><li><p>Reproducibilidad.</p></li><li><p>Trazabilidad.</p></li><li><p>Separación entre datos originales y procesados.</p></li><li><p>Documentación de decisiones.</p></li><li><p>Modularidad mediante funciones.</p></li><li><p>Validación antes y después del procesamiento.</p></li><li><p>Uso de rutas relativas.</p></li><li><p>Compatibilidad con GitHub Actions.</p></li><li><p>Conservación de variables originales.</p></li><li><p>Creación de variables derivadas sin perder información base.</p></li><li><p>Preparación del dataset para análisis posteriores.</p></li></ul><hr><h2>Relación con GitHub Actions</h2><p>El pipeline se integra con GitHub Actions mediante la ejecución automática del notebook de Fase 2.</p><p>El comando utilizado por el workflow es:</p><pre><code class="language-bash">jupyter nbconvert --to notebook --execute F2_Limpieza_Transformacion.ipynb --output F2_Limpieza_Transformacion_ejecutado.ipynb --ExecutePreprocessor.timeout=300 --ExecutePreprocessor.kernel_name=python3
</code></pre><p>Esta integración permite comprobar que el pipeline funciona en un entorno limpio y no depende exclusivamente del computador local de un integrante.</p><hr><h2>Resultado esperado</h2><p>El resultado esperado del pipeline es un dataset procesado, validado y técnicamente consistente, ubicado en:</p><pre><code class="language-text">data/processed/gym_data_processed.csv
</code></pre><p>Este archivo constituye la base de datos preparada para las siguientes fases del proyecto.</p></body></html><!--EndFragment-->
</body>
</html>