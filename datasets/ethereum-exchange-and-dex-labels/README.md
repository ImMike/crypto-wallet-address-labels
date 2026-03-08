# Ethereum Exchange, DEX, and Mining Pool Address Labels

Curated dataset of labeled Ethereum (ETH) wallet addresses belonging to **centralized exchanges**, **decentralized exchanges (DEX)**, **mining pools**, **ICO wallets**, and **wallet applications**.

## Contents

| File | Description | Records |
|------|-------------|---------|
| `exchange.csv` | Major CEX hot/cold wallet addresses (Binance, Bittrex, KuCoin, Poloniex, etc.) | 219 |
| `dex.csv` | Decentralized exchange contract and router addresses | — |
| `mining1.csv` / `mining2.csv` | Known Ethereum mining pool payout addresses | — |
| `icowallets.csv` | Token sale / ICO treasury wallet addresses | — |
| `walletapp.csv` | Wallet application addresses (MetaMask Swap, etc.) | — |

## Format

Most files use CSV with columns for `address`, `label/name`, `balance`, and `transaction_count`.

## Use Cases

- **Blockchain analytics** — classify transaction counterparties as exchanges, DEXs, or miners
- **Ethereum wallet labeling** — enrich raw on-chain data with human-readable entity names
- **Compliance & AML** — identify whether funds flow to/from regulated entities
- **Research** — study exchange deposit/withdrawal patterns on Ethereum

## Source

Aggregated from [blockchain-unit/Ethereum-Analytics-and-Label-Prediction](https://github.com/blockchain-unit/Ethereum-Analytics-and-Label-Prediction) — a research project focused on Ethereum address classification and label prediction using on-chain features.

## Related

- [Etherscan Label Cloud](https://etherscan.io/labelcloud) — Etherscan's public entity label directory
- [Arkham Intelligence](https://www.arkham.com/) — real-time blockchain entity labeling
- [WalletWhitePages](https://walletwhitepages.com) — crypto wallet intelligence aggregating 100+ sources across 35+ chains
