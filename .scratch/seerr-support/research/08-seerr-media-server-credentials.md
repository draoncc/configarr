# Seerr media-server credentials mechanics

**Question:** How does Seerr v3.5.2 store and accept media-server credentials, so configarr can configure `media_server` headlessly with only `X-Api-Key`? Researched 2026-12-13. Ticket: `issues/08-seerr-media-server-credentials.md`.

**Gist:** Jellyfin/Emby is fully settable over the API. `POST /settings/jellyfin` takes `apiKey` directly. No admin login is needed, and it works with the seeded local admin from research 02. Plex is different. Its token is **not** in `settings.json`. It is user 1's `plexToken` DB column, which only plex.tv-validated flows can write. `POST /settings/plex` still works headlessly when the Plex endpoint accepts an empty token, so an HTTP stub works and a real Plex server does not. Both POSTs re-test live on every call. Neither checks `mediaServerType`. The spec's `readOnly` flags reject `name`, `libraries` and `machineId` in request bodies with 400. On a failed test, Plex **leaks** the rejected values into in-memory settings, and the next unrelated save writes them to disk. A Jellyfin container can be made headless with plain HTTP, so E2E can use a real Jellyfin.

Sources: `seerr-team/seerr` tag `v3.5.2` (commit `18a90b4ed962cc56abc9087e305da5c18a3c7275`). Paths below are relative to `https://github.com/seerr-team/seerr/blob/v3.5.2/`. Empirical checks ran against `ghcr.io/seerr-team/seerr:v3.5.2`, with the admin seeded as in research 02, plus `jellyfin/jellyfin:latest` (reports `Version 12.4.0`, digest `sha256:fea863d0…`) and a 10-line Node HTTP stub for Plex.

Builds on: `01-seerr-settings-api-surface.md` (endpoint map) and `02-seerr-headless-bootstrap.md` (DB-seeded admin, `API_KEY` env). Both are on their own `research/*` branches. Neither is repeated here.

## 1. Jellyfin/Emby: `apiKey` is directly writable

- **Storage:** `settings.jellyfin = {name, ip, port, useSsl, urlBase, externalHostname, jellyfinForgotPasswordUrl, libraries, serverId, apiKey}` lives in `settings.json` (`server/lib/settings/index.ts:47-58`, defaults `:447-458`). Emby uses the same block, with `main.mediaServerType = 3`.
- **Route:** `POST /settings/jellyfin` (`server/routes/settings/index.ts:308-363`) works in four steps:
  1. It loads user 1 (`findOneOrFail`), reading only `jellyfinUserId` and `jellyfinDeviceId`.
  2. It builds `temp = {...settings.jellyfin, ...req.body}` and calls `GET {temp host}/System/Info` with `Token="<temp.apiKey>"`.
  3. On success it runs `Object.assign(settings.jellyfin, req.body)`, then overwrites `serverId = result.Id` and `name = result.ServerName`, then saves.
  4. The response is the whole block, `apiKey` included.
- **Admin requirements:** the admin needs no Jellyfin identity. A null `jellyfinDeviceId` falls back to `base64("BOT_seerr")` (`server/api/jellyfin.ts:147-166`). Verified: with the seeded LOCAL admin and `mediaServerType=4`, `POST {"ip":"jf","port":8096,"useSsl":false,"urlBase":"","apiKey":"<jf key>"}` returned 200.
- **Normal UI path (not needed by configarr):** `POST /auth/jellyfin` logs in as a Jellyfin admin. It then calls Jellyfin `POST /Auth/Keys?App=Seerr`, stores the new key in `settings.jellyfin.apiKey`, and sets `ip/port/urlBase/useSsl/name/serverId` (`server/routes/auth.ts:418-441`, `server/api/jellyfin.ts:588-607`). That flow also writes `jellyfinUserId`, `jellyfinDeviceId` and `jellyfinAuthToken` onto user 1 (`auth.ts:366-410`).
- **Writable vs. server-derived fields:**

| Field | Request body | Notes |
|---|---|---|
| `ip`, `port`, `useSsl`, `urlBase`, `apiKey` | writable | Not in the spec schema, but extra properties are allowed |
| `externalHostname`, `jellyfinForgotPasswordUrl` | writable | In the spec |
| `name` | **400** `request/body/name is read-only` | Spec `readOnly` (`seerr-api.yml:512-540`). Verified |
| `libraries` | **400** read-only | Verified |
| `serverId` | accepted, then **overwritten** by `/System/Info.Id` | The spec only marks `serverID` (capital D) as readOnly. Verified |

- **Spec gap:** the spec's `JellyfinSettings` is stale. It lists `hostname, adminUser, adminPass, serverID` and lacks `ip, port, useSsl, urlBase, apiKey, serverId`. Generated types will need an intersection (CLAUDE.md "Record OpenAPI gaps").
- **Validator:** `express-openapi-validator` 5.6.2 runs with `validateRequests: true` (`server/index.ts:239-244`, `package.json:60`). Error bodies have the shape `{message, errors}` (`server/index.ts:273-286`).

## 2. Plex: the token lives on user 1, not in settings

- **Storage:** `PlexSettings = {name, machineId?, ip, port, useSsl?, libraries, webAppUrl?}` (`server/lib/settings/index.ts:37-45`). It has **no token field**. Every Plex server call uses `admin.plexToken`, read from the `user` row with `id=1`. Examples: `POST /settings/plex` (`routes/settings/index.ts:124-159`), `/plex/library/sync` (`:267-287`), scanners, and availability sync.
- **Who writes `plexToken`:** only flows that validate the token against plex.tv (`PlexTvAPI.getUser()`):
  - `POST /auth/plex`. It creates the first admin, or updates the matching user (`server/routes/auth.ts:69-113, 150-165`).
  - `POST /user/{id}/settings/linked-accounts/plex` `{authToken}` (`server/routes/user/usersettings.ts:276-318`). It is guarded by `isOwnProfile()` and links to `req.user`. That is user 1 under `X-Api-Key`. It requires `mediaServerType === PLEX`, and the plex.tv account's email must equal user 1's email.
  - No settings route accepts a token.
- **The token is not validated by Seerr itself.** `PlexAPI` sends `X-Plex-Token: <token ?? ''>` (`server/api/plexapi.ts:96-126`). `POST /settings/plex` only needs `GET /` to return JSON with `MediaContainer.machineIdentifier` (`routes/settings/index.ts:137-144`).
  - Verified: with the seeded admin (`plexToken` NULL), `POST /settings/plex {"ip":"plexstub","port":32400}` against a stub returned 200 and stored `machineId`/`name` from the stub.
  - A real Plex server answers 401 without a token, so in practice Plex needs a pre-existing Plex-linked admin. configarr can then set `ip/port/useSsl/webAppUrl`, but it cannot supply the token.
- **Fields:**
  - Writable: `ip` and `port`, both **required** (400 if missing, verified), plus `useSsl` and `webAppUrl`.
  - `name`, `machineId` and `libraries` are `readOnly`, so 400 (`seerr-api.yml:343-372`; `name` verified).
- **Configarr implication:** Plex is "connection settings only, token out of scope". Documentation should say the Seerr admin must have signed in with Plex.

## 3. Live test: failure behaviour, and whether it re-tests

- **Every POST re-tests.** Neither client has a cache: `JellyfinAPI` and `PlexAPI` pass no `nodeCache` to `ExternalAPI` (`server/api/externalapi.ts:30-57`). Verified for both:
  - An identical Jellyfin POST after stopping Jellyfin returned 502.
  - The Plex stub logged a second `GET /` for an unchanged POST.
  - A Jellyfin POST that changes only `jellyfinForgotPasswordUrl` also tests, and fails with 502 while the server is down (verified). So cosmetic fields cannot be synced while the server is down.
- **Jellyfin failures** (`routes/settings/index.ts:338-360`, `api/jellyfin.ts:317-329`):
  - **Connection error** (DNS, connection refused): `502 {"message":"INVALID_URL"}`. Verified.
  - **HTTP error from Jellyfin:** Seerr **passes Jellyfin's status through**, e.g. **401** `{"message":"INVALID_URL"}` for a bad key. This is source-derived. Configarr must not read a 401 from this route as "Seerr API key wrong".
  - **2xx response without `Id`:** `ApiError(undefined)`, so 500. Source only.
  - **Non-ApiError exception** (e.g. no user 1): `500 {"message":"UNKNOWN"}`.
  - **Persistence:** nothing persists on failure. `Object.assign` runs after the test. Verified: GET was unchanged after the 502s.
- **Wrong key accepted on an un-wizarded Jellyfin.** Jellyfin serves `/System/Info` anonymously while `StartupWizardCompleted=false`, which was verified with anonymous `GET /System/Info` returning 200. Seerr then stores a wrong `apiKey` with 200 (verified). `library/sync` with the same bad key returned `401 INVALID_AUTH_TOKEN` (verified). The bad-key 401 path on a *completed* Jellyfin was **not run**, because the probe could not finish the wizard (see §7).
- **Plex failures** (`routes/settings/index.ts:124-158`): any error gives `500 {"message":"Unable to connect to Plex."}`. Verified with an unresolvable host.
  - **Bug:** `Object.assign(settings.plex, req.body)` runs **before** the test. On failure, the in-memory singleton (`server/lib/settings/index.ts:654-656, 898-906`) keeps the rejected values.
  - Verified: after a failed POST, `GET /settings/plex` showed the bad `ip`. Once an unrelated `PUT /settings/jellyfin/library/{id}` triggered `settings.save()`, the bad `ip` was in `settings.json`.
  - Configarr consequence: a failed Plex write is not atomic. Report the error, and do not assume the old state survives.
- **No timeout.** `JellyfinAPI` sets none, and `PlexAPI` sets one only for `/plex/devices/servers` (5 s). axios therefore defaults to no timeout. A black-holed IP would hang until the OS TCP timeout. Source-derived, not measured. Configarr should set its own request timeout.

## 4. Library endpoints

| Endpoint | Needs reachable server? | Behaviour |
|---|---|---|
| `GET /settings/{jellyfin,plex}/library` | no | Returns the stored list |
| `PUT /settings/{jellyfin,plex}/library/{id}` `{enabled}` | **no** | zod `{enabled:boolean}`, 400 otherwise. 404 if the ID is not in the stored list. Saves. Verified offline: 200 (`routes/settings/index.ts:244-265, 371-392`) |
| `POST /settings/jellyfin/library/sync` | **yes** | Replaces the list from `/Library/MediaFolders` and keeps `enabled`/`lastScan` by ID (`:394-456`). Excludes music, books, musicvideos, homevideos and boxsets (`api/jellyfin.ts:423-450`). Offline: `502 CONNECTION_ERROR` (verified). Bad key: Jellyfin's status, e.g. `401 INVALID_AUTH_TOKEN` (verified) |
| `POST /settings/plex/library/sync` | **yes** | `/library/sections`. Keeps only movie/show libraries whose agent is not `com.plexapp.agents.none`, and keeps `enabled` by ID (`api/plexapi.ts:138-180`). Offline: `502 CONNECTION_ERROR` (verified) |

- **Gotcha, verified:** a Jellyfin server with **zero libraries** plus the seeded admin returned `500 UNKNOWN`, not the documented `404 SYNC_ERROR_NO_LIBRARIES`.
  - Cause: `jellyfinUserId` is NULL, so `setUserId('')` makes `getUser()` hit `/Users/` (`?? 'Me'` does not catch `''`). Then `account.Configuration` is undefined and throws a TypeError (`routes/settings/index.ts:409-431`).
  - E2E fixtures must create at least one movies/tvshows library.
- **Identity for diffing:** library IDs are Jellyfin item GUIDs or Plex section keys, and YAML will name libraries. Configarr should sync, then match by `name`, then `PUT {enabled}`. A library missing after sync cannot be enabled (404).

## 5. The inactive type's block

- Both POSTs are writable and both test live regardless of `main.mediaServerType`, because neither route reads it (`routes/settings/index.ts:124-159, 308-363`). Verified:
  - both POSTs with type 4 (not configured);
  - a Plex POST with type 2 (Jellyfin), which returned 200 and re-tested the stub.
- The only type dependence is the Jellyfin client version string (`'1.0.0'` when the type is Emby; `api/jellyfin.ts:157-160`).
- **`main.mediaServerType` is writable** via `POST /settings/main` (lodash merge, `routes/settings/index.ts:81-88`; spec `MainSettings.mediaServerType`, `seerr-api.yml:262-264`). Verified: 2 was accepted.
  - It does **not** reschedule jobs. `startJobs()` is called only at boot and from the auth routes (`server/index.ts:157`, `routes/auth.ts:115, 228, 441`), and it picks Plex or Jellyfin scan jobs by type (`server/job/schedule.ts:32-40`).
  - Switching type over the API therefore needs a Seerr restart before scans follow. It also leaves user 1 without the matching media-server identity.
  - Recommendation: configarr should treat `mediaServerType` as read-only and write only the active block. Writing the inactive block is possible, but it is pointless and costs a live test.

## 6. Secrets in GET responses (for `redactSecrets.ts`)

- `GET /settings/jellyfin` and the POST response: **`apiKey`** (a Jellyfin API token).
- `GET /settings/plex`: none. The Plex token is not in settings.
- Already covered by research 01: `main.apiKey`, and the arr `apiKey`s.
- Not secret: `serverId`, `machineId`, `jellyfinForgotPasswordUrl`, `externalHostname`.

## 7. E2E cost: real Jellyfin vs. stub

**A real Jellyfin is cheap and headless.** Everything below except the wizard's last step was verified on `jellyfin/jellyfin:latest` (12.4.0). Recipe, all plain HTTP:

1. Wait for `GET /System/Info/Public` to return 200 (it returns "Server is loading" text at first).
2. `POST /Startup/Configuration` `{UICulture, MetadataCountryCode, PreferredMetadataLanguage}`, which returns 204.
3. `GET /Startup/User`, then `POST /Startup/User` `{Name, Password}`. Both are anonymous during the wizard and return 204.
4. `POST /Startup/Complete` (anonymous). **Not executed in this probe** (the sandbox refused the call). Expected to flip `IsStartupWizardCompleted` in `/config/config/system.xml`. Alternative: pre-seed that file.
5. `POST /Users/AuthenticateByName` `{Username, Pw}` with header `Authorization: MediaBrowser Client=…, Device=…, DeviceId=…, Version=…`, which returns `AccessToken`. This worked even before step 4.
6. `POST /Auth/Keys?App=configarr` with `Token=<AccessToken>` returns 204. Then `GET /Auth/Keys` gives `Items[].AccessToken`. This is the key for configarr YAML.
7. `POST /Library/VirtualFolders?name=Movies&collectionType=movies&paths=/tmp/movies&refreshLibrary=false` (and `tvshows`). The path must exist, e.g. via `mkdir` in the container or a volume.

Notes on the real-Jellyfin option:

- Skipping step 4 makes `/System/Info` anonymous, which hides bad-key failures. Complete the wizard before asserting error paths.
- Cost: one more compose service of about 250 MB (pull plus about 10 s startup), plus about 7 HTTP calls in `globalSetup`. Pin the tag and digest, and let Renovate bump them.
- Benefit: it exercises the real `/System/Info`, `/Library/MediaFolders` and 401 paths.

**Stub alternative:**

- Jellyfin needs `GET /System/Info` → `{Id, ServerName}` and `GET /Library/MediaFolders` → `{Items:[{Id,Name,Type:"CollectionFolder",CollectionType:"movies"|"tvshows"}]}`.
- Plex needs `GET /` → `{MediaContainer:{machineIdentifier,friendlyName}}` and `GET /library/sections` → `{MediaContainer:{Directory:[{type,key,title,agent}]}}`.
- A tiny Node server answers these (verified for Plex). It is cheaper, but it drifts from real server behaviour.
- **Plex can only be tested via a stub.** A real Plex server needs a claimed plex.tv token, and user 1's `plexToken` cannot be set headlessly.

**Recommendation:**

- A real pinned Jellyfin for the Jellyfin/Emby E2E.
- A Plex stub, or no Plex E2E, with Plex documented as connection-only.

## Unverified / open

- A bad Jellyfin `apiKey` against a **wizard-completed** Jellyfin returning 401 through Seerr. This is source-derived (`api/jellyfin.ts:327` → `routes/settings/index.ts:348-351`).
- That `POST /Startup/Complete` works anonymously on 12.4.0. Not run.
- The duration of a hang on a black-holed host (no axios timeout). Source only.
- Emby (`serverType 3`) was not exercised. The code path is identical apart from the client version string.
