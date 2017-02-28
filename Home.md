# Construcción de una aplicación

## ¿Qué requisitos tiene que cumplir una aplicación para poder probarse?

La aplicación en cuestión debe poder soportar un chat en el que varios usuarios puedan comunicarse entre si. 

Requiere lanzar la aplicación como un servidor que escuche de un puerto concreto y ofrecer una conexión WebSocket sobre la dirección '/chat'.

### Primera conexión

El cliente, al establecer la conexión enviará sus datos en un string, que podrá formatearse a JSON y tiene la siguiente estructura:

```json
{
  "name": "MyName",
  "chat": "MyRoom"
}
```

La aplicación debe almacenar estos datos junto a la conexión websocket, de forma que queden "registrados".

### Gestión de mensajes

Una vez se ha establecido la conexión y se ha mandado el mensaje de inicialización, el cliente enviará mensajes a la aplicación, de nuevo como un String, que se podrá formatear a un JSON con la siguiente estructura:

```json
{
  "name": "MyName",
  "chat": "MyRoom",
  "message":"MyMessage"
}
```

Este mensaje debe ser reenviado por la aplicación a todos los usuarios cuya sala de chat sea la misma que la del mensaje.

**IMPORTANTE**: No debe confundirse un mensaje de chat con un mensaje de conexión, la forma de diferenciarlos es por la existencia o no de la clave `"message"` en el JSON.

### Desconexión

La aplicación debe gestionar la desconexión de usuarios, de forma que cuando un usuario se desconecta, este debe eliminarse de la aplicación para que no se le reenvíen mensajes.

### Opcionales

Aunque las pruebas que se realizan no lo requieren, la aplicación puede impedir que dos usuarios con el mismo nombre puedan conectarse (independientemente del chat al que pertenezcan). En caso de que ya exista el usuario debería enviar un mensaje de vuelta al cliente tal y cómo se muestra a continuación:

```json
{
   "type": "system",
   "message": "A user with that name already exists"
}
```

Además, y de cara a probar rápidamente el correcto funcionamiento de la aplicación, puede ofrecerse un cliente http que permita realizar la conexión desde el navegador. La plantilla de este cliente puede encontrarse [aquí](https://github.com/Maes95/TFG-WebChat/wiki/Chat-Client-HTML)

## ¿Cómo incluyo una aplicación en una comparativa?

**WebChatTest** contiene un archivo de configuración disponible en `WebChatTest/src/main/resources/config.json` con el siguiente aspecto:

```json
{
    "apps" : [
        // Ejemplo de aplicación local
        {
            "name" : "NodeJS",
            "commands" : "node app.js",
            "port" : 8080,
        },
        // Ejemplo de aplicación remota
        {
            "name" : "Vert.x",
            "address" : "192.168.1.45",
            "port" : 5000,
        }
    ],
    "chats": [
        {
            "numChats": 1,
            "users": [10, 20, 30, 40, 50, 60]
        }
    ]
}
```

Nuestra aplicación se incluirá como un nuevo objeto a "apps", cuyo formato se define en la siguiente tabla:

| Propiedad  | Valor      | Obligatorio | Por defecto    | Explicación |
| ---------- | ---------- | ----------  | ----------     | ----------  |
| name       | String     |     Si      |      -         | Nombre de la aplicación |
| commands   | String     |     No      |      -         | Comando(s) que lanzan la aplicación  |                         
| port       | Number     |     No      |    9000        | Puerto en el que escucha la aplicación           |
| folderName | String     |     No      | name+"-WebChat"| Nombre de la carpeta donde se encuentra la aplicación|
| address    | String     |     No      |  127.0.0.0     | Dirección IP del host de la aplicación |
| delay      | Number     |     No      |   10000        | Tiempo (en ms) que se espera a que arranque la aplicación|
| remote     | Boolean    |     No      |  false         | Indica si la máquina corre en remoto |
| pid        | Number     |     No      |      -         | PID del proceso |


### Aplicaciones locales

Son las aplicaciones lanzadas por `WebChatTest`

* El proyecto de la aplicación debe encontrarse en el mismo directorio que la aplicación que realiza las pruebas, WebChatTest.

* **Es obligatorio** especificar los comandos de arranque de la aplicación. 

* No debe sobrescribirse la dirección.

### Aplicaciones remotas

Son las aplicaciones NO lanzadas por `WebChatTest`

* **Es obligatorio** que especifique el parámetro `remote` a true.

* **Es obligatorio** que especifique la dirección dónde se ejecuta, a no ser que corra en la misma máquina.

* No es necesario, por tanto, especificar los comandos de arranque ni la carpeta de la aplicación. El retraso es fijo para las aplicaciones remotas (0 ms).

* Si la aplicación corre en la misma máquina y se quieren obtener las medidas de rendimiento, es necesario incluir en la configuración su `pid`

## ¿Cómo pruebo mi aplicación?

Una vez hayas construido tu aplicación y la hayas incluido correctamente en la configuración, solo tendrás que lanzar la aplicación de pruebas:

```sh
$ cd WebChatTest
$ mvn test
```
