El bot utiliza los siguientes comandos si la integración está habilitada. Los siguientes comandos asumen que no ha cambiado el prefijo predeterminado de `$`:
## Comandos de discord
### Módulo de ayuda

* `$help`: Muestra todos los comandos de bot disponibles.
* `$help <commandname>`: Muestra la ayuda para un comando específico y enumera los argumentos/parámetros necesarios para usar ese comando
### Módulo concentrador
* `$status`: Muestra el estado del bot. Esto incluye el estado actual del bot, la cantidad de bots en el centro, la cantidad de Pokémon activos en el grupo de distribución y la siguiente persona en la cola.
### Módulo de información
* `$info`: Muestra la información del bot, incluido el propietario, el tiempo de actividad, el tiempo de ejecución y las versiones PKHeX.Corey el Auto Legality Moduso del bot.
   * Esta información es muy útil para depurar cualquier problema con el bot. Sin embargo, las versiones compiladas de un solo archivo dan como resultado fechas incoherentes para cualquier verificación de dependencia para la marca de tiempo del archivo.
   * La información también indica otra información de metadatos, como la cantidad de gremios de los que forma parte el bot, así como la cantidad de canales y usuarios activos que están en el servidor.
### Módulo de registro
* `$loghere`: Un comando de administración de bot que agrega registro al canal en el que se usó este comando. Esto imprime todos los registros en ese canal en tiempo real.
* `$loginfo`: Muestra la configuración de registro para el bot.
* `$logclear`: Borra el registro del canal en el que se usa el comando.
* `$logclearall`: Borra todas las configuraciones de registro.
### Módulo de eco
* `$echohere`: Un comando de administración de bot que agrega ecos al canal en el que se usó este comando. Esto imprime los cambios de estado del bot, así como las actualizaciones de estado de Raid Bot.
* `$echoinfo`: Muestra la configuración de eco para el bot.
* `$echoclear`: Borra los ecos del canal en el que se utiliza el comando.
* `$echoclearall`: Borra todas las configuraciones de registro.
* `$toss`: descarta una coincidencia de EncounterBot si ContinueAfterMatch está configurado en `PauseWaitAcknowledge`.
### Módulo de inicio comercial
* `$starthere`: Un comando de administración de bot que agrega inicios comerciales al canal en el que se usó este comando. Esto imprime ID de ticket para los usuarios que reciben servicios.
* `$startinfo`: Muestra la configuración de inicio comercial para el bot.
* `$startclear`: Borra los mensajes de inicio de operaciones para el canal en el que se utiliza el comando.
* `$startclearall`: Borra todos los ajustes de inicio de operaciones.
### Módulo Sudo
* `$blacklist`: No permite que una cuenta `@user` de Discord acceda al bot.
* `$unblacklist`: Elimina una lista negra de un usuario específico.
* `$blacklistid`: No permite que un usuario con ID de usuario de Discord acceda al bot.
* `$unblacklistid`: Elimina una lista negra en una ID de usuario de Discord especificada.
* `$unblacklistid`: Elimina una lista negra en una ID de usuario de Discord especificada.
### Módulo propietario
* `$addsudo`: Un comando de administrador de bot para otorgar poderes de administrador a un `@user`. Utilizar con precaución.
* `$removesudo`: Un comando de administrador de bot para eliminar los poderes de administrador de un archivo `@user`.
* `$addchannel`: Un comando de administrador de bot para incluir en la lista blanca un canal para los comandos de bot.
   * Si no hay canales en la lista blanca, el bot aceptará comandos de todos los canales en los que se encuentre. Si al menos un canal está en la lista blanca, solo respetará los canales incluidos en la lista blanca.
* `$removechannel`: Un comando de administrador de bot para quitar la lista blanca de un canal para los comandos de bot.
* `$leave`: Indica al bot que abandone el servidor actual.
* `$leaveguild <guild ID>`: Indica al bot que abandone un servidor por ID de servidor.
* `$leaveall`: Indica al bot que abandone todos los servidores.
* `$sudoku`: Finaliza el proceso del bot. Tenga en cuenta que esto no guardará ningún cambio en la configuración.
### Módulo de bots
* `$botstatus`: Un comando de administración de bots para imprimir el estado de todos los bots.
* `$botstart`: Un comando de administración de bot para iniciar un bot por dirección IP local.
* `$botstop`: Un comando de administrador de bot para detener un bot por dirección IP local.
* `$botidle`: Un comando de administrador de bot para inactivar un bot por dirección IP local.
* `$botchange`: Un comando de administración de bot para cambiar el tipo de bot comercial por dirección IP local.
* `$botrestart`: Un comando de administración de bot para reiniciar un bot por dirección IP local.
### Módulo de Verificación de Legalidad
* `$lc`: Comprueba la legalidad del archivo PKM adjunto.
* `$lcv`: Hace lo mismo que `$lc` pero da un informe detallado sobre la legalidad.
### Módulo Legalizador
* `$legalize`: Intenta legalizar el archivo PKM adjunto mediante la modificación de legalidad automática.
* `$convert`: Genera un archivo PKM legal usando un Showdown Set usando Auto-Legality Mod. Esto también requiere un argumento para la generación en el que se supone que se generará el Pokémon.
### Módulo de edición por lotes
* `$batchinfo`: Obtiene información sobre una propiedad solicitada, como Species.
* `$batchvalidate`: Comprueba si un comando por lotes es válido.
### Módulo de cola
* `$queuestatus`: Muestra al usuario su posición y la cola en la que se encuentra.
* `$queueclear`: Elimina al usuario que ingresó el comando de las colas.
* `$queueclearuser`: Un comando de administración de bot para eliminar un elemento específico `@user` de las colas.
* `$queueclearall`: Un comando de administrador de bot para eliminar a todos los usuarios de las colas.
* `$queuetoggle`: Un comando de administrador de bot para abrir o cerrar manualmente la cola.
* `$queuemode`: Un comando de administración de bot que cambia la forma en que se controlan las colas (manual/umbral/intervalo).
* `$queuelist`: Un comando de administrador de bot para enumerar todos los usuarios en las colas.
### Módulo Batch 
* `$batchinfo`: Muestra el tipo de datos para un campo específico. Por ejemplo, `$batchinfo OT_Name` mostrará que esto es una variable.
* `$batchvalidate`: Valida un comando por lotes. Por ejemplo, `$batchvalidate =Gen7=True` le dirá que esta es una línea de lote válida.
### Módulo de ping
* `$ping`: Hace que el bot responda con `Pong!` para mostrar que se está ejecutando.
### Módulo Hello
* `$hello`: hace que el bot responda con un saludo personalizable.
### Módulo Pool
* `$poolreload`: Este es un comando de administrador de bot para recargar el grupo de distribución desde la carpeta de distribución establecida. Permite agregar archivos PK8 sin un reinicio completo.
* `$poolcount`: Muestra el recuento de archivos de Pokémon en el grupo aleatorio.
### Módulo de comercio
* `$trade`: Hace que el bot le intercambie el archivo PKM proporcionado o el conjunto de confrontación al agregarlo a la cola. Esto puede convertir archivos de generaciones anteriores a la generación 8.
* `$tradelist`: Un comando de administración de bot para verificar los usuarios de la cola comercial actual.
* `$bantrade <ID> "Comment"`: Un comando de administrador de bot para prohibir a un usuario por ID de Nintendo. La identificación se puede encontrar en los registros o en los ecos cuando se detecta abuso comercial, si la configuración está habilitada.
* `$tradeuser`: Un comando de administrador de bot para intercambiar un PK8 proporcionado a otro usuario.
### Módulo de comprobación de semillas
* `$seedcheck`: Agrega usuarios a la cola para que puedan verificar su semilla de incursión.
* `$seedlist`: Un comando de administrador de bot para verificar los usuarios actuales de la cola de verificación de semillas.
* `$findfram`e: Muestra los resultados de una semilla de Raid Den determinada.
### Módulo de clonación
* `$clone`: Agrega usuarios a la cola para que puedan clonar un Pokémon.
* `$clonelist`: Un comando de administración de bot para verificar los usuarios actuales de la cola de clonación.
### Módulo Dump
* `$dump`: Agrega usuarios a la cola para que puedan volcar Pokémon.
* `$dumplist`: Un comando de administración de bot para verificar los usuarios actuales de la cola de volcado.
### Módulo de control remoto
* Consulte la página del bot [de control remoto](https://github-com.translate.goog/kwsch/SysBot.NET/wiki/Remote-Control?_x_tr_sl=auto&_x_tr_tl=es&_x_tr_hl=es&_x_tr_pto=wapp).
## Comandos de twitch
La mayoría de estos comandos son versiones similares o más limitadas de los comandos de Discord. Encuentre el comando correspondiente en la lista anterior para obtener más detalles.
### Comandos de usuario
* `$trade`: Igual que para Discord pero solo acepta Showdown Sets.
* `$ts`: Igual que `$queuestatus`.
* `$tc`: Igual que `$queueclear`.
* `$code`: Da a un usuario en cola su código comercial.
### Comandos de administración de bots
* `$tca`: Igual que `$queueclearall`.
* `$pr`: Igual que `$poolreload`.
* `$pc`: Igual que `$poolcount`.
* `$tt`: Igual que `$queuetoggle`.
* `$tcu`: Igual que `$queueclearuser`.

Nota: A medida que SysBot.Pokemon crece y evoluciona, la lista anterior puede estar desactualizada o incompleta. Se recomienda usar el comando `$help` para ver los comandos disponibles actualmente, o simplemente ver el código fuente para ver qué hay disponible.