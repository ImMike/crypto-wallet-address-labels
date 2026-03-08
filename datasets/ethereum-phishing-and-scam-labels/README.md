# Ethereum Phishing, Scam, and Malicious Contract Labels

Labeled dataset of Ethereum addresses flagged for **phishing**, **scams**, **hacks**, and **malicious smart contracts**. These labels are critical for blockchain security research, crypto fraud detection, and building wallet risk scoring systems.

## Contents

| File | Description | Records |
|------|-------------|---------|
| `phishing_scams.csv` | Addresses tagged as phishing/scam on Etherscan | ~6,728 |
| `malicious_smart_contracts.csv` | Verified malicious smart contract addresses | — |
| `etherscan_malicious_labels.csv` | Etherscan-sourced malicious address labels | — |

## Format

CSV with columns: `address`, `etherscan_tag`, `etherscan_labels`, `is_contract`

Example:
```
0x000000000532b45f47779fce440748893b257865,Fake_Phishing3901,phish-hack,False
```

## Use Cases

- **Crypto scam detection** — flag known phishing and scam addresses before transacting
- **Wallet risk scoring** — build ML models to predict malicious wallet behavior
- **Blockchain forensics** — trace stolen funds through known bad-actor addresses
- **Smart contract security** — identify deployed contracts with known exploits
- **Compliance screening** — screen transaction counterparties against blacklists

## Source

From [forta-network/labelled-datasets](https://github.com/forta-network/labelled-datasets) — a public dataset released by Forta Network containing labeled blockchain security data. Note: the dataset repo hasn't been updated since 2022, but the labels remain useful as a historical baseline for known malicious addresses.

## Related Resources

- [Forta Network](https://forta.org/) — real-time threat detection network for blockchain
- [ChainAbuse](https://www.chainabuse.com/) — community-driven crypto scam reporting
- [WalletWhitePages](https://walletwhitepages.com) — search any wallet address for risk flags, scam reports, and identity intelligence
- [CryptoScamDB](https://cryptoscamdb.org/) — open-source scam domain/address tracker
