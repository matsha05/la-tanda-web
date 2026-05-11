# La Tanda - Web3 Ecosystem of Honduras

> Not an app. An ecosystem.
> Social network + digital tandas + marketplace + LTD mining + sovereign blockchain.

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)
[![Chain](https://img.shields.io/badge/chain-latanda--testnet--1-00d4ff)](https://latanda.online/chain/)
[![Supply](https://img.shields.io/badge/supply-200M%20LTD%20fixed-ffd700)](https://latanda.online/whitepaper.html)
[![Inflation](https://img.shields.io/badge/inflation-0%25-22c55e)](https://latanda.online/whitepaper.html)
[![Mainnet](https://img.shields.io/badge/mainnet-Q1%202027-8b5cf6)](https://latanda.online/chain/)

This repository is the public frontend mirror for La Tanda, a sovereign Web3 ecosystem built in Honduras for Latin America.

---

## What Is La Tanda?

La Tanda is a seven-layer Web3 ecosystem. Digital tandas, also known as rotating savings groups or ROSCAs, are one layer of the platform rather than the entire product.

| # | Layer | What it does |
|---|---|---|
| 1 | Social Network | Feed, stories, comments, reactions, and activity-based on-chain reputation |
| 2 | Digital Tandas | Rotating savings groups with 0% platform commission, on-chain score, and lending integrations |
| 3 | Web3 Marketplace | Products, services, bookings, seller score, and payments in HNL or LTD |
| 4 | LTD Mining | Activity-based LTD rewards with tiered daily limits |
| 5 | On-Chain Reputation | Portable financial score anchored on-chain |
| 6 | La Tanda Chain | Sovereign Cosmos SDK + CometBFT blockchain with fixed LTD supply |
| 7 | MIA AI | Financial assistant powered by Groq Llama 3.3 70B |

---

## Current Testnet Status

| Metric | Current value |
|---|---|
| Monthly active users | 15,000+ |
| Active tandas | 300+ |
| Chain validators | 13+ |
| Production API endpoints | 160+ |
| Production algorithms | 14, including fraud, ranking, credit, and health checks |
| Completed governance proposals | 2, GOV-001 and GOV-002 |
| Testnet uptime since Q1 2026 | 100% consensus uptime |

Metrics are intended to be verifiable through on-chain data or the public developer portal.

---

## Tokenomics

LTD uses a fixed-supply model with a pre-minted treasury and no real inflation.

| Pool | Percent | Amount | Purpose |
|---|---:|---:|---|
| Community and Mining | 30% | 60M LTD | User rewards and incentivized testnet |
| Staking and Validators | 20% | 40M LTD | Pre-minted validator rewards |
| Development Fund | 12% | 24M LTD | Product and ecosystem development |
| Team and Founders | 12% | 24M LTD | Founder and team allocation |
| Marketing and Partnerships | 6% | 12M LTD | Growth and partnerships |
| Seed Round | 5% | 10M LTD | Seed allocation |
| Strategic / Private | 5% | 10M LTD | Strategic allocation |
| Initial TGE Liquidity | 5% | 10M LTD | DEX pools and listings |
| Bug Bounties and Grants | 3% | 6M LTD | Governance-directed grants |
| Insurance Fund | 2% | 4M LTD | Emergency governance reserve |
| Total | 100% | 200M LTD | Fixed supply |

Learn more in the [whitepaper](https://latanda.online/whitepaper.html) and the [interactive tokenomics page](https://latanda.online/ltd-token-economics.html).

---

## La Tanda Chain

La Tanda Chain is a sovereign blockchain built with Cosmos SDK and CometBFT for community fintech use cases in Latin America.

| Property | Value |
|---|---|
| Testnet chain ID | `latanda-testnet-1` |
| Token | LTD |
| Base denom | `ultd` |
| Conversion | 1 LTD = 1,000,000 ultd |
| Address prefix | `ltd` |
| Block time | About 5 seconds |
| Consensus | CometBFT delegated proof of stake |
| Mainnet target | Q1 2027 |

Useful links:

- [Chain page](https://latanda.online/chain/)
- [Community chain explorer](https://exp.utsa.tech/latanda/staking)
- [Node setup script](https://latanda.online/chain/node-setup.sh)

---

## Quick Start

### For users

1. Visit [latanda.online](https://latanda.online).
2. Create an account with email or Google Sign-In.
3. Join a tanda, post in the feed, mine LTD, or explore the marketplace.

### For developers

1. Review the [API docs](https://latanda.online/docs/).
2. Open the [Dev Portal](https://latanda.online/dev-dashboard.html).
3. Authenticate with JWT through `/api/auth/login`.

### For validators

1. Read the [node operator guide](https://latanda.online/la-tanda-chain-node-guide.md).
2. Run the testnet node setup script.
3. Join the incentivized testnet program through the chain page.

---

## Development Setup

This repository is a static frontend mirror. You can serve it locally without a build step.

### Prerequisites

- Node.js 18 or newer
- npm, included with Node.js
- A modern browser

### Run Locally

```bash
npx serve .
```

Then open the local URL printed by `serve`, usually `http://localhost:3000`.

### Development Notes

- Start from `index.html` for the public landing experience.
- Use `dev-dashboard.html` when checking developer-facing links and API status UI.
- Keep secrets out of the repository. Use `.env.example` as a reference only.
- This repo is intentionally static, so do not add a framework or build pipeline for small documentation or HTML/CSS/JS changes.

---

## Project Structure

The repository is organized as a static site with shared HTML components, CSS modules, JavaScript modules, chain assets, and public documentation.

```text
la-tanda-web/
├── *.html                  # Top-level product pages and feature surfaces
├── api-*.js                # Root API adapters, proxies, and local test helpers
├── assets/                 # Public images and generated asset chunks
├── chain/                  # Chain landing page, genesis data, and node scripts
├── components/             # Shared header, sidebar, footer, and UI modules
├── css/                    # Design tokens, layout styles, and feature CSS
├── docs/                   # Swagger UI and OpenAPI documentation assets
├── examples/               # Integration and usage examples
├── html/                   # Alternate API proxy copies used by static hosting
├── images/ and img/        # Image assets used by pages and components
├── js/                     # Core API client, loaders, feature modules, and utilities
├── middleware/             # Middleware-related source files
├── packages/sdk/           # SDK package workspace
├── translations/           # Translation resources
├── utils/                  # Shared utility scripts
└── workflows/              # Workflow-related project assets
```

Key files:

| File | Purpose |
|---|---|
| `index.html` | Public landing page |
| `dev-dashboard.html` | Developer portal surface |
| `documentation.html` | Documentation landing page |
| `marketplace-social.html` | Marketplace social page; loads the root `marketplace-social.js` |
| `marketplace-social.js` | Active marketplace social script referenced by `marketplace-social.html` |
| `js/marketplace-social.js` | Secondary copy of the marketplace social script |
| `js/core/api-client.js` | Shared browser API client used by frontend modules |
| `api-proxy.js` | Root local-development API proxy |
| `api-proxy-enhanced.js` | Enhanced API proxy that should be coordinated with the core team before editing |

---

## Public Developer Links

These links were checked while updating this README.

| Resource | URL |
|---|---|
| Swagger UI / API Docs | https://latanda.online/docs/ |
| Dev Portal | https://latanda.online/dev-dashboard.html |
| Chain Explorer | https://exp.utsa.tech/latanda/staking |
| Chain Page | https://latanda.online/chain/ |

---

## Contributing

La Tanda uses GitHub Issues for a three-tier bounty system.

| Tier | Eligibility | Reward |
|---|---|---|
| Tier 0 | Anyone who passes the issue verification check | 10-50 LTD |
| Tier 1 | Contributors with at least one previous merged PR | 50-150 LTD |
| Tier 2 | Contributors with at least two previous merged PRs | 150-500 LTD |

Before opening a pull request:

1. Read the issue carefully and answer its codebase verification question.
2. Wait for assignment when the issue requires the Tier 0 assignment flow.
3. Keep each pull request scoped to one bounty.
4. Sign commits with an email verified on GitHub.
5. Check `.github/ban-list.txt` before submitting.

The pull request gatekeeper may reject PRs from unassigned users, accounts younger than 30 days, or users listed in `.github/ban-list.txt`.

---

## Resources

### Public documentation

- Website: [latanda.online](https://latanda.online)
- Whitepaper: [latanda.online/whitepaper.html](https://latanda.online/whitepaper.html)
- Tokenomics: [latanda.online/ltd-token-economics.html](https://latanda.online/ltd-token-economics.html)
- Governance: [latanda.online/governance.html](https://latanda.online/governance.html)
- Dev Portal: [latanda.online/dev-dashboard.html](https://latanda.online/dev-dashboard.html)
- API Docs: [latanda.online/docs/](https://latanda.online/docs/)
- Chain: [latanda.online/chain/](https://latanda.online/chain/)

### Community

- Discord: [discord.gg/Ve9M2ZSYC2](https://discord.gg/Ve9M2ZSYC2)
- Telegram: [t.me/latandahn](https://t.me/latandahn)
- X / Twitter: [@TandaWeb3](https://twitter.com/TandaWeb3)
- Cosmos Forum: [La Tanda Chain testnet thread](https://forum.cosmos.network/t/la-tanda-chain-incentivized-testnet-live-validators-node-operators-welcome-cosmos-sdk-v0-53-6/16709)
- Reddit: [r/LaTandaChain](https://reddit.com/r/LaTandaChain)

---

## License

MIT License. See [LICENSE](./LICENSE).

The code is open source and can be used freely with attribution. The "La Tanda" and "La Tanda Chain" marks are owned by Ray-Banks LLC.

---

## Legal

La Tanda is operated by Ray-Banks LLC. More information is available at [raybanks.org](https://raybanks.org).

This repository is a public frontend mirror for transparency and community contributions. It is not a securities offering or financial advice.

---

## Important Rules

- Never commit `.env` files or credentials. Use `.env.example` as a reference.
- Never run `rsync --delete` against this repository.
- Never modify `api-proxy-enhanced.js` without coordinating with the core team.
- Check `.github/ban-list.txt` before opening a PR.

---

<p align="center">
<strong>Building Web3 for Latin America, one tanda at a time.</strong><br>
Honduras -> LatAm -> Global
</p>
