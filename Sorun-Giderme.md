# Sorun giderme

*[English](Troubleshooting)*

## Güncellemeler

**macOS: güncellerken "Cross-device link (os error 18)"**
Uygulama, güncelleyicinin kullandığı geçici klasörden farklı bir disk ya da bölümdeydi. **1.79.1**'de düzeltildi: güncelleme artık yerinde kurulur. 1.79.1'den eski bir sürüm, yenisini kurarken bu hatayı bir kez daha alabilir. [Son sürümden](https://github.com/PttemDev/patchman-ui/releases/latest) DMG'yi indirin, PatchMan'i Uygulamalar'a sürükleyip eskisinin üzerine yazın. Verileriniz kaybolmaz.

**macOS: "Güncellemeden önce PatchMan'i kurun" ya da "… PatchMan'in çalıştığı yerden kurulamıyor"**
PatchMan DMG'nin içinden ya da geçici, salt okunur bir kopyadan çalışıyor. Finder'da Uygulamalar'a sürükleyip oradan açın. [Güncellemeler](Guncellemeler) sayfasına bakın.

**Uygulama güncelleme önermiyor**
1.69.x ve öncesi kendini güncelleyemez; güncel sürümü bir kez elle indirin. Kendi derlediğiniz bir build güncellemeleri kendi anahtarı ve adresiyle arar ([Masaüstü uygulaması](Masaustu-Uygulamasi)).

## Kurulum

**Windows: "Windows bilgisayarınızı korudu"**
Önizleme build'leri kod imzalı değil. **Ek bilgi → Yine de çalıştır** seçin.

**Linux: AppImage açılmıyor**
Dosyayı çalıştırılabilir yapın (`chmod +x`) ve WebKitGTK 4.1'in kurulu olduğunu kontrol edin (Ubuntu 22.04 ya da daha yenisi).

**macOS: kendi derlediğiniz build için "PatchMan açılamıyor"**
Ad-hoc imzalı bir build ilk açılışta engellenir: Sistem Ayarları → Gizlilik ve Güvenlik → **Yine de Aç**. Resmi DMG notarize edilmiştir, buna gerek yoktur.

## İstekler ve değişkenler

**Bir `{{değişken}}` düz metin olarak gidiyor**
- Değişken **etkin ortamda** tanımlı ve açık olmalı. PatchMan göndermeden önce durur ve tanımlı olmayan değişkenleri listeler.
- Değişken adında harf, rakam, `_` ve `-` olabilir (örneğin `{{merchant-service}}`; tire 1.79.1'den itibaren çalışıyor). Nokta içeren ad (`{{user.name}}`) değişken olarak okunmaz; böylece gövdedeki şablon metinlerine dokunulmaz.

## Sunucu

**Yeniden başlatınca herkesin oturumu kapandı**
`JWT_SECRET` değişti. Yeniden başlatmalarda aynı kalmasını sağlayın (`.env` dosyasına yazın).

**Kayıtlı bağlantılar çalışmıyor / bağlantı sayfaları yok**
`GITLAB_TOKEN_ENC_KEY` değişmiş, eksik ya da geçersiz. Kayıtlı bütün bağlantı gizli değerlerinin ana anahtarıdır; eski değeri geri koyun. Geçerli anahtar yoksa bağlantı rotaları kapalı kalır ve sunucu günlüğü bunu yazar.

**Masaüstü uygulaması sunucuma ulaşamıyor**
Ayarlar → Sunucu'taki adres `/api` ile bitmeli (örneğin `http://localhost:8085/api`).

**Web arayüzü açılıyor ama hiçbir şey çalışmıyor**
Web arayüzü çalışan bir [patchman-api](https://github.com/PttemDev/patchman-api) ister. `VITE_API_URL`'i (build sırasında gömülür) ya da `/api` yönlendirmesini kontrol edin.

## Hâlâ çözülmedi mi?

[Slack](https://join.slack.com/t/patchman-workspace/shared_invite/zt-4hjqey19u-~AxNN3qSh51RbOsedKTwdw)'te sorun ya da bir [issue](https://github.com/PttemDev/patchman-ui/issues) açın. PatchMan sürümünüzü (Ayarlar → Güncellemeler), işletim sisteminizi, hatanın tam metnini ve öncesinde ne yaptığınızı yazın.
