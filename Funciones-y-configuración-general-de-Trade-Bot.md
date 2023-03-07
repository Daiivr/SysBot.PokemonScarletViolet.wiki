SWSH es compatible con todos los tipos de bots.                                                                                                         
BDSP admite Link Trade y Dump.                                                                                                                            
LA es compatible con Link Trade, Clone y Dump.                                                                                                            
SV es compatible con Link Trade, Clone y Dump.

**Los bots de tradeo solo operan en línea; No se admite el comercio local/LAN.**
## Bots de tradeo
El bot realiza intercambios separados por cola. La cola de verificación de semillas está separada de la cola de comercio y los bots solo procesan la cola a la que están asignados. Si el bot se asigna como FlexTrade, procesará todas las colas asignadas por su peso.

El bot enviará mensajes privados a los usuarios cuando sea su turno de ser procesado.

1. **Surprise Trade**: El bot realiza intercambios sorpresa de archivos PKM de la carpeta Distribución.
2. **Link Trade**: El bot realiza intercambios en conexion desde un conjunto de Showdown o un archivo.
3. **Seed Check**: El bot echa un vistazo a un Pokémon ofrecido y luego calcula la semilla de incursión para el abuso de Max Raid Den RNG.
4. **Clone**: El bot intercambia para copiar un Pokémon ofrecido y luego intercambia el clon cuando el jugador cambia el Pokémon ofrecido.
5. **Dump**: El bot intercambia para volcar todos los Pokémon ofrecidos y sus verificaciones de legalidad en los mensajes directos del usuario que solicitó el intercambio.
6. **Flex**: El bot procesará cualquier cosa en las colas Seed Check -> Clone -> Dump -> Link Trade. La prioridad de las colas se puede ajustar con [Configuración de cola](https://github.com/kwsch/SysBot.NET/wiki/Queue-Settings).
   * Maneja todas las colas en lugar de ser asignado a una sola cola.
7. **Distribution**: No es un bot seleccionable. Si **DistributeWhileIdle** está habilitado, un bot comercial intercambiará Pokémon desde la carpeta Distribución según la configuración en **Distribución**.

Puede programar intercambios a través de Discord/Twitch. YouTube tiene cuotas de mensajes muy restringidas y solo se puede usar para distribución.

Para los bots comerciales, se recomienda usar el bot Flex, ya que manejará todo tipo de comercio. Para obtener información sobre cómo configurar el comercio Flex, consulte el tema de la wiki asociado.
## Requisitos dentro del juego
* SWSH: debe haber obtenido acceso a Y-Comm, lo que sucede después de obtener su Dynamax Band.
* BDSP: debes tener acceso al menú Y para Union Room, que ocurre después de derrotar al Oreburgh Gym y visitar el nivel inferior del Pokémon Center. Solo se puede acceder a este menú cuando se está al aire libre. Debes estar en el Cuadro 1. Puede ayudar con los tiempos de carga pararse en un mapa más pequeño, como la Ruta al sur de Ciudad Jubilife, Ciudad de Hojas Gemelas o Ciudad Celestial.
* LA: Debes estar frente a Simona (fuera de los campos de entrenamiento) y poder hablar con ella. Si no ha llegado al final del juego, Dialga/Palkia con la información de entrenador de su archivo guardado no se puede intercambiar.
* SV: Deberías estar parado en el mundo exterior. Para minimizar los tiempos de carga del menú, elija un lugar que no tenga muchos objetos. Guardar una vez que esté posicionado.
     * Evita las ciudades y los Centros Pokémon.
     * La playa donde luchas por primera vez con Nemona es una buena opción temprana.
     * Un método es navegar lo más lejos posible en el océano y luego apuntar a tu personaje hacia el borde del mapa.
* Asegúrese de que puede operar en línea y de haber realizado los movimientos una vez para deshacerse de las indicaciones de ayuda.
## Recuperación de softban
Si una operación se desconecta en el momento equivocado, se puede aplicar un softban a ambos operadores. Esto suele ser una espera de 30 minutos antes de que cualquiera de los usuarios pueda operar nuevamente. SysBot.NET puede detectar y eliminar softbans automáticamente en todos los juegos excepto Scarlet/Violet.

* Si se conecta con sys-botbase y ejecuta SWSH, debe instalar [ldn_mitm](https://github.com/spacemeowx2/ldn_mitm/releases) para permitir que el bot controle su Switch una vez que el juego esté fuera de línea. Esto no es necesario para USB-Botbase o cualquier otro juego.
* Si tiene problemas para volver al juego (por ejemplo, se queda atascado en el menú DLC o en la pantalla de título), asegúrese de ajustar la configuración de tiempo extra. Restablecer la configuración del juego se puede verificar usando Raid Bot.
* Los softbans de escarlata/violeta son del lado del servidor, por lo que las únicas opciones son esperar 30 minutos o cargar otro archivo guardado.
## Configuración del bot de tradeo
* **TradeWaitTime**: Ajusta la cantidad de segundos que el bot espera a que un entrenador lo encuentre. El valor predeterminado es 30 segundos.
* **MaxTradeConfirmTime**: Cantidad máxima de tiempo en segundos para continuar presionando A para bloquear un intercambio antes de intentar salir al supramundo. Aumente este tiempo si usted o sus usuarios tienen una conexión lenta y el proceso tarda mucho después de la confirmación.
* **MinTradeCode / MaxTradeCode**: El rango de códigos de enlace que usa el bot. Establézcalos en el mismo valor si desea utilizar el mismo código de enlace cada vez. Si ingresa un número de menos de 8 dígitos, el bot agregará ceros iniciales.