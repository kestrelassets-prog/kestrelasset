# Kestrel Asset

**A market for Stockcore Tokens on Elysium.**

Read the market. Onchain. Pick a stock, size your trade, keep your keys.

[Website](https://kestrelasset.xyz) · [X @kestrelasset](https://x.com/kestrelasset) · [Docs](https://kestrelasset.xyz/#docs) · [Risk](https://kestrelasset.xyz/#risk)

![Kestrel Asset landing page](docs/screenshots/landing.jpg)

> **Status: preview.** You can read the market and try the tools. Wallet connection and trading are off until the Elysium release. No Kestrel contracts are deployed, and no Kestrel token exists. Any address that claims to be Kestrel is fake.

## Contents

- [What Kestrel is](#what-kestrel-is)
- [Screenshots](#screenshots)
- [Features](#features)
- [How a quote is built](#how-a-quote-is-built)
- [Architecture](#architecture)
- [Prices and data](#prices-and-data)
- [Languages](#languages)
- [Repository layout](#repository-layout)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [Testing](#testing)
- [Deployment](#deployment)
- [Privacy](#privacy)
- [Project status](#project-status)
- [Roadmap](#roadmap)
- [Contributing, security and license](#contributing-security-and-license)

## What Kestrel is

Stock markets close at four. News does not. Stockcore Tokens are tokens on Elysium that track the price of listed stocks. Kestrel is the page where you read those prices and, once trading opens, act on them from your own wallet.

Kestrel is built on four rules:

1. **Your keys, always.** Kestrel is non-custodial. Nothing is deposited with Kestrel, and it never asks for a seed phrase.
2. **Every number before you sign.** Price, amount and the minimum you accept after slippage are on screen before your wallet opens.
3. **Prices say where they come from.** Every price is labeled live with its source, or simulated. Missing data stays missing.
4. **One address list.** Contract addresses are published on the Contracts page of the docs and on x.com/kestrelasset at the same time. Nothing else is Kestrel.

A Stockcore Token gives price exposure. It is not a share and carries no shareholder rights.

## Screenshots

| Trade | Markets |
|---|---|
| ![Trade](docs/screenshots/trade.png) | ![Markets](docs/screenshots/markets.png) |
| **Docs** | **Stats** |
| ![Docs](docs/screenshots/docs.png) | ![Stats](docs/screenshots/stats.png) |

Arabic, right to left, on a phone:

<img src="docs/screenshots/trade-arabic-mobile.png" alt="Trade page in Arabic on mobile" width="300">

Screenshots were taken with live data switched off, so prices show as **Simulated**.

## Features

| Page | What it does |
|---|---|
| **Landing** (`#`) | What Kestrel is, a scenario tool that shows what an amount could be worth after N days at ±1% a day, the quote formula, Elysium network facts, safety notes. |
| **Trade** (`#trade`) | Stock picker, price chart in 15m / 1h / 4h / 1d, buy and sell panel with amount, quantity, price source, fee and signature count. The trade button stays off until trading opens. |
| **Markets** (`#markets`) | Watch list of reference stocks with price, change and 24h volume. Tap a row to open it in Trade. |
| **Docs** (`#docs`) | Get started, Why Kestrel, Stockcore Tokens, Prices and data, Fees, Wallets, Elysium network, Contracts, Safety, Glossary, FAQ, Sources. |
| **Stats** (`#stats`) | Kestrel numbers (empty until trading opens) and reference market numbers from Hyperliquid's xyz market. |
| **Legal** (`#risk`, `#terms`, `#privacy`) | Risk disclosure, terms, privacy. |

## How a quote is built

| Symbol | Formula | Meaning |
|---|---|---|
| P | reference price × (1 ± spread) | Price of one token |
| q | amount ÷ P | Tokens your amount buys |
| m | q × P × (1 − slippage) | The minimum you accept. Past it, the trade cancels and only gas is spent. |

## Architecture

The whole site is one static file, `public/index.html`. There is no build step and no server of our own. A longer walk-through is in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

```mermaid
flowchart LR
  U[Visitor's browser] -->|GET /| CF[Cloudflare Worker<br/>static assets from public/]
  U -->|POST /info<br/>metaAndAssetCtxs, candleSnapshot| HL[Hyperliquid public API]
  HL -. unreachable .-> SIM[Simulated prices<br/>labeled in the UI]
  U -. after the Elysium release .-> W[User's wallet] -.-> E[Elysium<br/>chain ID 99901]
  GH[GitHub main branch] -->|push| CF
```

## Prices and data

| | Live | Fallback |
|---|---|---|
| Source | Hyperliquid info API, perp market of the `xyz` deployer, e.g. `xyz:NVDA` | Random walk from a fixed snapshot |
| Label in the UI | `LIVE · HYPERLIQUID XYZ · REFERENCE ONLY` | `SIMULATED` |
| Refresh | Every 30 s | Every 2.5 s |
| Chart | `candleSnapshot`, cached 60 s | Seeded series per stock and timeframe |
| Change column | 24h, from `prevDayPx` | Since the page opened |

These are mark prices of perpetual futures, shown as a reference. They are not Stockcore Token prices and not quotes.

## Languages

English and Arabic. The language button in the header switches the whole site, including docs and legal pages. Arabic switches the layout to right to left and loads IBM Plex Sans Arabic and Noto Naskh Arabic. The choice is saved in the visitor's browser.

## Repository layout

```
.
├── public/                 Everything Cloudflare serves
│   ├── index.html          The whole site: markup, styles, script, stock logos
│   ├── kestrel-og.png      Link preview image (1200×630)
│   ├── _headers            Security headers
│   └── robots.txt
├── docs/
│   ├── ARCHITECTURE.md
│   └── screenshots/
├── tests/
│   └── smoke.mjs           Playwright smoke test
├── wrangler.jsonc          Cloudflare Worker config
├── README.md
├── CONTRIBUTING.md
├── SECURITY.md
└── LICENSE
```

## Quick start

No install needed to view the site.

```bash
# Option 1: open the file
open public/index.html

# Option 2: serve the folder
python3 -m http.server 8788 -d public
# then open http://localhost:8788

# Option 3: run it the way Cloudflare does
npx wrangler dev
```

## Configuration

All settings live near the top of the `<script>` in `public/index.html`.

| Name | What it sets |
|---|---|
| `S` | The watch list: ticker, company name, snapshot price |
| `HL` | Hyperliquid info endpoint |
| `setInterval(pull, 30000)` | How often live prices refresh |
| `UI`, `HM`, `DOCS`, `LEGAL` | All text, per language (`en`, `ar`) |

## Testing

`tests/smoke.mjs` opens every page in both languages at phone width (390 px) and checks for:

- JavaScript errors
- horizontal overflow
- raw contract addresses, which must not appear until they are announced

It runs twice: with a mocked Hyperliquid response, and with the network blocked to test the simulated fallback.

```bash
npm i -D playwright
npx playwright install chromium
node tests/smoke.mjs
```

## Deployment

Cloudflare Workers deploys from this repository. Every push to `main` builds the Worker `kestrelasset` from `wrangler.jsonc`, which serves `public/` as static assets on kestrelasset.xyz. In the Cloudflare dashboard, the active deployment is the top row marked with a blue bar.

## Privacy

- No accounts, no cookies, no analytics.
- The language choice is stored in the visitor's own browser.
- To load prices, the browser calls Hyperliquid's public API directly.
- Fonts load from Google Fonts.
- Cloudflare may keep standard request logs.

## Project status

| Part | Status |
|---|---|
| Landing, Docs, Legal | Done |
| English and Arabic | Done. The Arabic text still needs a review by a native speaker. |
| Reference prices | Done, with a simulated fallback. Whether Hyperliquid allows browser requests from this domain still needs to be confirmed on the live site. |
| Wallet connection | Waiting for Elysium's public RPC and explorer |
| Trading | Not live |
| Stockcore Token list | Waiting for the issuer's token list and contract addresses |
| Contracts | None deployed |
| Audit | Not started. Required before any contract goes live. |

## Roadmap

1. Publish Elysium RPC and explorer details in the docs once they are official.
2. Turn on wallet connection, read-only first.
3. List the first Stockcore Tokens with their contract addresses on the Contracts page.
4. Independent audit of any Kestrel contract, with the report linked here.
5. Turn on trading.

## Contributing, security and license

- Contributions: see [CONTRIBUTING.md](CONTRIBUTING.md).
- Security issues: see [SECURITY.md](SECURITY.md). Please do not open a public issue.
- License: see [LICENSE](LICENSE). The source is published for transparency and review. All rights reserved.

Nothing in this repository is investment, legal or tax advice.
