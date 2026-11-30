# 0004 · Money as integer minor units

**Status:** accepted · **Date:** 2026-11-26

## Decision

`Money` is an `int` count of minor units plus an ISO 4217 currency. Ratios are
applied as exact integer fractions with an explicit rounding mode
(`specs/02-money.md`). No dependency on a decimal package for money itself.

## Consequences

- Exact, fast, and trivially serialisable.
- Rates with many decimal places are represented as integer fractions (for
  example 3.6 % = 36/1000), not doubles.
- On Flutter web, `int` is exact only up to 2^53. See the open question in
  `MONEY`.
