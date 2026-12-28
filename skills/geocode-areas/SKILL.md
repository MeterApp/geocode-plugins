---
name: geocode-areas
description: Turn a plain-language description of an area into one validated polygon with Geocode AI's create_area - "Alameda and Contra Costa counties excluding Oakland", "the Bay Area minus San Francisco, plus SFO", a delivery or service area, or wording pasted from a contract, policy, license or regulation. An AI agent composes includes and excludes from real administrative boundaries and returns GeoJSON plus where each part came from, or explains what it could not map. Use when the area is not a single named place; for one named place use geocode-boundaries (instant and far cheaper).
---

# Geocode AI: natural-language areas

`create_area` (MCP tool, `POST /v1/areas`) runs an
AI agent that plans the area from real boundaries, builds it, and validates the
result (land only, the parts it names, nothing it excludes).

## When to use it

- For one named place use `search_boundaries` and `get_boundary`. When exact
  boundary IDs suffice, use `union_boundaries` with includes and excludes.
- For an area that needs interpretation, use `create_area`. Geocode AI sends
  the text and optional fields to Anthropic's Claude API and may use web
  search to resolve places. Explain this before sending document text.
- For a contract or other document, extract only the geographic clause
  locally. Keep relevant qualifiers and exclusions. Remove names of parties,
  personal details, prices and unrelated terms. Show the proposed fields and
  get the human's approval before sending any document-derived data, including
  place names for boundary lookups. If the meaning would change,
  ask for a shareable description. Never send the whole document.

## How to call it

- `text`: only the requested area description or approved excerpt.
- `country`: ISO alpha-2 code when known (`"US"`). It removes ambiguity.
- `source`: omit unless the human agrees it is needed to identify the area.
- `seed`: `{ "lat": …, "lon": … }`, a point that must be inside the area, when
  the human supplied one for this purpose.

It usually takes 10 to 60 seconds and always answers within about two
minutes. Tell the human it is running; do not
retry while it runs. It costs much more than a lookup: call `get_pricing` and
confirm with the human before running several.

## Results

- Success: a GeoJSON polygon plus the parts used (each boundary included or
  excluded and why). Summarize the parts so the human can check the
  interpretation. Write a local GeoJSON file only if requested. Confirm the
  destination before overwriting anything.
- `could_not_map` (422): the detail says which phrase could not be resolved or
  was ambiguous. Ask the human to clarify that phrase, then run it again. Never
  return a partial or guessed shape as if it were the answer.
- `quota_exceeded` (402): stop and tell the human.
