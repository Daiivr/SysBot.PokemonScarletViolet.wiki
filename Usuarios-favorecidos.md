Las integraciones de Twitch y Discord permiten favorecer a usuarios particulares y obtener posiciones más tempranas en la cola. Twitch busca suscriptores, mientras que Discord busca roles particulares.

El programa impone valores mínimos de favoritismo para garantizar que los usuarios desfavorecidos aún se procesen. El favoritismo se activa cuando hay más de 15 usuarios en la cola. No coloca a los nuevos usuarios inmediatamente al frente, sino en una mejor posición en la fila.

**Se recomienda utilizar la configuración predeterminada con el modo Exponencial seleccionado. ¡La modificación de estos valores sin modelar las fórmulas primero puede conducir a resultados no deseados!**
## Ajustes
* **FavoredMode**: Determina cómo se calcula la posición de inserción de los usuarios favoritos. "Ninguno" evitará que se aplique cualquier favoritismo. Consulte los siguientes ajustes para obtener detalles sobre los modos "Exponente" y "Multiplicar".

* **Exponent**: Los usuarios favorecidos se insertan después de (usuarios desfavorecidos)^(exponente) usuarios desfavorecidos.

* **Multiply**: Los usuarios favorecidos se insertan después de (usuarios desfavorecidos)*(multiplicar) usuarios desfavorecidos.

* **MinimumFreeAhead**: Número de usuarios desfavorecidos que no se deben omitir.

* **Integration > Discord > RoleFavored**: Lista de roles de Discord favorecidos por el bot. Esto funciona igual que las otras configuraciones de roles de Discord. Los roles distinguen entre mayúsculas y minúsculas y deben ingresarse exactamente. 

![](https://user-images.githubusercontent.com/30205550/144611813-7207b77b-e173-4793-998b-f3fb1d852337.png)