# Gravia for Cursor

Read-only Polymarket data from [Gravia](https://gravia.trade) inside Cursor: search markets,
get odds, volume and liquidity, rank top wallets by P&L, ROI or volume, and look up any public
wallet's P&L, win rate, positions and activity.

- MCP server: `https://gravia.trade/mcp` (Streamable HTTP, no authentication)
- Docs: https://docs.gravia.trade/mcp-docs

## Tools
| Tool | What it does |
|---|---|
| `search_markets` | Find Polymarket markets and events by topic |
| `get_market` | Odds, volume, liquidity and status for one market |
| `get_top_traders` | Wallet leaderboard by P&L, ROI or volume over a time window |
| `get_wallet_overview` | Lifetime P&L, volume, fees, win rate and categories for a wallet |
| `get_wallet_positions` | A wallet's positions, one page at a time |
| `get_wallet_activity` | A wallet's recent public activity |

## Example prompts
- Top five Polymarket wallets by profit over the last 30 days
- Bitcoin prediction markets and their current odds
- Lifetime stats for wallet 0x… and its three largest open positions

## Support

* Discord: https://discord.gg/gravia 
* Privacy: https://gravia.trade/privacy
* Terms: https://gravia.trade/terms
