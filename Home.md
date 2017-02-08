# Construcción de una aplicación

## ¿Qué requisitos tiene que cumplir una aplicación para poder probarse?

La aplicación en cuestión debe poder soportar un chat en el que varios usuarios puedan comunicarse entre si. Por lo tanto, requiere lanzar la aplicación como un servidor que escuche de un puerto concreto y ofrecer una conexión WebSocket sobre la dirección '/chat' en el mismo puerto.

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

Además, y de cara a probar rápidamente el correcto funcionamiento de la aplicación, puede ofrecerse un cliente mediante http

## ¿Cómo incluyo una aplicación en una comparativa?
