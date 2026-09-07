# Changelog

All notable changes to this plugin will be documented here.

## 1.0.0 — initial release

- Added the `whatareyoubuilding` MCP server, pointing at the live Streamable
  HTTP endpoint `https://whatareyoubuilding.ai/api/mcp`. This plugin wraps the
  hosted server; it does not implement one.
- Read tools work with no configuration at all: `list_filters`,
  `search_products`, `get_product`, `search_communities`, `get_community`,
  `get_leaderboard`, and the `search` / `fetch` pair.
- Declared the optional `WAYB_AGENT_TOKEN` variable and forwarded it as
  `Authorization: Bearer ${WAYB_AGENT_TOKEN:-}`. It is only read by
  `submit_product`. The `:-` is an empty default, so an unconfigured install
  sends `Bearer ` rather than an unexpanded placeholder, and the server reads
  that as an anonymous caller — every read tool answers one.
- Added the `wayb-directory` skill: which tool answers which question, what the
  counters mean (distinct people, not pageviews), the closed region and
  category vocabularies, undisclosed funding as unknown rather than
  bootstrapped, and the rules for submitting on a builder's behalf.
- Logo: the directory's own mark, a question mark in Instrument Serif on the
  pale blue tile the embeddable badge stamps on a builder's site. Drawn as an
  outlined path so it does not depend on the font being installed.
