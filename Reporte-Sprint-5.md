# Arquitectura del proyecto
## Atributos de calidad priorizados
Durante el desarrollo de nuestra aplicación decidimos favorecer de manera prioritaria ciertos atributos de calidad. Los atributos de calidad priorizados fueron:
* **Modificabilidad:** Dado que desde un principio sabíamos que nuevas funcionalidades y facilidades para la automatización de pruebas serían añadidas a nuestra herramienta, concluimos que este atributo de calidad sería uno de los más importantes en la arquitectura a desarrollar.
* **Mantenibilidad:** También sabíamos desde un principio que probablemente deberíamos corregir y mantener en buen estado el código y las funcionalidades ya producidas en nuestra aplicación, por lo que procuramos lograr este atributo de calidad.

Con el objetivo de cumplir con los atributos de calidad mencionados, tomamos las siguientes decisiones en nuestra arquitectura:
* Decidimos realizar una arquitectura de 3 capas: Capa de presentación, capa de lógica de negocio y capa de datos. Esta separación de capas nos permitió localizar los cambios que deberíamos llevar a cabo y reducir la complejidad de la aplicación como un todo a la hora de llevar a cabo los cambios.
* En la capa de datos decidimos hacer uso de una base de datos NoSQL: MongoDB. Cabe resaltar las razones por las cuales decidimos hacer uso de una base de datos no relacional. Esto se debe a que sabíamos que deberíamos añadir a lo largo el desarrollo del curso nuevas técnicas de testing y que muy posiblemente esquemas de datos ya definidos deberían cambiar, lo que se facilita mucho con el uso de una base de datos NoSQL.
* La capa de lógica de negocio fue desarrollada con ExpressJS, puesto que este framework nos permitiría añadir nuevos servicios rápidamente y sin mucho esfuerzo. ExpressJS también presenta ventajas a la hora de integrar nuestra aplicación con otras librerías.
* La capa de presentación se desarrolló con Angular, puesto que este framework nos permitiría desarrollar rápidamente muchas funcionalidades y su diseño basado en módulos y componentes nos permitiría aumentar la mantenibilidad y modificabilidad del proyecto.
* En la capa de presentación decidimos además hacer uso de la librería de Angular Material, puesto que nos permite fácilmente usar componentes altamente customizables y estéticamente atractivos.

Esta arquitectura no tuvo grandes cambios durante el desarrollo del proyecto, hasta llegar al sprint #5, durante el cual decidimos pulir al máximo las funcionalidades existentes en nuestra aplicación. Para este fin decidimos llevar acabo una renovación de los modelos de datos y servicios más antiguos de nuestra aplicación de forma tal que se siguieran los guidelines definidos en clase.

Tras esta renovación, el modelo de datos quedó definido de la siguiente forma:

![Modelo](https://i.imgur.com/GAR432R.png)

Junto con la redefinición del modelo de datos de la aplicación, se realizó una redefinición de varios de los servicios expuestos en el API Rest. En general para los recursos de la aplicación se tomó la decisión de omitir operaciones de actualización y borrado, para reducir la complejidad de las mismos, ocasionada por las operaciones que se necesitan para mantener la consistencia de los datos y entidades.

A continuación se presenta la lista de servicios expuestos en la aplicación:
## Aplicaciones
|HTTP Method|Endpoint|Descripción|
|-----------|--------|-----------|
|GET|/applications|Obtiene todas las aplicaciones registradas en el sistema|
|GET|/applications/:id|Obtiene la información detallada de la aplicación identificada por el id dado|
|GET|/applications/:id/web-application|Obtiene la aplicación web definida para la aplicación identificada por el id dado|
|POST|/applications|Crea una nueva aplicación con la información dada en la petición|
## Aplicaciones web
|HTTP Method|Endpoint|Descripción|
|-----------|--------|-----------|
|GET|/web-applications|Obtiene la lista de aplicaciones web registradas en el sistema|
|GET|/web-applications/:id|Obtiene la aplicación web identificada por el id dado|
|POST|/web-applications|Crea una nueva aplicación web con la información dada en la petición|
|PATCH|/web-applications/:id/e2e-tests/generate-scripts|Genera los scripts de pruebas de todas las pruebas E2E de la aplicación web identificada por el id dado|
|PATCH|/web-applications/:id/e2e-tests/execute-scripts|Ejecuta todas las pruebas E2E definidas para la aplicación web identificada por el id dado|
|GET|/web-applications/:id/e2e-tests/reports|Obtiene el reporte de la ejecución de las pruebas E2E definidas para la aplicación web identificada por el id dado|
## Pruebas E2E
|HTTP Method|Endpoint|Descripción|
|-----------|--------|-----------|
|GET|/e2e-tests|Obtiene la lista de pruebas E2E registradas en el sistema|
|GET|/e2e-tests/:id|Obtiene la prueba E2E identificada por el id dado|
|POST|/e2e-tests|Registra una nueva prueba E2E con la información dada en la petición|
## Random tests
|HTTP Method|Endpoint|Descripción|
|-----------|--------|-----------|
|GET|/random-tests|Obtiene todas las pruebas random registradas en el sistema|
|GET|/random-tests/by-web-application/:id|Obtiene el random test definido para la aplicación web cuyo id es dado|
|GET|/random-tests/:id|Obtiene el random test identificado por el id dado|
|GET|/random-tests/:id/errors|Obtiene los errores asociados a la ejecución del random test cuyo id es dado por parámetro|
|PATCH|/random-tests/:id/generate-script|Genera el script del random test cuyo id es dado por parámetro|
|PATCH|/random-tests/:id/execute|Ejecuta el random test cuyo id es dado por parámetro|
|POST|/random-tests|Crea un nuevo random test con la información dada en la petición|
## BDD
|HTTP Method|Endpoint|Descripción|
|-----------|--------|-----------|
|GET|/bdd/:id|Obtiene la información de la prueba BDD cuyo id es dado por parámetro|
|DELETE|/bdd/:id|Elimina la información de la prueba BDD cuyo id es dado por parámetro|
|POST|/applications/:id/bdd|Crea un nuevo test BDD con la información dada en la petición para la aplicación cuyo id es dado por parámetro|
|POST|/applications/:appId/bdd/generateScripts|Genera los scripts de test BDD registrados para la aplicación cuyo id es dado por parámetro|
|POST|/applications/:appId/bdd/run|Ejecuta los test BDD registrados para la aplicación cuyo id es dado por parámetro|
## Chaos monkeys
|HTTP Method|Endpoint|Descripción|
|-----------|--------|-----------|
|GET|/chaosMonkeys|Obtiene la lista de todas las configuraciones de chaos monkeys registradas en la aplicación|
|GET|/chaosMonkeys/:id|Obtiene el detalle de la configuración de chaos monkey cuyo id es dado por parámetro|
|PATCH|/chaosMonkeys/:id/run|Inicia la ejecución del chaos monkey cuyo id es dado por parámetro|
|POST|/chaosMonkeys|Crea un nuevo chaos monkey con la información que es dada en el request|
|DELETE|/chaosMonkeys/:id|Elimina el chaos monkey cuyo id es dado por parámetro|

Algunos de los servicios expuestos fueron modificados para hacer uso de TypeScript como (pseudo)lenguaje de programación. Esto se debe a que TypeScript resulta de suma utilidad para detectar errores y mejorar la mantenibilidad y modificabilidad del código.

El device manager se realizó como una aplicacion aparte. Esto se debe a los altos requerimientos de memoria de ejecutar las pruebas móviles. Esto permite una mayor versatilidad del sistema y rompe un poco el monolito.

## APK Manager
|HTTP Method|Endpoint|Descripción|
|-----------|--------|-----------|
|POST|/apks/:appId/version/:version|Publica el apk de la app con id dado en la version especifica. El body tiene form data, con nombre apk|

## Image Manager
|HTTP Method|Endpoint|Descripción|
|-----------|--------|-----------|
|GET|/images|Obtiene todas las imagenes disponibles para usar en AVDs en el sistema|
|POST|/images/:APILevel|Descarga la imágen con API level dado|

## AVD Manager

|HTTP Method|Endpoint|Descripción|
|-----------|--------|-----------|
|GET|/avds/devices|Obtiene todos los dispositivos definidos en el archivo devices.xml |
|GET|/avds|Obtiene todos los AVDs definidos en el manager|
|POST|/avds|Crea un AVD en el manager para su futuro uso. Los parametros son los siguientes: {"name":"1080x1920","level":"25","device":"1080x1920"}|

## Emulator Manager
|HTTP Method|Endpoint|Descripción|
|-----------|--------|-----------|
|POST|/emulators/run|Starts an emulator defined in the body of the request: {"avd":"API_Test"}|
|POST|/emulators/stop|Stops the emulator defined in the body of the request: {"avd":"API_Test"}|

## Tests
### BDD
|HTTP Method|Endpoint|Descripción|
|-----------|--------|-----------|
|POST|/tests/bdd/:appId/version/:version|Publica los tests de la app con id dado en la version especifica. El body tiene form data, con nombre apk|
|POST|/tests/bdd/:appId/version/:version/run|Corre las pruebas de la app con id dado y version especifica. El body tiene los avds sobre los que se quieren correr las pruebas: {"avds": ["avd1", "avd2"]}|
|GET|/tests/bdd/:appId/run|Indica si las pruebas para app con id dado estan corriendo|
|GET|/tests/bdd/1/version/1/reports|Obtiene todos los reportes generados para app con id y version dada|
|GET|/tests/bdd/:appId/version/:version/reports/:reportTimeStamp|Obtiene el reporte con ID dado, para la app con id y version espicificado|

### Mutant
|HTTP Method|Endpoint|Descripción|
|-----------|--------|-----------|
|POST|/tests/mutation/:appId/version/:version|Allows to publish the sources for an app accepts zip with the sources in the body to use instead of a zip. The form parameter is app|
|POST|/tests/mutation/:appId/version/:version/mutate|Generates the mutants for a specific app. In the body you specify the package name: {"package":"org.example.package"}|
|POST|/tests/mutation/:appId/version/:version/run| Runs the apps tests with the existing generated mutants for the specified AVDs: {"avds": ["Nexus_25"]}|
|GET|/tests/mutation/:appId/version/:version/mutants|Gets all the generated mutant sources for the specific app with given id and version|
|GET|/tests/mutation/:appId/version/:version/mutants/:mutantName|Gets the specific mutant with given name for the specific app with given id and version|
|GET|/tests/mutant/:appId/version/:version/reports|Obtiene todos los reportes generados para app con id y version dada|
|GET|/tests/mutant/:appId/version/:version/reports/:reportTimeStamp|Obtiene el reporte con ID dado, para la app con id y version espicificado|

### Random
|HTTP Method|Endpoint|Descripción|
|-----------|--------|-----------|
|POST|/tests/random/:appId/version/:version/run| Runs the android monkey for the specified AVDs with the given parameters: {"package":"org.gnucash.android","events":5000,"executions": 10,"avds":["Nexus_25", "API_Test"]}|
|GET|/tests/random/:appId/version/:version/reports|Obtiene todos los reportes generados para app con id y version dada|
|GET|/tests/random/:appId/version/:version/reports/:reportTimeStamp|Obtiene el reporte con ID dado, para la app con id y version espicificado|
