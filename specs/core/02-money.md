# 02 · Money

**Status:** accepted · **ADRs:** 0004 · **Fixtures:** `fixtures/money/`

## Rules

- **MONEY-001** A monetary amount is an integer count of minor units plus an
  ISO 4217 alphabetic currency code. `double` is never used to store or compute
  money.
- **MONEY-002** The number of minor units per major unit comes from the
  ISO 4217 exponent of the currency (EUR 2, JPY 0, BHD 3, ...). Unknown currency
  codes are rejected.
- **MONEY-003** Adding or subtracting amounts in different currencies is an
  error. Conversion is always explicit, through an FX rate (`MONEY-006`).
- **MONEY-004** Multiplying an amount by a ratio (a rate, a share, a
  percentage) requires an explicit rounding mode. Supported modes: `halfUp`
  (ties away from zero), `halfEven` (ties to even), `down` (towards zero),
  `up` (away from zero).
- **MONEY-005** Allocating an amount into parts by weights uses the largest
  remainder method: each part gets its floor, then remaining minor units go one
  at a time to the parts with the largest remainders, ties broken by lower
  index. The parts always sum exactly to the original amount. Weights are
  non-negative integers with a positive sum. A negative amount (an overdrawn
  balance) is allocated by allocating its absolute value and negating every
  part, so the parts still sum exactly to the amount (decided by the owner,
  2026-11-27).
- **MONEY-006** An FX conversion records the rate, its source and its date
  together with the converted amount.
- **MONEY-007** Display formatting is locale-dependent and never feeds back
  into stored values.
- **MONEY-008** An amount holds at most 15 digits of minor units (its
  absolute value is at most 10^15 − 1), which stays exact on every platform,
  including the web build's 2^53 limit. Input rejects a larger amount, and
  replay ignores an event that carries one, with a warning. Sums of such
  amounts stay below 2^53 for any realistic ledger (decided by the owner,
  2026-11-27).

## Open questions

- Default rounding mode per context (interest accrual, FX conversion, display).
  Banks differ; each rule that rounds must name its mode.
