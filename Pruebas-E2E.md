## Resumen de pros y contras de las herramientas
## Cypress

**Pros**
* Amplia documentación que facilita su uso
* Fácil configuración
* Ejecución de las pruebas relativamente rápida
* Interfaz gráfica que facilita la ejecución de las pruebas y ver mientras se ejecutan
* Soporta modo _headless_
* Curva de aprendizaje favorable para el usuario (_tester_)
* Navegación entre los diferentes estados y etapas de las pruebas, incluyendo _snapshots_
* Es un paquete de npm, por lo cual es muy sencilla su instalación

**Contras**
* Solo soporta lenguaje JavaScript
* No soporta pruebas en móviles, solo en web y en un único navegador
* La interfaz gráfica no incorpora todas las funcionalidades por consola y viceversa, lo cual puede dar lugar a variaciones en la ejecución de las pruebas
* No tiene mecanismos para esperar a que una página o pantalla haya terminado el proceso de pintado, por lo cual se debe fijar en el código tiempos de espera, que dependen del ambiente en el que se ejecutan las pruebas
* No soporta multi-tabs
* Su ejecución podría lanzarse de forma más sencilla
* A veces pareciera ser muy frágil su interfaz de usuario, especialmente en Linux, donde no funciona el menú superior
* Aunque los ejemplos que incluye por defecto son útiles, generan "ruido" en la interfaz


## Kraken

**Pros**
* Posibilidad de implementar un lenguaje de especificación con el patrón Given-When-Then
* Capacidad de realizar pruebas en paralelo en móviles y web
* El hecho de poder escribir los pasos en un lenguaje "humano", facilita la creación y comprensión rápida de una prueba o escenario

**Contras**
* Escasa documentación, lo cual dificulta su uso
* Una alta curva de aprendizaje, sobre todo si no se tiene conocimiento del lenguaje Ruby
* Difícil configuración, especialmente cuando no se muestra el paso a paso completo, para cada sistema operativo
* La ejecución de las pruebas es relativamente lenta
* Demasiadas dependencias se deben instalar, tanto en Windows como en Linux
* A veces es necesario ir al código fuente para entender lo que hace la aplicación
* Las "guías" de instalación son incompletas, insuficientes, y no tienen una sección de preguntas o errores típicos
* Pareciera ser un producto experimental, una versión Alpha, debido a su gran cantidad de pasos de instalación, configuración y uso
* Requiere muchos recursos para un desempeño adecuado/óptimo (al menos en Linux), tal vez tiene que ver con su gran cantidad de dependencias o con Ruby
* En caso de necesitar soporte, no hay una comunidad que pueda colaborar, ni un Knowledge Base
* Su repositorio en GitHub carece de información relevante en cuando a la creación de steps 
* Se requiere conocer al menos lo mínimo de Ruby, Selenium Webdriver, Gherkin y Cucumber para un uso extensivo de la aplicación
* Aunque la idea es buena, no ofrece una mayor flexibilidad que otras herramientas ya existentes (Cypress, Playwright)
* No es una herramienta para principiantes en el mundo del desarrollo o _testing_