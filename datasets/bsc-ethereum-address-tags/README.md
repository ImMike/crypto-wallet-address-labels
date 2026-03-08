# BSC and Ethereum Address Tags (Etherscan / BscScan Labels)

Scraped and structured address label data from **Etherscan** and **BscScan** label directories. Includes protocol names, entity counts, and historical label snapshots — useful for blockchain address classification and entity resolution.

## Contents

| File | Description |
|------|-------------|
| `init_label.csv` | Master list of Etherscan label categories with entity counts and URLs |
| `2024-01-31-label.csv` | Label snapshot from January 31, 2024 |
| `2024-02-01-label.csv` | Label snapshot from February 1, 2024 |
| `2024-01-31-detail.csv` | Detailed entity data from January 31, 2024 |
| `walletexplorer-SilkRoad2Market-*.csv` | WalletExplorer cluster data for Silk Road 2 market addresses |

## Format (init_label.csv)

```
label_name,cnt,is_read,account_url,token_url
Aave,388,0,https://etherscan.io/accounts/label/aave,https://etherscan.io/tokens/label/aave
```

## Use Cases

- **Ethereum address tagging** — bulk-label addresses using Etherscan's entity categories
- **BSC address classification** — apply similar labels to Binance Smart Chain addresses
- **Darknet market research** — analyze historical Silk Road 2 address clusters
- **Label taxonomy** — understand how block explorers categorize crypto entities
- **Compliance research** — map addresses to regulated or flagged entities

## Source

From [zhouhanker/stream-spider](https://github.com/zhouhanker/stream-spider) — a blockchain data collection framework for scraping address labels from block explorers.

## Related

- [Etherscan Label Cloud](https://etherscan.io/labelcloud) — official Etherscan label directory
- [BscScan](https://bscscan.com/) — Binance Smart Chain explorer
- [WalletExplorer](https://www.walletexplorer.com/) — Bitcoin wallet clustering and identification
- [WalletWhitePages](https://walletwhitepages.com) — search any crypto address for entity labels, risk data, and identity intelligence
