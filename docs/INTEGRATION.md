# Enalel integrator guide: QP8 LP

This is an evidence map for the frozen deployed release, not a new execution
implementation. See [deployment identities](../deployments/base-8453.json),
[architecture and authority](ARCHITECTURE.md), and [routing status](ROUTING.md).

## Supported surface

- Base chain ID **8453**, WETH18 / native USDC6, dynamic-fee flag **8388608**,
  tick spacing **100**. Use the full PoolKey from the release, not the current NFT
  identifier as a pool identifier.
- **Exact-input only**. Exact-output requests are deliberately rejected.
- Standard Universal Router execution with empty hookData was exercised on
  disposable forks in both directions. Explicit alternate-beneficiary
  attribution and router reward registration are separate controls.
- Do not assume a universal fixed LP fee. The hook chooses a dynamic fee;
  the separate operator charge and possible realized rebate must be accounted
  for in the executed result. Native LP fees and position-indexed rewards are
  separate streams. Unclaimed rewards are not immediately spendable swap output.
- An LP range migration changes the tracked NFT, not the hook/pool identity.

## Existing bounded evidence

| Case | Existing evidence | Boundary |
|---|---|---|
| Rewards-on WETH18/USDC6 swaps in both directions | 1 November disposable production-pool forks | Not every reachable state or router version |
| Empty hookData, ordinary/prepaid action controls | 1 November post-activation report | Historical tested action ordering only |
| Full/partial inputs, consecutive v4 actions, cleanup and rejection cases | 15 project-run integration tests | Source-identical test hook, 18/18 tokens and spacing 10; not the full production state space |
| Operator fee 50/0 versus vanilla | Historical block 53916098, 24 local swaps | No active EconomicsRealized events in this A/B |
| Four native NFTs and realized native LP fee accounting | 24 November receipt/getter evidence | No claim of hook-specific uplift versus an identical vanilla LP strategy |

Details and limits: [post-activation evidence](POST_ACTIVATION_EVIDENCE.md),
[pilot results](PILOT_RESULTS.md), [routing evidence](ROUTING.md).

## Execution and review requirements

Preserve exact raw-unit amounts, output limits and deadlines. Use an isolated
simulation for the intended route/action sequence; do not generalize a prior
successful fork swap to arbitrary multihop, partial-fill or crossing states.
Oracle freshness, custody/controller state and adapter/ledger dependencies can
affect execution availability. There is no claim of unconditional fail-open
behavior or complete trace coverage. Integrators must handle rejection.

The public repository contains compiler closures and integrity CI, not the
private operational/test environment. A separately scoped reproducible review
package is needed for independent testing. Production credentials are never a
dependency of the public build. No signing or deployment workflow is supplied.
