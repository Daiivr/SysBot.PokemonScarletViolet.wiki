Estos deben ajustarse si su Switch tarda más de lo habitual en hacer clic en ciertos botones. Los retrasos requeridos son muy variables debido a factores como desde dónde se carga el juego, la velocidad de la tarjeta SD, cualquier aplicación adicional y la potencia de la conexión a Internet o Wi-Fi. Restablecer la configuración del juego se puede verificar usando Raid Bot.
## Ajustes generales de tiempo extra
* **ExtraTimeLoadProfile**: Agregue tiempo adicional en milisegundos para esperar si hacer clic en un juego requiere más tiempo para que se carguen los perfiles.
* **ExtraTimeCheckDLC**: Agregue tiempo adicional en milisegundos si su juego requiere que verifique si DLC es utilizable antes de comenzar.
* **ExtraTimeLoadGame**: Agrega tiempo adicional en milisegundos para esperar después de iniciar el juego y antes de presionar A para salir de la pantalla de título. Agregue tiempo si su juego se atasca en la pantalla de título. Puede extender esto aún más si desea aumentar el intervalo entre incursiones.
* **ExtraTimeReturnHome**: Agregue tiempo adicional en milisegundos para esperar después de presionar HOME para minimizar el juego.
* **ExtraTimeCloseGame**: Agrega tiempo adicional en milisegundos para esperar después de presionar A para cerrar el juego. Agregue tiempo adicional si su Switch tarda más de 5 segundos en cerrar el juego.
* **ExtraTimeOpenBox**: Agregue tiempo adicional en milisegundos para esperar a que se abra la caja durante Link Trades. Agregue tiempo aquí si tiene problemas para detectar las solicitudes de los usuarios cuando se ofrecen demasiado rápido.
* **ExtraTimeOpenCodeEntry**: Agregue tiempo adicional en milisegundos para esperar a que se abra el teclado de entrada de código durante Link Trades. Agregue tiempo aquí si necesita más tiempo para que aparezca también la imagen de bloqueo de su transmisión.
## Ajustes de tiempo extra BDSP
* **ExtraTimeLoadOverworld**: Agrega tiempo adicional en milisegundos para esperar después de presionar A para salir de la pantalla de título. Agregue tiempo si su juego comienza a presionar comandos antes de que finalice la pantalla de carga negra.
* **ExtraTimeLeaveUnionRoom**: Agregue tiempo adicional en milisegundos para esperar después de salir de Union Room. Agregue tiempo si su juego comienza a presionar comandos comerciales demasiado pronto.
* **ExtraTimeOpenYMenu**: Agrega tiempo adicional en milisegundos para esperar después de abrir el menú Y para iniciar un comercio global. Agregue tiempo si su juego ingresa a Comercio local en su lugar.
* **ExtraTimeJoinUnionRoom**: Agregue tiempo adicional en milisegundos para esperar después de pasar el menú "Comunicando". Agregue tiempo si su juego no abre el menú de llamadas.
## Ajustes de tiempo extra de SWSH
* **ExtraTimeConnectOnline**: Agregue tiempo adicional en milisegundos para esperar justo después de hacer clic +para volver a conectarse a Y-Comm.
### Ajustes de tiempo extra de Raid Bot
* **ExtraTimeLoadRaid**: Agregue tiempo adicional en milisegundos para esperar justo después de hacer clic en la guarida, pero antes de ingresar el código de enlace. Agregue tiempo si su juego requiere más de 5 segundos para cargar la incursión.
* **ExtraTimeOpenRaid**: Agrega tiempo adicional en milisegundos para esperar justo después de "Invitar a otros". Agrega tiempo si tu juego requiere más de 7 segundos antes de que puedas bloquear a un Pokémon.
* **ExtraTimeEndRaid**: Agrega tiempo adicional en milisegundos para esperar antes de presionar INICIO y cerrar el juego. Es posible que deba agregar tiempo adicional si sus usuarios se desconectan de la redada.
* **ExtraTimeAddFriend / ExtraTimeDeleteFriend**: Agregue tiempo adicional en milisegundos para confirmar agregar o eliminar un amigo si el bot no logra agregar tantos amigos como usted designó.
## Ajustes de tiempo extra SV
* **ExtraTimeConnectOnline**: Agregue tiempo adicional en milisegundos para esperar justo después de hacer clic Lpara conectarse en línea.
* **ExtraTimeLoadPorta**: Agrega tiempo adicional en milisegundos para esperar justo después de ingresar al Poké Portal. Agregue más tiempo si su bot no llega al botón Link Trade.
## Ajustes de tiempo misceláneos
* **KeypressTime**: Establece el tiempo en milisegundos por pulsación de tecla en Cambiar menús, como al ingresar Códigos de enlace y navegar por el menú Amigos.
* **AvoidSystemUpdate**: Si está habilitado, esto realiza un ARRIBA y A adicional después de hacer clic en el juego para rechazar las actualizaciones del sistema. Esta configuración también deshabilitará los métodos de rescate si el juego no se reinicia por algún motivo, ya que el objetivo es evitar hacer clic accidentalmente en una actualización.
## Ajustes de tiempo de reconexión
* **ReconnectAttempts**: Número de veces que se intenta volver a conectar a una conexión de socket después de que se pierde una conexión. Establézcalo en `-1` paraque el programa lo intente indefinidamente.
* **ExtraReconnectDelay**: Tiempo adicional en milisegundos para esperar entre intentos de reconexión. El programa esperará de forma predeterminada 30 segundos entre intentos, por lo que establecer esto en 10000 obligaría a esperar 40 segundos en su lugar.