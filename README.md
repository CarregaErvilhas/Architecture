# Architecture of the O Carro Elétrico group

Seven projects that started separately and now depend on each other. This repo is the one place that describes how they fit together. Each project documents only its own part and links here.

| File | What it answers |
| --- | --- |
| [Docs/data-dependencies.md](Docs/data-dependencies.md) | Which project reads which data from which, how often, what guards each hand-off, and every cron and timer on Actions, Zerops and Cloudflare |
| [Docs/infrastructure.md](Docs/infrastructure.md) | What runs on GitHub, Zerops and Cloudflare, how it is deployed, where secrets live, what is backed up |
| [Docs/zerops-exposure.md](Docs/zerops-exposure.md) | How a Zerops service is put behind Cloudflare: non-root process, readiness, Access Policy |
| [Docs/cloudflare-zone.md](Docs/cloudflare-zone.md) | The zone-wide Cloudflare rules, what each is for and who depends on it |
| [Docs/hubs.md](Docs/hubs.md) | How charging sites are grouped into station areas and hubs (proposed) |

## The seven projects in one line each

| Project | What it is | Runs on |
| --- | --- | --- |
| **AmpereArchive** (private) | Collector that archives every change in the NAP feeds; also publishes the current status | Zerops + R2 |
| **nap-dashboard** | Pipeline that builds the **network model** (`chargers.json`) and the public NAP dashboard | GitHub Actions + Pages |
| **CEME-v2** | Energy-price simulator and API (CEME tariff, TAR, OMIE, taxes) | Zerops (Node + Postgres) |
| **ohmigo-mcp** | MCP server that prices a charging session at any public charger, for AI assistants | Zerops |
| **OlhaOPosto** (olh'o'posto) | Community photos of chargers, with static links by official id; own Panoramax instance | Cloudflare Worker + D1 + R2, Zerops (Panoramax) |
| **Voltaria** | Agent Skills about EV rules in Portugal, the single source of that text | GitHub (submodule + releases), Pages |
| **OCarroEletrico** | ocarroeletrico.com: Voltaria rewritten for drivers | GitHub Pages |

## How to keep this repo true

- Diagrams are Mermaid in Markdown, so they render on GitHub and diff as text.
- No IDs, IPs, account names or people's names. Placeholders and "where to look it up" instead.
- No numbers copied from code (limits, counts, prices). Name the file that owns them.
- When a change adds, removes or re-routes a published artifact, a host, a Zerops service, a Cloudflare resource or a workflow schedule, update the matching file here in the same change.
