# Data dependencies

How data moves between the thirteen repositories of the O Carro Elétrico group (ten product/service repositories plus `Brand`, `Architecture` and `.github`, grouped by `_OCE`). The nodes that matter are the **published artifacts** (files and APIs other projects read), not the repos: a change to one of them is a cross-project change.

Three diagrams, one per data family, then the contract table that every diagram edge refers to. Diagrams are Mermaid flowcharts in UML component style: rounded boxes are services or jobs, cylinders are stores, parallelograms are published artifacts, dashed edges are optional or fallback reads.

## 1. Network data (the spine)

Everything about chargers, sockets, status and history comes from the national access point (NAP) and flows through two producers: the **AmpereArchive collector** (status history) and the **Postos PT pipeline** (the network model).

```mermaid
flowchart LR
  subgraph EXT["Third-party sources"]
    NAPS[("NAP status feed<br/>~40 MB XML, minutes")]
    NAPI[("NAP static feed<br/>~190 MB XML, ~daily")]
    MOBID[("MOBI.Data tariffs + stations JSON")]
    DGEG[("DGEG operator registry pages")]
    OSM[("OSM: minutely replication diffs,<br/>Geofabrik extract, umap layers,<br/>Overpass dump (fallback)")]
    CAOP[("CAOP municipality polygons")]
    CAT[("Community charger-model catalogue")]
    PROTO[("Protomaps planet builds<br/>monthly extract")]
  end

  subgraph AA["AmpereArchive"]
    COL(["collector<br/>Zerops, single container"])
  end
  STATUS[/"v1/PT/status.json.gz<br/>current status"/]
  PARQ[/"v1/country=PT Parquet<br/>hourly tables + manifest"/]

  subgraph ND["nap-dashboard"]
    REF(["refresh.yml<br/>data + weekly report"])
    HR(["hourly.yml"])
    HZ(["healthz.yml"])
    OW(["osm-watch.yml"])
    BM(["basemap-tiles.yml"])
    PG(["pages.yml<br/>the only Pages publisher"])
  end
  GHD(["Worker gh-dispatch"])
  OSMCOPY[/"R2 entropy-of-the-map (private)<br/>own copy of the PT OSM"/]
  SDATA[/"Pages: site/data/*.json"/]
  subgraph R2P["R2 proximacentauri: the only public copy"]
    MODEL[/"chargers.json<br/>the network model (schema 2)"/]
    SHARDS[/"data/sites/xx.json.gz<br/>256 shards (FNV-1a)"/]
    CHG[/"changes.json"/]
  end
  TILES[/"R2 basemap<br/>portugal-*.pmtiles, power-*.pmtiles<br/>+ current.json"/]

  subgraph OH["ohmigo-mcp"]
    MCP(["MCP server + HTTP API, Zerops"])
  end
  subgraph OOP["OlhaOPosto"]
    IMP(["import-stations.yml"])
    D1[("D1: stations, evses,<br/>locations")]
    WK(["Worker olhaoposto"])
  end
  WEB(["postos site in the browser"])
  OWEB(["olh'o'posto home page<br/>in the browser"])
  AN1(["Android apps<br/>core/network"])

  NAPS --> COL
  NAPI --> COL
  COL --> STATUS
  COL --> PARQ

  NAPI --> REF
  NAPS -. default source .-> REF
  STATUS -. NAP_STATUS_SOURCE=archive .-> REF
  MOBID --> REF
  DGEG --> REF
  OSM --> REF
  OSM -- "replication diffs" --> OW
  OSM -- "Geofabrik extract, bootstrap" --> OW
  OSMCOPY -- "saved state" --> OW
  OW --> OSMCOPY
  OSMCOPY -- "osm job" --> REF
  OW -- "PT OSM changed: osm_only build" --> REF
  CAOP --> REF
  CAT --> REF
  PARQ --> REF
  PARQ --> HR
  PROTO --> BM
  OSM -- "Geofabrik extract, power=*" --> BM
  BM -- "9th of the month 03:17 (GitHub cron)" --> TILES

  GHD -- "data: 02:49, 08:49, 14:49, 20:49<br/>report: Mon 06:00" --> REF
  GHD -- "every hour :07" --> HR
  GHD -- "every 15 min" --> OW
  GHD -- "every 15 min (:07 :22 :37 :52)" --> HZ
  GHD -- "every hour :23" --> IMP
  REF -- "job oop, when the model changed" --> IMP
  R2P -. freshness check .-> HZ

  REF -- network artifact --> PG
  REF -- publish_r2 --> MODEL
  HR -- publish_r2 --> SHARDS
  HR -- publish_r2 --> CHG
  PG --> SDATA

  MODEL --> MCP
  SHARDS --> MCP
  STATUS -. ARCHIVE_STATUS_URL .-> MCP
  NAPS -. fallback / default .-> MCP

  MODEL --> IMP --> D1
  D1 <--> WK

  SDATA --> WEB
  SHARDS --> WEB
  MODEL --> AN1
  STATUS -. core reader .-> AN1
  SHARDS -. core reader .-> AN1
  SDATA -. basemap.json, core reader .-> AN1
  TILES -. core reader .-> AN1
  CHG --> WEB
  STATUS --> WEB
  TILES --> WEB
  TILES --> OWEB
  WK -- "/api/v1/sites" --> OWEB
```

Times are UTC. The `gh-dispatch` edges are the normal way those workflows start; their own `schedule` crons stay only as a late fallback (§5).

What to read from it:

- **nap-dashboard owns the network model.** Power, fees, regime, OSM overrides and positions are decided once in `scripts/ohmigo_dataset.py`; the site, ohmigo and olh'o'posto all read the result. Nobody else recomputes it.
- **R2 `proximacentauri` is the only public copy** of the model, the 24 h changes and the usage shards; GitHub Pages carries the site and its `site/data`. If a `publish_r2` job fails, R2 keeps the last upload and ohmigo, olh'o'posto and the site keep reading it. That is safe, but it is one bucket fed by one repo.
- **The NAP is read three times**: by the collector (every minute and hourly), by Postos PT (static feed 4×/day; status unless `NAP_STATUS_SOURCE=archive`), and by ohmigo (status, unless `ARCHIVE_STATUS_URL` is set). The archive's own plan lists "one read of the NAP for all our services" as a goal; it is not true yet.
- **The collector is a single container by design** (two would write every event twice). While it is down, status history is lost for good, and the consumers fall back to the NAP.

## 2. Knowledge, pricing and brand

Text about rules and incentives comes from Voltaria. Shared group copy, mascots, `install.js` and the Nunito font come from Brand. Energy prices come from CEME-v2. Direct operator offers live in ohmigo.

```mermaid
flowchart LR
  subgraph EXT["Third-party sources"]
    LAW[("Legislation, regulator and<br/>standards sources")]
    OMIE[("OMIE day-ahead prices")]
    PER[("Third-party OMIE period +<br/>futures files")]
    TAR[("Regulator access tariffs")]
    CEMES[("CEME tariff pages")]
    BLOG[("Community price blog")]
  end

  subgraph BR["Brand"]
    KIT[/"group.json, mascots,<br/>install.js, Nunito"/]
  end

  subgraph VO["Voltaria"]
    SK[/"skills/*/*/SKILL.md"/]
    KN[/"knowledge/incentives.json"/]
    KV[/"knowledge/vehicles/"/]
    SY(["sync-ev-data.yml<br/>monthly (3rd, 05:23)"])
    REL(["release.yml on vX.Y.Z"])
    VSITE(["pages.yml"])
  end
  PLUG[/"plugin branch + zip per skill"/]

  subgraph CE["CEME"]
    API(["api service, Zerops"])
    PGC[("Postgres: tariffs, OMIE,<br/>promos, API keys")]
    CWEB(["CEME & OMIE web pages"])
  end
  V1[/"CEME /v1 API<br/>simulate, tariffs, promos"/]

  subgraph OH["ohmigo-mcp"]
    MCP(["MCP server, Zerops"])
    HAPI[/"HTTP /api/v1/*<br/>session + quote"/]
    OFF[/"offers/custofinal.json,<br/>manual.json, networks.json"/]
    SCR(["offers.yml<br/>scrape to PR"])
  end
  subgraph OC["OCarroEletrico"]
    BUILD(["pages.yml"])
  end
  subgraph RE["Renovaveis"]
    RBUILD(["pages.yml"])
  end
  OTHER(["nap-dashboard & OlhaOPosto<br/>sites"])
  subgraph AN["Android"]
    AQ(["core/pricing: OhmigoClient, CemeClient"])
    AB(["Android apps<br/>ui-kit, bundle reader, apps"])
  end

  LAW -. authors rewrite .-> SK
  LAW -. authors rewrite .-> KN
  SK --> REL --> PLUG
  SK --> VSITE
  KN --> VSITE
  SY -- "PR (RDW register)" --> KV
  KV --> VSITE

  SK -- git submodule, Dependabot weekly --> MCP
  KN -- git submodule, Dependabot weekly --> MCP
  KV -- git submodule, Dependabot weekly --> MCP
  SK -- git submodule, Dependabot weekly --> BUILD
  KN -- "{{factos}} at build" --> BUILD
  SK -- git submodule, Dependabot weekly --> RBUILD
  KN -- "{{factos}} at build" --> RBUILD

  KIT -- brand/ submodule, Dependabot weekly --> VSITE
  KIT -- brand/ submodule, Dependabot weekly --> BUILD
  KIT -- brand/ submodule, Dependabot weekly --> RBUILD
  KIT -- brand/ submodule, Dependabot weekly --> MCP
  KIT -- brand/ submodule, Dependabot weekly --> CWEB
  KIT -- brand/ submodule, Dependabot weekly --> OTHER

  OMIE --> API
  PER --> API
  TAR -. "by hand, db/tar.js" .-> API
  CEMES -. agent check + human approval .-> API
  API <--> PGC
  API --> V1
  V1 --> CWEB
  V1 -- API key, cache, breaker --> MCP
  V1 -- "Bearer web session, /v1/*" --> AQ
  MCP --> HAPI
  HAPI -- "Bearer session, 15 km cell batch" --> AQ
  SK -- voltaria/ submodule, Dependabot weekly --> AB
  KN -- voltaria/ submodule, Dependabot weekly --> AB
  KV -- voltaria/ submodule, Dependabot weekly --> AB
  KIT -- brand/ submodule, Dependabot weekly --> AB

  BLOG --> SCR
  SCR -- "Mon 07:00 (GitHub cron)" --> OFF --> MCP
  CRON(["GitHub schedule"]) -- "Mon 05:17, and on push" --> BUILD
  CRON -- "Mon 05:37, and on push" --> RBUILD
```

What to read from it:

- **CEME-v2 owns energy-price math** (TAR, OMIE, time zones, VAT). ohmigo calls `/v1/simulate`, `/v1/tariffs` and `/v1/promos` and never recomputes.
- **The Android apps do not recompute prices either.** `core/pricing` asks ohmigo `POST /api/v1/quote` (which runs the same `quote.js` as `/mcp`) and CEME `/v1/*`, and shows the answer as it comes. Quotes use the canonical grid-cell batch of `site_ids`, never coordinates or vehicle nicknames.
- **The Android apps carry a Voltaria bundle built from the submodule.** `scripts/build-voltaria-bundle.py` compiles the selected skills, incentives and vehicle catalogue from the pinned `voltaria/` submodule into `apps/*/src/main/assets/voltaria-bundle-v1.json.gz`; Dependabot bumps that submodule weekly like the others, and CI checks the committed seeds against it. A weekly ETag refresh reads `voltaria.ocarroeletrico.com/<app>/voltaria-bundle-v1.json.gz` (publisher not built yet); an unknown `schema`, an incomplete bundle, a downgrade or one built for another app is refused and the old copy stays.
- **Voltaria and Brand are consumed as pinned submodules.** Dependabot bumps each consumer weekly to the newest `vX.Y.Z` tag (not the tip of `main`), so an untagged commit never reaches consumers.
- **A Voltaria skill is found by name, never by path.** The area folder is only where it lives, so moving a skill to another area breaks nobody. Renaming a skill is a major.
- **Each site lists the Voltaria skills it publishes**, in its own repo (`GROUPS` in OCarroEletrico `scripts/oce.py` and in Renovaveis `scripts/core.py`). Voltaria carries no per-site flags. A skill a site hasn't decided on is a warning there, not a failure, and a new site follows the same pattern.
- **One implicit contract crosses repos with no check**: a CEME promotion's `network` label (CEME-v2 `PROMOS`) must exist in ohmigo's `offers/networks.json`, or it silently matches nothing.

## 3. Photos

How olh'o'posto's photos reach the network model, the nap site and ohmigo.

```mermaid
flowchart LR
  USER(["Contributor browser"])
  OSMLOGIN[("OSM OAuth")]
  subgraph OOP["OlhaOPosto"]
    WK(["Worker: pages, API, MCP,<br/>cron every 6 h at :00,<br/>hourly at :30 (sites & exports)"])
    D1[("D1: stations, photos,<br/>selections, purge_queue")]
    STG[("R2 pictures-staging, private<br/>1024 + 400 px kept + exports")]
    PIC[("R2 pictures, public<br/>+ the map sites file")]
    PANO(["Panoramax on Zerops<br/>API + worker + db refresh at :17"])
    PDB[("Postgres + PostGIS")]
    PR2[("R2 panoramax, private")]
    IMP(["import-stations.yml"])
  end
  STATIC[/"pictures.*: static link per<br/>station, socket and location"/]
  MAINAPI[/"API: main-photos, photos.json"/]
  LIVEAPI[/"API: stations/{id}, locations/{id}<br/>5 min memo, purged on change"/]
  COMMENTS[/"API: stations/{id}/comments,<br/>locations/{id}/comments<br/>5 min memo, purged on write"/]
  FEEDBACK[/"API: stations/{id}/feedback<br/>5 min memo, purged on write"/]
  MISSIONS[/"API: missions, every place<br/>that needs a photo or an answer"/]

  subgraph ND["nap-dashboard"]
    PH(["charger_photos.py<br/>in refresh.yml"])
  end
  MODEL[/"R2 chargers.json: photo links,<br/>planned, toConfirm, questions, stationAreas"/]
  GHD(["Worker gh-dispatch"])
  NAPSITE(["postos site, in the browser"])
  OHMCP(["ohmigo-mcp & AI assistants"])
  GAME(["Cabo Solto: site and Android app"])
  AN3(["Android monorepo<br/>apps/carro, core/oop"])

  USER --> WK
  OSMLOGIN --> WK
  WK <--> D1
  WK <--> STG
  WK -- service account / report header --> PANO
  PANO <--> PDB
  PANO --> PR2
  WK -- on approval / chooseMain --> PIC --> STATIC
  WK --> MAINAPI
  WK --> LIVEAPI
  WK --> COMMENTS
  WK --> FEEDBACK
  WK --> MISSIONS

  MAINAPI --> PH
  PH --> MODEL

  GHD -- "data: 02:49, 08:49, 14:49, 20:49" --> PH
  GHD -- "every hour :23" --> IMP
  MODEL -- stations and questions, no photos --> IMP --> D1
  MODEL --> OHMCP
  LIVEAPI -- on opening site/location --> NAPSITE
  COMMENTS -- latest 3 on a site --> NAPSITE
  FEEDBACK -- on opening a site --> NAPSITE
  LIVEAPI -. on station open .-> AN3
  COMMENTS -. on comments open .-> AN3
  MISSIONS -. core/oop, on demand .-> AN3
  MISSIONS --> GAME
  GAME -- "Android app, signed in:<br/>photos and answers" --> WK
  MISSIONS -- trip game --> OHMCP
  STATIC --> NAPSITE
  STATIC --> OHMCP
  PANO -- thumbnails --> NAPSITE
  PANO -- thumbnails --> OHMCP
```

Times are UTC; the native workflow crons stay only as a late fallback (§5).

What to read from it:

- **The loop carries no photos back.** olh'o'posto publishes photos, Postos PT links them into the model, and olh'o'posto's import reads stations from the model without taking any photo.
- **Only olh'o'posto photos are used.** `charger_photos.py` reads olh'o'posto's API; third-party photos are neither linked nor copied, and Pages serves no `/photos/`.
- **olh'o'posto is the only writer of photo data.** Postos PT only reads. The model carries links (the static link on `pictures.*` with `?v=<photo id>` for a main photo, the Panoramax thumbnail for the others), and the nap site also asks olh'o'posto's station and location JSON live when someone opens one, so a new photo shows in minutes.
- **One list for the trip game.** olh'o'posto keeps each question on its station, from the model, and its `/api/v1/missions` says which places and questions the game has, their names and texts. Cabo Solto (web and Android) and both MCP servers show it as it is.
- **The Cabo Solto Android app also writes to olh'o'posto.** Once the person signs in with OpenStreetMap, it sends photos and answers (comments on a station) through the API. They follow the site's rules and moderation.
- `panoramax.ocarroeletrico.com` is federated in `api.panoramax.xyz` (instance `olhoposto`, metadata harvested only; images stay on our server).
- **The zone's Hotlink Protection** answers `403` to an image request whose `Referer` is another site, except on the hosts a Configuration Rule leaves open: `pictures.*` and `panoramax.*`, so ohmigo's readers, the federated Panoramax viewer (`api.panoramax.xyz`) and other sites' maps can show them, and `ohmigo.*`, `olhaoposto.*` and `ceme.*`, so assistants and search results can show their icons ([cloudflare-zone.md](cloudflare-zone.md)). `maptiles.*` stays covered: its sprites load for pages in the zone (the nap site and the olh'o'posto home page), and a local development server gets `403` for them.

## 4. Contract table

Every published artifact, who writes it, who reads it, how often, and what stops a bad version from spreading. "None" in the guard column is a finding, not a typo.

| Artifact | Producer | Consumers | Cadence | Guard |
| --- | --- | --- | --- | --- |
| NAP DATEX II feeds (external) | the NAP | collector, ohmigo, nap `refresh` | static ~daily, status ~every minute | Each parser has its own guards. The same synthetic fixture set (SHA-checked, byte-identical) runs in all three repos' tests; known differences are marked expected-fail. |
| Archive current status | AmpereArchive collector | nap site (browser), ohmigo, nap refresh (optional), Android `core/network` (core reader, not yet wired in UI) | ~every minute | Versioned by path: `v1/` changes only with an incompatible format, so a breaking change goes to `v2/` while readers stay on `v1/`. Consumers check age and the DATEX II status list. |
| Archive history tables + manifest | AmpereArchive collector | nap `refresh.yml`, `hourly.yml` (DuckDB) | hourly | Versioned by path (`v1/`, as above). nap tests on synthetic data; `anchor_mismatch` must stay 0. |
| R2 `/chargers.json` (network model) | nap `refresh.yml`, job `publish_r2` | ohmigo, olh'o'posto import, nap site, `healthz.yml`, Android apps (`core/network`, which checks `SCHEMA`) | 4×/day | `pipeline_guard`, `model_parity`, `validate_site`; `publish_r2` re-checks the model before the upload. Consumers check `SCHEMA` (ohmigo) or refuse mass removals (olh'o'posto). |
| `site/data/*.json` | nap `pages.yml` | nap site | 4×/day | `validate_site`, `model_parity`, `stage_network` |
| `chargers.json` `questions` and `questionHints` (what people can answer on site about a station) | nap `to_confirm.py`, in `refresh.yml` | olh'o'posto import, which keeps them on every station they are about | with the model | Absent means no news: the importer keeps what it had, and also when a list looks cut. The ones with `lead` need their author's credit wherever they show. nap's own `confirmar.json` has the same questions for its "Por confirmar" page only: nobody else reads it |
| R2 `/data/sites/<xx>.json.gz` | nap `hourly.yml`, job `publish_r2` | nap site (`uso.js`), ohmigo (`usage.js`), `healthz.yml`, Android `core/network` (`Shards.kt`, core reader) | hourly | `validate_site` checks the shard hash in Python and `uso.js`. nap's `test_site_history.py`, ohmigo's `test/usage.test.js` and Android's `ShardsAndGridTest` assert the same `(id, shard)` vectors. `publish_r2` re-checks the files before the upload. |
| R2 `/changes.json` | nap `hourly.yml`, job `publish_r2` | nap site, `healthz.yml` | hourly | Same trust filters as the network artifact; `publish_r2` re-checks it before the upload |
| olh'o'posto `main-photos`, `photos.json` | olh'o'posto Worker (hourly cron pre-builds `photos.json` in R2 `pictures-staging`, `src/exports.ts`) | nap `charger_photos.py` | `main-photos` on demand; `photos.json` rebuilt hourly on change (D1 fallback if missing) | nap keeps the last copy when the API fails. No version. Hides and removals advance the generation, drop the old R2 object and purge `/api/v1/photos.json` at once; other changes land on the next hourly run |
| olh'o'posto `stations/{id}`, `locations/{id}` | olh'o'posto Worker | nap site (browser), ohmigo, MCP clients, Android apps (only when a station is opened) | per request, 5 min memo purged on photo changes | The nap site keeps `sites.json`'s photos on any error and takes only images from `pictures.*` and `panoramax.*`. ohmigo accepts only those two hosts in the model. No version. |
| olh'o'posto `stations/{id}/comments`, `locations/{id}/comments` | olh'o'posto Worker | nap site (browser), MCP clients, Android apps (when a station's comments are opened) | per request, 5 min memo purged on write | The nap site asks for the latest 3 on a site and drops the section on any error; an old id answers 301; public CORS JSON. No version. |
| olh'o'posto `stations/{id}/feedback` | olh'o'posto Worker | nap site (browser), MCP clients | per request, 5 min memo purged on write | The nap site drops the block when the response is missing or not an object; an old id answers 301; public CORS JSON. No version. |
| olh'o'posto `/api/v1/sites` (one point per station or location, with or without a photo) | olh'o'posto Worker cron, file in R2 `pictures` | olh'o'posto home page map and stats; nap `to_confirm.py` (which leads already have a page) | rebuilt only when its D1 fingerprint changes or the file is missing (checked hourly), and once a day | Served from the last built file with an ETag and a 5 min cache; the object's R2 `customMetadata` carries the homepage photo and site coverage counts (read with `HEAD`). While the file is missing (before the first build, or after it is removed), the first request rebuilds it and the others get `503` with `Retry-After`, a temporary state that clients retry; the next hourly cron also rebuilds a missing file. Because it sits in `pictures`, the same file is also public on `pictures.*` under `_internal/`: not a contract, read the API. No version. |
| olh'o'posto `/api/v1/missions` (every place the trip game sends people to, with its name and questions) | olh'o'posto Worker cron, same build as the sites file (`src/missions.ts`) | Cabo Solto site and Android app; Android monorepo `core/oop` (on demand); olh'o'posto MCP (straight from R2) and ohmigo `trip.js` | with the sites file | The only place with rules about the game's places, questions, names and texts. `v` is the version of its shape, and readers refuse one they don't know: release them first. `CaboSolto/check.py --client` and `CaboSolto/test/fixtures/missions.json` guard Cabo Solto and both MCP servers in CI; Android `core/oop` does not yet run `check.py --client` or the shared fixture in CI. |
| olh'o'posto sign-in and sending for the app (`/auth/app`, `/auth/app/token`; `POST /api/v1/photos`, `/photos/large`, `/stations/{id}/comments`) | olh'o'posto Worker (`src/appauth.ts`) | Cabo Solto Android app, with a token that only has `photos:send` and `comments:send` | on demand | Installed apps can't be changed from here: old versions have to keep working, so release the Worker first and only add. The app's blurring follows the upload page's modules: change both together. **No check across the repos.** |
| Postos PT `data/basemap.json` (main roads and places) | nap `refresh.yml` | nap site map; Cabo Solto Android app (radar, downloaded whole); Android monorepo `core/network` (`BaseMap.kt`, core reader) | with the site | Postos PT documents it as the site's own working data, free to change with the front end, but installed apps read it too: a change of shape leaves them without that map until they update. **No check across the repos.** |
| `cabosolto.*/.well-known/assetlinks.json` | `CaboSolto` `site/` | Android, to open shared trip links in the app | with the site | Has the fingerprint of the app's signing key |
| `pictures.*/<id>.jpg` | olh'o'posto Worker (on approval) | anyone: OSM, apps, nap (linked, not copied), ohmigo | on approval | Moderation; cache purge on change. Out of the zone's Hotlink Protection |
| CEME `/v1` | CEME-v2 `api` | CEME web pages, ohmigo, Android apps (`core/pricing` `CemeClient`) | per request | ohmigo has cache, quota and breaker; Android `CemeClient` has no breaker or cache, and installed apps cannot follow breaking changes. **No contract test across the three repos.** |
| ohmigo `/api/v1/*` (`GET /session/challenge`, `POST /session`, `POST /quote`) | ohmigo `src/api.js` | Android apps (`core/pricing` `OhmigoClient`) | per request | Anonymous session after a SHA-256 micro proof of work; per-IP rate limit on `/session/challenge`, `/session` and `/quote` (behind validated trusted proxies via `OHMIGO_TRUST_PROXY`) plus per-`sid` rate limit on `/quote` (weighted for heavy uncached simulations); strict body (no coordinates, no nicknames, canonical 25-site batches). Session lifetime and limits are in ohmigo `src/api.js`; dense-cell chunking is in Android `core/network` `GridCell15km.batchesFor` and `apps/carro` `AppGraph.quoteCellBatches`. Same `quote.js` as `/mcp`, and ohmigo's parity test compares both to the cent. `NODE_ENV=production` is set in `zerops.yml`, so a missing or short `OHMIGO_SESSION_SECRET` fails closed with `503`. |
| `voltaria.ocarroeletrico.com/<app>/voltaria-bundle-v1.json.gz` (schema 1; not published yet) | Voltaria release (planned) | Android apps (`carro`, `renovaveis`), ETag refresh | on app open, at most weekly (interval in `core/voltaria` `Updater.kt`) | Unknown `schema`, incomplete bundle or one built for another app is refused and the old copy stays; the seed in the APK is built from a pinned Voltaria commit and checked in CI |
| `download.ocarroeletrico.com/versions.json` (not published yet) | direct release of the Android apps | Android apps (`ui-kit` `DirectUpdater`) | on app open only, schedule in `core/common` `UpdateSchedule` | ETag; SHA-256 of the APK checked before installing (signing keys provisioned in `android-release-*`; release workflow not set up yet) |
| CEME `PROMOS` network labels | CEME-v2 seed | ohmigo `promos.js` via `offers/networks.json` | per deploy | Runtime only: ohmigo's `/healthz` turns `degraded` when a promotion's label is missing from `networks.json` (`promoNetworksUnknown` with the token). No CI check across the two repos. |
| Voltaria skills + `knowledge/` | Voltaria | ohmigo (submodule), OCarroEletrico and Renovaveis (submodule, `sourceSha`), Android apps (submodule `voltaria/`, built into the bundle row above), plugin branch | per release (`vX.Y.Z`) | Semver on Voltaria. Dependabot bumps each submodule consumer weekly to the newest `vX.Y.Z` tag; untagged commits never reach them. Android's bundle is rebuilt from its pinned `voltaria/` commit by `scripts/build-voltaria-bundle.py`, and CI checks the committed seeds against it. |
| `offers/custofinal.json` | ohmigo `offers.yml` | ohmigo | weekly | PR reviewed by a person; required `test` check |
| Basemap `portugal-*.pmtiles` + `current.json`, glyphs, sprites | nap `basemap-tiles.yml` | nap site ("detailed map"), olh'o'posto home page map, Cabo Solto site and Android app (streets under the trip and the map), Android monorepo `core/network` map readers | monthly | `current.json` pointer, range and CORS check after upload. `current.json` also names the nap site's power-grid overlay (`power`, `power-*.pmtiles`, built by the same workflow from Geofabrik's extract); each job rewrites only its own keys, and olh'o'posto reads only `pmtiles`. Both sites read `fonts/` and `sprites/v4/` by path and render with MapLibre GL, pmtiles and `@protomaps/basemaps`: nap pins committed copies by SHA-256, olh'o'posto takes them as npm `devDependencies` bumped by Dependabot. A new tile schema, sprite version or style major has to land in `basemap-tiles.yml` and every reader together: Cabo Solto reads the PMTiles with code of its own (`site/streets.js`, `android/core` `Streets.kt`), with no map library. Installed apps follow `current.json` too and can't be changed from here: a new schema that the old reader can't draw leaves them without streets until they update. **No check across the repos.** |
| D1 `stations`, `evses` | olh'o'posto import (also the sites to confirm, from the model's `toConfirm`, and what is asked about each station, from `questions`) | olh'o'posto Worker | hourly (no-op when unchanged), and right after a `refresh.yml` that changed the model | Skips a feed whose `generatedAt` it already imported, unless the import itself changed since (`IMPORT_VERSION`); mass-missing brakes for the stations and, apart, for the sites to confirm and the questions (limits in olh'o'posto `worker/scripts/lib/stations.ts`, `lib/construction.ts` and `lib/questions.ts`), never deletes. An absent `toConfirm` or `questions` keeps the last one |
| Trip game: engine `volta.js` (site + MCP) | `CaboSolto`, tagged `vX.Y.Z` | `cabosolto.ocarroeletrico.com` (standalone site); olh'o'posto MCP and ohmigo MCP (`volta.js` only, as pinned `cabosolto/` submodule); Postos PT and olh'o'posto link and redirect to the site | Pages on push to `main`; MCP consumers bumped weekly by Dependabot | `CaboSolto/check.py` + `SHA256SUMS`, and its own tests. The Android app is in the same repo, with its own `android-vX.Y.Z` releases. The engine has no rules about places: they are in olh'o'posto's `/api/v1/missions`. |
| Group page text and order, mascots, `install.js`, font | `Brand` (`group.json` and files), tagged `vX.Y.Z` | the 9 consumers (`Android`, `CaboSolto`, `CEME`, `nap-dashboard`, `OCarroEletrico`, `ohmigo-mcp`, `OlhaOPosto`, `Renovaveis`, `voltaria`), as a pinned `brand/` submodule | per Brand release, bumped weekly by Dependabot | `Brand/check.py` + `SHA256SUMS`; each site's CI runs `brand/check.py --against` on the files it serves, while `Android` runs `scripts/check-structure.py` and `scripts/svg-to-vector.py --check`. |

## 5. Schedules: every cron and timer that moves data

What runs on its own, on each platform, and what it reads and writes. All times are **UTC**, the cron's own clock. GitHub delivers this organisation's crons hours late, so the Worker `gh-dispatch` (under Cloudflare below) starts the time-sensitive workflows; their own crons stay only as a late fallback. Event-driven jobs (push, tag, PR) are left out unless they move data.

### GitHub Actions

| Repo | Workflow | Cron | Reads | Writes / triggers |
| --- | --- | --- | --- | --- |
| nap-dashboard | `refresh.yml` "Network data" | `49 2,8,14,20 * * *` (also `gh-dispatch`) | NAP static (+ status unless `archive`), MOBI.Data, DGEG, own PT OSM copy (R2 `entropy-of-the-map`; Overpass dump as fallback), umap, Geofabrik (first run of the UTC day), CAOP, model catalogue, archive Parquet, olh'o'posto photos API | `network` artifact → dispatches `pages.yml`; `chargers.json` → R2 `proximacentauri` |
| nap-dashboard | `refresh.yml` "Weekly report" | `0 6 * * 1` (also `gh-dispatch`) | the same | `chargers.json` → R2; commits `facts.md`, `errors.md`, `novidades.md`, `network-census.json`, `site/` → `pages.yml` |
| nap-dashboard | `osm-watch.yml` | `*/15 * * * *` (also `gh-dispatch`) | OSM minutely replication diffs; Geofabrik's Portugal extract to bootstrap; its own state in R2 `entropy-of-the-map` | state and export → R2 `entropy-of-the-map`; dispatches `refresh.yml` with `osm_only=true` when the PT OSM changed (debounced; the window is set in `osm-watch.yml`) |
| nap-dashboard | `hourly.yml` | `7 * * * *` (also `gh-dispatch`) | archive Parquet, last 24 h and per-site history; own state in Actions cache | `network-24h` and `site-history` artifacts → `changes.json` and shards to R2 `proximacentauri` |
| nap-dashboard | `healthz.yml` | `7,22,37,52 * * * *` (also `gh-dispatch`) | AmpereArchive's R2 files, ohmigo, CEME, Panoramax, R2 `proximacentauri` | opens, updates or closes one issue |
| nap-dashboard | `basemap-tiles.yml` | `17 3 9 * *` (9th of each month) | the latest Protomaps planet build; Geofabrik's Portugal extract | new `portugal-*.pmtiles`, `power-*.pmtiles` + `current.json` in R2 `basemap` |
| nap-dashboard | `pages.yml` | none: dispatched by `refresh.yml`, or push to `site/**`, `brand`, `facts.md`, `errors.md`, `novidades.md`, `pages.yml` | newest trusted `network` artifact | the Pages site and `site/data`; IndexNow on push |
| OlhaOPosto | `import-stations.yml` | `23 * * * *` (also `gh-dispatch`) | R2 `chargers.json` | D1 (only changed rows; no-op when `generatedAt` is unchanged, unless the import itself changed since: `IMPORT_VERSION`) |
| ohmigo-mcp | `offers.yml` | `0 7 * * 1` | the community price blog | a PR changing `offers/custofinal.json` (a person merges) |
| OCarroEletrico | `pages.yml` | `17 5 * * 1` (and on push) | Voltaria submodule, `incentives.json` dated by build day | ocarroeletrico.com |
| OCarroEletrico | `links.yml` | `41 6 * * 1` | every external link in the site | a failed run when a link breaks |
| Renovaveis | `pages.yml` | `37 5 * * 1` (and on push) | Voltaria submodule, `incentives.json` dated by build day | renovaveis.net; IndexNow on push |
| Renovaveis | `links.yml` | `53 6 * * 1` | every link in the site | a list of the external links that did not answer; a failed run only when an internal link breaks |
| Voltaria | `sync-ev-data.yml` | `23 5 3 * *` (3rd of each month) | the Dutch vehicle register (RDW) | a PR changing `knowledge/vehicles/` and the generated catalogue (a person merges) |
| Voltaria | `directory-check.yml` | `41 * * * *` | Claude's plugin directory, head of the `plugin` branch | opens, updates or closes an issue when the directory lags more than 2 hours |
| Voltaria | `links.yml` | `13 4 * * 1` | external source links in `skills/*/*/SKILL.md` | best-effort check; warns or fails on broken links |
| `_OCE` | `update-submodules.yml` | `17 4 * * *` | `main` HEAD of every submodule | moves submodule pointers and pushes `_OCE` `main` via `OCE_APP` |
| `_OCE` | `sentinel.yml` | `17 5 * * 1` (and on push, PRs) | `main` of the submodules | a failed run when a cross-repo contract breaks |

Nothing Voltaria publishes moves on a schedule: its site deploys on push, and a `vX.Y.Z` tag builds the release and the `plugin` branch. Besides the monthly vehicle PR above, it has two crons that only check: the links, weekly (`links.yml`), and Claude's plugin directory (`directory-check.yml`), which opens an issue when the directory doesn't serve the head of the `plugin` branch.

### Zerops

Zerops has one real crontab entry. The rest of the scheduled work runs as timers inside long-lived processes, which restart with every deploy.

| Project / service | Kind | Schedule | What it does |
| --- | --- | --- | --- |
| Panoramax / `pano` | `crontab` in `zerops.yml` | `17 * * * *`, one container | `panoramax_backend db refresh`: rebuilds the low-zoom map grid, so an approved photo shows on the map below zoom 15 |
| Panoramax / `pano` | long-running process | continuous | the picture worker makes the sizes and reads metadata of each upload |
| AmpereArchive / `collector` | in-process timer | every 60 s | status poll (conditional GET), then closes any finished UTC hour into Parquet and rewrites the manifest |
| AmpereArchive / `collector` | in-process timer | every hour | static poll |
| AmpereArchive / `collector` | in-process timer | every 5 min | flushes the current hour to R2 (crash recovery) |
| AmpereArchive / `collector` | on the first read of each UTC day | daily | full snapshot row per socket |
| ohmigo-mcp / `mcp` | in-process timer | every `DATASET_CHECK_HOURS` (1 h) | asks for `chargers.json` with its ETag; swaps it in when changed |
| ohmigo-mcp / `mcp` | on demand, with TTL (+ 0–20 s boot warmup) | `LIVE_TTL_SECONDS` (~5 min); usage shards 1 h | live status and per-site usage, refreshed when a request needs them |
| ohmigo-mcp, CEME / `api` | once, 1 min after boot | each deploy | IndexNow submission of the sitemap |
| CEME / `api` | on demand, under a DB lock | when an OMIE read finds data stale | OMIE refresh. No cron, by design |
| CEME, Panoramax / `db` | Zerops automatic backups | set in the console, not in the repos | Postgres backup |

### Cloudflare

| Resource | Schedule | What it does |
| --- | --- | --- |
| Worker `olhaoposto` cron trigger | `0 */6 * * *` | In order, sharing one subrequest budget: retries photo hides that failed halfway and follows Panoramax auto-hide reports (`takedown.ts`); a batch of pseudonym credit rewrites (`credit.ts`); what the merges of stations under construction left (`construction.ts`); relocates published photos whose gallery changed, only when `relocate_pending` is set (`relocate.ts`); syncs Panoramax tags after photo moves (`move.ts`); drains queued CDN cache purges (`publish.ts`); purges soft-deleted comments (`comments.ts`) and check-ins (`feedback.ts`); sweeps private staging copies of rejected photos left behind by R2 failures (`photos.ts`); purges expired OAuth grants from KV (`oauth.ts`) |
| Worker `olhaoposto` cron trigger | `30 * * * *`, right after the import (`:23`) | Runs `refreshSites` and `refreshExports`: reads a cheap fingerprint from D1 (last import, station and manual-station edits, published-photo counter, published or lost main photos, hidden photos) and rebuilds the map's sites file (with homepage stats in R2 `customMetadata`) and the trip game's list in R2 `pictures` only when it changed or is missing, plus once a day (`sites.ts`); rebuilds pre-computed `/api/v1/photos.json` on generation change and daily `/sitemap.xml` in R2 `pictures-staging` (`exports.ts`) |
| Worker `gh-dispatch` cron trigger | `0,7,15,22,23,30,37,45,49,52 * * * *` | Starts with `workflow_dispatch`: `osm-watch.yml` (every 15 min), `hourly.yml` (`:07`), `healthz.yml` (`:07`, `:22`, `:37`, `:52`), olh'o'posto `import-stations.yml` (`:23`), the `refresh.yml` data runs (`:49` at 02, 08, 14 and 20) and its weekly report (Monday `06:00`). The table is in nap-dashboard `workers/dispatch/src/targets.js` |
| Cache rules (`pictures`, `maptiles`, `panoramax`) | time-based, not cron | 30-day edge TTL on the static buckets; freshness comes from purges and from `current.json`, which is never cached |

R2 lifecycle and retention: `ampere-archive` expires `raw/` after 7 days and has Bucket Lock on `v1/country=`. `pictures-staging` has no lifecycle rule yet while the Worker still reads staging copies of published photos (main-photo choice, construction merge, thumbnails).

### How the clocks line up

- **The day's data arrives four times, OSM edits sooner.** `refresh.yml` data runs start four times a day, and `osm-watch.yml` asks for an extra OSM build when the PT OSM changes. Each data run uploads `chargers.json` to R2 and dispatches `pages.yml`. The olh'o'posto import (`:23`) and ohmigo's hourly check pick up the new model within the next hour.
- **Every hour**, in order: `:07` nap `hourly.yml`, `:17` Panoramax `db refresh`, `:23` olh'o'posto import, `:30` the olh'o'posto Worker's hourly cron (`refreshSites`/`refreshExports`), which puts what the import changed on the map and in the game's list. `hourly.yml` writes straight to R2 and does not touch Pages; each of its two products goes out on its own, so a fresh `changes.json` doesn't mean fresh shards. A gate job skips a run when both are recent enough.
- **Every Monday**: `04:13` Voltaria link check, `05:17` ocarroeletrico.com rebuild and `_OCE` sentinel, `05:37` renovaveis.net rebuild, `06:00` nap weekly report, `06:41` ocarroeletrico.com link check, `06:53` renovaveis.net link check, `07:00` offers scrape.
- **Shared writers are few and known.** D1 has two scheduled writers, the hourly import and the Worker's 6-hour cron, and both run station merges through the same `src/merge.ts`. Users write it too, through the Worker. Panoramax's Postgres has three writers: the API, the picture worker and the hourly `db refresh`, which rewrites the low-zoom grid table. nap's Pages site has one writer, `pages.yml`, whose `pages` concurrency group queues deploys instead of cancelling them.
- **The collector is the only clock that never stops.** A missed minute is a gap in the history, which `polls` records. Every other job catches up on its next run.

## 6. Ownership rules that keep this working

These are already followed in the code. Breaking one is how the projects drifted before.

- Energy-price math lives only in **CEME-v2**.
- What is true about a charger (power, fees, regime, position, OSM overrides) lives only in **nap-dashboard** (`ohmigo_dataset.py`, `osm_tags.py`, `opc_tariffs.py`, `price_kinds.py`).
- Status history lives only in **AmpereArchive**.
- Rule and incentive text and vehicle specifications (`knowledge/vehicles/`) live only in **Voltaria**; the site and ohmigo never edit it.
- Photo data is written only by **olh'o'posto**.
- Which places and questions the trip game has, their names and texts, are decided only in **olh'o'posto** (`worker/src/missions.ts`); every client shows its list as it is.
- ohmigo is stateless: no database, no user data.

A format change is decided and written in the producer first, with a `SCHEMA` bump when it is incompatible, and the consumers follow. Release in the other order when readers refuse a version they don't know, as with `/api/v1/missions`: first the readers that take both, then the producer.
