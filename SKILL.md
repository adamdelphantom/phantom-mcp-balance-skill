---
name: wallet-balances
description: "Use when the user asks to check wallet balances, view portfolio, see token holdings, or asks 'what's in my wallet'. Also trigger for 'check balance', 'show my tokens', 'how much SOL do I have'."
user-invocable: true
tools: mcp__phantom-mcp__get_connection_status, mcp__phantom-mcp__get_wallet_addresses, mcp__phantom-mcp__get_token_balances
---

# Phantom Wallet Balances

Display token balances held in the user's Phantom wallet across all supported chains.

## Step 1: Parse Input

Check `$ARGUMENTS` for an optional network filter.

Supported network names: `solana`, `ethereum`, `base`, `polygon`, `arbitrum`, `monad`, `bitcoin`, `sui`.

- If an argument matches a supported network (case-insensitive), use it as the `networks` filter.
- Multiple networks can be comma-separated (e.g., `solana,ethereum`).
- If no argument or `all`, fetch all networks (omit the `networks` parameter).
- If the argument doesn't match any network, inform the user of valid options and stop.

## Step 2: Check MCP Server & Wallet Connection

First, verify the Phantom MCP server is available by calling `mcp__phantom-mcp__get_connection_status`.

If the tool call fails with an error indicating the tool is not found, unavailable, or the MCP server is not running, inform the user:

> **Phantom MCP server not configured.**
>
> This skill requires the `phantom-mcp` server. To set it up:
>
> 1. **Get Portal credentials** — Create an app at [portal.phantom.app](https://portal.phantom.app) to get your `APP_ID` and `APP_SECRET`
> 2. **Install the MCP server** — Add the following to your Claude Code MCP config (`~/.claude/mcp.json` or project `.mcp.json`):
>    ```json
>    {
>      "mcpServers": {
>        "phantom-mcp": {
>          "command": "npx",
>          "args": ["-y", "phantom-mcp"],
>          "env": {
>            "PHANTOM_APP_ID": "your-app-id",
>            "PHANTOM_APP_SECRET": "your-app-secret"
>          }
>        }
>      }
>    }
>    ```
> 3. **Restart Claude Code** to load the new MCP server
> 4. Re-run `/wallet-balances`

Stop execution.

If the tool call succeeds, proceed with the connection check:

- If `connected: true`, proceed to Step 3.
- If `connected: false`, call `mcp__phantom-mcp__get_wallet_addresses` to trigger the Phantom Connect browser sign-in flow.
- If still not connected after sign-in attempt, inform the user:
  > **Phantom wallet connection required.**
  >
  > To get started:
  > 1. Visit [phantom.app](https://phantom.app) and create a wallet (browser extension, mobile app, or embedded wallet)
  > 2. If using the Phantom MCP server, you'll need to set up a **Phantom Portal** app at [portal.phantom.app](https://portal.phantom.app) to get your `APP_ID` and `APP_SECRET` for the MCP server configuration
  > 3. Once configured, re-run `/wallet-balances` and complete the sign-in via Google, Apple, or your Phantom wallet
  >
  > See the [Phantom MCP docs](https://github.com/nicholasoxford/phantom-mcp) for setup instructions.

  Stop execution.

## Step 3: Get Wallet Addresses

Call `mcp__phantom-mcp__get_wallet_addresses`.

Save the addresses for display. Note each `addressType` (solana, ethereum, bitcoin, sui) and its `address`.

Display the wallet addresses grouped by chain:

```
Wallet Addresses
----------------
Solana:   <address>
Ethereum: <address>
Bitcoin:  <address>
Sui:      <address>
```

Only show address types that are present in the response. Do NOT display any internal IDs such as `orgId`, `userId`, `sessionId`, or similar metadata from the API response.

## Step 4: Fetch Token Balances

Call `mcp__phantom-mcp__get_token_balances` with the `networks` parameter if a filter was specified in Step 1. Omit `networks` to fetch all chains.

## Step 5: Format & Display Balances

From the response `items` array:

1. **Filter out spam** — exclude any token where `spamStatus` is `"SPAM"`.
2. **Group by network** — parse the `caip19` field to determine the chain. Common prefixes:
   - `solana:` → Solana
   - `eip155:1/` → Ethereum
   - `eip155:8453/` → Base
   - `eip155:137/` → Polygon
   - `eip155:42161/` → Arbitrum
   - `bip122:` → Bitcoin
   - `sui:` → Sui
   - `slip44:501` → Solana (native SOL)
   - `slip44:60` → Ethereum (native ETH)
   - `slip44:0` → Bitcoin (native BTC)
3. **Calculate USD values** — for each token: `usdValue = totalQuantity * price.price` (if `price` exists).
4. **Track portfolio total** — sum all USD values.

Display balances grouped by network. Within each group, sort by USD value descending. Format:

```
Solana
------
Token          Balance        USD Value      24h Change
SOL            12.500         $1,875.00      +2.3%
USDC           500.000        $500.00        +0.01%

Ethereum
--------
Token          Balance        USD Value      24h Change
ETH            1.200          $3,840.00      -1.2%

===================================================
Portfolio Total: $6,215.00
```

Formatting rules:
- Right-align numeric columns.
- Show 24h change with `+`/`-` prefix and `%` suffix. If `priceChange24h` is unavailable, show `—`.
- If a token has no `price` data, show `—` for USD Value and 24h Change.
- If a token has zero balance (totalQuantity is 0 or effectively 0), skip it entirely — do not display it.
- Truncate token names longer than 14 characters.

## Step 6: Handle Edge Cases

| Situation | Response |
|-----------|----------|
| Phantom MCP tools not found | Show MCP server setup instructions (Step 2) |
| Wallet not connected and sign-in fails | Show connection error, suggest retrying |
| No tokens found (empty or all spam) | "No token balances found for this wallet." |
| Network filter returns no results or all tokens have zero balance | "No balances found on [network]. Try `/wallet-balances` to see all chains." |
| API or network error | Show the error message, suggest retrying |

Never retry failed calls automatically — let the user decide.
