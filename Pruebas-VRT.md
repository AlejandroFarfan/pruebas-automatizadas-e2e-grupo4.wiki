## Resumen de pros y contras de las herramientas
## Resemble.js

**Pros**
* Soporta tres navegadores: Chromium, Webkit y Firefox
* Tiene un método integrado para comparar archivos de imagen
* Facilidad de configuración de las opciones para el análisis y el output

**Contras**
* No genera un reporte automático con los resultados, sino que toca codificarlo

## Backstop.js

**Pros**
* Genera un reporte en HTML con las diferencias entre los distintos escenarios que se pasen como parámetros de entrada
* Puede tomar capturas de pantalla en varias resoluciones de las URL que se van a comparar
* Su reporte permite identificar rápidamente las diferencias y cuántas comparaciones pasaron y cuántas fallaron
* Se pueden ocultar secciones de la página que cambien dinámicamente y afecten el resultado (falsos positivos)

**Contras**
* Deben ejecutarse varios comandos desde CLI para realizar el proceso de comparación
* No existe una forma en la que compare imágenes directamente (al menos no de forma nativa), siempre se debe tomar una captura de pantalla de las rutas (URL) suministradas
* Su archivo de configuración puede volverse muy grande y difícil de entender, aunque se puede dividir
