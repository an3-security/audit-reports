# Game Theory — smart contract security audit

Final report dated 23 Mar 2026. Document reference AN3-GMT-SCA-001, version 1.0.

PDF: [reports/2026-03-game-theory-smart-contract-audit.pdf](../reports/2026-03-game-theory-smart-contract-audit.pdf)

AN3 Security audited the Game Theory smart programs for Game Theory. The project is a staking, vesting and bonding curve system written in Rust for Solana (SOL). Preliminary findings were shared on 27 Jan 2026. The final report was issued on 23 Mar 2026.

## Scope

The engagement covered the repositories, commits and files listed below. Remediation was reviewed against the fix commits referenced in each finding.

Project type: Staking, Vesting & Bonding Curve.

Ecosystem / chain: Solana (SOL).

Language: Rust.

Methods: Manual Review, Static Analysis.

The dashboard states: 2 repositories, 3 files, 2 commits. The in-scope table lists the same repository twice:

Repository: `DanteScott/unity-protocol`

Commit `43990f500614d654e3bd32a1082abaf7fdca7e6a`:

- `programs/staking/src/lib.rs`
- `programs/vesting/src/lib.rs`
- `programs/vesting_curve/src/lib.rs`

Commit `983c0df3f48092b79cd43f694889ca467d380198`:

- `programs/staking/src/lib.rs`
- `programs/vesting/src/lib.rs`
- `programs/vesting_curve/src/lib.rs`

Only the files and commits listed above were reviewed. Deployment scripts, tests, front-ends and off-chain services were out of scope. Third-party libraries and external programs were assumed to behave as documented. Deployment configuration, key management and token economics outside the code were not assessed.

## Methodology

The review was manual-first. Every function that moves value, changes state or enforces a permission was read line by line. Automated tooling was used to widen coverage. Each candidate issue was confirmed against the code, and where useful against a test or simulation, before it was reported.

The report lists five phases: scope and threat model; manual code review; static and dynamic analysis; validate and rate findings from likelihood and impact; fix review and re-test. Manual review and static analysis were used. Formal verification and dynamic testing were not used.

Focus areas included access control, custody and accounting, arithmetic, account and input validation, external calls, availability, economic attacks, and upgradeability and configuration.

## Findings

The review identified 75 findings: 6 Critical, 19 Major, 31 Medium, 11 Minor, 7 Informational, plus 1 Centralization item. By the end of the remediation review, 65 of 75 findings (87%) were resolved, 3 partially resolved and 7 acknowledged by the team without code changes.

| ID | Title | Severity | Status |
| --- | --- | --- | --- |
| GAT-01 | Unrestricted Signer Can Drain Forfeited Rewards Pool Via distribute_staking_rewards | Critical | Resolved |
| GAT-42 | Missing Pre-Supply Check Allows Malicious Creator To Pre-Mine And Rug Pull | Critical | Resolved |
| GAT-46 | distribute_wsol_fees Is Permissionless And Can Drain WSOL Treasury | Critical | Resolved |
| GAT-47 | Unauthorized Token Burning In burn_token_fees | Critical | Resolved |
| GAT-58 | claim_lp_fees Trust Boundary Violation Enables Fund Redirection And Arbitrary CPI Execution | Critical | Resolved |
| GAT-68 | Reward Inflation Via Unverified Stake/Vesting State Accounts In Referral Math | Critical | Resolved |
| GAT-28 | Centralization Related Risks And Upgradability | Centralization | Acknowledged |
| GAT-02 | Unconstrained Forfeit_vault Allows Privileged Redirection Of Staking Rewards During Migration | Major | Resolved |
| GAT-03 | End-Of-Sale Token Capping Can Overcharge Buyers Without Refund | Major | Resolved |
| GAT-04 | Attackers Can Redirect Penalty Funds To Arbitrary Token Accounts In unstake Function | Major | Resolved |
| GAT-05 | Missing Vesting Program Validation Enables Reward Accounting And Distribution To Be Hijacked | Major | Resolved |
| GAT-07 | Penalty Distribution Bypass Via Unbound Forfeit_vault In Vesting Claims | Major | Resolved |
| GAT-08 | Missing Access Control Allows Unauthorized Forfeit Manipulation | Major | Resolved |
| GAT-29 | Incorrect Authority Passed To build_add_forfeits_instruction In unstake Function | Major | Resolved |
| GAT-38 | Potential DoS Attack In buy Function | Major | Resolved |
| GAT-41 | Token→WSOL Swap Uses Wrong If Condition, Causing Failure/Blocked Execution | Major | Resolved |
| GAT-50 | Missing Validation Of Referrer Payment Destinations Allowing Reward Theft | Major | Resolved |
| GAT-52 | Referral Accumulator Double-Counts When One Pool Is Empty | Major | Resolved |
| GAT-60 | Unvalidated LP Pool And Referral Accounting Inputs In Claim_lp_fees Enable Reward Loss And Mis-Accounting | Major | Resolved |
| GAT-66 | No Enforcement That curve_authority_wsol_account And Payout Accounts Are WSOL Accounts | Major | Resolved |
| GAT-70 | Blind Byte-Offset Parsing Of forfeited_rewards Without Discriminator/Mint/Owner Validation Can Miscompute Rewards | Major | Resolved |
| GAT-74 | User-Controlled Epoch_1_start_time Lets CPI Caller Arbitrarily Change Vesting Pace | Major | Resolved |
| GAT-77 | Unchecked vesting_program Used In build_add_forfeits_instruction | Major | Resolved |
| GAT-78 | Permanent Denial Of Service Via Pre-Creation Of Forfeit Vault ATA | Major | Resolved |
| GAT-79 | Failure To Revoke Freeze Authority Enables Creator To Permanently Lock User Funds | Major | Resolved |
| GAT-85 | Referral Fund Insolvency Due To Commingled Funds In claim_lp_fees | Major | Resolved |
| GAT-06 | Insufficient Access Control In Batch Processing Leads To Potential Data Manipulation | Medium | Resolved |
| GAT-10 | Unauthenticated Signer Can Inflate Staking Forfeits Bookkeeping Via add_staking_forfeits | Medium | Resolved |
| GAT-11 | Rewards Accrue From Contract Init While Pool Is Empty, Overpaying The First Staker | Medium | Resolved |
| GAT-12 | Incorrect Price Calculation Leads To User Financial Loss | Medium | Partially Resolved |
| GAT-14 | Can_migrate() Token Sufficiency Check Is Logically Ineffective | Medium | Resolved |
| GAT-15 | Incomplete And Unsafe SOL Distribution During Migration | Medium | Resolved |
| GAT-16 | Batch Vesting Emits Success Without Executing State Transition | Medium | Resolved |
| GAT-17 | Integer Division Precision Loss Leads To User Reward Loss | Medium | Resolved |
| GAT-18 | Unrestricted Schedule Initialization Enables Permanent Vesting Schedule Squatting (DoS) | Medium | Resolved |
| GAT-19 | Risk Of Permanent Token Lockup In fund_curve_vault | Medium | Resolved |
| GAT-20 | Permanent Denial Of Service Via Pre-Created Associated Token Account In InitializeCurve | Medium | Resolved |
| GAT-21 | migrate Computes LP/DAO/Platform SOL Splits But Never Transfers SOL Out Of The Curve Vault | Medium | Resolved |
| GAT-22 | Reward Over-Accrual Issue In update_rewards | Medium | Resolved |
| GAT-30 | Early Unstake Penalty Bypass Via Staleness Of Stake Start Time In stake | Medium | Resolved |
| GAT-31 | Path-Dependent Forfeit Multiplier Enables Claim-Partitioning Advantage | Medium | Resolved |
| GAT-39 | Vesting Curve Initialization Is Unrestricted And Can Be Front-Run | Medium | Resolved |
| GAT-49 | Referral Reward Shares May Be Permanently Lost | Medium | Resolved |
| GAT-54 | Incorrect Flash Rent Recovery Logic | Medium | Resolved |
| GAT-59 | Zero Daily Amount Calculation Leads To Vesting Schedule Creation Failure | Medium | Acknowledged |
| GAT-61 | Rounding Down In Token Distribution Factor Leads To Potential Token Shortage | Medium | Resolved |
| GAT-63 | LP Creation Transfers 100% Of Raised SOL Despite migrate() Computing A 75/20/5 Split | Medium | Resolved |
| GAT-67 | Capping total_amount Without Capping daily_amount / initial_unlock Can Make Vesting Schedule Creation Impossible | Medium | Resolved |
| GAT-69 | Burning Fee Tokens Desynchronizes The Fee Tracker | Medium | Resolved |
| GAT-72 | Vesting Stops After 100 Epochs Or When Small Rates Zero Out, Permanently Underpaying Users | Medium | Resolved |
| GAT-73 | User Overpays SOL When Token Allocation Is Capped Near Curve Exhaustion | Medium | Resolved |
| GAT-75 | Hardcoded Liquidity And Price Parameters Break Factory Semantics In Create_lp_pool | Medium | Partially Resolved |
| GAT-76 | Vesting Can Accrue Before Epoch_1_start_time Due To Cursor Starting At Schedule_start | Medium | Resolved |
| GAT-80 | Retroactive Reward Claiming Via Desynchronized Staking Balance Updates | Medium | Partially Resolved |
| GAT-81 | Stake Vault Account Is Not Uniquely Bound To The Staking Pool | Medium | Resolved |
| GAT-82 | Permanent Yield Loss Due To Incorrect Reward Timer Update In update_rewards | Medium | Resolved |
| GAT-86 | Curve Account Not Bound To mint Enables Cross-Token treasury_points Manipulation | Medium | Resolved |
| GAT-23 | Bonding May Never Complete | Minor | Resolved |
| GAT-24 | Meaningless Result\<bool\> In can_migrate | Minor | Resolved |
| GAT-25 | Front-Running Risk In Configuration Initialization | Minor | Resolved |
| GAT-32 | Silent Truncation In calculate_pending_rewards | Minor | Resolved |
| GAT-33 | Costless Refund Enables Economic Griefing Via Bonding Curve Manipulation | Minor | Acknowledged |
| GAT-55 | Missing Slippage Protection In claim_lp_fees | Minor | Acknowledged |
| GAT-64 | Precision Loss Issue In calculate_50_50_rewards | Minor | Resolved |
| GAT-65 | Out-Of-Bounds Indexing In Claim_lp_fees Causes Deterministic Panic (DoS) | Minor | Resolved |
| GAT-83 | Refunds Allow Near-Zero-Cost Price Manipulation By Temporarily Inflating Then Reducing Bonding-Curve Progress | Minor | Acknowledged |
| GAT-84 | Precision Loss In Forfeit Calculation Allows Penalty-Free Claims | Minor | Resolved |
| GAT-89 | Arbitrary Caller Can Permanently Create Underfunded Vesting Schedules | Minor | Resolved |
| GAT-27 | Unused State Variable Leads To Code Inefficiency | Informational | Resolved |
| GAT-34 | Stale Reward Calculation In get_pending_rewards | Informational | Resolved |
| GAT-35 | InitializeCurve Mint Authority Constraint Can Panic On Fixed-Supply Mints | Informational | Resolved |
| GAT-36 | Unused REX And DAO Forfeit Balances Remain Locked In forfeit_vault | Informational | Resolved |
| GAT-37 | Vesting Rate Reduction May Silently Strands Unvested Tokens | Informational | Acknowledged |
| GAT-40 | Test-Only Constants Left In Production-Sensitive Code | Informational | Acknowledged |
| GAT-87 | Lack Of Check mint In ClaimReferralRewards | Informational | Resolved |

## Notable findings

### GAT-01 — Any signer could drain the forfeited rewards pool

`distribute_staking_rewards` in the vesting program required `authority` only to be a signer. It did not check that the signer was the staking program's `stake_authority` PDA. An attacker could pass a valid `forfeited_rewards` PDA, set their own token account as recipient, sign with any keypair, and drain the forfeited rewards pool. Status: Resolved.

### GAT-42 — initialize_curve did not check that mint supply was zero

`initialize_curve` minted a fixed supply into the curve vault and did not check that `token_mint.supply == 0`. An attacker could pre-mint tokens, transfer mint authority to the expected PDA, then call `initialize_curve`. Circulating supply would then exceed the supply the program and buyers assumed. After users bought from the curve and liquidity was created, the attacker could dump the pre-minted tokens and extract raised SOL. Status: Resolved.

### GAT-46 — distribute_wsol_fees was permissionless

`distribute_wsol_fees` had no caller authorization. The destination account was caller-controlled. The program signed with `curve_authority` and transferred WSOL from `curve_authority_wsol_account`. Anyone could drain the WSOL held by that account. The team resolved the issue by removing the function. Status: Resolved.
