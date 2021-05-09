## Resumen de pros y contras de las herramientas
## Cypress

**Pros**
* Amplia documentación que facilita su uso
* Fácil configuración
* Ejecución de las pruebas relativamente rápida
* Interfaz gráfica que facilita la ejecución de las pruebas y ver mientras se ejecutan
* Soporta modo headless

**Contras**
* Solo soporta lenguaje JavaScript
* No soporta pruebas en móviles, solo en web y en un único navegador
* La interfaz gráfica no incorpora todas las funcionalidades por consola y viceversa, lo cual puede dar lugar a variaciones en la ejecución de las pruebas
* No tiene mecanismos para esperar a que una página o pantalla haya terminado el proceso de pintado, por lo cual se debe fijar en el código tiempos de espera, que dependen del ambiente en el que se ejecutan las pruebas

## Kraken

**Pros**
* Posibilidad de implementar un lenguaje de especificación con el patrón Given-When-Then
* Capacidad de realizar pruebas en paralelo en móviles y web

**Contras**
* Escasa documentación, lo cual dificulta su uso
* Una alta curva de aprendizaje, sobre todo si no se tiene conocimiento del lenguaje Ruby
* Difícil configuración, especialmente cuando no se muestra el paso a paso completo, para cada sistema operativo
* La ejecución de las pruebas es relativamente lenta