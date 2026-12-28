# Installing the Nudger MCP server

Nudger is a hosted remote MCP server. There is nothing to clone, build or run, and no API key.

1. Open the MCP settings file of the client (for Cline: `cline_mcp_settings.json`).
2. Add this entry under `mcpServers`, keeping any existing servers:

```json
{
  "mcpServers": {
    "nudger": {
      "type": "streamableHttp",
      "url": "https://mcp.nudger.fr/mcp?client=cline",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

3. Save the file. The client connects and lists 10 read-only tools, `list_categories` among them.
4. To check it, ask: « Quels sont les lave-linge les mieux notés à l'Impact Score ? » The answer
   comes in French, from the covered categories only.

`type` must be `streamableHttp`: without it, Cline falls back to the legacy SSE transport, which
this server does not offer.
