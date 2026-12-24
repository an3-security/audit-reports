# Hermes — smart contract security audit

Final report dated 24 Feb 2026. Document reference AN3-HRM-SCA-001, version 1.0.

PDF: [reports/2026-02-hermes-smart-contract-audit.pdf](../reports/2026-02-hermes-smart-contract-audit.pdf)

AN3 Security audited the Hermes smart contracts for Hermes. The project is a DeFi (token and VIP rewards) system written in Solidity for Binance Smart Chain (BSC). Preliminary findings were shared on 17 Feb 2026. The final report was issued on 24 Feb 2026.

## Scope

The engagement covered the repository, commit and files listed below. Remediation was reviewed against the fix commits referenced in each finding.

Project type: DeFi (token and VIP rewards).

Ecosystem / chain: Binance Smart Chain (BSC).

Language: Solidity.

Methods: Manual Review, Static Analysis, Formal Verification.

Repository: Private codebase (provided by the client)

Commit: `a75bf6dafe27a9423bca0ddc858163eae21a3269`

Files:

- `HEM.sol`
- `VipRewards.sol`

The dashboard states: 1 repository, 2 files.

Only the files and commits listed above were reviewed. Deployment scripts, tests, front-ends and off-chain services were out of scope. Third-party libraries and external contracts were assumed to behave as documented. Deployment configuration, key management and token economics outside the code were not assessed.

Resolved findings were verified against an updated implementation with checksum `5e201492c694eb5b1e4491c7f99afe5e4d342513c55a5bc16e410fa069a40f6f`.

## Methodology

The review was manual-first. Every function that moves value, changes state or enforces a permission was read line by line. Automated tooling was used to widen coverage. Each candidate issue was confirmed against the code, and where useful against a test or simulation, before it was reported.

The report lists five phases: scope and threat model; manual code review; static and dynamic analysis; validate and rate findings from likelihood and impact; fix review and re-test. Manual review, static analysis and formal verification were used. Dynamic testing was not used.

Formal verification checked ERC-20 conformance on `HEM.sol` and Ownable properties on `VipRewards.sol` at commit `a75bf6dafe27a9423bca0ddc858163eae21a3269`. The report states that 29 of 30 properties were proven, 1 property was inconclusive (`VipRewards.renounceOwnership`: once renounced, ownership cannot be regained), and no property was violated. The inconclusive result does not indicate a defect; the property could not be decided within the tool's limits. The model follows Solidity source semantics rather than compiled bytecode.

## Findings

The review identified 12 findings: 0 Critical, 3 Major, 4 Medium, 3 Minor, 0 Informational, plus 2 Centralization items. By the end of the remediation review, 5 of 12 findings (42%) were resolved and 7 acknowledged by the team without code changes.

| ID | Title | Severity | Status |
| --- | --- | --- | --- |
| HER-02 | Centralization Risks In HEM.Sol | Centralization | Acknowledged |
| HER-03 | Centralization And Off-Chain Trust Assumptions In VipRewards | Centralization | Acknowledged |
| HER-01 | Incorrect Donation Cap Clamping Logic Leads To Supply Misaccounting And Potential Reverts | Major | Resolved |
| HER-04 | Mint Bucket Counters Can Desynchronize From Actual Supply Due To Late Global Cap Adjustment | Major | Resolved |
| HER-05 | FinalizeDaily() Signature Lacks Distribution Context, Allowing Ordering-Based Reward Allocation Manipulation | Major | Acknowledged |
| HER-06 | External Call Inside Mint() Before Full State Finalization Introduces DoS And Interaction Risk | Medium | Acknowledged |
| HER-07 | Missing Zero-Address Validation In VIP Assignment Leads To Reward Dilution | Medium | Resolved |
| HER-08 | Immutable SignatureVerifier Introduces Single Point Of Failure For Reward Finalization And VIP Management | Medium | Acknowledged |
| HER-09 | Distribute() Records Reward Liabilities Without Enforcing Token Backing | Medium | Acknowledged |
| HER-10 | Unbounded Batch Processing In SetVipLevels() May Become Unexecutable Due To Gas Limits | Minor | Acknowledged |
| HER-11 | Missing Bounds Validation On VIP Level Allows Invalid State Assignment | Minor | Resolved |
| HER-12 | SetMinter() Allows Zero Address Assignment, Disabling Minting | Minor | Resolved |

## Notable findings

### HER-01 — Donation mint clamping used the wrong remaining amount

In the donation minting branch of `mint()`, when `donationMint + amount` reached `TOTAL_DONATION_CAP`, the contract set `amount = TOTAL_DONATION_CAP - amount` instead of `TOTAL_DONATION_CAP - donationMint`. That could mint an incorrect amount, revert under Solidity 0.8 arithmetic checks, misalign `donationMint` with actual supply, or trigger `donationPool.unlock()` at the wrong time. Status: Resolved.

### HER-04 — Mint bucket counters could desynchronize from actual supply

`mint()` updated `compoundMint` or `donationMint` before enforcing `TOTAL_SUPPLY_CAP`. If the global cap then reduced the mint amount, `totalMint` and the actual mint used the reduced amount, while the bucket counter could already have been increased by the pre-adjusted amount. Over time that could inflate bucket totals, exhaust bucket caps early, and block later minting of tokens that were never issued. Status: Resolved.

### HER-05 — finalizeDaily() signatures did not bind distribution state

`finalizeDaily()` was authorized by an off-chain signature over the function selector only. The signature did not bind pending pool values, VIP holder counts, an epoch identifier, or other distribution state. Because `finalizeDaily()` distributes from the live `vipHolders[]` counts, transaction ordering around `setVipLevels` or `distribute` could change which holders received that cycle's rewards. The report states that this does not enable arbitrary fund theft. Status: Acknowledged.
