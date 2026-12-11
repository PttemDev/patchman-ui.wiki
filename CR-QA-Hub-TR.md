# CR + QA Hub

*[English](CR-QA-Hub)*

CR + QA Hub kod incelemeyi ve QA'yı bir araya getirir: merge request'ler, Jira kayıtları, **kendi ajanınızın** yaptığı AI incelemeleri, test case'ler ve raporlar. QA sekmesinden açılır. Bölümler: Gelen kutusu, MR Radar, AI review'lar, test case'ler, planlar, koşumlar, yük testleri, Hatalar, Gereksinimler, Paylaşılan adımlar, Raporlar, Otomasyon ve Ayarlar.

## Kurulum

1. **Bağlantılar:** bir GitLab ya da GitHub bağlantısı ve bir Jira bağlantısı ekleyin (Jira Cloud için e-posta + API token, Data Center için kişisel erişim token'ı).
2. **Projeleri bağlayın:** Hub → Ayarlar'da bir Git projesini bir Jira projesine bağlayın. Kayıt anahtarları MR başlığından, dal adından ve açıklamadan okunur.
3. **Anlık güncelleme (isteğe bağlı):** Radar ve Gelen kutusunun hemen güncellenmesi için GitLab webhook'unu ekleyin.
4. **Ajanınızı bağlayın:** PatchMan'in MCP sunucusunu Claude Code'a ekleyin ([AI ajanları (MCP)](AI-Ajanlari-MCP)). Otomasyon bölümünde kullandığınız MCP sunucu adını seçin (`patchman-local`, `patchman` ya da başka bir ad).

## Günlük kullanım

- **Gelen kutusu:** incelemenizi bekleyen MR'lar, takılı kalmış MR'larınız ve testinizi bekleyen Jira kayıtları; erteleme ile.
- **MR Radar:** açık MR'lar tablo ya da pano olarak, sinyallerle (takıldı, inceleme bekliyor, Jira yok, Jira uyuşmuyor, test yok, büyük, çakışma, muhtemelen AI destekli). Panonun sütunları: Top yazarda, Top inceleyende, Testte, Hazır ve Taslak.
- **MR sayfası:** Özet (top kimde, "Hazır mı?" kontrol listesi ve turlar), Bulgular, Testler ve Kod. Git aracında, bağlı bir projedeki MR'da aynı bilgileri gösteren bir Kalite sekmesi vardır.

## Kendi ajanınızla AI inceleme

- PatchMan kodunuzu hiçbir AI servisine göndermez. **Sizin** ajanınız (örneğin PatchMan MCP'li Claude Code) MR'ı, diff'ini, Jira kabul kriterlerini ve bağlı testleri okur (gizli değerler çıkarılmış olarak) ve bulguları **taslak** olarak gönderir.
- Bulguları insanlar onaylar, düzenler ya da reddeder; onaylananları kendi adlarıyla GitLab / GitHub'a, diff üzerinde satır yorumu olarak gönderir.
- **Turlar:** her push bir turdur. Ajan, hâlâ açık her bulgu için bir karar verir (düzeldi, düzelmedi, kısmen, artık geçerli değil) ve yalnız değişen kısmı inceler. Rebase sonrası MR'ın tamamını yeniden okur. Karar verilmemiş ciddi bulgular yeni tura taşınır.
- **Ajanımla çalıştır** (masaüstü), Claude Code'u istemle birlikte MR panelinin içinde başlatır.
- **Cevaplar ve kararlar** (1.84.0+): MR'da PatchMan bulgularına yazılan cevaplar panelde ve Inbox'ınızda görünür; ajan bu cevapları kodla karşılaştırarak kontrol eder. Her bulguya kendiniz de karar verebilirsiniz: MR'daki thread'i çözün ya da cevap yazın. MR sahibi açık thread'lerin hepsini cevapladığında sıra inceleyene geçer.
- **Tekrar kontrol et**, düzeltme kontrolünü yeniden çalıştırır; yeni kararlar eklenir, öncekiler görünür kalır.
- **Bitir — düzeltilecek yok** (1.83.0+), gönderilecek bulgu olmayan bir incelemeyi kapatır; isterseniz MR'a "sorun bulunmadı" notu da bırakır. MR yeni commit gelene kadar Inbox'ınızdan çıkar.

## AI kuralları ve skill'ler

Her kontrol PatchMan'in QA yöntemini alır (önem dereceleri, bir kontrol listesi, bulgunun nasıl yazılıp değerlendirileceği). Bunun üstüne:

- **kendi kurallarınız** ve tek bir çalışma için bir satırlık not;
- **takım kuralları ve skill'ler**: her zaman, belirli dosyalar (glob) ya da belirli Jira projeleri için; herhangi bir MR için önizleme ile;
- **repo kuralları:** `.patchman/qa.md`, `.github/copilot-instructions.md` ve `.github/instructions/*.instructions.md` inceleme kuralı olarak; `AGENTS.md`, `CLAUDE.md` ve `.cursorrules` kod kuralları olarak okunur. Yalnız varsayılan dala açılan MR'larda ve hedef daldan okunurlar; böylece bir MR kendi kurallarını değiştiremez.

Her tur, hangi kurallarla çalıştığını kaydeder.

## Ajanınızın kullanabileceği araçlar

- Önceden onaylı olanlar: yalnız CR + QA araçları (ve salt okunur `qa_rules`).
- Elle başlattığınız çalışmalar için eklediğiniz ek araçlar: Skill, Read, Grep, Glob, salt okunur PatchMan araçları ya da başka bir MCP sunucusunun araçları. **PatchMan başka bir sunucunun aracının ne yaptığını denetleyemez; yalnız okuma yapanları ekleyin.** Ajan güvenilmeyen MR içeriğini okur.
- Gece çalışmasına hiçbir zaman ek araç verilmez.

## Testler, otomasyon ve raporlar

- Test case'ler bir MR'a ya da Jira anahtarına bağlanabilir. Ajanınız bunları kabul kriterlerinden taslak olarak yazabilir; bir kişi etkinleştirene kadar **taslak** kalırlar. Sonuçlar MR'a ya da Jira'ya gönderilebilir.
- **Otomasyon:** Mac'inizde ajanınızın gece çalışması, sunucuda zamanlanmış test koşumları, Slack ya da Microsoft Teams'e MR olayları ve günlük özet.
- **Raporlar:** takım düzeyinde eğilimler (sinyaller, teslim süresi, test başarı oranı, hatalar, AI bulguları); hiçbir zaman kişi bazında değil.
