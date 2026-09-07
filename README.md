# WhatAreYouBuilding.AI

Cursor plugin that connects agents to [WhatAreYouBuilding.AI](https://whatareyoubuilding.ai) through its hosted [Model Context Protocol](https://modelcontextprotocol.io/) server at `https://whatareyoubuilding.ai/api/mcp`.

WhatAreYouBuilding.AI is a free worldwide directory of indie AI, SaaS and developer products — a calmer alternative to Product Hunt's launch-day race. This plugin lets agents search products and communities, read the engagement leaderboards, and (with an optional agent token) submit a product for review. Every listing is reviewed before it appears. Listings stay free, carry a dofollow link and a live "LISTED ON" badge, and are machine-readable for AI discovery.

**No API key is needed for the read tools.**

## Install

1. Open **Cursor Settings → Plugins**.
2. Search for **WhatAreYouBuilding.AI**.
3. Click **Install**.

Or run `/add-plugin whatareyoubuilding` in chat.

## MCP

```json
{
  "mcpServers": {
    "whatareyoubuilding": {
      "type": "http",
      "url": "https://whatareyoubuilding.ai/api/mcp",
      "headers": {
        "Authorization": "Bearer ${WAYB_AGENT_TOKEN:-}"
      }
    }
  }
}
```

## What agents can do

| Tool | What it does | Token |
| --- | --- | --- |
| `list_filters` | Every region, category, funding stage and platform that has listings, with counts | — |
| `search_products` | Find products by free text, region, category, funding stage, whether the builder is raising, and what they are open to | — |
| `get_product` | One product in full: builder attribution, links, location, funding state, engagement stats | — |
| `search_communities` | Find builder communities — Slack workspaces, WhatsApp groups, meetups — with real join links | — |
| `get_community` | One community, with its join link | — |
| `get_leaderboard` | Rank products by upvotes, clicks, impressions, shares or verified backlinks; or by what moved last week | — |
| `search` / `fetch` | The conventional lightweight search-then-fetch pair, across products and communities at once | — |
| `submit_product` | Add a product to the directory on the builder's behalf | Required |

## The optional agent token

Reading is open by design: the point of listing here is to be found, including
by agents. Leave `WAYB_AGENT_TOKEN` empty and every tool above except
`submit_product` works — the `:-` in the header is an empty default, so an
unset token sends `Bearer ` and the server reads that as an anonymous caller.

To let an agent list a product for you:

1. Sign in at <https://whatareyoubuilding.ai/mine>.
2. Create an agent token. It starts with `wayb_`.
3. Paste it into the plugin's **WhatAreYouBuilding agent token** variable in
   Cursor (Settings → Plugins → WhatAreYouBuilding.AI → Configure).

The token is sent as `Authorization: Bearer …` to the endpoint above and
nowhere else. It is scoped to submitting: it cannot touch a counter, so it
cannot move anything on the leaderboard. Nothing it creates is published
without review — a successful submission comes back as `pending`.

No token is committed to this repository, and none should be.

## Skill

`skills/wayb-directory/SKILL.md` teaches agents how to use the directory
properly: call `list_filters` before guessing a category or region, read the
counters as distinct people rather than pageviews, never report an undisclosed
funding stage as "bootstrapped" or "not raising", never invent a website URL,
and never describe a pending submission as live.

## Docs

- Directory: <https://whatareyoubuilding.ai>
- MCP docs: <https://whatareyoubuilding.ai/mcp>
- `llms.txt`: <https://whatareyoubuilding.ai/llms.txt>
- Discovery document: <https://whatareyoubuilding.ai/.well-known/mcp.json>

## Support

Email <hello@whatareyoubuilding.ai>, or open an issue on this repository.

On X: the directory posts as [@whatrubuilding](https://x.com/whatrubuilding);
it is built by [@netadror](https://x.com/netadror).

## License

MIT
