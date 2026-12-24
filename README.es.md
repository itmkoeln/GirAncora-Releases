# GirAncora

[Deutsch](README.md) · [English](README.en.md) · [Italiano](README.it.md) · **Español** · [Português](README.pt.md) · [Türkçe](README.tr.md)

Lanzador circular de programas para Windows 10, 11 y Windows Server 2016 a 2025. Aquí están los programas listos para usar.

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

Los elementos y la configuración están en `%APPDATA%\GirAncora`. Si junto al EXE hay una carpeta `Data`, todo se guarda allí (portátil).

## Licencia

MIT, véase [LICENSE](LICENSE). Cada versión incluye los avisos sobre los componentes en `THIRD-PARTY-NOTICES.txt`.

© 2026 Thomas Müller (itm)
