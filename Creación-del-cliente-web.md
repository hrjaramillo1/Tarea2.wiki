* [Home](https://github.com/hrjaramillo1/Tarea2/wiki)
* [Obtener una base de datos publica](https://github.com/hrjaramillo1/Tarea2/wiki/Obtener-una-base-de-datos-publica)
* [Creación de base de datos](https://github.com/hrjaramillo1/Tarea2/wiki/Creaci%C3%B3n-de-base-de-datos)
* [Conectar mysql con GlassFish Server](https://github.com/hrjaramillo1/Tarea2/wiki/Conectar-mysql-con-GlassFish-Server)
* [Creación de clases entidad](https://github.com/hrjaramillo1/Tarea2/wiki/Creaci%C3%B3n-de-clases-entidad)
* [Creación de sesion beans](https://github.com/hrjaramillo1/Tarea2/wiki/Creaci%C3%B3n-de-sesion-beans)

Ubicación del proyecto de cliente web 

[Cliente web](https://github.com/hrjaramillo1/cliente_web)


Ahora creamos nuestra aplicación web cliente la cual es la que utilizara y podrá mostrar al usuario

Primero tenemos que crear un aplicación web

![](https://github.com/hrjaramillo1/cliente_web/blob/4ea11eb1293915f6d4206979833a01c6569fd06d/Captura%20de%20pantalla%20(51).png)

Le damos un nombre

![](https://github.com/hrjaramillo1/cliente_web/blob/4ea11eb1293915f6d4206979833a01c6569fd06d/Captura%20de%20pantalla%20(52).png)

Siguiente

![](https://github.com/hrjaramillo1/cliente_web/blob/4ea11eb1293915f6d4206979833a01c6569fd06d/Captura%20de%20pantalla%20(53).png)

Seleccionamos javaServer faces y continuamos

![](https://github.com/hrjaramillo1/cliente_web/blob/4ea11eb1293915f6d4206979833a01c6569fd06d/Captura%20de%20pantalla%20(54).png)

Ahora vamos a crear un pool de conexiones para ello damos clic derecho y damos a new y seleccionamos other

![](https://github.com/hrjaramillo1/cliente_web/blob/4ea11eb1293915f6d4206979833a01c6569fd06d/Captura%20de%20pantalla%20(55).png)

le damos clic en GlassFish y luego en JDBC Connection Pool y continuamos

![](https://github.com/hrjaramillo1/cliente_web/blob/4ea11eb1293915f6d4206979833a01c6569fd06d/Captura%20de%20pantalla%20(56).png)

Seleccionamos nuestra conexión con la que estamos trabajando

![](https://github.com/hrjaramillo1/cliente_web/blob/4ea11eb1293915f6d4206979833a01c6569fd06d/Captura%20de%20pantalla%20(57).png)

Le damos en siguiente

![](https://github.com/hrjaramillo1/cliente_web/blob/4ea11eb1293915f6d4206979833a01c6569fd06d/Captura%20de%20pantalla%20(58).png)

Y terminamos

![](https://github.com/hrjaramillo1/cliente_web/blob/4ea11eb1293915f6d4206979833a01c6569fd06d/Captura%20de%20pantalla%20(59).png)

Ahora vamos ha agregar los .jar uno de la clase entidad y otro del sesión beans para ello damos clic derecho y propiedades

![](https://github.com/hrjaramillo1/cliente_web/blob/4ea11eb1293915f6d4206979833a01c6569fd06d/Captura%20de%20pantalla%20(60).png)

le damos clic en libraries y luego en agregar jar

![](https://github.com/hrjaramillo1/cliente_web/blob/4ea11eb1293915f6d4206979833a01c6569fd06d/Captura%20de%20pantalla%20(61).png) 

Selecionamos los dos .jar que se encuentran en la carpeta dist de cada proyecto 

![](https://github.com/hrjaramillo1/cliente_web/blob/4ea11eb1293915f6d4206979833a01c6569fd06d/Captura%20de%20pantalla%20(62).png)

ahora vamos a crear la clase control para ello creamos una clase

![](https://github.com/hrjaramillo1/cliente_web/blob/4ea11eb1293915f6d4206979833a01c6569fd06d/Captura%20de%20pantalla%20(63).png)

Le damos un nombre y el paquete que queremos que pertenezca

![](https://github.com/hrjaramillo1/cliente_web/blob/4ea11eb1293915f6d4206979833a01c6569fd06d/Captura%20de%20pantalla%20(64).png)

Agremos a nuestra clase un nombre para poder llamarlo en el archivo xhtml y nuestro codigo quedaria de la siguiente manera

![](https://github.com/hrjaramillo1/cliente_web/blob/4ea11eb1293915f6d4206979833a01c6569fd06d/Captura%20de%20pantalla%20(66).png)

Ahora en nuestra index podemos ingresar lo necesario para realizar la inyección de datos lo cual se lo realiza de la siguiente manera

![](https://github.com/hrjaramillo1/cliente_web/blob/4ea11eb1293915f6d4206979833a01c6569fd06d/Captura%20de%20pantalla%20(67).png)

Ahora algo importante para que nuestro proyecto funcione correctamente es tener el conector de mysql en un lugar determinado ya que si no lo tenemos ahí nos dará un error de conexión 

para ello nos dirigimos a la carpeta WEB-INF y creamos una carpeta nueva

![](https://github.com/hrjaramillo1/cliente_web/blob/4ea11eb1293915f6d4206979833a01c6569fd06d/Captura%20de%20pantalla%20(68).png)

La carpeta creada es lib

![](https://github.com/hrjaramillo1/cliente_web/blob/4ea11eb1293915f6d4206979833a01c6569fd06d/Captura%20de%20pantalla%20(69).png)

y dentro de ella pegamos el conector mysql

![](https://github.com/hrjaramillo1/cliente_web/blob/4ea11eb1293915f6d4206979833a01c6569fd06d/Captura%20de%20pantalla%20(69).png)

que quedaría así

![](https://github.com/hrjaramillo1/cliente_web/blob/4ea11eb1293915f6d4206979833a01c6569fd06d/Captura%20de%20pantalla%20(70).png)

una vez reaizado todo esto limpiamos y construimos el proyecto

![](https://github.com/hrjaramillo1/cliente_web/blob/4ea11eb1293915f6d4206979833a01c6569fd06d/Captura%20de%20pantalla%20(72).png)

ahora corremos el programa

![](https://github.com/hrjaramillo1/cliente_web/blob/4ea11eb1293915f6d4206979833a01c6569fd06d/Captura%20de%20pantalla%20(73).png)

y podremos observar que se abre el navegador web y nos muestra los resultados que hemos obtenido

![](https://github.com/hrjaramillo1/cliente_web/blob/4ea11eb1293915f6d4206979833a01c6569fd06d/Captura%20de%20pantalla%20(71).png)



