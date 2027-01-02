# Changelog

## 0.7.6

- The boundaries skill explains `unread` address lines: the rest of the list is answered, and unread lines are not charged.

## 0.7.5

- The boundaries skill no longer says every `contains_points` batch costs one unit: the charge follows the number of points.

## 0.7.4

- Use the connected MCP tools without installing packages or changing other
  clients. The API example sends keys only to Geocode AI and rejects redirects.
- Ask before sending a geographic excerpt from a document, publishing a
  permanent export link or submitting feedback. Restrict new team library
  entries to the requested audience. Explain what goes to each service.
- The six skills, OAuth connection and tool set are unchanged in scope.

## 0.7.3

- The boundaries skill gets several polygons as one file with `export_boundaries` instead of one
  call per boundary.

## 0.7.2

- The boundaries skill sends a list of place names to `search_boundaries_batch` in one call
  instead of one search per name.

## 0.7.1

- The boundaries skill reads `closest` and `inside` when a search finds nothing: the similar
  names we hold, in any language, and what we hold in the place named after the comma. No tool
  or sign-in change.

## 0.7.0

- Install in Google Antigravity with
  `agy plugin install https://github.com/MeterApp/geocode-plugins`. The plugin
  ships Antigravity's manifest, its MCP server config and a logo; sign-in is the
  same browser sign-in as every other host. No tool change.

## 0.6.14

- Use `get_coverage` to check country coverage before sending address batches or
  coordinates. The tool reports street address, named place and boundary coverage separately.

## 0.6.13

- Use `reverse_geocode` to find the nearest indexed street address and its distance
  from each coordinate. The skills explain how to flag uncertain matches and report
  an incorrect result privately without sharing the location.

## 0.6.12

- Document local address matching, country selection and missing coverage.

## 0.6.11

- The boundaries and API skills use `reverse_boundaries_batch` for a list of coordinates.
  Each point gets its own administrative boundaries and available layers in the original order.
  Testing many points inside one known boundary still uses `contains_points`.

## 0.6.10

- "What it sends and fetches" now covers `geocode_addresses`: the address text goes to
  OpenStreetMap's Nominatim when it is new and is cached by its text, with no link to who
  asked. The boundaries skill sends only addresses the human asked to locate, and only the
  address text, never other columns of a list. No tool or sign-in change.

## 0.6.9

- The boundaries skill now sends street addresses and businesses, one or a list, to
  `geocode_addresses` in a single call (point plus country, state, county and city), and
  tells the agent never to call `search_boundaries` per address, which does not geocode
  them. No tool or sign-in change.

## 0.6.8

- The Alameda County suggested prompt now asks for a map ("Show Alameda County, California,
  on a map.") instead of GeoJSON, in Codex and in the boundaries skill. The skill tells the
  agent to show a boundary with `get_boundary`, which draws it on a map where the app can,
  and to use `export_boundary` only when the human asks for a file, handing them its `url`
  as a download link rather than fetching it. No tool or sign-in change.

## 0.6.7

- The listing's homepage now opens the plugin docs (https://geocodeai.dev/docs/plugins) and its
  support link the feedback board, instead of llms.txt, a plain-text file written for agents.
  Both carry `?ref=plugin`. No tool, skill or sign-in change.

## 0.6.6

- The repository no longer ships an AGENTS.md: the Claude plugin directory refuses
  instruction files for Claude outside skills/. No tool, skill or sign-in change.

## 0.6.5

- The description in every manifest now starts with what you get: "The exact boundary of
  any place on Earth, for your agent". No tool, skill or sign-in change.

## 0.6.4

- The first suggested prompt is now "Use Geocode AI to show the boundary of Berlin,
  Germany, on a map." (Codex `defaultPrompt` and the portable manifest's OpenAI
  extension), the same prompt the consent screen, dashboard and emails hand people.
  No tool, skill or sign-in change.

## 0.6.3

- The plugin ships only file types the Claude plugin directory accepts: the SVG logo
  is gone, and Codex and Cursor show the PNG logo instead. No tool, skill or
  sign-in change.

## 0.6.2

- Codex: the install steps now end with `codex mcp login geocode`. Codex does
  not start the OAuth sign-in by itself; without the login, `codex mcp list`
  shows the server as "Not logged in" and sessions start without the Geocode AI
  tools. The boundaries skill tells the agent to ask for that login when a call
  is unauthorized in Codex.

## 0.6.1

- The Claude Code manifest names the listing icon again (`icon`). Anthropic's
  directory reads `icon` from `plugin.json` for the listing and looks nowhere
  else, so since 0.5.4 the listing had no icon although the file was in the
  plugin. Claude Code ignores
  the field; the directory reports it as a field from another tool's manifest,
  which is informational.

## 0.6.0

- Sign-in is browser only: the host finds Geocode AI's OAuth sign-in on its own
  and keeps the connection, in Claude Code, Codex, Cursor and the Claude and
  ChatGPT apps alike. The plugin does no authentication of its own.
- Claude Code: the optional API key setting is gone and the plugin no longer
  sends a key header. If you saved a key there, Claude Code ignores it from
  this version on; the first tool call opens the browser sign-in (or run `/mcp`
  and choose Authenticate). Your key keeps working for code and CI. The
  separate headless CLI sign-in saves a key for the CLI only.
- The structure check moved out of the plugin into the Geocode AI source
  repository, so the plugin ships no scripts.

## 0.5.6

- Links to geocodeai.dev from the manifests carry `?ref=plugin`, so a signup
  that started from the plugin is attributed to it.

## 0.5.5

- Skill wording: values are set, sent or included, a phrasing the Claude
  directory's scan no longer reads as a credential.

## 0.5.4

- `geocode-api` skill: the code samples take the API key as an argument from
  your app's secret store, and the CLI signs in with `geocode login` or
  `--api-key`.
- The listing icon is found where the Claude directory looks for it by
  default, so the manifest no longer names it.
- Author and marketplace owner read "Geocode AI by Meter".
- The OAuth MCP URL in the README and skill is `/mcp/account`.

## 0.5.3

- The MCP server URL is `https://geocodeai.dev/mcp/account`, which always asks
  for sign-in, instead of the `X-Geocode-Auth` header: the Claude directory's
  scan read that header as a shipped credential too.

## 0.5.2

- The MCP server URL is plain `https://geocodeai.dev/mcp`; the plugin asks for
  sign-in with the `X-Geocode-Auth: required` header instead of
  `?auth=required`, which the Claude directory's scan reads as a credential in
  the URL. Sign-in works the same way.

## 0.5.1

- Listing icon (a 1024×1024 PNG rendered from the SVG logo) and a terms of
  service link in the Claude Code manifest.
- README: one-step install
  (`/plugin install geocode --marketplace MeterApp/geocode-plugins`) and what
  the plugin sends and fetches.

## 0.5.0

- `geocode-teams` skill: accounts are organizations with roles (viewer, member,
  admin, owner) and teams. `get_account` names the organization and your role;
  `list_orgs`, `list_members` and `list_teams` read who is in it; `save_file`,
  `list_files`, `get_file` and `share_file` keep boundary exports in the
  organization's shared library and share them with a team or a person.
  Inviting and roles stay on the dashboard.

## 0.4.0

- `geocode-feedback` skill: report a bug with the failing call's `request_id`
  attached (`report_issue`, private to you and the team), request features,
  upvote and comment, follow up with `list_my_feedback`, and read or post
  reviews (`list_reviews`, `submit_review`). Filing returns `similar` items
  first so agents upvote instead of duplicating.

## 0.3.1

- `geocode-billing`: yearly plans (`yearly: true`, `--yearly`): ten months' price,
  two months free.

## 0.3.0

- `geocode-billing`: `get_pricing` now returns the shared pricing document
  (limits, features and a checkout link per plan), `get_account` the use of
  every limit and what the next plan adds, `create_checkout_link` works before
  signup (Stripe Checkout collects the email), and the portal tool is
  `get_billing_link` (the old name still works). 402/429 errors carry
  `upgrades` and `checkout_url`.

## 0.2.0

- `geocode-billing` skill: plans and prices, the account's subscription, and
  Stripe Checkout and billing-portal links a human opens to buy, switch or
  manage a plan (MCP tools `get_subscription`, `create_checkout_link`,
  `create_billing_portal_link`).

## 0.1.0

- First release: hosted MCP server (OAuth sign-in or API key) and three skills,
  `geocode-boundaries`, `geocode-areas` and `geocode-api`, for Claude Code,
  Codex, Cursor and Open Plugins hosts.
