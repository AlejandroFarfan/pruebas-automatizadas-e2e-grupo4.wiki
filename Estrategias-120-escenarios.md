### Login
**1. Pool de datos a-priori:** 1 escenario de 'Valid login', que toma los valores de inicio de sesión del archivo de properties de Cypress.

**2. Datos aleatorios:** 1 escenario de 'Invalid login', que genera los datos aleatoriamente, a través de faker, durante su ejecución.

### Posts
**1. Pool de datos a-priori:** 10 escenarios de 'Create draft posts with naughty titles'. Para estos escenarios, se generó previamente un archivo JSON con Mockaroo, con el campo title de tipo _Naughty String_ con cerca de 916 datos. Este archivo fue modificado para que fuera un fixture de Cypress (carpeta fixture) compuesto por un array de titles. Antes de la ejecución de los escenarios, se llama el archivo de fixtures y se ejecutan las pruebas con 10 títulos del pool de datos generados a-priori.

**2. Pool de datos (pseudo) aleatorio dinámico:** 10 escenarios de 'Create and publish posts with large words without spaces'. En el método before, durante la ejecución de las pruebas, se crea un array con palabras generadas con faker para títulos de los posts, con longitud entre 6 y 120 caracteres (dentro del rango admitido por Ghost). En cada escenario se prueba la creación de los posts con un título del array creado para cada ejecución de las pruebas de posts, y si este título daña o no el layout de los posts.

**3. Datos aleatorios:** 10 escenarios de 'Edit post with random title length and try to publish it'. Para estos escenarios se generan los datos durante la ejecución de cada uno con faker. Para la longitud de los títulos, se usa faker con rangos entre los aceptados y que pasan el límite permitido. A partir de esto, se comprueba si se guarda y publican los posts, dependiendo del tamaño de caracteres.

### Tags
**1. Pool de datos a-priori:** Los primeros 4 escenarios ejecutados de 'tag form test'. Para estos escenarios, se generó previamente un archivo JSON con Mockaroo, con los campos words (entre 1 a 5 palabras), hexaDecimal (color hexadecimal) y slug (1 palabra). Este archivo fue incluido en la carpeta fixtures de cypress con el nombre tag-data.json y es cargado antes de iniciar la ejecución de las pruebas.

**2. Pool de datos (pseudo) aleatorio dinámico:** El quinto escenario de 'tag form test'. Antes de la ejecución de las pruebas, se crea un pool de 10 datos aleatorios creados con faker que contienen los campos  words (2 palabras), hexaDecimal (color hexadecimal de 6 digitos) y slug (2 palabras). Este pool es usado en el 5 escenario

**3. Datos aleatorios:** los últimos 20 escenarios ejecutados de 'tag form test''. Para estos escenarios se generan los datos durante la ejecución de cada uno con faker. 