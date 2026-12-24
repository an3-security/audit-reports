# AN3 Security audit reports

Public smart contract audit reports published by AN3 Security.

| Date | Project | Type | Chain / language | Findings | Report |
| --- | --- | --- | --- | --- | --- |
| 27 Oct 2026 | Maria | Uniswap v4 hooks, router, ERC-4626 vault | Base (launch), Unichain; Solidity 0.8.26, TypeScript keeper | 3 Critical, 6 High, 10 Medium, 6 Low, 3 Informational | [PDF](reports/2026-10-maria-smart-contract-audit.pdf) · [summary](summaries/maria.md) |
| 11 Aug 2026 | MIL Token | Smart Contract Audit | Solana (Token-2022); Rust (Anchor 0.30), TypeScript | 1 Critical, 5 High, 8 Medium, 5 Low, 4 Informational | [PDF](reports/2026-08-mil-token-smart-contract-audit.pdf) · [summary](summaries/mil-token.md) |

## How we report

Both reports use the same five-level scale: Critical, High, Medium, Low and Informational. Each finding gets an impact score and a likelihood score from 1 (low) to 3 (high). The product sets the level: 9 = Critical, 6 = High, 3–4 = Medium, 2 = Low and 1 = Informational. Where the context calls for it, the auditor may move a finding one level and says why in the finding itself.

- **Critical.** An attacker can take or freeze funds, or seize control of the system, with little effort or preparation. Ship nothing until it is fixed.
- **High.** Real loss of funds or control is possible, but only when certain conditions line up; or a property the protocol promises no longer holds. Fix before release.
- **Medium.** Breaks accounting, availability or expected behaviour, or exposes value to limited or indirect loss. Plan the fix for the next release.
- **Low.** Small impact or unlikely to matter on its own, such as an edge case or a gap against good engineering practice. Fix when practical.
- **Informational.** No security impact. Notes on clarity, maintainability, efficiency or documentation.

Issues that come from privileged keys, operators or upgrade paths are not a separate level. They sit in the category Centralization & Trust and are rated on the same scale.

A finding is closed only when the original proof fails against the fix. Both reports replayed proofs of concept against the fix commits before recording status.

## Contact

https://an3.io

## License

The reports in this repository are (c) AN3 Security. All rights reserved. See [LICENSE](LICENSE).
