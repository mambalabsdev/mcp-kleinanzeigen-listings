# Kleinanzeigen Listings MCP Server

[![Glama score](https://glama.ai/mcp/servers/mambalabsdev/mcp-kleinanzeigen-listings/badges/score.svg)](https://glama.ai/mcp/servers/mambalabsdev/mcp-kleinanzeigen-listings) [![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0%2Fservers%3Fsearch%3Dcom.mambabuilt%252Fmcp-kleinanzeigen-listings%26limit%3D1&query=%24.servers%5B0%5D._meta%5B%22io.modelcontextprotocol.registry%2Fofficial%22%5D.status&label=mcp%20registry&color=blue)](https://registry.modelcontextprotocol.io/v0/servers?search=com.mambabuilt/mcp-kleinanzeigen-listings&limit=1) [![npm version](https://img.shields.io/npm/v/@mambalabsdev/mcp-kleinanzeigen-listings)](https://www.npmjs.com/package/@mambalabsdev/mcp-kleinanzeigen-listings) [![npm downloads](https://img.shields.io/npm/dm/@mambalabsdev/mcp-kleinanzeigen-listings)](https://www.npmjs.com/package/@mambalabsdev/mcp-kleinanzeigen-listings) [![license](https://img.shields.io/github/license/mambalabsdev/mcp-kleinanzeigen-listings)](https://github.com/mambalabsdev/mcp-kleinanzeigen-listings/blob/main/LICENSE) [![mcpservers.org](https://img.shields.io/badge/mcpservers.org-listed-blue)](https://mcpservers.org/servers/mambalabsdev/mcp-kleinanzeigen-listings) <a href="https://serverdex.io/server/com-mambabuilt-mcp-kleinanzeigen-listings?utm_source=badge"><img src="https://serverdex.io/brand/badge.svg" alt="Kleinanzeigen Listings: listed on Serverdex" width="123" height="40" loading="lazy"></a>
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-mambalabsdev-mcp-kleinanzeigen-listings-4a8ca680/badge.svg)](https://www.tensorblock.co/mcp/servers/github-mambalabsdev-mcp-kleinanzeigen-listings-4a8ca680)


An MCP server for the Mamba Labs Kleinanzeigen Listings actor on Apify. Kleinanzeigen.de listings by keyword or search URL, with price, location, and date.

![Kleinanzeigen Listings output sample](docs/screenshots/kleinanzeigen-listings.png)

## What's Inside

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Prerequisites](#prerequisites)
- [Example prompts](#example-prompts)
- [Tool](#tool)
- [Inputs](#inputs)
- [Pricing](#pricing)
- [Full actor documentation](#full-actor-documentation)
- [License](#license)

## What it does

Give search terms or Kleinanzeigen.de search URLs. The actor reads the public search result pages and returns one row per listing: title, description snippet, price, VB flag, old price, postal code, city, area, posted date, shipping and pickup flags, top and wanted ad flags, tags such as mileage, photo count, first photo, and link. The site links 5 result pages per search, so a search returns up to 125 listings plus top ads. Seller names and contact details are not read.

All of the work runs on Apify. This package is a thin client that starts the actor run, waits for it, and hands back the dataset rows.

## Quick start

You need Node.js 18 or newer and an Apify account with an API token.

Add this to your Claude Desktop config (`claude_desktop_config.json`), Cursor, or any MCP client:

```json
{
  "mcpServers": {
    "mamba-kleinanzeigen-listings": {
      "command": "npx",
      "args": [
        "-y",
        "@mambalabsdev/mcp-kleinanzeigen-listings"
      ],
      "env": {
        "APIFY_TOKEN": "your-apify-token"
      }
    }
  }
}
```

Restart the client. The `search_kleinanzeigen_listings` tool appears.

## Prerequisites

- Node.js 18 or newer.
- An Apify API token from [console.apify.com/account/integrations](https://console.apify.com/account/integrations), set as `APIFY_TOKEN`. The server lists its tool without a token; a call needs one.

## Example prompts

- "Find used bikes for sale on Kleinanzeigen with prices and postal codes."
- "List the newest sofa listings in Berlin from this Kleinanzeigen search URL."
- "Track VW Golf prices on Kleinanzeigen."

## Tool

`search_kleinanzeigen_listings`. One tool. Example arguments:

```json
{
  "search_terms": [
    "fahrrad"
  ],
  "max_listings_per_search": 50
}
```

## Inputs

Every buyer facing input of the actor. Omitted inputs take the actor's own defaults.

| Input | Type | Required | Description |
|---|---|---|---|
| `search_terms` | array | no | Keywords to search all of Germany for, for example fahrrad or sofa. Each term is one search. One term per line. In Clay, put the column inside a one item list. |
| `search_urls` | array | no | Kleinanzeigen search result URLs copied from your browser after you set a location, radius, category, or price filter, for example https://www.kleinanzeigen.de/s-berlin/sofa/k0l3331. Ad pages are not accepted. |
| `max_listings_per_search` | number | no | At most this many listings per search term or URL, up to 125 (Kleinanzeigen links 5 result pages of 25 per search). Default 50. |
| `include_top_ads` | boolean | no | yes (default) keeps the paid top ads Kleinanzeigen pins to the result pages, flagged is_top_ad; no skips them for free. |
| `include_wanted_ads` | boolean | no | yes (default) keeps requests to buy, flagged is_wanted_ad; no skips them for free. |
| `track_prices` | boolean | no | yes keeps a price history by ad ID in a key-value store in your own Apify account, so a later run returns previous_price_eur, price_change_pct, and first_seen_at for each listing it saw before. No extra charge. Default no. |
| `state_key` | string | no | Names the price history, so separate schedules keep separate histories. Letters, numbers, and dashes, up to 30. Default default. |
| `max_charge_usd` | string | no | Optional. The run stops before a charge that would pass this amount. Summary rows are always returned. |

## Pricing

Pay per event on Apify, billed to your Apify account. Prices in USD.

| Event | Free plan | Bronze | Silver | Gold |
|---|---|---|---|---|
| `listing-row`, one listing | $0.002 | $0.0019 | $0.0018 | $0.0017 |
| `apify-actor-start`, per run start | $0.005 | $0.005 | $0.005 | $0.005 |

Searches with no listing, repeats across searches, filtered top or wanted ads, refused pages, and refused input are free. Mamba Labs pays the platform costs of the run, Apify proxy traffic included.

## Full actor documentation

[apify.com/mambalabs/kleinanzeigen-listings](https://apify.com/mambalabs/kleinanzeigen-listings)

## License

MIT. See [LICENSE](LICENSE).
