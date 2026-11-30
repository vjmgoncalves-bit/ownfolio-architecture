# 03 · Equities, ETFs and funds

**Status:** draft

## Rules

- **EQ-001** A holding is a set of lots. A lot records instrument, quantity,
  acquisition date, total cost in the trade currency including fees, and the FX
  rate to the user's base currency at acquisition (`MONEY-006`).
- **EQ-002** Quantities are exact decimals (fractional shares are allowed) and
  are never stored as `double`.
- **EQ-003** A sale consumes lots according to the account's lot-selection
  method, recorded on the account: `fifo`, `lifo`, `specific` or
  `averageCost`. Changing the method does not rewrite past sales.
- **EQ-004** Dividends and distributions are income events, with gross amount,
  withholding tax and net amount recorded separately.
- **EQ-005** Corporate actions (splits, reverse splits) adjust lot quantity
  and per-unit cost without changing total cost.
- **EQ-006** Performance is reported as both time-weighted return (TWR) and
  money-weighted return (IRR / XIRR), labelled as such, never one called
  "return" without qualification.

## Open questions

- Which lot methods are legally required or allowed in the user's tax
  jurisdiction(s)? The app must not present one as the "correct" one.
- XIRR solver: convergence tolerance, behaviour with no solution or several.
- TWR sub-period valuation: daily prices are needed; what if they are missing?
- Spin-offs, mergers and rights issues: in scope for v1?
