# Contributing to Crypto Wallet Address Labels

Thanks for your interest in contributing to the open-source blockchain address label ecosystem. Every label added helps make crypto safer and more transparent.

## How to Contribute

### Adding a New Dataset

1. **Fork** this repository
2. Create a new folder under `datasets/` with a descriptive name:
   - Use lowercase, hyphen-separated names
   - Include the chain name when possible (e.g., `polygon-defi-labels`, `tron-exchange-wallets`)
3. Add your data files (CSV or JSON preferred)
4. Include a `README.md` in your folder with:
   - Description of the dataset
   - Column/field definitions
   - Source attribution and link
   - Applicable license
5. Open a **Pull Request** with a summary of what you're adding

### Updating Existing Datasets

If you have updated or corrected labels for an existing dataset:

1. Fork and create a branch
2. Add your updated data (don't overwrite — add alongside existing files with a date suffix if needed)
3. Update the folder's README with notes on what changed
4. Open a PR explaining the updates

### Reporting Issues

If you find incorrect labels, outdated data, or licensing concerns:

- Open a **GitHub Issue** describing the problem
- Include the specific file and rows affected if possible
- For takedown requests, include your contact info and the basis for the request

## Data Format Guidelines

### Preferred CSV Format

```csv
address,label,category,chain,source
0x3f5ce5fbfe3e9af3971dd833d26ba9b5c936f0be,Binance 1,exchange,ethereum,etherscan
```

At minimum, include `address` and `label` columns. Additional metadata is always welcome:

| Column | Description | Required |
|--------|-------------|----------|
| `address` | The blockchain address | Yes |
| `label` | Human-readable entity name | Yes |
| `category` | Entity type (exchange, defi, scam, etc.) | Recommended |
| `chain` | Blockchain network | Recommended |
| `source` | Where the label came from | Recommended |
| `confidence` | Label confidence level | Optional |
| `date_added` | When the label was created | Optional |

### JSON Format

For complex or nested label data, JSON is fine:

```json
{
  "address": "0x3f5ce5fbfe3e9af3971dd833d26ba9b5c936f0be",
  "label": "Binance 1",
  "category": "exchange",
  "chain": "ethereum",
  "tags": ["cex", "hot-wallet", "high-volume"]
}
```

## What We're Looking For

High-value contributions include:

- **New chain coverage** — Tron, Polygon, Arbitrum, Optimism, Avalanche, Cosmos labels
- **Scam / phishing databases** — helping protect users from known bad actors
- **Exchange wallet updates** — exchanges rotate hot wallets frequently
- **DeFi protocol addresses** — router, factory, and vault contracts
- **Cross-chain entity mappings** — same entity across multiple blockchains
- **Historical snapshots** — labeled data with timestamps for temporal analysis

## Code of Conduct

- Be respectful and constructive
- Don't submit proprietary or stolen data
- Attribute sources properly
- Don't submit labels intended to defame or harass individuals

## Questions?

Open a GitHub Issue or start a Discussion. We're happy to help you contribute.
