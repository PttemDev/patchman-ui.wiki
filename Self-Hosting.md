# Self-hosting the server

*[Türkçe](Sunucu-Kurulumu)*

For a team, run one backend ([patchman-api](https://github.com/PttemDev/patchman-api), Go) and the web UI ([patchman-ui](https://github.com/PttemDev/patchman-ui), React). People sign in from the browser or from the desktop app and share collections, connections, boards and notes with workspaces and roles.

> The web UI doesn't work without the backend. The desktop app is the only part that runs on its own.

## Try it locally (SQLite, no other services)

Requirements: Go 1.26 (latest 1.26.x patch), Node.js 22 and npm, `openssl`.

```bash
git clone https://github.com/PttemDev/patchman-api.git
git clone https://github.com/PttemDev/patchman-ui.git

# 1. Backend on :8085
cd patchman-api
mkdir -p bin data
go build -o bin/patchman-server ./cmd/server
JWT_SECRET=$(openssl rand -hex 32) \
GITLAB_TOKEN_ENC_KEY=$(openssl rand -base64 32) \
DB_DRIVER=sqlite DB_PATH=./data/patchman.db PORT=8085 \
ALLOWED_REDIRECT_ORIGINS=http://localhost:3000 \
REALTIME_ALLOWED_ORIGINS=http://localhost:3000 \
./bin/patchman-server

# 2. Web UI on :3000 (proxies /api and /mock to :8085)
cd ../patchman-ui
npm ci
npm run dev
```

Open <http://localhost:3000>, click **Sign up** and create the first account. To make it the admin, set `DEFAULT_ADMIN_EMAIL` to its address and restart the backend.

## Production: PostgreSQL and Docker

Server mode uses PostgreSQL unless `DB_DRIVER=sqlite`.

```bash
# Backend
docker build -t patchman-api .
docker run -p 8085:8085 --env-file .env patchman-api

# Web UI (static files; VITE_API_URL is baked in at build time)
docker build --build-arg VITE_API_URL=https://patchman.example.com/api -t patchman-ui .
docker run -p 3000:3000 patchman-ui
```

No `.env` file is baked into the images. Start from `.env.example` in patchman-api.

## Settings you must get right

| Variable | Why it matters |
|---|---|
| `JWT_SECRET` | Signs sessions. **Required in production.** If it changes, everyone is signed out. |
| `GITLAB_TOKEN_ENC_KEY` | Base64 of 32 random bytes (`openssl rand -base64 32`). The master key for **all** saved connection secrets (the name is historical). If it changes or is lost, saved secrets can't be decrypted. Without it, connection routes stay off. **Back it up.** |
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_SSLMODE` | PostgreSQL. Don't use the development defaults from the compose file. |
| `DEFAULT_ADMIN_EMAIL` | This account becomes admin on start and can't be demoted. |
| `ALLOWED_EMAIL_DOMAINS` | Limit sign-up to your domains. |
| `ALLOWED_REDIRECT_ORIGINS`, `REALTIME_ALLOWED_ORIGINS` | The web UI's origin, for SSO redirects and whiteboard collaboration. |
| `SESSION_TTL`, `SESSION_IDLE_TTL` | Session lifetime and optional idle timeout. |
| `GITLAB_BASE_URL`, `GITLAB_OAUTH_CLIENT_ID`, `GITLAB_OAUTH_CLIENT_SECRET` | "Sign in with GitLab" and the Git tools. GitHub and Google sign-in have their own settings; a sign-in button only appears when it's configured. |

The full list is in the [Configuration section](https://github.com/PttemDev/patchman-ui#configuration) of the README and in `.env.example`.

## Connecting the desktop app to your server

In the desktop app, add the server under **Settings → Remote**. The URL ends in `/api`, for example `https://patchman.example.com/api` (or `http://localhost:8085/api` for a local container). The app keeps working offline with its own local backend, and you can sign in to the server later to sync.

## Security checklist

- Serve it over HTTPS.
- Set a strong `JWT_SECRET` and keep `GITLAB_TOKEN_ENC_KEY` backed up and secret.
- Change the database credentials.
- Use `ALLOWED_EMAIL_DOMAINS` or SSO so only your people can sign up.
- Report vulnerabilities privately, as described in [SECURITY.md](https://github.com/PttemDev/patchman-api/blob/master/SECURITY.md).
