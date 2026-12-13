# Seerr headless bootstrap and E2E feasibility

**Question:** Can a fresh Seerr container reach a usable API key and initialized state without the UI wizard, so configarr's arr E2E suite can drive it like Sonarr/Radarr?

**Gist:** Yes. The `API_KEY` env var fixes the key, but the key authenticates *as user id 1*, and a fresh DB has no users. Every `/settings/*` call returns 403 until an admin row exists. The only first-party ways to create that row are a Plex or Jellyfin/Emby login. Inserting one SQLite row (`id=1, permissions=2`) after first boot unlocks the whole admin API, and `POST /settings/initialize` then flips `initialized`. Verified against `ghcr.io/seerr-team/seerr:v3.5.2`. The bootstrap is roughly one `docker exec` line, so E2E is feasible and in scope.

Sources: seerr-team/seerr `main` @ [`a60e1da`](https://github.com/seerr-team/seerr/tree/a60e1da63d94d28c417141ce49eeb25faaaf4b5a) (2026-12-05). For the files cited below, it is identical to tag `v3.5.2` except for an unrelated `/settings/cache` change (`git diff v3.5.2 a60e1da`). Abbreviation: `src/` means `https://github.com/seerr-team/seerr/blob/a60e1da63d94d28c417141ce49eeb25faaaf4b5a/`.

## 1. Image, tags, config layout, API key

- Image: `ghcr.io/seerr-team/seerr`, with a Docker Hub mirror at `seerr/seerr`. Tags are `latest`, `vX.Y.Z`, `vX`, `vX.Y` and `develop`. Port 5055, runs as `node` (UID 1000), config at `/app/config` ([docs: Docker](https://docs.seerr.dev/getting-started/docker/)). The latest release tag is `v3.5.2` (`git ls-remote --tags`).
- Docs healthcheck: `wget --spider http://localhost:5055/api/v1/settings/public` ([docs: Docker](https://docs.seerr.dev/getting-started/docker/)).
- Settings live in `$CONFIG_DIRECTORY/settings.json`, default `/app/config/settings.json` (`src/server/lib/settings/index.ts:396-398`). The SQLite DB is `config/db/db.sqlite3` (`src/server/datasource.ts:105-123`). Postgres is optional via `DB_*` env (`datasource.ts:140-167`).
- On load, an empty `main.apiKey` is generated. If `API_KEY` is set, the env value wins over the file (`settings/index.ts:805-861`). The docs state this too: "you can use the API_KEY environment variable. Whatever that variable is set to will be your API key." ([docs/using-seerr/settings/general.md](https://github.com/seerr-team/seerr/blob/a60e1da63d94d28c417141ce49eeb25faaaf4b5a/docs/using-seerr/settings/general.md)).
- A pre-seeded `settings.json` also works. `load()` merges the file over the defaults and keeps an existing `main.apiKey` (`settings/index.ts:822-880`). Upstream Cypress does exactly this with [`cypress/config/settings.cypress.json`](https://github.com/seerr-team/seerr/blob/a60e1da63d94d28c417141ce49eeb25faaaf4b5a/cypress/config/settings.cypress.json) (`apiKey: "testkey"`, `public.initialized: true`). For configarr, the env var alone is enough, matching the `*__AUTH__APIKEY` pattern in `tests/arr-e2e/docker-compose.yml`.

## 2. Is a media-server login required? What works before `initialized`?

- **`initialized` gates nothing server-side.** It is only read in `settings/index.ts` and written by `/settings/initialize` (grep over `server/`). The frontend wizard is its only consumer.
- **A user row is the real gate.** `checkUser` maps `X-API-Key == settings.main.apiKey` to the user with `id = 1`, or to `X-API-User` (`src/server/middleware/auth.ts:13-24`). `isAuthenticated` returns 403 when `req.user` is missing (`auth.ts:48-54`). `/settings/*` requires `Permission.ADMIN` (`src/server/routes/index.ts:156`). On a fresh DB there is no user 1, so the API key is useless.
- Unauthenticated endpoints that work on a fresh boot include `GET /status`, `/status/appdata`, `/settings/public` and some TMDB passthroughs (`routes/index.ts:50-121, 221-415`).
- First-party ways to create the admin:
  - `POST /auth/plex` creates admin id 1 when the user table is empty, but needs a real plex.tv token (`src/server/routes/auth.ts:69-113`). This is not viable in CI.
  - `POST /auth/jellyfin` creates admin id 1 when the table is empty. The Jellyfin login must succeed against a live server whose user is a Jellyfin administrator, and the body must carry `serverType` 2 or 3 (`auth.ts:255-390`). This is viable only with an extra Jellyfin container plus Jellyfin's own startup wizard.
  - `POST /auth/local` only signs in existing users and never creates one (`auth.ts:862-900`). `/user` creation sits behind `isAuthenticated()` (`routes/index.ts:112`). That leaves no local-admin bootstrap.
- Demo mode (`UNSAFE_DO_NOT_USE_DEMO=true`) seeds users but then **deletes** `admin@seerr.dev`, leaving only a `permissions=32` demo user (`src/server/utils/demoMode.ts:10-27`). It also copies a Cypress settings file that is not part of the image. It is unusable for this purpose.
- Upstream's own E2E seeds users straight into the DB (`src/server/utils/seedTestDb.ts:34-75`, `src/server/scripts/prepareTestDb.ts`). The admin row there is `permissions = 2` (ADMIN). That is precedent for DB seeding.

## 3. API path that completes initialization

`POST /api/v1/settings/initialize` sets `public.initialized = true` and saves. It requires ADMIN (`src/server/routes/settings/index.ts:869-880`). Sonarr and Radarr can be added before or after it: `POST /settings/sonarr` stores the body without contacting Sonarr (`src/server/routes/settings/sonarr.ts:15-37`). Only `/settings/sonarr/test` connects.

## 4. Empirical check (v3.5.2, about 1 minute)

```sh
docker run -d --name seerr-probe -e API_KEY=e2etestapikey0123456789abcdef012 -p 15055:5055 ghcr.io/seerr-team/seerr:v3.5.2
curl /api/v1/settings/public            # 200 {"initialized":false,"mediaServerType":4,...}
curl -H X-API-Key:… /api/v1/settings/sonarr   # 403 "You do not have permission…"
docker exec seerr-probe node -e "const s=require('/app/node_modules/sqlite3');new s.Database('/app/config/db/db.sqlite3').run(\"insert into user (id,email,username,permissions,avatar,userType) values (1,'admin@e2e.local','admin',2,'',2)\")"
curl -H X-API-Key:… /api/v1/settings/sonarr   # 200 []
curl -X POST … /api/v1/settings/sonarr {…hostname:"sonarr"…}  # 201, no connectivity check
curl -X POST … /api/v1/settings/initialize    # 200 {"initialized":true}
curl -H X-API-Key:… /api/v1/settings/main     # 200, apiKey == env value
```

Notes:
- The schema exists only after first boot, because production runs migrations at startup (`src/server/index.ts:70-83`). Seeding therefore has to happen after the healthcheck passes.
- The image has `node` and the `sqlite3` module but no `sqlite3` CLI.
- `userType=2` is LOCAL (`src/server/constants/user.ts`). `mediaServerType` stays 4 (NOT_CONFIGURED, `src/server/constants/server.ts`), which does not block `/settings/*`.

## 5. Verdict

- **E2E is feasible.** The recipe:
  1. Add a compose service on `ghcr.io/seerr-team/seerr:<pinned>@sha256` with `API_KEY=<E2E_API_KEY>` and the docs healthcheck.
  2. In `globalSetup`, after the service is healthy, run `docker exec … node -e "<insert or ignore user id=1 permissions=2>"`, which is idempotent on a reused volume.
  3. Optionally call `POST /settings/initialize`.
- Possible alternative: pre-seed a fixture `db.sqlite3` and let startup migrations upgrade it. This is more fragile because it puts a binary fixture under version pinning.
- **Bootstrap cost is small, and Seerr support is in scope.** The cost is one exec step beyond the *arr pattern. No media server is needed.
- Risks:
  - The seed relies on internal DB schema (`user` table columns, `id=1` convention) rather than a public contract. A pinned image plus Renovate bumps keeps breakage visible.
  - Postgres-backed setups are irrelevant for E2E.
  - Seerr still requires the media-server wizard for real users. configarr docs should state that the instance must already be set up (API key from Settings → General).
