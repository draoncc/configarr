# Seerr settings API surface

Question: what does the Seerr API expose for configuration, and how does it behave? Researched 2026-12-13.

**Gist:** Seerr settings live in one `settings.json` behind admin-only `/api/v1/settings/*` routes. Use the `X-Api-Key` header. Writes are `POST`, except `PUT` for arr servers and libraries. Arr servers get positional, server-assigned numeric IDs, and `POST` is not idempotent, so a sync must diff and then use `PUT`/`POST`/`DELETE` itself. The caller supplies arr profile, root folder and tag **IDs**. Seerr only offers `/test` to list them. A fetchable OpenAPI 3.0 YAML spec exists, and `swagger-typescript-api` can read it.

## Sources

All source paths are in `seerr-team/seerr` at `develop` commit `a60e1da63d94d28c417141ce49eeb25faaaf4b5a` (latest release `v3.5.2`, 2026-11-12):

- Spec: `seerr-api.yml` — https://raw.githubusercontent.com/seerr-team/seerr/refs/heads/develop/seerr-api.yml (linked from https://docs.seerr.dev/api/seerr-api/)
- Routes: `server/routes/index.ts`, `server/routes/settings/{index,radarr,sonarr,notifications}.ts`, `server/routes/auth.ts`
- Store: `server/lib/settings/index.ts`
- Auth: `server/middleware/auth.ts`
- Spec validation and the Swagger UI: `server/index.ts` (around line 236)
- Enums: `server/constants/server.ts`, `server/lib/notifications/index.ts`

## Endpoint map (prefix `/api/v1`)

`server/routes/index.ts:156` mounts all of `/settings` behind `isAuthenticated(Permission.ADMIN)`. Exceptions: `GET /settings/public` (no auth), `GET /settings/discover` and `/settings/notifications/pushover/sounds` (any logged-in user).

| Area | Read | Write | Notes |
|---|---|---|---|
| Main | `GET /settings/main` | `POST /settings/main` | Partial deep merge (see below) |
| Network | `GET /settings/network` | `POST /settings/network` | Partial deep merge. Holds proxy, csrf, trustProxy, dnsCache |
| API key | — | `POST /settings/main/regenerate` | Rotates the key. Never call this from a sync |
| Radarr | `GET /settings/radarr` | `POST /settings/radarr`, `PUT /settings/radarr/{id}`, `DELETE /settings/radarr/{id}` | `POST /settings/radarr/test`, `GET /settings/radarr/{id}/profiles` |
| Sonarr | `GET /settings/sonarr` | `POST`, `PUT /{id}`, `DELETE /{id}` | `POST /settings/sonarr/test` (no `/{id}/profiles` route) |
| Jellyfin/Emby | `GET /settings/jellyfin` | `POST /settings/jellyfin` | Tests the connection before it saves. Libraries: `GET /settings/jellyfin/library`, `POST …/library/sync`, `PUT …/library/{libraryId}` `{enabled}` |
| Plex | `GET /settings/plex` | `POST /settings/plex` | Tests the connection with the **admin user's plexToken**. Libraries: same shape as Jellyfin |
| Tautulli | `GET /settings/tautulli` | `POST /settings/tautulli` | |
| Metadata | `GET /settings/metadatas` | `PUT /settings/metadatas` | Plus `/test` |
| Notifications | `GET /settings/notifications/{agent}` | `POST /settings/notifications/{agent}` | Agents: `discord, email, gotify, ntfy, pushbullet, pushover, slack, telegram, webhook, webpush`. Plus `POST …/{agent}/test` |
| Jobs | `GET /settings/jobs` | `POST /settings/jobs/{jobId}/schedule` | Plus `run` and `cancel` |
| Discover sliders | `GET /settings/discover` | `POST /settings/discover`, `POST /settings/discover/add`, `PUT /settings/discover/{sliderId}`, `DELETE /settings/discover/{sliderId}`, `GET /settings/discover/reset` | |
| Setup | `GET /settings/public` (`initialized`) | `POST /settings/initialize` | Sets `public.initialized = true` |

### Payload shapes (`server/lib/settings/index.ts`)

- **MainSettings:** `apiKey, applicationTitle, applicationUrl, cacheImages, defaultPermissions` (bitmask), `defaultQuotas{movie,tv:{quotaLimit,quotaDays}}, hideAvailable, hideBlocklisted, hideRequested, localLogin, mediaServerLogin, newPlexLogin, discoverRegion, streamingRegion, originalLanguage, blocklistRegion, blocklistLanguage, blocklistedTags, blocklistedTagsLimit, mediaServerType` (1=Plex, 2=Jellyfin, 3=Emby, 4=not configured; `server/constants/server.ts`), `partialRequestsEnabled, enableSpecialEpisodes, locale, youtubeUrl, versionCheck`.
- **DVRSettings** (shared by Radarr and Sonarr): `id, name, hostname, port, apiKey, useSsl, baseUrl?, activeProfileId, activeProfileName, activeDirectory, tags:number[], is4k, isDefault, externalUrl?, syncEnabled, preventSearch, tagRequests, overrideRule:number[]`.
  - Radarr adds `minimumAvailability`.
  - Sonarr adds `seriesType, animeSeriesType, activeAnimeProfileId?, activeAnimeProfileName?, activeAnimeDirectory?, activeLanguageProfileId?, activeAnimeLanguageProfileId?, animeTags?:number[], enableSeasonFolders, monitorNewItems`.
- **JellyfinSettings:** `name, ip, port, useSsl, urlBase, externalHostname, jellyfinForgotPasswordUrl, libraries[], serverId, apiKey`. Emby uses the same `jellyfin` block with `main.mediaServerType = 3`.
- **PlexSettings:** `name, machineId, ip, port, useSsl, libraries[], webAppUrl`.
- **Library:** `{id, name, enabled, type: 'show'|'movie', lastScan?}`.
- **Notification agent:** `{enabled, embedPoster, types?: number, options: {...}}`. `types` is a bitmask from `server/lib/notifications/index.ts` (`MEDIA_PENDING=2 … MEDIA_AUTO_REQUESTED=4096`). Webhook `options.jsonPayload` is sent as a JSON string and stored base64-encoded. `GET` returns it decoded.

## How arr profiles, root folders and tags are referenced

The caller sends **raw arr IDs and names**:

- `activeProfileId` together with a denormalised `activeProfileName`
- `activeDirectory` as a root-folder **path string**, not an ID
- `tags` / `animeTags` as arr tag **IDs**
- `activeLanguageProfileId`, used only for Sonarr v3

Seerr does not resolve names to IDs when it saves.

`POST /settings/{radarr|sonarr}/test` takes `{hostname, port, apiKey, useSsl, baseUrl}`. It proxies to the arr `/api/v3` and returns `{profiles, rootFolders:[{id,path}], tags, urlBase}`. Sonarr's response also includes `languageProfiles`, which is non-null only when Sonarr's major version is 3 or lower (`sonarr.ts:39-75`, `radarr.ts:39-77`). The UI uses it to fill dropdowns. A configarr sync could call it, or query the arr directly, since configarr already has arr clients.

`GET /settings/radarr/{id}/profiles` returns `[{id,name}]` for a Radarr server that is already saved.

## Auth

The spec's `securitySchemes` lists `cookieAuth` (`connect.sid`) and `apiKey` (`X-Api-Key` header). Either is accepted globally (`seerr-api.yml` tail `security:`).

`checkUser` (`server/middleware/auth.ts`):

- When `X-API-Key` equals `settings.main.apiKey`, the request acts as **user id 1**, or as `X-API-User`. Otherwise it falls back to the session cookie.
- Every settings route needs ADMIN, and user 1 is the admin, so the API key alone is enough for all config endpoints.

Bootstrap caveats:

- The key is generated on first start. The `API_KEY` env var overrides and pins it (`settings/index.ts:799-860`).
- Before setup, user 1 does not exist, so the API key resolves to no user and gets **403**.
- The admin user and `mediaServerType` are created through `POST /auth/plex` or `POST /auth/jellyfin` (with `hostname, port, urlBase, useSsl, serverType`; `auth.ts:255-440`). These need real media-server credentials.
- `POST /settings/plex` and `POST /settings/jellyfin` also read user 1's `plexToken` / `jellyfinDeviceId` (`findOneOrFail`).
- So a configarr sync can only manage an instance that a human or the auth endpoint has already set up.

## Write semantics

- **`POST /settings/main` and `/network`:** a partial deep merge. lodash `merge` runs in the route, then the setter's `mergeSettings` runs, which replaces arrays wholesale (`settings/index.ts:12`). Sending the same body twice gives the same state, so these are idempotent. The response is the full object.
- **`POST /settings/notifications/{agent}`:** a **full replace** of that agent object (`settings.notifications.agents.discord = req.body`). Webhook rebuilds the object from known fields. Idempotent.
- **`POST /settings/{radarr|sonarr}`:** creates a server.
  - There is no request validation beyond the OpenAPI validator.
  - The server assigns `id = last.id + 1`, or 0 when the list is empty. IDs are therefore positional, and deleting the last server lets its ID be reused.
  - It returns 201 with the new object.
  - It is **not idempotent**: a second identical POST makes a duplicate. If `isDefault` is set, it clears `isDefault` on other servers with the same `is4k`.
- **`PUT /settings/{radarr|sonarr}/{id}`:** a **full replace**, `{...req.body, id}`. Omitted fields are dropped. Returns 404 if the ID is unknown. Idempotent. Has the same `isDefault` side effect.
- **`DELETE /settings/{radarr|sonarr}/{id}`:** splices the server out and returns it.
- **`POST /settings/jellyfin` and `/plex`:** a shallow merge (`Object.assign`) after a live connection test. They overwrite `serverId`/`machineId` and `name`, and return 500 when the server is unreachable. Idempotent if the server is reachable.
- **`PUT …/library/{id}`:** only sets `enabled`. The library must already be present, so run `POST …/library/sync` first. `library/sync` rebuilds the list and keeps existing `enabled` flags.
- **Validation:** `express-openapi-validator` runs with `validateRequests: true` (`server/index.ts:239-244`), so bodies must match the spec. The spec's `RadarrSettings` and `SonarrSettings` schemas omit `tags, tagRequests, overrideRule, seriesType, animeSeriesType, animeTags, monitorNewItems`. These still pass because extra properties are not forbidden, but generated types will lack them. That gap should be recorded as a TS intersection, as the project's CLAUDE.md requires.
- **Identity for diffing:** servers have no natural key. Configarr would have to match on `name`, or on `hostname`+`port`, and then `PUT` by the matched `id`.
- **Secrets in reads:** `GET` responses include secrets (the arr `apiKey`, the Jellyfin `apiKey`, `main.apiKey` for admins). Mask them in diff and log output.

## OpenAPI spec for `pnpm generateApi`

- **File:** `seerr-api.yml`, OpenAPI `3.0.2`, `info.version: '1.0.0'`. The version is static and does not track the app version.
- **Floating URL:** https://raw.githubusercontent.com/seerr-team/seerr/refs/heads/develop/seerr-api.yml
- **Pinned URL:** use a release tag, e.g. https://raw.githubusercontent.com/seerr-team/seerr/v3.5.2/seerr-api.yml (present at that tag, blob `24b825c7`).
- **Served at runtime:** a running instance serves Swagger UI at `/api-docs`.
- **Older names:** before the rename the file was `jellyseerr-api.yml` (e.g. tag `v2.7.3`). The rename landed in commit `2e2d2a031` (2025-10-06, "rename Jellyseerr -> Seerr, part 1"). Overseerr uses `overseerr-api.yml`.
- **YAML support:** `swagger-typescript-api` handles YAML. `src/util/parse-schema-content.ts` tries `JSON.parse` first and falls back to `YAML.parse`, so adding `seerr: "<url>"` to `OPENAPI_SPECS` in `generate-api.ts` should work. This was not run here.
- **Base path:** routes are under `/api/v1`. The spec's `servers` entry is `{server}/api/v1` (default `http://localhost:5055`), and paths in the spec are relative to it (e.g. `/settings/radarr`). Clients therefore need `baseUrl = <host>/api/v1`.

## Jellyseerr / Overseerr relationship

- **Teams merged:** the Seerr release post (2026-02-10, https://docs.seerr.dev/blog/seerr-release/) says the Jellyseerr and Overseerr teams merged into Seerr.
- **Repo history:** `fallenbagel/jellyseerr` now redirects to `seerr-team/seerr`. Seerr v3.0.0 (2026-02-14) follows Jellyseerr v2.7.3.
- **Overseerr archived:** `sct/overseerr` is archived. Its last release is v1.35.0 (2026-02-15).
- **Shared API:** the API is the same lineage. Overseerr's `server/middleware/auth.ts` (X-Api-Key, acts as user 1) and `server/routes/settings/radarr.ts` (`id = last.id + 1`, same POST/PUT semantics) are effectively identical.
- **Differences:** Overseerr is Plex-only, with no `/settings/jellyfin` and no `mediaServerType` Jellyfin/Emby values. Field sets have drifted: Seerr added `overrideRule`, `ntfy`, `metadatas`, `network`, and blocklist fields.
- **Implication:** a Seerr client would mostly work against Jellyseerr 2.x and Overseerr 1.x for the core arr, main and notification endpoints. Treat that as best-effort, not a supported target.
