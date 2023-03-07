## Construyendo SysBot.Pokemon
Puede compilar esta solución con Visual Studio 2022. Use `Git > Clone Repository...` para hacer una copia de este repositorio.

### Antes de compilar
* Asegúrese de tener instalado el [SDK de .NET 7.0](https://dotnet.microsoft.com/en-us/download/dotnet/7.0).
* Esta debe ser la aplicación de compilación; Runtime no es suficiente.

### Al compilar
* Asegúrese de que la opción x64 esté seleccionada en la barra de menú superior
* Asegúrese de que SysBot.Pokemon.WinForms esté seleccionado como proyecto de inicio.
![](https://user-images.githubusercontent.com/30205550/215206866-f7680356-f8e2-4656-8a73-87613a74e96a.png)

**Nota**: Debido a las dependencias requeridas para ejecutar la lógica del solucionador Z3 (usada para determinar Raid Seeds para el bot Seed Check), cualquier proyecto que use el proyecto SysBot.Pokemon debe compilarse con la opción de compilación x64. No use AnyCPU.