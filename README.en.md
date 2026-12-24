# GirAncora

[Deutsch](README.md) · **English** · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Türkçe](README.tr.md)

Circular app launcher for Windows 10, 11 and Windows Server 2016 to 2025. This is where you find the ready-to-run programs.

**Quick access instead of a cluttered Start menu:** your most important programs, folders and links sit in a circle, one key away. No ads, no suggestions, no account.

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

Items and settings are stored in `%APPDATA%\GirAncora`. If there is a folder named `Data` next to the EXE, everything stays there (portable). Under **Data and backup** you can move the data folder, for example to OneDrive so that several PCs share one dock, export everything to a file and restore one of the last 5 automatic backups.

## Internet

Only with your consent, GirAncora asks GitHub once a day whether there is a new version. It installs nothing by itself and sends no usage data. Also only with your consent, it loads the exchange rates of the European Central Bank once a day. For the weather, and only if you turn it on, your location rounded to about 1 km is sent to MET Norway. Calendars are only requested from the addresses you enter.

## For organizations

Administrators can provide docks, settings and restrictions through Group Policy or a file: [guide for administrators](https://github.com/itmkoeln/GirAncora/blob/master/ADMIN.en.md).

## Reporting a problem

Right-click the center of the dock, **Help > Report a problem…**. You see the report first and paste it into the [form](https://github.com/itmkoeln/GirAncora/issues/new?template=fehler.yml) yourself.

## License

MIT, see [LICENSE](LICENSE). Notices for included components are part of every release as `THIRD-PARTY-NOTICES.txt`.

© 2026 Thomas Müller (itm)
