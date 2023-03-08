`SysBot.Pokemon` La configuración de se divide en múltiples clases, organizadas por su función general. Cuando hace clic en la fila de una configuración, el panel inferior le dará una descripción de lo que controla la configuración.
## General
Si no puede lograr que una configuración se "guarde", reinicie el programa o elimine / vuelva a agregar el bot.

* La mayoría de las configuraciones se pueden cambiar mientras el programa se está ejecutando, lo que permite pequeños ajustes de comportamiento sin detener a los bots. Ejemplos incluyen:
   * Alternar la capacidad de los usuarios para unirse a la cola
   * Cambiar cuándo la cola se cierra/abre automáticamente
   * Carpeta de donde tirar cosas
* Algunas configuraciones solo se verifican cuando el programa se inicia por primera vez, generalmente para una configuración de computación intensiva. 
Ejemplos incluyen:
   * Datos falsos del entrenador utilizados para generar nuevos archivos `PKM` a partir de un archivo `ShowdownSet`. Para TID/SID falsos, necesitamos los valores de 16 bits en lugar del estilo TID de 6 dígitos de los juegos actuales. Pase el cursor sobre el TID/SID en PKHeX para obtener la representación de estilo antiguo (16 bits).
   * Condiciones de parada (para carga en IVs).

Las configuraciones se guardan cuando presiona Inicio y también se guardan cuando cierra el programa. Los valores se guardan en `config.json`.

* Eliminar la configuración hará que el programa regenere la configuración predeterminada la próxima vez que se abra.
* En general, los archivos de configuración son compatibles para futuras actualizaciones. Sin embargo, algunas configuraciones pueden olvidarse/restablecerse, por lo que si nota que las cosas se comportan mal, vuelva a verificar su configuración para esa función.
## Ajustes
Estas son configuraciones que se aplican a múltiples bots y pueden estar dispersas por el Hub.

* **AntiIdle**: El bot presionará `B` periódicamente para evitar que Switch entre en modo de suspensión. También puede deshabilitar la suspensión a través de la configuración de Switch.
* **ScreenOff**: Cada bot tiene esta configuración, que apaga la pantalla cuando se inicia el bot y vuelve a encenderla cuando se detiene.
* **EmitCountsOnStatusCheck**: Cuando está habilitado, los recuentos del bot se mostrarán en `$status`.
## Debug
* **SkipConsoleBotCreation**: Los bots no se iniciarán si están habilitados. Esto se puede usar para probar la integración con Twitch, Discord, etc.