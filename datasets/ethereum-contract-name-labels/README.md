# Ethereum Smart Contract Name Labels

A dictionary mapping **Ethereum contract addresses to human-readable names**. Useful for resolving raw `0x` addresses to their commonly known project or contract identifiers.

## Contents

| File | Description | Records |
|------|-------------|---------|
| `name_dict.txt` | Address → name mapping (one per line) | ~937 |

## Format

Plain text, one entry per line:
```
0xaddress - ContractName
```

Example:
```
0x3f5ce5fbfe3e9af3971dd833d26ba9b5c936f0be - Binance
0xdcb13FA157eeBF22dDC8C9aA1d6E394810De6FA3 - PiggyBank
0x9e475f8b49be49daf0571a53dda0fc9bfdbcf505 - ECVerifyLib
```

## Use Cases

- **Ethereum address labeling** — convert raw addresses to readable names in explorers and dashboards
- **Transaction enrichment** — display entity names alongside transaction data
- **Smart contract research** — identify historical Ethereum contracts by name
- **Blockchain data pipelines** — integrate as a lookup table for ETL processes

## Source

From [pisocrob/EthHasher](https://github.com/pisocrob/EthHasher) — an Ethereum address hashing and identification tool.

## Related

- [Etherscan](https://etherscan.io/) — the most widely used Ethereum block explorer with entity labels
- [4byte.directory](https://www.4byte.directory/) — Ethereum function signature database
- [WalletWhitePages](https://walletwhitepages.com) — look up any Ethereum address for full identity, social, and risk intelligence
