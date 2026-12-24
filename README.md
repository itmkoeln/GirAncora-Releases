# GirAncora

**Deutsch** · [English](README.en.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Türkçe](README.tr.md)

Kreisförmiger Programmstarter für Windows 10, 11 und Windows Server 2016 bis 2025. Hier liegen die fertigen Programme.

**Schnellzugriff statt überladenem Startmenü:** Deine wichtigsten Programme, Ordner und Links liegen in einem Kreis, eine Taste entfernt. Keine Werbung, keine Vorschläge, kein Konto.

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

Einträge und Einstellungen liegen in `%APPDATA%\GirAncora`. Liegt neben der EXE ein Ordner `Data`, bleibt alles dort (portabel). Unter **Daten und Sicherung** legst du den Datenordner zum Beispiel nach OneDrive, damit mehrere PCs ein Dock teilen, exportierst alles in eine Datei und stellst eine der letzten 5 automatischen Sicherungen wieder her.

## Internet

Nur mit deiner Zustimmung fragt GirAncora einmal täglich bei GitHub nach einer neuen Version. Es installiert nichts von selbst und sendet keine Nutzungsdaten. Ebenfalls nur mit Zustimmung lädt es einmal täglich die Währungskurse der Europäischen Zentralbank. Für das Wetter geht, nur wenn du es einschaltest, dein auf etwa 1 km gerundeter Ort an MET Norway. Kalender fragt GirAncora nur unter den Adressen ab, die du einträgst.

## Für Firmen

Administratoren können Docks, Einstellungen und Sperren per Gruppenrichtlinie oder Datei vorgeben: [Anleitung für Administratoren](https://github.com/itmkoeln/GirAncora/blob/master/ADMIN.md).

## Fehler melden

Rechtsklick auf die Dockmitte, **Hilfe > Fehler melden…**. Du siehst den Bericht vorher und fügst ihn selbst in das [Formular](https://github.com/itmkoeln/GirAncora/issues/new?template=fehler.yml) ein.

## Lizenz

MIT, siehe [LICENSE](LICENSE). Hinweise zu enthaltenen Komponenten liegen jedem Release als `THIRD-PARTY-NOTICES.txt` bei.

© 2026 Thomas Müller (itm)
