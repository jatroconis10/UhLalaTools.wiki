# Ghost
## Descripción:
Ghost en una plataforma open source para realizar publicaciones. Esta permita a los usuarios manejar sus propias páginas web de una manera simple. Está diseñado para ser muy fácil de usar y puede ser alojado en un servidor privado o también como un servicio cloud.
La plataforma permite a los usuarios manejar páginas y posts (incluyendo contenido, estilos mediante temas y más) mediante un cliente administrador que permite publicar estos cambios en su sitio público.

## Tipos de pruebas realizados: 
* E2E
* BDT
* Random testing 
* Mutation testing

## Features probados:
* Log in
  * Exitoso
  * Fallido
* Crear un post como borrador
* Publicar un post
* Editar el contenido de un post
* Cambiar el estado de un post de público a borrador

## Resultados:
Realizando las pruebas exploratorias sobre los features mencionados no se encontró ninguna irregularidad en el funcionamiento de estos.
Para crear y ejecutar los tests desplegamos Ghost localmente pues para utilizar a versión desplegada publica solo se podía teniendo una cuenta y por un periodo gratis de 14 días, lo cual nos complicaba un poco nuestro trabajo teniendo en cuenta que realizamos las pruebas exploratorias hace 3 meses y que para crear una cuenta se necesita una tarjeta de crédito. 
Al generar los tests de Ghost es necesario cada vez incluir unos comandos para iniciar sesión dentro de la app antes de ejecutar cualquier otro comando, pues cuando se ejecutan la aplicación desde los frameworks de tests la primera ventana que se abre es la de login. Los test E2E fueron un poco complicados de escribir pues los ids de los elementos de la interfaz son dinámicos. Tambien, los elementos de la interfaz graficas estaban compuestos de varios elementos de diferentes tags y clases, lo cual complejizó en gran medida la escritura de los tests. Al correrlo de manera local, los componentes pueden demorarse un tiempo en cargar lo que causa que en algunos casos se obtengan pruebas flakky.

![](https://github.com/jatroconis10/UhLalaTools/blob/master/img/e2e.png)

Todo lo mencionado anteriormente sucedió también con BDT.

La ejecución de random con el script generado desde nuestra app (Uh lala tools) no nos aportó mucho para probar la aplicación desde el lado del administrador, dado que al correr el script este se inicia en la pantalla de inicio de sesión de Ghost y aunque si intenta ingresar distintas combinaciones de corres y contraseñas, no logra hacer nada sobre ninguna otra pantalla de la app, pues no logra pasar el filtro del login, esto pudo deberse a que no se implemento la generación de datos en nuestro script de gremlins. Sin embargo, para la aplicación cliente no administrador si se pudo utilizar para recorrer la app. El problema en este caso es que la aplicación cliente solo permite ver las publicaciones que realizo el administrador, razón por la cual los gremlins no tenían mucho por hacer a parte clickear en las diferentes publicaciones disponibles.

![](https://github.com/jatroconis10/UhLalaTools/blob/master/img/random.png)
 
Por otro lado, se utilizó mutode para hacer mutation testing sobre la suite de pruebas de Ghost y mutode retornó el siguiente mensaje indicando que no se pudieron generar mutantes para esta aplicación.

![](https://github.com/jatroconis10/UhLalaTools/blob/master/img/mutation.png)
 
Sobre esta aplicación no se realizó VRT, porque aunque el despliegue fue realizado por nosotros, siempre se despliega la última versión, pues la app se despliega haciendo usa del cli de ghost.
