# 06 · Bonds and fixed income

**Status:** draft

## Rules

- **BOND-001** A bond position records face value, coupon rate, coupon
  frequency, issue date, maturity date, day-count convention and currency.
- **BOND-002** Coupons received are income events. Purchase price is recorded
  clean, with accrued interest paid recorded separately.
- **BOND-003** Market value = quantity × clean price + accrued interest, using
  the position's day-count convention.

## Open questions

- Which day-count conventions to support in v1 (30/360, actual/actual ICMA,
  actual/365)?
- Yield to maturity: solver choice and quoting conventions. Not to be
  implemented until this is decided.
- Inflation-linked bonds, callable bonds, and government savings certificates
  (e.g. retail savings products with step-up rates): in scope?
