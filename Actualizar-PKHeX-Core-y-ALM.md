SysBot ya contiene versiones estables de Auto Legality Mod y PKHeX Core. Sin embargo, no actualiza automáticamente la verificación de legalidad para cada nueva corrección de errores o nuevo evento.

**Tenga en cuenta que la actualización de las DLL lo colocará en una COMPILACION INESTABLE que puede romper el bot. No haga esto a menos que comprenda lo que está haciendo o si necesita pedir ayuda. No se proporciona ayuda para este caso de uso; no haga esto a menos que pueda solucionar todo usted mismo.**

Tenga en cuenta que no siempre necesita actualizar ambos al mismo tiempo, y pueden ser incompatibles entre sí. Nuevamente, esta es la razón por la que lo alentamos a que solo haga esto si sabe lo que está haciendo.

Si está tratando de hacer que un nuevo Pokémon sea legal, es probable que pueda salirse con la suya con solo actualizar. `PKHeX.Core.dll`. Si está tratando de corregir un error en la generación, es posible que necesite `PKHeX.Core.AutoMod.dll`.
## Actualización a PKHeX inestable o Mod de legalidad automática
Deberá compilar SysBot.NET. No hay forma de evitarlo. Consulte la página [Construyendo el .sln](https://github.com/Daiivr/SysBot.PokemonScarletViolet/wiki/Compilando-el-.sln) para saber cómo empezar.
### Actualización de PKHeX.Core solamente
* Si SysBot.NET se compila sin actualizar NuGet, simplemente puede compilar SysBot.NET, luego descargar [PKHeX Development Build](https://translate.google.com/website?sl=auto&tl=es&hl=es&client=webapp&u=https://projectpokemon.org/home/files/file/2445-pkhex-development-build/) y mover todos los archivos DLL necesarios (`PKHeX.Core.dll`, potencialmente `PKHeX.Drawing.PokeSprite.dll` y `PKHeX.Drawing.dll`) al directorio en ejecución.
* Si SysBot.NET no se basa en el PKHeX estable más reciente, deberá crear el PKHeX de desarrollo y mover el dll central a NuGet. Esto está cubierto en [Bleeding Edge PKHeX-Plugins](https://github-com.translate.goog/architdate/PKHeX-Plugins?_x_tr_sl=auto&_x_tr_tl=es&_x_tr_hl=es&_x_tr_pto=wapp#building) . Después de haber actualizado manualmente los archivos NuGet, puede compilar SysBot.NET.
### Actualización de complementos PKHeX y PKHeX.Core
1. Siga las instrucciones para construir [Bleeding Edge PKHeX-Plugins](https://github-com.translate.goog/architdate/PKHeX-Plugins?_x_tr_sl=auto&_x_tr_tl=es&_x_tr_hl=en&_x_tr_pto=nui#building) . Esto también debería hacer que actualice PKHeX y la carpeta Nuget.
2. Si actualizó su carpeta Nuget para PKHeX correctamente, la creación de SysBot.NET debería extraer automáticamente la última versión de PKHeX Core.
   * Si `PKHeX.Drawing.PokeSprite.dll` y `PKHeX.Drawing.dll` se han actualizado desde la última versión estable, es posible que deba agregarlos a `SysBot.Pokemon\deps`.
   * Alternativamente, puede descargar la compilación de desarrollo y mover todos los archivos DLL necesarios al directorio en ejecución después de haber compilado SysBot.NET.
3. Para actualizar Auto-Legality Mod, coloque la carpeta `PKHeX.Core.AutoMod.dll` que incorporó `SysBot.Pokemon\deps` en el repositorio de SysBot.NET.
4. Cree la solución para SysBot.NET una vez que tenga uno o ambos en su lugar. Una vez más, no se proporciona ayuda si hay más errores que no sabe cómo solucionar. Nuestra recomendación es esperar una versión estable en ese caso.