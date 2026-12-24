# AN3 Security audit reports

Public smart contract audit reports published by AN3 Security.

| Date | Project | Type | Chain / language | Findings | Report |
| --- | --- | --- | --- | --- | --- |
| 27 Oct 2026 | Maria | Uniswap v4 hooks, router, ERC-4626 vault | Base (launch), Unichain; Solidity 0.8.26, TypeScript keeper | 3 Critical, 6 High, 10 Medium, 6 Low, 3 Informational | [PDF](reports/2026-10-maria-smart-contract-audit.pdf) · [summary](summaries/maria.md) |
| 11 Aug 2026 | MIL Token | Smart Contract Audit | Solana (Token-2022); Rust (Anchor 0.30), TypeScript | 1 Critical, 5 High, 8 Medium, 5 Low, 4 Informational | [PDF](reports/2026-08-mil-token-smart-contract-audit.pdf) · [summary](summaries/mil-token.md) |
| 23 Mar 2026 | Game Theory | Staking, Vesting & Bonding Curve | Solana (SOL); Rust | 6 Critical, 19 Major, 31 Medium, 11 Minor, 7 Informational, 1 Centralization | [PDF](reports/2026-03-game-theory-smart-contract-audit.pdf) · [summary](summaries/game-theory.md) |
| 24 Feb 2026 | Hermes | DeFi (token and VIP rewards) | Binance Smart Chain (BSC); Solidity | 0 Critical, 3 Major, 4 Medium, 3 Minor, 0 Informational, 2 Centralization | [PDF](reports/2026-02-hermes-smart-contract-audit.pdf) · [summary](summaries/hermes.md) |

## How we report

Maria and MIL Token use a five-level scale: Critical, High, Medium, Low and Informational. Each finding gets an impact score and a likelihood score from 1 (low) to 3 (high). The product sets the level: 9 = Critical, 6 = High, 3–4 = Medium, 2 = Low and 1 = Informational. Where the context calls for it, the auditor may move a finding one level and says why in the finding itself.

- **Critical.** An attacker can take or freeze funds, or seize control of the system, with little effort or preparation. Ship nothing until it is fixed.
- **High.** Real loss of funds or control is possible, but only when certain conditions line up; or a property the protocol promises no longer holds. Fix before release.
- **Medium.** Breaks accounting, availability or expected behaviour, or exposes value to limited or indirect loss. Plan the fix for the next release.
- **Low.** Small impact or unlikely to matter on its own, such as an edge case or a gap against good engineering practice. Fix when practical.
- **Informational.** No security impact. Notes on clarity, maintainability, efficiency or documentation.

On those two reports, issues that come from privileged keys, operators or upgrade paths are not a separate level. They sit in the category Centralization & Trust and are rated on the same scale.

Game Theory and Hermes use Critical, Major, Medium, Minor and Informational, and track Centralization separately. Each finding is rated by likelihood and impact. The auditor may move a rating up or down one level where the context justifies it, and records the reason in the finding.

- **Critical.** Can be exploited directly, or with little effort, to steal or permanently lock funds or to take control of the protocol. Must be fixed before deployment.
- **Major.** Can cause loss of funds or loss of control under specific but realistic conditions, or breaks a core guarantee of the protocol. Fix before launch.
- **Medium.** Affects correct operation, accounting or availability, or causes limited or indirect loss. Usually needs particular conditions. Fix in the near term.
- **Minor.** Low-impact weakness or edge case that is unlikely to cause harm on its own, or a clear departure from good practice. Fix when convenient.
- **Informational.** No direct security impact. Covers code quality, readability, efficiency and documentation suggestions.
- **Centralization.** Tracked separately. Describes privileged roles, upgrade authority or custody that require users to trust the operator. The risk depends on key management and governance rather than on a code defect.

On Maria and MIL Token, a finding is closed only when the original proof fails against the fix. Those reports replayed proofs of concept against the fix commits before recording status. On Game Theory and Hermes, a finding is marked Resolved when the team changed the code and AN3 confirmed that the change removes the issue.

## Contact

https://an3.io

## License

The reports in this repository are (c) AN3 Security. All rights reserved. See [LICENSE](LICENSE).
