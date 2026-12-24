# GirAncora

[Deutsch](README.md) · **English** · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Türkçe](README.tr.md)

Circular app launcher for Windows 10, 11 and Windows Server 2016 to 2025. This is where you find the ready-to-run programs.

**[Download the latest version](https://github.com/itmkoeln/GirAncora-Releases/releases/latest)** · [Source code](https://github.com/itmkoeln/GirAncora)

| File | For |
|---|---|
| **GirAncora-Setup-x.y.z-x64.exe** | **Installer** for Windows 10 from 1607, Windows 11, Windows Server 2016 to 2025. Includes Start menu entry, autostart and uninstall. |
| GirAncora-Setup-x.y.z-ARM64.exe | Installer for Windows on ARM devices |
| GirAncora-x.y.z-x64.exe | Portable, no installation: Windows x64 |
| GirAncora-x.y.z-ARM64.exe | Portable, no installation: ARM |
| GirAncora-x.y.z-x64-klein.exe | Portable, no installation: small variant, requires the [.NET Desktop Runtime 10](https://dotnet.microsoft.com/download/dotnet/10.0) |

## Getting started

1. Download the installer or the EXE and run it.
2. The dock opens; from then on use **Ctrl+Alt+Space** at any time.
3. Right-click the center to add apps, open the settings or exit.

The files are not signed, so Windows may show a warning on first start. Compare with `SHA256SUMS.txt` to make sure the download is unchanged:

```
Get-FileHash .\GirAncora-Setup-*.exe
```

Items and settings are stored in `%APPDATA%\GirAncora`. If there is a folder named `Data` next to the EXE, everything stays there (portable).

## License

MIT, see [LICENSE](LICENSE). Notices for included components are part of every release as `THIRD-PARTY-NOTICES.txt`.

© 2026 Thomas Müller (itm)
