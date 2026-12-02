# 03 · Logos

**Status:** draft · **Issue:** [#1](https://github.com/vjmgoncalves-bit/ownfolio-bank-directory/issues/1)

## Model

Logos are hand-picked for the banks people use most and committed to this
repository with their source. Every other bank gets a monogram, drawn by the
app (app `ACCT-048`). The owner chose hand-picked logos with monograms on
2026-11-27 (app issue #30); they are served by this service instead of being
bundled in the app.

```
data/logos/<fileName>.png        master, square, at least 128 × 128
data/logos/NOTICE.md             trademark notice, removal requests
data/logos/sources.json          per file: source URL, retrieval date, added by, PR
```

`<fileName>` is the entry's `directoryId` with `:` replaced by `_`
(`ecb_<RIAD>.png`, `overlay_<slug>.png`); an LEI is used unchanged.
Colons are refused in file names on Windows and by some sync folders.

## Rules

- **LOGO-001** Only entries named in the overlay get a logo. A logo file
  without an overlay line, or an overlay line pointing at a missing file,
  fails the build.
- **LOGO-002** Each logo's source is recorded in `data/logos/sources.json`:
  the bank's own website, press or brand page, or a Wikimedia Commons file
  page, with the retrieval date. Logos are never taken from third-party logo
  APIs or search engines.
- **LOGO-003** Masters are PNG only, square, at least 128 by 128 pixels,
  at most 200 KB. SVG is not accepted (it can carry scripts and external
  references). The build scales each master to 64 by 64 pixels and stores
  it as PNG in the shard (`SHARD-006`).
- **LOGO-004** `data/logos/NOTICE.md` says that bank names and logos are
  trademarks of their owners, used only to identify each bank, with no
  endorsement, and how a bank can ask for its logo to be removed. A removal
  request is handled within 7 days by deleting the file; the bank then
  shows a monogram.
- **LOGO-005** Logo files are not covered by the repository's code licence.

## Decisions

- **Logo file names** (decided by the owner, 2026-11-29): `:` in a
  `directoryId` becomes `_` in the master's file name, so the repository
  can be checked out on Windows (Model above).

- **Which banks** (decided by the owner, 2026-11-27, issue #1: "go with recommendations"): the ten largest retail banks of each EU country by
  customers (about 270), chosen by the maintainer, then more on request
  through an issue (`LOGO-001`).
- **Maintainer helper**: a command that downloads the icon a bank's own
  website declares, as a candidate for a maintainer to review; run only by a
  maintainer, never by the app or the service. Added in a later work order.

## Open questions

- None.
