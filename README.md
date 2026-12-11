# @pipeworx/pdok-nl

Netherlands address and place lookup from PDOK, the national geo-data platform run by Kadaster: geocode an address, street, town, municipality, postcode or parcel, fetch one record, or reverse geocode a coordinate. Results carry WGS84 lat/lon.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 4475+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `pdok_nl_search(q, type?, rows?)` — free-text geocoding ("Dam 1 Amsterdam", "1012NP 20"); returns display name, type, postcode, municipality, province, lat/lon.
- `pdok_nl_lookup(id)` — the full record for an id returned by search.
- `pdok_nl_reverse(lat, lon, type?, rows?)` — nearest address (or other type) to a coordinate, with distance in metres.

## Auth

Keyless.

## Data sources

- Kadaster / PDOK, Locatieserver (BAG addresses, administrative boundaries, parcels). Open data, live queries only; nothing is stored.

Coordinates inside the Netherlands only. `type` values: adres, weg, woonplaats, gemeente, provincie, postcode, perceel, appartementsrecht, waterschapsgrens, wijk, buurt.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "pdok-nl": {
      "url": "https://gateway.pipeworx.io/pdok-nl/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/pdok-nl/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/pdok-nl/mcp?meta=1` lists this pack's tools plus **up to 48 shared Pipeworx tools** (48 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/pdok-nl/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 4475+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/pdok_nl_search \
  -H 'Content-Type: application/json' \
  -d '{"q":"Dam 1 Amsterdam","rows":3}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/pdok_nl_search`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-pdok-nl` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/pdok-nl/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "pdok-nl": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-pdok-nl"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Pdok Nl data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
