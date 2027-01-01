# Cloudflare: zone-wide rules

`ocarroeletrico.com` is one Cloudflare zone on the **Free plan**, shared by several projects. A change here can break a service you aren't working on, so read this before touching zone settings, DNS, WAF, cache or redirect rules, whichever repo you're in.

This file says what each rule is for and who depends on it. The dashboard owns the numbers and values. Update this file in the same change as a rule. How a Zerops service sits behind the zone: [zerops-exposure.md](zerops-exposure.md).

## TLS and HTTPS

- SSL mode **Full (strict)**, **IPv6** on and **Always Use HTTPS** on: Zerops origins need the first two.
- **Minimum TLS** for the zone is **1.3**. Clients that only speak 1.2 can't connect to any proxied host: old phones and browsers, and programs built on macOS's Secure Transport or on Windows 10's Schannel. Codex's own MCP client is one of them (ChatGPT, Claude, Grok, Mistral and Cursor speak 1.3). It doesn't cover the hosts on GitHub Pages, which aren't proxied: GitHub decides there, and still accepts 1.2.
- The **R2 custom domains** (`pictures.*`, `maptiles.*`, `proximacentauri.*` and AmpereArchive's host) require **TLS 1.3** too, in a setting of their own, per custom domain. `proximacentauri.*` is the only public source of Postos PT's `chargers.json`, 24 h changes and usage shards (other parts of the network data are also in `postos.*`'s own JSON, [below](#public-data-files-open-on-purpose)), so the nap site, ohmigo and the olh'o'posto import all depend on it.
- Cloudflare adds **HSTS** with `includeSubDomains` and preload, so every subdomain is committed to HTTPS.
- Two Configuration Rules: Hotlink Protection off on five hosts, and Browser Integrity Check off on the public data and APIs (both below). They share one ruleset: add or edit a single rule, never write the whole ruleset. If a Zerops certificate stops being issued because of the HTTPS redirect, the fix is a redirect rule, not another Configuration Rule ([zerops-exposure.md](zerops-exposure.md)).

The other zones have their own settings and aren't covered here: CEME's OMIE statistics domain, and `renovaveis.net`. `renovaveis.net` has the same SSL mode, IPv6, HTTPS redirect and minimum TLS as above, for `ohmigo.renovaveis.net`, its only proxied host.

## Page features

**Hotlink Protection is on** for the zone: a request for a `.gif`, `.ico`, `.jpg`, `.jpeg` or `.png` whose `Referer` is a site outside the zone gets `403` on a proxied host (`maptiles.*`, for one). Other images (WebP, SVG) and paths under a `hotlink-ok` folder are not covered. No `Referer`, or one from the zone, gets the image. `postos.*` is on GitHub Pages, not proxied, so it is not covered.

**Except `pictures.*`, `panoramax.*`, `ohmigo.*`, `olhaoposto.*` and `ceme.*`**, through a Configuration Rule that turns it off for those hosts. olh'o'posto's static links and Panoramax thumbnails are meant for any app or map: the nap site, ohmigo (an assistant shows them on its own domain), the federated Panoramax viewer (`api.panoramax.xyz`) and other sites' web maps load them in a browser. The other three are there for their icons: assistants, search results and in-app browsers load them from their own domain (ohmigo gives assistants `icon-512.png` as its icon). Without the rule they all get `403`. Check: `curl -e https://claude.ai/` answers `200` on a static link on `pictures.*`, a Panoramax thumbnail, `ohmigo.*/icon-512.png`, `olhaoposto.*/icon-192.png` and `ceme.*/favicon.ico`, and `403` on `maptiles.*/sprites/v4/light@2x.png`, which isn't in the rule.

**Browser Integrity Check is on** for the zone: it answers `403` to clients whose headers look like a bad bot's, and the default User-Agent of Python's `urllib` (`Python-urllib/3.x`) is one of them.

**Except on the public data and APIs**, through a second Configuration Rule that turns it off there, since scripts are welcome on them:

- every path of `proximacentauri.*`, `pictures.*`, `maptiles.*`, `panoramax.*` and AmpereArchive's host;
- `ohmigo.*`: `/mcp`, `/api/v1/*` (must be added to this rule before live Android pricing traffic) and every path starting with `/dados`;
- `olhaoposto.*`: `/mcp` and `/api/*`.

It stays on everywhere else, CEME's `/v1/` included. A new public API or data path needs adding to the rule. The WAF custom rules and the rate limiting rule still apply on these paths. Check: `curl -A "Python-urllib/3.13"` answers `200` on `proximacentauri.*/changes.json` and `ohmigo.*/dados.json`, and `403` on `ohmigo.*/`.

*Email Address Obfuscation*, *Rocket Loader* and Bot Fight Mode are off. A feature that injects scripts into pages can be blocked by a service's Content Security Policy: check the pages of every proxied service before turning one on.

**AI Crawler and Agent access policies** (*Security → Settings*, *Bot traffic*) apply to every proxied host, `/mcp` and `/dados*` included. Keep *Search* and *Agent* on *Allow*: *Agent* covers the assistants that open a page or a file because someone asked (`ChatGPT-User`, `Claude-User`). Only *Training* can be blocked, and it also catches crawlers that do both training and search, so check first that no search engine you want is among them.

**`robots.txt` never disallows a path that assistants or our own pages call**, such as `/mcp` or CEME's `/v1/`. Assistants call `/mcp` as `Claude-User` or `ChatGPT-User`, so AI Crawl Control lists each call as a violation, and its *Enforce robots.txt* could turn the rule into a block. A search engine that can't call the API a page uses sees the page without its data. To keep something out of search results, send `X-Robots-Tag: noindex` instead.

## Rate limiting: the only rule

The Free plan allows **one** rate limiting rule, and it's taken: a flood guard for ohmigo's MCP server.

- It matches the path **`/mcp` on every host of the zone**, any method, so it also covers any other `/mcp` behind the proxy (olh'o'posto's).
- It blocks for a short while an IP that floods it, counted per Cloudflare data centre.
- It's a flood guard, not a quota. It's set high on purpose: a whole assistant platform arrives from few addresses. Don't lower it.
- A deploy doesn't change it.

Anything else that needs a limit does it in its own code (for a Worker, the rate limiting binding; for ohmigo `/api/v1/*`, the per-IP and per-`sid` rate limiters in `ohmigo-mcp` `src/api.js`).

## WAF custom rules

| Protects | What it does | If it's lost | Owner's setup and checks |
| --- | --- | --- | --- |
| AmpereArchive's public host | Blocks every path outside the one public prefix. An R2 custom domain exposes the whole bucket | Private state and raw data become public | `Docs/deploy.md` in AmpereArchive (private repo) |
| Panoramax reports (`panoramax.*`) | Blocks `POST` on the reports API unless the request carries the header the olh'o'posto Worker sends | Anyone can hide any photo with a script | [OlhaOPosto `Docs/cloudflare.md`](https://github.com/CarregaErvilhas/OlhaOPosto/blob/main/Docs/cloudflare.md), *Pedidos de remoção* |

After any change to the zone, run the owner's checks.

DDoS protection is in front of everything proxied.

## Public data files: open on purpose

`proximacentauri.*`, AmpereArchive's public prefix and ohmigo's `/dados*` answer any client: no key, no User-Agent rule, CORS open to any origin. For `proximacentauri.*`, [Postos PT's consumer guide](https://github.com/CarregaErvilhas/nap-dashboard/blob/main/docs/data-consumers.md) promises it and shows how with `curl`. Personal, academic and non-profit use is free, as is a CPO's use of the Operators page and its data; commercial use and heavy use (even non-commercial) need [a licence](https://ocarroeletrico.com/en/licensing/), and nothing in a request tells them apart.

Before adding a rule on these hosts:

- **Don't narrow the CORS of the `proximacentauri` bucket.** Cloudflare normally caches one copy per `Origin`, but on this host every `Origin` shares the same copy, so `postos.*` can get the copy that ohmigo or the olh'o'posto import fetched without one. With a list of origins in the bucket, that copy can arrive without the header, or with another site's, and the browser refuses it. CORS doesn't stop a script anyway. Check: ask for the same file with four or five made-up `Origin` values in a row; after the first ones, each new `Origin` gets a `HIT`. One pair isn't enough: a cold cache can answer `MISS` twice.
- **Don't block default User-Agents** (`curl`, `node`, `Python-urllib`). The guide's examples, a local ohmigo and its evals arrive with them, and a scraper only has to change the header. Browser Integrity Check blocks the last one, so a Configuration Rule turns it off here (above).
- **Don't challenge hosting networks.** Our GitHub Actions jobs come from them, and so can an assistant opening a file for someone. Neither can solve a challenge.
- **The network data is also served outside this zone**, in the site's own JSON (`postos.*/data/`, GitHub Pages), though the usage shards and 24 h changes aren't. No rule here covers that copy.

To limit how much one client takes, count its requests in a Worker, as with any other limit (above).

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

`download.ocarroeletrico.com/cabosolto.apk` is one too: a proxied host with no origin (`AAAA` `100::`), whose rule sends the newest Cabo Solto APK's download on to CaboSolto's latest GitHub release. **Don't remove the rule or change its path:** the install page uses it, and so do the updates of every installed app from 0.8.1 on. Any other path on the host fails, having no origin. Check: `curl -sIL` on the address ends in `200` with type `application/vnd.android.package-archive`.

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
