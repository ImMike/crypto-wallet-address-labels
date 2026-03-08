# Crypto Wallet Address Labels

### Open-Source Blockchain Address Label Database for Bitcoin, Ethereum, Solana & More

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](#contributing)
[![Blockchains](https://img.shields.io/badge/blockchains-BTC%20%7C%20ETH%20%7C%20SOL%20%7C%20BSC-blue.svg)](#datasets)

A curated, open-source collection of **crypto wallet address labels** and **blockchain address tag datasets** — mapping Bitcoin addresses, Ethereum addresses, Solana wallets, and BSC accounts to known entities like exchanges, DeFi protocols, scammers, mining pools, and more.

Whether you need a **Bitcoin label dataset**, **Ethereum tagged addresses**, or a **crypto wallet lookup** resource for compliance and investigations, this repository aggregates the best publicly available label data into one place. Designed for researchers, blockchain investigators, compliance teams, and developers building on-chain analytics tools.

**Keywords:** crypto wallet labels, bitcoin address labels, ethereum address labels, blockchain address tags, wallet identification dataset, crypto address lookup, bitcoin wallet owner database, ethereum label dataset, solana wallet tags, BSC address labels, crypto forensics data, [crypto wallet lookup](https://walletwhitepages.com)

---

## Why Wallet Address Labels Matter

Raw blockchain data is pseudonymous. A Bitcoin address like `1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa` or an Ethereum address like `0x3f5ce...` tells you nothing about *who* controls it. **Address labels** bridge that gap — they connect on-chain addresses to real-world entities, answering questions like "who owns this Bitcoin address?" or "is this Ethereum wallet a scam?"

Wallet labels power:

- **Blockchain forensics & investigations** — trace funds through identified entities, find who owns a crypto wallet
- **AML/KYC compliance** — screen transactions against known exchanges, sanctioned entities, and bad actors
- **Crypto scam detection** — flag addresses linked to phishing, rug pulls, pig butchering, and fraud
- **On-chain analytics** — classify transaction flows (exchange deposits, DeFi interactions, miner payouts)
- **Bitcoin & Ethereum address lookup** — resolve raw addresses to human-readable entity names
- **Academic research** — train ML models for address classification and illicit activity detection using labeled datasets

Without labels, blockchain data is just noise. With them, it becomes intelligence.

---

## Datasets

This repository consolidates labeled address datasets from multiple open-source projects. Each dataset lives in its own folder with a dedicated README explaining the data format, source, and use cases.

| Dataset | Chains | What's Labeled | Records | Source |
|---------|--------|---------------|---------|--------|
| [Ethereum Exchange & DEX Labels](datasets/ethereum-exchange-and-dex-labels/) | ETH | Exchanges, DEXs, mining pools, ICO wallets | 219+ | [blockchain-unit](https://github.com/blockchain-unit/Ethereum-Analytics-and-Label-Prediction) |
| [Ethereum Phishing & Scam Labels](datasets/ethereum-phishing-and-scam-labels/) | ETH | Phishing addresses, malicious contracts | 6,700+ | [forta-network](https://github.com/forta-network/labelled-datasets) |
| [Bitcoin Transaction Classification](datasets/bitcoin-transaction-classification/) | BTC | Licit/illicit transaction labels (Elliptic) | 203,769 | [Elliptic / Kaggle](https://www.kaggle.com/datasets/ellipticco/elliptic-data-set) |
| [Ethereum Contract Name Labels](datasets/ethereum-contract-name-labels/) | ETH | Smart contract → name mapping | 937 | [pisocrob/EthHasher](https://github.com/pisocrob/EthHasher) |
| [Multi-Chain Address Labels](datasets/multi-chain-crypto-address-labels/) | BTC, ETH, BCH | Cross-chain entity labels, Uniswap addresses | — | [Jasontth/crypto_label](https://github.com/Jasontth/crypto_label) |
| [BSC & Ethereum Address Tags](datasets/bsc-ethereum-address-tags/) | ETH, BSC | Etherscan/BscScan label directory, darknet clusters | 594+ | [zhouhanker/stream-spider](https://github.com/zhouhanker/stream-spider) |
| [Ethereum Cluster Exchange Labels](datasets/ethereum-cluster-exchange-labels/) | ETH | Exchange address clustering (EOA + contract) | 245 | [etherclust](https://github.com/etherclust/etherclust) |

**Total: 210,000+ labeled addresses and transactions** across Bitcoin, Ethereum, BSC, and Bitcoin Cash.

---

## Label Taxonomy

Address labels generally fall into these categories:

| Category | Examples | Risk Level |
|----------|----------|------------|
| **Exchanges (CEX)** | Binance, Coinbase, Kraken, KuCoin | Low |
| **DEX Contracts** | Uniswap, SushiSwap, Raydium | Low |
| **DeFi Protocols** | Aave, Compound, Marinade | Low |
| **Mining Pools** | Ethermine, F2Pool, SparkPool | Low |
| **Wallet Apps** | MetaMask, Phantom, Trust Wallet | Low |
| **Token Contracts** | USDT, USDC, WETH | Neutral |
| **Phishing / Scams** | Fake airdrops, phishing contracts | **High** |
| **Sanctioned Entities** | OFAC-listed, Tornado Cash | **Critical** |
| **Darknet Markets** | Silk Road, Hydra | **Critical** |
| **Unknown / Untagged** | No label available | Varies |

Building comprehensive label coverage is an ongoing community effort. If you have labels to contribute, see [Contributing](#contributing).

---

## Tools & Platforms That Use Wallet Labels

The ecosystem of blockchain analytics tools relies on address labels. Here are some of the most notable platforms and where they fit:

| Platform | Focus | Open/Closed |
|----------|-------|-------------|
| [Arkham Intelligence](https://www.arkham.com/) | On-chain entity labeling, portfolio tracking | Closed (free tier) |
| [Chainalysis](https://www.chainalysis.com/) | Enterprise AML/compliance | Closed (enterprise) |
| [Elliptic](https://www.elliptic.co/) | Enterprise compliance & risk | Closed (enterprise) |
| [Nansen](https://www.nansen.ai/) | Smart money analytics, wallet labels | Closed (subscription) |
| [Etherscan](https://etherscan.io/) | Block explorer with community labels | Mixed (labels are public) |
| [Forta Network](https://forta.org/) | Real-time threat detection | Closed (free tier) |
| [MetaSleuth (BlockSec)](https://metasleuth.io/) | Transaction tracing & investigation | Closed (free tier) |
| [WalletWhitePages](https://walletwhitepages.com) | Wallet intelligence — aggregates 100+ sources across 35+ chains into a single search | Closed (free search, paid reports) |
| [Breadcrumbs](https://www.breadcrumbs.app/) | Crypto investigation & tracing | Closed (free tier) |
| [OXT Research](https://oxt.me/) | Bitcoin privacy analytics | Open |
| [Dune Analytics](https://dune.com/) | Community SQL analytics | Mixed (open dashboards) |

> **Tip:** For one-off wallet lookups, platforms like [WalletWhitePages](https://walletwhitepages.com) can save significant time by searching across many label sources simultaneously rather than checking each individually. [Glacier21](https://glacier21.com), the investigations firm behind it, also offers professional blockchain forensics services for complex cases.

---

## Block Explorers With Address Labels

Block explorers are the primary source of publicly visible wallet labels. Most maintain label directories where entities can self-register, or where the community tags known addresses. These are essential starting points for anyone doing a **crypto wallet lookup** or building a **blockchain address label dataset**.

| Explorer | Chain(s) | Label Features |
|----------|----------|---------------|
| [Etherscan](https://etherscan.io/labelcloud) | Ethereum | Public label cloud, entity tags, token labels, name tags for verified contracts |
| [BscScan](https://bscscan.com/labelcloud) | BNB Chain (BSC) | Same label system as Etherscan — exchange, DeFi, and bridge tags |
| [Solscan](https://solscan.io/) | Solana | Account labels, program names, token metadata |
| [Tronscan](https://tronscan.org/) | Tron | Address tags for exchanges, tokens, and flagged accounts |
| [Polygonscan](https://polygonscan.com/labelcloud) | Polygon | Etherscan-family label cloud for Polygon addresses |
| [Arbiscan](https://arbiscan.io/labelcloud) | Arbitrum | Etherscan-family label cloud for Arbitrum L2 |
| [Optimistic Etherscan](https://optimistic.etherscan.io/labelcloud) | Optimism | Etherscan-family label cloud for Optimism L2 |
| [Blockchair](https://blockchair.com/) | BTC, ETH, + 40 chains | Multi-chain search with some address labeling |
| [Blockchain.com Explorer](https://www.blockchain.com/explorer) | BTC, ETH | Basic address tagging for major entities |

> These explorers are great for checking individual addresses, but for **bulk Bitcoin address labels**, **Ethereum label datasets**, or searching across multiple chains at once, aggregator platforms like [WalletWhitePages](https://walletwhitepages.com) pull from many of these sources (and more) into a single search.

---

## Related Open-Source Projects

These repositories contain additional wallet label data, tools, and research worth exploring:

### Label Datasets

- **[blockchain-unit/Ethereum-Analytics-and-Label-Prediction](https://github.com/blockchain-unit/Ethereum-Analytics-and-Label-Prediction)** — Ethereum address classification using machine learning
- **[forta-network/labelled-datasets](https://github.com/forta-network/labelled-datasets)** — Published malicious address labels from Forta (last updated 2022, still useful as a baseline)
- **[Jasontth/crypto_label](https://github.com/Jasontth/crypto_label)** — Multi-chain (BTC/ETH/BCH) address label aggregation
- **[zhouhanker/stream-spider](https://github.com/zhouhanker/stream-spider)** — Block explorer label scraper (Etherscan, BscScan)
- **[apostleoffinance/Solana-Forensic-Analysis-Tool](https://github.com/apostleoffinance/Solana-Forensic-Analysis-Tool)** — Solana forensics with 88K+ labeled addresses
- **[etherclust/etherclust](https://github.com/etherclust/etherclust)** — Ethereum address clustering for exchange identification
- **[pisocrob/EthHasher](https://github.com/pisocrob/EthHasher)** — Ethereum contract name dictionary

### Investigation & Analysis Tools

- **[mcdallas/ethern-labels](https://github.com/mcdallas/ethern-labels)** — Ethereum address labels scraped from Etherscan
- **[MyEtherWallet/ethereum-lists](https://github.com/MyEtherWallet/ethereum-lists)** — Token lists, contract addresses, and chain metadata
- **[nanexcool/ethereum-address-book](https://github.com/nanexcool/ethereum-address-book)** — Community-curated Ethereum address book
- **[brianleect/etherscan-labels](https://github.com/brianleect/etherscan-labels)** — Scraped Etherscan label data with historical snapshots

### Academic & Research

- **[Elliptic Data Set (Kaggle)](https://www.kaggle.com/datasets/ellipticco/elliptic-data-set)** — Benchmark Bitcoin transaction classification dataset
- **[ChainAbuse](https://chainabuse.com/)** — Community-driven crypto scam and abuse reporting (formerly Bitcoin Abuse Database)

---

## How Address Labels Are Created

Understanding where labels come from helps assess their reliability:

1. **Block explorer tags** — Platforms like Etherscan and Solscan maintain label directories where entities self-register or are community-tagged
2. **Clustering heuristics** — Algorithms group addresses controlled by the same entity (e.g., common-input-ownership for Bitcoin)
3. **OSINT & identity resolution** — Public data (ENS names, social profiles, court filings) links addresses to identities
4. **Threat intelligence feeds** — Security firms flag addresses involved in exploits, phishing, or sanctions violations
5. **Community reporting** — Platforms like [ChainAbuse](https://www.chainabuse.com/) and [WalletWhitePages](https://walletwhitepages.com/report) accept user-submitted scam reports that grow the label corpus
6. **On-chain analysis** — Contract interactions, token transfers, and protocol usage reveal address purpose (e.g., a Uniswap router)

The most robust label sets combine multiple methods. Single-source labels should be cross-referenced before use in compliance or legal contexts.

---

## Contributing

Contributions are welcome! If you have labeled wallet address data to share, here's how:

1. **Fork this repository**
2. **Add your dataset** in a new folder under `datasets/` — use a descriptive, hyphenated name (e.g., `polygon-defi-protocol-labels`)
3. **Include a README** in your dataset folder explaining the data format, source, and license
4. **Submit a pull request** with a brief description of the data

### What Makes a Good Contribution

- Clearly sourced data (link to the original project or paper)
- Consistent CSV/JSON format with at minimum `address` and `label` fields
- No proprietary or scraped data that violates terms of service
- Labels that are verifiable or have a documented methodology

### Looking For

We're especially interested in:
- **Tron (TRX) address labels** — exchange, scam, and DeFi labels for the Tron network
- **Polygon / Arbitrum / Optimism labels** — L2 ecosystem entity labels
- **Updated exchange hot/cold wallet lists** — exchanges rotate wallets frequently
- **Scam and phishing address datasets** — the more coverage, the safer the ecosystem
- **Cross-chain entity mappings** — linking the same entity's addresses across different chains

---

## License

This repository is licensed under the [MIT License](LICENSE). Individual datasets may carry their own licenses from their original sources — check each dataset's README for details.

---

## Disclaimer

This data is provided for **research, education, and security purposes**. Address labels are not guaranteed to be accurate or complete. Always verify labels against multiple sources before using them for compliance, legal, or financial decisions. Labels can become outdated as entities rotate addresses.

For professional-grade wallet intelligence with real-time data from 100+ sources, tools like [WalletWhitePages](https://walletwhitepages.com) provide a more comprehensive and current view than any single static dataset.

---

<p align="center">
  <i>If this repo helped your research or project, give it a star and share it with others working in blockchain analytics.</i>
</p>
