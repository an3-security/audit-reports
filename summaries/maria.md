# Maria — smart contract security audit

Final report dated 27 Oct 2026. Document reference AN3-SCA-2026-019, version 1.0.

PDF: [reports/2026-10-maria-smart-contract-audit.pdf](../reports/2026-10-maria-smart-contract-audit.pdf)

AN3 Security audited the Maria Uniswap v4 hook suite for Maria Liquidity Labs Ltd. between 15 Sep 2026 and 27 Oct 2026. The fix review ran from 11 Oct 2026.

## Scope

Repository: `maria-liquidity/maria-v4`

Audited commit: `50693d57a794d3b96a6df169627a48494c8094b3`

Final commit: `1eeacf9eea3a61b00300a1b986df905454e18c7e`

Chain: Base (8453) at launch; Unichain (130) planned.

Language / toolchain: Solidity 0.8.26 (via-IR, Cancun), Foundry; keeper in TypeScript.

The engagement covered the files below, plus the deployment scripts, keeper and configuration. Line counts in brackets are nSLOC for Solidity and non-blank, non-comment lines for TypeScript.

Contracts at the audited commit:

- `src/hooks/base/MariaBaseHook.sol` (88)
- `src/hooks/MariaDynamicFeeHook.sol` (212)
- `src/hooks/MariaTideOrderHook.sol` (486)
- `src/hooks/MariaIncentiveHook.sol` (341)
- `src/hooks/MariaPegCurveHook.sol` (297)
- `src/periphery/MariaRouter.sol` (402)
- `src/periphery/MariaIntentVerifier.sol` (131)
- `src/periphery/libraries/TransientPayer.sol` (46)
- `src/vault/MariaLPVault.sol` (438)
- `src/vault/MariaRangeStrategy.sol` (204)
- `src/oracle/MariaVolatilityOracle.sol` (236)
- `src/governance/MariaAccessManager.sol` (118)
- `src/governance/MariaTimelock.sol` (54)
- `src/libraries/MariaFeeMath.sol` (92)
- `src/libraries/PegCurveMath.sol` (154)

Scripts at the audited commit:

- `script/MineHookSalts.s.sol` (96)
- `script/DeployMaria.s.sol` (221)
- `script/ConfigureOracles.s.sol` (84)
- `script/TransferAdmin.s.sol` (62)

Keeper and ops at the audited commit:

- `keeper/src/tideMatcher.ts` (318)
- `keeper/src/oraclePusher.ts` (174)
- `keeper/src/rebalancer.ts` (201)
- `keeper/config/feeds.base.json`
- `ops/upgrade-runbook.md`, `ops/roles.md`, `ops/listing.md`

Uniswap v4-core, v4-periphery, Permit2, OpenZeppelin and Chainlink were assumed to behave as documented and were not reviewed, except for how Maria integrates with them. The front-end, the partner boost contracts, AWS account configuration beyond the keeper KMS key policies, and token economics were outside scope.

## Methodology

The review used AN3's Attack · Prove · Replay method: attack the system as an adversary would, prove each issue with a working exploit or a failing property, and replay that proof against the fix before closing anything.

Work covered line-by-line review of all 3,299 nSLOC, the scripts and the keeper; static analysis; a permission-bit linter against every mined address; Base mainnet fork tests; Foundry proofs of concept; stateful fuzzing; and symbolic checks of PegCurveMath and MariaFeeMath. A second operator reproduced every finding independently from the written steps before it was rated. Findings were rated on impact and likelihood.

Every fix commit was reviewed and every proof of concept was replayed against it. A finding is closed only when the original proof fails against the fix. The invariant campaign was re-run on the final commit. The report states that 28 of 28 findings were reproduced independently on the audited commit, and that 22 of 22 proofs for Fixed, Partially Fixed and Mitigated findings were replayed on the fix commits.

## Findings

The review identified 28 findings: 3 Critical, 6 High, 10 Medium, 6 Low and 3 Informational. After the fix review, 19 are Fixed, 3 Partially Fixed, 2 Mitigated, 2 Risk Accepted and 2 Acknowledged.

| ID | Title | Severity | Status |
| --- | --- | --- | --- |
| C-01 | Tide hook afterSwap is callable by anyone and credits TWAMM proceeds from a caller-supplied delta | Critical | Fixed |
| C-02 | PegCurve hook returns the wrong sign for the unspecified delta on exact-output swaps, paying out both tokens | Critical | Fixed |
| C-03 | Router unlockCallback trusts the payer encoded in callback data and can be entered from any unlock | Critical | Fixed |
| H-01 | Incentive hook address lacks the AFTER_REMOVE_LIQUIDITY bit, so withdrawn liquidity keeps earning rewards | High | Fixed |
| H-02 | Dynamic-fee hook keeps one global volatility state for every pool, so a throwaway pool can set fees on the main pools | High | Fixed |
| H-03 | Epoch rewards paid through donate() can be sniped by just-in-time liquidity at the current tick | High | Partially Fixed |
| H-04 | LP vault prices its shares from the pool's spot sqrtPriceX96, so share price can be moved within one transaction | High | Fixed |
| H-05 | Relayed swap intents have no nonce and a cached domain separator, so they can be replayed and reused across chains | High | Fixed |
| H-06 | Deployer EOA keeps DEFAULT_ADMIN_ROLE after set-up and can bypass the 48-hour timelock | High | Fixed |
| M-01 | Excess native ETH sent to the router is not refunded and can be swept by anyone | Medium | Fixed |
| M-02 | Fee-on-transfer and rebasing tokens break router settlement and vault accounting | Medium | Risk Accepted |
| M-03 | Dynamic fee is not clamped to MAX_LP_FEE, so extreme volatility makes every swap revert | Medium | Fixed |
| M-04 | Volatility oracle accepts stale Chainlink rounds and ignores the L2 sequencer uptime feed | Medium | Fixed |
| M-05 | Transient payer slot is not cleared, so it carries into later calls in the same transaction (ERC-4337 bundles) | Medium | Partially Fixed |
| M-06 | Hook deployment through the public CREATE2 deployer can be front-run, and the hook taken over through initialize() | Medium | Fixed |
| M-07 | Unbounded limit-order matching in afterSwap lets dust orders make swaps run out of gas and block the pool | Medium | Partially Fixed |
| M-08 | PegCurve amplification reads the PoolManager's raw token balances, which can be drained for a moment mid-unlock | Medium | Fixed |
| M-09 | Vault rebalance centres the new range on the spot tick and can be sandwiched with just-in-time liquidity | Medium | Mitigated |
| M-10 | First depositor can inflate the vault share price and take later deposits through rounding | Medium | Fixed |
| L-01 | Dynamic-fee hook accepts static-fee pools, which silently disables the volatility fee | Low | Fixed |
| L-02 | Vault maxDeposit and maxRedeem ignore the pause state, breaking ERC-4626 integrators | Low | Fixed |
| L-03 | PegCurve rounds swap output up, letting repeated tiny swaps leak dust from LPs | Low | Fixed |
| L-04 | Keeper runs on a plaintext hot key with unlimited token allowances and a single RPC endpoint | Low | Mitigated |
| L-05 | Oracle configuration sets heartbeats much longer than the real Base feed heartbeats | Low | Fixed |
| L-06 | Guardian can pause every hook and the vault at once with no delay, freezing Tide orders and withdrawals | Low | Risk Accepted |
| I-01 | Parameter and role changes emit no events | Informational | Fixed |
| I-02 | NatSpec gives fees in basis points while the code uses v4 pips, and describes callbacks the hook does not enable | Informational | Acknowledged |
| I-03 | Duplicated protocol constants, floating pragmas in scripts and leftover TODOs | Informational | Acknowledged |

## Notable findings

### C-01 — Tide hook afterSwap is callable by anyone

`MariaTideOrderHook.afterSwap()` had no `onlyPoolManager` check. The Tide hook overrode `afterSwap()` from `IHooks` instead of going through `MariaBaseHook`, so the modifier never ran. The function credited long-term order proceeds from the `delta` argument. A caller could pass a forged delta, inflate a stream's earnings factor, and claim tokens the hook held for other users' orders. The report states that no swap, flash loan or privileged role was needed, and that the drain fitted in one transaction. Status: Fixed.

### C-02 — PegCurve exact-output swaps paid out both tokens

On an exact-output swap, `MariaPegCurveHook` returned a negative unspecified delta as well as a negative specified delta. The hook told the PoolManager that it owed the swapper the input token as well as the output token. Anyone sending an exact-output swap received both tokens and paid nothing. Repeating the swap emptied the pool's reserves. Exact-input swaps were unaffected, which is why the client's exact-input tests passed. Status: Fixed.

### C-03 — Router unlockCallback trusted the payer in callback data

`MariaRouter.unlockCallback()` did not check that `msg.sender` was the PoolManager, and it settled from the `payer` encoded in callback data. Any contract that had itself called `unlock()` could call the router during an open session, name a victim as payer, and spend that victim's standing Permit2 allowance to the router. The report states that every Maria user who had used the router was exposed up to their allowance. Status: Fixed.
