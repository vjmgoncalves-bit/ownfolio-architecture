# 02 · Shards: the published contract

**Status:** draft · **ADRs:** 0001 · **Issue:** [#1](https://github.com/vjmgoncalves-bit/ownfolio-bank-directory/issues/1) · **Schemas:** `factory/schemas/shard.schema.json`, `factory/schemas/manifest.schema.json` · **Fixtures:** `factory/fixtures/shards/`

## Model

The directory is published as one small JSON file per two-character
*prefix*. The app requests only the shard for the first word the user types
and does the rest on the device (app `ACCT-041`, `ACCT-045`), so the service
learns two characters per search at most.

```
/v1/manifest.json          dataVersion, attribution, shard list (size, sha256)
/v1/shards/aa.json ... /v1/shards/zz.json, /v1/shards/00.json ... (36 × 36 files)
```

## Rules

- **SHARD-001** Every published path starts with a contract version (`/v1/`).
  A change that an app reading `v1` cannot handle is published as `/v2/`
  next to `/v1/`, and `/v1/` keeps being refreshed until the app versions
  that read it are no longer supported. `/v1/manifest.json` gives the
  `dataVersion` (`YYYY-MM-DD` of the build, plus `.N` for a second build that
  day), the attribution text of every source (`DIR-003`), and each shard's
  size and SHA-256. Every shard that holds at least one BIC also carries the
  notice that the BIC/LEI Mapping Table licence requires on any copy of the
  table, in whole or in part, filled in with the month and year of the
  table version (`DIR-003`, `DIR-004`; decided by the owner, 2026-11-29),
  in the field `bicNotice` (`SHARD-006`, `SHARD-011`).
- **SHARD-002** *Normalization* turns text into search words, in this order:
  1. Unicode NFKD (Unicode 15.1), then remove every character of Unicode
     general category Mn or Me (combining marks) within the listed ranges.
     Two kinds of letter keep their marks, because the transliteration
     standards of `SHARD-010` write them differently from the bare letter:
     the Bulgarian `й`, and the Greek letters with dialytika (`ϊ`, `ϋ`, `ΐ`,
     `ΰ` and their capitals; `ΐ` and `ΰ` keep the dialytika and lose the
     tonos). NFKD and the mark removal are applied to the characters of these
     ranges, and to no others: U+0080 to U+024F (Latin-1 Supplement, Latin
     Extended-A and -B), U+02B0 to U+02FF (Spacing Modifier Letters), U+0300
     to U+036F (Combining Diacritical Marks), U+0370 to U+04FF (Greek and
     Coptic, Cyrillic, including the Cyrillic combining marks U+0483 to
     U+0489 such as the titlo), U+1AB0 to U+1AFF (Combining Diacritical Marks
     Extended), U+1D00 to U+1DBF (Phonetic Extensions), U+1DC0 to U+1DFF
     (Combining Diacritical Marks Supplement), U+1E00 to U+1FFF (Latin
     Extended Additional, Greek Extended), U+2070 to U+209F (superscripts and
     subscripts), U+20D0 to U+20FF (Combining Diacritical Marks for Symbols),
     U+2100 to U+218F (Letterlike Symbols and Number Forms, so `™`→`tm` and
     `№`→`no`), U+2460 to U+24FF (Enclosed Alphanumerics), U+FB00 to U+FB06
     (Latin ligatures), U+FE20 to U+FE2F (Combining Half Marks) and U+FF01 to
     U+FF5E (fullwidth forms).
  2. Lower-case.
  3. Map the special letters that NFKD does not decompose: `ß`→`ss`,
     `æ`→`ae`, `œ`→`oe`, `ø`→`o`, `ł`→`l`, `đ`→`d`, `ð`→`d`, `þ`→`th`,
     `ı`→`i`, `ħ`→`h`.
  4. Transliterate Greek letters with ELOT 743 and the letters of the
     Bulgarian alphabet with the Bulgarian official transliteration
     (`SHARD-010`). Because the dialytika is kept, Bulgarian `й`→`y` holds
     and ELOT 743 `αϋ`→`ay` holds: `Ταΰγετος` → `taygetos`. Only the
     Bulgarian alphabet is transliterated from Cyrillic; every other
     Cyrillic letter (such as `ы`, `є`, `ј`, `њ`) is a separator in step 5.
  5. Replace every character that is not `a`–`z` or `0`–`9` with a space,
     split on spaces and drop empty words.

  The app and the generator implement it independently and both pass
  `factory/fixtures/shards/normalization.json`.
- **SHARD-003** An entry's *index words* are the normalized words of its
  `displayName`, `aliases` and `legalName`, and its BICs as whole words. An
  entry is in the shard of every distinct two-character prefix of its index
  words that are at least two characters long, and in no other shard.
- **SHARD-004** The prefix of a query is the first two characters of the
  first normalized query word that has at least two characters. A query with
  no such word has no prefix and needs no shard. Because of `SHARD-003`, every
  entry that matches a query (app `ACCT-045`) is in that query's shard.
- **SHARD-005** All 1,296 shards (`[a-z0-9]{2}`) are published, including
  empty ones, so a client never sees a "not found" for a valid prefix. Any
  other path under `/v1/shards/` is not found.
- **SHARD-006** A shard holds `v` (1), `prefix`, `dataVersion` and `entries`
  sorted by `directoryId`. A shard in which at least one entry has a
  non-empty `bics` also holds `bicNotice`, a top-level string next to
  `dataVersion` (`SHARD-011`); every other shard, including an empty one,
  has no `bicNotice` key at all (not `null`, not `""`). Keys are written in
  code point order (`SHARD-008`), so it is serialized as the first key.
  Each entry has `id`, `displayName`, `legalName`, `aliases`, `country`,
  `bics`, `latinNames` (`SHARD-010`) and, when it has one, `logo` as
  `{"type": "image/png", "data": <base64>}`. It validates against
  `shard.schema.json`.
- **SHARD-007** No shard is larger than 300 KB after gzip. A build that would
  produce one fails and names the shard, its entry count and its logo bytes.
- **SHARD-008** The build is deterministic: the same sources, overlay and
  logos give byte-identical shards and manifest. No timestamps other than
  `dataVersion`, no random order, no locale-dependent sorting (entries and
  keys are sorted by code point).
- **SHARD-009** Shards are served with `Cache-Control: public,
  max-age=86400, stale-while-revalidate=604800`, and the manifest with
  `max-age=300`. Content type `application/json`, compressed with gzip or
  Brotli when the client accepts it.

- **SHARD-010** Names are published as the source writes them, in their
  original script, and are never replaced by a transliteration. Every shard
  key is Latin (`[a-z0-9]{2}`): a Greek or Cyrillic name is found through its
  transliterated words, so a user typing either "Πειραιώς" or "Peiraios"
  reaches the same shard and the same entry. For each name with non-Latin
  letters the entry also carries `latinNames`, its transliteration as
  display text, so the app can show both. When a register gives only a Latin
  name, the overlay may add the original-script name as an alias
  (`DIR-005`), and it is searchable the same way.
- **SHARD-011** `bicNotice` is the notice of clause 2 of the BIC/LEI Mapping
  Table License Agreement, word for word as quoted in `NOTICE.md`, with the
  placeholder filled in with the month and year of the GLEIF table version
  the build used: the English month name and the four-digit year (for
  example `November 2026`), taken from the date GLEIF gives the file (the
  `YYYYMMDD` in `LEI-BIC-YYYYMMDD.zip`), not from the retrieval or build
  date. It is three lines joined by a single U+000A, with no trailing line
  break; each line is the notice paragraph with its wrapping replaced by
  single spaces, keeping `©`, the `’` in `GLEIF’s` and the space before the
  final `.`. Every shard of one build carries the same `bicNotice`, and it
  is identical to the `text` of the GLEIF entry in the manifest's
  `attribution` (`SHARD-001`, `DIR-003`).

## Fixtures plan

| Fixture | Covers | Source of expected values |
| :--- | :--- | :--- |
| `fixtures/shards/normalization.json` | `SHARD-002`, `SHARD-004` | Definition: hand-worked strings in every EU alphabet (diacritics, `ß`, `ł`, `ø`, Greek, Bulgarian Cyrillic, punctuation, digits). Copied by the app. |
| `fixtures/shards/membership.json` | `SHARD-003`, `SHARD-005` | Definition: made-up entries and the exact set of shards each lands in. |
| `fixtures/shards/build.json` | `SHARD-006`, `SHARD-008`, `SHARD-011` | A tiny made-up register and overlay with the expected shard files. Must include a shard with a BIC (has `bicNotice`), a non-empty shard whose entries have no BICs and an empty shard (both without it), and the manifest's GLEIF attribution text equal to `bicNotice`. |
| `fixtures/shards/bic-notice.json` | `SHARD-006`, `SHARD-011` | Definition: the clause 2 text quoted in `NOTICE.md`, filled in by hand for two table dates; and whether a shard with the given entries' BICs carries the notice. Copied by the app. |

## Decisions

- **Greek and Cyrillic** (decided by the owner, 2026-11-27, issue #1):
  convert to Latin for search, and always keep the original name in the data
  so it stays searchable (`SHARD-002`, `SHARD-010`).
- **Logos inside shards** (decided by the owner, 2026-11-27, issue #1: "go with recommendations"): inline, within `SHARD-007`'s budget. If a
  shard breaks it, that shard's logos move to one per-shard logo file, never
  to one file per bank.
- **Transliteration details** (confirmed by the owner, 2026-11-28, PR #9: "I
  confirm all changes"): follow the official transliterations, so Bulgarian
  `й` and the Greek dialytika letters keep their marks through step 4;
  Maltese `ħ`→`h`; only the Bulgarian alphabet is transliterated from
  Cyrillic; combining marks are the Mn and Me characters of the listed
  ranges (`SHARD-002`).
- **SWIFT notice in shards** (decided by the owner, 2026-11-29, issue #1:
  "continue", taking the recommendations): every shard with BICs carries
  the full filled-in notice (`SHARD-011`); its month and year come from the
  date in the GLEIF file name, not the retrieval or build date; the app
  shows the notice behind a small "Data sources" link next to the
  `DIR-013` footnote and in its licences screen (app WO-0017).
- **Latin display names** (decided by the owner, 2026-11-29): `latinNames`
  holds, for each name with Greek or Cyrillic letters (display name, then
  aliases, then legal name), its normalized words (`SHARD-002`), each with
  its first letter in capitals, joined by single spaces, without
  duplicates. `Τράπεζα Πειραιώς Α.Ε.` gives `Trapeza Peiraios A E`
  (`SHARD-010`).

## Open questions

4. ~~**Greek and Cyrillic.**~~ Decided, see Decisions.
5. ~~**Logos inside shards.**~~ Decided, see Decisions.
6. ~~**Full notice or a short form in each shard.**~~ Decided, see Decisions.
7. ~~**Does the app have to show the notice?**~~ Decided, see Decisions.
