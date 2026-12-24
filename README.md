# GirAncora

Kreisförmiger Programmstarter für Windows. Hier liegen die fertigen Programme.

**[Neueste Version herunterladen](https://github.com/itmkoeln/GirAncora-Releases/releases/latest)**

| Datei | Für |
|---|---|
| **GirAncora-x64.exe** | Windows 10 ab 1607, Windows 11, Windows Server 2016 bis 2025. Keine Installation nötig. |
| GirAncora-ARM64.exe | Windows auf ARM-Geräten |
| GirAncora-x64-klein.exe | Kleine Variante, braucht die [.NET Desktop Runtime 10](https://dotnet.microsoft.com/download/dotnet/10.0) |

## Starten

1. EXE herunterladen und an einen festen Ort legen.
2. Doppelklick. Das Dock öffnet sich, danach jederzeit mit **Strg+Alt+Leertaste**.
3. Rechtsklick auf die Mitte: Apps hinzufügen, Einstellungen, Beenden.

Die Dateien sind nicht signiert, deshalb kann Windows beim ersten Start warnen. Ob der Download unverändert ist, zeigt der Vergleich mit `SHA256SUMS.txt`:

```
Get-FileHash .\GirAncora-x64.exe
```

Einträge und Einstellungen liegen in `%APPDATA%\GirAncora`. Liegt neben der EXE ein Ordner `Data`, bleibt alles dort (portabel).
