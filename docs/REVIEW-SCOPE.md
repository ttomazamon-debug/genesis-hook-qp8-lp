# Audit scope and deployment identity

Base mainnet. Canonical component names match the compiler inputs. Release `qp8-lp-b958a867`. The table identifies the deployed review targets. The frozen compiler inputs include their complete 51-path source closure, including 18 project Solidity files.

| Component | Address | Review boundary | Published verification |
|---|---|---|---|
| AmpLib | `0x007dd8272788dd705e0bb4746df23806eb8f4f69` | Fixed linked fee maths | Etherscan/Base verified |
| GenesisDistLib | `0xbfe72deb3902f871a1a46384f5e66c184aceeff7` | Fixed linked distribution maths | Etherscan/Base verified |
| GenesisControllerGovernor | `0x4ea83b22845eb4a1961b4cb6bebc13f230e84772` | Delayed controller binding and ownership | Etherscan/Base verified |
| GenesisHookV5 | `0xd6155ce86ff3a33f52493e08cf77d7bbdf21fffc` | Pool callbacks, settlement deltas, oracle and fee logic | Etherscan/Base verified |
| GenesisVaultV2 | `0x73945fc73817087fc58e6e6f80f04f18c5604158` | Active rewards custody and authorized outflows | Etherscan/Base verified |
| GenesisRewardsController | `0x3c82568d97c60fc0f771d9d13f33d6d07a381600` | Distribution, obligations and governance | Etherscan/Base verified |
| ReviewLedgerFactory | `0xfdface7d4184802ba525c4ffcc502c249e680def` | Ledger creation and authority assignment | Sourcify exact_match (creation and runtime) |
| PosmTraceAdapter | `0xb7633630857e862ba81aa27decabcc7679aba7e4` | PositionManager callbacks, ownership and trace attribution | Etherscan/Base verified |
| GenesisLpClaimsPrototype | `0xffe2fe138a4a4ed68c9620eaaa783c681374c096` | Position-indexed rewards and claims | Etherscan/Base verified |
| GenesisV52Oracle | `0x1d609949f0e79cfd7cb3dd11984be5b59634b684` | External price-reference reader | Sourcify match (creation and runtime) |
| GenesisClaimVault | `0x27a8f72140f9d62bd7bcfe4afb20e76b6fbd4f41` | Legacy immutable binding, balance/telemetry dependency | Etherscan/Base verified |


## Reviewer instructions

Start with the compiler inputs, sources and artifacts in this checkout. Run the integrity and compiler checks in the [README](../README.md). Use the [verification matrix](VERIFICATION.md) to compare the resulting code with Base. The oracle executable matches, with an unresolved metadata difference. Confirm constructor values, library links and immutable bindings separately.

Review swap settlement in both directions, dynamic fees and oracle freshness, reward conservation and claims, position attribution and LP exits, and privileged actions including the governor delay. Inspect interactions with the external PoolManager, PositionManager, reference pool, tokens and Safe. The claim vault remains an in-scope dependency because the deployed system references it. Earlier hook deployments, migration helpers, dashboards and off-chain keeper implementations are outside the requested contract review.

The applicant can provide the matching regression harness and fixtures privately. On 8 December the local run recorded 202 passing suite/test pairs across nine Solidity suites and eight passing Python quote tests. Some suites execute inherited tests. A fresh Base fork rehearsal and independent assessment remain outstanding.

The [position snapshot](../evidence/position-2026-12-08.json) records the current pool and NFT at a specific finalized block. Earlier dated pilot records are operating history.
