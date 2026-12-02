# 01 · Directory data: sources, merging and refresh

**Status:** draft · **ADRs:** 0002 · **Issue:** [#1](https://github.com/vjmgoncalves-bit/ownfolio-bank-directory/issues/1)

## Model

```
ECB list of MFIs (credit institutions, EU)  ──┐
GLEIF BIC-to-LEI relationship file (BICs)   ──┼─▶ merge by LEI ─▶ entries ─▶ shards (SHARD)
data/overlay/<country>.json (curated)       ──┘
```

An *entry* is one institution:

```
directoryId   LEI, or "ecb:<RIAD code>" when it has none
legalName     as the register writes it
displayName   the brand people know ("ING" for "ING-DiBa AG")
aliases[]     other names people type ("CGD", "Millennium bcp")
country       ISO 3166-1 alpha-2
bics[]        8- or 11-character BICs
logo?         from data/logos (LOGO)
sources[]     which sources the entry's fields came from
```

## Rules

- **DIR-001** The directory lists the credit institutions authorised in the
  EU, including branches of foreign credit institutions, as the ECB list of
  monetary financial institutions publishes them (type "credit
  institution"), plus, for Norway, Iceland and Liechtenstein, the EBA
  credit institutions register if its reuse terms allow it, plus the entries
  the curated overlay adds (`DIR-005`). Branches of foreign credit
  institutions are entries of their own. UK and Swiss banks, and e-money or
  payment institutions, appear only through the overlay. EU bodies, which
  the ECB list gives the country code `E$` (such as the ECB and the
  European Investment Bank), are not listed: their rows are excluded.
- **DIR-002** `directoryId` is the institution's LEI when the source gives
  one, otherwise `ecb:` followed by its RIAD code, or `overlay:` followed by a
  slug for overlay-only entries. Once published, a `directoryId` is never
  given to another institution. The app stores it in the ledger.
- **DIR-003** Only data whose licence allows redistribution in a public file
  is used, and only with its attribution. Every source is listed in
  `NOTICE.md` with its URL, licence or reuse terms, retrieval date and the
  attribution text; the manifest (`SHARD-001`) carries the attribution text.
  The SWIFT BIC directory and other paid or restricted lists are never used.
  Each source's terms are checked and quoted in the PR that adds it.
- **DIR-004** BICs come from GLEIF's BIC-to-LEI relationship file, joined on
  LEI. An entry without an LEI has no BICs unless the overlay gives them.
- **DIR-005** The curated overlay, one file per country in `data/overlay/`,
  can set `displayName`, add `aliases`, attach a logo (`LOGO`), hide an entry
  (with a reason), or add an entry that no register lists (for example an
  e-money institution people use like a bank) with its `country` and a
  `source` link. An overlay line that names an unknown `directoryId` fails
  the build.
- **DIR-006** Without an overlay `displayName`, the display name is the legal
  name with its legal form removed, using a reviewed list of legal forms per
  country (`AG`, `eG`, `S.A.`, `S.p.A.`, `plc`, `N.V.`, ...). It is never
  otherwise rewritten.
- **DIR-007** Source files are untrusted input. A malformed row is skipped,
  counted and reported by line number; it never crashes the build. A build
  fails if a source has fewer rows than the last published build by more
  than the threshold in `OPS-004`.
- **DIR-008** `data/sources/manifest.json` records, for the build that is
  published, each source's URL, retrieval date, SHA-256 and row counts. The
  raw files are attached to the GitHub release of that data version, so any
  published build can be reproduced.
- **DIR-009** The directory is refreshed from the registers once a month by
  an automated PR that shows, per country, the entries added, removed and
  renamed. A refresh is published only after that PR is merged (`OPS-004`).
- **DIR-011** After the owner has approved the first three monthly
  refresh PRs, a refresh PR counts as low risk for the engineer's approval (an exception
  to trigger H6) when it changes only `data/sources/manifest.json`, adds no
  new source, and stays within the `OPS-004` removal thresholds. Anything
  else in a refresh is high risk as usual.
- **DIR-010** The directory holds institutions only. No field names a person,
  and overlay notes never mention private individuals.
- **DIR-012** Every entry has a country in ISO 3166-1 alpha-2 and the BICs
  GLEIF links to its LEI. A build fails if the directory has fewer than
  3,000 entries, or if any of the 27 EU countries has none (ADR 0004). When
  the EBA register is added for Norway, Iceland and Liechtenstein
  (`DIR-001`), the floor becomes the 30 EU and EEA countries.
- **DIR-013** Because Premium sells access to the shards (`TOK-001`), and
  the ECB's terms (`NOTICE.md`) require buyers of information taken from
  its website to be told that it is free there, the Premium purchase screen
  and the app store text state that the bank register data is available
  free of charge from the ECB, and that Premium pays for search and logos.
  Each time bank search results are shown, the app also marks the list with
  an asterisk and a short footnote under it, "* Bank data: ECB, free of
  charge" (translated), which stays small and does not cover any result
  (app `ACCT-046`).

## Decisions

- **Registers** (decided by the owner, 2026-11-27, issue #1: "go with recommendations"): the ECB list of MFIs for the EU, GLEIF for BICs, and
  the EBA credit institutions register for Norway, Iceland and Liechtenstein
  if its reuse terms allow it; the UK and Switzerland through the overlay
  only (`DIR-001`).
- **EBA register** (decided by the owner, 2026-11-29): the EBA register stays
  out for now; NO, IS and LI are not covered. Until it is added, the
  country floor of `DIR-012` is the 27 EU countries, and the floor of
  3,000 entries stays.
- **Source terms** (decided by the owner, 2026-11-29): the owner accepts
  the ECB and GLEIF reuse terms as quoted in `NOTICE.md` (`DIR-003`). They
  allow redistribution with the conditions stated there.
- **Free-data notice** (decided by the owner, 2026-11-29): the ECB's
  condition on sold information binds Premium, and is met as `DIR-013`
  says. The app's Premium work order (app WO-0021) carries it.
- **Per-access notice** (decided by the owner, 2026-11-29: "ok, but make it
  relatively non-obstructive like a * and a footer note"): the ECB's
  "each time they access" condition is met by the asterisk and footnote on
  the search results (`DIR-013`), not by a banner or a dialog.
- **SWIFT notice** (decided by the owner, 2026-11-29): every shard that
  holds BICs carries the BIC/LEI Mapping Table licence notice, not only the
  manifest (`SHARD-001`).
- **EU bodies** (decided by the owner, 2026-11-29): the rows the ECB gives
  the country code `E$`, such as the ECB and the EIB, are excluded
  (`DIR-001`).
- **Institution types**: credit institutions, with e-money and payment
  institutions people use like banks added through the overlay (`DIR-005`).
- **Branches** of foreign banks stay entries of their own (`DIR-001`).
- **Monthly refreshes** may be merged by the engineer as low risk once the
  owner has reviewed the first three, under `DIR-011`.

## Open questions

- None. Questions 1 to 4 are decided above.
