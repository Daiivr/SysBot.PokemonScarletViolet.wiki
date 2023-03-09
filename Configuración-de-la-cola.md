## Modo flexible 
1. El modo **Weighted** le permite asignar un peso personalizado a cada tipo de cola. Esto le permite especificar cuánto desea que la cantidad de personas en la cola y cuánto tiempo esas personas hayan esperado para importar cuando el bot decida la siguiente cola para procesar.
2. El modo **LessCheatyFirst** va en el orden SeedCheck, Clone, Dump y Link Trade. La idea es menos popular y los modos más rápidos deben procesarse primero.
## Modo de cambio de cola
El programa puede abrir y cerrar automáticamente la cola.

1. **Threshold**: La cola se cerrará cuando la cantidad de usuarios en la cola alcance el valor de umbral máximo. La cola se abrirá una vez que la cantidad de usuarios en la cola disminuya al valor de umbral mínimo.
2. **Interval**: La cola se abrirá durante un período de tiempo específico y permanecerá cerrada durante otro período de tiempo antes de volver a abrirse.
3. **Manual**: Los usuarios de Sudo pueden abrir o cerrar manualmente la cola con $tt. De lo contrario, la cola no se abrirá ni se cerrará.

Nota: si el modo se establece en Threshold o Interval, el bot abrirá automáticamente la cola si se cumplen las condiciones, incluso si un usuario sudo la cierra manualmente.
### Ejemplo de configuración de FlexTrade
Puede ajustar los pesos de las colas para personalizar cómo se priorizan los usuarios:

1. Primero en llegar, primero en ser atendido:
   * Establezca los pesos de recuento en cero, establezca el modo de peso en Añadir y establezca los pesos de tiempo en el mismo valor.
2. La cola más grande primero: establezca los pesos de recuento en el mismo valor y establezca los pesos de tiempo en cero.
   * Mezcla y combina los pesos como mejor te parezca. El valor predeterminado es 100 para el conteo y 1 para el tiempo.

Nota: Los usuarios con permiso sudo tienen mayor peso y se procesarán primero. No se recomienda dar sudo, excepto para realizar pruebas, ya que los usuarios de sudo tienen poder sobre su bot.