---
name: geocode-boundaries
description: Look up administrative boundaries anywhere in the world with Geocode AI and work with their polygons - find a country, state, county, city, district or postcode by name, get its polygon as GeoJSON, find the nearest street address to a coordinate (reverse_geocode), find boundaries for one or more coordinates, list what is inside a boundary (children), test points against one known zone (contains), merge several boundaries into one shape (union), and geocode a list of street addresses or businesses to their point and county/city (addresses). Use for "get the boundary/polygon/shape of X", "which county is this point in", "which county/city is each of these addresses in", "list the counties of Y", "is this address inside Z", service areas built from named places, and map data for a page or a notebook; do not use for a described area that is not one named place (geocode-areas) or for writing code against the API (geocode-api).
---

# Geocode AI: boundaries

Tools come from the `geocode` MCP server (or the `geocode` CLI). Boundaries are
OpenStreetMap administrative areas, cached by Geocode AI, so repeat lookups are
instant.

## Workflow

If the country is known, check `get_coverage` before sending locations.
Use `{"country":"GB","need":"street_addresses"}` for a real street lookup
and omit `need` for general discovery. Check `street_addresses` or
`reverse_geocoding` before spending units. A country can have named `places`
or `boundaries` without street addresses. Explain a gap and avoid sending an
unsupported list. Only the country is needed to check availability.

1. **Named place → search, then get.** Call `search_boundaries` with the name.
   Add the country or a parent to the query when the name is ambiguous
   ("Alameda County, California", "Paris, France"). Pick the result whose admin
   level and parents match what the human meant, then call `get_boundary` with
   its `id` for the polygon. Never guess or construct an id.
   Empty `results`? Read `closest` (similar names we hold, in any language) and
   use the one whose parents fit, or `inside` (what we hold in the parent; 0 means
   no other name there will match) before trying another spelling.
   **A list of places** (counties of a territory, a column of names): one
   `search_boundaries_batch` call with `names`, and `within` for a parent they
   share. Confirm `ambiguous` rows with the human; send `ids` to
   `union_boundaries` for one shape. Never loop one search per name.
2. **Street addresses or businesses → geocode_addresses.** When the human asks
   to locate addresses they gave you ("350 Fifth Avenue, New York, NY 10118",
   store locations): send the whole list to `geocode_addresses` in one call (add
   `country` when they share one). Send only the address text, never names,
   emails or other columns of a list, and only addresses the human asked about. Each comes back with its point and the
   country, state, county and city containing it, with ids for `get_boundary`.
   `search_boundaries` does not geocode an address: never call it per address.
   Include a street number and put the town after a comma. Check each status.
   Only `found` identifies an address or place point. A missing index can
   fail the whole list without a charge. Use coordinates if available.
3. **Coordinates → nearest street address.** Use `reverse_geocode` with
   `points` in [longitude, latitude] order, even for one point. Include
   `country` to restrict the search to one country or `max_distance_m` to limit
   the search radius in meters. Keep input order. For `found`, give
   `address.formatted` and `distance_m` and describe it as the nearest indexed
   address. Never infer an apartment, entrance or resident. Flag `ambiguous`,
   `not_found` and `unsupported` rows without inventing an address.
4. **Coordinates → containing boundaries.** `reverse_boundaries` with `lat` and `lon`
   returns every boundary containing the point, from country down to
   neighbourhood. For a list, send only the requested [longitude, latitude]
   pairs in `points` to `reverse_boundaries_batch`. Keep input order. Report
   `layers_only` and `not_found` rows as missing administrative matches.
   Neither lookup gives a street address.
5. **Inside a boundary → children.** `list_children` with the parent's id
   (states of a country, counties of a state, districts of a city).
6. **Many points against one known boundary → contains.** `contains_points` takes a batch of points in one
   call. Never loop one call per point.
7. **Several boundaries as one shape → union.** `union_boundaries` with the ids
   you got from search or children.
8. **Showing a boundary.** `get_boundary` is the call for "show me", "get the
   boundary of" and "as GeoJSON": it returns the GeoJSON Feature, and apps with
   inline UI (ChatGPT, Claude) draw it on a map.
9. **Files.** `export_boundary` only when the human asks for a file or a format
   (kml, wkt, svg, gml, geojson). It returns a `url` on our CDN: give that link
   to the human to download. Do not fetch it yourself (your sandbox may have no
   network) and never report the export as failed because you could not open it.
   Several boundaries in one file, each kept apart: one `export_boundaries` call
   with their `ids`, never one call each.

## Ids

Ids are `r<OSM relation id>` (`r396499`) or `w<way id>`. `R62422`,
`relation/62422`, `-62422` and osm.org URLs are accepted; the canonical form
comes back. Reuse ids already in the conversation instead of searching again.

## Costs and limits

Searching and browsing (search, children) are free. A polygon or a
`contains_points` batch costs one unit. Reverse lookups cost one unit per
point, including repeated points and misses. `geocode_addresses` is charged per address. Call `get_pricing` for current plans; never
quote prices from memory. Without a key only public tools work. If a call
returns `unauthorized`, tell the human to sign in: in Claude Code `/mcp` opens
the Geocode AI sign-in in the browser; in Codex the human runs
`codex mcp login geocode` in a terminal and starts a new session; other apps
sign in from their connector settings. On `quota_exceeded` stop
and tell the human; never upgrade a plan for them.

## Presenting results

- Say which boundary you used: name, admin level and parent ("Alameda County,
  California, United States, admin level 6"), so the human can catch a wrong
  match before using it.
- GeoJSON is WGS84 in lon/lat order. Do not paste a huge polygon into chat
  unless asked; save it to a file (`alameda.geojson`) or summarize it (bbox,
  area, number of parts).
- If no result matches, say so and show the closest candidates. Never
  substitute a different place silently.

## When the API falls short

For a wrong address match, ask permission to file a private `report_issue`.
Include `request_id`, the operation name as `op`, the row index and what was
wrong. Leave out raw addresses, coordinates and other personal details.

For a missing feature or boundary error, search with `list_feedback`.
If a matching item exists, ask before taking any action. You can
`upvote_feedback` it and add the use case with `comment_on_feedback`.
Otherwise, with the human's go-ahead, `request_feature` or `report_issue`
(include the failing call's `request_id` and `op`). Issues are private.
Feature requests are public. Omit credentials and personal data throughout.

## CLI equivalents

```bash
npx @meterapp/geocode search "Alameda County"
npx @meterapp/geocode get r396499 > alameda.geojson
npx @meterapp/geocode reverse 37.8 -122.27
npx @meterapp/geocode reverse-geocode --points '[[-77.03653,38.89768],[4.88514,52.36]]'
npx @meterapp/geocode reverse-boundaries-batch --points '[[-122.27,37.8],[13.405,52.52]]'
npx @meterapp/geocode children r396499
npx @meterapp/geocode get-coverage --country US --need street_addresses
npx @meterapp/geocode geocode-addresses --addresses '["350 Fifth Avenue, New York, NY 10118"]' --country US
npx @meterapp/geocode feedback --kind feature --q postcode
npx @meterapp/geocode upvote 12
npx @meterapp/geocode request "Export as Shapefile" --details "ArcGIS import"
npx @meterapp/geocode report "get_boundary 500 for r62422" --request-id req_… --op get_boundary
```
