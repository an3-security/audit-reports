# MIL Token — smart contract security audit

Final report dated 11 Aug 2026. Document reference AN3-MIL-SCA-001, version 1.0.

PDF: [reports/2026-08-mil-token-smart-contract-audit.pdf](../reports/2026-08-mil-token-smart-contract-audit.pdf)

AN3 Security carried out a smart contract audit of the MIL token system for MIL Token. Preliminary findings went to the team on 18 Jul 2026. AN3 reviewed the fixes between 28 July and 5 August 2026. The final report was issued on 11 Aug 2026.

## Scope

The engagement covered four repositories at the listed commits. The on-chain programs and the keeper were reviewed line by line. For the deployment repository AN3 reviewed the authority and build configuration. For the app it reviewed the signing flow only. Remediation was reviewed against the fix commits named in each finding, up to programs commit `28fdd74`.

Ecosystem / chain: Solana mainnet-beta (reviewed on devnet deployments).

Language: Rust (Anchor 0.30.1), TypeScript.

In-scope size stated in the report: 4,581 lines of Rust in 32 files, 927 lines of keeper TypeScript, 334 lines of deployment scripts and configuration, and 435 lines of app signing code. Numbers in brackets are line counts.

`mil-token/mil-programs` at `c93d55c25dcde395fd7f4799657abf89952b61b3`:

- `programs/mil-token/src/lib.rs` (142)
- `programs/mil-token/src/instructions/initialize_mint.rs` (218)
- `programs/mil-token/src/instructions/update_fee_config.rs` (97)
- `programs/mil-token/src/instructions/harvest_and_withdraw_fees.rs` (156)
- `programs/mil-token/src/state.rs` (74)
- `programs/mil-hook/src/lib.rs` (288)
- `programs/mil-hook/src/state.rs` (112)
- `programs/mil-hook/src/blocklist.rs` (131)
- `programs/mil-staking/src/lib.rs` (126)
- `programs/mil-staking/src/instructions/initialize_pool.rs` (164)
- `programs/mil-staking/src/instructions/stake.rs` (231)
- `programs/mil-staking/src/instructions/unstake.rs` (209)
- `programs/mil-staking/src/instructions/claim.rs` (187)
- `programs/mil-staking/src/instructions/fund_rewards.rs` (118)
- `programs/mil-staking/src/instructions/close_position.rs` (96)
- `programs/mil-staking/src/state.rs` (168)
- `programs/mil-staking/src/math.rs` (121)
- `programs/mil-vesting/src/lib.rs` (102)
- `programs/mil-vesting/src/instructions/create_schedule.rs` (193)
- `programs/mil-vesting/src/instructions/release.rs` (158)
- `programs/mil-vesting/src/instructions/revoke.rs` (141)
- `programs/mil-vesting/src/state.rs` (97)
- `programs/mil-governance/src/lib.rs` (91)
- `programs/mil-governance/src/instructions/propose.rs` (152)
- `programs/mil-governance/src/instructions/approve.rs` (108)
- `programs/mil-governance/src/instructions/execute.rs` (214)
- `programs/mil-governance/src/state.rs` (119)
- `programs/mil-buyback/src/lib.rs` (84)
- `programs/mil-buyback/src/instructions/execute_buyback.rs` (246)
- `programs/mil-buyback/src/oracle.rs` (129)
- `programs/mil-buyback/src/state.rs` (71)
- `Cargo.toml` (38)

`mil-token/mil-keeper` at `2031f3435b71b0ba8d746abe66bc1064d3f1c97a`:

- `src/cranks/rewards-crank.ts` (236)
- `src/cranks/vesting-crank.ts` (181)
- `src/buyback/buyback-bot.ts` (284)
- `src/lib/tx.ts` (149)
- `src/config.ts` (77)

`mil-token/mil-deploy` at `750a51d41e56aa52f70c0fe3642cf2aba8298128`:

- `scripts/deploy.sh` (121)
- `scripts/transfer-authorities.ts` (104)
- `config/mainnet.toml` (66)
- `Anchor.toml` (43)

`mil-token/mil-app` (signing flow) at `d696474df0fd4670fca0e8ca556d116b93ee309d`:

- `src/hooks/useStake.ts` (172)
- `src/lib/signing.ts` (138)
- `src/components/ClaimPanel.tsx` (94)
- `next.config.js` (31)

Fix review of `mil-token/mil-programs` at `28fdd744015cd457720a918af16cda2eb849c209`: the same files as above, plus `compact_epochs.rs` and `migrate_v1_position.rs`.

Out of scope: Token-2022, Jupiter, Pyth and Squads programs; the cloud host and secrets store of the keeper; RPC providers; the rest of the web app; and token economics beyond how the code applies them. Tests, migrations and devnet-only scripts were read for context but not audited. Mainnet deployment had not happened at the report date.

## Methodology

The review used AN3's Attack · Prove · Replay method: attack the system as an adversary would, prove each issue with a working exploit or test, and replay that proof against the fix. A finding is closed only when the original proof fails against the fixed code.

Work covered line-by-line review of all six programs and the keeper, configuration review of deployment, and signing-flow review of the app. Static analysers, clippy lints and dependency audits widened coverage. Every suspected issue was turned into a LiteSVM exploit or a Trident property. A second operator reproduced each finding independently from the written steps; anything that did not reproduce was dropped. Findings were rated by impact and likelihood. Every proof was replayed against the fix commits, and all fuzzing campaigns were re-run.

## Findings

The review identified 23 findings: 1 Critical, 5 High, 8 Medium, 5 Low and 4 Informational. After the remediation review, 14 are Fixed, 3 Partially Fixed, 2 Mitigated, 2 Risk Accepted and 2 Acknowledged. The report also states that 16 of 23 findings are fixed or mitigated.

| ID | Title | Severity | Status |
| --- | --- | --- | --- |
| C-01 | Type cosplay in claim: forged stake positions drain the reward vault | Critical | Fixed |
| H-01 | Transfer hook can be called outside a transfer, so anyone can forge loyalty volume | High | Fixed |
| H-02 | Arbitrary CPI in execute_buyback hands the treasury PDA signature to any program | High | Fixed |
| H-03 | Non-canonical bumps let one wallet open many boosted positions in the same pool | High | Fixed |
| H-04 | Staking credits the gross amount and ignores the Token-2022 transfer fee, so the vault becomes insolvent | High | Fixed |
| H-05 | Governance execute does not bind the approved accounts, so the executor can swap them | High | Partially Fixed |
| M-01 | Buyback trusts Pyth prices with no age, confidence or status check | Medium | Fixed |
| M-02 | Reward accumulator precision rounds small emissions to zero | Medium | Fixed |
| M-03 | Manual close leaves position data in place, so a revived account can collect the loyalty bonus again | Medium | Fixed |
| M-04 | Recipient stats seed reads the mint field, so every recipient shares one PDA | Medium | Fixed |
| M-05 | Unbounded reward-epoch list can push claim and unstake past the compute limit | Medium | Mitigated |
| M-06 | Blocklist realloc refunds too much rent, then blocks further removals | Medium | Fixed |
| M-07 | One hot key holds the upgrade authority for all six programs and every mint authority | Medium | Partially Fixed |
| M-08 | Buyback keeper runs on a fixed schedule with a plaintext hot key and 3% slippage over public RPC | Medium | Mitigated |
| L-01 | Release profile turns off overflow checks, and u128 → u64 casts truncate silently | Low | Fixed |
| L-02 | Vesting assumes 30-day months and exact validator clock time | Low | Acknowledged |
| L-03 | Fee configuration accepts any rate up to 100% and any maximum fee | Low | Fixed |
| L-04 | App asks for an unlimited delegate approval and signs without simulating | Low | Partially Fixed |
| L-05 | Vesting crank hides failures and re-sends with an expired blockhash | Low | Risk Accepted |
| I-01 | Planned staking "notify" call from the hook would trip Solana's reentrancy rule | Informational | Acknowledged |
| I-02 | Programs not built reproducibly and IDL authority left with the deployer | Informational | Fixed |
| I-03 | Several admin actions emit no event | Informational | Fixed |
| I-04 | Leftover legacy code, repeated error codes and magic numbers | Informational | Risk Accepted |

## Notable findings

### C-01 — Forged stake positions could drain the reward vault

The `claim` instruction took the caller's stake position as an `UncheckedAccount` and decoded it by hand so that legacy v1 positions would keep working. It did not check who owned the account or what kind of account it was. A caller could pass any account whose bytes decoded as a `PositionV2`. The owner and pool checks only compared fields the attacker wrote. The pool authority PDA then signed a transfer from the reward vault. The report states that anyone could empty the reward vault in a single transaction, with no stake and no privileged key. Status: Fixed.

### H-04 — Staking credited the gross amount and ignored the Token-2022 transfer fee

The MIL mint has the TransferFeeConfig extension set to 100 basis points with a 5,000 MIL cap per transfer. On stake, `transfer_checked` moved `amount` from the user, but the vault received `amount - fee`. The program still credited the full amount to the position and to `total_staked`. `fund_rewards` had the same problem. Each stake below 500,000 MIL created a 1% shortfall. The last stakers to leave could not withdraw. Status: Fixed.

### H-05 — Governance execute did not bind the approved accounts

A proposal stored the target program and the instruction data. The accounts for the CPI came from `remaining_accounts` at execution time and were not compared with anything the members approved. A proposal to transfer tokens from the treasury to a named destination could be executed with a different destination account. After the fix, proposals store a SHA-256 hash of the ordered account pubkeys and execute checks it. The hash does not cover `is_writable` or `is_signer`, and execute is still open to anyone. AN3 rates what is left as Low. Status: Partially Fixed.
