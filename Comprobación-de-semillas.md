**Este bot solo funciona en Sword/Shield.**

Este bot se comporta de manera similar al bot Link Trade, programando una sesión comercial con el bot (a través de Link Code).

* El bot esperará hasta que el jugador muestre algo, luego saldrá de la operación.

**REQUERIDO**: Para calcular los resultados iniciales, debe colocar su plataforma específica (x64/x86) [`Microsoft.Z3.dll` y `libz3.dll`](https://github-com.translate.goog/Z3Prover/z3/releases?_x_tr_sl=auto&_x_tr_tl=es&_x_tr_hl=en&_x_tr_pto=nui) en la misma carpeta que el ejecutable. **Tome el x64**, a menos que haya compilado la compilación x86 usted mismo.

* Este es el mismo requisito que el plugin PKHeX Raid.
* Asegúrese de que ambos plugins estén desbloqueados para que el programa tenga acceso a ellos.
* Es posible que necesite el [Visual C++ Redistributable](https://translate.google.com/website?sl=auto&tl=es&hl=en&u=https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads) más reciente si todavía tiene problemas.

Los resultados de la verificación de semillas se enviarán al usuario en DM privados. El bot mostrará la semilla y los diferenciales de IV para los 5 conteos de IV perfectos posibles. Conteo IV = nivel de estrellas para dens promocionales, conteo IV = conteo de estrellas - 1 para dens regulares (mínimo 1 IV impecable).
## Ajustes
* **ShowAllZ3Results**: devuelve todas las semillas que coincidan con la propagación EC, PID e IV de un Pokémon. En algunos casos, como las incursiones de 5 estrellas promocionadas, un Pokémon puede combinar varias semillas. Los usuarios tendrán que buscar cada uno en una calculadora RNG para averiguar cuál es el correcto.
* **ResultDisplayMode**: seleccione entre 3 modos. El bot mostrará todos los marcos brillantes solicitados y los IV para cada uno.
    * ClosestOnly: Devuelve el primer cuadro brillante
    * FirstStarAndSquare: Devuelve la primera estrella brillante y cuadrada brillante
    * FirstThree: devuelve los primeros 3 fotogramas brillantes independientemente del tipo