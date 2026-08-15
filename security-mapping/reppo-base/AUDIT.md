# REPPO (Base) — Adversarial Security Audit

**Target:** REPPO `0xff8104251e7761163fac3211ef5583fb3f8583d6` (Base, chainId 8453) — EIP-1167 clone of `AgentTokenV2` at `0x7BaB5D2e3EbdE7293888B3f4c022aAAAD88Ae2db`.
**Scope:** protocol execution, asset movement, accounting, pricing, permissions, integrations — across REPPO and every contract it depends on or that holds authority over it, as archived under [`sources/`](./sources/).
**Companion:** [`REPORT.md`](./REPORT.md) is the reconnaissance map (who/what/where). This document is the exploitability verdict.

---

## Verdict

**Zero qualifying findings.**

No attacker-reachable path was found by which a low-capital or unprivileged actor can extract value from, or seize control of, REPPO or any source-available contract in its graph.

Every function that moves, mints, burns, or redirects funds in the source-available graph carries a guard, and each guard was individually checked for *being applied* and for *being correct* — not assumed from its name. There are no signature-gated value paths, no hardcoded or derivable credentials, no self-grantable privileges, and no uninitialized implementation or proxy anywhere in the package.

This is not the same as "the system is safe." The dominant risk in this graph is real and severe — it is simply a different class than the one this brief gates on. See [Why the centralization risk is not reported as a finding](#why-the-centralization-risk-is-not-reported-as-a-finding).

---

## 1. System model

**What backs each unit of value.** REPPO is a fixed-supply ERC20: 1,000,000,000 tokens minted once inside `initialize()` and never again — `_mint` is `internal` and its only two call sites are in `_mintBalances`, reachable exclusively from `initialize()`, which is `initializer`-guarded on a clone whose logic contract called `_disableInitializers()` in its constructor. The accounting identity is therefore the plain ERC20 one: `Σ _balances == _totalSupply`, with a second identity layered on top for tax:

```
projectTaxPendingSwap  ≤  balanceOf(address(this))
```

**Where value enters and leaves.**

| Path | Mechanism | Guard |
|---|---|---|
| Trade taxed | `_taxProcessing` skims 1% buy / 1% sell on transfers touching a registered pool; credits `_balances[address(this)]` and `projectTaxPendingSwap` | implicit (pool membership) |
| Tax → VIRTUAL | `_autoSwap` → `_swapTax` swaps accrued REPPO for VIRTUAL via Uniswap router, output to `projectTaxRecipient` | permissionless trigger, threshold-gated |
| Tax → recipient (raw) | `distributeTaxTokens()` transfers `projectTaxPendingSwap` REPPO to `projectTaxRecipient` | **permissionless** |
| ETH / foreign ERC20 sweep | `withdrawETH`, `withdrawERC20` | `onlyOwnerOrFactory` |
| Tax manager payout | `AgentTax._swapForAsset` swaps VIRTUAL→USDC, splits to `creator` + `treasury` | `EXECUTOR_ROLE` |
| Tax manager sweep | `AgentTax.withdraw(token)` → full balance to `treasury` | `ADMIN_ROLE` |
| Launchpad AMM | `BondingV2.buy/sell` → `FRouterV2` → `FPairV2` | user-facing; router calls `EXECUTOR_ROLE` |
| Graduation | `_openTradingOnUniswap` → `router.graduate` → factory → `addInitialLiquidity` → LP staked to founder | `BONDING_ROLE` |

**Where ultimate authority rests.** Two paths reach REPPO's privileged surface: `owner()` (an EOA) and `_factory` (`AgentFactoryV6`). The factory's reach into REPPO is narrower than `onlyOwnerOrFactory` implies — it exposes only `addBlacklistAddress`, `removeBlacklistAddress` (both `BONDING_ROLE`), and, via `executeBondingCurveApplicationSalt` → `_executeApplication`, a single call to `addInitialLiquidity`.

> **Correction to `REPORT.md` §2.1**, which states the factory "only calls `addBlacklistAddress`/`removeBlacklistAddress`". It also calls `IAgentTokenV2(token).addInitialLiquidity(address(this))` at `AgentFactoryV6.sol:230`. For REPPO this is already spent — `fundedDate = 1763743093 ≠ 0`, so `_addInitialLiquidity` reverts `InitialLiquidityAlreadyAdded()` permanently. The reach is real but the door is closed.

---

## 2. Invariants derived

1. **Supply**: `Σ _balances == _totalSupply`; no post-initialization mint is reachable.
2. **Tax solvency**: `projectTaxPendingSwap ≤ balanceOf(address(this))` at every reachable state.
3. **Transfer conservation**: for any `_transfer`, `Δ_balances[from] + Δ_balances[to] + Δ_balances[address(this)] == 0`.
4. **Balance freshness**: no balance written from a value read before an external call that could mutate it.
5. **Curve backing**: `FPairV2` sells are payable only from *real* `assetBalance()`; virtual `reserve1` never becomes a claim on funds that were never deposited.
6. **Curve monotonicity**: a buy-then-sell round trip returns no more than it consumed.
7. **Escrow atomicity**: `Application.withdrawableAmount` is never simultaneously non-zero and `status == Active` across a transaction boundary.
8. **Role integrity**: no role is grantable except by its admin role; no path self-grants.
9. **Initialization**: every implementation is un-initializable; every clone is initialized atomically with creation.
10. **Approval containment**: an allowance granted by a protocol contract is spendable only by the approved spender acting for that contract.
11. **Mint authority (VIRTUAL)**: minting is reachable only by the canonical L2 bridge.
12. **Fee attribution**: an agent's tax stream is redirectable only by that agent's founder or a role holder.

Every one of these holds. §3 records the attacks run against them.

---

## 3. Candidates considered and dismissed

Ranked by how close each came to surviving.

| # | Candidate | Why it does not survive |
|---|---|---|
| 1 | **Stale-balance clobber in `AgentTokenV2._transfer`** — `fromBalance` is read at line 727, an external call happens at line 730 (`_autoSwap` → Uniswap), and the stale value is written back at line 735. | The only REPPO balances mutated during the swap are `address(this)` and the pool. `_eligibleForSwap` (l.888) excludes both as `from_`: `!isLiquidityPool(from_) && from_ != address(this)`. `to` is written with `+=` on a fresh read, so a pool receiving a sell is credited correctly for both legs. Invariant 4 holds. |
| 2 | **Graduation escrow theft** — `updateApplicationThresholdWithApplicationId` sets `withdrawableAmount = assetBalance` with no status check, and `withdraw(id)` pays `withdrawableAmount` to `proposer` (an ordinary user). | The write and its consumption in `_executeApplication` are atomic inside `_openTradingOnUniswap`. Reentrancy into `withdraw` is blocked two ways: it shares the `locked` flag with `executeBondingCurveApplicationSalt`, and the only external call in the window (`safeTransfer` into the AgentToken) cannot reach `_autoSwap` because `_autoSwapInProgress` is still `true` until `addInitialLiquidity` runs. Invariant 7 holds. |
| 3 | **`AgentFactoryV6.withdraw(id)` is `public`** — for any unused `id`, the zero-value struct yields `status == Active` (enum 0) and `proposalEndBlock == 0`, so both `require`s pass. | The remaining gate is `msg.sender == proposer`, and `proposer` is `address(0)` for an unused id. In every attacker-reachable state `withdrawableAmount == 0`: `BondingV2` passes `applicationThreshold_ = 0`, and the only non-zero write is the atomic one in #2. Payout is 0. |
| 4 | **Creator bricks graduation** — the token creator calls `withdraw(id)` pre-graduation, flipping `status` to `Withdrawn`; `_executeApplication`'s `require(status == Active)` then reverts forever, freezing the curve's funds. | Real, but it is a self-inflicted DoS with no value extraction, reachable only by that token's own creator. `_preLaunch` reverts unconditionally (`BondingV2.sol:264`), so no new token can enter this state, and REPPO graduated long ago. Out of scope as a DoS; noted for the platform. |
| 5 | **Tax dumped into a near-dead pool** — `_swapTax` swaps up to 20 bps of supply (2,000,000 REPPO) with `minOut = 0` into pool1, which holds 2,401 REPPO / 58.8 VIRTUAL (≈$66). Anyone can trigger it, and anyone can donate REPPO to the contract to cross the 100,000-REPPO threshold. | The swap output goes to `projectTaxRecipient`, never to the caller. An attacker-as-LP recovers only their own donation while surrendering the pool's VIRTUAL: donate 100,000 REPPO (≈$1,360), pool pays out ≈58.8 VIRTUAL (≈$33) to the tax recipient — attacker is net negative. Reaching the threshold from genuine tax requires ≈$136,000 of volume through a $68 pool. Profit is negative and bounded; not disproportionate. |
| 6 | **Infinite REPPO + VIRTUAL approval from the token to the Uniswap router** (live, `type(uint256).max`). | Independently verified: all six `TransferHelper.safeTransferFrom` sites and the one `pair.transferFrom` in `UniswapV2Router02.sol` source funds from `msg.sender`. No router entrypoint spends a third party's allowance. Invariant 10 holds. |
| 7 | **Unlimited VIRTUAL mint via the LayerZero OFT path** — `lzReceive` → `_credit` → `_mint` would inflate the asset backing every pool and the tax manager. | Provably dead. `lzReceive` requires `msg.sender == endpoint` **and** `_getPeerOrRevert(srcEid) == origin.sender`; `_getPeerOrRevert` reverts `NoPeer` when `peers[eid] == 0`. `setPeer` is `onlyOwner`, and `owner()` is `address(0)` (renounced 2024-03-15) with zero `PeerSet` events ever. The only live mint is `onlyBridge` to the canonical `0x42…0010` predeploy. Invariant 11 holds. |
| 8 | **`AgentTax.updateCreator` is `public`** — it redirects an agent's share of swapped tax revenue. | Gated by `sender == recipient.creator`, seeded from `agentNft.virtualInfo(agentId).founder`. For an unknown `agentId` the struct is zero-filled, so the gate becomes `sender == address(0)` — unreachable. The storage write precedes the `require`, but a revert discards it. Redirecting one's *own* agent's fee stream is the designed behavior. Invariant 12 holds. |
| 9 | **`BondingV2.launch()` has no access control** — anyone can fire another project's launch, execute the creator's initial purchase, and set the anti-sniper tax clock. | Confirmed unguarded, but there is no gain: proceeds go to `teamTokenReservedWallet`, and buying immediately after incurs the freshly-reset 99% anti-sniper tax. Launch is *enabling* — trading is blocked until it runs. `launchExecuted` makes it one-shot; REPPO's is spent. |
| 10 | **`FPairV2` constant-product rounding** — `k` is frozen at `mint` while `swap` recomputes one side as `floor(k / other)`, so `reserve0 · reserve1 ≤ k` drifts downward. | Truncation always favors the pool. A buy of `a` followed by selling the proceeds back returns `(R1 + a) − floor(k/R0) ≤ a`, since `floor(k/R0) ≥ R1`. Worst case is an arithmetic underflow revert on dust trades — a DoS, not extraction. Invariant 6 holds. |
| 11 | **Fee evasion by splitting buys** — `(tax · amountIn) / 100` truncates to zero for small inputs, including the 99% anti-sniper tax. | Requires `amountIn < 2 wei` for the anti-sniper leg. At that size `getAmountsOut` returns 0 and the buy yields nothing. Uneconomic at any gas price. |
| 12 | **`AgentTax._swapForAsset` trusts `amounts[1]`** rather than a measured balance delta, then transfers that amount out of its own balance. | Reachable only by `EXECUTOR_ROLE`, and only exploitable by a malicious or compromised `router`, which is `ADMIN_ROLE`-set. Requires a privileged party to misact. |
| 13 | **Uninitialized implementation / clone front-running** — seizing a logic contract or racing a deterministic clone address. | All four implementations (`AgentTokenV2`, `AgentFactoryV6`, `BondingV2`, `AgentTax`) call `_disableInitializers()` in their constructors. Clones are initialized in the same call that creates them. The `bytes32(id)` salt is predictable, but only the factory can `CREATE2` at that address. Invariant 9 holds. |
| 14 | **Self-grantable roles.** | Across the entire non-library tree, `_grantRole` appears only inside `initialize()` (five sites); `_setRoleAdmin` is never called, so every role's admin is `DEFAULT_ADMIN_ROLE`. No function grants a role to `msg.sender`. Invariant 8 holds. |
| 15 | **`_totalSupply += uint128(amount)` truncation** in `_mint` — `maxSupply ≤ type(uint128).max` is checked in *whole tokens*, then multiplied by `10**18`, so a supply above ≈3.4 × 10²⁰ whole tokens desynchronizes `totalSupply` from `Σ balances`. | Supply params come only from the factory under `BONDING_ROLE`, and `_preLaunch` reverts. REPPO's 10²⁷ wei is 11 orders of magnitude below the bound. Unreachable, but worth fixing upstream. |
| 16 | **`projectTaxPendingSwap` is `uint128` incremented inside `unchecked`.** | Overflow needs ≈3.4 × 10¹³ × total supply in cumulative taxed volume. Not reachable. |
| 17 | **`AgentFactoryV6` mixes non-upgradeable `AccessControl`** (OZ v5.0.0, sequential `_roles` at slot 0) with ERC-7201-namespaced upgradeable bases behind a `TransparentUpgradeableProxy`. | A latent storage-layout hazard for *future* upgrades, not a live defect: the current layout is self-consistent and the role mapping reads correctly. Not attacker-reachable. Flagged for upgrade review. |
| 18 | **Pool2 liquidity is unilaterally withdrawable** — registered as a tax-aware pool, but created by an unrelated third party who holds 100% of its LP. | That is their own capital (≈$2.23) and their own right to withdraw. Removing it harms nobody's claim. |
| 19 | **Blacklist checks `to` only** (`_beforeTokenTransfer`, l.1197), never `from` — a blacklisted holder can still send. | Weakens the control's stated intent but grants no access to anyone else's funds. Noted, not a value path. |
| 20 | **Donation-inflated graduation** — donating to `FPairV2` inflates `balance()`/`assetBalance()` (real) without touching virtual reserves, and `graduate()` sweeps real balances. | The donation flows into the graduating token's own Uniswap liquidity. The donor funds it; no one extracts it. |

---

## Why the centralization risk is not reported as a finding

`REPORT.md` §3 documents two plain EOAs — `0xc31cf116…d55` (ProxyAdmin of the factory, the vault, and the tax manager) and `0xe2203296…567` (REPPO's `owner()`, factory `DEFAULT_ADMIN_ROLE`, tax manager `ADMIN_ROLE`) — with no multisig and no timelock. Between them they can rewrite the logic of three proxies, sweep REPPO's 1.12 ETH, sweep the tax manager's 50,512 VIRTUAL, redirect the tax stream, and blacklist arbitrary holders.

That is the largest exposure in this graph, and it is genuine. It is **not reported as a finding here** because this brief's access & authority gate requires that *"the attacker can reach the precondition themselves — not via admin error, not requiring a privileged party to misact."* Exercising any of the above requires the key holder to act or the key to be compromised. The guards are present and correctly enforced; the concern is who holds them, which is a governance property, not a missing check.

Stated plainly so it is not lost in a zero-findings verdict: **if either key is compromised, every conclusion in this document about fund safety is void.** The absence of a timelock means there is no window in which such an action could be observed and reacted to.

---

## 4. Assumptions and limitations

Ordered by how much a wrong assumption would change the verdict.

1. **The Baseline "Mercury" singleton (`0xc81Fd894C0acE037d133aF4886550aC8133568E8`) is unverified — no source on Etherscan, Blockscout, or Sourcify.** It holds **65,400,684 REPPO (6.54% of total supply)** and 397,520 VIRTUAL, and is REPPO's dominant trading venue. It could not be audited at all. If it contains an unguarded fund-mover, that is the single largest exposure in the graph and this audit would not have seen it. Everything asserted about it is bytecode-pattern inference.
2. **`FRouterV2` and `FFactoryV2` deployed addresses and live role holders were not in the mapping package.** Source was audited; on-chain role assignment was not verifiable. `FRouterV2` concentrates `graduate`, `approval`, `drainPrivatePool`, and `drainUniV2Pool` under `EXECUTOR_ROLE` — if that role is held by anything other than `BondingV2`, those become reachable by that party. `drainPrivatePool` is restricted to `isProject60days` tokens; REPPO is not one.
3. **Two of the three `BONDING_ROLE` holders on the factory (`0xacb04ab3…`, `0xa31bd6a0…`) are untraced proxies with no source in the package.** This is the one *latent* pattern worth re-checking: `updateApplicationThresholdWithApplicationId` performs no status check, so a `BONDING_ROLE` caller that sets `withdrawableAmount` **non-atomically** with `executeBondingCurveApplicationSalt` would open a real theft window for an ordinary token creator via `withdraw(id)` (candidate #2/#3 above). `BondingV2` is atomic and therefore safe; a `BondingV4` with a different sequencing would not be. **Recommend auditing those two contracts specifically against this pattern.**
4. **`AeroAdaptor` (`0xef5318aa…`) holds a live infinite VIRTUAL approval from the tax manager.** Unaudited, controller untraced. If it can be induced to pull, the tax manager's 50,512 VIRTUAL is exposed regardless of anything in `AgentTax`.
5. **`AgentNft`, `AgentVeTokenV2`, and `AgentDAO` implementations are not in the package.** `AgentTax`'s creator gate and the factory's graduation flow both depend on `AgentNft.virtualInfo()` returning honest `founder`/`tba` values. `AgentVeTokenV2.removeLpLiquidity` is the endpoint of `drainUniV2Pool`.
6. **This audit reads archived verified source, not deployed bytecode.** `REPORT.md` establishes source-to-bytecode correspondence for the canonical components; I re-derived the security-relevant conclusions from source and independently confirmed the two highest-leverage ones (router `msg.sender` sourcing, and the dead OFT mint path).
7. **The ≈540M REPPO (54% of supply) that left the team wallet is untraced** (`REPORT.md` §4.3). It is a holder-distribution question, not a code path, so it does not bear on the verdict — but it does bear on what a market-facing attack could move.

---

## 5. Recommendations

None of these are exploitable today. They are hardening against the states that make them exploitable.

1. **Add `require(_applications[id].status == ApplicationStatus.Active)`** to `updateApplicationThresholdWithApplicationId`, and have `withdraw` reject `withdrawableAmount == 0`. This closes limitation #3 structurally rather than relying on every current and future `BONDING_ROLE` caller being atomic.
2. **Enforce `maxSupply * 10**decimals ≤ type(uint128).max`** in `_processSupplyParams`, not `maxSupply` alone.
3. **Pass a real `minOut` to `_swapTax`** (or skip the swap when the pool cannot absorb the size). `minOut = 0` into a pool holding 0.00025% of supply guarantees the protocol's own tax revenue is lost whenever the threshold is crossed.
4. **Move `_roles` to namespaced storage** by using `AccessControlUpgradeable` in `AgentFactoryV6`, before the next upgrade rather than after.
5. **Check `from` as well as `to`** in `_beforeTokenTransfer` if the blacklist is meant to contain a holder rather than only block deliveries; add events so the list is auditable.
6. **Put the two master EOAs behind a multisig and a timelock.** This is the highest-value change available and the only one that addresses the section above.
7. **Publish source for the Baseline singleton**, or treat the 6.54% of supply it custodies as unaudited in any risk disclosure.

---

*Method: full manual source review of `AgentTokenV2`, `AgentFactoryV6`, `BondingV2`, `FRouterV2`, `FPairV2`, `FFactoryV2`, `AgentTax`, `OptimismMintableERC20`, and `UniswapV2Router02`; systematic guard enumeration across every state-changing external entrypoint; targeted verification of the Uniswap/PancakeSwap pair sources; adversarial tracing of each value and authority path against the invariants in §2.*
