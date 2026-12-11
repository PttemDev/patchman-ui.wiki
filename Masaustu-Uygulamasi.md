# Masaüstü uygulaması

*[English](Desktop-App)*

Masaüstü uygulaması (Tauri 2), PatchMan'in backend'ini bilgisayarınızda SQLite üzerinde yerel bir yardımcı süreç olarak çalıştırır. Sunucuya ya da hesaba gerek yoktur: her şey internetsiz çalışır; istekler ve sorgular bilgisayarınızın eriştiği her yere (localhost, VPN) ulaşır.

## Yerel ve sunucu verisi

- **Yerel:** giriş yapmadan koleksiyonlarınız, bağlantılarınız ve notlarınız bu bilgisayarda tutulur.
- **Sunucu:** ekibinizin sunucusunu **Ayarlar → Sunucu** altında ekleyin (adres `/api` ile biter) ve ekibinizle paylaşmak için giriş yapın. Sonradan da giriş yapabilirsiniz; yerel çalışmanız kaybolmaz.
- Eski bir PatchMan build'inin üzerine yenisini kurduğunuzda ayarlarınız, yerel verileriniz ve oturumunuz korunur.

## Güvenlik (macOS)

- Gömülü backend'le yalnız uygulamanın kendisi konuşabilir (her açılışta yeni bir token ve sıkı bir kaynak kontrolü).
- İsteğe bağlı **uygulama kilidi**: açılışta ve bir süre işlem yapılmayınca Touch ID ya da Mac şifrenizle.
- **Her gizli değer gösterilmeden önce Touch ID.**
- Kayıtlı gizli değerleri şifreleyen anahtar **macOS Anahtar Zinciri**'nde tutulur.

Windows ve Linux'ta (önizleme build'leri) henüz uygulama kilidi ve ek doğrulama yoktur; şifreleme anahtarı yerel veritabanının yanındaki, yalnız sizin kullanıcı hesabınızın okuyabildiği bir dosyada tutulur.

## İçindekiler

- **Terminal:** birden fazla oturum, sekmeler, ayrılabilen pencereler, komut geçmişi ve sık kullanılan komutlar kütüphanesi. macOS'ta açarken Touch ID ya da hesap şifrenizi ister.
- **Claude Code terminali** ve AI ajanları için yerel bir MCP sunucusu ([AI ajanları (MCP)](AI-Ajanlari-MCP)).
- **Menü çubuğu ve bildirimler:** CR + QA Gelen kutusu sayısı ve bekleyen güncelleme menü çubuğunda ve Dock'ta görünür. Pencere menü çubuğuna kapatılmışken de sayı ve Inbox bildirimleri güncellenmeye devam eder (1.84.0+, macOS 14 ve sonrası).
- **Gece çalışması** (macOS): CR + QA inceleme kuyruğu için AI ajanınızın isteğe bağlı zamanlanmış çalışması ([CR + QA Hub](CR-QA-Hub-TR)).
- **Eklentiler:** sandbox içinde çalışan WebAssembly eklentileri. Eklenti geliştiriciler, imzasız bir eklentiyi bir oturumluğuna bir klasörden yüklemek için uygulamayı geliştirici modunda yeniden başlatabilir (Touch ID gerekir).
- GitHub sürümlerinden **güncellemeler** ([Güncellemeler](Guncellemeler)).

## Kendiniz derlemek

README'deki [Desktop app (build from source)](https://github.com/PttemDev/patchman-ui#desktop-app-build-from-source) bölümüne bakın. Kendi build'lerinizi yayınlıyorsanız kendi güncelleme anahtarınızı, adresinizi ve uygulama kimliğinizi kullanın.
