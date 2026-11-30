# Infrastructure

What runs where, how code gets there, and which credentials each path needs. Three platforms do all the work: **GitHub** (code, Actions, Pages), **Zerops** (the four long-running services) and **Cloudflare** (DNS and proxy for everything, plus storage, the olh'o'posto Worker and edge rules).

No IDs, IPs or account names live here on purpose. Look them up in the Zerops and Cloudflare consoles, `zcli project list`, or the `cf` CLI.

## 1. The whole picture

```mermaid
flowchart TB
  subgraph GH[GitHub]
    direction TB
    REPOS[("7 repos<br/>6 public, AmpereArchive private")]
    GHA(["Actions<br/>CI, data pipelines, scrapes, imports"])
    PAGES(["Pages<br/>ocarroeletrico.com, voltaria.*, postos.*"])
  end

  subgraph ZE[Zerops, 4 projects, one region]
    direction TB
    ZAA(["AmpereArchive: collector"])
    ZCE(["CEME: api + Postgres"])
    ZOH(["ohmigo-mcp: mcp"])
    ZPA(["Panoramax: pano + Postgres/PostGIS"])
  end

  subgraph CF[Cloudflare, one zone]
    direction TB
    DNS(["DNS + proxy + TLS"])
    WAF(["WAF custom rules, cache rules,<br/>one rate-limiting rule, Access"])
    WK(["Worker olhaoposto<br/>+ D1 + KV + rate-limit bindings"])
    R2[("R2: archive, pictures,<br/>pictures-staging, panoramax, basemap")]
  end

  REPOS -- push to main: Zerops webhook --> ZE
  REPOS -- push to main: Workers Builds --> WK
  REPOS --> GHA
  GHA -- deploy-pages --> PAGES
  GHA -- D1 import token --> WK
  GHA -- R2 S3 token, monthly --> R2

  DNS --> PAGES
  DNS -- AAAA only, proxied --> ZE
  DNS --> WK
  DNS -- custom domains --> R2
  ZAA -- R2 S3 token --> R2
  ZPA -- R2 S3 token --> R2
  WK --> R2
```

## 2. Public endpoints

| Host | What it serves | Runs on | Deployed by |
| --- | --- | --- | --- |
| `ocarroeletrico.com` | The site for drivers (from Voltaria) | GitHub Pages (OCarroEletrico) | `pages.yml`: push to `main` and every Monday |
| `voltaria.ocarroeletrico.com` | What Voltaria is, how to use it | GitHub Pages (Voltaria) | `pages.yml`: push to `main` |
| `postos.ocarroeletrico.com` | NAP dashboard (the old `nap.` host redirects here), `/ohmigo/chargers.json`, `/data/sites/`, `/photos/` (OSM and Commons photos only; olh'o'posto's are linked) | GitHub Pages (nap-dashboard) | `pages.yml`, triggered by the data workflows and by pushes |
| `ceme.ocarroeletrico.com` | CEME simulator and `/v1` API | Zerops `CEME` → `api` | Zerops webhook on push to `main` |
| OMIE statistics domain (separate zone) | `/omie` page, same `api` service picked by `Host` | Zerops `CEME` → `api` | same |
| `ohmigo.ocarroeletrico.com` | MCP server at `/mcp`, landing and legal pages | Zerops `ohmigo-mcp` → `mcp` | Zerops webhook on push to `main` |
| `olhaoposto.ocarroeletrico.com` | olh'o'posto pages, API, MCP | Cloudflare Worker + D1 + KV | Workers Builds on push to `main` touching `worker/` |
| `pictures.ocarroeletrico.com` | Static photo links | R2 `pictures` custom domain, no Worker | written by the Worker on approval |
| `panoramax.ocarroeletrico.com` | Panoramax instance (outside the federation) | Zerops `Panoramax` → `pano` | Zerops webhook on push to `main` |
| AmpereArchive public host | Current status and history, read-only, one path prefix only | R2 custom domain on the archive bucket | written by the collector |
| `maptiles.ocarroeletrico.com` | Basemap pmtiles, glyphs, sprites | R2 `basemap` custom domain | `basemap-tiles.yml`, monthly |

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
| CEME | `db` | PostgreSQL 18, single | 1 | 2 vCPU, 1 GB, 5 GB disk | Zerops never patches a single-node DB; upgrade = recreate + restore (`infra.md`) |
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
| archive bucket | R2 | public read under one prefix only, via custom domain and a WAF rule; the rest is private | collector (write), nap, ohmigo, browsers (read) | No second copy (see §7) |
| `pictures` | R2 | yes, custom domain, TLS 1.3 minimum | olh'o'posto Worker (write) | Cache rule: 30 days at the edge, 4xx never cached; Worker purges on change |
| `pictures-staging` | R2 | no | Worker | Must be a separate bucket: everything in `pictures` is public. No lifecycle rule: the Worker still reads the staging copies of published photos |
| `panoramax` | R2 | no | Panoramax `pano` | **No backup** of the original photos today |
| `basemap` | R2 | yes, custom domain, TLS 1.3 minimum | nap site | Cache rule: 30 days, `current.json` never cached |
| `olhaoposto` | Worker | yes | everyone | Cron every 6 h; Workers Logs on; Free-plan 10 ms CPU per request |
| D1 `pictures` | D1, EU jurisdiction | via Worker | Worker, GHA import | Free-plan daily write budget shapes the import (writes only what changed) |
| `olhaoposto-oauth` | KV | via Worker | MCP OAuth grants | ID looked up by title at deploy, not committed |
| Rate-limit bindings | Workers | — | upload, login, search, takedown | In the Worker because the zone's single Free rate-limiting rule is taken |
| Rate-limiting rule | WAF | — | ohmigo `/mcp`, any method, every host in the zone, per IP | The only one the Free plan allows. Live and enabled |
| WAF custom rules | WAF | — | the archive's public host, Panoramax reports (only from the Worker) | |
| Cache rules | Cache | — | `pictures`, `maptiles`, two for `panoramax` | Panoramax sends `public` on everything; the rules stop the API and tiles being cached |
| Access application | Zero Trust Free | — | olh'o'posto `/admin*` | Login screen before the Worker |
| Turnstile | — | — | olh'o'posto upload and takedown forms | |

## 5. GitHub Actions

Public repos run Actions minutes for free; AmpereArchive is private and only runs CI. Actions are pinned by SHA everywhere and Dependabot bumps them.

| Repo | Workflow | When | What it does | Credentials it uses |
| --- | --- | --- | --- | --- |
| nap-dashboard | `refresh.yml` | 4×/day + weekly report on Monday | Whole pipeline, guards, uploads the `network` artifact; weekly run commits the reports | Push App (weekly publish), tracker URL secret |
| nap-dashboard | `network-24h.yml` | hourly | Last 24 h from the archive → artifact | none |
| nap-dashboard | `site-history.yml` | hourly | Per-socket usage shards → artifact | none |
| nap-dashboard | `pages.yml` | after each of the above, and on push | Picks the newest trusted artifact, validates, deploys Pages, IndexNow | Pages token |
| nap-dashboard | `basemap-tiles.yml` | monthly | Cuts Portugal from the Protomaps build, uploads over R2's S3 API | R2 token scoped to `basemap` |
| nap-dashboard | `agents.yml` | after the weekly report | Anomaly agent (a model with a shell) on its own runner; output reviewed before it lands | model API key, Push App |
| nap-dashboard | `pr-checks.yml` | PRs | Path rules, syntax, `validate_site`, unit tests | none |
| ohmigo-mcp | `ci.yml`, `cla.yml` | push, PRs | `npm test` (the Evals job is off until an API key exists); CLA via the shared workflow | none |
| ohmigo-mcp | `offers.yml` | weekly | Scrape the price blog → PR | Offers App |
| CEME-v2 | `ci.yml`, `cla.yml` | push, PRs | `npm test`; CLA via the shared workflow | none |
| OlhaOPosto | `checks.yml`, `dco.yml` | PRs | Worker tests, Panoramax drift tests; DCO via the shared workflow | none |
| OlhaOPosto | `import-stations.yml` | hourly | `chargers.json` → D1 | Cloudflare token with D1 edit only |
| Voltaria | `checks.yml`, `dco.yml` | PRs | Skill, knowledge and source checks; DCO via the shared workflow (required check `dco / dco`) | none |
| Voltaria | `pages.yml`, `release.yml` | push; `vX.Y.Z` tag | Site + IndexNow; skill zips + `plugin` branch | Pages token |
| OCarroEletrico | `checks.yml`, `dco.yml`, `links.yml` | PRs; weekly | Page checks against the skills; DCO; link check | none |
| OCarroEletrico | `indexnow.yml`, `dco-check.yml`, `cla.yml` | `workflow_call` only | The shared copies the other repos call by SHA. The DCO script always comes from this repo, never from the caller's PR | none of their own; CLA callers pass theirs |
| OCarroEletrico | `pages.yml` | push + Monday | Build the site (dated facts follow the calendar) + IndexNow | Pages token |
| AmpereArchive | `ci.yml` | push, PRs | `npm test` | none |

Two GitHub Apps exist only to push or open PRs in a way that triggers workflows (a `GITHUB_TOKEN` push does not). Their tokens are minted per job and live one hour.

Every cron on every platform (Actions, the Zerops crontab and in-process timers, the Worker's cron trigger), with what it reads and writes, is in `data-dependencies.md` §5.

## 6. Where secrets live

Names only. Values are in the platform's secret store, never in a repo.

| Where | Names |
| --- | --- |
| Zerops `collector` | R2 credentials for its bucket, an optional contact for the User-Agent |
| Zerops CEME `api` | `JWT_SECRET`, `DATABASE_APP_URL`, `CEME_API_KEY` (+ `CEME_API_KEY_RATE_LIMIT`) |
| Zerops `mcp` | `CEME_API_KEY`, `DATASET_URL`, `HEALTHZ_TOKEN`, optional `ARCHIVE_STATUS_URL` |
| Zerops `pano` | `FS_URL` (R2 keys inside), `FLASK_SECRET_KEY` |
| Worker | `PANORAMAX_TOKEN`, `PANORAMAX_REPORT_KEY`, `OSM_CLIENT_ID`, `OSM_CLIENT_SECRET`, `TURNSTILE_SECRET`, `CF_CACHE_PURGE_TOKEN`, `CF_ZONE_ID` |
| nap-dashboard Actions | `PUSH_APP_PRIVATE_KEY`, `TRACKER_URL`, model API key, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY` (variables: `PUSH_APP_CLIENT_ID`, `AMPERE_ARCHIVE_URL`, `NAP_STATUS_SOURCE`, `R2_ACCOUNT_ID`, model name) |
| ohmigo-mcp Actions | `OFFERS_APP_PRIVATE_KEY` (variable `OFFERS_APP_CLIENT_ID`) |
| OlhaOPosto Actions | `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID` |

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

## 8. Where the infra is documented today

- CEME-v2: `infra.md` (the most complete; the other Zerops services point to it for the DNS and Access Policy steps).
- ohmigo-mcp: `docs/06-run-and-deploy.md`.
- AmpereArchive: `Docs/deploy.md`.
- OlhaOPosto: `Docs/infra.md` (Panoramax on Zerops) and `Docs/cloudflare.md` (olh'o'posto's own Cloudflare resources).
- nap-dashboard: `docs/workflows.md` (workflows, secrets, basemap).
- Shared CI (IndexNow, DCO, CLA): OCarroEletrico `docs/shared-ci.md`.
- Zerops exposure runbook and zone-wide Cloudflare rules: the public `CarregaErvilhas/Architecture` repo, `Docs/zerops-exposure.md` and `Docs/cloudflare-zone.md`. The per-service docs above keep only their own service and link there.

This file is the first place that shows all of it together.
