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

### Navegación del sitio (Menús)

**1. Pool de datos a-priori:** Dos escenarios de creación de enlaces. Un archivo json fue generado desde Mockaroo y almacenado localmente. Se intenta crear enlaces en los dos menús con espacios como contenido del campo texto y del campo enlace, obteniendo dicho "contenido" desde el archivo externo.

**2. Pool de datos (pseudo) aleatorio dinámico:** Ocho escenarios de creación de enlaces. Se llama a una (Mock) API de Mockaroo previamente configurado para obtener datos distintos en cada ejecución. En caso que haya un error en la obtención de información del API, se utiliza el archivo local (ver el punto anterior). En estos escenarios se emplean varios tipos de datos para probar la creación de registros, tales como: Texto anormal o peligroso, código JavaScript, cadenas de texto de más de 1.000 caracteres, URL.

**3. Datos aleatorios:** Dos escenarios de creación de enlaces. Los datos son generados en Faker al momento de la ejecución. Se obtienen datos de nombre y apellido, y de URL, de forma tal que en condiciones normales pasen las pruebas. Son los escenarios "ideales", los cuales no deberían fallar, y por ese motivo se escogió el método aleatorio, con los límites establecidos por faker.

### Invitar Staff

**1. Pool de datos a-priori:** Un escenario para invitar staff. Un archivo json fue generado desde Mockaroo y almacenado localmente. Se intenta enviar una invitación con espacios como contenido del campo email, obteniendo dicho "contenido" desde el archivo externo.

**2. Pool de datos (pseudo) aleatorio dinámico:** Siete escenarios de creación de enlaces. Se llama a una (Mock) API de Mockaroo previamente configurado para obtener datos distintos en cada ejecución. En caso que haya un error en la obtención de información del API, se utiliza el archivo local (ver el punto anterior). En estos escenarios se emplean varios tipos de datos para probar la creación de registros, tales como: Texto anormal o peligroso, código JavaScript, cadenas de texto de más de 1.000 caracteres, URL.

**3. Datos aleatorios:** Un escenario para invitar staff. Los datos son generados en Faker al momento de la ejecución. Se obtienen datos de email "típico", de forma tal que en condiciones normales pasen las pruebas. Es el escenario "ideal", el cual no debería fallar, y por este motivo se escogió el método aleatorio, con los límites establecidos por faker.

### Nuevos miembros

**1. Pool de datos a-priori:** Un escenario para agregar miembros. Un archivo json fue generado desde Mockaroo y almacenado localmente. Se intenta enviar una invitación con espacios como contenido del campo email y del campo nombre, obteniendo dicho "contenido" desde el archivo externo.

**2. Pool de datos (pseudo) aleatorio dinámico:** Siete escenarios de creación de enlaces. Se llama a una (Mock) API de Mockaroo previamente configurada para obtener datos distintos en cada ejecución. En caso que haya un error en la obtención de información del API, se utiliza el archivo local (ver el punto anterior). En estos escenarios se emplean varios tipos de datos para probar la creación de registros, tales como: Texto anormal o peligroso, código JavaScript, cadenas de texto de más de 1.000 caracteres, URL.

**3. Datos aleatorios:** Un escenario para agregar nuevos miembros. Los datos son generados en Faker al momento de la ejecución. Se obtienen datos de email "típico" y nombre y apellido, de forma tal que en condiciones normales pasen las pruebas. Es el escenario "ideal", el cual no debería fallar, y por este motivo se escogió el método aleatorio, con los límites establecidos por faker.

### Pages
**1. Pool de datos a-priori:** Los primeros diez escenarios utiliza datos generados previamente en los cuales se espera que los primeros 6 escenarios permitan la creación y modificación de una página (Page), mientras los últimos 4 escenarios contienen data que se encuentra fuera de los parámetros aceptados por ghost, por lo que debería fallar la creación de la página.

**2. Datos aleatorios:** Se tienen 20 escenarios que generan datos aleatorios desde la librería faker, en cada escenario se va a realizar la generación de la data en el momento de ser invocado. En los primeros 10 escenarios se espera que la creación y modificación de la página sea exitosa, mientras los últimos 10 escenarios generan datos demasiado grandes, por lo que se espera que no se pueda realizar la creación de la página.
