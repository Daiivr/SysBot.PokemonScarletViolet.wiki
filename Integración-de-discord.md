La integración de Discord requiere configuración en el Hub para que sea funcional en un servidor.
## Configuración
Cree una nueva aplicación y un bot de Discord para su servidor en el [Portal para desarrolladores](hhttps://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwiIkvHx1NvpAhUNZc0KHZtrAtkQFjAAegQIBxAC&url=https%3A%2F%2Fdiscord.com%2Fdevelopers&usg=AOvVaw0LumgydjtyvdMHMjRiLkAM) de Discord.

En la pestaña Bot, haga que su bot sea privado para evitar que otras personas lo inviten a sus servidores y usen su Switch.

* En Intentos de puerta de enlace privilegiados, habilite `Presence Intent`, `Server Members Intent` y `Message Content Intent` en la misma pestaña. 
* El token se puede obtener haciendo clic en "Restablecer token" en esta página.

![](https://user-images.githubusercontent.com/30205550/211842050-3b3deb40-b835-45b0-892a-fef7c3e46884.png)

Para invitar al Bot a su servidor, debe generar una URL OAuth2 con los permisos correctos. Haga clic en la pestaña OAuth2 en la barra lateral, haga clic en Generador de URL, seleccione `bot` en "Ámbitos" y otorgue permisos a su bot. Solo necesitará estos permisos:

* Administrar mensajes (elimina el mensaje de un usuario para ocultar su código comercial, por privacidad)
* Enviar mensajes
* Leer historial de mensajes
* Adjuntar archivos (si `convert` se usa para crear un archivo PKM)
* Embed Links (para los embeds como en `$stats`)

![](https://user-images.githubusercontent.com/30205550/211842870-2d5e7734-d9cc-49ca-8ec9-38bfa7c872c8.png)

Use la URL generada en la parte inferior para invitar a su bot a un servidor. **No otorgue otros permisos, especialmente de administrador; esto es inseguro.**

De nuevo:                                                                                                                                                     
**NO LE DEN ADMINISTRADOR A SU BOT. NO SOLUCIONARÁ EL PROBLEMA Y CAUSA MÁS PROBLEMAS.**                                                               
**NO LE DAN A SU BOT ADMINISTRADOR. NO SOLUCIONARÁ EL PROBLEMA Y CAUSA MÁS PROBLEMAS.**                                                               
**NO LE DAN A SU BOT ADMINISTRADOR. NO SOLUCIONARÁ EL PROBLEMA Y CAUSA MÁS PROBLEMAS.**
## Antes de empezar
Una vez que haya agregado su bot de Discord a su servidor, pegue su token de bot en la configuración del concentrador del programa. No comparta el token u otras personas podrán acceder a su cuenta de bot de Discord.

**CIERRE EL PROGRAMA Y VUELVA A ABRIRLO DESPUÉS DE AGREGAR SU TOKEN A LOS AJUSTES DE CONFIGURACIÓN.**

Cuando inicie sus bots a través de la GUI, se iniciará el bot de Discord.

Configure los ajustes del bot en su servidor. Si solo lo desea en algunos canales específicos, elimine todos los permisos en el rol del bot y agregue el rol solo a canales específicos. Asegúrese de no tener ningún otro rol que restrinja los permisos del bot (incluido el rol "todos") e ingrese los códigos adicionales necesarios si tiene habilitado 2FA.

**NOTA**: Reiniciar el programa no retendrá a los usuarios que se han unido a la cola.
## Solución de problemas
**No puedo ver a mi bot en mi servidor.**                                                                                                        
Asegúrese de estar buscando en un canal donde no esté restringido. Si no aparece en `Server Settings > Members`, debe crear una nueva URL de invitación e invitarla.

**El bot en mi servidor siempre está desconectado, incluso cuando inicio el programa.**                                                                
Hay algo mal con su token. Ingrese al portal de desarrollo de Discord, haga clic en `Reset Token`, copie el token en SysBot.NET y luego cierre o vuelva a abrir el programa. Asegúrese de que el token aún esté visible debajo de `Integration > Discord > Token`. No ejecute varias instancias del programa desde la misma carpeta; sobrescribirán las configuraciones de los demás.

**El bot está en línea, pero no responde a los comandos.**                                                                                       
Verifique los registros de texto en la carpeta `logs` donde tiene SysBot.exe.

* Si no ve sus comandos en los registros, entonces su bot no tiene permiso para ver el canal donde está escribiendo o no lo reconoce debido a que faltan intentos. Darle permisos en el portal de desarrollo no es suficiente si los ha anulado en su servidor.

   * Consulte la [Guía sobre la configuración de permisos](https://support.discord.com/hc/en-us/articles/206029707-Setting-Up-Permissions-FAQ) para hacerlo correctamente.
   * Puede eliminar todos los roles del canal y permitir que el rol `@everyone` tenga todos los permisos de bot necesarios para ver si el bot responde. Luego, agregue lentamente sus restricciones nuevamente.
   * Asegúrese de haberle dado las intenciones correctas (vea la parte superior de esta página).
   * Vea el servidor como su función de bot para asegurarse de que puede verlo en el canal y escribir en él.                                             
![](https://user-images.githubusercontent.com/30205550/214197588-406fa356-badf-480f-8cef-50ee3698424d.png)

* Si ve sus comandos en los registros, entonces su bot no tiene permiso para responder en el canal. Nuevamente, vea lo anterior para saber cómo agregar permisos para escribir en un canal.

* En **ChannelWhitelist**, incluya en la lista blanca los canales en los que desea que el bot tenga permiso o cambie `AllowIfEmpty` a verdadero. Puede usar `$addchannel` en el canal que se agregará para que el programa lo haga automáticamente.                                                             
![](https://user-images.githubusercontent.com/30205550/209473797-c60d5bf6-387e-4381-aa0f-363b3d1a27bc.png)

**Mi bot no reconoce correctamente a los usuarios que acaban de obtener roles en Discord.**                                                             
No tienes tus intents configuradas correctamente. Vuelva a la sección Configuración en esta página para aprender cómo configurar las intenciones en su token.
## Ajustes
* **CommandPrefix**: Se usa antes de todos los comandos. El valor predeterminado es $. Esto se puede configurar en varios caracteres, por ejemplo, `$dp` cambiaría los comandos a `$dptrade`, `$dpclone`, etc.
* **ModuleBlacklist**: Agregue los nombres de cualquier módulo que no desee cargar. Separe varios nombres de módulos con comas. Una lista completa está disponible en `$help`.
* **BotGameStatus**: Muestra el estado del bot como el juego que está jugando.
* **HelloResponse**: Respuesta personalizada para `$hi`.
* **ReturnPKMs**: Si está habilitado, el bot enviará a los usuarios un PK8 en PM cuando interactúen con las funciones del bot comercial.
* **BotColorStatusTradeOnly**: Si está habilitado, el estado de presencia del bot en Discord solo se basará en bots de tipo comercial.
* **ConvertPKMToShowdownSet**: Alterna si se responde con un Showdown Set cada vez que se carga un archivo PKM sin un comando.
* **ConvertPKMReplyAnyChannel**: Alterna si se responde con un Showdown Set en cualquier canal que el bot pueda ver, no solo en los que están en la lista blanca.
* **ReplyCannotUseCommandInChannel**: Si está habilitado, el bot les indicará a los usuarios cuándo no pueden usar un comando. De lo contrario, los ignorará.
* **AsyncCommands**: Alterne para manejar comandos de forma asincrónica o sincrónica. Se puede dejar solo.
### Configuración de funciones
![](https://user-images.githubusercontent.com/30205550/135014897-ff67cb29-d3e1-4ab5-a87c-8dbbd9410ad5.png)                                           
Estas configuraciones otorgan permisos a roles específicos en Discord. Los roles distinguen entre mayúsculas y minúsculas y deben ingresarse exactamente. Los campos de comentario e ID no se utilizan.

* **RoleCanTrade / RoleCanSeedCheck / RoleCanClone / RoleCanDump / RoleRemoteControl**: Permita que ciertos roles usen estos comandos de bot. Si AllowIfEmpty se establece en true, todos los usuarios tienen ese permiso si no se especifica ningún rol.
* **RoleSudo**: Otorga a un administrador de roles poderes sobre el bot. No se debe dar a la ligera, ya que los usuarios de sudo pueden causar daños al cambiar las configuraciones de su bot. Los usuarios de Sudo son tratados como [usuarios favorecidos](https://github-com.translate.goog/kwsch/SysBot.NET/wiki/Favored-Users?_x_tr_sl=auto&_x_tr_tl=es&_x_tr_hl=en&_x_tr_pto=nui) .
### Ajustes de usuario
![](https://user-images.githubusercontent.com/30205550/135013363-dd352760-fb52-4c0a-a6fb-4126a9f86fc3.png)                                           
Estas configuraciones otorgan permisos a usuarios específicos en Discord. Para obtener una ID de usuario de Discord, debe estar en modo desarrollador y hacer clic con el botón derecho en el nombre de un usuario para "Copiar ID". Los campos Comentario y Nombre se pueden usar para notas y no afectan la función.

* **GlobalSudoList**: Lista de ID de usuario que tienen poderes de administrador sobre el bot en todos los servidores, todos los canales, en todas partes. Active AllowGlobalSudo para habilitar esto.
   * Los usuarios se pueden agregar con el comando `$addsudo @user` o editar manualmente en la configuración.
   * Los usuarios pueden ser eliminados con el `$removesudo @user`.
* **UserBlacklist**: Lista de ID de usuario de Discord que no pueden comerciar con el bot.
   * Los usuarios también se pueden agregar con los comandos `$blacklist @user` o `$blacklistid #` en Discord o se pueden agregar manualmente.
   * Los usuarios se pueden eliminar con `$unblacklist @user` y `$unblacklistid #`.
   * Se puede ver una lista de usuarios de Discord con `$blacklistsummary`.
* **Trade > BannedIDs**: Lista de ID de Nintendo que no pueden comerciar con el bot. Esto no utiliza la ID de usuario de Discord.
   * Consulte la sección [Abuso comercial](https://github-com.translate.goog/kwsch/SysBot.NET/wiki/Trade-Abuse-Monitoring?_x_tr_sl=auto&_x_tr_tl=es&_x_tr_hl=en&_x_tr_pto=nui) para obtener más detalles.
### Configuración de canales
![](https://user-images.githubusercontent.com/30205550/135015162-0ab09efc-06fd-4eb9-88e1-0a3ab9bcd621.png)                                           
Estas configuraciones incluyen en la lista blanca canales específicos de Discord por ID para comandos y registro. Los ID de canal se pueden obtener en el modo de desarrollador, o se puede agregar un canal con el comando apropiado. Los campos Comentario y Nombre se pueden usar para notas y no afectan la función.

* **ChannelWhitelist**: Lista de ID de canales donde el bot reconoce comandos.
   * Los canales pueden incluirse en la lista blanca `$addchannel` y eliminarse con `$removechannel`.
   * Si **AllowIfEmpty** está configurado en `true`, el bot reconocerá todos los comandos en los canales que puede ver.
* **LoggingChannels**: Lista de ID de canal donde el bot publica sus registros. Si se establece en un canal público, los usuarios podrán ver los códigos de enlace. El registro excesivo limitará la velocidad de su bot durante una hora. Se recomienda usar esta función solo si no está en su PC y necesita ver qué está sucediendo.
   * Los canales de registro se pueden agregar `$loghere` y eliminar con `$logclear` o `$logclearall`.
* **TradeStartingChannels**: Lista de ID de canal donde el bot anuncia operaciones por número de ticket. Utilícelo si desea informar a los usuarios dónde se encuentran en la cola para que no tengan que enviar spam constantemente `$qs`.
   * Los canales de inicio de comercio se pueden agregar `$starthere` y eliminar con `$startclear` o `$startclearall`.
* **EchoChannels**: Lista de ID de canal donde el bot anuncia cambios de estado (p. ej., inicio, detención, inactividad, apertura/cierre de cola), coincidencias de resultados para EncounterBot, estado de inicio de redada para RaidBot y detección de abuso comercial.
   * Los canales de eco se pueden agregar `$echohere` y eliminar con `$echoclear` o `$echolearall`.

**Consulte la página del bot o `$help` con los comandos específicos para obtener más detalles.**

Al configurar las cosas (antes de presionar Inicio por primera vez), se recomienda que cierre el programa después para que se guarden sus configuraciones; no elimine el proceso (si se ejecuta bajo un depurador como Visual Studio).