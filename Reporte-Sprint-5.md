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
