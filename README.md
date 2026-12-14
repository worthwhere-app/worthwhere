# Worthwhere 哪里值得买

**Before you buy a tokenized US stock on Solana, find out where it's worth buying.**

Built for the CoinGecko API × Superteam "Long Tail" hackathon, **Trading** track.

- Live app: https://worthwhere-app.github.io/worthwhere/
- Demo video: https://youtu.be/ti_MqlhDknk (4K) (previous 1080p demo: [docs/video/worthwhere-demo.mp4](docs/video/worthwhere-demo.mp4))
- License: all rights reserved, see [LICENSE](LICENSE)

![Compare: one stock, every official version, every Solana venue](docs/screenshots/compare.png)

Apple, Nvidia and the S&P 500 now trade on Solana as tokens. But each stock is issued by several firms (xStocks, Ondo, Backpack, Securitize), each version trades in several pools, and lookalike tokens borrow the same ticker. For the same $10,000 the difference between the best and the worst choice is often tens to hundreds of dollars.

Worthwhere lists only the official tokens, asks Jupiter and every Solana pool for each of them at once, and tells you which one gives the most, which one to avoid, and how far each price sits from the real share. Buying and selling are simulated; every quote is real.

| | |
| --- | --- |
| ![Home](docs/screenshots/home.png) | ![Solana board](docs/screenshots/board.png) |
| ![For AI agents](docs/screenshots/agent.png) | |

## How Solana is used

- **Only Solana tokens are compared.** The token list is the official Solana mints of each issuer; lookalikes are excluded by mint address, not by name.
- **Solana venues.** For each token the app finds its Solana pools (Raydium CLMM, Orca, Meteora DLMM, Byreal, ZeroFi and others) and asks Jupiter for a quote restricted to each venue (`swap/v1/quote?dexes=…`), next to Jupiter's own best route and its RFQ market makers (`ultra/v1/order`). The result is the issuer × venue grid on the trade page.
- **Mint accounts.** `getMultipleAccounts` reads each mint's decimals and Token-2022 Scaled UI Amount multiplier, so raw onchain amounts become comparable token amounts. Ordering stops for a token whose multiplier is stale or about to change.
- **Execution path.** A real build would sign the chosen Jupiter transaction with the user's Solana wallet; this contest build simulates the wallet step and records holdings locally.

## How CoinGecko API is used

CoinGecko data is the backbone of every page: which tokens exist, where they trade on Solana, how they moved, and what the reference price is. A scheduled job (`scripts/refresh-data.ts`, hourly) calls the Pro API with a server-side key and publishes `data/market.json`; the browser never sees the key.

| Endpoint | Used for |
| --- | --- |
| `/onchain/networks/solana/tokens/{mint}/pools` | Every Solana pool of each official token: venue, liquidity, 24h volume, price. Drives the venue grid, the Solana board and its KPIs |
| `/onchain/networks/solana/pools/{pool}/ohlcv/hour` | 24 hourly closes of the main pool: sparklines and 24h change |
| `/rwas/markets` | Which US stocks have tokens, and their market context |
| `/rwas/{id}/tickers` | Every venue and issuer trading each stock |
| `/derivatives` | Reference price for ranking (volume-weighted perpetuals with `rwa_id`) |
| `/coins/markets?category=tokenized-stock` | Token-level volume |

CoinGecko is credited wherever its data is shown (board header, home KPIs, footer). Market data provided by [CoinGecko](https://www.coingecko.com/en/api).

## How it works

Three sources, each with one job:

| Source | Job |
| --- | --- |
| CoinGecko API | Which assets to compare, market context for every exchange and chain, and the reference price |
| Jupiter (`lite-api.jup.ag/ultra/v1/order`, no key) | A quote for the amount the user types, for every issuer, plus a separate quote for selling the same tokens back |
| Solana mint accounts (`getMultipleAccounts`) | Each token's decimals and Scaled UI Amount multiplier, so raw onchain amounts become comparable token amounts |

For each comparison:

```text
raw tokens        U = outAmount / 10^decimals
displayed tokens  Q = U × multiplier (the multiplier in effect now, from the mint)
price per token   P = amount / Q
round-trip gap    R = (amount − sell-back USDC) / amount
gap vs. best      (Q_best − Q_i) × reference price
```

- The sell-back request uses the buy response's raw `outAmount`, not a rounded display amount.
- Issuers are ranked by Q. An issuer is shown but never recommended if it needs a whitelist (Securitize), has no sell-back quote, has a round-trip gap above 1%, has no reference price, or sits more than 3% from it. The headline number is the cost of a wrong pick: how many fewer tokens the worst quoted issuer gives than the best eligible one (whitelisted issuers aside), valued at the reference price. Issuers that are not recommended still count here, because a user could still pick them. When that cost is under 0.3% of the amount and every quoted issuer is eligible, the page says any of them is fine. These are project rules, not a judgement on any issuer.
- The round-trip gap comes from two independent quotes. Nothing executes, so it is not a realised loss, and a negative value is not a profit.
- The reference price is the volume-weighted price of the stock's perpetuals on CoinGecko, or CoinGecko's composite token price when there are none. It is not an official exchange price or a redemption value.
- A quote means Jupiter can price the swap. It does not mean a given user's region or account can buy the token, and a token is not the share itself. Each issuer's own terms apply.

## What refreshes when

- **Every comparison:** Jupiter quotes, live from the browser. Quotes expire after 30 seconds.
- **Hourly, best effort:** a scheduled GitHub Action runs `scripts/refresh-data.ts`. It reads CoinGecko with the `COINGECKO_API_KEY` repository secret, reads the mint accounts, and quotes $1K / $10K / $50K for every issuer. The result is `data/market.json`. GitHub can start scheduled runs late or skip them, so pages always show the real collection time; the workflow can also be run by hand from the Actions tab. The key never reaches the browser, the build output or the logs. The home page example uses these hourly quotes; the trade page always asks Jupiter live.
- **If the hourly data is missing:** the page uses the snapshot bundled in `demo-data/market-fallback.json`, says so with its date, and turns simulated ordering off.
- **If the multipliers are older than 3 days, missing, changing within 15 minutes, or changed during a quote:** simulated ordering is off for that token and the page says why.

Mint-account requests retry three times. If they still fail, fresh CoinGecko data is published with conversion metadata absent; affected tokens cannot be ordered. Known multiplier activations pause quotes and simulated orders for 15 minutes before and after the effective time; balance display still uses the applicable multiplier.

## Simulated trading

No wallet is connected, nothing is signed and no funds move. A simulated buy records the raw token amount in the browser's local storage; a simulated sell asks Jupiter for a real quote on that exact raw amount. Wallet-dependent costs (network fee, priority fee, account rent) are shown as unknown, because Jupiter only reports them for a transaction built for a wallet. A link opens the same swap on Jupiter for anyone who wants to trade for real.

Failure states can be shown on purpose: add `&sim=timeout` (one issuer never answers) or `&sim=down` (nothing answers) to a trade link.

## For AI agents

Agents get the same comparison as the site, free and without a key.

- **MCP server** (stdio): `npx tsx mcp/server.ts`. Tools: `compare_stock_quote {symbol, amount_usdc}` and `list_stocks`.
  Claude Code: `claude mcp add worthwhere -- npx tsx $PWD/mcp/server.ts`. Claude Desktop / Cursor: add a stdio server with command `npx` and args `["tsx", "/path/to/worthwhere/mcp/server.ts"]`.
- **TypeScript**: `compare("AAPL", 10000)` from `packages/agent/compare.ts` returns `best`, `avoid` (with `gives_less_usd`), every live quote and the official mints.
- **CLI**: `npx tsx scripts/compare.ts AAPL 10000`.
- **Static JSON, hourly**: `https://worthwhere-app.github.io/worthwhere/data/quotes.json` gives best and avoid for each stock at $1K / $10K / $50K.

Live answers come from Jupiter; the token list and Solana pools come from CoinGecko onchain data in the hourly snapshot.

## Setup

Requires Node.js 20+ and pnpm 9.

```sh
pnpm install
pnpm dev
```

Open http://localhost:5173. The page works without any key: Jupiter quotes are keyless, and without `data/market.json` it uses the bundled snapshot.

To build fresh market data you need a CoinGecko Pro key:

```sh
cp .env.example .env          # then put your key in .env
set -a; . ./.env; set +a
pnpm refresh                  # writes apps/web/public/data/market.json
```

## Checks

```sh
pnpm typecheck
pnpm test
pnpm build
pnpm check:public
```

## Deployment

The preview is a standalone static build on GitHub Pages with no connection to any other server or database. The only secret is the CoinGecko key used by the scheduled build. Public pages never trigger paid calls.

## Stock price check

The "fair price" check compares the chosen token's quote with the listed stock itself:

- US market open: trade.xyz's oracle price on Hyperliquid (`api.hyperliquid.xyz`, keyless, read in the browser). On Dec 10, 2026 it matched Yahoo's Nasdaq/NYSE price within 0.1% for all 11 covered stocks. SPY and QQQ have no feed and use the hourly price with its time shown.
- US market closed: the last regular-session price from Yahoo, collected by the hourly refresh (`stock` in `data/market.json`).

Ranking is unchanged and still uses the reference price. Pyth's Hermes API was considered but needs a paid key since Aug 26, 2026.

## Simulated portfolio

`#/portfolio` lists simulated buys (kept in this browser only) and values each one at a live Jupiter sell quote. Trading is simulated; a wallet-connected build would fill the same picks on Jupiter.
