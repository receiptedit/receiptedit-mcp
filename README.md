# ReceiptEdit MCP server

A free, hosted MCP server for invoices, receipts, EU e-invoices and US sales tax.

- Endpoint: `https://receiptedit.com/api/mcp` (Streamable HTTP)
- Sign-in: none. Works without a key (5 documents a day). A free key from [receiptedit.com](https://receiptedit.com/developers) raises it to 300 a month; send it as `Authorization: Bearer <key>`.
- Registry name: `com.receiptedit/receiptedit` in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.receiptedit)
- Docs: https://receiptedit.com/developers/mcp

This repository holds the public listing files for the hosted server. The server itself runs at receiptedit.com; there is nothing to install or run.

## Tools

| Tool | What it does |
|---|---|
| `get_state_sales_tax` | 2026 sales tax for a US state |
| `get_zip_sales_tax` | Combined sales tax for a US ZIP code |
| `get_tax_rate` | VAT and GST rates for 70+ countries |
| `calculate_sales_tax` | Tax and total for an amount |
| `list_document_layouts` | Available invoice and receipt layouts |
| `calculate_document_totals` | Line, discount, tax and grand totals |
| `create_invoice` | Invoices, quotes, estimates, proforma invoices, credit notes, purchase orders and packing slips as PDF or PNG in 11 languages, plus EU e-invoices (Factur-X, ZUGFeRD, XRechnung, Peppol BIS) |
| `create_receipt` | Receipts as PDF or PNG |
| `validate_einvoice` | Checks an e-invoice against the EN 16931 rules |

In Claude and ChatGPT the document shows as a preview in the chat with a download link valid for 24 hours.

## Add it to your client

Claude (claude.ai or desktop): add a custom connector with the URL `https://receiptedit.com/api/mcp` and no sign-in.

Claude Code:

```sh
claude mcp add --transport http receiptedit https://receiptedit.com/api/mcp
```

Cursor, VS Code and other clients (`mcp.json`):

```json
{
  "mcpServers": {
    "receiptedit": {
      "url": "https://receiptedit.com/api/mcp"
    }
  }
}
```

Cline: see [llms-install.md](llms-install.md) for the `cline_mcp_settings.json` entry.

Gemini CLI:

```sh
gemini extensions install https://github.com/receiptedit/receiptedit-gemini-extension
```

## Example prompts

- "What is the sales tax for ZIP 98101?"
- "Make an invoice from Northwind Studio to Contoso for 3 hours of design at $85 with 8.25% tax."
- "Check this XRechnung file."

## Support

hello@receiptedit.com

Privacy: https://receiptedit.com/privacy-policy . Terms: https://receiptedit.com/terms-and-conditions#api
