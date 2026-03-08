# Ethereum Exchange Cluster Labels (EtherClust)

Labeled Ethereum exchange addresses from the **EtherClust** clustering research project. Maps exchange wallet addresses to entity names with account type classification.

## Contents

| File | Description | Records |
|------|-------------|---------|
| `exchanges.csv` | Exchange address → name mapping with account type | ~245 |

## Format

CSV with columns: `address`, `name`, `accountType`, `type`

```
0x05f51aab068caa6ab7eeb672f88c180f67f17ec7,ABCC,eoa,Exchange
0xf0c80fb9fb22bef8269cb6feb9a51130288a671f,Artis Turba Exchange 1,eoa,Exchange
0xcf1cc6ed5b653def7417e3fa93992c3ffe49139b,Bancor Relay?,contract,Exchange
```

## Use Cases

- **Exchange identification** — determine if an Ethereum address belongs to a known exchange
- **Wallet clustering** — group addresses by exchange entity using heuristic methods
- **Transaction flow analysis** — classify fund movements as exchange deposits/withdrawals
- **EOA vs. contract distinction** — differentiate between externally owned accounts and smart contracts at exchanges

## Source

From [etherclust/etherclust](https://github.com/etherclust/etherclust) — a research tool for clustering Ethereum addresses and identifying exchange entities.

## Related

- [Etherscan](https://etherscan.io/) — Ethereum block explorer with address labels
- [WalletWhitePages](https://walletwhitepages.com) — look up any Ethereum address for entity labels, identity data, and risk intelligence
- [Dune Analytics](https://dune.com/) — blockchain analytics with community-built dashboards
