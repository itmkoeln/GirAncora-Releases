# GirAncora

[Deutsch](README.md) · [English](README.en.md) · [Italiano](README.it.md) · [Español](README.es.md) · **Português** · [Türkçe](README.tr.md)

Lançador circular de programas para Windows 10, 11 e Windows Server 2016 a 2025. Aqui encontra os programas prontos a usar.

**[Transferir a versão mais recente](https://github.com/itmkoeln/GirAncora-Releases/releases/latest)** · [Código-fonte](https://github.com/itmkoeln/GirAncora)

| Ficheiro | Para |
|---|---|
| **GirAncora-Setup-x.y.z-x64.exe** | **Instalador** para Windows 10 a partir de 1607, Windows 11, Windows Server 2016 a 2025. Com menu Iniciar, arranque automático e desinstalação. |
| GirAncora-Setup-x.y.z-ARM64.exe | Instalador para Windows em dispositivos ARM |
| GirAncora-x.y.z-x64.exe | Portátil, sem instalação: Windows x64 |
| GirAncora-x.y.z-ARM64.exe | Portátil, sem instalação: ARM |
| GirAncora-x.y.z-x64-klein.exe | Portátil, sem instalação: variante pequena, requer o [.NET Desktop Runtime 10](https://dotnet.microsoft.com/download/dotnet/10.0) |

## Começar

1. Transfira o instalador ou o EXE e execute-o.
2. O dock abre; depois use **Ctrl+Alt+Espaço** a qualquer momento.
3. Clique com o botão direito no centro para adicionar aplicações, abrir as definições ou sair.

Os ficheiros não estão assinados, por isso o Windows pode mostrar um aviso no primeiro arranque. Compare com `SHA256SUMS.txt` para confirmar que a transferência está intacta:

```
Get-FileHash .\GirAncora-Setup-*.exe
```

Os itens e as definições ficam em `%APPDATA%\GirAncora`. Se houver uma pasta `Data` junto do EXE, fica tudo aí (portátil).

## Licença

MIT, ver [LICENSE](LICENSE). Cada versão inclui os avisos sobre os componentes em `THIRD-PARTY-NOTICES.txt`.

© 2026 Thomas Müller (itm)
