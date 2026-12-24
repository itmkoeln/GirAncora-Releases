# GirAncora

**Deutsch** · [English](README.en.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Türkçe](README.tr.md)

Kreisförmiger Programmstarter für Windows 10, 11 und Windows Server 2016 bis 2025. Hier liegen die fertigen Programme.

**[Neueste Version herunterladen](https://github.com/itmkoeln/GirAncora-Releases/releases/latest)** · [Quellcode](https://github.com/itmkoeln/GirAncora)

| Datei | Für |
|---|---|
| **GirAncora-Setup-x.y.z-x64.exe** | **Installer** für Windows 10 ab 1607, Windows 11, Windows Server 2016 bis 2025. Startmenü, Autostart und Deinstallation inklusive. |
| GirAncora-Setup-x.y.z-ARM64.exe | Installer für Windows auf ARM-Geräten |
| GirAncora-x.y.z-x64.exe | Ohne Installation (portabel): Windows x64 |
| GirAncora-x.y.z-ARM64.exe | Ohne Installation (portabel): ARM |
| GirAncora-x.y.z-x64-klein.exe | Ohne Installation (portabel): Kleine Variante, braucht die [.NET Desktop Runtime 10](https://dotnet.microsoft.com/download/dotnet/10.0) |

## Starten

1. Installer oder EXE herunterladen und starten.
2. Das Dock öffnet sich, danach jederzeit mit **Strg+Alt+Leertaste**.
3. Rechtsklick auf die Mitte: Apps hinzufügen, Einstellungen, Beenden.

Die Dateien sind nicht signiert, deshalb kann Windows beim ersten Start warnen. Ob der Download unverändert ist, zeigt der Vergleich mit `SHA256SUMS.txt`:

```
Get-FileHash .\GirAncora-Setup-*.exe
```

Einträge und Einstellungen liegen in `%APPDATA%\GirAncora`. Liegt neben der EXE ein Ordner `Data`, bleibt alles dort (portabel).

## Lizenz

MIT, siehe [LICENSE](LICENSE). Hinweise zu enthaltenen Komponenten liegen jedem Release als `THIRD-PARTY-NOTICES.txt` bei.

© 2026 Thomas Müller (itm)
