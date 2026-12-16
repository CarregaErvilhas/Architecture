# Cloudflare: zone-wide rules

`ocarroeletrico.com` is one Cloudflare zone on the **Free plan**, shared by several projects. A change here can break a service you aren't working on, so read this before touching zone settings, DNS, WAF, cache or redirect rules, whichever repo you're in.

This file says what each rule is for and who depends on it. The dashboard owns the numbers and values. Update this file in the same change as a rule. How a Zerops service sits behind the zone: [zerops-exposure.md](zerops-exposure.md).

## TLS and HTTPS

- SSL mode **Full (strict)**, **IPv6** on and **Always Use HTTPS** on: Zerops origins need the first two.
- **Minimum TLS** for the zone is 1.2, with 1.3 on.
- The **R2 custom domains** (`pictures.*`, `maptiles.*`, `proximacentauri.*` and AmpereArchive's host) require **TLS 1.3**. Older clients can't connect to them. The setting is per custom domain, not the zone's. `proximacentauri.*` is the only public copy of nap-dashboard's network model, 24 h changes and usage shards, so the nap site, ohmigo and the olh'o'posto import all depend on it.
- Cloudflare adds **HSTS** with `includeSubDomains` and preload, so every subdomain is committed to HTTPS.
- One Configuration Rule: Hotlink Protection off on `pictures.*` and `panoramax.*` (below). If a Zerops certificate stops being issued because of the HTTPS redirect, the fix is a redirect rule, not a second Configuration Rule ([zerops-exposure.md](zerops-exposure.md)).

The second zone (CEME's OMIE statistics domain) has its own settings and isn't covered here.

## Page features

**Hotlink Protection is on** for the zone: a request for a `.gif`, `.ico`, `.jpg`, `.jpeg` or `.png` whose `Referer` is a site outside the zone gets `403` on a proxied host (`olhaoposto.*`, for one). Other images (WebP, SVG) and paths under a `hotlink-ok` folder are not covered. No `Referer`, or one from the zone, gets the image. `postos.*` is on GitHub Pages, not proxied, so it is not covered.

**Except `pictures.*` and `panoramax.*`**, through a Configuration Rule that turns it off for those two hosts. olh'o'posto's static links and Panoramax thumbnails are meant for any app or map: the nap site, ohmigo (an assistant shows them on its own domain), the federated Panoramax viewer (`api.panoramax.xyz`) and other sites' web maps load them in a browser. Without the rule they get `403` there. Check: `curl -e https://example.com/` on a static link answers `200`, on `olhaoposto.*/icon-192.png` `403`.

*Email Address Obfuscation*, *Rocket Loader* and Bot Fight Mode are off. A feature that injects scripts into pages can be blocked by a service's Content Security Policy: check the pages of every proxied service before turning one on.

## Rate limiting: the only rule

The Free plan allows **one** rate limiting rule, and it's taken: a flood guard for ohmigo's MCP server.

- It matches the path **`/mcp` on every host of the zone**, any method, so it also covers any other `/mcp` behind the proxy (olh'o'posto's).
- It blocks for a short while an IP that floods it, counted per Cloudflare data center.
- It's a flood guard, not a quota. It's set high on purpose: a whole assistant platform arrives from few addresses. Don't lower it.
- A deploy doesn't change it.

Anything else that needs a limit does it in its own code (for a Worker, the rate limiting binding).

## WAF custom rules

| Protects | What it does | If it's lost | Owner's setup and checks |
| --- | --- | --- | --- |
| AmpereArchive's public host | Blocks every path outside the one public prefix. An R2 custom domain exposes the whole bucket | Private state and raw data become public | `Docs/deploy.md` in AmpereArchive (private repo) |
| Panoramax reports (`panoramax.*`) | Blocks `POST` on the reports API unless the request carries the header the olh'o'posto Worker sends | Anyone can hide any photo with a script | [OlhaOPosto `Docs/cloudflare.md`](https://github.com/CarregaErvilhas/OlhaOPosto/blob/main/Docs/cloudflare.md), *Pedidos de remoção* |
| Data endpoints (`proximacentauri.*`, AmpereArchive's public host, `ohmigo.*/dados*`) *(planned — do not enable until activation checklist below is complete)* | Blocks automation/CLI User-Agents and challenges datacenter ASNs lacking `Sec-Fetch-Site: same-site`, except internal jobs carrying `X-OCE-Internal` | Commercial scrapers pull full datasets and history dumps directly | This document (*Data protection: CORS, WAF and AI Bots*) |

After any change to the zone, run the owner's checks.

DDoS protection is in front of everything proxied.

## Data protection: CORS, WAF and AI Bots *(planned activation)*

Public data endpoints (`proximacentauri.ocarroeletrico.com`, AmpereArchive's public host, and `ohmigo.ocarroeletrico.com/dados*`) remain free and unauthenticated for drivers and community browsers, while blocking automated commercial scraping. None of the blocking rules below are live until the activation checklist at the end of this section is complete.

### 1. R2 CORS on `proximacentauri.ocarroeletrico.com`

Restrict the `proximacentauri` R2 bucket CORS policy from `*` to first-party origins only (`GET`, `HEAD`):

- Allowed origins: `https://ocarroeletrico.com` and `https://*.ocarroeletrico.com`
- Allowed methods: `GET`, `HEAD`
- Allowed headers: `Accept-Encoding`, `If-None-Match`

Browser consumers (`postos.ocarroeletrico.com`) send `Origin: https://postos.ocarroeletrico.com` and continue working; third-party web apps can no longer read the bucket cross-origin.

### 2. WAF Custom Rule for data endpoints

**Targets:** `proximacentauri.ocarroeletrico.com`, `<ampere-archive-host>` (AmpereArchive's public host), and `ohmigo.ocarroeletrico.com` paths matching `/dados*`.

**Internal bypass (`X-OCE-Internal`):** internal clients send `X-OCE-Internal: <oce-internal-secret>` when the `OCE_INTERNAL_SECRET` environment variable is set (strictly scoped to HTTPS requests to our own internal hosts, never to third-party domains):

- `nap-dashboard` GitHub Actions (`healthz.yml`, `hourly.yml`, `refresh.yml`)
- `OlhaOPosto` GitHub Actions (`import-stations.yml`)
- `ohmigo` Zerops container (`src/data.js`, `src/live.js`, `src/usage.js`)

**Rule A — Block automation/CLI User-Agents** (Action: *Block*):

```text
(
  http.host in {"proximacentauri.ocarroeletrico.com" "<ampere-archive-host>"}
  or (http.host eq "ohmigo.ocarroeletrico.com" and starts_with(http.request.uri.path, "/dados"))
)
and not (any(http.request.headers["x-oce-internal"][*] eq "<oce-internal-secret>"))
and (
  lower(http.user_agent) contains "curl"
  or lower(http.user_agent) contains "python-requests"
  or lower(http.user_agent) contains "python-urllib"
  or lower(http.user_agent) contains "httpx"
  or lower(http.user_agent) contains "aiohttp"
  or lower(http.user_agent) contains "node"
  or lower(http.user_agent) contains "undici"
  or lower(http.user_agent) contains "axios"
  or lower(http.user_agent) contains "go-http-client"
  or lower(http.user_agent) contains "scrapy"
  or lower(http.user_agent) contains "wget"
  or lower(http.user_agent) contains "httpie"
  or lower(http.user_agent) contains "libwww-perl"
  or http.user_agent eq ""
)
```

**Rule B — Challenge datacenter ASNs without `Sec-Fetch-Site: same-site`** (Action: *Managed Challenge*):

```text
(
  http.host in {"proximacentauri.ocarroeletrico.com" "<ampere-archive-host>"}
  or (http.host eq "ohmigo.ocarroeletrico.com" and starts_with(http.request.uri.path, "/dados"))
)
and not (any(http.request.headers["x-oce-internal"][*] eq "<oce-internal-secret>"))
and not (any(http.request.headers["sec-fetch-site"][*] eq "same-site"))
and (ip.geoip.asnum in {<datacenter-asns>})
```

Maintain `<datacenter-asns>` in the Cloudflare dashboard (major cloud/hosting ASNs); never commit real secret values or live rule IDs here.

### 3. AI Scrapers & Crawlers

In *Security → Bots* for the zone:

- Enable **Block AI Scrapers and Crawlers** to stop bulk training and scraping crawlers.
- Keep interactive assistant user-agents (`ChatGPT-User`, `Claude-User`) allowed so user-initiated lookups and `/mcp` remain unaffected.

### 4. Safe activation order

Follow this exact sequence so production pipelines keep running with zero downtime:

1. **Merge client PRs:** merge the `X-OCE-Internal` changes in `nap-dashboard`, `OlhaOPosto`, and `ohmigo-mcp` (safe no-op while `OCE_INTERNAL_SECRET` is unset).
2. **Configure `OCE_INTERNAL_SECRET`:** generate a high-entropy shared secret and set `OCE_INTERNAL_SECRET` in:
   - GitHub Actions repository secrets for `nap-dashboard` and `OlhaOPosto`;
   - Zerops runtime environment variables for `ohmigo`, then restart/redeploy `ohmigo`.
3. **Verify internal pipelines before blocking:**
   - Run `nap-dashboard` `healthz.yml`, `hourly.yml`, and `refresh.yml` and confirm all checks pass;
   - Verify `ohmigo` `/healthz` reports `status: "ok"` after a dataset and live-archive refresh;
   - Run `OlhaOPosto` `import-stations.yml` and confirm it succeeds.
4. **Activate Cloudflare protections:**
   - Restrict `proximacentauri` R2 bucket CORS to `https://ocarroeletrico.com` and `https://*.ocarroeletrico.com`, then verify `postos.ocarroeletrico.com` in a browser and re-run `hourly.yml` / `refresh.yml` CDN checks;
   - Enable WAF Custom Rules A and B in *Security → WAF* and immediately re-verify `healthz.yml`, `ohmigo` refresh, and `import-stations.yml`;
   - Enable **Block AI Scrapers and Crawlers** and verify `/mcp` and interactive assistant agents (`ChatGPT-User`, `Claude-User`) still work.

## Cache rules

| Host and paths | What it does | Why |
| --- | --- | --- |
| `ohmigo.*`, `/dados` and its JSON files | Cached, TTLs from the origin's `Cache-Control` | Cloudflare doesn't cache HTML or JSON without a rule |
| `pictures.*` | Long edge TTL, 4xx and 5xx not cached, query string out of the key | The olh'o'posto Worker purges on change |
| `panoramax.*`, picture files (`/api/pictures/….jpg`) | Origin TTLs, 4xx never stored | A hidden photo answers 404 until approved |
| `panoramax.*`, everything else | Never cached | Panoramax marks API, tiles and pages as `public` |
| `maptiles.*`, except `current.json` | Long edge TTL, shorter browser TTL, 4xx not cached, query string out of the key | Files never change in place; `current.json` is the pointer |
| `proximacentauri.*` | Edge and browser TTLs from the origin's `Cache-Control`, 4xx and 5xx never cached, query string out of the key | Files are overwritten in place with short TTLs and no purge; a query string can't force reads from R2 |

The rules share one entry point ruleset: writing the whole ruleset replaces every rule. Add or edit a single rule instead, and check the others afterwards.

## Redirect rules

Single redirects send a few old or convenience subdomains (OMIE data, operator list, simulators, the old CEME name) elsewhere. Their targets are in the dashboard.

## Proxy limits

The proxy caps the size of a request body according to the plan, below Zerops' own cap. Check Cloudflare's current Free limit before accepting large uploads through a proxied host.

## Which CLI manages what

| What | Tool |
| --- | --- |
| Zone and account resources: R2, custom domains, DNS, Cache Rules, purges | `cf` |
| A Worker, its D1 database and its secrets | `wrangler`, through the owning repo's npm scripts. Don't run `cf dev`, `cf deploy` or `cf migrate` on such a project ([why](https://github.com/CarregaErvilhas/OlhaOPosto/blob/main/Docs/cloudflare.md)) |
| WAF custom rules and the rate limiting rule | Dashboard: *Security → WAF* |
| Zerops services | `zcli` and the console ([zerops-exposure.md](zerops-exposure.md)) |

In `cf`, commands that delete or replace need `--force` without an interactive terminal.

## Check what's live

Look at the dashboard, or read the zone's rulesets through the API with a read-only token. WAF expressions can contain a secret header value: don't paste them into an issue, a log or a chat.
