# GirAncora

[Deutsch](README.md) · [English](README.en.md) · [Italiano](README.it.md) · [Español](README.es.md) · **Português** · [Türkçe](README.tr.md)

Lançador circular de programas para Windows 10, 11 e Windows Server 2016 a 2025. Aqui encontra os programas prontos a usar.

**Acesso rápido em vez de um menu Iniciar sobrecarregado:** os seus programas, pastas e ligações mais importantes estão num círculo, à distância de uma tecla. Sem publicidade, sem sugestões, sem conta.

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

Os itens e as definições ficam em `%APPDATA%\GirAncora`. Se houver uma pasta `Data` junto do EXE, fica tudo aí (portátil). Em **Dados e cópia de segurança** pode mover a pasta de dados, por exemplo para o OneDrive para partilhar o dock entre vários PCs, exportar tudo para um ficheiro e restaurar uma das 5 últimas cópias automáticas.

## Internet

Só com o seu consentimento, o GirAncora pergunta ao GitHub uma vez por dia se há uma nova versão. Não instala nada sozinho nem envia dados de utilização. Também só com o seu consentimento, descarrega uma vez por dia as taxas de câmbio do Banco Central Europeu. Para o tempo, só se o ativar, a sua localização arredondada a cerca de 1 km é enviada ao MET Norway. Os calendários são pedidos apenas aos endereços que introduzir.

## Para empresas

Os administradores podem definir docks, definições e bloqueios através da Política de Grupo ou de um ficheiro: [guia para administradores, em inglês](https://github.com/itmkoeln/GirAncora/blob/master/ADMIN.en.md).

## Comunicar um problema

Clique com o botão direito no centro do dock, **Ajuda > Comunicar um problema…**. Vê primeiro o relatório e cola-o no [formulário](https://github.com/itmkoeln/GirAncora/issues/new?template=fehler.yml).

## Licença

MIT, ver [LICENSE](LICENSE). Cada versão inclui os avisos sobre os componentes em `THIRD-PARTY-NOTICES.txt`.

© 2026 Thomas Müller (itm)
