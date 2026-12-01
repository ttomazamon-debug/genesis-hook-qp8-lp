# Enalel: dated deployment state

Documentation revision: **1 December 2026**. Frozen source release remains
`qp8-lp-b958a867`; this revision does not deploy or alter contracts.

This page separates evidence dates. It is not a live status endpoint. The newest
receipt/getter-backed LP lifecycle and accounting snapshot published here is
Base block **61741811**, **2026-11-24T16:45:37+00:00**. The metrics extraction has a separate
25 November cutoff; the public routing observation is dated 27 November. Support confirmed routing
eligibility on 29 November; the public product name became Enalel on 1 December.

| Property | Documented value / scope |
|---|---|
| Network | Base Mainnet, chain ID 8453 |
| Hook | `0xd6155ce86ff3a33f52493e08cf77d7bbdf21fffc` |
| Pool ID | `0xa409963d0e77a8f60d8d83caa7d3cd5b831d6e318ec3880b34ec3fff5a109cfe` |
| Latest documented tracked native NFT | **3242179** |
| Range | **[-202400, -201000)**; width 1400 ticks |
| NFT liquidity at 24 November snapshot | `230227867343871` |
| Pool tick at that snapshot | `-202116`; in range at that block only |
| Earlier tracked NFTs | 3162691, 3182122, 3219424; zero liquidity at that snapshot |
| Economics activation | Receipt-confirmed at block 53122259; observations and limits retained below |
| Observed economics allocation | Trader / LP / protocol / router / keeper: 40 / 35 / 20 / 0 / 5 |
| Separate operator fee | 50 pips = 0.005%; historical local fee-0 experiment did not change production |
| Public product name | Enalel (formerly GenesisHook QP8 LP) |
| Support routing confirmation | Approved / eligible, request 261808, 29 November 2026 |
| Published routing configuration | Exact QP8 address included in the pinned UniRoute Base allowlist |
| Independent published security audit | None claimed |

## Four-NFT position history

See [normalized lifecycle evidence](../evidence/lp-lifecycle-2026-11-24.json)
and [historical source boundaries](HISTORY.md). All four positions belong to
the same QP8 pool; changing the tracked NFT did not change its hook or PoolKey.

| NFT | Range | Mint block | Full exit block |
|---|---|---:|---:|
| 3162691 | [-199200, -197800) | 52989061 | 53286650 |
| 3182122 | [-199900, -198500) | 53300954 | 56921934 |
| 3219424 | [-201300, -199900) | 56964081 | 59935841 |
| 3242179 | [-202400, -201000) | 59951657 | Not exited through published snapshot |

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
