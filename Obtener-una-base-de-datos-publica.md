## Configurar el apache y mysql para poder acceder desde otro equipo

Lo primero que tenemos que hacer es darle una ip estatica a nuestra maquina virtual para que no se cambie mientras la tenemos habilida como publica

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