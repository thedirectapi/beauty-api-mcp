<img src="assets/beauty.png" width="88" alt="The Beauty API">

# The Beauty API for MCP

Connect your AI assistant to [The Beauty API](https://thebeautyapi.com) to search skincare and cosmetics, compare formulas and look up products by barcode. The Model Context Protocol (MCP) lets your assistant query the catalogue directly as you work.

[API documentation](https://thebeautyapi.com/docs) · [Account dashboard](https://thebeautyapi.com/dashboard) · [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.thebeautyapi%2Fbeauty)

## Connect GitHub Copilot in VS Code

You’ll need a Beauty API account with an active API key. Requests count towards the selected key’s usage. Barcode lookup requires barcode access.

1. In your workspace, copy [mcp.json](mcp.json) to `.vscode/mcp.json`. If you already have a configuration, add just the `beauty` entry under `servers`.
2. Open the Command Palette, run **MCP: List Servers**, select **beauty** and choose **Start**. Check the server address before trusting it.
3. When prompted, sign in to The Beauty API, select the key you want to use and approve read access. Keep your key out of the configuration and chat.
4. In Copilot Chat, enable the Beauty API tools in the tool picker and try a prompt below.

```json
{
  "servers": {
    "beauty": {
      "type": "http",
      "url": "https://mcp.thebeautyapi.com/mcp"
    }
  }
}
```

For other clients that support Streamable HTTP and OAuth, add `https://mcp.thebeautyapi.com/mcp` as a remote server. The service is hosted by The Direct API. There’s no local server to install.

## Try it

- **Build a product card.** “Find CeraVe cleansers. Show three results with their exact names, product IDs and image links where available.”
- **Compare formulas.** “Find niacinamide in the ingredient catalogue. Use its ID to find two products that contain it, then compare their ingredient lists.”
- **Match a barcode.** “Look up barcode 769915195941 with full details. Show the brand, product name, size and pack count where available.”

## Get reliable matches

Search can return several sizes or shades. Use the product ID to retrieve the exact record before displaying its formula. For kits, keep each component’s ingredients separate. If a list is missing, treat it as unknown.

| Task | Tools |
| --- | --- |
| Find products by name, brand or ingredient | `search_products`, `filter_products` |
| Retrieve a formula or compare up to 10 products | `get_product`, `get_products` |
| Resolve an ingredient name to an ID and read its details | `search_ingredients`, `get_ingredient` |
| Match a retail barcode to a product | `lookup_barcode` |

## Manage access

If catalogue queries ask for authorization, reconnect using the intended account and key. You can disconnect an assistant from your [dashboard](https://thebeautyapi.com/dashboard).

[VS Code setup guide](https://code.visualstudio.com/docs/agent-customization/mcp-servers) · [Privacy policy](https://thebeautyapi.com/privacy) · [Service terms](https://thebeautyapi.com/terms) · [The Direct API](https://thedirectapi.com)
