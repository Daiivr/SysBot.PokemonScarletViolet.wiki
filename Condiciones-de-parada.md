Estas configuraciones deben configurarse para Fossil Bot, Egg Bot y Encounter Bot para decirle al bot cuándo ha encontrado su objetivo. Es su responsabilidad asegurarse de que esta configuración tenga sentido para lo que está buscando.

* **StopOnSpecies**: Detente solo en Pokémon de una especie en particular. Si se establece en "None", no verificará especies en absoluto.
* **TargetNature**: Deténgase solo en Pokémon con una naturaleza específica. Si se establece en "Random", permitirá cualquier naturaleza.
* **TargetMinIVs / TargetMaxIVs**: Le permite especificar los IV mínimos y máximos que desea que busque el bot. Al definir un margen, utilice "x" para los IV no marcados y "/" como separador. De forma predeterminada, TargetIVs está vacío y el bot no verificará ningún IV.
* **ShinyTarget**: Le permite especificar el tipo de brillante para detenerse. "DisableOption" ignora el estado brillante.
* **MarkOnly**: Solo se detiene en Pokémon con una [marca](https://translate.google.com/website?sl=auto&tl=es&hl=en&u=https://bulbapedia.bulbagarden.net/wiki/Mark) si se establece en "true".
* **UnwantedMarks**: Lista de marcas a ignorar, separadas por comas. Esta debe ser una lista que distinga entre mayúsculas y minúsculas de nombres de marcas separados por comas como `Fishing Mark, Uncommon Mark, Dawn Mark`. Reinicie el programa después de agregar su configuración.
* **CaptureVideoClip / ExtraTimeWaitCaptureVideo**: Si está habilitado, el bot mantendrá Capture para grabar un videoclip de 30 segundos cuando encuentre un objetivo. Ajusta el tiempo en milisegundos si quieres que espere más después de un partido. Tenga en cuenta que muchos encuentros se detectan antes de que el Pokémon sea visible en la pantalla.
* **MatchShinyAndIV**: Si se establece en "true", el bot solo se detendrá si el encuentro coincide con TargetIvs y ShinyTarget. De lo contrario, se detendrá si alguno de ellos coincide. Esto es útil si estás de acuerdo con IV específicos o cualquier brillo con cualquier IV, pero no necesariamente quieres ambos en el mismo Pokémon.
* **MatchFoundEchoMention**: Si no está vacío, se antepondrá a la notificación "Resultado encontrado" para las alertas de eco para quien se especifique. Para Discord, use `<@userIDnumber>` para una mención.

Además, los bots Fossil, Egg y Encounter tienen una configuración **ContinueAfterMatch** que controla el comportamiento cuando se encuentra una coincidencia. Si se establece un canal de eco, los partidos se anunciarán allí.

* **Continue**: El bot sigue buscando. Ten en cuenta que esto solo es útil para los bots que generan Pokémon completamente formados, como Fossil y Egg.
* **PauseWaitAcknowledge**: El bot hace una pausa y espera instrucciones.
   * El comando `$toss` se puede utilizar para descartar una coincidencia y continuar la búsqueda.
* **StopExit**: El bot deja de buscar por completo y se desconecta hasta que se vuelve a iniciar.