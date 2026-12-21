# Enalel deployment state

## Operator timelock

On 21 December 2026, [QP8Operator](https://basescan.org/address/0xd24db7d8752a2ce0e63a6c8084a1cc5483b76093#code) was deployed on Base in [block 73447942](https://basescan.org/tx/0x584901a5cf07c08d7e6277db6f47d070f720f685502813ef5097fa676f35d1ca). BaseScan reports an exact source match. The deployed runtime is 1,912 bytes with SHA-256 `641757793167a02a67ac9d708ee91cf0cc06804709996c3d4f1eaf41b760dfeb`.

**Activation pending.** At [block 73449523](https://basescan.org/block/73449523), the hook's `operator()` returned the existing Safe `0xf84d2025ce5fbe87ff78951383befe5693169e23` and `pendingOperator()` returned zero. The Safe can still change operator fees and the minimum LP holding period immediately. The new delay takes effect only after the Safe proposes QP8Operator on the hook and calls `acceptRole()` on QP8Operator. After activation, ordinary operator calls to the hook require a public schedule and 48 hours before execution. Emergency pause and stopping new rewards remain immediate. Vault ownership and separate controller permissions retain their existing rules.

Four tests passed on a local fork at block 73448153 using the deployed address and a simulated role transfer. They covered delayed fee and hold changes, immediate pause with two Safe approvals, and native fee collection and full withdrawal from a mature LP position during pause. These are project-run tests; BaseScan verification confirms source identity only.

## Historical position snapshot

At finalized Base block **67694567** (8 December 2026, 11:28:09 UTC), tracked NFT **3285116** held **245590417871367** raw liquidity in **[-203600, -202200)**. The pool tick was **-203450**, inside the range. Previous NFT **3242179** returned zero liquidity at the same block. [Read the evidence](../evidence/position-2026-12-08.json).

The November accounting, metrics and routing observations retain their original cutoffs.

| Property | Documented value / scope |
|---|---|
| Network | Base Mainnet, chain ID 8453 |
| Hook | `0xd6155ce86ff3a33f52493e08cf77d7bbdf21fffc` |
| Pool ID | `0xa409963d0e77a8f60d8d83caa7d3cd5b831d6e318ec3880b34ec3fff5a109cfe` |
| Tracked native NFT at block 67694567 | **3285116** |
| Tick range | **[-203600, -202200)** |
| Raw NFT liquidity | 245590417871367 |
| Pool tick | -203450 |
| Economics activation | Receipt-confirmed at block 53122259; observations and limits retained below |
| Observed economics allocation | Trader / LP / protocol / router / keeper: 40 / 35 / 20 / 0 / 5 |
| Separate operator fee | 50 pips = 0.005%; historical local fee-0 experiment did not change production |
| Public product name | Enalel (formerly GenesisHook QP8 LP) |
| Support routing confirmation | Approved / eligible, request 261808, 29 November 2026 |
| Published routing configuration | Exact QP8 address included in the pinned UniRoute Base allowlist |
| Independent published security audit | None claimed |

## Four-NFT history through 24 November 2026

See [normalized lifecycle evidence](../evidence/lp-lifecycle-2026-11-24.json)
and [historical source boundaries](HISTORY.md). All four positions belong to
the same QP8 pool; changing the tracked NFT did not change its hook or PoolKey.

| NFT | Range | Mint block | Full exit block |
|---|---|---:|---:|
| 3162691 | [-199200, -197800) | 52989061 | 53286650 |
| 3182122 | [-199900, -198500) | 53300954 | 56921934 |
| 3219424 | [-201300, -199900) | 56964081 | 59935841 |
| 3242179 | [-202400, -201000) | 59951657 | Open at 24 November snapshot |

Receipts are linked in [pilot results](PILOT_RESULTS.md). Reanchoring and
rebalancing are management operations, not additional LP earnings. The helper
at `0xec7bc6b0d478ae1a848181422ae4147fdc04ce4b` was deployed during recovery;
it is outside the frozen QP8 source export and its verification matrix. This
documentation does not claim that the helper has received an independent audit.

## Evidence and qualification

- [Pilot usage and four-NFT LP accounting](PILOT_RESULTS.md): income, costs and
  portfolio result are different measurements, with distinct cutoffs.
- [Routing status](ROUTING.md): public allowlist inclusion and support approval are
  confirmed; actual route selection and security endorsement are separate issues.
- [Integrator guide](INTEGRATION.md): exact-input support and bounded evidence.
- [1 November state](STATUS-2026-11-01.md): preserved as a historical snapshot.
- [Activation and bounded execution evidence](POST_ACTIVATION_EVIDENCE.md):
  the 26 October activation and 1 November checks remain dated evidence.

No fresh all-contract runtime comparison or security audit is implied by this
documentation revision. Operational services and private automation are not
part of the public release.
