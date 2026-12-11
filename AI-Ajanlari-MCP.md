# AI ajanları (MCP)

*[English](AI-Agents-MCP)*

PatchMan, **150'den fazla araca** sahip bir [Model Context Protocol](https://modelcontextprotocol.io) sunucusudur. Claude Code, Claude Desktop ya da Cursor gibi ajanlar HTTP isteği gönderebilir; veritabanlarını, Redis, Elasticsearch, Kafka, RabbitMQ, S3, Kubernetes ve Google Cloud'u sorgulayabilir; merge request, pull request ve CI okuyabilir; koleksiyonları, test case'leri ve mock sunucuları düzenleyebilir; panolara çizim yapabilir ve ortak, uzun süreli bir hafıza tutabilir. Kurulu eklentiler kendi araçlarını ekleyebilir.

## İki bağlanma yolu

| | Uzak (sunucu) | Yerel (masaüstü uygulaması) |
|---|---|---|
| Araçlar nerede çalışır | Sunucuda: sunucunun eriştiği yerlere ulaşır | Masaüstü uygulamasında: bilgisayarınızın eriştiği yerlere ulaşır (localhost, VPN) |
| Bağlantı | `https://<sunucunuz>/api/mcp` adresinde Streamable HTTP | stdio köprüsü `~/.patchman/bin/patchman-mcp` |
| Kimlik doğrulama | **Ayarlar → MCP**'den alınan kişisel token (`pmcp_…`) | Yok: köprü çalışan uygulamayı kendisi bulur |
| İstemcideki adı | `patchman` | `patchman-local` |

İkisi aynı anda eklenebilir. **Ayarlar → MCP** her biri için kopyalanmaya hazır ayarı gösterir.

**Yalın araç modu** (1.83.0+): istemci 8 temel aracı yükleyip kalanları `find_tools` ile bulur ve `call_tool` ile çalıştırır. İlk yükleme yaklaşık 30K token'dan 4K'ya iner. İstemci başına **Ayarlar → MCP**'deki anahtarla, MCP adresine `?tools=lean` ekleyerek, `X-PatchMan-Tools: lean` header'ıyla ya da `patchman-local` için `--lean` ile açılır. Yetki kapsamları ve onaylar doğrudan çağrıdaki gibi çalışır.

**Kısa veri cevapları** (1.83.0+): veritabanı satırları, Elasticsearch sonuçları, Kafka ve Pub/Sub mesajları, Cloud Logging kayıtları ve NRQL satırları kısaltılmış gelir: uzun değerler kesilir, tekrarlanan log mesajları gruplanır ve cevap neyin dışarıda kaldığını ve geri kalanını getiren çağrıyı söyler. Hepsi için `detail=full`, yalnız sayılar için `detail=summary` verin. `run_db_query` varsayılan olarak 50 satır döndürür.

**Claude Code, uzak:**

```bash
claude mcp add --transport http patchman https://<sunucunuz>/api/mcp \
  --header "Authorization: Bearer pmcp_..."
```

**Claude Desktop / Cursor, uzak** (`mcpServers`):

```json
{
  "mcpServers": {
    "patchman": {
      "type": "http",
      "url": "https://<sunucunuz>/api/mcp",
      "headers": { "Authorization": "Bearer pmcp_..." }
    }
  }
}
```

Token'ın değeri oluşturduğunuz anda **bir kez** gösterilir; sunucu yalnız özetini (hash) saklar.

## İzinler

- Her token araç gruplarıyla sınırlanabilir: `collections`, `requests`, `environments`, `testcases`, `mocks`, `connections`, `http`, `db`, `es`, `redis`, `kafka`, `s3`, `k8s`, `git`, `devtools`, `whiteboards`, `notes`, `grafana`, `rabbitmq`, `observability`, `graylog`, `gcp`, ayrıca kurulu her eklenti için `plugin:<id>`.
- Araçlar yalnız rolünüzle erişebildiğiniz bağlantılarla çalışır. Yazma işlemleri uygun yetki ister; bazıları okuma-yazma bağlantısı da ister.
- Araç cevaplarında gizli değerler maskelenir.

## Kayıtlı istekleri çalıştırma

`run_saved_request`, kayıtlı bir isteği **Gönder** düğmesi gibi gönderir: ortamın `{{değişkenleri}}`, path parametreleri, kimlik doğrulama ve gövdeyle (1.82.0 ve sonrası).

- Gizli değerler yalnız koleksiyonda ya da ortamda **Gizli değerleri AI agent'lara göster** açıksa kullanılır; kapalıysa çalıştırma reddedilir ve hangi ayarın açılacağı söylenir. Bir ortamı yalnız görüntüleyenler onun gizli değişkenlerini hiç almaz; gizli değerler cevapta `***` olarak döner.
- Pre-request ve test script'leri, çerez kavanozu (cookie jar) ve digest, AWS, Hawk, NTLM kimlik doğrulaması burada desteklenmez; böyle bir istek kimlik doğrulamasız gönderilmek yerine reddedilir.

`send_http_request` dosyalar dahil formları multipart olarak gönderebilir. Bir formun dosya alanı bilgisayarınızdaki bir dosyayı da gösterebilir (`filePath`):

- Bu yolu yalnız masaüstü uygulaması, istek gönderilirken okur. Barındırılan sunucu reddeder; o durumda dosyayı ekleyin.
- Gizli dosya ve klasörler (`~/.ssh`, `.env` …), `~/Library` / `AppData` ve anahtar ya da sertifika dosyaları (`id_rsa`, `.pem`, `.key`, `.p12` …) asla okunmaz. Dosya en fazla 25 MB olabilir.
- İstek düzenleyicisi böyle bir alanı **yerel yol** etiketiyle gösterir.

## Ajan Hafızası ve Brain

- `remember` her karta bir bilgi kaydeder (bir karar, bir kök neden, bir kural); `recall` kartları yeniden bulur ve ajanın çalıştığı projeye göre sıralar.
- Kartlar projelere göre gruplanır ve ajanın adıyla imzalanır. Hafıza kişisel olabilir, bir ekiple ya da bir iş arkadaşıyla paylaşılabilir: `recall(from: "<isim>")` yalnız o kişinin sizinle paylaştıklarında arar.
- Bir gizli değer filtresi kimlik bilgilerini kabul etmez.
- **Brain** aynı hafızayı canlı bir grafik olarak gösterir.

## CR + QA incelemeleri

Kendi ajanınız CR + QA araçlarıyla merge request'leri inceleyebilir. [CR + QA Hub](CR-QA-Hub-TR) sayfasına bakın.
