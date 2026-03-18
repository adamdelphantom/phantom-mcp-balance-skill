# Phantom MCP Balance Skill

A [Claude Code](https://claude.ai/claude-code) skill that displays token balances from your [Phantom](https://phantom.app) wallet across all supported chains (Solana, Ethereum, Base, Polygon, Arbitrum, Bitcoin, Sui, Monad).

## Prerequisites

- [Claude Code](https://claude.ai/claude-code) installed
- [Phantom MCP server](https://github.com/nicholasoxford/phantom-mcp) configured with your Portal credentials

### Setting up the Phantom MCP Server

1. Create an app at [portal.phantom.app](https://portal.phantom.app) to get your `APP_ID` and `APP_SECRET`
2. Add to your Claude Code MCP config (`~/.claude/mcp.json`):

```json
{
  "mcpServers": {
    "phantom-mcp": {
      "command": "npx",
      "args": ["-y", "phantom-mcp"],
      "env": {
        "PHANTOM_APP_ID": "your-app-id",
        "PHANTOM_APP_SECRET": "your-app-secret"
      }
    }
  }
}
```

3. Restart Claude Code

## Installation

Add this skill to your Claude Code skills directory:

```bash
cd ~/.claude/skills
git clone https://github.com/gutterbacon/phantom-mcp-balance-skill.git wallet-balances
```

## Usage

```
/wallet-balances              # Show all balances across all chains
/wallet-balances solana       # Filter to Solana only
/wallet-balances ethereum,base # Filter to multiple chains
```

## Features

- Displays wallet addresses and token balances grouped by chain
- Calculates USD values and 24h price changes
- Filters out spam tokens and zero balances
- Guides new users through Phantom wallet setup and MCP server configuration
- Handles all failure states with actionable recovery instructions

## Supported Networks

Solana, Ethereum, Base, Polygon, Arbitrum, Bitcoin, Sui, Monad
