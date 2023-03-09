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