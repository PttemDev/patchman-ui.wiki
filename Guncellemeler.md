# Güncellemeler

*[English](Updates)*

**1.70.0**'dan itibaren masaüstü uygulaması son GitHub sürümünü yaklaşık saatte bir ve **Ayarlar → Güncellemeler**'de kontrol eder. Yeni sürüm indirilir, imzası uygulamanın içindeki açık anahtarla doğrulanır ve yeniden başlatınca kurulur.

| Platform | Kendini günceller mi |
|---|---|
| macOS | Evet, uygulamanın kurulu olduğu yerde. |
| Windows | Evet; kurulum sihirbazı (`setup.exe`) ve MSI için. |
| Linux | Evet; AppImage ve `.deb` için. |

- **1.69.x ve öncesi** kendini güncelleyemez. Güncel sürümü bir kez elle indirin.
- Güncellediğinizde ya da eski sürümün üzerine yenisini kurduğunuzda verileriniz (ayarlar, yerel veritabanı, oturum) korunur.
- Yeni sürümlerden GitHub'da haberdar olmak için [patchman-ui](https://github.com/PttemDev/patchman-ui) sayfasında **Watch → Custom → Releases** seçin.
- Her sürümün değişiklikleri [Releases sayfasında](https://github.com/PttemDev/patchman-ui/releases) yazar; uygulama da Yenilikler bölümünde gösterir.

## macOS: uygulama kendini güncelleyemediğinde

1.79.1'den itibaren Ayarlar → Güncellemeler bunu indirmeden **önce** kontrol eder:

| Mesaj şöyle başlar | Neden | Ne yapmalı |
|---|---|---|
| "… sürümüne güncellemeden önce PatchMan'i kurun." | Uygulama salt okunur DMG'nin içinden çalışıyor. | PatchMan.app'i Uygulamalar'a sürükleyin, DMG'yi çıkarın, PatchMan'i Uygulamalar'dan açıp oradan güncelleyin. |
| "… sürümü PatchMan'in çalıştığı yerden kurulamıyor." | Uygulama Finder ile Uygulamalar'a taşınmadığı için macOS onu geçici, salt okunur bir kopyadan çalıştırıyor (App Translocation). | PatchMan'den çıkın, Finder'da Uygulamalar'a sürükleyin, oradan açıp yeniden kontrol edin. |
| "… sürümü PatchMan'in yanına kurulamıyor." | Uygulama başka bir diskte ve bulunduğu klasör güncellemeyi alamıyor. | PatchMan.app'i Uygulamalar'a (ya da yazabildiğiniz bir klasöre) taşıyın, oradan açıp yeniden kontrol edin. |

Mesaj, çalışan uygulamanın nerede olduğunu da gösterir.

Başka bir disk ya da bölümdeki (harici disk, ikinci bir APFS bölümü) uygulama 1.79.1'den itibaren **yerinde güncellenir**.

**Güncelleme "Cross-device link (os error 18)" hatasıyla mı bitiyor?** Bu 1.79.1'de düzeltilen hata. Eski bir sürüm, yenisini kurarken bu hatayı bir kez daha alabilir. DMG'yi indirin, PatchMan'i Uygulamalar'a sürükleyip eskisinin üzerine yazın. Verileriniz kaybolmaz. [Sorun giderme](Sorun-Giderme) sayfasına bakın.
