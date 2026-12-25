# Ours contracts on BNB Smart Chain

This snapshot covers 72 contracts from the [Ours](https://ours.meme/) mainnet deployment dated 2026-12-23. The names describe deployment roles. They do not establish ownership, safety or source verification.

## Source and validation

The [public frontend bundle](https://ours.meme/_next/static/chunks/6221-bfe48d7ac067893b.js) contains multiple networks. Select the object with chainId 56 and deployedAt `2026-12-23T10:17:51.007Z`, then read its `contracts` map.

Of 80 entries, USDC and WNT are external assets. GmDonationStrategy and GmDonationStrategyV2 resolve to one address, listed under the V2 name. We checked the remaining 77 distinct addresses with `eth_getCode` at BSC block [141367222](https://bscscan.com/block/141367222). The five IndexToken identifiers (BTC, ETH, BNB, SOL, XAU) returned empty code and are excluded.

## CSV columns

- `address` is a lowercase EVM address.
- `label` combines the project and deployment name.
- `category` is `defi`.
- `chain` is `bsc` (chain ID 56).
- `source` links to the public deployment data.

The original label compilation follows the repository's [MIT license](../../LICENSE). The dataset contains no source code or ABI.
