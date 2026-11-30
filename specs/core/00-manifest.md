# 00 · Manifest

**Status:** accepted

## Vision

OwnFolio tracks a household's total net wealth (listed securities, bonds,
real estate, mortgages, P2P lending, cash) while the data stays in storage the
user controls. A clean, documented data model lets the user point an LLM of
their choice at their finances, read-only.

## Rules

- **CORE-001** No ownfolio-operated server ever receives, stores or relays
  ledger data. The app works fully offline.
- **CORE-002** The app ships for Android, iOS, macOS, Windows and Linux from a
  single Flutter codebase. Flutter web is a secondary target: it must build,
  but features that need a real filesystem may be unavailable there.
- **CORE-003** All domain logic and financial maths live in pure Dart packages
  with no Flutter dependency, so that the app, the MCP server and tests share
  one implementation.
- **CORE-004** Every piece of data the user enters can be exported in the
  documented journal format (`LEDGER`) without loss.
- **CORE-005** The app sends no telemetry or analytics. Any network access
  (for example fetching prices) is opt-in, visible to the user, and never
  includes holdings or balances.

## Non-goals (for now)

- Bank or broker account aggregation (screen-scraping, PSD2/Open Banking).
- Tax filing or tax advice. The app may compute figures a user needs for tax,
  but never claims they are correct for a jurisdiction.
- Multi-user collaboration with conflicting simultaneous edits on the same
  record. (Multiple *devices* of one household are in scope; see `LEDGER`.)
- Trading or moving money.

## Open questions

- Which price and FX data sources are acceptable, given `CORE-005`? Manual
  entry only for v1, or an opt-in free provider?
- ~~Is household (several people, shared and individual ownership) in scope for
  v1, or a single owner only?~~ Answered by the project owner on 2026-11-26:
  the household and its members are the first thing modelled and set up
  (`specs/09-household.md`). How assets are shared between members is still
  open there.
