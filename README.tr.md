# GirAncora

[Deutsch](README.md) · [English](README.en.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · **Türkçe**

Windows 10, 11 ve Windows Server 2016–2025 için dairesel program başlatıcı. Kullanıma hazır programlar burada.

**Kalabalık Başlat menüsü yerine hızlı erişim:** en önemli programlarınız, klasörleriniz ve bağlantılarınız bir dairede, tek tuş uzağınızda. Reklam yok, öneri yok, hesap yok.

**[Son sürümü indir](https://github.com/itmkoeln/GirAncora-Releases/releases/latest)** · [Kaynak kod](https://github.com/itmkoeln/GirAncora)

| Dosya | Kullanım |
|---|---|
| **GirAncora-Setup-x.y.z-x64.exe** | Windows 10 (1607 ve sonrası), Windows 11, Windows Server 2016–2025 için **kurulum programı**. Başlat menüsü, otomatik başlatma ve kaldırma dahildir. |
| GirAncora-Setup-x.y.z-ARM64.exe | ARM cihazlarda Windows için kurulum programı |
| GirAncora-x.y.z-x64.exe | Taşınabilir, kurulum gerekmez: Windows x64 |
| GirAncora-x.y.z-ARM64.exe | Taşınabilir, kurulum gerekmez: ARM |
| GirAncora-x.y.z-x64-klein.exe | Taşınabilir, kurulum gerekmez: küçük sürüm, [.NET Desktop Runtime 10](https://dotnet.microsoft.com/download/dotnet/10.0) gerektirir |

## Başlarken

1. Kurulum programını veya EXE'yi indirip çalıştırın.
2. Dock açılır; sonrasında istediğiniz zaman **Ctrl+Alt+Boşluk** kullanın.
3. Uygulama eklemek, ayarları açmak veya çıkmak için ortaya sağ tıklayın.

Dosyalar imzalı değildir, bu yüzden Windows ilk başlatmada uyarı gösterebilir. İndirmenin değişmediğini `SHA256SUMS.txt` ile karşılaştırarak doğrulayın:

```
Get-FileHash .\GirAncora-Setup-*.exe
```

Öğeler ve ayarlar `%APPDATA%\GirAncora` klasöründedir. EXE'nin yanında `Data` adlı bir klasör varsa her şey orada tutulur (taşınabilir). **Veriler ve yedekleme** altında veri klasörünü örneğin OneDrive'a taşıyarak dock'u birden çok bilgisayarda paylaşabilir, her şeyi bir dosyaya aktarabilir ve son 5 otomatik yedekten birini geri yükleyebilirsiniz.

## İnternet

GirAncora yalnızca izninizle günde bir kez GitHub'a yeni sürüm olup olmadığını sorar. Kendiliğinden bir şey kurmaz ve kullanım verisi göndermez. Yine yalnızca izninizle, Avrupa Merkez Bankası döviz kurlarını günde bir kez indirir. Hava durumu için, yalnızca açarsanız, yaklaşık 1 km'ye yuvarlanan konumunuz MET Norway'e gönderilir. Takvimler yalnızca girdiğiniz adreslerden istenir.

## Kuruluşlar için

Yöneticiler dock'ları, ayarları ve kısıtlamaları Grup İlkesi veya bir dosyayla belirleyebilir: [yöneticiler için kılavuz, İngilizce](https://github.com/itmkoeln/GirAncora/blob/master/ADMIN.en.md).

## Sorun bildirme

Dock'un ortasına sağ tıklayın, **Yardım > Sorun bildir…**. Raporu önce görür ve [forma](https://github.com/itmkoeln/GirAncora/issues/new?template=fehler.yml) kendiniz yapıştırırsınız.

## Lisans

MIT, bkz. [LICENSE](LICENSE). İçerilen bileşenlerin bildirimleri her sürümde `THIRD-PARTY-NOTICES.txt` olarak bulunur.

© 2026 Thomas Müller (itm)
