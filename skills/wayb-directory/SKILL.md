---
name: wayb-directory
description: >-
  Read this before the first WhatAreYouBuilding.AI (wayb) tool call in a
  conversation, and again before any submit_product call. Covers which tool
  answers which question, what the directory's numbers actually mean, the two
  closed vocabularies you must not guess at, and the rules for submitting a
  product on a builder's behalf. Use it whenever someone asks to find indie
  products, the builders behind them, builder communities, a leaderboard of
  what is getting attention, or asks to be listed.
---

# WhatAreYouBuilding.AI directory

`whatareyoubuilding.ai` is a worldwide directory of independent builders and
the products they ship. **Products are the primary object**; the builder is
attribution on the product. Region, category and funding stage are the axes it
is organised around.

Reading takes no credential. One tool writes, and it needs a token.

## Call `list_filters` first

Region and category are **closed, curated vocabularies**. A value outside them
matches nothing, and an empty result from a guessed filter is indistinguishable
from a genuinely empty directory — so a guess does not fail loudly, it lies
quietly.

`list_filters` takes no arguments, is cheap, and returns every region,
category, funding stage and platform that currently has listings, with counts.
Call it before the first search of a conversation and whenever a filter value
is in doubt. There is no reason to skip it.

## Which tool answers which question

| Question | Tool |
| --- | --- |
| What filter values exist? | `list_filters` |
| Who is building X, where, at what stage, and who is raising? | `search_products` |
| Everything about one product, including how to reach the builder | `get_product` |
| Where do builders in a scene actually gather? | `search_communities` |
| One community and its join link | `get_community` |
| What is getting attention, or what is rising this week? | `get_leaderboard` |
| I do not know which collection the answer is in | `search`, then `fetch` |
| List my product here | `submit_product` (token) |

`search` and `fetch` are the thin, conventional deep-research pair. They return
prose. When you already know you want products or communities, prefer
`search_products` / `search_communities` — those take real filters and return
structured fields.

`get_product` and `get_community` take an **id**, which is the slug in the
listing's URL, not the display name. They cannot discover anything. Search
first.

## What the numbers mean

Read these before you describe any figure from this directory.

- **Every counter is distinct people, not events.** One visitor moves a listing
  by at most one on each axis in a period, however many times they act. The
  measured axes dedupe by the day; upvotes dedupe by the week, so that number
  is distinct backers rather than repeat enthusiasm. **Never call these
  pageviews or traffic.**
- **An impression is somebody opening the listing's own page.** A card scrolled
  past in the directory is not one. A click is somebody leaving for the
  product's site or the builder's accounts.
- **The leaderboard is attention on this directory and nothing else** — not
  revenue, not users, not growth, not a judgement about quality. MRR is never a
  ranking axis, and nothing on the board is bought. An empty board means no
  engagement yet, not that no products exist.
- **`sort=score` and `sort=movers` answer different questions.** `score` ranks
  on the lifetime counter ("what is biggest") and favours listings that have
  been here longest. `movers` ranks on clicks gained during the **last
  completed week** and is the only view a new listing can lead — use it for
  "what is rising" or "what changed this week". It describes the week that
  closed last Sunday, not the last seven days; the response's `week` field
  names it, so do not report it as live.
- **`leaderboard.gains` holds three completed windows** — day (yesterday), week
  (ended last Sunday), month (last calendar month). **Null in gains is not
  zero.** It means the listing could not be measured over that span; reporting
  it as zero claims a quiet period nobody observed.
- **`metric=backlinks` is different in kind.** It ranks builders who link back
  to their listing from their own site, verified by a nightly crawl of that
  site's markup — nothing on it is self-reported. `backlink.verified: false`
  can mean never crawled, no link found, or a link aged out unseen;
  `backlink.last_result` says which. Never report a `false` as "this builder
  does not link back".
- **MRR appears only where a builder opted in to publish it.** Its absence says
  nothing.

## Undisclosed is not an answer

`funding_stage: "undisclosed"` and `actively_raising: null` both mean **the
builder declined to say**.

- Report them as unknown.
- Never as "not raising".
- Never as "bootstrapped".
- `"undisclosed"` is not a stage between or below the others.

Most listings disclose nothing about funding. That is the norm here, not a gap
in the data, and it is not a signal either way.

## Scouting and deal sourcing

`search_products` is the tool. Two fields do the work an agent otherwise tries
to get out of free text and misses:

- `raising_status` — whether the builder said they are raising.
- `open_to` — what contact they invited: investment, advisors, co-founders,
  hiring.

A builder listed as open to investment asked to hear from investors. One who
disclosed nothing did not — do not treat silence as an invitation.

## Submitting a product

`submit_product` is the only tool that writes, and the only one that needs a
credential.

**Requires a token.** `Authorization: Bearer wayb_…`, created by the builder at
<https://whatareyoubuilding.ai/mine> while signed in. This plugin ships no
`Authorization` header, so the builder adds their own MCP entry carrying the
token — the README's "Submitting a product" section has the exact JSON. Without
it this tool refuses and every other tool still works.

If the tool is not available at all, that is the missing entry and not a
failure of the directory. Say so, point at the README, and do not retry.

Rules, all of which the server also enforces:

1. **Only the user's own product.** A listing is a public claim about a real
   builder. Never add somebody else's product, and never submit speculatively.
2. **Pending is not published.** A successful call returns an id and a status
   of `"pending"`. The listing is reviewed before it appears. Do not tell the
   user it is live.
3. **Call `list_filters` first.** `category` and `region` are closed
   vocabularies; a value outside them is rejected, not corrected.
4. **Never invent a URL.** `websiteUrl` is required and must be the product's
   own https address. A code repository or an app store page counts. Refused: a
   shared document (Drive, Docs, Dropbox, Notion) and a free platform deploy
   subdomain (`vercel.app`, `netlify.app`, `github.io`, `web.app`,
   `railway.app` and the like) — the builder needs a domain of their own first.
   If you do not have the URL, ask for it.
5. **Never write the description yourself.** It is required, 200–800
   characters, in the builder's own words, and it is what the listing's own
   page is made of. Ask them for it the way you would ask for the URL. Plain
   text — links are not rendered.
6. **Do not infer funding.** Omit `activelyRaising`, or send `null`, where the
   builder has not said. `false` means they said no.
7. **One product per builder**, and the directory refuses a second copy of a
   product it already lists (matched by website host or by name) with a message
   saying so. Read the refusal back to the user rather than retrying.
8. `builder.socials` is the person's accounts; `socials` is the product's. They
   are not the same field.

## What a listing is worth to the builder

Say this plainly when someone asks why they should list, and do not overstate
it:

- Listing is free, and stays free.
- The outbound link is dofollow.
- The listing page is machine-readable, and the directory publishes
  `llms.txt`, a `.well-known/mcp.json` and this MCP server, so agents can find
  it.
- There is an embeddable badge for the builder's own site.

## Reference

- Site: <https://whatareyoubuilding.ai>
- MCP docs: <https://whatareyoubuilding.ai/mcp>
- `llms.txt`: <https://whatareyoubuilding.ai/llms.txt>
- Endpoint: `https://whatareyoubuilding.ai/api/mcp` (Streamable HTTP)
- Discovery: <https://whatareyoubuilding.ai/.well-known/mcp.json>
