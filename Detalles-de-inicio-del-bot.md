**Lea la sección Solución de problemas si tiene problemas para ejecutar el programa.**

**P:** _¿Necesito firmware personalizado para ejecutar esto?_                                                                                               
**R:** Si.

**P:** _¿Necesito una Nintendo switch pirateable para ejecutar esto?_                                                                                       
**R:** Si.

**P:** _¿Cómo sé si mi Nintendo Switch es hackeable?_                                                                                                       
**R:** Intente instalar el firmware personalizado: siga una guía de texto actualizada de una fuente confiable (no nos solicite un enlace, ¡puedes ser ingenioso!). Si puedes instalar un firmware personalizado, ¡entonces estás listo para comenzar!

**P:** _¿Debo ejecutar esto en EmuNAND para evitar un ban?_                                                                                                 
**R:** No, EmuNAND debe permanecer desconectado siempre y no lo necesita para SysBot.NET. Solo debes realizar funciones en línea en SysNAND/SysCFW. Conectarse a ambos es un riesgo de baneo.

**P:** _¿Necesito una copia legítima del juego para ejecutar esto?_                                                                                         
**R:** Sí, los juegos pirateados harán que tu Switch sea baneada. Debe comprar los juegos y ejecutar copias legítimas en línea.

**P:** _¿Puedo usar esto en LGPE, SM/USUM, XY/ORAS, etc.?_                                                                                                  
**R:** No, esto solo funcionara para SWSH, BDSP, LA y SV. Si un tipo de bot específico no especifica para qué juegos funciona, funcionara para todos estos juegos. De lo contrario, solo se admiten los juegos especificados.

**P:** _¿Cómo instalo esto?_                                                                                                                                
**R:** Descargue la última confirmación ([enlace a la página de descarga](https://projectpokemon.org/home/files/file/4207-sysbotnet-automatic-build/)), luego extraiga y ejecute el ejecutable. Actualmente, solo se admiten plataformas de 64 bits.


***
## Uso general del programa
Para un mejor uso de SysBot.NET, recomendamos una instalación limpia de Atmosphère en su tarjeta SD con tan pocos extras como sea necesario.
* Acople sus joycons y desactive todos los controles adicionales. También es aceptable [desconectar todos los controles por completo](https://www.nintendo.co.uk/Support/Nintendo-Switch/How-to-Delete-Pairing-from-a-Nintendo-Switch-Console-1471336.html) del menú del sistema.
* Asegúrese de que su PC esté en la misma red local que su consola sin ningún servicio VPN/DNS en ejecución. Si su enrutador es de doble banda, asegúrese de que su PC y consola estén en la misma banda. Debe tener una conexión Wi-Fi e Internet confiable, ya que el tiempo es importante para estos bots.
* Deshabilite el modo de suspensión para su consola. Instrucciones oficiales [aquí](https://en-americas-support.nintendo.com/app/answers/detail/a_id/22353/~/how-to-change-the-sleep-mode-settings). Algunos juegos permiten el uso de la palanca `Anti inactividad` que presiona `B` periódicamente.
* Requisitos actuales para Atmosphère, sys-botbase y ldn_mitm:
  * Se requiere **sys-botbase** o **USB-Botbase** para que SysBot.NET se comunique con el Switch
    * **sys-botbase**: Descargue `sys-botbase.zip` versión 2.2 desde [Releases](https://github.com/olliz0r/sys-botbase/releases/tag/v2.2) y extraiga el contenido a la raíz de su tarjeta SD. Esto se conecta en el puerto 6000. Reinicie su Switch luego.
    * **USB-Botbase**: Si no puede mantener una conexión Wi-Fi estable, considere [USB-Botbase](https://github.com/kwsch/SysBot.NET/wiki/Configuring-a-new-USB-Connection) en su lugar.
  * Se recomienda la última versión de [Atmosphère](https://github.com/Atmosphere-NX/Atmosphere/releases) y [Hekate](https://github.com/CTCaer/hekate/releases). Siga sus instrucciones de instalación.
  * Solo SWSH: [ldn_mitm](https://github.com/spacemeowx2/ldn_mitm/releases/tag/v1.14.0) permite conectarse a SWSH sin estar en línea. Es necesario para Raid Bot, una función útil para contrarrestar softbans y desconexiones en tradebots, y opcional en caso contrario. No es necesario si elige ejecutar USB-Botbase.
* Deshabilite cualquier proceso de lectura/escritura de RAM basado en CFW y trucos (por ejemplo, a través de EdiZon o Checkpoint) que puedan cambiar su RAM. Se sabe que CaptureSight y Tesla causan problemas. Muchos mods de Layeredfs caen en esta categoría.
* Todos sus archivos deben estar en algún lugar accesible para el bot. No coloque sus archivos de bot en OneDrive.

## Modo
* El modo se establece en el archivo `config.json` y determina en qué juego está ejecutando los bots.
* Para generar un archivo `config.json`, abra el programa una vez y ciérrelo. El archivo estará en la misma carpeta donde está su `SysBot.exe`. Abra el archivo en un editor de texto y edite el `Modo` para el juego que desea automatizar:
   * `1` para Espada y Escudo
   * `2` para Diamante brillante y Perla brillante
   * `3` para Leyendas: Arceus
   * `4` para Escarlata y Violeta
* Si lo hizo correctamente, el juego debería mostrarse en el encabezado como "(SWSH)", "(BDSP)", "(LA)" o "(SV)".
* No puede mezclar bots de diferentes juegos (por ejemplo, Sword y Shield pueden estar en la misma instancia del programa, Sword y Brilliant Diamond no pueden estar en la misma instancia del programa). Ejecute el bot para cada juego en una carpeta separada.
* Agregar un tipo de bot que no es compatible con el modo actual generará un mensaje de error.
## Requisitos dentro del juego
Asegúrate de que el juego esté configurado correctamente:
* Párese en el área correcta para el bot que desea ejecutar. Ciertas consideraciones se enumeran en la página asociada de la Wiki.
* Si está tratando de ejecutar un bot de tradeo, asegúrese de poder operar en línea y de haber realizado los movimientos una vez para deshacerse de las indicaciones de ayuda dentro del juego.
* Establezca su velocidad de texto en Rápido. Esta es una configuración en el juego.
* Configure su PC en el juego en la caja 1 para cualquier cosa que implique recibir Pokémons o intercambiarlos.
* Deberías estar parado en el mundo exterioro sin ningún menú del juego abierto al iniciar el bot.
* Deshabilite los controles casuales desde la configuración del juego para SWSH.
## Uso de la GUI
1. Inicie el ejecutable (.exe). Verá un programa emergente. El juego debe estar en la cabecera. Este ejemplo ya ha tenido algunos bots SWSH agregados pero no iniciados:

   ![](https://user-images.githubusercontent.com/30205550/134948552-ed5c0512-adba-4aa0-bf07-efd65a4a0047.png)

2. Agrega Pokémon a las carpetas configuradas del Hub. Las carpetas de distribution/dump se crearán automáticamente. Siempre puede cambiar la configuración a carpetas diferentes de las predeterminadas.

3. Verifique la configuración del Hub. ¡Se recomienda que cambie la configuración del código de tradeo predeterminado a algo único! Consulte las páginas individuales de esta wiki para el bot que desea configurar. Este ejemplo está configurado para el modo LA.

   ![](https://user-images.githubusercontent.com/30205550/176556605-65ff0021-5d8a-4573-aa1a-3e3e804d5fd7.png)

4. Agregue la IP/Puerto de la consola para cada bot. El puerto siempre debe ser 6000 para sys-botbase y varía para USB-botbase.

5. Haga clic en Iniciar cuando esté listo. Debería ver aparecer los datos del entrenador y la lámpara debería ponerse verde. Si la lámpara no permanece verde, lea los "Logs" en la parte superior para ver qué errores ocurrieron.

   ![](https://user-images.githubusercontent.com/30205550/134948662-cf258f2b-2325-4fb4-a500-fdd7afc97ec8.png)

6. Los bots se ejecutarán hasta que se presione Detener. Idle se puede usar para decirle a un bot comercial que complete el intercambio actual y luego no haga nada.

7. Cierra el programa. La configuración se guardará entre sesiones.

8. Nota: Algunas configuraciones se pueden cambiar durante el tiempo de ejecución, mientras que otras solo se usan durante el inicio (alto costo de inicialización).

**Nota**: Para una parada limpia (terminar la tarea actual) en lugar de una parada abrupta, mantenga presionado el control o cambie al hacer clic en el botón Detener. El bot terminará su tarea actual y pasará al estado inactivo. También puede hacer clic derecho en un bot específico y elegir "Inactivo". Si desea reiniciar, haga una parada regular, luego inicie.

Si algo aquí no se comporta como se esperaba, consulte Solución de problemas. Mire la pestaña Registros si tiene errores. El programa también crea registros de texto con más información en la carpeta de `Logs`.