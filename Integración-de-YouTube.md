**NOTA : La integración de YouTube solo admite operaciones de distribución, no solicitudes personalizadas**. Esto se debe a que: 
1. Los bots de YouTube tienen una velocidad limitada extremadamente rápido y no se pueden usar durante largos períodos de tiempo, incluso como bots de distribución únicamente. 
2. Los susurros no existen, por lo que todos los códigos comerciales son públicos y fáciles de atacar para otros. . El soporte para esta integración es experimental en el mejor de los casos.
## Configuración
Cree una nueva aplicación de bot de YouTube en el Portal para desarrolladores de Google. Puede crear credenciales de autorización (OAuth 2.0) para su bot siguiendo la guía [aquí](https://developers.google.com/youtube/registering_an_application). Cree credenciales de OAuth 2.0 únicamente. Esto es necesario para la configuración del concentrador. Anote el `Client ID` y el `Client Secret` que obtiene después de crear una aplicación.
## Antes de empezar
Pegue su Bot `Client ID` y `Client Secret` en la Configuración de Hub para YouTube.

Ingrese el suyo propio `Channel ID` en la configuración del concentrador. Para encontrar el ID de canal de su propio canal, siga las instrucciones que se indican [aquí.](https://support.google.com/youtube/answer/3250431?hl=en)

Siga las [instrucciones para configurar un bot de distribución](https://github.com/Daiivr/SysBot.PokemonScarletViolet/wiki/Distribuci%C3%B3n) .

Cuando inicie sus bots a través de la GUI, se iniciará el bot de YouTube.
## Ajustes
### Configuración de inicio (obligatorio)
* `ClientID`: ID de cliente de las credenciales de la aplicación OAuth 2.0.
* `ClientSecret`: Cliente secreto de las credenciales de la aplicación OAuth 2.0.
* `ChannelID`: Su propia ID de canal para que el bot envíe mensajes.
* `CommandPrefix`: Prefijo para los comandos del bot. El valor predeterminado es `$`.
### Ajustes de funcionamiento (opcional)
* `MessageStart`: Mensaje que se envía después de la cuenta atrás para operar.
* `SudoList`: Lista de nombres de usuario que tienen poderes de administrador sobre el bot en el chat de YouTube.
* `UserBlacklist`: Lista de nombres de usuario que no pueden comerciar con el bot separados por comas.
## Comandos
### Comandos Sudo
Los siguientes comandos asumen que el prefijo es `$`

* `$pr`: Recarga el grupo de distribución después de cambiar Pokémon en la carpeta de distribución. Solo usuarios de Sudo.
* `$pc`: Devuelve el número de Pokémon en el grupo de distribución.

Le recomendamos que cierre el programa (antes de ejecutar el bot por primera vez) después de ingresar su configuración para que se guarde. No elimine el proceso si se ejecuta bajo un depurador como Visual Studio.