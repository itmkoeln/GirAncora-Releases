# GirAncora

[Deutsch](README.md) · [English](README.en.md) · **Italiano** · [Español](README.es.md) · [Português](README.pt.md) · [Türkçe](README.tr.md)

Avvio rapido circolare dei programmi per Windows 10, 11 e Windows Server dal 2016 al 2025. Qui trovi i programmi pronti all'uso.

**[Scarica l'ultima versione](https://github.com/itmkoeln/GirAncora-Releases/releases/latest)** · [Codice sorgente](https://github.com/itmkoeln/GirAncora)

| File | Per |
|---|---|
| **GirAncora-Setup-x.y.z-x64.exe** | **Programma di installazione** per Windows 10 dalla 1607, Windows 11, Windows Server dal 2016 al 2025. Con menu Start, avvio automatico e disinstallazione. |
| GirAncora-Setup-x.y.z-ARM64.exe | Programma di installazione per Windows su dispositivi ARM |
| GirAncora-x.y.z-x64.exe | Portatile, senza installazione: Windows x64 |
| GirAncora-x.y.z-ARM64.exe | Portatile, senza installazione: ARM |
| GirAncora-x.y.z-x64-klein.exe | Portatile, senza installazione: variante piccola, richiede [.NET Desktop Runtime 10](https://dotnet.microsoft.com/download/dotnet/10.0) |

## Per iniziare

1. Scarica il programma di installazione o l'EXE e avvialo.
2. Il dock si apre; in seguito usa **Ctrl+Alt+Spazio** in qualsiasi momento.
3. Clic destro sul centro per aggiungere app, aprire le impostazioni o uscire.

I file non sono firmati, quindi Windows può mostrare un avviso al primo avvio. Confronta con `SHA256SUMS.txt` per verificare che il download sia integro:

```
Get-FileHash .\GirAncora-Setup-*.exe
```

Voci e impostazioni si trovano in `%APPDATA%\GirAncora`. Se accanto all'EXE c'è una cartella `Data`, tutto resta lì (versione portatile).

## Licenza

MIT, vedi [LICENSE](LICENSE). Gli avvisi sui componenti inclusi sono allegati a ogni release come `THIRD-PARTY-NOTICES.txt`.

© 2026 Thomas Müller (itm)
