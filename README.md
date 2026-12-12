# ORIONMarkets.io MCP server

Foreign trade data for your AI assistant: **who imports and exports what**, buyers and suppliers of a product by country, company profiles and reliability checks, market reports and export market search. The data comes from real monthly shipment statistics of the countries we cover.

This is a **remote MCP server**. Nothing to install: add the URL to your assistant and sign in with your ORIONMarkets.io account.

```
https://api.orionmarkets.io/mcp
```

- Transport: Streamable HTTP
- Auth: OAuth 2.1 (sign in with your ORIONMarkets.io account, dynamic client registration), or an API key as `Authorization: Bearer <key>` (My profile → API key)
- Official MCP Registry: `io.orionmarkets/orionmarkets`
- Website and setup guide: https://orionmarkets.io/mcp/
- API docs: https://orionmarkets.io/api/docs/mcp/

## Connect

**Claude** (claude.ai, Desktop): Settings → Connectors → Add custom connector → paste the URL → sign in.

**ChatGPT**: Settings → Apps & Connectors → Advanced → Developer mode → Create → paste the URL, auth OAuth → sign in.

**Cursor** (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "orionmarkets": { "url": "https://api.orionmarkets.io/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "orionmarkets": { "type": "http", "url": "https://api.orionmarkets.io/mcp" }
  }
}
```

**Gemini CLI**:

```
gemini extensions install https://github.com/orionmarkets-io/orionmarkets-mcp
```

**Claude Code**:

```
claude mcp add --transport http orionmarkets https://api.orionmarkets.io/mcp
```

## What you can ask

- "Who buys valves (HS 8481) in Kazakhstan, and from which countries?"
- "Find suppliers of PET film to Uzbekistan and check the top 3."
- "Where should I export frozen fish? Compare the best markets."
- "Check this company: is it an importer or an intermediary, does it still ship?"

## Tools

Free tools never charge. Tools that start with `open_`, and `ask_analyst`, spend one unit of your plan, and only when you ask for that result.

| Area | Tools |
|---|---|
| Products | `find_hs_codes`, `hs_codes_by_country` |
| Suppliers and buyers | `search_suppliers`, `search_buyers`, `open_trade_report`, `save_search`, `list_saved_searches`, `delete_saved_search` |
| Companies | `search_companies`, `get_company_profile`, `open_company_profile`, `check_company`, `check_company_list`, `company_due_diligence`, `company_hs_codes`, `company_counterparts` |
| Markets | `market_report`, `open_market_report`, `find_export_markets`, `open_export_markets`, `export_market_country`, `trade_trends`, `market_reviews`, `get_market_review` |
| Countries | `list_countries`, `country_top_companies` |
| AI analyst | `ask_analyst`, `get_analyst_result`, `list_analyst_reports`, `get_analyst_report` |
| Monitoring | `get_watchlist`, `get_monitoring_events`, `watch_company`, `unwatch_company`, `watch_market` |
| Account | `get_account` |

In hosts that support MCP Apps (Claude, ChatGPT) export markets and supplier/buyer lists are shown as interactive cards.

## Plans

A plan is required for full data: https://orionmarkets.io/pay/tariff/ · Support: support@orionmarkets.io

This repository holds only the public description and client configs; the server itself is hosted by ORIONMarkets.io.
