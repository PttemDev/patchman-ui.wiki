# Kendi sunucunu kurmak

*[English](Self-Hosting)*

Bir ekip için bir backend ([patchman-api](https://github.com/PttemDev/patchman-api), Go) ve web arayüzü ([patchman-ui](https://github.com/PttemDev/patchman-ui), React) çalıştırırsınız. Kullanıcılar tarayıcıdan ya da masaüstü uygulamasından giriş yapar; koleksiyonları, bağlantıları, panoları ve notları çalışma alanları ve rollerle paylaşır.

> Web arayüzü backend olmadan çalışmaz. Tek başına çalışan tek parça masaüstü uygulamasıdır.

## Yerelde deneyin (SQLite, başka servis gerekmez)

Gereksinimler: Go 1.26 (en son 1.26.x yaması), Node.js 22 ve npm, `openssl`.

```bash
git clone https://github.com/PttemDev/patchman-api.git
git clone https://github.com/PttemDev/patchman-ui.git

# 1. Backend, :8085
cd patchman-api
mkdir -p bin data
go build -o bin/patchman-server ./cmd/server
JWT_SECRET=$(openssl rand -hex 32) \
GITLAB_TOKEN_ENC_KEY=$(openssl rand -base64 32) \
DB_DRIVER=sqlite DB_PATH=./data/patchman.db PORT=8085 \
ALLOWED_REDIRECT_ORIGINS=http://localhost:3000 \
REALTIME_ALLOWED_ORIGINS=http://localhost:3000 \
./bin/patchman-server

# 2. Web arayüzü, :3000 (/api ve /mock isteklerini :8085'e yönlendirir)
cd ../patchman-ui
npm ci
npm run dev
```

<http://localhost:3000> adresini açın, **Sign up** ile ilk hesabı oluşturun. Bu hesabı yönetici yapmak için `DEFAULT_ADMIN_EMAIL` değişkenine e-posta adresini yazıp backend'i yeniden başlatın.

## Canlı ortam: PostgreSQL ve Docker

`DB_DRIVER=sqlite` verilmedikçe sunucu modu PostgreSQL kullanır.

```bash
# Backend
docker build -t patchman-api .
docker run -p 8085:8085 --env-file .env patchman-api

# Web arayüzü (statik dosyalar; VITE_API_URL build sırasında gömülür)
docker build --build-arg VITE_API_URL=https://patchman.example.com/api -t patchman-ui .
docker run -p 3000:3000 patchman-ui
```

İmajların içine `.env` dosyası konmaz. patchman-api'deki `.env.example` dosyasından başlayın.

## Doğru ayarlanması gerekenler

| Değişken | Neden önemli |
|---|---|
| `JWT_SECRET` | Oturumları imzalar. **Canlı ortamda zorunlu.** Değişirse herkesin oturumu kapanır. |
| `GITLAB_TOKEN_ENC_KEY` | 32 rastgele baytın Base64 hali (`openssl rand -base64 32`). Kayıtlı **bütün** bağlantı gizli değerlerinin ana anahtarı (adı tarihsel). Değişir ya da kaybolursa kayıtlı gizli değerler çözülemez. Yoksa bağlantı rotaları kapalı kalır. **Yedekleyin.** |
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_SSLMODE` | PostgreSQL. Compose dosyasındaki geliştirme değerlerini kullanmayın. |
| `DEFAULT_ADMIN_EMAIL` | Bu hesap açılışta yönetici yapılır ve yetkisi düşürülemez. |
| `ALLOWED_EMAIL_DOMAINS` | Kayıt olmayı kendi alan adlarınızla sınırlar. |
| `ALLOWED_REDIRECT_ORIGINS`, `REALTIME_ALLOWED_ORIGINS` | Web arayüzünün adresi; SSO yönlendirmeleri ve pano ortak çalışması için. |
| `SESSION_TTL`, `SESSION_IDLE_TTL` | Oturum süresi ve isteğe bağlı boşta kalma süresi. |
| `GITLAB_BASE_URL`, `GITLAB_OAUTH_CLIENT_ID`, `GITLAB_OAUTH_CLIENT_SECRET` | "GitLab ile giriş" ve Git araçları. GitHub ve Google girişinin kendi ayarları var; giriş düğmesi yalnız ayarlandığında görünür. |

Tam liste README'deki [Configuration bölümünde](https://github.com/PttemDev/patchman-ui#configuration) ve `.env.example` dosyasında.

## Masaüstü uygulamasını sunucunuza bağlamak

Masaüstü uygulamasında sunucuyu **Ayarlar → Sunucu** altında ekleyin. Adres `/api` ile biter, örneğin `https://patchman.example.com/api` (yerel bir container için `http://localhost:8085/api`). Uygulama kendi yerel backend'iyle internetsiz çalışmaya devam eder; senkronize etmek için sunucuya sonradan da giriş yapabilirsiniz.

## Güvenlik kontrol listesi

- HTTPS üzerinden yayınlayın.
- Güçlü bir `JWT_SECRET` verin; `GITLAB_TOKEN_ENC_KEY`'i gizli tutun ve yedekleyin.
- Veritabanı kullanıcı adı ve şifresini değiştirin.
- Yalnız kendi ekibinizin kayıt olabilmesi için `ALLOWED_EMAIL_DOMAINS` ya da SSO kullanın.
- Güvenlik açıklarını [SECURITY.md](https://github.com/PttemDev/patchman-api/blob/master/SECURITY.md)'de anlatıldığı gibi gizli olarak bildirin.
