Estos ajustes controlan cómo Auto-Legality Mod (ALM) genera Pokémon. Las reglas básicas para ALM se cubren con más detalle en la Wiki de PKHeX-Plugins en [¿Cómo funciona la modificación de legalidad automática (ALM)?](https://github-com.translate.goog/architdate/PKHeX-Plugins/wiki/How-does-Auto-Legality-Mod-(ALM)-work%3F?_x_tr_sl=auto&_x_tr_tl=es&_x_tr_hl=en&_x_tr_pto=nui)
## Datos de entrenador personalizados
* Consulte la página de Mod de legalidad automática sobre [el uso de datos de entrenador personalizados](https://github-com.translate.goog/architdate/PKHeX-Plugins/wiki/Trainer-Data?_x_tr_sl=auto&_x_tr_tl=es&_x_tr_hl=en&_x_tr_pto=nui).

* Una vez que haya creado una carpeta de archivos pkm, coloque la ruta a la carpeta en el campo **GeneratePathTrainerInfo**. Necesitas datos de entrenador para CADA juego si quieres asegurarte de que cualquier Pokémon generado tenga los detalles de entrenador que proporcionas.

* Puede especificar su propio OT, TID y SID en la configuración del bot. Estos no serán específicos del juego.

   **GenerateTID16** y **GenerateSID16** deben ser números de 5 dígitos que se ven en PKHeX al pasar el cursor sobre la información del entrenador.  
   TID16: 
   15040 y SID16: 18831 en este ejemplo. Los Pokémon Gen 1-6 tendrán TID: 15040 y Gen 7+ tendrán TID: 123456.                                                                                                               
   ![](https://user-images.githubusercontent.com/30205550/215219016-459cd68b-789d-42d6-8eed-a5186488627d.png)