Se puede usar USB-Botbase en lugar de sys-botbase si tiene problemas para mantener una conexión Wi-Fi estable. Tenga en cuenta que el Wi-Fi puede ser inestable incluso si su velocidad de Internet es excelente.

## Importante
Debe seguir cada paso **EXACTAMENTE EN EL ORDEN CORRECTO**. No te saltes ningún paso. Si te pierdes o olvidad lo que hiciste, desinstale lo que ha instalado y comience de nuevo.

## Configuración
Para usar USB-Botbase:

1. Descarga [usb-botbase.7z](https://github.com/Koi-3088/USB-Botbase/releases/tag/v2.2-usb-fix) desde el fork de Koi-3088.
2. Descargue y use [Zadig](http://www.unitrunker.com/zadig.html) para instalar el controlador libusbK para su Switch.
3. Descargue e instale los [filtros libusb](https://www.mediafire.com/file/wdx5lu4c37sm1cv/libusb-win32-devel-filter-1.2.6.0.exe/file).
4. Copie el contenido del archivo `usb-botbase.7z` extraído a la raíz de su tarjeta SD. La carpeta de `atmosphere` debe copiarse donde vea una carpeta de `atmosphere` existente en la raíz. Busca en tu tarjeta SD el directorio `atmosphere/contents/430000000000000B` para comprobar que lo has hecho correctamente.
![](https://user-images.githubusercontent.com/30205550/215216731-3876371f-e700-44ae-a1e3-424332d1b317.png)
5. Vuelve al payload, vuelve a uniciar en Atmosphere.
6. Conecte su Switch mediante un cable USB a su computadora. Espere hasta que el JoyCon derecho parpadee en azul para indicar que USB-Botbase se ha inicializado. (Si no parpadea en azul, no ha instalado USB-Botbase correctamente. Intente el paso 4 nuevamente).
7. Abra Zadig, haga clic en "Options" -> "List all devices".
8. Seleccione "Nintendo Switch", elija libusbK, haga clic en "Replace/Reinstall". Su controlador ahora debería ser libusbK en lugar de WinUSB.
9. Abra el asistente de filtro libusb, haga clic en "Install a device filter", seleccione su Nintendo Switch.
10. En su computadora, vaya a `Start > Device Manager`, desplácese hacia abajo hasta que vea `libusbK Devices`, haga clic con el botón derecho en su dispositivo, seleccione `Properties` y tome nota de su puerto USB sin los ceros iniciales. Esto debe agregarse a la configuración al configurar un bot.

Nota: si solo usa USB-Botbase en lugar de sys-botbase, se recomienda eliminar ldn_mitm. Este módulo de sistema no es necesario ya que es para comunicaciones Wi-Fi.
## Solución de problemas
Si tiene un problema, es probable que no haya seguido todos los pasos en el orden correcto.

Comience abriendo Zadig y mirando lo que muestra.
1. **No hay un ícono de embudo debajo de la flecha verde**.                                                                                             
   No tiene un filtro libusb instalado (Paso 3). Abra el asistente del filtro libusb e instálelo.
![](https://user-images.githubusercontent.com/30205550/190838481-119443e4-f401-4813-86d2-6291a463eae0.png)

2. **El controlador se muestra como "WinUSB".**                                                                                                         
   No ha instalado el controlador libusbK (Paso 6-7). Asegúrese de estar usando USB-Botbase, luego arranque en sysNAND con Atmosphere. Conecte un cable USB y espere hasta que el JoyCon derecho parpadee en azul. Instale el controlador.

3. **USB ID muestra 2000 en lugar de 3000.**                                                                                                       
   Instaló el controlador libusbK sin USB-Botbase inicializado o está utilizando sys-botbase. Elimine los filtros libusb, vuelva al controlador WinUSB, reinicie su Switch y luego regrese al Paso 3.                                                                                                            
![](https://user-images.githubusercontent.com/30205550/190838307-287ae9e6-fee7-45d5-9cd5-6047d8718c86.png)

4. **Mi Switch sigue descargándose.**                                                                                                               
   Debido a cómo funciona el USB, necesita un puerto de datos USB capaz de suministrar 1,5 A sobre 5 V (7,5 W). En otras palabras, su computadora debe tener un puerto USB-C nativo o debe usar un concentrador USB con alimentación.

5. **Mi Switch no aparece en el Administrador de dispositivos**.                                                                                 
   Asegúrese de que su Switch esté encendido, no inactivo, y que esté utilizando un cable USB-A a USB-C compatible o un cable USB-C a USB-C.

No, no funcionará con el dock de la Nintendo Switch.
No, varios adaptadores USB-A a USB-C no funcionarán. Solo puertos nativos y concentradores alimentados compatibles.
## No puedo conseguir  que nada aquí funcione.
* Si esto aún no resuelve su problema, acceda al enlace del ALM Discord en la [página principal](https://github.com/kwsch/SysBot.NET) del repositorio. Muestre los resultados de los pasos anteriores cuando solicite ayuda. Esto significa mostrar fotos/capturas de pantalla, no solo decirnos en un texto que todo está bien.
* Puedes desbloquear el acceso a los canales de ayuda leyendo con mucha atención. Pedir ayuda en cualquier canal es una confirmación de que sabes lo que hay en esta página. Indique lo que ya ha intentado de Wiki.
    * Haga cualquier pregunta sobre SysBot.NET en **#sysbot-net-help**.
    * Haga cualquier pregunta sobre los plugins de PKHeX en **#alm-livehex-help**.
    * La palabra de desbloqueo para SysBot.NET es `tulips` pero escrita al revés. La palabra de desbloqueo para PKHeX-Plugins es `world` pero escrita al revés. Use el comando `!unlock` en el canal **#bot-testing** con la palabra secreta para obtener acceso. (por ejemplo, si cree que la palabra secreta es `hawks`, escriba `!unlock hawks`.)