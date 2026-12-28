# Nudger MCP server

[![Nudger MCP connector](https://glama.ai/mcp/connectors/fr.nudger/nudger/badges/score.svg)](https://glama.ai/mcp/connectors/fr.nudger/nudger)

<img src="assets/logo.png" alt="Nudger" width="96" align="right">

[Nudger](https://nudger.fr) is a French product comparison site that rates products by their
environmental impact. Its public MCP server lets your AI assistant answer "which one should I
buy?" with Nudger's data:

- the **ImpactScore** out of 20 and the product's rank in its category;
- the EU **EPREL energy class** and technical attributes;
- **new, used and refurbished offers**, price history and buying advice.

Free and read-only, with no account or API key. The assistant never buys anything for you.

| | |
|---|---|
| Endpoint | `https://mcp.nudger.fr/mcp` (Streamable HTTP) |
| Authentication | None |
| Language of results | French |
| Market | France |
| Install guide (French) | https://nudger.fr/assistant-ia |

This repository holds the install manifests and documentation of the hosted server. The server's
source code is in the [open4goods monorepo](https://github.com/open4good/open4goods/tree/main/mcp-server)
([ADR 0022](https://github.com/open4good/open4goods/blob/main/docs/adr/0022-public-mcp-server.md)).

## Tools

| Tool | What it answers |
|---|---|
| `list_categories` | Categories that carry an ImpactScore, with their sub-categories. Called first |
| `search_products` | Products of a category ranked by ImpactScore or price, with technical filters, or a site-wide text search |
| `get_product` | ImpactScore and criteria, energy class, attributes, new and used offers, price trend |
| `compare_products` | 2 or 3 products side by side |
| `find_used_alternatives` | Used and refurbished offers of a product, and the saving against new |
| `find_better_alternatives` | Higher-rated products of the same category and comparable use (size, price) |
| `price_advice` | Current price against its history |
| `explain_impact_score` | Methodology, criteria weights and position levels of a category |
| `get_category_stats` | Product counts, new price quartiles and ImpactScore distribution of a category |
| `list_category_filters` | Technical filters of a category, with units and observed values |

All tools are read-only (`readOnlyHint`).

Covered categories: TVs, ovens, smartphones, dishwashers, washing machines, refrigerators, wine
coolers, air conditioners and freezers. Outside these, the tools say that Nudger does not rate the
product instead of inventing a score.

## Install

Each address ends with `?client=<name>`. It only counts merchant clicks per assistant. It does
not identify you.

### Claude (claude.ai, desktop and mobile)

[Add from the Claude directory](https://claude.ai/directory/nudger).

Or as a custom connector: Customize > Connectors > + Add > Add custom connector. Name `Nudger`, URL
`https://mcp.nudger.fr/mcp?client=claude`, authentication: none.

### Claude Code

```bash
claude mcp add --transport http --scope user nudger "https://mcp.nudger.fr/mcp?client=claude"
```

### ChatGPT

On chatgpt.com, open Plugins > + > Add custom MCP server. Name `Nudger`, connection
`https://mcp.nudger.fr/mcp?client=chatgpt`, no authentication.

### Le Chat (Mistral AI)

Connectors > Add a connector > Custom MCP connector. Name `Nudger`, server URL
`https://mcp.nudger.fr/mcp?client=mistral`.

### Cursor

[Add to Cursor](https://nudger.fr/assistant-ia), or add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "nudger": {
      "url": "https://mcp.nudger.fr/mcp?client=cursor"
    }
  }
}
```

### VS Code (GitHub Copilot)

Run `MCP: Add Server`, choose HTTP, paste `https://mcp.nudger.fr/mcp?client=vscode` and name it
`nudger`. Or add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "nudger": {
      "type": "http",
      "url": "https://mcp.nudger.fr/mcp?client=vscode"
    }
  }
}
```

### Codex CLI

```bash
codex mcp add nudger --url "https://mcp.nudger.fr/mcp?client=codex"
```

### Gemini CLI

```bash
gemini extensions install https://github.com/open4good/nudger-mcp
```

Or: `gemini mcp add --transport http -s user nudger "https://mcp.nudger.fr/mcp?client=gemini"`.

### Cline

See [llms-install.md](llms-install.md).

### Any other client

Add a remote MCP server over Streamable HTTP at `https://mcp.nudger.fr/mcp`, without
authentication.

## Example questions

- « Quel lave-linge à moins de 600 € a le meilleur Impact Score ? »
- « Compare ces deux téléviseurs. »
- « Ce réfrigérateur existe-t-il en reconditionné, et combien j'économise ? »
- « Comment est calculé l'Impact Score des lave-vaisselle ? »

## Ranking, links and privacy

- Products are ranked by ImpactScore or by price, never by commission.
- Merchant links are affiliate links: Nudger may earn a commission at no extra cost to you. Every
  result that holds links says so.
- The server logs the tool name and the product or category, never the text you type. See the
  [privacy policy](https://nudger.fr/politique-confidentialite).

## Support

Open an issue in this repository, or use the contact page of [nudger.fr](https://nudger.fr).

## License

The manifests and documentation in this repository are under the [MIT License](LICENSE). The
server's source code keeps the license of the
[open4goods repository](https://github.com/open4good/open4goods).

---

**En français :** Nudger dans votre assistant IA. Le guide d'installation complet, assistant par
assistant, est sur https://nudger.fr/assistant-ia.
