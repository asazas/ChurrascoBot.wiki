Las siguientes secciones explican la funcionalidad de los distintos comandos disponibles en ChurrascoBot, además de proporcionar instrucciones para su uso.

Los comandos indicados como *exclusivos para moderadores* requieren que el usuario tenga estado de moderador o de propietario del canal en el que se use el comando. Asimismo, los comandos indicados como *solo en canal del bot* únicamente funcionan si se utilizan en el chat correspondiente al canal de Twitch que utiliza el bot.

# `!adios`

- *Exclusivo para moderadores: NO*
- *Solo en canal del bot: SÍ*

Ordenar al bot que deje de escuchar en el canal de Twitch del usuario que ejecutó el comando.

# `!borracomando [nombre_comando]`

- *Exclusivo para moderadores: SÍ*
- *Solo en canal del bot: NO*

Elimina un comando previamente creado mediante la orden `!comando`.

# `!clip`

- *Exclusivo para moderadores: NO*
- *Solo en canal del bot: NO*

Crea un clip incluyendo los últimos momentos de la transmisión en directo del canal. Solo funciona si el canal está en vivo.

# `!comando [nombre_comando] [respuesta]`

- *Exclusivo para moderadores: SÍ*
- *Solo en canal del bot: NO*

Crea un nuevo comando de texto, o edita uno existente. Si este comando se ejecuta en el chat del canal de un usuario, se añadirá únicamente para este usuario. En cambio, si se ejecuta en el chat del canal del bot, el comando será compartido para todos los usuarios que dispongan del bot en su chat. En este último caso, es necesario que el usuario que ejecuta el comando sea moderador de chat en el canal del bot.

# `!comandos`

- *Exclusivo para moderadores: NO*
- *Solo en canal del bot: NO*

Responde con una lista de comandos de texto disponibles. Esto no incluye los comandos globales: únicamente los creados mediante la orden `!comando`, bien sean exclusivos del usuario o compartidos entre todos los usuarios del bot.

# `!fernando`

- *Exclusivo para moderadores: NO*
- *Solo en canal del bot: NO*

Responde con una frase aleatoria de Fernando Almeida. Requiere que el programa `fortunes-es` esté instalado en la máquina en la que corre el bot.

# `!hola`

- *Exclusivo para moderadores: NO*
- *Solo en canal del bot: SÍ*

Hace que el bot se una al chat del canal del usuario que ejecutó el comando.