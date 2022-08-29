# Requisitos

Es necesario [Node.js 16.9.0 o superior](https://nodejs.org/es/) para poder ejecutar ChurrascoBot.

Opcionalmente, la generación de frases aleatorias del comando `!fernando` requiere que `fortunes-es` esté instalado en el entorno de ejecución del bot.

Antes de arrancar el bot, es necesario ejecutar el comando `npm install` para instalar las dependencias necesarias.

# Credenciales de autenticación de Twitch

Para que el bot pueda funcionar, es necesario obtener una serie de credenciales para poder realizar el proceso de autenticación en Twitch. Para ello, es necesario seguir los siguientes pasos:

1. Crear una nueva aplicación desde la [consola de desarrolladores de Twitch](https://dev.twitch.tv/console), iniciando sesión con la cuenta de Twitch que deseemos que sea usada por el bot. Indicar como categoría de aplicación "Chat Bot", y anotar el ID y el secreto del cliente. La URL de direccionamiento se puede dejar como `http://localhost`.

2. Pegar la siguiente URL en un navegador web:

`https://id.twitch.tv/oauth2/authorize?client_id=CLIENT_ID&redirect_uri=http://localhost&response_type=code&scope=chat:read+chat:edit+clips:edit`

Sustituir `CLIENT_ID` por el ID de cliente obtenido en la consola de desarrolladores de Twitch, y acceder a la URL resultante a través del navegador. Tras aceptar la autorización, saldrá una página de error. Anotamos el parámetro `code` que aparece en la URL de esta página.

3. Realizar una solicitud POST (se puede utilizar para ello una aplicación como por ejemplo [Insomnia](https://insomnia.rest/)) a la siguiente URL:

`https://id.twitch.tv/oauth2/token?client_id=CLIENT_ID&client_secret=CLIENT_SECRET&code=CODE_FROM_BEFORE&grant_type=authorization_code&redirect_uri=http://localhost`

Sustituir `CLIENT_ID` y `CLIENT_SECRET` por el ID y el secreto de cliente obtenidos en la consola de desarrolladores de Twitch, respectivamente. Sustituir `CODE_FROM_BEFORE` por el parámetro `code` obtenido en el paso anterior, y ejecutar la consulta.

4. Como respuesta a la solicitud POST ejecutada, deberían obtenerse, entre otras cosas, dos parámetros `access_token` y `refresh_token`. Estos son los datos que ChurrascoBot necesita para funcionar.

# Configuración

ChurrascoBot emplea dos ficheros de configuración: `config.json` y `tokens.json`. Las plantillas para estos dos archivos son `config_example.json` y `tokens_example.json`.

En `tokens.json`, deben indicarse el `accessToken` y el `refreshToken` obtenidos al generar las credenciales de autenticación de Twitch. Solo debería ser necesario hacer esto una vez, antes de la primera ejecución del bot.

En `config.json`, deben indicarse el `twitchClientId` y el `twitchClientSecret` obtenidos mediante la consola de desarrolladores de Twitch.

Adicionalmente, mediante las siguientes opciones en `config.json` se pueden configurar ciertos aspectos del comportamiento del bot:

- `dbLogging`: Si el valor de esta opción es `true`, todas las consultas y operaciones de base de datos que realice el bot quedarán registradas en la consola de comandos. Si es `false`, no se realizará este registro de operaciones.
- `botPrefix`: Prefijo para comandos del bot. El bot ignorará cualquier mensaje de chat que no comience por este prefijo.
- `commandCooldown`: Tras la ejecución de un comando, tiempo en segundos durante el que el bot ignorará cualquier otro comando que se utilice.

# Ejecución

Una vez instalados los requisitos y establecidas las claves en los archivos `tokens.json` y `config.json`, ChurrascoBot puede iniciarse mediante el comando `node index.js`.