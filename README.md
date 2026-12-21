# PeerSpot MCP Server

The official [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server for [PeerSpot](https://www.peerspot.com), the B2B enterprise technology review platform.

It gives AI assistants read-only access to PeerSpot's published software reviews and research: product ratings, user reviews, category rankings, product comparisons and PDF reports. Ask about enterprise software in plain language. Product, vendor and category names are resolved for you, so no IDs or API key are needed.

> This repository holds documentation only. The server is hosted by PeerSpot at `https://www.peerspot.com/mcp`, so there is nothing to install or run.

## Server details

| | |
|---|---|
| **URL** | `https://www.peerspot.com/mcp` |
| **Transport** | Streamable HTTP (stateless) |
| **Authentication** | None |
| **Data** | Already-published review data. No reviewer contact details. Read-only. |
| **Registry name** | `com.peerspot/mcp` ([Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.peerspot)) |

## Tools

| Tool | What it does |
|---|---|
| `fetch_product_reviews` | Published product reviews, filtered by product, date, rating, industry, company size and more |
| `get_product_profile` | A product's rating, AI review summaries, badges, rank and mindshare per category, alternatives, and the products reviewers switched from |
| `list_categories` | The PeerSpot category tree |
| `show_category` | A category's products, ranked with mindshare |
| `compare_products` | 2 to 5 products head to head, with comparison summaries and rank and mindshare in shared categories |
| `get_report` | A download link for the PDF product, category or comparison report |

The server also provides a resource with guidance on analyzing review data.

## Setup

### VS Code (GitHub Copilot)

Add this under the `servers` key (not `mcpServers`) in `.vscode/mcp.json`:

```json
{
  "servers": {
    "peerspot": {
      "type": "http",
      "url": "https://www.peerspot.com/mcp"
    }
  }
}
```

Then open Copilot Chat in **Agent** mode and select the PeerSpot tools.

### Claude Code

```bash
claude mcp add peerspot --transport http https://www.peerspot.com/mcp
```

### Claude.ai / Claude for Work

**Settings → Connectors → Add custom connector**, and paste `https://www.peerspot.com/mcp` as the URL.

### Cursor

Add this under the `mcpServers` key in `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):

```json
{
  "mcpServers": {
    "peerspot": {
      "url": "https://www.peerspot.com/mcp"
    }
  }
}
```

### ChatGPT (Team/Enterprise)

**Settings → Connectors → Create connector**, and paste `https://www.peerspot.com/mcp` as the MCP server URL.

### Other clients

Setup for Claude Desktop, Windsurf, Zed, Cline, Continue and Gemini Enterprise is in the [PeerSpot API documentation](https://www.peerspot.com/public-api-docs#description/introduction).

## Example prompts

- "Compare CrowdStrike Falcon and SentinelOne using PeerSpot"
- "What are the top-rated SIEM products on PeerSpot?"
- "Show recent PeerSpot reviews of Jira from large enterprises"
- "What do PeerSpot reviewers say about Splunk's pricing?"
- "Which products did reviewers switch to from Splunk?"
- "Get the PeerSpot comparison report for Datadog vs Dynatrace"

## Links

- Documentation: https://www.peerspot.com/public-api-docs#description/introduction
- PeerSpot: https://www.peerspot.com
- Support: support@peerspot.com

## License

The files in this repository are licensed under the [MIT License](LICENSE). Use of the PeerSpot MCP server and PeerSpot data is subject to the [PeerSpot Terms of Use](https://www.peerspot.com/tos). "PeerSpot" and the PeerSpot logo are trademarks of PeerSpot Ltd. and are not licensed under the MIT License.
