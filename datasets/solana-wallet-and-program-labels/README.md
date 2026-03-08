# Solana Wallet, Program, and CEX Labels

Comprehensive collection of **Solana blockchain address labels** covering centralized exchanges (CEX), DeFi protocols, dApps, and identified program accounts. One of the most complete open-source Solana label sets available.

## Contents

| File | Description | Records |
|------|-------------|---------|
| `solana_cex_labels.csv` | Centralized exchange deposit wallets (Binance, Coinbase, Kraken, KuCoin, FTX, etc.) | ~88,000+ |
| `solana_defi_labels.csv` | DeFi protocol addresses (Raydium, Orca, Marinade, etc.) | — |
| `solana_dapp_labels.csv` | Solana dApp and program addresses | — |
| `solana_chadmin.csv` | Admin and authority accounts for Solana programs | — |
| `metasleuth_labels.json` | Labels sourced from BlockSec's MetaSleuth platform | — |
| `vybe_identified_accounts.json` | Identified accounts from Vybe Network analytics | — |
| `vybe_identified_programs.json` | Identified Solana programs from Vybe Network | — |
| `solana_balance_history_test.csv` | Test data — SOL balance history samples | — |
| `test_address_prices.csv` | Test data — address price lookups | — |
| `test_tx_history.json` | Test data — transaction history samples | — |

## Format

Primary label files use CSV with columns: `ADDRESS`, `LABEL_TYPE`, `LABEL_SUBTYPE`, `ADDRESS_NAME`, `PROJECT_NAME`

Example:
```
DZJEkYa9zoMYrMkwhvh3Qen5ER8Ga6voRDJDCZBR7Ykz,cex,deposit_wallet,binance deposit_wallet,binance
```

## Use Cases

- **Solana wallet identification** — resolve Solana addresses to known entities
- **CEX deposit tracking** — identify exchange deposit wallets for flow analysis
- **DeFi analytics** — label protocol interactions in Solana transaction data
- **Solana forensics** — trace funds through labeled infrastructure
- **Portfolio analytics** — classify wallet interactions by entity type

## Source

From [apostleoffinance/Solana-Forensic-Analysis-Tool](https://github.com/apostleoffinance/Solana-Forensic-Analysis-Tool) — an open-source forensic analysis toolkit for the Solana blockchain.

## Related

- [Solscan](https://solscan.io/) — Solana blockchain explorer with address labels
- [Solana FM](https://solana.fm/) — Solana explorer and indexer
- [WalletWhitePages](https://walletwhitepages.com) — search any Solana wallet for identity data, risk signals, and entity labels across 100+ sources
- [Helius](https://helius.dev/) — Solana RPC and data APIs with address labeling
