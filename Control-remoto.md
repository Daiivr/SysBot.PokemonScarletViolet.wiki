Este bot permite a los usuarios de Discord ingresar comandos al Switch conectado. Los siguientes comandos asumen que no ha cambiado el prefijo predeterminado de `$`.

Si el tipo de bot se establece en otro bot, como un bot FlexTrade o Encounter, estos comandos aún se pueden usar con la IP local del bot al que se le solicita que ingrese el comando. Esto puede ser útil para corregir de forma remota el posicionamiento del bot.
## Comandos
* `$click <button>`: Ordena al bot que haga clic en un botón.
   * Los botones disponibles incluyen `DUP`, `DDOWN`, `DLEFT`, `DRIGHT`, `A`, `B`, `X`, `Y`, `CAPTURE`, `HOME`, `L`, `R`, `X`, `Y`, `ZL`, `ZR`, `MINUS`, `PLUS` y `LSTICK`.
   * Comandos de ejemplo: Para un bot configurado como RemoteControl, `$click A` le indica que presione el botón A. Para un bot configurado como EncounterBot con la IP local `192.168.1.10`, deberá usar `$click 192.168.1.10 A`.
* `$setstick <stick> <x value> <y value> <ms>`: Ordena al bot que empuje un palo en particular en una dirección particular durante un período de tiempo determinado.
   * Comando de ejemplo: Para un bot configurado como RemoteControl, `$setstick LEFT -19000 19000 500` hará que el personaje camine en diagonal hacia la parte superior izquierda durante 500 milisegundos. Para comandar un bot por IP, inserte la IP local inmediatamente después de `$setstick`.
* `$setscreenon <ip>` / `$setscreenoff <ip>`: Enciende/apaga la pantalla para un bot en particular por IP.