# 05 · P2P lending

**Status:** draft

## Rules

- **P2P-001** A P2P platform account holds two kinds of value: uninvested
  **wallet cash**, and **outstanding principal** across active loans. They are
  tracked separately.
- **P2P-002** Investing wallet cash into a loan, and principal repaid back into
  the wallet, are transfers within the account and do not change its total
  value.
- **P2P-003** Account value = wallet cash + outstanding principal of loans not
  written off + accrued interest the user chooses to recognise (see open
  questions).
- **P2P-004** Interest received, bonuses and recoveries are income. Write-offs
  of principal are losses, recorded when the user (or the platform statement)
  declares them.
- **P2P-005** Each loan has a status: `current`, `late`, `default`,
  `recovered`, `writtenOff`, `repaid`. Status changes are journal events.
- **P2P-006** "Cash drag" is reported as the share of account value held as
  wallet cash over a period.

## Open questions

- Accrued interest on late or defaulted loans: recognise it, or only on
  receipt? (Proposed default: only `current` loans accrue.)
- Import granularity: loan-by-loan from platform exports, or account-level
  monthly statements only? Platforms' export formats differ widely.
- Secondary-market sales at a premium or discount: how to treat the difference.
- Buyback guarantees: model as a status, or as a separate recovery event?
