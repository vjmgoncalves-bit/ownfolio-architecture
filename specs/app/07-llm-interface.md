# 07 · LLM interface (MCP)

**Status:** draft · **ADRs:** 0003

## Model

`ownfolio_mcp` is a separate command-line program that speaks the Model
Context Protocol over stdio. The user registers it in their MCP client (for
example a desktop LLM app) and points it at their ledger folder. It shares the
pure Dart packages with the app, so figures match the app exactly.

## Rules

- **LLM-001** The MCP server opens the ledger read-only. v1 exposes no tool
  that writes to the journal.
- **LLM-002** Every tool has an input and output JSON Schema in
  `schemas/mcp/`. Outputs are structured data, not prose.
- **LLM-003** Monetary values in outputs carry amount (as a decimal string),
  currency, and as-of date. No unlabelled numbers.
- **LLM-004** A redaction level is set by the user when starting the server:
  `full` (everything), `aggregated` (no account numbers, no counterparty or
  loan-level detail, only totals per account and asset class), `relative`
  (percentages and ratios only, no absolute amounts).
- **LLM-005** Free-text notes and attachments are excluded unless the user
  explicitly enables them.
- **LLM-006** The server logs which tools were called, with which arguments,
  to a local file the user can read. It never makes outbound network calls.
- **LLM-007** Personal data (`HH-040`: names, birth dates, the address except its country) is
  excluded from every output unless the user starts the server with
  `--personal`, independently of the redaction level. Without it:
  - members are labelled `Member 1`, `Member 2`, ... in `memberId` order, and
    the household is labelled `Household`;
  - a birth date is replaced by the member's age on the `as_of` date
    (`HH-015`);
  - an address is reduced to its `country`.
  `memberId` values and country codes (address and tax residence) are always
  included, so the LLM can still relate owners to assets and reason about
  jurisdictions. The tool call log (`LLM-006`) never contains personal data.
- **LLM-008** With `--personal`, outputs include `fullName`, `preferredName`,
  `birthDate` and the address as the projection holds it (`country`,
  `postalCode`, `locality`, `region`, never the old `lines`, `HH-027`), plus
  the age. A member's label
  is the `preferredName`, or the `fullName` without one, and the household's
  label is its name. The household tool
  output validates against `schemas/mcp/household.output.schema.json` in both
  modes.

## Initial tool set (proposal)

- `net_worth(as_of, base_currency)` → totals by asset class and liability.
- `allocation(as_of, group_by)` → shares by asset class, currency, account.
- `cash_flow(from, to, granularity)` → income, expenses, transfers.
- `holdings(as_of, account?)` → positions with value and cost basis.
- `liabilities(as_of)` → mortgages and loans with outstanding principal.
- `household(as_of)` → members, ages, address country and tax residences
  (`LLM-007`, `LLM-008`).

## Open questions

- Write tools later (e.g. "record this transaction"): what confirmation flow
  satisfies "explicit user confirmation", given MCP clients differ?
- Can mobile users use the MCP server at all? Likely only by running it on a
  desktop pointed at the same synced folder.
- Should `aggregated` be the default redaction level?
- Should `--personal` be allowed at all when the redaction level is
  `aggregated` or `relative`, or should those levels force it off?
