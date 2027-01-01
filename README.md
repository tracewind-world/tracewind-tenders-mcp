# Tracewind Global Public CCTV & Security Tenders MCP

Read-only, zero-auth **Streamable HTTP** MCP server for daily public-sector CCTV, video surveillance, body-worn camera (BWC), ALPR/ANPR, video analytics, and digital-evidence procurement notices across the United States, Europe (EU 27 + UK), Canada, Australia, and Singapore.

## Endpoints

- **MCP Endpoint (Streamable HTTP):** `https://tracewind.world/mcp`
- **MCP Discovery JSON:** `https://tracewind.world/.well-known/mcp.json`
- **ARD AI Catalog:** `https://tracewind.world/.well-known/ai-catalog.json`
- **MCP Server Card:** `https://tracewind.world/.well-known/mcp-server-card.json`
- **Documentation:** `https://tracewind.world/tenders/mcp/`
- **Website:** `https://tracewind.world/tenders/`

## RSS 2.0 & JSON Feeds

- Global (EN): `https://tracewind.world/tenders/feed.xml`
- Global (ZH): `https://tracewind.world/tenders/zh/feed.xml`
- Regional feeds:
  - US: `https://tracewind.world/tenders/us/feed.xml`
  - EU/UK: `https://tracewind.world/tenders/eu/feed.xml`
  - Canada: `https://tracewind.world/tenders/ca/feed.xml`
  - Australia: `https://tracewind.world/tenders/au/feed.xml`
  - Singapore: `https://tracewind.world/tenders/sg/feed.xml`
- JSON Feed 1.1: `https://tracewind.world/tenders/feed.json`

## Tools (Read-Only)

- `list_regions` — List supported regions and official procurement portals.
- `search_tenders` — Search public tenders by keyword, region, country, or stage.
- `get_latest_tenders` — Fetch the most recently updated public tender notices.
- `get_tender` — Retrieve full details for a single tender notice.
- `get_tender_stats` — View summary statistics across regions and stages.

## Quick Setup

### Claude Code

```bash
claude mcp add --transport http tracewind-tenders https://tracewind.world/mcp
```

### Cursor / MCP Client Config

```json
{
  "mcpServers": {
    "tracewind-tenders": {
      "url": "https://tracewind.world/mcp"
    }
  }
}
```

## License

Apache License 2.0 — see [LICENSE](./LICENSE).
