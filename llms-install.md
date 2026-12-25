# Installing the ReceiptEdit MCP server

ReceiptEdit is a hosted MCP server. There is nothing to clone, build or run: you only add its URL to the client's MCP settings.

- Endpoint: `https://receiptedit.com/api/mcp`
- Transport: Streamable HTTP
- Sign-in: none needed. Without a key a network can make 5 documents a day; tax lookups are not limited the same way.
- Optional key: a free key from https://receiptedit.com/developers raises the limit to 300 documents a month. Send it as the header `Authorization: Bearer <key>`.

## Cline

Open the MCP Servers panel, choose "Configure MCP Servers" and add this entry to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "receiptedit": {
      "type": "streamableHttp",
      "url": "https://receiptedit.com/api/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

With an API key, add a headers block:

```json
{
  "mcpServers": {
    "receiptedit": {
      "type": "streamableHttp",
      "url": "https://receiptedit.com/api/mcp",
      "headers": { "Authorization": "Bearer YOUR_RECEIPTEDIT_KEY" },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Do not ask the user for a key unless they want more than 5 documents a day. Everything works without one.

## Check that it works

Ask: "What is the sales tax for ZIP 98101?" The `get_zip_sales_tax` tool should answer with the combined rate and its parts.

Then: "Make a receipt from Northwind Studio for 2 hours of design at $85 with 8.25% tax." The `create_receipt` tool returns a PDF link that stays valid for 24 hours.

## Tools

`get_state_sales_tax`, `get_zip_sales_tax`, `get_tax_rate`, `calculate_sales_tax`, `list_document_layouts`, `calculate_document_totals`, `create_invoice`, `create_receipt`, `validate_einvoice`.

Support: hello@receiptedit.com
