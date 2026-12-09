# SpreadLayer — Zero-Auth Remote MCP & Dual-Format DeFi Terminal

[![SpreadLayer MCP server](https://glama.ai/mcp/servers/ticklayer/spreadlayer/badge)](https://glama.ai/mcp/servers/ticklayer/spreadlayer)

Browse tools, inspect the quality score, or test SpreadLayer online with MCP Inspector on its [Glama MCP Server listing](https://glama.ai/mcp/servers/ticklayer/spreadlayer).

**Live Terminal:** [https://spreadlayer.com](https://spreadlayer.com) · **Remote MCP:** `https://spreadlayer.com/mcp` · **Agent Index:** [llms.txt](https://spreadlayer.com/llms.txt) · **Skill:** [skill.md](https://spreadlayer.com/skill.md)

Real-time perpetual funding arbitrage, CEX/DEX spot spreads, multi-pool DEX liquidity & slippage clips, cross-chain bridge quotes, and quality-gated DeFi yields across **3,556+ canonical routes** plus infinite on-demand contract and bridge-size lookups — served from the Cloudflare edge in sub-50ms with zero authentication required.

- **Zero-Auth Remote MCP (`POST /mcp`)**: Stateless Streamable HTTP JSON-RPC 2.0 (`protocolVersion: "2025-03-26"`), 5 read-only tools, no API key or OAuth required.
- **Native `Accept: text/markdown`**: Every HTML route also returns clean Markdown with typed numeric YAML frontmatter, JSON-LD `@graph` parity, and `ETag` / `304 Not Modified` polling (~60–80% fewer tokens than HTML).

---

## Quick Start: Remote MCP

### Claude Code
```bash
claude mcp add --transport http spreadlayer https://spreadlayer.com/mcp
```

### Cursor (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "spreadlayer": {
      "url": "https://spreadlayer.com/mcp"
    }
  }
}
```

### Codex (`~/.codex/config.toml`)
```toml
[mcp_servers.spreadlayer]
url = "https://spreadlayer.com/mcp"
```

### Antigravity (`mcp_config.json`)
```json
{
  "mcpServers": {
    "spreadlayer": {
      "serverUrl": "https://spreadlayer.com/mcp"
    }
  }
}
```

### Install the Agent Skill (`skills.sh`)
```bash
npx skills add ticklayer/spreadlayer
```

---

## Direct CLI / `curl` Demos

### 1. Call Remote MCP (JSON-RPC 2.0)
```bash
curl -sS -X POST "https://spreadlayer.com/mcp" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_perp_arb","arguments":{"symbol":"BTC"}}}'
```

### 2. Fetch Dual-Format Markdown via `Accept: text/markdown`
```bash
# Top cross-venue perpetual funding arbitrage opportunities
curl -sS -H "Accept: text/markdown" https://spreadlayer.com/perps/funding-arb

# Specific venue pair funding spread
curl -sS -H "Accept: text/markdown" https://spreadlayer.com/arb/btc/hyperliquid-vs-lighter

# On-demand bridge quote with custom USD size
curl -sS -H "Accept: text/markdown" "https://spreadlayer.com/bridge/ethereum-to-arbitrum/usdc?amount=25000"

# Explicit query-string Markdown override
curl -sS "https://spreadlayer.com/spot/btc-usd?format=md"
```

---

## MCP Tools Reference

All 5 tools are read-only and return Markdown content alongside typed `structuredContent`.

| Tool | Required Args | Optional Args | Description |
| :--- | :--- | :--- | :--- |
| `get_perp_arb` | — | `symbol?: string`, `limit?: number` | Cross-venue perp funding rates, mark-price spreads, and carry APR (Hyperliquid, Lighter, dYdX, Kraken, Binance, Bybit) |
| `get_spot_spread` | `pair: string` | — | CEX/DEX spot bid/ask spread matrix (e.g. `btc-usd`, `eth-usd`, `sol-usdc`) |
| `get_dex_liquidity` | `chain`, `tokenOrAddress` | — | Multi-pool DEX liquidity, price dispersion, slippage clips, and on-demand contract lookup (`solana`, `base`, `arbitrum`, `ethereum`) |
| `get_bridge_quote` | `fromChain`, `toChain`, `asset`, `amountUsd` | — | Cross-chain bridge fees, gas, and ETA across Across, Stargate, Relay, Mayan, and LI.FI |
| `get_yield_carry` | `asset: string` | `chain?: string` | Quality-gated DeFi yield pools (TVL >= $1M) and cash-and-carry net spread delta |

---

## Key Route Families (`Accept: text/markdown` or `?format=md`)

- **Hubs:** `/`, `/perps`, `/perps/funding-arb`, `/perps/negative-funding`, `/perps/oi-leaders`, `/spot`, `/dex`, `/dex/:chain/trending`, `/bridge`, `/yield`, `/compare`
- **Perps & Funding Arb:** `/perps/:symbol`, `/arb/:symbol/:venueA-vs-:venueB`
- **Spot Spreads:** `/spot/:pair`, `/spot/cex-vs-dex/:symbol`
- **DEX Liquidity & On-Demand Contracts:** `/dex/:chain/:tokenOrAddress`
- **Cross-Chain Bridges:** `/bridge/:from-to-:to/:asset?amount=<usd>`
- **DeFi Yields:** `/yield/:asset`, `/yield/:chain/:asset`
- **Discovery:** `/llms.txt`, `/llms-full.txt`, `/skill.md`, `/sitemap.xml`

---

## Sibling Terminal

- **[SkewLayer](https://skewlayer.com)** ([`ticklayer/skewlayer`](https://github.com/ticklayer/skewlayer)) — Real-time prediction market arbitrage, Dutch books, stale quotes, settlement-rule diffs, and Brier calibration across Kalshi, Polymarket, and Opinion.

## License

MIT — see [LICENSE](./LICENSE).
