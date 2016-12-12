* [Home](https://github.com/hrjaramillo1/Tarea2/wiki)
* [Obtener una base de datos publica](https://github.com/hrjaramillo1/Tarea2/wiki/Obtener-una-base-de-datos-publica)
* [Creación de base de datos](https://github.com/hrjaramillo1/Tarea2/wiki/Creaci%C3%B3n-de-base-de-datos)
* [Conectar mysql con GlassFish Server](https://github.com/hrjaramillo1/Tarea2/wiki/Conectar-mysql-con-GlassFish-Server)
* [Creación de clases entidad](https://github.com/hrjaramillo1/Tarea2/wiki/Creaci%C3%B3n-de-clases-entidad)


Ubicación del proyecto de sesion beans

[Sesion beans](https://github.com/hrjaramillo1/sesion_beans)


Ahora crearemos la beans de sesión que son invocados por un cliente para realizar una operación de negocio específico.

Para ello creamos un nuevo proyecto seleccionamos Java EE y luego EJB module

![](https://github.com/hrjaramillo1/sesion_beans/blob/a36381cee89a9fc321af90f0916046a5a1fd19b9/Captura%20de%20pantalla%20(37).png)

Le damos un nombre al proyecto

![](https://github.com/hrjaramillo1/sesion_beans/blob/a36381cee89a9fc321af90f0916046a5a1fd19b9/Captura%20de%20pantalla%20(38).png)

Le damos en siguiente

![](https://github.com/hrjaramillo1/sesion_beans/blob/a36381cee89a9fc321af90f0916046a5a1fd19b9/Captura%20de%20pantalla%20(39).png)

Ahora creamos un java class

![](https://github.com/hrjaramillo1/sesion_beans/blob/a36381cee89a9fc321af90f0916046a5a1fd19b9/Captura%20de%20pantalla%20(40).png)

Le damos un nombre a la clase y seleccionamos el paquete a donde queremos alojar la clase

![](https://github.com/hrjaramillo1/sesion_beans/blob/a36381cee89a9fc321af90f0916046a5a1fd19b9/Captura%20de%20pantalla%20(41).png)

Ahora tenemos que agregar el .jar de nuestro proyecto de la clase entidad para ello damos clic derecho y propiedades

![](https://github.com/hrjaramillo1/sesion_beans/blob/a36381cee89a9fc321af90f0916046a5a1fd19b9/Captura%20de%20pantalla%20(42).png)

Escojamos libreries y agregar jar

![](https://github.com/hrjaramillo1/sesion_beans/blob/a36381cee89a9fc321af90f0916046a5a1fd19b9/Captura%20de%20pantalla%20(43).png) 

Nos dirigimos a donde tenemos nuestro proyecto de clases entidad y buscamos nuestro .jar generado anteriormente que se encuentra en la carpeta dist 

![](https://github.com/hrjaramillo1/sesion_beans/blob/a36381cee89a9fc321af90f0916046a5a1fd19b9/Captura%20de%20pantalla%20(44).png)

Ahora lo agregamos

![](https://github.com/hrjaramillo1/sesion_beans/blob/a36381cee89a9fc321af90f0916046a5a1fd19b9/Captura%20de%20pantalla%20(45).png)

Ahora necesitamos dos datos importantes que serian el "nombre de la unidad de persistencia" y el "nombre del query que queremos obtener"

el primero se lo obtiene del archivo persistence.xml que esta ubicado en el proyecto de clases entidad
![](https://github.com/hrjaramillo1/sesion_beans/blob/a36381cee89a9fc321af90f0916046a5a1fd19b9/Captura%20de%20pantalla%20(46).png)


y el segundo se lo encuentra en la clase a partir de la base de datos

![](https://github.com/hrjaramillo1/sesion_beans/blob/a36381cee89a9fc321af90f0916046a5a1fd19b9/Captura%20de%20pantalla%20(47).png)

Y asi nos quedaria el codigo completo 

![](https://github.com/hrjaramillo1/sesion_beans/blob/a36381cee89a9fc321af90f0916046a5a1fd19b9/Captura%20de%20pantalla%20(48).png)

Y limpiamos y construimos

![](https://github.com/hrjaramillo1/sesion_beans/blob/a36381cee89a9fc321af90f0916046a5a1fd19b9/Captura%20de%20pantalla%20(49).png)

Y continuamos con el cliente web


* [Creación del cliente web](https://github.com/hrjaramillo1/Tarea2/wiki/Creación-del-cliente-web)
