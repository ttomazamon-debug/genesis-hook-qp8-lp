# Enalel routing evidence and integration status

Documentation revision: 1 December 2026. Source release: `qp8-lp-b958a867`.

## Public UniRoute allowlist: confirmed

The [official public configuration](https://github.com/Uniswap/uniroute-public/blob/68f8d6dc7264e4017d75287f81b99c550d9f46e0/src/lib/poolCaching/util/hooksAddressesAllowlist.ts) at commit
`68f8d6dc7264e4017d75287f81b99c550d9f46e0` defines `GENESIS_HOOK_V5_ON_BASE` as the exact QP8 address
`0xd6155ce86ff3a33f52493e08cf77d7bbdf21fffc` and includes that symbol in the Base chain allowlist.
The Git blob SHA is `462120301644fafb7e198c0d01214783cfde0be8`.
The observation was collected on 27 November and rechecked for this revision.
See the [machine-readable observation](../evidence/routing-allowlist-2026-11-27.json).

This supersedes treating public allowlist inclusion as unknown. It does not
establish when the hook was first added, which configuration runs on every
production server, or that every quote request will choose this pool. The
26 November commit date is the reviewed sync date, not proven admission date.
The [26 October application record](STATUS-2026-11-01.md) remains historical.

Uniswap's [routing guide](https://support.uniswap.org/hc/en-us/articles/48291859140621-Routing-for-hooked-pools)
separates routing eligibility from an audit or endorsement. Dynamic fees and
swap callback permissions require manual review under that guide.

## Execution, registry metadata and traffic attribution are separate

- Standard Universal Router fork execution with empty hookData is documented
  in [post-activation evidence](POST_ACTIVATION_EVIDENCE.md). It establishes
  tested compatibility, not every possible router action or exact-output support.
- A transaction using a known router address is not proof that it originated
  in the Uniswap Labs app or API. Third parties can call public routers.
- The [Hooklist registry](https://github.com/Uniswap/hooklist) supplies names and
  descriptions; a registry submission is not the routing allowlisting process.
- External-contract and ERC-4337 labels do not establish independent human
  users, organic flow, or whether a swap is economically beneficial to LPs.

## Quote and gas observations

The historical [1 November quotes](POST_ACTIVATION_EVIDENCE.md) remain unchanged.
A [later historical operator-fee A/B](../evidence/operator-fee-ab-2026-11-27.json)
used pinned block 53916098 and 24 local swaps. Fee 0 reduced receipt gas by
approximately 10.85–11.28% versus fee 50 in six matched cases. Raw outputs then
matched the vanilla controls; the separate operator charge was removed, not
new LP income created. No EconomicsRealized event occurred in those swaps.
Even at fee 0, total gas remained approximately 2.68–2.78 times the vanilla
control in this sample. L1 and other complete Base charges are excluded.

These are bounded historical experiments, not current market share, a claim
that every swap has the same cost, or a decision to change production fees.
Quote outputs exclude gas unless a measurement explicitly says otherwise.

## Developer Support confirmation: approved

On 29 November 2026, Uniswap Labs Developer Support confirmed under request
**261808** that the existing QP8 hook submission is approved and eligible for
routing. Support said pools using the hook are considered by the algorithm,
new pools are identified within 15 minutes, and additional major pairs require
a new submission with their pool details.

[Normalized confirmation](../evidence/routing-support-confirmation-2026-11-29.json).
The original response was checked in the connected mailbox; raw correspondence
and private headers are not published. This is stronger evidence than the
public allowlist alone. It is not a security audit, endorsement, guaranteed
volume or proof of the origin of any particular historical swap.

## Product name update

The public product name is now **Enalel**, formerly GenesisHook QP8 LP.
The approved hook address, pool ID and deployed code are unchanged. The
official `GENESIS_HOOK_V5_ON_BASE` constant remains its existing third-party
identifier. See [branding continuity](BRANDING.md).

Any notification to support or registry submission should identify this as a
display-name update for the same deployment, not a request for a new hook
approval. Approval of additional major pairs must not be inferred.
