# Enalel pilot usage and LP accounting

Documentation revision: 1 December 2026. These are project-run, dated evidence
summaries, not an independent audit, investment forecast, or live dashboard.
Cutoffs below are deliberately separate. Raw operational archives and database
contents are not published; normalized numeric subsets and provenance hashes
are linked for review.

## Observed activity through the 25 November extraction

The read-only database extraction contains **7,236 Swap events**, **7,230 unique
transactions**, and **42,289.850057 USDC** of absolute USDC-leg notional, including
partial first/current days. There are **1,186 initiating addresses**, not 1,186
proven independent people. There are **1,057 economic-swap correlation flags**;
these are not necessarily the same count as realized-economics event records.

| Complete UTC window | Days | Swap events | Volume USDC | Events/day | Volume/day USDC |
|---|---:|---:|---:|---:|---:|
| 24 Oct–24 Nov | 32 | 7005 | 40667.828732 | 218.90625 | 1270.869648 |
| First 15 days, 24 Oct–7 Nov | 15 | 2086 | 17278.750025 | 139.066667 | 1151.916668 |
| Last 15 days, 10–24 Nov | 15 | 4470 | 20220.220810 | 298 | 1348.014721 |
| Last 7 days, 18–24 Nov | 7 | 1936 | 10674.403476 | 276.571429 | 1524.914782 |

An explicitly adjusted 24 Oct–24 Nov window omits only UTC **11 and 12 November**:
30 included days, the same 7005 events and volume, **233.5 events/day** and
**1355.594291 USDC/day**. The unadjusted calendar-day results remain primary.
19 November is not silently removed as a whole day; it contains 9 recorded events.
Zero or sparse activity alone does not establish the reason for the inactivity.

[Exact daily/window values and extraction cutoff](../evidence/pilot-metrics-2026-11-25.json).
Volume counts the USDC leg once per event. Recorded zero-notional maintenance
events are not silently removed or described as user trades.

## Daily liquidity turnover

Turnover is volume divided by the sample-time-weighted **tracked LP principal**
TVL valued at pool spot. It is an estimate, not yield or total-pool TVL. At least
80% valid elapsed-day TVL coverage is required; missing/out-of-range evidence is
not zero TVL. Rounded display coverage must not change the underlying threshold.
Today is partial and is not projected into a full-day result.

For example, the 23 November extraction records 462 events and 3053.588190 USDC
volume, with about 658.56 USDC sampled principal and approximately 4.64x turnover.
High turnover proves capital use in the sampled interval; it does not measure
LP outperformance, future demand, independent users or scalability to much
larger liquidity.

## Four-NFT lifecycle

The reviewed history covers seven liquidity operations and four positions in
the same pool. [Normalized receipt/getter references](../evidence/lp-lifecycle-2026-11-24.json)
include block hashes and raw liquidity changes. Latest snapshot: block 61741811,
2026-11-24T16:45:37+00:00. Earlier positions have zero liquidity at that block.

| NFT | Mint transaction | Full exit transaction |
|---|---|---|
| 3162691 | [mint](https://basescan.org/tx/0x75af5362b391205f49a789c91a6799d8baa9b6c8b465c031b629b3e6f8b76b26) | [exit](https://basescan.org/tx/0x8a66428085b11f791b4894880559885641380805bb45af0cc62149fb11e715e8) |
| 3182122 | [mint](https://basescan.org/tx/0xd5319a8cb5c88bbca49eee12136dd1c66758c8a27af8159e1411c1f9afeccbc8) | [exit](https://basescan.org/tx/0x07017d7bb5e8423cd53524fdb2d9a5a3bf90bef8800640c2f8ef08e2b23332f4) |
| 3219424 | [mint](https://basescan.org/tx/0x9df5e1b14461334f772f02057a95fe696ba36ed26eeefa77fda723000e379f1f) | [exit](https://basescan.org/tx/0xbbea78f337dbb104b60ed9a9be3473a4ee4cb29eeec44f57f8eb4611b6544dce) |
| 3242179 | [mint](https://basescan.org/tx/0x75aad5ec7d7488d7f9430549bca0b949bcdf3ba68806c1a14628fee121847416) | None through published snapshot |

## LP income at the 24 November snapshot

| Item | WETH | USDC | Marked total USDC |
|---|---:|---:|---:|
| Native LP fees, four NFTs | 0.005313848983040983 | 9.908587 | 18.765452 |
| Additional LP rewards, pending + closed | 0.000011814265164271 | 0.022225 | 0.041916 |
| Management gas, 32 reviewed transactions | 0.000044701230719412 native ETH | — | 0.074506 cost |
| Income less this management gas | — | — | **18.732863** |

WETH and native ETH are marked at the same final independent 600-second V3
TWAP, about 1666.751362 USDC/WETH. This does not mean WETH and USDC raw units
are added or that these are historical USD cash receipts. Keeper costs, original
protocol deployment, development, audit and future withdrawal/claim costs are
outside scope. Management gas includes receipt execution and recorded L1 costs.

Native LP fees include the pool's fee policy. This accounting does **not**
isolate the incremental benefit of dynamic fees over an identical vanilla
strategy. The additional LP reward allocation is not total LP income. Vault
balances, reserved rewards and position claims must not be added as separate
earnings. Collected fees from exited NFTs were reinvested and are not counted
again in current portfolio value.

## Strategy result is a different measure

At the same snapshot, holding the original entry tokens would be worth
**785.539451 USDC**. The LP strategy including attributable residual funds,
uncollected fees and rewards, less the reviewed management gas, is worth
**705.984326 USDC**: **79.555125 USDC below HODL (-10.127451%)**.

This is not an identified missing transfer or an isolated loss caused by the
Enalel hook (legacy source name GenesisHook QP8). It includes the combined effect of inventory changes, range
management, execution and income. It is not a counterfactual comparison with
the same strategy on vanilla v4, nor the complete business profit of the project.

[Normalized accounting with exact token values, per-NFT fees and source hash](../evidence/lp-accounting-2026-11-24.json).
Native fees use the Q128 fee-growth method with integer rounding; see the
[Uniswap guide](https://developers.uniswap.org/docs/protocols/v4/guides/managing-liquidity/calculate-fees).

## Interpretation

Usage and fee generation are demonstrated for an early mainnet pilot. Superior
LP returns, broad gas-adjusted execution advantage, security completeness and
linear volume scaling with capital are not established. The next phase is
integration qualification and independent review, not a guaranteed-yield claim.
