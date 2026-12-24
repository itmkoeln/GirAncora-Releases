# GirAncora

[Deutsch](README.md) · [English](README.en.md) · [Italiano](README.it.md) · **Español** · [Português](README.pt.md) · [Türkçe](README.tr.md)

Lanzador circular de programas para Windows 10, 11 y Windows Server 2016 a 2025. Aquí están los programas listos para usar.

**Acceso rápido en lugar de un menú Inicio sobrecargado:** tus programas, carpetas y enlaces más importantes están en un círculo, a una tecla de distancia. Sin anuncios, sin sugerencias, sin cuenta.

**[Descargar la última versión](https://github.com/itmkoeln/GirAncora-Releases/releases/latest)** · [Código fuente](https://github.com/itmkoeln/GirAncora)

| Archivo | Para |
|---|---|
| **GirAncora-Setup-x.y.z-x64.exe** | **Instalador** para Windows 10 desde 1607, Windows 11, Windows Server 2016 a 2025. Con menú Inicio, inicio automático y desinstalación. |
| GirAncora-Setup-x.y.z-ARM64.exe | Instalador para Windows en dispositivos ARM |
| GirAncora-x.y.z-x64.exe | Portátil, sin instalación: Windows x64 |
| GirAncora-x.y.z-ARM64.exe | Portátil, sin instalación: ARM |
| GirAncora-x.y.z-x64-klein.exe | Portátil, sin instalación: variante pequeña, necesita [.NET Desktop Runtime 10](https://dotnet.microsoft.com/download/dotnet/10.0) |

## Primeros pasos

1. Descarga el instalador o el EXE y ejecútalo.
2. Se abre el dock; después usa **Ctrl+Alt+Espacio** cuando quieras.
3. Clic derecho en el centro para añadir aplicaciones, abrir la configuración o salir.

Los archivos no están firmados, por lo que Windows puede mostrar un aviso la primera vez. Compara con `SHA256SUMS.txt` para comprobar que la descarga está intacta:

```
Get-FileHash .\GirAncora-Setup-*.exe
```

Los elementos y la configuración están en `%APPDATA%\GirAncora`. Si junto al EXE hay una carpeta `Data`, todo se guarda allí (portátil). En **Datos y copia de seguridad** puedes mover la carpeta de datos, por ejemplo a OneDrive para compartir el dock entre varios PC, exportar todo a un archivo y restaurar una de las 5 últimas copias automáticas.

## Internet

Solo con tu permiso, GirAncora pregunta a GitHub una vez al día si hay una versión nueva. No instala nada por su cuenta ni envía datos de uso. También solo con tu permiso, descarga una vez al día los tipos de cambio del Banco Central Europeo. Para el tiempo, solo si lo activas, tu ubicación redondeada a 1 km aprox. se envía a MET Norway. Los calendarios se consultan solo en las direcciones que introduces.

## Para empresas

Los administradores pueden definir docks, configuración y bloqueos mediante directivas de grupo o un archivo: [guía para administradores, en inglés](https://github.com/itmkoeln/GirAncora/blob/master/ADMIN.en.md).

## Informar de un problema

Clic derecho en el centro del dock, **Ayuda > Informar de un problema…**. Primero ves el informe y lo pegas tú en el [formulario](https://github.com/itmkoeln/GirAncora/issues/new?template=fehler.yml).

## Licencia

MIT, véase [LICENSE](LICENSE). Cada versión incluye los avisos sobre los componentes en `THIRD-PARTY-NOTICES.txt`.

© 2026 Thomas Müller (itm)
