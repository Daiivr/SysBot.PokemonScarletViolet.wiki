**Este bot solo funciona en Sword/Shield.**
## Configuración
Esto se encuentra en la sección FossilSWSH del Hub.

* **Species**: La especie fósil que desea que el bot reviva. Lo mejor es tener solo las piezas para del que quiere para reducir los clics en los botones.
* **InjectWhenEmpty**: Le dice al bot que restablezca su inventario al estado en el que se encontraba cuando el bot se inició por primera vez. Esto da como resultado que el bot siempre tenga acceso a los fósiles cuando se agote. Si esta opción está deshabilitada, el bot dejará de funcionar una vez que se agoten todas las piezas fósiles.
* **ContinueAfterMatch**: Configuración para decirle al programa qué hacer cuando se encuentra una coincidencia.
   * `StopExit`: Detener al encontrar una coincidencia.
   * `PauseWaitAcknowledge`: Espere a que el usuario responda en Discord. Escribir `$toss` omitirá la coincidencia y continuará buscando.
   * `Continue`: continúe buscando incluso si se encuentra una coincidencia.
* Configure sus [condiciones de parada](https://github-com.translate.goog/kwsch/SysBot.NET/wiki/Stop-Conditions?_x_tr_sl=auto&_x_tr_tl=es&_x_tr_hl=en&_x_tr_pto=nui) para decirle al bot a qué tipo de Pokémon debe apuntar.
* Si se agrega a Discord, el bot se puede configurar para enviar coincidencias a los canales de eco. Consulte [Integración de Discord](https://github-com.translate.goog/kwsch/SysBot.NET/wiki/Discord-Integration?_x_tr_sl=auto&_x_tr_tl=es&_x_tr_hl=en&_x_tr_pto=nui) para saber cómo configurar esto.
## Configuración del juego
1. El bot recibirá fósiles en el primer espacio de tu primera caja. TEN TU EQUIPO COMPLETO. Si esta ranura está ocupada, el bot descargará el Pokémon en la carpeta "save".
2. La configuración "Enviar Pokémon a la caja" debe estar habilitada.
3. La configuración de apodos para Pokémon debe estar deshabilitada.
4. La velocidad del texto debe establecerse en "Rápido".
5. Tu personaje debería poder hablar con el reanimador de fósiles (el ejemplo se muestra a continuación).
![](https://camo.githubusercontent.com/d80d010222acaa8f53f06f7e808d7bfa0852d79a56001225c8b1f2f637fbd5df/68747470733a2f2f692e696d6775722e636f6d2f4f344455744a632e706e67)