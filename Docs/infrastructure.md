# Infrastructure

What runs where, how code gets there, and which credentials each path needs. Three platforms do all the work: **GitHub** (code, Actions, Pages), **Zerops** (six long-running services in four projects) and **Cloudflare** (DNS and proxy for everything, plus storage, the olh'o'posto Worker and edge rules).

No IDs, IPs or account names live here on purpose. Look them up in the Zerops and Cloudflare consoles, `zcli project list`, or the `cf` CLI.

## 1. The whole picture

```mermaid
flowchart TB
  subgraph GH["GitHub"]
    direction TB
    REPOS[("14 repos: _OCE + 13 submodules<br/>12 public, _OCE and AmpereArchive private")]
    GHA(["Actions<br/>CI, shared workflows, pipelines,<br/>scrapes, imports, submodule sync"])
    PAGES(["Pages<br/>ocarroeletrico.com, renovaveis.net, voltaria.*, postos.*, cabosolto.*"])
  end

  subgraph ZE["Zerops (4 projects, Lightweight, 1 region)"]
    direction TB
    ZAA(["AmpereArchive: collector (1 container)"])
    ZCE(["CEME: api (1-2) + Postgres 18"])
    ZOH(["ohmigo-mcp: mcp (1-2)"])
    ZPA(["Panoramax: pano (1-2) + Postgres 18/PostGIS"])
  end

  subgraph CF["Cloudflare (main zone Free + OMIE zone)"]
    direction TB
    DNS(["DNS + Proxy + Full Strict TLS"])
    WAF(["WAF custom rules, 6 cache rules,<br/>1 rate-limit rule (/mcp), Access, Turnstile"])
    WK(["Worker olhaoposto<br/>rate-limit bindings (wrangler.json) + crons every 6 h at :00<br/>and hourly at :30 (map sites)"])
    WD(["Worker gh-dispatch<br/>cron 0,7,15,22,23,30,37,45,49,52, no route"])
    D1KV[("D1 pictures (EU) + KV olhaoposto-oauth")]
    R2[("R2: ampere-archive, pictures,<br/>pictures-staging, panoramax, basemap,<br/>proximacentauri, entropy-of-the-map")]
  end

  REPOS -- push to main: Zerops webhook --> ZE
  REPOS -- push to main: Workers Builds --> WK
  REPOS -- push to main: Workers Builds --> WD
  WD -- "hourly.yml :07<br/>osm-watch.yml every 15 min<br/>healthz.yml every 15 min<br/>import-stations.yml :23<br/>refresh.yml data 02/08/14/20 :49<br/>weekly report Mon 06:00" --> GHA
  REPOS --> GHA
  GHA -- deploy-pages (OIDC) --> PAGES
  GHA -- "Wrangler D1 API token (hourly :23)" --> D1KV
  GHA -- "R2 S3 token: chargers.json 4x/day + Mon report,<br/>changes + shards hourly :07, basemap 9th 03:17" --> R2

  DNS --> PAGES
  DNS -- AAAA only, proxied + Access Policy --> ZE
  DNS --> WAF --> WK
  DNS -- custom domains (TLS 1.3) --> R2

  WK <--> D1KV
  WK --> R2
  WK -- HTTPS via Cloudflare --> ZPA
  ZAA -- R2 S3 token --> R2
  ZPA -- R2 S3 token --> R2
  ZOH -- CEME /v1 API key --> ZCE
  ZOH -- "HTTP: chargers.json (hourly check) & shards" --> R2
  ZOH -. "HTTP: status.json.gz" .-> R2
  GHA -- "HTTP: chargers.json (import :23)" --> R2
  GHA -- HTTP: Parquet & status --> R2
  GHA -- "R2 S3 token: PT OSM copy (osm-watch)" --> R2
```

Cron times are UTC. The native `schedule` crons of the dispatched workflows stay only as a late fallback (§5).

## 2. Public endpoints

| Host | What it serves | Runs on | Deployed by |
| --- | --- | --- | --- |
| `ocarroeletrico.com` | The site for drivers (from Voltaria) | GitHub Pages (OCarroEletrico) | `pages.yml`: push to `main` and every Monday |
| `renovaveis.net` (separate zone; `www` redirects here) | Renováveis, the site about renewable energy (from Voltaria; PT at `/`, EN at `/en/`) | GitHub Pages (Renovaveis) | `pages.yml`: push to `main` and every Monday |
| `voltaria.ocarroeletrico.com` | What Voltaria is, how to use it | GitHub Pages (Voltaria) | `pages.yml`: push to `main` |
| `postos.ocarroeletrico.com` | NAP dashboard pages and `site/data` (the old `nap.` host redirects here) | GitHub Pages (nap-dashboard) | `pages.yml`, triggered by `refresh.yml` and by pushes |
| `cabosolto.ocarroeletrico.com` | Cabo Solto (*Caça aos Postos*) standalone trip-game site (PT at `/`, EN at `/en/`) | GitHub Pages (CaboSolto) | `pages.yml`: push to `main` |
| `ceme.ocarroeletrico.com` | CEME simulator and `/v1` API | Zerops `CEME` → `api` | Zerops webhook on push to `main` |
| OMIE statistics domain (separate zone) | `/omie` page, same `api` service picked by `Host` | Zerops `CEME` → `api` | same |
| `ohmigo.ocarroeletrico.com` | MCP server at `/mcp`, HTTP pricing API at `/api/v1/*` ([cloudflare-zone.md](cloudflare-zone.md#page-features)), landing and legal pages | Zerops `ohmigo-mcp` → `mcp` | Zerops webhook on push to `main` |
| `ohmigo.renovaveis.net` (in the `renovaveis.net` zone) | ohmigo's landing page about energy at home. Same process as the row above, which picks the page by the `Host` header; no `/mcp` or `/api/v1/*` here | Zerops `ohmigo-mcp` → `mcp` | with `ohmigo.ocarroeletrico.com` |
| `olhaoposto.ocarroeletrico.com` | olh'o'posto pages, API, MCP | Cloudflare Worker + D1 + KV | Workers Builds on push to `main` touching `worker/` |
| `pictures.ocarroeletrico.com` | Static photo links | R2 `pictures` custom domain, no Worker | written by the Worker on approval |
| `panoramax.ocarroeletrico.com` | Panoramax instance (federated in `api.panoramax.xyz` as `olhoposto`) | Zerops `Panoramax` → `pano` | Zerops webhook on push to `main` |
| AmpereArchive public host | Current status and history, read-only, one path prefix only | R2 custom domain on the archive bucket | written by the collector |
| `maptiles.ocarroeletrico.com` | Basemap and power-grid pmtiles, glyphs, sprites | R2 `basemap` custom domain | `basemap-tiles.yml`, monthly |
| `download.ocarroeletrico.com/cabosolto.apk` | The newest Cabo Solto app for Android: redirects to the signed APK in the GitHub release | Cloudflare redirect rule, no origin | by hand ([cloudflare-zone.md](cloudflare-zone.md#redirect-rules)) |
| `download.ocarroeletrico.com/ocarroeletrico.apk`, `/versions.json` | Planned direct download and update manifest of the **Android** apps. Not published yet: signing keys exist for `carro` and `renovaveis`, but no release workflow is set up yet | not deployed | — |
| `proximacentauri.ocarroeletrico.com` | The only public copy of Postos PT's network model, 24 h changes and usage shards; CORS open for `GET`/`HEAD` | R2 `proximacentauri` custom domain | written by the `publish_r2` jobs of `refresh.yml` and `hourly.yml` |

The collector has no public route; its `/healthz` is for the Zerops checks.

## 3. Zerops

Four projects, one region, all on the *Lightweight* core where the docs say so. Every runtime follows the same pattern:

- **Deploy by webhook** on push to `main`. No Zerops credential is stored in GitHub; `main` is protected by a ruleset with a required `test` check, so only tested code reaches the webhook.
- **Readiness before traffic.** A new container takes traffic only after its readiness check passes; a failed deploy leaves the old version serving.
- **Non-root process.** Each runtime creates a system user with no sudo, no shell and no home in `prepareCommands`, and starts the process as that user.
- **Owner credentials stay out of the process.** Postgres DDL runs in `initCommands` with the owner role, and the start command strips that variable (`env -u`).
- **Cloudflare-only origin.** One `AAAA` record per domain to the project's dedicated IPv6, proxy on, and an L7 *Access Policy* that only admits Cloudflare's ranges (updated by hand when Cloudflare changes them).

| Project | Service | Type | Containers | Autoscaling cap | Notes |
| --- | --- | --- | --- | --- | --- |
| AmpereArchive | `collector` | Node.js 24, Alpine | exactly 1 | 2 vCPU, 2 GB | `temporaryShutdown: true` (old one stops first, ~1 min gap); the port opens at once; `/healthz` is liveness (with `recovering`), `/readyz` gates the deploy after recovery, so the readiness timeout stays long |
| CEME | `api` | Node.js 24, Alpine | 1–2 (2nd only during deploy) | 2 vCPU, 1 GB | DML-only app role; also serves the OMIE domain |
| CEME | `db` | PostgreSQL 18, single | 1 | 2 vCPU, 0.5 GB fixed (`minRam = maxRam = 0.5`), 5 GB disk | RAM fixed because each resize restarted Postgres; Zerops never patches a single-node DB, upgrade = recreate + restore (`infra.md`) |
| ohmigo-mcp | `mcp` | Node.js 24, Alpine | 1–2 | 1 vCPU, 1 GB | Stateless; reads everything over HTTP and the Voltaria submodule |
| Panoramax | `pano` | Python 3.14, Ubuntu | 1–2 | 2 vCPU, 2 GB | API (gunicorn) + picture worker + hourly `db refresh` cron |
| Panoramax | `db` | PostgreSQL 18 + PostGIS, single | 1 | 0.5 GB fixed | RAM fixed because each resize restarted Postgres |

Known platform gotchas, already learned the hard way:

- The `prepareCommands` image is cached. Redeploys do not pick up OS or runtime patches until the runtime prepare cache is cleared **and** a real deploy follows. Check the non-root user exists afterwards.
- Disk never shrinks: every service has explicit caps, because the default profile's ceiling is far above what any of these need.
- Single-node Postgres stays on the minor version it was created with.

## 4. Cloudflare

One account, one main zone on the **Free plan**, plus a second zone for the OMIE page. Resources are managed with the `cf` CLI; the Worker, D1 and Worker secrets with `wrangler` through the repo's npm scripts.

| Resource | Kind | Public? | Used by | Notes |
| --- | --- | --- | --- | --- |
| archive bucket | R2 | public read under one prefix only, via custom domain and a WAF rule; the rest is private | collector (write), nap, ohmigo, browsers (read) | Lifecycle expires `raw/` after 7 days; Bucket Lock on `v1/country=`. No second copy (see §7) |
| `pictures` | R2 | yes, custom domain, TLS 1.3 minimum | olh'o'posto Worker (write) | Cache rule: 30 days at the edge, 4xx never cached; Worker purges on change |
| `pictures-staging` | R2 | no | Worker | Must be a separate bucket: everything in `pictures` is public. Also holds pre-built `photos.json` and `sitemap.xml` snapshots under `_internal/`. No lifecycle rule: the Worker still reads the staging copies of published photos |
| `panoramax` | R2 | no | Panoramax `pano` | **No backup** of the original photos today |
| `basemap` | R2 | yes, custom domain, TLS 1.3 minimum | nap site, olh'o'posto home page, Cabo Solto (site and Android app) | Cache rule: 30 days, `current.json` never cached |
| `proximacentauri` | R2 | yes, custom domain, TLS 1.3 minimum; `r2.dev` off | nap-dashboard `refresh.yml` and `hourly.yml` (write) | Western Europe location hint, no jurisdiction. Bucket CORS allows `GET`/`HEAD` from any origin. Cache rule: origin TTLs, 4xx and 5xx never cached |
| `entropy-of-the-map` | R2 | no | nap-dashboard `osm-watch.yml` (read and write) and the `osm` job of `refresh.yml` (read) | Own copy of Portugal's OSM charging data; rebuilt from the Geofabrik extract when missing or too old |
| `olhaoposto` | Worker | yes | everyone | Crons every 6 h and hourly (map sites file and exports); Workers Logs on; Free-plan 10 ms CPU per request |
| `gh-dispatch` | Worker | no (no route, no `workers.dev`) | starts scheduled workflows in nap-dashboard and OlhaOPosto | One Cron Trigger; Workers Logs on; code in nap-dashboard `workers/dispatch/`, deployed by Workers Builds |
| D1 `pictures` | D1, EU jurisdiction | via Worker | Worker, GHA import | Free-plan daily write budget shapes the import (writes only what changed) |
| `olhaoposto-oauth` | KV | via Worker | MCP OAuth grants | ID looked up by title at deploy, not committed |
| Rate-limit bindings | Workers | — | upload, login, search, MCP (`MCP_LIMIT`), takedown, flag (`FLAG_LIMIT`), feedback (`FEEDBACK_LIMIT`) | In the Worker because the zone's single Free rate-limiting rule is taken |
| Rate-limiting rule | WAF | — | ohmigo `/mcp`, any method, every host in the zone, per IP | The only one the Free plan allows. Live and enabled |
| WAF custom rules | WAF | — | the archive's public host, Panoramax reports (only from the Worker) | |
| Cache rules | Cache | — | ohmigo `/dados`, `pictures`, `maptiles`, `proximacentauri`, two for `panoramax` | Panoramax sends `public` on everything; the rules stop the API and tiles being cached |
| Access application | Zero Trust Free | — | olh'o'posto `/admin*` | Login screen before the Worker |
| Turnstile | — | — | olh'o'posto upload and takedown forms | |

## 5. GitHub Actions

GitHub delivers this organisation's `schedule` runs hours late and folds the missed ones into one, so the Worker `gh-dispatch` starts the time-sensitive ones with `workflow_dispatch`: `hourly.yml` and olh'o'posto's `import-stations.yml` every hour, `healthz.yml` and `osm-watch.yml` every 15 minutes, the data runs of `refresh.yml` four times a day and its weekly report. The times are in nap-dashboard `workers/dispatch/src/targets.js`. `refresh.yml` also starts `import-stations.yml` itself, in its `oop` job, when the model it published changed, so olh'o'posto doesn't wait for the next hour. The workflows' own crons stay as a fallback; gate jobs in `hourly.yml` and `refresh.yml` make a late one exit when the work is done.

Public repos run Actions minutes for free; AmpereArchive is private and only runs CI. Actions are pinned by SHA everywhere and Dependabot bumps them.

| Repo | Workflow | When | What it does | Credentials it uses |
| --- | --- | --- | --- | --- |
| nap-dashboard | `refresh.yml` | 4×/day, when `osm-watch.yml` sees a PT OSM change (OSM build) + weekly report on Monday | Whole pipeline, guards, uploads the `network` workflow artifact for `pages.yml`, uploads `chargers.json` to R2 `proximacentauri`; weekly run commits the reports | R2 token scoped to `proximacentauri` (`publish_r2` only), R2 token scoped to `entropy-of-the-map` (`osm` job), Push App (weekly publish), Dispatch App (`oop` job) |
| nap-dashboard | `osm-watch.yml` | every 15 min | Keeps the PT OSM copy current from replication diffs; asks for an OSM build when it changes | R2 token scoped to `entropy-of-the-map`, `GITHUB_TOKEN` (`actions: write` to dispatch, issues on failure) |
| nap-dashboard | `hourly.yml` | hourly | Last 24 h and per-site usage shards from the archive → artifacts and R2 `proximacentauri` | R2 token scoped to `proximacentauri` (publish job only) |
| nap-dashboard | `healthz.yml` | every 15 min | Checks the services nap-dashboard depends on and its R2 files; keeps one issue | `GITHUB_TOKEN` (issues) |
| nap-dashboard | `pages.yml` | after `refresh.yml`, and on push | Picks the newest trusted `network` artifact, validates, deploys Pages, IndexNow | GitHub OIDC (`id-token: write`, `pages: write`) |
| nap-dashboard | `basemap-tiles.yml` | monthly | Cuts Portugal from the Protomaps build; builds the "Rede elétrica" overlay from Geofabrik's Portugal extract (osmium, tippecanoe); uploads both over R2's S3 API | R2 token scoped to `basemap` |
| nap-dashboard | `pr-checks.yml`, `dco.yml` | PRs | Path rules, syntax, `validate_site`, unit tests; DCO via the shared workflow | none |
| ohmigo-mcp | `ci.yml`, `cla.yml`, `evals.yml` | push, PRs | `npm test`; CLA via the shared workflow (`evals.yml` is paused via `if: false` until an API key is provisioned) | none |
| ohmigo-mcp | `offers.yml` | weekly | Scrape the price blog → PR | `OFFERS_APP` |
| CEME-v2 | `ci.yml`, `cla.yml` | push, PRs | `npm test`; CLA via the shared workflow | none |
| OlhaOPosto | `checks.yml`, `dco.yml` | PRs | Worker tests, Panoramax drift tests; DCO via the shared workflow | none |
| OlhaOPosto | `import-stations.yml` | hourly | R2 `chargers.json` → D1 | Cloudflare token with D1 edit only |
| Voltaria | `checks.yml`, `dco.yml` | PRs | Skill, knowledge and source checks; DCO via the shared workflow (required check `dco / dco`) | none |
| Voltaria | `pages.yml`, `release.yml` | push; `vX.Y.Z` tag | Site + IndexNow; skill zips + `plugin` branch | GitHub OIDC (`pages: write`) |
| Voltaria | `sync-ev-data.yml` | monthly (`23 5 3 * *`) | Reads the Dutch vehicle register → PR | `SYNC_APP` |
| OCarroEletrico | `checks.yml`, `dco.yml`, `links.yml` | PRs; weekly | Page checks against the skills; DCO via the shared workflow; link check | none |
| OCarroEletrico | `pages.yml` | push + Monday | Build the site (dated facts follow the calendar) + IndexNow | GitHub OIDC (`pages: write`) |
| Renovaveis | `checks.yml`, `dco.yml`, `links.yml` | PRs; weekly | Page checks against the skills; DCO via the shared workflow; link report | none |
| Renovaveis | `pages.yml` | push + Monday | Build the site (dated facts follow the calendar) + IndexNow | GitHub OIDC (`pages: write`) |
| CaboSolto | `checks.yml`, `dco.yml` | push, PRs | `check.py` (also that no client decides what the game shows), engine tests, `build-site.py --check`, `brand/check.py`; DCO via the shared workflow | none |
| CaboSolto | `pages.yml`, `release.yml` | push; `vX.Y.Z` tag | Site + IndexNow; validates tag + checks + engine tests | GitHub OIDC (`pages: write`) |
| CaboSolto | `android.yml` | push, PRs touching `android/` or the shared fixtures | Tests, lint and build of the Android app; keeps a test APK (`cabosolto-prototipo`) | none |
| CaboSolto | `android-release.yml`, `android-latest.yml` | push to `main` that raises `appVersion`; a release published or edited | Builds, signs and publishes the app (`android-vX.Y.Z`); keeps the newest app as GitHub's "latest" release, which `download.ocarroeletrico.com` sends people to | `android-release` environment |
| Android | `android.yml`, `dco.yml` | `android.yml`: push to `main` and PRs touching `core/`, `ui-kit/`, `apps/`, `scripts/`, `gradle/`, root Gradle files, `brand`, `voltaria`, `.gitmodules` or the workflow; `dco.yml`: PRs | Structure, mascot-vector and Voltaria-bundle checks (against the pinned `voltaria/` submodule), core unit tests, `lintRelease` + `assembleRelease` of `carro`, `renovaveis` and `cabosolto` (unsigned: no release workflow yet), plus debug test APKs (`ocarroeletrico-debug-apks` for `carro` and `renovaveis`); DCO via the shared workflow | none |
| Brand | `checks.yml`, `dco.yml`, `release.yml` | push, PRs; `vX.Y.Z` tag | `check.py` + `SHA256SUMS`; DCO via the shared workflow; validates tag + `check.py` | none |
| Architecture | `dco.yml` | PRs | DCO via the shared workflow | none |
| `.github` | `indexnow.yml`, `dco-check.yml`, `cla.yml` | `workflow_call` only | The shared copies the other repos call by SHA. The DCO script always comes from this repo, never from the caller's PR | none of their own; CLA callers pass theirs |
| `.github` | `checks.yml`, `dco.yml` | push, PRs | Tests of the shared scripts; DCO | none |
| `_OCE` | `update-submodules.yml` | daily (`17 4 * * *`) | Bumps every submodule pointer to `main` HEAD | `OCE_APP` |
| `_OCE` | `sentinel.yml` | push, PRs, weekly (`17 5 * * 1`) | Cross-repo contract checks | Deploy key that only reads AmpereArchive |
| AmpereArchive | `ci.yml` | push, PRs | `npm test` | none |

Four GitHub Apps exist only to push or open PRs in a way that triggers workflows (`PUSH_APP` in nap-dashboard, `OFFERS_APP` in ohmigo-mcp, `SYNC_APP` in Voltaria, `OCE_APP` in `_OCE`; a `GITHUB_TOKEN` push does not trigger downstream workflows). A fifth, `DISPATCH_APP` in nap-dashboard, has Actions read and write only and is installed on OlhaOPosto only: it lets `refresh.yml` start the olh'o'posto import.

These five have no private key in any repo. Each App is private and belongs to this organisation, and its workload federation policies (App settings → Credentials) say which workflow file, on `main`, and which events may sign in. `actions/create-github-app-token` exchanges the job's OIDC token for an installation token that lives one hour. A policy can't narrow the App's permissions, so a job with `id-token: write` in a trusted workflow must never run third-party code. Renaming a workflow or adding a trigger means changing its policy, and an App with policies can't be made public or transferred.

`sentinel.yml` stays out of this on purpose: it runs on PRs and runs code from the submodules, while `OCE_APP` can write to every repo of the organisation. It reads AmpereArchive, the only private submodule, with a read-only deploy key.

A sixth App signs in the Worker `gh-dispatch`, which runs outside GitHub Actions and so still needs a private key. It has Actions read and write only, so it can't push, and the Worker mints a one-hour token for the repositories of each slot. The Worker's names (`DISPATCH_APP_*`) are the ones nap-dashboard uses for its own App: to fix a 404 in the `oop` job, install nap-dashboard's App on OlhaOPosto, not the Worker's.

### Shared CI, submodules and trust boundaries

```mermaid
flowchart LR
  subgraph META["Umbrella & Shared Supply Chain"]
    OCE["_OCE<br/>update-submodules.yml (daily 04:17)<br/>sentinel.yml (Mon 05:17)"]
    SHCI[".github (vX.Y.Z tags)<br/>dco-check.yml, cla.yml, indexnow.yml<br/>(pinned by SHA)"]
    BR["Brand (vX.Y.Z tags)<br/>SHA256SUMS + check.py"]
    VO["Voltaria (vX.Y.Z tags)<br/>skills/ + knowledge/"]
    ARCH["Architecture<br/>shared runbooks + diagrams"]
  end

  subgraph APPS["GitHub App Write Boundaries"]
    PAPP["PUSH_APP<br/>nap-dashboard: refresh publish"]
    OAPP["OFFERS_APP<br/>ohmigo-mcp: weekly offers PR"]
    SAPP["SYNC_APP<br/>voltaria: monthly vehicle data PR"]
    UAPP["OCE_APP<br/>_OCE: daily submodule pointers"]
  end

  subgraph REPOS["Service & Site Repos"]
    ND["nap-dashboard<br/>DCO + IndexNow + brand/"]
    OH["ohmigo-mcp<br/>CLA + brand/ + voltaria/ + cabosolto/"]
    CE["CEME<br/>CLA + brand/"]
    OOP["OlhaOPosto<br/>DCO + brand/ + cabosolto/"]
    CS["CaboSolto (vX.Y.Z tags)<br/>DCO + IndexNow + brand/ + release.yml"]
    OC["OCarroEletrico<br/>DCO + IndexNow + brand/ + voltaria/"]
    RE["Renovaveis<br/>DCO + IndexNow + brand/ + voltaria/"]
    AA["AmpereArchive (private)<br/>DCO (manual) + ci.yml"]
    AN["Android<br/>DCO + brand/ + voltaria/ + android.yml"]
  end

  SHCI -- dco-check.yml@SHA --> ND
  SHCI -- dco-check.yml@SHA --> OOP
  SHCI -- dco-check.yml@SHA --> CS
  SHCI -- dco-check.yml@SHA --> OC
  SHCI -- dco-check.yml@SHA --> RE
  SHCI -- dco-check.yml@SHA --> VO
  SHCI -- dco-check.yml@SHA --> BR
  SHCI -- dco-check.yml@SHA --> ARCH
  SHCI -- dco-check.yml@SHA --> AN
  SHCI -- cla.yml@SHA --> OH
  SHCI -- cla.yml@SHA --> CE
  SHCI -- indexnow.yml@SHA --> ND
  SHCI -- indexnow.yml@SHA --> CS
  SHCI -- indexnow.yml@SHA --> VO
  SHCI -- indexnow.yml@SHA --> OC
  SHCI -- indexnow.yml@SHA --> RE

  BR -- Dependabot weekly --> ND
  BR -- Dependabot weekly --> OH
  BR -- Dependabot weekly --> CE
  BR -- Dependabot weekly --> OOP
  BR -- Dependabot weekly --> CS
  BR -- Dependabot weekly --> AN
  BR -- Dependabot weekly --> OC
  BR -- Dependabot weekly --> VO
  BR -- Dependabot weekly --> RE

  VO -- Dependabot weekly --> OH
  VO -- Dependabot weekly --> OC
  VO -- Dependabot weekly --> RE
  VO -- Dependabot weekly --> AN

  CS -- "cabosolto/ (vX.Y.Z)<br/>Dependabot weekly" --> OH
  CS -- "cabosolto/ (vX.Y.Z)<br/>Dependabot weekly" --> OOP

  PAPP -- "isolated publish job<br/>(report Mon 06:00)" --> ND
  OAPP -- "PR only, human merge<br/>(Mon 07:00)" --> OH
  SAPP -- "PR only, human merge<br/>(3rd, 05:23)" --> VO
  UAPP -- "pushes to main<br/>(daily 04:17)" --> OCE
  OCE -. tracks all 9 main branches .-> REPOS
  OCE -. tracks .-> BR
  OCE -. tracks .-> VO
  OCE -. tracks .-> ARCH
  OCE -. tracks .-> SHCI
```

Every cron on every platform (Actions, the Zerops crontab and in-process timers, the Worker's cron trigger), with what it reads and writes, is in `data-dependencies.md` §5.

## 6. Where secrets live

Names only. Values are in the platform's secret store, never in a repo.

| Where | Names |
| --- | --- |
| Zerops `collector` | `R2_ACCOUNT_ID`, `R2_BUCKET`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, optional `NAP_CONTACT` |
| Zerops CEME `api` | `JWT_SECRET`, `DATABASE_APP_URL`, `CEME_API_KEY` (+ `CEME_API_KEY_RATE_LIMIT`); `DATABASE_MIGRATE_URL` used only in `initCommands` and stripped via `env -u` |
| Zerops `mcp` | `CEME_API_KEY`, `DATASET_URL`, `HEALTHZ_TOKEN`, `OHMIGO_SESSION_SECRET` (required in production for `/api/v1/*`), optional `ARCHIVE_STATUS_URL`, `OPENAI_APPS_CHALLENGE`, `SITE_USAGE_URL`, `CEME_API_URL` (`NODE_ENV=production` and `OHMIGO_TRUST_PROXY` are set as non-secret runtime env in `zerops.yml`; optional non-secret tuning: `API_POW_BITS`, `API_QUOTE_RPM`, `API_SESSION_RPM`, `API_SESSION_TTL_SECONDS`) |
| Zerops `pano` | `FS_URL` (R2 keys inside), `FLASK_SECRET_KEY` |
| Worker `olhaoposto` | `PANORAMAX_TOKEN`, `PANORAMAX_REPORT_KEY`, `OSM_CLIENT_ID`, `OSM_CLIENT_SECRET`, `TURNSTILE_SECRET`, `TURNSTILE_SITEKEY`, `CF_CACHE_PURGE_TOKEN`, `CF_ZONE_ID` |
| Worker `gh-dispatch` | `DISPATCH_APP_PRIVATE_KEY` (variable `DISPATCH_APP_CLIENT_ID`): key of a GitHub App with Actions read and write on nap-dashboard and OlhaOPosto only |
| nap-dashboard Actions | `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY` (token scoped to `basemap`), `PROXIMACENTAURI_R2_ACCESS_KEY_ID`, `PROXIMACENTAURI_R2_SECRET_ACCESS_KEY` (token scoped to `proximacentauri`), `ENTROPY_R2_ACCESS_KEY_ID`, `ENTROPY_R2_SECRET_ACCESS_KEY` (token scoped to `entropy-of-the-map`) (variables: `PUSH_APP_CLIENT_ID`, `DISPATCH_APP_CLIENT_ID`, `AMPERE_ARCHIVE_URL`, `NAP_STATUS_SOURCE`, `OSM_SOURCE`, `R2_ACCOUNT_ID`) |
| ohmigo-mcp Actions | optional `ANTHROPIC_API_KEY` for `evals.yml` (variable `OFFERS_APP_CLIENT_ID`) |
| OlhaOPosto Actions | `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID` |
| CaboSolto Actions, environment `android-release` (only `main`) | `ANDROID_KEYSTORE`, `ANDROID_KEYSTORE_PASSWORD` (variable `ANDROID_CERT_SHA256`): the Android app's signing key |
| Android Actions, environments `android-release-carro` and `android-release-renovaveis` (only `main`) | `ANDROID_KEYSTORE`, `ANDROID_KEYSTORE_PASSWORD` (variable `ANDROID_CERT_SHA256`), created via `scripts/new-key.sh <carro\|renovaveis>` (no release workflow consumes them yet); `cabosolto` must reuse its existing key (see the repository's `README.md`) |
| Voltaria Actions | none (variable `SYNC_APP_CLIENT_ID`) |
| `_OCE` Actions | `AMPEREARCHIVE_DEPLOY_KEY` (read-only deploy key of AmpereArchive; variable `OCE_APP_CLIENT_ID`) |

The same `CEME_API_KEY` value sits in two Zerops projects (CEME issues it, ohmigo spends it).

## 7. Backups and what is not backed up

| Data | Backup | Gap |
| --- | --- | --- |
| CEME Postgres | Zerops automatic backups | Restore path is documented; seed alone cannot rebuild it (OMIE prices, API keys) |
| Panoramax Postgres | Zerops automatic backups | Without it, photos in R2 lose their metadata |
| R2 `panoramax` (original photos) | **none** | Open question in olh'o'posto's `infra.md` |
| R2 `pictures` | derived, can be republished from Panoramax | — |
| R2 archive bucket | none | **No second copy.** Losing the bucket loses history nobody else keeps |
| D1 | D1 Time Travel (a platform feature; retention not checked here) | Stations rebuild from the feed; users, moderation decisions and points do not |
| Repos | GitHub | — |
| Signing key of the Cabo Solto Android app | The maintainer's own copies ([`android/README.md`](https://github.com/CarregaErvilhas/CaboSolto/blob/main/android/README.md)) | GitHub's copy can't be read back. **Without the key no installed app can be updated** |
| Signing keys of the Android apps (`carro`, `renovaveis`) | The maintainer's own copies (provisioned in `android-release-carro` and `android-release-renovaveis`) | GitHub's copy can't be read back. **Without the key no installed app can be updated.** Release workflow not set up yet; `cabosolto` must keep the existing Cabo Solto key |

## 8. Where the infra is documented today

- CEME-v2: `infra.md` (the most complete; the other Zerops services point to it for the DNS and Access Policy steps).
- ohmigo-mcp: `docs/06-run-and-deploy.md`.
- AmpereArchive: `Docs/deploy.md`.
- OlhaOPosto: `Docs/infra.md` (Panoramax on Zerops) and `Docs/cloudflare.md` (olh'o'posto's own Cloudflare resources).
- nap-dashboard: `docs/workflows.md` (workflows, secrets, basemap).
- Shared CI (IndexNow, DCO, CLA): `.github` `README.md`.
- Android apps: the `Android` repository's `README.md` (apps, Voltaria bundle builder, signing keys) and `AGENTS.md`.
- Zerops exposure runbook and zone-wide Cloudflare rules: the public `CarregaErvilhas/Architecture` repo, `Docs/zerops-exposure.md` and `Docs/cloudflare-zone.md`. The per-service docs above keep only their own service and link there.

This file is the first place that shows all of it together.
