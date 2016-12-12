* [Home](https://github.com/hrjaramillo1/Tarea2/wiki)

## Configurar el apache y mysql para poder acceder desde otro equipo

Lo primero que tenemos que hacer es darle una ip estática a nuestra maquina virtual para que no se cambie mientras la tenemos habilida como pública y algo muy importante es desactivar el firewall para que tengan acceso desde fuera otras computadoras

![](https://github.com/hrjaramillo1/clase_entidad/blob/bbcdd204eeac26e283522fc4711fd8067dbfff14/Captura%20de%20pantalla%20(5).png)

Ahora iniciamos los servicios de apache y mysql

![](https://github.com/hrjaramillo1/clase_entidad/blob/bbcdd204eeac26e283522fc4711fd8067dbfff14/Captura%20de%20pantalla%20(6).png)

Una vez iniciados los servicios vamos a modificar el archivo de phpmyadmin para poder ingresar públicamente para así permitirnos gestionar nuestra base de datos

![](https://github.com/hrjaramillo1/clase_entidad/blob/bbcdd204eeac26e283522fc4711fd8067dbfff14/Captura%20de%20pantalla%20(7).png)

El archivo modificado nos tiene que quedar de la siguiente manera

![](https://github.com/hrjaramillo1/clase_entidad/blob/bbcdd204eeac26e283522fc4711fd8067dbfff14/Captura%20de%20pantalla%20(8).png)

Ahora modificaremos el archivo de configuración de apache para que sea publica la ip y el puerto

![](https://github.com/hrjaramillo1/clase_entidad/blob/bbcdd204eeac26e283522fc4711fd8067dbfff14/Captura%20de%20pantalla%20(9).png)

En el archivo tenemos que poner nuestra ip seguida del puerto y así nos tendría que quedar

![](https://github.com/hrjaramillo1/clase_entidad/blob/bbcdd204eeac26e283522fc4711fd8067dbfff14/Captura%20de%20pantalla%20(10).png)

* [Creación de base de datos](https://github.com/hrjaramillo1/Tarea2/wiki/Creaci%C3%B3n-de-base-de-datos)
* [Conectar mysql con GlassFish Server](https://github.com/hrjaramillo1/Tarea2/wiki/Conectar-mysql-con-GlassFish-Server)
* [Creación de clases entidad](https://github.com/hrjaramillo1/Tarea2/wiki/Creaci%C3%B3n-de-clases-entidad)
* [Creación de sesion beans](https://github.com/hrjaramillo1/Tarea2/wiki/Creaci%C3%B3n-de-sesion-beans)
* [Creación del cliente web](https://github.com/hrjaramillo1/Tarea2/wiki/Creación-del-cliente-web)