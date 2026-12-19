# Station areas: grouping charging sites

This is the group's one copy of how charging sites are grouped into station areas. Each repo documents only its own part and links here. The file keeps its old name, `hubs.md`, so links to it keep working.

**Status: built.** Each repo documents its part: nap-dashboard the model ([`docs/network-model.md`](https://github.com/CarregaErvilhas/nap-dashboard/blob/main/docs/network-model.md#stationareas)) and the site ([`docs/site.md`](https://github.com/CarregaErvilhas/nap-dashboard/blob/main/docs/site.md)), OlhaOPosto the import, photos and pages ([`Docs/arquitetura.md`](https://github.com/CarregaErvilhas/OlhaOPosto/blob/main/Docs/arquitetura.md#locais)). Change this file in the same change as a rule below.

## Why

No operator publishes a place, only its own sites, and one operator often splits one place into many NAP sites. For example, the 15 Helexia sites at Auchan Cascais have one socket each. A search returns one result per site.

OpenStreetMap mappers draw an area around each group of chargers. Grouping sites by that area turns "one place, many results" into one result.

## Three levels

| Level (pt) | What it is | Where it comes from | Id |
| --- | --- | --- | --- |
| **Station area** (estação) | The `amenity=charging_station` area that OpenStreetMap mappers draw around a group of chargers, almost always one operator's | OpenStreetMap | `EST-` + element, `EST-w1355046979` |
| **Site** (posto) | One NAP site: one charger, mapped in OpenStreetMap as a `man_made=charge_point` whose `ref` is the NAP code | NAP | NAP code |
| **Socket** (tomada) | One EVSE | NAP | EVSE code |

A **location** (local) is a site's station area. A site in no station area stands alone.

## No hubs

There used to be a level above: the **hub** (`HUB-w…`, `HUB-r…`), an OpenStreetMap place such as a shopping centre that held two or more station areas or loose sites. It was meant for several operators at one place. It was dropped, because most hubs did not do that:

- most came from retail areas and car parks with no name, so they showed as "kind, address";
- most held the smallest possible group, two loose sites or one station area and one site;
- many held a single operator.

What a hub did well, naming the place, the station area keeps: a station area inside a named place can take its name (see the naming rules below), so a search for a shopping centre still finds each of its station areas.

The model no longer publishes `hubs` nor a per-site `hub` (its `schema` 2). OlhaOPosto keeps the hubs it had as dissolved locations (see [When a location changes](#when-a-location-changes)).

## Who does what

| Repo | Role |
| --- | --- |
| nap-dashboard | The only place that decides station areas. It builds them from OpenStreetMap into the network model (`stationAreas`, and `stationArea` on each site) and shows them on its site: one card and one map marker per location, the location's detail (operators, occupancy of all its sockets, nearby) and a share page `/local-<id>.html`. It lists the OpenStreetMap disagreements it finds. |
| OlhaOPosto | Imports the station areas from the model. It holds the location photos (the "Local" category), the static links `pictures.ocarroeletrico.com/EST-….jpg`, and the location page, API and MCP. It keeps a dissolved location, the old hubs included. |
| ohmigo-mcp | Reads the station areas from the model: it finds a location by name and compares operators at one. |
| AmpereArchive | Nothing. The archive stays per `SITE/POINT`; a reader adds up the sites of a location. |

The model format, the pipeline and the screens are in each repo, not here.

## Station areas

**Source:** the `amenity=charging_station` ways in the PT OSM file: nap-dashboard's own copy, kept by `osm-watch.yml`, or as a fallback `Todos.json`, the Overpass dump behind the community map "Postos de Carregamento v2.1". The file includes the ways' nodes, so each area's outline is known.

**Members.** These are the two methods the community suggested, used together:

1. **By `ref`.** The area lists its sites' NAP codes: `ref=ABC-00001;ABC-00002`, with a `name` like `ABC-00001/2`. Each site's `man_made=charge_point` node carries one of those codes.
2. **By geometry.** Every `man_made=charge_point` node inside the area's outline is a member, including `disused:` and `construction:` ones. This catches what has no NAP code:
   - Tesla bays: the area's `ref` is the NAP's long site id, and the bays carry numbers like `5C`;
   - chargers not yet published in the NAP, such as some Continente ones.

The outline test is a point-in-polygon in the standard library, as `osm_places.py` already does: no new dependency.

**Disagreements.** A code in the area's `ref` list may have no node inside the area, or a node inside may carry a code missing from the list. The pipeline lists these for the OpenStreetMap community (typos, overlapping areas) and never corrects them itself. Tesla bay numbers are not disagreements.

**Rules:**

- **It groups only with two or more NAP sites.** An area around a single site is just that site's element.
- **A site in two areas** (overlapping areas) stays in the one that has it in its `ref`, else the smaller one; when both list it, the smaller one.
- **Sites under construction** (OpenStreetMap only, ids `OSM-…`) are listed in the area they fall in, but don't count toward the two-site minimum.
- **Name.** The area's own `name` is the mappers' code shorthand (`GDL-00008/27/28/…`), so it isn't shown. In order, the shown name is:
  1. the name of the place that holds the area's centre, from the place kinds below;
  2. the NAP name its sites share;
  3. the OpenStreetMap `name` of its sites, when the ones that have a name agree;
  4. the operator and the NAP address.
- **Id:** `EST-w1355046979` is Auchan Cascais (`way/1355046979`), 15 Helexia sites.

**Place kinds,** in this order of importance. When the centre is in two named places, the more important one names it, and among the same kind the smaller one:

| # | OSM tag | Place |
| --- | --- | --- |
| 1 | `shop=mall` | shopping centre |
| 2 | `amenity=hospital` | hospital |
| 3 | `amenity=university` | university |
| 4 | `aeroway=aerodrome` | airport |
| 5 | `leisure=stadium` | stadium |
| 6 | `highway=services` | motorway services |
| 7 | `landuse=retail` | retail area |
| 8 | `shop=supermarket` | supermarket |
| 9 | `amenity=fuel`, as an area | fuel station |
| 10 | `amenity=parking` | car park |
| 11 | `tourism=hotel` | hotel |

The list matches nap-dashboard's `osm_places.py` `KINDS`. The place outlines come from Geofabrik. Without them, or without the PT OSM file, the model leaves the `stationAreas` key out for that run rather than publish station areas without their names. An absent `stationAreas` key means "no new information": readers keep the locations they had, and nothing is dissolved. Only a model that has `stationAreas` and lacks a location dissolves it. This rule is for station areas only: schema 2 without `hubs` instead asks readers to drop any hubs they kept (see [When a location changes](#when-a-location-changes)).

## Examples, checked against OpenStreetMap

**Centro Comercial Colombo** (`way/42645796`) has several station areas, each named "Centro Comercial Colombo":

- EDP: one station area (`way/1360189671`);
- Galp: one station area (`way/1494355946`);
- CapWatt: its sites are each mapped as their own area with `level=-3`, so each one stands alone.

**Auchan Cascais is one station area:** one area with 15 Helexia sites.

**Grândola, on the A2, is two station areas** of 8 EDP sites each, one per side of the motorway. OpenStreetMap maps each side as its own `highway=services` (`way/208645443` and `way/208645434`), so both take the name "Area de Serviço de Grândola" from their place.

## Manual exceptions

A small file in nap-dashboard (`assets/station_areas_manual.json`), each entry with `source` and `checkedAt`, holds only two kinds of exception:

- a name override;
- a site to exclude from a station area.

Everything else is fixed on OpenStreetMap.

## Fixing a grouping

**Fix OpenStreetMap, then wait for the next refresh of the model.** Map only what exists on the ground: never draw or change an area just to group our sites.

| Case | What to do |
| --- | --- |
| A station area misses a site, or lists one that is elsewhere | Fix the area's `ref` or its outline |
| A station area takes the wrong place's name | Fix the place's outline if it is wrong; when the place is right and another name fits better (a supermarket inside a mall), use a name override in the manual file |
| A site that should not be in a station area | Fix the site's position on OpenStreetMap, or exclude it in the manual file |

## When a location changes

This is the contract for every reader of the model.

- **The area that remains keeps its id**, and new areas get new ids.
- **Sites never change** because of a location. They keep their ids, pages, photos and static links; only their `stationArea` field changes.
- **A location that leaves the model** (area deleted, or fewer than two sites, in a model that has `stationAreas`) is never deleted by a reader. OlhaOPosto marks it dissolved:
  - its static link keeps serving its last main photo, because a link never changes;
  - its page says which locations replaced it;
  - its photos go to moderation, to be moved.
- **The old hubs** left the model this way, all at once, with the model's `schema` 2 (schema 1 without `hubs`): a reader of schema 2 drops any hubs it kept, and OlhaOPosto dissolves them. Their `HUB-…` static links and pages stay.
- **The same area redrawn on OpenStreetMap,** with a new id and the same sites: a moderator confirms an alias, and the old id answers `301`.

## OpenStreetMap: what we read and write

**What we read:**

- **Charging stations:** the `amenity=charging_station` areas and nodes, and the `man_made=charge_point` nodes, all from the same PT OSM file. Sites are joined to the NAP by `ref` or `ref:EU:EVSE`, as described in nap-dashboard's [`docs/network-model.md`](https://github.com/CarregaErvilhas/nap-dashboard/blob/main/docs/network-model.md#joining-osm-to-the-nap).
- **Place outlines:** from Geofabrik's Portugal extract, once a day.

**What we write:**

- **Nothing automatic today.** OlhaOPosto shows the `panoramax=` tag of a site's main photo and a button to open the element in iD, for a person to add by hand.
- **A photo bot may come later,** only after the community approves it. It would only add `panoramax=` to elements already linked by `ref`.
- **Never geometry.**

**Credit:** "© OpenStreetMap contributors", under ODbL, wherever OpenStreetMap data is shown or published.

## Open questions for the OpenStreetMap community

- Should each side of a motorway services area be its own `highway=services` area, and does its `name` carry the direction?
- Should a location photo (overview, entrance, signs) be linked to any OpenStreetMap element: the station area, or the place?
- Should a site's `panoramax=` go on its `man_made=charge_point`, on the station area, or both?
- Tesla's ids exist only in databases and are not visible on site. The community is testing another way to tag them, and the station area rules follow it once it is settled.
