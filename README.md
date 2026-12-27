# Dingyuejia AI Subscription Pricing MCP

[![Listed on MCPMails](https://mcpmails.com/directory/badge/dingyuejia.svg)](https://mcpmails.com/directory/dingyuejia)

A free, read-only remote MCP server for comparing AI subscription prices (ChatGPT, Claude, Gemini, Grok, Cursor and more). It lists tracked plans, third-party merchant quotes, vendor risk levels and recorded price history from [Dingyuejia (订阅家)](https://dingyuejia.com). Every result links back to the plan page or merchant page on dingyuejia.com.

![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-2ea44f) ![License](https://img.shields.io/badge/license-MIT-blue) ![Auth](https://img.shields.io/badge/auth-none-lightgrey) ![Read-only](https://img.shields.io/badge/access-read--only-lightgrey)

**Remote URL:** `https://dingyuejia.com/api/mcp` (Streamable HTTP, no API key)

中文简介：订阅家（dingyuejia.com）是 AI 订阅套餐比价站。这个 MCP 让 AI 助手查询已收录套餐、商家报价、库存、更新时间、商家风险等级和价格历史，并返回订阅家上的套餐页、商家页链接。只读，无需密钥，按 IP 限流。说明页：<https://dingyuejia.com/mcp/prices>

## Connect

Claude Code:

```bash
claude mcp add --transport http dingyuejia-pricing https://dingyuejia.com/api/mcp
```

Claude Desktop (`claude_desktop_config.json`), or any client that only supports stdio, through `mcp-remote`:

```json
{
  "mcpServers": {
    "dingyuejia-pricing": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://dingyuejia.com/api/mcp"]
    }
  }
}
```

Cursor (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "dingyuejia-pricing": { "url": "https://dingyuejia.com/api/mcp" }
  }
}
```

VS Code (`.vscode/mcp.json`):

```json
{
  "servers": {
    "dingyuejia-pricing": { "type": "http", "url": "https://dingyuejia.com/api/mcp" }
  }
}
```

Windsurf (`~/.codeium/windsurf/mcp_config.json`):

```json
{
  "mcpServers": {
    "dingyuejia-pricing": { "serverUrl": "https://dingyuejia.com/api/mcp" }
  }
}
```

## Tools

| Tool | Arguments | What it returns |
| --- | --- | --- |
| `list_ai_plans` | `query?` | Tracked plans with slug, billing period, official reference price and plan page link. |
| `get_plan_prices` | `slug`, `rechargeType?`, `limit?` | Merchant quotes for one plan: amount, currency, recharge type, stock, verification time, vendor risk level, merchant page link. |
| `get_price_history` | `slug`, `days?` (1-90) | Recorded price observations for a plan, keyed by offer ID. |
| `list_vendors_for_plan` | `slug`, `maxRisk?`, `rechargeType?`, `currency?`, `inStockOnly?`, `sortBy?` (`price` or `speed`), `limit?` | One row per merchant with its best quote under the filters, risk level and merchant page link. |
| `get_vendor` | `slug`, `limit?` | One merchant: risk level and note, payment methods, current quotes across plans, merchant page link. |
| `compare_plans` | `slugs` (2-5) | Official reference price and the cheapest current CNY quote for each plan, side by side. |

Get plan slugs from `list_ai_plans` and merchant slugs from `get_plan_prices` or `list_vendors_for_plan`.

## Example questions

- "What Claude plans does Dingyuejia track, monthly or yearly?"
- "Compare ChatGPT Plus quotes and show stock and last verification time."
- "Which low-risk merchants sell ChatGPT Plus, fastest delivery first?"
- "Tell me about this merchant and what it sells."
- "What is the cheapest current price for Claude Pro vs ChatGPT Plus?"

Quick test:

```bash
curl -s https://dingyuejia.com/api/mcp \
  -H 'content-type: application/json' -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"list_ai_plans","arguments":{"query":"claude"}}}'
```

## Notes

- Stateless Streamable HTTP with JSON responses. `GET` returns 405.
- Per-IP rate limit (HTTP 429 when exceeded). Please do not poll at high frequency.
- Read-only. No purchase, account or user-data tools.
- Merchant quotes are third-party listings, not official provider prices and not endorsements. Quotes are not converted between currencies, and only quotes verified within 72 hours count toward a current minimum. Risk levels are the site's own assessment from public information. See the [methodology](https://dingyuejia.com/methodology).
- The server runs inside the Dingyuejia website; this repository holds documentation and registry metadata only.

More: [dingyuejia.com](https://dingyuejia.com) · [MCP page](https://dingyuejia.com/mcp/prices)

## License

MIT
