<html>
<body>
<!--StartFragment--><html><head></head><body><h1>CI/CD con GitHub Actions</h1><h2>Propósito del CI/CD</h2><p>El proyecto utiliza <strong>GitHub Actions</strong> para implementar un flujo de integración continua orientado a validar automáticamente la estructura del repositorio, las dependencias, el dataset, los notebooks principales y la generación del dataset procesado.</p><p>El objetivo del CI/CD no es reemplazar la revisión del equipo, sino funcionar como una capa automática de control técnico. Cada vez que se realiza un cambio en el repositorio, el workflow permite comprobar si el proyecto mantiene las condiciones mínimas de reproducibilidad.</p><p>Esto es importante porque un proyecto de ciencia de datos puede funcionar correctamente en el computador de un integrante, pero fallar en otro entorno por diferencias en rutas, dependencias, kernels o archivos faltantes. GitHub Actions ayuda a detectar estos problemas de forma temprana.</p><p>Durante la <strong>Fase 1</strong>, el CI/CD valida la estructura base del repositorio, la carga del dataset original y la ejecución del notebook inicial. Durante la <strong>Fase 2</strong>, el workflow se amplía para ejecutar el notebook de limpieza y transformación, generar el dataset procesado y verificar que las columnas derivadas estén presentes.</p><hr><h2>Workflow principal</h2><p>El workflow principal se encuentra en:</p><pre><code class="language-text">.github/workflows/main.yml
</code></pre><p>Nombre actualizado del workflow:</p><pre><code class="language-text">CI - Validacion Fases 1 y 2
</code></pre><p>Job principal:</p><pre><code class="language-text">validar-proyecto
</code></pre><p>Este workflow valida la base técnica del proyecto cada vez que se actualiza el repositorio o se crea un Pull Request hacia la rama principal.</p><hr><h2>Eventos de ejecución</h2><p>El workflow se ejecuta automáticamente en los siguientes casos:</p><pre><code class="language-yaml">on:
  push:
    branches:
      - main
      - "feature/**"
  pull_request:
    branches:
      - main
</code></pre><p>Esto significa que se ejecuta cuando ocurre alguno de estos eventos:</p>
Evento | Descripción
-- | --
Push a main | Se valida la versión estable del proyecto.
Push a ramas feature/** | Se validan cambios en ramas de trabajo antes de integrarlos.
Pull Request hacia main | Se valida el cambio propuesto antes del merge.

<p>Detectar estos errores antes del merge permite mantener estable la rama <code inline="">main</code>.</p><hr><h2>Resultado esperado del CI/CD</h2><p>El resultado esperado es que cada cambio relevante del proyecto sea validado automáticamente.</p><p>Al finalizar correctamente, el workflow demuestra que:</p><ul><li><p>El repositorio conserva su estructura esperada.</p></li><li><p>Las dependencias pueden instalarse.</p></li><li><p>El dataset original existe y puede cargarse.</p></li><li><p>Las columnas principales están presentes.</p></li><li><p>Los notebooks de Fase 1 y Fase 2 se ejecutan sin errores.</p></li><li><p>El notebook de Fase 2 genera el dataset procesado.</p></li><li><p>El dataset procesado puede cargarse correctamente.</p></li><li><p>Las columnas derivadas de Fase 2 están presentes.</p></li><li><p>El proyecto mantiene condiciones mínimas de reproducibilidad.</p></li></ul><hr><h2>Justificación técnica</h2><p>La integración de GitHub Actions fortalece la reproducibilidad del proyecto porque permite ejecutar validaciones en un entorno limpio e independiente del computador local de los integrantes.</p><p>Esto reduce el riesgo de que el proyecto funcione solo en un equipo específico y ayuda a detectar problemas de forma temprana.</p><p>Además, al integrarse con ramas <code inline="">feature/</code> y Pull Requests, el CI/CD permite que cada cambio sea revisado antes de llegar a <code inline="">main</code>, manteniendo una rama principal más estable, documentada y confiable.</p></body></html><!--EndFragment-->
</body>
</html>