# Shoot Project

A fast, responsive marketing site with member accounts and a CMS, inspired by
[shootix.ae](https://shootix.ae). Hero: **"You brief. We shoot."**

- Visitors learn the offer on a single scrolling page and contact the business on WhatsApp.
- Visitors register and log in as a *seeker* (needs a professional) or a *provider* (is one).
- The owner edits every landing-page section and the WhatsApp number in the CMS.
- Visitors build a brief in one sentence ("I need a photographer for an event on … for 2 hours in Dubai, shot by anyone") whose words all come from the CMS; the brief is recorded and handed to WhatsApp.
- The target audience (personas and categories) is CMS data: switching from
  photographers to teachers needs no code change.
- English and Arabic (RTL), light and dark, on the site and in the CMS.

## Status

Feature 001 (landing page, brief builder, accounts, CMS, personas, Arabic/RTL,
light/dark) is implemented in `apps/web` and `packages/domain`. Not yet done:
the usability sessions with real participants (T106) and a first deploy.

| Artifact | Path |
|----------|------|
| Constitution | `.specify/memory/constitution.md` |
| Feature spec | `specs/001-landing-auth-cms/spec.md` |
| Plan + design | `specs/001-landing-auth-cms/{plan,research,data-model,quickstart}.md`, `contracts/` |
| Tasks | `specs/001-landing-auth-cms/tasks.md` |
| Roadmap + later features | `specs/ROADMAP.md`, `specs/002…005-*/spec.md` |
| Project skills | `.claude/skills/{payload-cms,nextjs-frontend,testing-strategy,persona-extensibility,ui-design}` |
| Product + design authority | `PRODUCT.md`, `DESIGN.md`, `.impeccable/surfaces/`, `.impeccable/mocks/decision/brief-bar.html` |

## Stack

Next.js 16 (App Router, React 19) + Payload CMS 3.93 + PostgreSQL 17 (committed
migrations) in one deployable app,
TypeScript everywhere, pnpm workspaces (`apps/web`, `packages/domain`,
`packages/config`), Tailwind CSS, Vitest, Playwright, Lighthouse CI.

## Getting started

```bash
nvm use                                   # Node 24
pnpm install
cp apps/web/.env.example apps/web/.env    # then fill the secrets
docker compose up -d postgres
pnpm db:migrate
pnpm seed                                 # default bilingual content + first admin
pnpm dev                                  # http://localhost:3000, admin at /admin
```

## Checks

```bash
pnpm typecheck && pnpm lint               # lint includes the logical-CSS (RTL) check
pnpm test                                 # domain + unit + component + integration (Docker needed)
pnpm test:coverage                        # domain 100 %, app ≥ 80 %
pnpm build && pnpm test:e2e               # Playwright: mobile, desktop, no-JS, Arabic, dark
npx @lhci/cli autorun --config=lighthouserc.json
```

## Docker

Two compose files:

| File | Used for | What it runs |
|---|---|---|
| `docker-compose.yml` | Development and tests | PostgreSQL only; the app runs on your machine with `pnpm dev` |
| `docker-compose.prod.yml` | Production, or a production build on your machine | PostgreSQL, migrations, the web app, the cron scheduler, the seed |

### Development

PostgreSQL runs in Docker; Next.js and Payload run on your machine, so edits reload instantly.

```bash
docker compose up -d --wait postgres      # PostgreSQL 17 on localhost:5432 (user, password, database: shoot)
pnpm db:migrate
pnpm seed                                 # once: default bilingual content + first admin
pnpm dev                                  # http://localhost:3000, admin at /admin
```

- `apps/web/.env` must point at it: `DATABASE_URI=postgres://shoot:shoot@127.0.0.1:5432/shoot`
  (the value in `.env.example`). If it points at a hosted database, `pnpm dev`, `pnpm db:migrate` and
  `pnpm seed` work on that database, and the seed rewrites its Site settings.
- In VS Code, **Dev: website** starts the container first (task `db: up`).
- Sign-in codes go to the console provider: read the newest with `pnpm --filter web otp:last`.
- `docker compose stop postgres` stops it; `docker compose down -v` also deletes the local data.
- Integration tests (`pnpm test`) start their own throwaway PostgreSQL with Testcontainers: Docker
  only has to be running.
- The mobile app talks to this server with `apps/mobile/env/development.env` (iOS simulator) or
  `env/android.env` (Android emulator), see [Mobile app](#mobile-app).

### Production build on your machine

To try the real image locally before deploying. All the commands below use one alias:

```bash
alias dc='docker compose -f docker-compose.prod.yml --env-file .env.docker'

cp .env.docker.example .env.docker        # fill the secrets: openssl rand -hex 32
dc up --build -d                          # http://localhost:3000 and :3001
dc --profile tools run --rm seed          # once, on a new database
```

Keep `NEXT_PUBLIC_SITE_URL=http://localhost:3000`: the stack then counts as local, so sign-in codes use
the console provider with `OTP_FIXED_CODE` (default `123456`) and nothing is sent. Building the image
runs `next build`, which does not fit in Docker Desktop's default 4 GB: give Docker more memory
(Settings → Resources → Memory, then Apply & restart) or build on CI.

| Service | What it does |
|---|---|
| `postgres` | PostgreSQL 17, data in the `pgdata-prod` volume (no host port) |
| `migrate` | `payload migrate`, then exits; `web` starts only after it succeeds |
| `web` | The standalone server (`apps/web/Dockerfile`, target `runner`): `WEB_REPLICAS` instances on `WEB_PORTS` (default 2 on 3000–3001), health check `GET /api/health` |
| `cron` | Calls `GET /api/cron/cleanup` and `GET /api/cron/bookings` with `Authorization: Bearer $CRON_SECRET` every 15 minutes |
| `seed` | Profile `tools`: default bilingual content and the first admin (`SEED_ADMIN_*`). It rewrites Site settings: new databases only |

### Production server

1. **Server**: Docker with Compose v2. Build the image there only if it has more than 4 GB of memory
   for Docker; otherwise build on CI and push it to a registry.
2. **Settings**: `cp .env.docker.example .env.docker` and fill it in (each variable is explained in
   `apps/web/.env.example`):
   - `POSTGRES_PASSWORD` and the secrets (`PAYLOAD_SECRET`, `PREVIEW_SECRET`, `CRON_SECRET`,
     `OTP_HMAC_SECRET`), each from `openssl rand -hex 32`. Set the database password before the first
     start: it is stored in the data volume, and changing it later does not change the database.
   - `NEXT_PUBLIC_SITE_URL=https://your-domain`. It is compiled into the image, so rebuild after changing it.
   - Sign-in codes: `OTP_PROVIDER=unifonic` with its four variables, and remove `OTP_FIXED_CODE`. The
     console provider is refused on a real address (only a throwaway test server may use it, with
     `OTP_ALLOW_FIXED_CODE=1` and `OTP_FIXED_CODE`).
   - Uploads: without the `S3_*` variables they stay in the `media` and `identity-documents` volumes,
     which is fine on one server. Use S3 or R2 for more than one server.
   - As needed: Stripe (`STRIPE_*`, webhook `https://your-domain/api/webhooks/stripe`), push
     (`FCM_SERVICE_ACCOUNT`), maps (`MAPS_PROVIDER`), app links (`APP_IOS_APP_IDS`, `APP_ANDROID_*`).
   - Leave the switches `PUSH_PROVIDER`, `PAYMENT_PROVIDER`, `MAPS_PROVIDER` and `OTP_ALLOW_FIXED_CODE`
     commented out unless you set them: an empty value is refused at startup.
   - A managed database: set `DATABASE_URI`. The bundled `postgres` service still starts, unused.
3. **Start**: `dc up --build -d`, then `dc --profile tools run --rm seed` once on a new database.
4. **TLS**: put a reverse proxy in front of the web instances. With Caddy (it gets the certificate itself):

   ```
   your-domain {
     reverse_proxy localhost:3000 localhost:3001
   }
   ```

Running it:

```bash
git pull && dc up --build -d              # update: rebuilds, migrates, then restarts web
dc ps                                     # state and health of each service
dc logs -f web cron                       # logs
dc exec -T postgres pg_dump -U shoot -Fc shoot > shoot-$(date +%F).dump    # backup
dc stop web cron && dc exec -T postgres pg_restore -U shoot -d shoot --clean < shoot-2026-12-02.dump && dc start web cron   # restore
dc down                                   # stop (volumes, and so the data, are kept)
```

More instances: `WEB_REPLICAS=3` and `WEB_PORTS=3000-3002` in `.env.docker`, and list the new port in the proxy.

### Docker notes

- Every `dc` command needs `--env-file .env.docker` (the alias has it). Without it compose stops with
  "run with --env-file .env.docker".
- No env file is copied into an image (`.dockerignore`): `apps/web/.env` holds real secrets, and values
  arrive at runtime from `.env.docker`. `.env.docker` is git-ignored; `.env.docker.example` is committed.
- The build sends about 30 MB to Docker. `.dockerignore` must not get `!**/…` exceptions: they make
  Docker walk every excluded folder, `.claude` worktrees included (many gigabytes).
- The Node heap for `next build` is `--build-arg BUILD_HEAP_MB` (default 4096).

## Mobile app

The Flutter app (`apps/mobile`) takes its settings at build time from the files in `apps/mobile/env/`
(no secrets in them; the Firebase values stay in the git-ignored `firebase.env.json`):

| File | API | For |
|---|---|---|
| `env/development.env` | `http://localhost:3000` | iOS simulator, desktop (`pnpm dev` or the Docker stack) |
| `env/android.env` | `http://10.0.2.2:3000` | Android emulator |
| `env/device.env` | your Mac's LAN address | a phone on the same Wi-Fi: copy `device.env.example` |
| `env/staging.env` | your staging address | copy `staging.env.example` |
| `env/production.env` | `https://shoot-project.vercel.app` | release builds |

```bash
cd apps/mobile
flutter run --dart-define-from-file=env/development.env
flutter run --dart-define-from-file=env/android.env --dart-define-from-file=firebase.env.json
flutter build appbundle --dart-define-from-file=env/production.env --dart-define-from-file=firebase.env.json
```

VS Code has launch entries for the simulator, the emulator and the production API (`App: …`).

## Production

Two ways to run it: Docker on your own server ([Production server](#production-server)), or Vercel,
where `vercel.json` runs `payload migrate` before each build and schedules the cron routes. Either way:

- `GET /api/cron/bookings` and `GET /api/cron/cleanup`, with `Authorization: Bearer $CRON_SECRET`, should
  run every 15 minutes: bookings expires quotations, lapses unanswered booking requests, schedules paid
  bookings on the shoot day and flags unconfirmed deliveries. The Docker `cron` service does that;
  `vercel.json` runs them once a day (03:00 and 03:30 UTC).
- Prices, travel fees, extras and promo codes are entered in the admin under **Prices** (the default
  seed invents none); Quick Match wording, time windows and payment instructions are in
  **Site settings → Quick match**.
- Rotating `PAYLOAD_SECRET` invalidates the private quotation links already sent.

See `CLAUDE.md` for the Spec Kit workflow and conventions.
