# REPPO (AgentTokenV2) — Full Contract Graph, Base Chain

**Target:** `0xFF8104251E7761163fAC3211Ef5583Fb3f8583D6` ([Basescan](https://basescan.org/address/0xff8104251e7761163fac3211ef5583fb3f8583d6)) — "REPPO", Virtuals Protocol AgentTokenV2, paired against VIRTUAL.
**Chain:** Base (chainId 8453). **Report date / live-state snapshot:** 2026-08-15, block ≈50,013,400–50,013,539.
**Purpose:** pre-audit reconnaissance. This is a map, not a verdict — exploitability is explicitly out of scope. Every address below was independently resolved from on-chain state (RPC calls against `mainnet.base.org`), verified source (Etherscan V2 API), Blockscout, and cross-referenced against Uniswap/PancakeSwap/Base/Virtuals/Baseline's own official documentation where a genuineness claim is made.

Full verified source for every resolvable contract is archived under [`sources/`](./sources/) (see index at the bottom). Raw RPC/API evidence is under `raw-data/` in the working scratchpad referenced throughout.

---

## 0. tl;dr for the auditor

- The token's own logic (`AgentTokenV2`) is a clean, standard Virtuals template — no exotic tricks in what it does. **The risk is almost entirely in what surrounds it.**
- **Two plain EOAs (no multisig, no timelock) hold effectively total control** across REPPO and its supporting infrastructure:
  - `0xc31cf1168b2f6745650d7b088774041a10d76d55` owns the **ProxyAdmin of all three upgradeable proxies** REPPO depends on (its factory, its "vault," its tax recipient) — one key can rewrite any of that logic instantly.
  - `0xe220329659d41b2a9f26e83816b424bdacf62567` is **REPPO's own `owner()`**, **and** the factory's `DEFAULT_ADMIN_ROLE`, **and** the tax recipient's `ADMIN_ROLE`/`FEE_RATE_ADJUSTER_ROLE` — one key with sweep/redirect/blacklist power spanning the token, the fee flow, and (by self-granting a role) every other token the factory manages.
- REPPO's own two **registered, tax-aware** liquidity pools (Uniswap V2 + PancakeSwap V2) are now almost empty (~$68 combined). The real liquidity — **6.54% of REPPO's entire supply** plus ~$226K of VIRTUAL — sits in a **protocol-wide, multi-tenant "Baseline" singleton contract that is unverified on every explorer checked**, controlled by a 2-of-6 multisig, and completely invisible to REPPO's own tax/pool-recognition logic.
- A wallet that received 55% of REPPO's total supply during launch now holds only ~1% — **54% of the entire token supply moved out through a path this investigation did not trace.** This is the single highest-priority open thread below.
- Everything paired against REPPO downstream (VIRTUAL, the Uniswap router, both registered pools, the DEX factories) checked out as genuine, unmodified, byte-for-byte matches to canonical deployments.

---

## 1. The target

| | |
|---|---|
| Address | `0xff8104251e7761163fac3211ef5583fb3f8583d6` |
| On-chain form | **EIP-1167 minimal proxy** (45-byte bytecode: `363d3d373d3d3d363d73` + impl address + `5af43d82803e903d91602b57fd5bf3`) — confirmed by direct bytecode decode, not just Etherscan's label (Etherscan actually reports `Proxy: 0` for this address and shows source directly on it, which is misleading — see §7). |
| Real logic | `0x7BaB5D2e3EbdE7293888B3f4c022aAAAD88Ae2db` — verified `AgentTokenV2`, Solidity 0.8.26, deployed by `0x9547e85f3016303A2996271314BDE78b02021A28`. **Immutable** — EIP-1167 clones have no upgrade mechanism; this pointer can never change without redeploying an entirely new token. |
| Standard | ERC20, 18 decimals, fixed supply |
| `name()` / `symbol()` | REPPO / REPPO |
| `totalSupply()` | 1,000,000,000 REPPO (fixed at init, no mint function reachable post-deployment — confirmed by full source read) |
| `owner()` | `0xe220329659d41b2a9f26e83816b424bdacf62567` — **EOA**, tx count 2,826, no multisig, no ENS/public tag |
| `pendingOwner()` | zero — no ownership transfer in flight |
| `_factory` (storage) | `0xfc949b4c0852058a6c7529e5b1dcb65f2bf821d3` — matches this proxy's own deployer, confirmed by independent storage-layout cross-validation |
| `fundedDate()` | 1763743093 = 2025-11-21 16:38:13 UTC (initial-liquidity funding date) |
| `uniswapV2Pair()` | `0x70000c1cb3ee34a7323211607ac3162665b49549` |
| `liquidityPools()` | `[0x70000c1c...b49549, 0xe4f77967...0512c90]` — exactly 2, both discussed in §2 |
| `validCallers()` | **empty** — the bespoke code-hash allowlist exists in the ABI but has zero entries and is never read anywhere in the contract's own transfer/tax logic (confirmed by full source read); dead surface today, real consumer (if any) not identified |
| `blacklists` | mapping has **no enumeration and no events** on add/remove — spot-checked owner/factory/vault/tax-recipient/router/pool1/pool2, none blacklisted; full list can't be read from outside |
| Tax | 1.00% buy / 1.00% sell (100 bps each), swap threshold 1 bps of supply |
| `projectTaxRecipient()` | `0x7e26173192d72fd6d75a759f888d61c2cdbb64b1` |
| `vault()` | `0xc3538ddd84619e761b4c03caf2f785f79889958d` |
| `pairToken()` | `0x0b3e328455c4059eeb9e3f84b5543f74e24e7e1b` (VIRTUAL) |
| ETH balance (live) | **1.12171349 ETH** sitting on the proxy — sweepable via `withdrawETH` by owner or factory |
| Live standing approval | REPPO → Uniswap Router: **infinite** (`type(uint256).max`), confirmed live. Also VIRTUAL → same router: infinite (set in the same `_addInitialLiquidity` call). Router independently confirmed genuine (§5), so this does not amount to a live drain vector. |
| Privileged surface (`onlyOwnerOrFactory`, exercisable by **either** `owner()` or `_factory`) | `withdrawETH`, `withdrawERC20` (any token except REPPO itself), `setProjectTaxRecipient`, `setSwapThresholdBasisPoints`, `setProjectTaxRates` (decrease-only), `addLiquidityPool`/`removeLiquidityPool`, `addValidCaller`/`removeValidCaller`, `addBlacklistAddress`/`removeBlacklistAddress`, `addInitialLiquidity` |
| No pause mechanism | Confirmed absent — `Pause`-related errors exist only in a shared cross-project error library (`IErrors.sol`), not used anywhere in `AgentTokenV2.sol` itself. |

---

## 2. Downstream — everything REPPO depends on

### 2.1 The Virtuals factory (`_factory`) — narrower power today than the name implies, but its upgrade path isn't

| | |
|---|---|
| Proxy | `0xfc949b4c0852058a6c7529e5b1dcb65f2bf821d3` — `TransparentUpgradeableProxy` (OZ v5.2), verified |
| Implementation | `0xbc9f9cf21e15858c779634fbcf09da571632144d` — verified `AgentFactoryV6`, Solidity 0.8.26. Uses `AccessControl` (role-based), **not** `Ownable` |
| Live sanity checks | `tokenImplementation()` → `0x7bab5d2e...` (matches REPPO's own logic address exactly); `assetToken()` → VIRTUAL's real address — both confirm this is genuinely the factory that manages REPPO, not a coincidence |
| **What it can actually do to REPPO today** | Full source read: of REPPO's entire `onlyOwnerOrFactory` surface, the factory logic **only calls `addBlacklistAddress`/`removeBlacklistAddress`** on managed tokens, gated by `BONDING_ROLE`. It has **no** passthrough today for `withdrawETH`, `withdrawERC20`, tax changes, or pool-registry changes on REPPO. |
| **But this can change without REPPO's owner's involvement** | Whoever controls the factory's **upgrade** can add any passthrough at any time (see ProxyAdmin below) — at that point the factory's power over REPPO becomes exactly as broad as the owner's. |
| ProxyAdmin | `0xae464c714c95b62ae36c0d6d6cb952e3cb860f6e` — verified OZ v5.2 `ProxyAdmin`. `owner()` → `0xc31cf1168b2f6745650d7b088774041a10d76d55` — **EOA**, no multisig, no timelock. |
| `BONDING_ROLE` holders (can blacklist/unblacklist on every managed token, REPPO included) | `0xc3538ddd84619e761b4c03caf2f785f79889958d` (= REPPO's own `vault`, see §2.2), `0xacb04ab3a1076f4e38de1bac1e19e1c60ff343aa`, `0xa31bd6a0edbc4da307b8fa92bd6cf39e0fae262c` — **all three are contracts** (TransparentUpgradeableProxy pattern each); their own upgrade-admins were **not traced** (gap, §8) |
| `DEFAULT_ADMIN_ROLE` | `0xe220329659d41b2a9f26e83816b424bdacf62567` — same EOA as REPPO's `owner()`. Can self-grant `BONDING_ROLE` at will (root of the role tree). |
| `REMOVE_LIQUIDITY_ROLE` | same EOA above, plus contract `0xbfce3fbe9ce3a19adb8dbb096ea2cb2bb1073f95` (only reaches a different contract type, `AgentVeTokenV2`, not REPPO directly) |
| Deployment hygiene | Deployer `0x9547e85f3016303a2996271314bde78b02021a28` granted roles then fully renounced `DEFAULT_ADMIN_ROLE` — clean bootstrap-then-handoff pattern, no lingering deployer privilege. |

### 2.2 `vault` — not a passive holder; it's Virtuals' shared bonding-curve launchpad, wearing a second hat as a factory role-holder

| | |
|---|---|
| Address | `0xc3538ddd84619e761b4c03caf2f785f79889958d` — `TransparentUpgradeableProxy` (OZ v5.0.0), verified |
| Implementation | `0x28e667dc522286fc9d7811f0c141491dfa80a156` — verified **`BondingV2`**, Solidity 0.8.26. Multi-tenant launchpad/bonding-curve AMM (`tokenInfo` mapping keyed by token address) — **shared across many Virtuals tokens, not REPPO-specific.** Fresh launches via this path are now disabled (`_preLaunch` unconditionally reverts); it still serves legacy buy/sell/graduate flows for tokens like REPPO that launched before that restriction. |
| Why REPPO's `vault` points here | At REPPO's `initialize()`, **100% of the 1,000,000,000 supply was minted to this contract as "vaultSupply"** (`lpSupply` was 0) — this is Virtuals' bonding-curve/fair-launch model, not a team-vesting vault in the conventional sense. |
| Privileged functions | `setTokenParams`, `setProject60daysLaunchFee`, `setDeployParams`, `setLaunchParams`, ownership transfer — all `onlyOwner`. **No generic withdraw/sweep function exists in this implementation.** |
| Operational `owner()` (live) | `0xc31cf1168b2f6745650d7b088774041a10d76d55` — same EOA as the factory's ProxyAdmin owner. |
| ProxyAdmin | `0xba0967a2f741476bdd273eb12ac55a037cf5a718`, verified. `owner()` → **the same `0xc31cf1168b2f6745650d7b088774041a10d76d55`.** |
| Current REPPO balance | **0** — fully reconciled via the complete Transfer-log history for this address (6 events total, net inflow = net outflow = 1,342,801,508.65 REPPO). Not a live drain surface. |
| Current ETH balance | **1.0 ETH**, currently unreachable (no withdraw path in the live implementation) — only reachable if the master EOA upgrades the implementation to add one. |
| Historical REPPO flow (for context, not current risk) | 1B in (mint) → 450M out to the bonding pair/router (liquidity) → **550M out to `0x81f7ca6af86d1ca6335e44a2c28bc88807491415` ("teamTokenReservedWallet")** → 285M more cycled through the pair back to that same wallet → 57.8M out to REPPO's own token contract (graduation, used to seed the real Uniswap pool). **See §4.3 — that wallet's current live balance is dramatically lower than what it received; this is the top open thread in this report.** |

### 2.3 `projectTaxRecipient` — Virtuals' shared tax manager, holding real live funds

| | |
|---|---|
| Address | `0x7e26173192d72fd6d75a759f888d61c2cdbb64b1` — `TransparentUpgradeableProxy` (OZ v5.0.0), verified. Blockscout publicly tags it **"Virtuals Protocol: Tax Manager"** — confirms shared platform infrastructure, deployed ~9-10 months before REPPO's vault proxy. |
| Implementation | `0xb7a6c94b6c388e885b148da4b505ab2997bad72b` — verified **`AgentTax`**, Solidity 0.8.26. Role-based (`AccessControl`). Collects VIRTUAL (`taxToken`), swaps a share to USDC (`assetToken` = `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`), pays out to a per-agent `creator` and to `treasury`. |
| **`withdraw(token)`** | `ADMIN_ROLE`-gated — **sweeps the full balance of any token to `treasury`.** |
| `updateTreasury`, `updateSwapParams`, `setBondingV2/V4` | `ADMIN_ROLE` — can redirect where swept funds go and which router/asset is used. **Already exercised once**: router changed from an initial Aerodrome adaptor to the current one. |
| `updateCreatorForPrototypeV2Agents` (and 2 sibling functions) | `EXECUTOR_V2_ROLE` — redirects a given agent's fee-share `creator` address |
| Role holders (live, reconstructed from complete grant/revoke history + `hasRole()` spot-checks) | **`DEFAULT_ADMIN_ROLE`, `ADMIN_ROLE`, `FEE_RATE_ADJUSTER_ROLE` → `0xe220329659d41b2a9f26e83816b424bdacf62567`** (REPPO's own owner, again). `EXECUTOR_ROLE` → `0x2a30d3ea929ce3b59f6137537b2c92f7b830ce6c`. `EXECUTOR_V2_ROLE` → `0x81f7ca6af86d1ca6335e44a2c28bc88807491415` (**the same "teamTokenReservedWallet"** from §2.2) and `0x8e5017581b4e874189ca9c0ca7762086e29990ad`. |
| ProxyAdmin | `0xfd6d5b99ad1b676ff4cf7712965e393e9a3f5423`, verified. `owner()` → **`0xc31cf1168b2f6745650d7b088774041a10d76d55`** — the same master EOA a third time. |
| Current live VIRTUAL balance | **50,512.482548700446612897 VIRTUAL**, real and sweepable today by `0xe220...567` to `treasury` = `0xb51c52d9e5e41937b0100840b6c3cba6f7a57a0c` (unlabeled EOA). |
| Standing approval | **Infinite VIRTUAL approval, live**, from this contract to the current router `AeroAdaptor` (`0xef5318aaaec3850477eb4a97ba34d1dfb8809b09`). AeroAdaptor's own controller was **not traced** (gap). |

### 2.4 `pairToken` — VIRTUAL

| | |
|---|---|
| Address | `0x0b3e328455c4059eeb9e3f84b5543f74e24e7e1b` — verified `OptimismMintableERC20` fused with a **LayerZero OFT** base. Not a proxy (immutable). |
| Genuineness | **Confirmed independently** against Virtuals Protocol's own official whitepaper (`whitepaper.virtuals.io/.../virtuals-protocol-contract-addresses`, which lists this exact address for Base) and Basescan's own listing. High confidence, two independent primary/secondary sources. |
| `name()` / `symbol()` / `decimals()` / `totalSupply()` | "Virtual Protocol" / VIRTUAL / 18 / 496,924,828.54 (live) |
| Mint path 1 (live) | `bridge()` → `0x4200000000000000000000000000000000000010`, the **canonical OP-stack `L2StandardBridge` predeploy** (confirmed against Base's own docs) — the only realistic mint/burn path. `remoteToken()`/`l1Token()` → `0x44ff8620b8cA30902395A7bD3F2407e1A091BF73` on Ethereum L1, also confirmed against the same whitepaper page. |
| Mint path 2 (dead) | LayerZero OFT `lzReceive()` → internal `_mint()`, but gated by `onlyOwner` peer configuration. Live check: `owner()` = `address(0)` (renounced 2024-03-15, ~21h after deployment). Complete historical log scan: **zero `PeerSet` events, ever.** `_getPeerOrRevert` therefore reverts unconditionally — this path is provably inert for the token's entire post-2024-03-15 lifetime. |
| Not audited (gap) | The L1 VIRTUAL token's own mint governance on Ethereum mainnet (whoever controls that contract sits one hop upstream of the entire bridged supply, including everything REPPO's pools and tax recipient hold). Canonical bridge/Endpoint contracts' own source were matched by address, not re-read line by line. |

### 2.5 Uniswap V2 Router & Pool1 — genuine, byte-for-byte

| | |
|---|---|
| Router | `0x4752ba5dbc23f44d87826276bf6fd6b1c372ad24` — **byte-identical** (0-diff) to the official `Uniswap/v2-periphery` GitHub source, including the embedded CREATE2 init-code-hash constant. **Exact match** to the Router02 address in Uniswap's own official deployments docs for Base (chainId 8453). `factory()` → `0x8909Dc15e40173Ff4699343b6eB8132c65e18eC6` (also Uniswap's documented canonical Base factory). `WETH()` → `0x4200000000000000000000000000000000000006` (canonical OP-stack WETH9 predeploy, confirmed via Base's own docs). No injected logic found. |
| Pool1 | `0x70000c1cb3ee34a7323211607ac3162665b49549` — **byte-identical** to official `Uniswap/v2-core` `UniswapV2Pair.sol`. `factory()` matches the same canonical factory above. `token0`=VIRTUAL, `token1`=REPPO, both confirmed live. This is REPPO's own registered `uniswapV2Pair()`. |
| Live reserves | 58.816 VIRTUAL / 2,401.87 REPPO (≈$66 total) — thin; created 2025-11-18, funded 2025-11-21 (matches REPPO's `fundedDate()` exactly). Still the more active of REPPO's two registered pools (≈6× the swap count of pool2 over a trailing week, most recent swap essentially at report time). |

### 2.6 PancakeSwap V2 Pool2 — genuine, but arrived by a different path than pool1

| | |
|---|---|
| Address | `0xe4f77967b1675f0b8ce9dc484178c86600512c90` — verified `PancakePair`. `factory()` → `0x02a84c1b3BBD7401a5f7fa98a384EBC70bB5749E`, an **exact match** to PancakeSwap's own documented canonical Base V2 factory. `token0`=VIRTUAL, `token1`=REPPO, confirmed live. |
| Live reserves | 1.977 VIRTUAL / 84.72 REPPO (≈$2.23 total) — even thinner than pool1. |
| Origin | Created **2026-01-19T06:40:21Z** by an **unrelated third party** — an EIP-7702 delegated smart account (`0x4dFfA79a3dcDe8D72f5f7CB10d786c9756F2cC47`, a MetaMask-Delegation-Toolkit-style "Gator" wallet) that funded it and **still holds 100% of the LP token supply today** — liquidity here is not locked, not burned, unilaterally withdrawable by that account at any time. |
| Registration | Added to REPPO's `liquidityPools()` **~4.6 hours later, same day**, directly by REPPO's own `owner()` EOA (`0xe220...567`) calling `addLiquidityPool` — not by the factory. |
| Note on the task's "~78 day" hint | Neither pool1 (270 days old) nor pool2 (208 days old) matches a ~78-day pool age. That figure corresponds to the Baseline venue below, not either registered pool — flagging this mismatch rather than silently reconciling it. |

### 2.7 The real dominant liquidity venue: Baseline "Mercury" singleton — **unverified, multisig-controlled, protocol-wide**

This is the pool GeckoTerminal reports as REPPO's largest (~$675K, "78 days old") — but it mislabels the pool address as REPPO's own token address, which is impossible (REPPO's verified bytecode is only the 45-byte clone shown in §1, no AMM logic). The real contract:

| | |
|---|---|
| Address | **`0xc81Fd894C0acE037d133aF4886550aC8133568E8`** — confirmed directly from Baseline's own docs (`baseline.markets/docs/contracts`, listed as "Mercury (Singleton)"), and independently corroborated by: a diamond/facet-router bytecode signature, holding 50+ unrelated ERC-20 balances simultaneously (proving it's shared, not REPPO-dedicated), and an exact-second timestamp match between GeckoTerminal's claimed pool-creation time and a real on-chain REPPO-funding event into this address. |
| Verification status | **Unverified on Etherscan, Blockscout, and Sourcify — no source available anywhere.** This directly contradicts Baseline's own FAQ, which states "all contracts are verified on the block explorer." Treat all conclusions about its logic below as **bytecode-pattern inference, not source review.** |
| Current REPPO held | **65,400,684.34 REPPO — 6.54% of REPPO's entire 1,000,000,000 supply**, in one contract. |
| Current VIRTUAL held | 397,520.13 VIRTUAL (≈$226K at spot). |
| Architecture | Custom (non-EIP-1967) upgradeable diamond/facet router: a `selector → facet address` mapping at storage slot 4, `delegatecall`-dispatched per function. Whoever controls this mapping controls what code runs, for every token/market the singleton serves, REPPO included. |
| Owner | Storage slot 0 → `0x8044f710c58B6eA6a178CC540f9F1Cd758F7d1B2`, a **Gnosis Safe**, independently confirmed by Baseline's own docs as "Operations Multisig." Live `getOwners()`/`getThreshold()`: **2-of-6.** Signers: `0xBcd7e3f4160a5bdA89AcD38A8B3219D73cB274c2`, `0xDc6057020dEDE5A7A62471e798a4413F504E67d5`, `0xd12BD9f358396d18Cce7C4519cBC7F5023A44047`, `0xb7eb90494B0312407Afb40f2B5F203A038e9D1e8`, `0x2631dF86da733A440dE2500F63EB4e5cDa2023D1`, `0xdA9Bea3719cf644a92729001D36EbcCD594EafA7`. This is the **only multisig anywhere in the whole graph** — everything else in §2–§4 is single-EOA-controlled. |
| Timelock | An 8-hour delay clearly gates ownership-transfer and new-market authorization (bytecode-inferred). **Whether the same delay gates changes to existing facets/logic could not be determined from bytecode alone** — flagged, not assumed either way. |
| REPPO's own awareness | **None.** REPPO's tax/pool-recognition logic (§1) only recognizes pool1 and pool2. Trades through this singleton are invisible to REPPO's own contract — REPPO's now-primary trading venue sits entirely outside anything the token's code can see or constrain. |
| Discrepancy (unresolved) | Valuing this contract's raw REPPO+VIRTUAL balances at spot price gives ≈$1.117M — about 65% higher than GeckoTerminal's quoted $675,574 reserve figure. Working hypothesis: Baseline's documented "backing pool / buffer pool" split means only part of the balance is actively quoted. **Not confirmed on-chain** — a market-enumeration call attempt reverted against the unverified bytecode. |
| Related, unresolved | Sibling contract `0x22187040Deff717E881bB5AD66a65096c713D627` (deployed in the same tx as the singleton, role unknown, unverified). Flagged "Implementation" `0xa45806F1f1a0C981C0d6110a4DE6ca40B7062859` (also unverified). Active counterparty contract `0x7747F8D2a76BD6345Cc29622a946A929647F2359` ("BaseSettler," routing frequent REPPO transfers) — not investigated. |

### 2.8 Other pools GeckoTerminal shows (permissionless, no relationship to REPPO's own contract)

REPPO can be paired against anything by anyone without REPPO's cooperation. GeckoTerminal lists ~12 more pools beyond §2.5–2.7, none genuineness-checked individually (out of scope — they hold no privilege over REPPO), summarized for completeness:

| Pool | Venue | Reserve (USD) |
|---|---|---|
| REPPO/USDC 0.3% | Uniswap V3 | $168,169 |
| REPPO/WETH 0.3% | Aerodrome Slipstream | $24,435 |
| REPPO/WETH 0.05% | Hydrex Integral | $18,513 |
| GREPPO/REPPO 2% | Uniswap V4 | $19,073 |
| FREPP/REPPO 2% | Uniswap V4 | $18,569 |
| RSTRAT/REPPO 2% | Uniswap V4 | $15,727 |
| REPPO/ETH 15% / 20% | Uniswap V4 (×2) | $4,211 / $275 |
| vREPPO/REPPO | Uniswap V2 | $5,894 |
| REPPO/USDC 1% | PancakeSwap V3 | $2,334 |
| REPPO/WETH 1% | Aerodrome Slipstream | $362 |
| + a handful of sub-$500 pools | various | — |

**Note:** `GREPPO`, `FREPP`, `RSTRAT`, `vREPPO`, `ZFI` are **separate tokens**, not REPPO — their names are close enough to REPPO's branding to warrant a manual look at whether any are impersonation/copycat plays, but that determination requires investigating those tokens directly (out of this report's scope; flagged in §8).

---

## 3. Upstream — who holds power over REPPO

This is the "invisible from reading REPPO alone" side. Two plain EOAs recur across almost every privileged role found anywhere in the graph:

### 3.1 `0xc31cf1168b2f6745650d7b088774041a10d76d55` — the upgrade key

Owns the `ProxyAdmin` of **all three** upgradeable proxies REPPO depends on:
- Factory ProxyAdmin (`0xae464c714c95b62ae36c0d6d6cb952e3cb860f6e`)
- Vault/BondingV2 ProxyAdmin (`0xba0967a2f741476bdd273eb12ac55a037cf5a718`) — and is also that contract's direct `Ownable` `owner()`
- Tax-recipient/AgentTax ProxyAdmin (`0xfd6d5b99ad1b676ff4cf7712965e393e9a3f5423`)

**One private key can rewrite the entire logic of the factory, the bonding/vault contract, and the tax manager, instantly, with no multisig and no timelock anywhere in this chain.** A compromise here is not REPPO-specific — it's Virtuals-platform-wide, affecting every token sharing this infrastructure.

### 3.2 `0xe220329659d41b2a9f26e83816b424bdacf62567` — the operational key

- REPPO's own `owner()` — full `onlyOwnerOrFactory` power (§1): sweep REPPO's ETH/any-ERC20, redirect tax, manage the pool/blacklist/valid-caller registries.
- Factory `DEFAULT_ADMIN_ROLE` — can self-grant `BONDING_ROLE` at will, which reaches the blacklist passthrough on **every** token the factory manages, not just REPPO.
- Tax-recipient `DEFAULT_ADMIN_ROLE` + `ADMIN_ROLE` + `FEE_RATE_ADJUSTER_ROLE` — can sweep the tax recipient's live VIRTUAL balance to `treasury`, change its router/asset/treasury configuration.

Both `0xc31cf...d55` and `0xe220...567` are **plain EOAs** (zero bytecode, no ENS, no public tag on any explorer checked). No multisig or timelock guards either one, anywhere in the Virtuals-side control chain — a sharp contrast to the Baseline singleton (§2.7), which is at least behind a 2-of-6 Safe.

### 3.3 Standing approvals (live, confirmed)

| From | To | Amount | Risk assessment |
|---|---|---|---|
| REPPO contract → Uniswap Router | `0x4752ba5d...` | infinite | Router independently confirmed genuine (§2.5) — not currently exploitable |
| VIRTUAL (REPPO's held balance) → Uniswap Router | same | infinite | Same |
| Tax recipient → AeroAdaptor router | `0xef5318aa...` | infinite VIRTUAL | AeroAdaptor's own controller **not traced** — gap |

### 3.4 The Baseline multisig (§2.7)

2-of-6 Gnosis Safe with (subject to an unclear timelock scope) the ability to redirect the logic of the contract holding 6.54% of REPPO's supply. Better-governed than the Virtuals-side single-EOA chain, but the contract it controls is unverified.

---

## 4. Live state highlights & reality-vs-code findings

### 4.1 REPPO's own registered pools are functionally dead
Pool1 + pool2 combined hold **2,486 REPPO (~0.00025% of supply)** and ≈$68 total. The tax mechanism that only recognizes these two pools is now almost economically moot — the real trading activity has moved to venues (§2.7, §2.8) the token's own code doesn't know exist.

### 4.2 REPPO's own contract holds 5,871.24 REPPO in un-swapped, pending tax
`projectTaxPendingSwap()` = 5,871.237 REPPO, awaiting either the next qualifying transfer's autoswap or a manual `distributeTaxTokens()` call (permissionless, anyone can trigger it).

### 4.3 ⚠ Highest-priority open thread: 54% of total supply moved through an untraced path
The "teamTokenReservedWallet" (`0x81f7ca6af86d1ca6335e44a2c28bc88807491415`, confirmed live as a plain EOA) received **550,000,000 REPPO (55% of total supply)** from the vault/bonding contract during launch (§2.2). Its **current live balance, checked directly via `balanceOf` at report time, is only 9,991,988.31 REPPO (≈1.0%)**. That means **≈540,000,000 REPPO — 54% of the entire supply — left this single wallet** at some point after the initial transfer, via a path this investigation did not trace (no full transfer-log reconstruction was run on this wallet specifically). This wallet also holds `EXECUTOR_V2_ROLE` on the tax recipient (§2.3), so it isn't a bystander address — it's an actively-privileged one. **This is the single highest-value gap in this report** — resolving it (team distribution? OTC sales? market sales depressing the pools that are now nearly empty? transfers to yet another privileged address?) would materially change the picture of who currently holds REPPO in bulk.

### 4.4 Concentration snapshot (addresses actually checked — not a full holder census)
| Holder | REPPO | % of supply |
|---|---|---|
| Baseline singleton (§2.7) | 65,400,684 | 6.54% |
| Team wallet (§4.3), current | 9,991,988 | 1.00% |
| REPPO contract itself (pending tax) | 5,871 | 0.0006% |
| Pool1 + Pool2 (registered) | 2,486 | 0.00025% |
| Vault/BondingV2 | 0 | 0% |
| **Untraced** (§4.3) | ~540,000,000 | **~54%** |

A genuine top-holder census (this report checked only the addresses that surfaced organically from the graph, not an exhaustive holder list) would very likely surface where that 54% actually sits today.

---

## 5. Genuineness / surroundings summary

| Component | Verdict | Basis |
|---|---|---|
| VIRTUAL (pairToken) | **Genuine** | Matches Virtuals' own whitepaper + Basescan, canonical bridge address |
| Uniswap V2 Router | **Genuine** | Byte-identical to official GitHub source; matches Uniswap's own Base deployment docs exactly |
| Pool1 (Uniswap V2 pair) | **Genuine** | Byte-identical source; factory matches canonical Uniswap V2 Factory |
| Pool2 (PancakeSwap V2 pair) | **Genuine** | Factory matches PancakeSwap's own documented canonical Base factory |
| REPPO logic itself | **Standard, unmodified Virtuals AgentTokenV2 template** | Full manual source read, no injected logic found |
| Factory / Vault(BondingV2) / Tax recipient (AgentTax) | **Genuine Virtuals infrastructure, all verified source** | Consistent naming, consistent cross-references (`tokenImplementation()`, `assetToken()`), Blockscout third-party tag on the tax recipient |
| Baseline Mercury singleton | **Real protocol (confirmed via Baseline's own docs), but the deployed contract is unverified** | Contradicts Baseline's own "all contracts verified" claim — treat its logic as inferred from bytecode only, not proven |

---

## 6. Full node/edge list

See [`graph.json`](./graph.json) for a machine-readable version of every address, role, and relationship in this report.

---

## 7. Methodology notes (for the audit team's own reproduction)

- Etherscan V2 API's `proxy`, `account`, and `getcontractcreation` modules are **blocked** on the free-tier key used here, for Base specifically ("Free API access is not supported for this chain"). `contract` (source/ABI) works fine. All live-state reads in this report instead used direct JSON-RPC against `https://mainnet.base.org` (10-call batch cap, rate-limited on rapid sequential singles) and Blockscout's REST API (`base.blockscout.com`) as a free supplement — notably its legacy Etherscan-compatible `?module=logs&action=getLogs` path, which has no block-range cap, unlike raw `eth_getLogs` on the public RPC (capped at 10,000 blocks) or the Etherscan `logs` module (also blocked on this key).
- Etherscan shows `Proxy: 0` on REPPO's own address (§1) despite it being a real proxy (EIP-1167) — Etherscan's proxy-detection heuristic targets EIP-1967-style proxies and doesn't flag minimal clones the same way, even though it happens to display the implementation's source directly on the clone's page. Don't trust that field alone; this report cross-verified via raw bytecode decode.
- The correct EIP-1967 admin storage slot is `0xb53127684a568b3173ae13b9f8a6016e243e63b6e8ee1178d6a717850b5d6103` (64 hex chars). An early pass in this investigation used a copy of this constant truncated by one hex digit, which would read as a false all-zero/no-admin result; every proxy-admin finding in this report was cross-validated via a second method (bytecode-embedded immutable extraction and/or Blockscout's independent proxy detection) specifically to catch this, and all values above are corroborated by ≥2 independent methods.
- Function selectors were computed locally via `keccak256` (pycryptodome), verified against the well-known `transfer(address,uint256)` = `a9059cbb` before trusting any custom-computed selector.

---

## 8. Explicit list of what could not be resolved

Ranked roughly by how much it could be hiding:

1. **Where did the 54% of REPPO's total supply that left the "team wallet" go?** (§4.3) — no full transfer-log trace was run on `0x81f7ca6af86d1ca6335e44a2c28bc88807491415` beyond confirming the gap exists. Could be ordinary team distribution, OTC sales, market sales, or transfers to another privileged address entirely outside this graph.
2. **The three `BONDING_ROLE` contract-holders on the factory** (`0xacb04ab3a1076f4e38de1bac1e19e1c60ff343aa`, `0xa31bd6a0edbc4da307b8fa92bd6cf39e0fae262c`) and the second `REMOVE_LIQUIDITY_ROLE` holder (`0xbfce3fbe9ce3a19adb8dbb096ea2cb2bb1073f95`) — each is itself a proxy; their own upgrade-admins/owners were not traced. Any of them could hide another privileged caller reaching into REPPO's blacklist surface.
3. **AeroAdaptor** (`0xef5318aaaec3850477eb4a97ba34d1dfb8809b09`), which holds a live infinite VIRTUAL approval from the tax recipient — its own ownership/access control was not examined.
4. **The Baseline singleton is unverified** — every claim about its logic (facet-router pattern, timelock scope, backing/buffer pool split explaining the $675K vs $1.117M discrepancy) is bytecode-pattern inference, not source review. Its sibling contract (`0x2218704...`) and flagged "implementation" (`0xa45806F1...`) are also unverified and unexamined. The active counterparty contract "BaseSettler" (`0x7747F8D2...`) was not investigated at all.
5. **Real-world identity of every privileged EOA** — both master keys (`0xc31cf...d55`, `0xe220...567`), the deployer keys, the tax treasury (`0xb51c52d9...`), and the various executor-role holders carry no ENS name or public tag on any explorer checked. Whether these are Virtuals-team-controlled operational keys, a single compromised key, or something else cannot be determined from on-chain data alone.
6. **REPPO's blacklist** has no enumeration mechanism and emits no events on add/remove — only specific addresses can be spot-checked (checked: owner, factory, vault, tax recipient, router, pool1, pool2 — none blacklisted). A full current list isn't obtainable externally.
7. **`isValidCaller`/`validCallers`** — provisioned in REPPO's own ABI, currently empty, and not read anywhere in REPPO's own transfer/tax logic. If some other Virtuals contract is meant to consult this allowlist, that consumer wasn't identified.
8. **No full REPPO holder census was performed** — §4.4's concentration table reflects only addresses that surfaced organically from tracing the graph, not an exhaustive top-holders pull.
9. **The L1-side VIRTUAL token's own mint governance** (Ethereum mainnet, `0x44ff8620b8cA30902395A7bD3F2407e1A091BF73`) — whoever controls minting there is one hop further upstream of every VIRTUAL balance in this whole graph, including the tax recipient's and the Baseline singleton's. Not audited.
10. **Canonical infrastructure contracts (L2StandardBridge, LayerZero EndpointV2, both DEX factories) were verified by address-matching against official documentation, not by re-reading their own source line-by-line.**
11. **`GREPPO`, `FREPP`, `RSTRAT`, `vREPPO`, `ZFI`** — third-party tokens paired against REPPO on various DEXes (§2.8) with names close enough to REPPO's own branding to warrant a direct look at whether any are impersonation plays. Not investigated (they hold no privilege over REPPO's contract, but could matter for user-facing confusion/scam-adjacency).

---

## Source code index

All verified source retrieved during this investigation is under [`sources/`](./sources/), one folder per contract, each with a `_meta.json` (contract name, compiler version, proxy status) alongside the full Solidity source tree exactly as returned by Etherscan's verification record:

| Folder | Contract |
|---|---|
| `01-reppo-token-clone-and-logic/` | REPPO — `AgentTokenV2` (source as shown on the clone address; real bytecode is the 45-byte EIP-1167 pointer to `0x7BaB5D...`) |
| `02-factory-proxy/` | Factory `TransparentUpgradeableProxy` shell |
| `03-factory-impl-AgentFactoryV6/` | Factory logic — `AgentFactoryV6` |
| `04-factory-proxyadmin/` | Factory's `ProxyAdmin` |
| `05-vault-proxy/` | Vault `TransparentUpgradeableProxy` shell |
| `06-vault-impl-BondingV2/` | Vault logic — `BondingV2` |
| `07-taxrecipient-proxy/` | Tax recipient `TransparentUpgradeableProxy` shell |
| `08-taxrecipient-impl-AgentTax/` | Tax recipient logic — `AgentTax` |
| `09-pairtoken-VIRTUAL/` | VIRTUAL — `OptimismMintableERC20` + LayerZero `OFT` |
| `10-uniswap-v2-router02/` | Uniswap V2 `Router02` |
| `11-pool1-uniswap-v2-pair/` | Pool1 — `UniswapV2Pair` |
| `12-pool2-pancake-pair/` | Pool2 — `PancakePair` |
| `13-uniswap-v2-factory-canonical/` | Canonical Uniswap V2 `Factory` (Base) |
| `14-pancake-v2-factory-canonical/` | Canonical PancakeSwap V2 `Factory` (Base) |
| `15-baseline-singleton-UNVERIFIED/` | Baseline Mercury singleton — **no source available**, marker file only |

Vault and factory `ProxyAdmin` owner, and tax-recipient `ProxyAdmin` owner, all resolve to the same EOA — see §3.1.
