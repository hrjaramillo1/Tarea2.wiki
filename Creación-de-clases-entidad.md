* [Home](https://github.com/hrjaramillo1/Tarea2/wiki)
* [Obtener una base de datos publica](https://github.com/hrjaramillo1/Tarea2/wiki/Obtener-una-base-de-datos-publica)
* [Creación de base de datos](https://github.com/hrjaramillo1/Tarea2/wiki/Creaci%C3%B3n-de-base-de-datos)
* [Conectar mysql con GlassFish Server](https://github.com/hrjaramillo1/Tarea2/wiki/Conectar-mysql-con-GlassFish-Server)


Ubicación del proyecto de clases entidad

[clases entidad](https://github.com/hrjaramillo1/clase_entidad)

Creamos una nueva aplicación java 

![](https://github.com/hrjaramillo1/clase_entidad/blob/b66029a7ccf0ef7634fb39951b4b071ba4a367da/Captura%20de%20pantalla%20(24).png)

Seleccionamos un nombre 

![](https://github.com/hrjaramillo1/clase_entidad/blob/b66029a7ccf0ef7634fb39951b4b071ba4a367da/Captura%20de%20pantalla%20(25).png)

Ahora creamos una clase a partir de una base de datos para que nos genere todos los archivos y querys necesarios de conexión para ello damos clic derecho sobre la carpeta del proyecto y seleccionamos "clases entidad a partir de una base de datos"

![](https://github.com/hrjaramillo1/clase_entidad/blob/b66029a7ccf0ef7634fb39951b4b071ba4a367da/Captura%20de%20pantalla%20(26).png)

Escogemos la conexión con la base de datos que hemos creado

![](https://github.com/hrjaramillo1/clase_entidad/blob/b66029a7ccf0ef7634fb39951b4b071ba4a367da/Captura%20de%20pantalla%20(27).png)

Aquí nos aparecerán las tablas que tenemos disponibles las cuales las agregamos

![](https://github.com/hrjaramillo1/clase_entidad/blob/b66029a7ccf0ef7634fb39951b4b071ba4a367da/Captura%20de%20pantalla%20(28).png)

Asignamos el paquete a donde queremos que se ubique nuestra clase

![](https://github.com/hrjaramillo1/clase_entidad/blob/b66029a7ccf0ef7634fb39951b4b071ba4a367da/Captura%20de%20pantalla%20(29).png)

Y seleccionamos el nombre completo de la tabla y el nombre de los atributos y terminamos

![](https://github.com/hrjaramillo1/clase_entidad/blob/b66029a7ccf0ef7634fb39951b4b071ba4a367da/Captura%20de%20pantalla%20(30).png)

Una vez que tengamos nuestra clase entidad tenemos que crear nuestra interface para lo cual procederemos de la siguiente manera damos clic derecho sobre el paquete y seleccionamos new java interfaces

![](https://github.com/hrjaramillo1/clase_entidad/blob/b66029a7ccf0ef7634fb39951b4b071ba4a367da/Captura%20de%20pantalla%20(31).png)

Como va hacer para acceso remoto ponemos @Remote pero nos da error para corregir este error tenemos que agregar el API de java EE que lo hacemos de la siguiente manera:

clic derecho sobre el proyecto y le damos en propiedades

![](https://github.com/hrjaramillo1/clase_entidad/blob/b66029a7ccf0ef7634fb39951b4b071ba4a367da/Captura%20de%20pantalla%20(32).png)

Ahora seleccionamos biblioteca y luego añadir biblioteca

![](https://github.com/hrjaramillo1/clase_entidad/blob/b66029a7ccf0ef7634fb39951b4b071ba4a367da/Captura%20de%20pantalla%20(33).png)

Seleccionamos java EE 7 

![](https://github.com/hrjaramillo1/clase_entidad/blob/b66029a7ccf0ef7634fb39951b4b071ba4a367da/Captura%20de%20pantalla%20(34).png)

Y podemos observar que no nos da ningún error y así podemos agregar nuestro método para poder obtener todos los datos de la base de datos mysql

![](https://github.com/hrjaramillo1/clase_entidad/blob/b66029a7ccf0ef7634fb39951b4b071ba4a367da/Captura%20de%20pantalla%20(35).png)

limpiamos y construimos 

![](https://github.com/hrjaramillo1/clase_entidad/blob/b66029a7ccf0ef7634fb39951b4b071ba4a367da/Captura%20de%20pantalla%20(36).png)

y así podemos proceder con la creación del Beans.


* [Creación de sesion beans](https://github.com/hrjaramillo1/Tarea2/wiki/Creaci%C3%B3n-de-sesion-beans)
* [Creación del cliente web](https://github.com/hrjaramillo1/Tarea2/wiki/Creación-del-cliente-web)
