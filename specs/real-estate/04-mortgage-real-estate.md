# 04 · Real estate and mortgages

**Status:** draft · **Fixtures:** `fixtures/mortgage/`

## Rules

- **MORT-001** A property is an asset with a valuation history (date, value,
  source: purchase price, appraisal, user estimate). The latest valuation on or
  before the report date is used.
- **MORT-002** A mortgage is a liability linked to zero or more properties. Its
  outstanding principal is the liability amount in net worth.
- **MORT-003** Each mortgage payment is split into principal, interest and
  fees/insurance. Principal reduces the liability and is a transfer (net worth
  unchanged by the payment itself). Interest and fees are expenses.
- **MORT-004** For a fixed-rate annuity (constant-payment) loan, the scheduled
  payment is `P · r / (1 − (1 + r)^−n)`, where `P` is the principal, `r` the
  periodic rate (annual nominal rate ÷ payments per year) and `n` the number of
  payments.
- **MORT-005** Each period's interest is `outstanding principal × r`, rounded
  to minor units with the loan's rounding mode. Principal repaid is the payment
  minus that interest. The final payment is adjusted so that outstanding
  principal reaches exactly zero.
- **MORT-006** Actual payments recorded by the user (from bank statements) take
  precedence over the computed schedule. The schedule is a projection; the
  difference is shown, not hidden.
- **MORT-007** Home equity for a property = latest valuation − outstanding
  principal of the mortgages linked to it (split by an explicit share if a loan
  covers several properties).

## Open questions

- Variable rates (e.g. Euribor + spread): reset dates, how rate changes
  re-derive the payment (keep term vs keep payment).
- Day-count convention for interest (30/360, actual/360, actual/365). Banks
  differ by country and contract; `MORT-005` assumes a simple periodic rate.
- Rounding mode default for interest: `halfUp` or `halfEven`?
- Early repayments, payment holidays, and early-repayment fees.
- Property costs (maintenance, taxes) and rental income: here or in a general
  cash-flow spec?
