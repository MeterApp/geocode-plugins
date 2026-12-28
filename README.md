# Geocode AI plugin

**Website: [geocodeai.dev](https://geocodeai.dev/?ref=plugin)**

The exact boundary of any place on Earth, for Claude Code, Codex, Cursor,
Antigravity and any agent that reads Agent Skills. Ask for a country, state, county, city, district
or postcode by name or point and get its polygon as GeoJSON. List what is inside
it, test points against it, merge several, or describe an area in plain words
("the Bay Area counties except San Jose") and get one validated polygon back.

Free to start: searching costs nothing, and the Free plan needs no card.

The plugin uses [Geocode AI's hosted tools](#what-it-sends-and-fetches).
Lookups send the locations you choose. Described areas use Anthropic's Claude
API. File exports create permanent public links, including exports of several
places in one file.

## Install

**Claude Code**, in one step:

```
/plugin install geocode --marketplace MeterApp/geocode-plugins
```

or add the marketplace first, then install from it:

```
/plugin marketplace add MeterApp/geocode-plugins
/plugin install geocode@geocode
```

Then use any tool: your agent opens a Geocode AI sign-in in the browser (free)
and keeps the connection. In Claude Code, `/mcp` shows the connection and signs
in again if needed. In Codex, run `codex mcp login geocode` once after
installing (see below). Antigravity, Cursor and the Claude and ChatGPT apps
sign in the same way from their connector settings.

The plugin needs no separate CLI or API key. For headless scripts and CI,
see the [CLI guide](https://geocodeai.dev/docs/cli?ref=plugin). The standalone
CLI's login saves a key on that machine and does not sign the plugin in.

**Codex**

```bash
codex plugin marketplace add MeterApp/geocode-plugins
codex plugin add geocode@geocode
codex mcp login geocode
```

Codex does not start the sign-in on its own: until you run
`codex mcp login geocode`, `codex mcp list` shows the server as "Not logged
in" and Codex sessions start without the Geocode AI tools. The login opens the
browser sign-in (free) and Codex keeps the connection.

**Antigravity**

```bash
agy plugin install https://github.com/MeterApp/geocode-plugins
```

Antigravity reads the server from `mcp_config.json` and the skills from
`skills/`. The first Geocode AI tool call opens the browser sign-in (free),
and Antigravity keeps the connection.

**Cursor and others** can connect to `https://geocodeai.dev/mcp/account`
in the host's MCP settings. Choose only the host you want to configure.

## What is inside

| Skill | For |
|---|---|
| `geocode-boundaries` | Find polygons, locate addresses, find nearby street addresses and identify which boundaries contain coordinates |
| `geocode-areas` | A polygon from a plain-language description or a contract clause |
| `geocode-api` | Writing code against the REST API, the CLI or MCP |
| `geocode-billing` | Prices, your plan and usage, checkout and billing-portal links to upgrade or manage it |
| `geocode-feedback` | Report bugs by request ID, request features, upvote, follow up, and read or post reviews |
| `geocode-teams` | Your organization, its members and teams, and the shared file library: save a boundary export and share it with a team |

Plus the hosted MCP server (`.mcp.json`, and `mcp_config.json` for Antigravity),
whose tools are the API's ops.

## Browse boundaries

Every cached boundary has a public page with its map, hierarchy and facts:
[all boundaries](https://geocodeai.dev/boundaries), or by country:
[United States](https://geocodeai.dev/boundaries/in/us) ·
[Canada](https://geocodeai.dev/boundaries/in/ca) ·
[Mexico](https://geocodeai.dev/boundaries/in/mx) ·
[Brazil](https://geocodeai.dev/boundaries/in/br) ·
[France](https://geocodeai.dev/boundaries/in/fr) ·
[Germany](https://geocodeai.dev/boundaries/in/de) ·
[Spain](https://geocodeai.dev/boundaries/in/es) ·
[Italy](https://geocodeai.dev/boundaries/in/it) ·
[Netherlands](https://geocodeai.dev/boundaries/in/nl) ·
[India](https://geocodeai.dev/boundaries/in/in) ·
[China](https://geocodeai.dev/boundaries/in/cn) ·
[Indonesia](https://geocodeai.dev/boundaries/in/id) ·
[Australia](https://geocodeai.dev/boundaries/in/au).

Popular pages:
[United States](https://geocodeai.dev/boundaries/r148838/united-states) ·
[California](https://geocodeai.dev/boundaries/r165475/california) ·
[New York](https://geocodeai.dev/boundaries/r61320/new-york) ·
[United Kingdom](https://geocodeai.dev/boundaries/r62149/united-kingdom) ·
[Greater London](https://geocodeai.dev/boundaries/r175342/greater-london) ·
[Germany](https://geocodeai.dev/boundaries/r51477/germany) ·
[Paris](https://geocodeai.dev/boundaries/r7444/paris) ·
[Tokyo](https://geocodeai.dev/boundaries/r1543125/tokyo).

## What it sends and fetches

The plugin bundles six skills and one remote MCP connection. There are no
install hooks or local server processes. Your host handles browser sign-in
and keeps the OAuth connection. Geocode AI uses Supabase Auth to issue and
verify access tokens. The host sends the token, the integration label
`plugin` and tool arguments to `https://geocodeai.dev/mcp/account` over HTTPS.
The server supplies tool definitions and workflow guidance during MCP setup.
For integration work, the API skill can consult the public schemas at
`https://geocodeai.dev/v1` and `https://geocodeai.dev/openapi.json` without
credentials. It includes examples for server-side code and an existing CLI.
The plugin needs neither to run. The repository's GitHub Actions workflow
installs test clients on CI runners only.

- Lookups send the selected place names, boundary IDs, addresses or points.
  Geocode AI caches boundary data and records normalized boundary searches
  to measure coverage. A signed-in search with no match can be linked to
  your account to notify you when the boundary is available.
  Points sent to `contains_points`, `reverse_boundaries_batch` and
  `reverse_geocode` are not stored.
- Check `get_coverage` with a country code first. Add `need=street_addresses`
  for an actual address lookup. Missing coverage checks help prioritize imports.
- Use `reverse_geocode` for the nearest street address to a point. Results include distance
  in meters. A nearby address can be across the street.
- Street addresses sent to `geocode_addresses` (the address text only) are
  looked up in local indexes and, if configured, a private geocoder. No address
  text goes to public Nominatim. Search results can be cached by address
  without an account identifier. The skill tells the agent to
  send only addresses you asked it to locate.
- For `create_area`, Geocode AI sends the description and any country, source
  or seed point you include to Anthropic's Claude API. The area agent can
  search and read public pages to resolve place names. Share only the
  geographic wording you want processed.
- Inline maps can request tiles from `tile.openstreetmap.org` for the
  displayed region. Exports and saved boundary files have permanent public
  download URLs. Restricting a library entry limits who sees it in the
  organization. Anyone with the download link can still open the file.
- The service records signed-in connections and tool usage, including the
  operation, resource ID when available, units used and timing. Depending on
  your role, tools can create or revoke API keys and change files or sharing
  permissions. Creating a key returns the secret once to the calling host.
  Billing tools return links for you to open. You confirm any purchase on Stripe.
- Feedback sends the details you approve to Geocode AI. Issues start private
  to you and staff. Feature requests, public comments and published reviews
  are visible to others. Filing, voting or commenting can trigger emails.

Privacy policy: https://geocodeai.dev/privacy · Terms: https://geocodeai.dev/terms

Docs for agents: https://geocodeai.dev/llms.txt

This repository is generated from the Geocode AI source; pull requests here are
overwritten on the next release, so please open an issue instead.
