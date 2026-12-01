# Sık sorulan sorular

*[English](FAQ)*

**Sunucu gerekli mi?**
Hayır. Masaüstü uygulamasının kendi backend'i vardır; internetsiz ve hesapsız çalışır. Sunucu yalnız ekiple paylaşmak için gerekir.

**Ücretsiz mi?**
Evet. PatchMan MIT lisansıyla açık kaynaktır.

**PatchMan kodumu ya da verimi bir AI servisine gönderiyor mu?**
Hayır. AI özellikleri MCP üzerinden **sizin** ajanınızı (örneğin Claude Code) kullanır. Hangi ajanı, hangi araçları ve hangi token izinlerini vereceğinize siz karar verirsiniz.

**Gizli bilgilerim nerede tutuluyor?**
Bağlantı gizli değerleri şifreli saklanır. Sunucuda, ayarladığınız anahtarla (`GITLAB_TOKEN_ENC_KEY`) şifrelenir. macOS masaüstü uygulamasında anahtar Anahtar Zinciri'ndedir; Windows ve Linux'ta yalnız sizin kullanıcı hesabınızın okuyabildiği bir dosyadadır.

**PatchMan build'leri arasında geçiş yapabilir miyim?**
Evet. Build'ler aynı uygulama kimliğini kullanır; birini diğerinin üzerine kurduğunuzda ayarlarınız, yerel verileriniz ve oturumunuz korunur.

**Hangi veritabanları ve araçlar destekleniyor?**
PostgreSQL (ve Cockroach, Yugabyte, Redshift), MySQL (ve MariaDB, TiDB), SQL Server, MongoDB, BigQuery, Redis, Elasticsearch / OpenSearch, Kafka, RabbitMQ, S3, Kubernetes, Google Cloud, Grafana, Graylog, New Relic ve çeşitli APM'ler, GitLab ve GitHub, Jira. [Özellikler](https://github.com/PttemDev/patchman-ui#features) bölümüne bakın.

**Uygulama hangi dilleri destekliyor?**
İngilizce, Türkçe, İspanyolca ve Çince.

**Intel Mac için build var mı?**
Hayır. Yayınlanan macOS build'i Apple Silicon içindir.

**Bir güvenlik açığını nasıl bildiririm?**
Herkese açık bir issue ile değil, [SECURITY.md](https://github.com/PttemDev/patchman-ui/blob/master/SECURITY.md)'de anlatıldığı gibi gizli olarak.

**Nasıl katkıda bulunabilirim?**
[CONTRIBUTING.md](https://github.com/PttemDev/patchman-ui/blob/master/CONTRIBUTING.md) ve [geliştirici rehberine](https://github.com/PttemDev/patchman-ui/tree/master/docs/dev) bakın.
