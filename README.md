# Architecture of the O Carro Elétrico group

Thirteen repositories: ten product and service repositories plus three shared ones (**Brand**, **Architecture** and **.github**), grouped by `_OCE` as git submodules. The Android repository is not yet a submodule of `_OCE`. This repo is the one place that describes how they fit together. Each project documents only its own part and links here.

| File | What it answers |
| --- | --- |
| [Docs/data-dependencies.md](Docs/data-dependencies.md) | Which project reads which data from which, how often, what guards each hand-off, and every cron and timer on Actions, Zerops and Cloudflare |
| [Docs/infrastructure.md](Docs/infrastructure.md) | What runs on GitHub, Zerops and Cloudflare, how it is deployed, where secrets live, what is backed up, and shared CI / supply-chain trust boundaries |
| [Docs/zerops-exposure.md](Docs/zerops-exposure.md) | How a Zerops service is put behind Cloudflare: non-root process, readiness, Access Policy |
| [Docs/cloudflare-zone.md](Docs/cloudflare-zone.md) | The zone-wide Cloudflare rules, what each is for and who depends on it |
| [Docs/hubs.md](Docs/hubs.md) | How charging sites are grouped into station areas |

## The thirteen repositories in one line each

| Repository | What it is | Runs on |
| --- | --- | --- |
| **AmpereArchive** (private) | Collector that archives every change in the NAP feeds; also publishes the current status | Zerops + R2 |
| **nap-dashboard** | Pipeline that builds the **network model** (`chargers.json`) and the public Postos PT dashboard (`postos.*`) | GitHub Actions + Pages |
| **CEME** (`CEME-v2`) | Energy-price simulator and API (CEME tariff, TAR, OMIE, taxes) | Zerops (Node + Postgres) |
| **ohmigo-mcp** | MCP server that prices a charging session at any public charger, for AI assistants | Zerops |
| **OlhaOPosto** (olh'o'posto) | Community photos of chargers, with static links by official id; own Panoramax instance | Cloudflare Worker + D1 + KV + R2, Zerops (Panoramax) |
| **voltaria** (`Voltaria`) | Agent Skills about EV rules in Portugal, the single source of that text | GitHub (submodule + releases), Pages |
| **OCarroEletrico** | `ocarroeletrico.com`: Voltaria rewritten for drivers | GitHub Pages + Actions |
| **Renovaveis** (Renováveis) | `renovaveis.net`: the Voltaria skills about renewable energy, rewritten for people | GitHub Pages + Actions |
| **CaboSolto** (*Caça aos Postos*) | `cabosolto.ocarroeletrico.com`: standalone trip-game site and shared `volta.js` engine (pinned as `cabosolto/` by MCP servers), and the current Android app, which also sends photos and answers to olh'o'posto; its trip radar and Android Auto are moving to **Android** | GitHub Pages + Actions (`vX.Y.Z` tags + Dependabot); app as GitHub releases (`android-vX.Y.Z`) |
| **Android** | Multi-app Android monorepo: shared plain-Kotlin engine (`core/*`), Material 3 Adaptive `ui-kit`, and the apps **O Carro Elétrico** (driver mega app, Modo Simples and Modo Completo), **Renováveis** (energy at home) and the Cabo Solto migration skeleton. Prices come from ohmigo `/api/v1/quote` and CEME `/v1/*`; guides come from a Voltaria bundle built into the APK | GitHub Actions (`android.yml`, `dco.yml`); direct APK (unsigned release builds in CI until the signing keys exist) |
| **Brand** (shared) | Brand guides (`VOZ`, `MASCOTES`, `NOMES`, `DESIGN`) and shared kit (`group.json`, mascots, `install.js`, Nunito) consumed as a pinned `brand/` submodule | GitHub (`vX.Y.Z` tags + Dependabot) |
| **Architecture** (shared) | Cross-project data dependencies, infrastructure overview, Zerops/Cloudflare runbooks and hubs spec (this repo) | GitHub |
| **.github** (shared) | Shared CI: the DCO, CLA and IndexNow workflows the other repos call by SHA | GitHub Actions (`vX.Y.Z` tags + Dependabot) |

`_OCE` is the umbrella repository that tracks the group's repositories' `main` branches as git submodules; Android is added to it once the repository is wired in. `.github` is in its `shared-ci/` folder, because `_OCE` has a `.github` of its own.

## How to keep this repo true

- Read [AGENTS.md](AGENTS.md) before editing.
- Diagrams are Mermaid in Markdown, so they render on GitHub and diff as text.
- No IDs, IPs, cloud account/org names, personal emails, people's names or change dates. Placeholders and "where to look it up" instead.
- No numbers copied from code (limits, counts, prices). Name the file that owns them.
- When a change adds, removes or re-routes a published artifact, a host, a Zerops service, a Cloudflare resource or a workflow schedule, update the matching file here in the same change.
