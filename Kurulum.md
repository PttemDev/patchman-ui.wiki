# Kurulum

*[English](Installation)*

PatchMan bir **masaüstü uygulaması** (macOS, Windows, Linux) ve kendi sunucunuzda barındırdığınız bir **web uygulaması** olarak gelir. Masaüstü uygulaması kendi backend'ini içinde taşır; tek başına, internetsiz ve hesap açmadan çalışır. Koleksiyonları, bağlantıları ve notları ekibinizle paylaşmak için bir sunucu kurup ([Sunucu kurulumu](Sunucu-Kurulumu)) ona giriş yaparsınız.

[Son sürümü](https://github.com/PttemDev/patchman-ui/releases/latest) indirin.

## macOS (Apple Silicon)

Dosya: `PatchMan-<sürüm>-aarch64.dmg`. Developer ID ile imzalı ve Apple tarafından notarize edilmiş.

1. DMG'yi açın.
2. **PatchMan'i Uygulamalar (Applications) klasörüne sürükleyin.**
3. DMG'yi çıkarın ve PatchMan'i Uygulamalar'dan (ya da Launchpad / Spotlight ile) açın.

> PatchMan'i açılmış DMG'nin içinden çalıştırmayın. Disk görüntüsü salt okunurdur, uygulama orada kendini güncelleyemez. Ayarlar → Güncellemeler bu durumda sizi uyarır.

## Windows 10/11 (x64): önizleme

Dosyalar: `PatchMan-<sürüm>-x64-setup.exe` (kurulum sihirbazı) ya da `PatchMan-<sürüm>-x64.msi`.

- Bu build kod imzalı değil. SmartScreen **"Windows bilgisayarınızı korudu"** uyarısı gösterir: **Ek bilgi → Yine de çalıştır** seçin.
- WebView2 gerekir; eksikse kurulum onu ekler.

## Linux (x64): önizleme

Dosyalar: `PatchMan-<sürüm>-amd64.AppImage` ya da `PatchMan-<sürüm>-amd64.deb`. Ubuntu 22.04 üzerinde derlenir; **WebKitGTK 4.1** gerekir.

```bash
chmod +x PatchMan-<sürüm>-amd64.AppImage
./PatchMan-<sürüm>-amd64.AppImage
# ya da
sudo apt install ./PatchMan-<sürüm>-amd64.deb
```

## Windows ve Linux önizleme sürümüdür

macOS build'iyle aynı kaynak tag'inden GitHub Actions'ta derlenirler, ama masaüstü güvenlik özellikleri daha azdır:

- uygulama kilidi ve bir gizli değeri göstermeden önce Touch ID kontrolü yoktur;
- kayıtlı gizli değerleri şifreleyen anahtar macOS Anahtar Zinciri'nde değil, yerel veritabanının yanındaki bir dosyada tutulur (yalnız sizin kullanıcı hesabınız okuyabilir).

## İndirdiğiniz dosyayı doğrulayın

Her sürümde bir `SHA256SUMS` dosyası vardır:

```bash
shasum -a 256 -c SHA256SUMS --ignore-missing     # macOS
sha256sum -c SHA256SUMS --ignore-missing         # Linux ya da Windows'ta Git Bash / WSL
```

## Sonra

- [Güncellemeler](Guncellemeler): uygulama kendini nasıl günceller.
- [Masaüstü uygulaması](Masaustu-Uygulamasi): yerel backend, sunucuya giriş, güvenlik.
- [Sunucu kurulumu](Sunucu-Kurulumu): ekibiniz için sunucu kurun.
