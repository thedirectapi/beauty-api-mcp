<img src="assets/beauty.png" width="88" alt="The Beauty API">

# The Beauty API for MCP

Connect your AI assistant to [The Beauty API](https://thebeautyapi.com) to search skincare and cosmetics, compare formulas and look up products by barcode. The Model Context Protocol (MCP) lets your assistant query the catalogue directly as you work.

[API documentation](https://thebeautyapi.com/docs) · [Account dashboard](https://thebeautyapi.com/dashboard) · [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.thebeautyapi%2Fbeauty)

## Before you connect

You’ll need a [Beauty API account](https://thebeautyapi.com) with an active API key. Sign in before your assistant can list or use the tools. Catalogue requests count towards the selected key’s usage. Barcode lookup requires barcode access.

## Connect Cursor

The Cursor plugin includes six skills and a connection to [The Beauty API](https://thebeautyapi.com). You can try it from a local checkout with Cursor CLI.

```sh
git clone https://github.com/thedirectapi/beauty-api-mcp.git
cursor-agent --plugin-dir ./beauty-api-mcp
```

In Cursor CLI, run `/mcp list`, select **Beauty (plugin)**, then choose **Manage Server** and **Login**. In the browser, sign in to The Beauty API and select your API key. Approve read access to catalogue data and connection status. Keep the key in your account and out of chat.

Try asking “Look up barcode 769915195941 and show me the product name and brand.” You can also ask Cursor to build a product search or filter products by ingredient.

[Service terms](https://thebeautyapi.com/terms) · [Privacy policy](https://thebeautyapi.com/privacy) · [Support](mailto:support@thedirectapi.com)

## Connect Gemini CLI

Install the extension from The Direct API’s GitHub repository in your terminal.

```sh
gemini extensions install https://github.com/thedirectapi/beauty-api-mcp
```

Start a new Gemini CLI session and run `/mcp auth beauty`. In your browser, sign in to [The Beauty API](https://thebeautyapi.com), select your key and approve read access to your catalogue and account status. Return to Gemini CLI and run `/mcp list` to check the connection.

Try asking “Find CeraVe cleansers and show me their product IDs.” The extension includes six skills for product search, formula details, ingredient filters, catalogue matching, ingredient research and troubleshooting. Your Gemini credentials and your Beauty API key stay separate.

## Connect GitHub Copilot in VS Code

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
