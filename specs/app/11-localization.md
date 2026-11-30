# 11 · Languages and localization

**Status:** draft · **Issue:** [#14](https://github.com/vjmgoncalves-bit/ownfolio-app/issues/14) · **Fixtures:** `fixtures/l10n/`

## Model

OwnFolio speaks the European Union's 24 official languages. The app's own
text lives in ARB files generated into Dart by Flutter's `gen-l10n`; English
is the template every other language is checked against. The language is a
preference of the **device**, not of the ledger: two people sharing a synced
ledger folder can each use their own language.

```
apps/ownfolio_app/
  l10n.yaml                       # gen-l10n settings, template app_en.arb
  lib/l10n/app_<locale>.arb       # one per supported locale, 24 files
device preferences (not the ledger folder)
  appLocale                       # "de", "pt", ... chosen on first run
```

The machine-readable language list is `supported_locales` in
`factory/config.json`, with `template_locale` `en`. The localization reviewer
(`.claude/agents/localization-reviewer.md`, issue #15) reviews every PR that
changes user-facing text.

## Rules

### Supported languages

- **L10N-001** The supported languages are exactly the EU's 24 official
  languages (Regulation No 1/1958), as the language subtags listed in
  `supported_locales` in `factory/config.json`: `bg cs da de el en es et fi
  fr ga hr hu it lt lv mt nl pl pt ro sk sl sv`. Adding or removing one is a
  human decision made in a reviewed PR that changes that list.
- **L10N-002** English (`en`, `template_locale`) is the template. Every
  message is written first in `app_en.arb`, with an `@key` description that
  tells a translator what the text is for and what each placeholder holds.

### Messages

- **L10N-003** Every user-facing string in `apps/ownfolio_app/lib/` (labels,
  titles, buttons, tooltips, helper and error text, semantics labels, the app
  title) comes from the generated `AppLocalizations`. No user-facing string
  literal remains outside the generated code. Exceptions: the brand name
  "OwnFolio", currency codes, ISO country codes, the language endonyms
  (`L10N-011`) and the proper names in the start screen's example
  (`L10N-021`).
- **L10N-004** Text that depends on a number uses an ICU plural message, and
  text that depends on a choice uses an ICU select message. Text is never
  assembled by concatenating translated fragments, and numbers, dates and
  amounts are never formatted by string concatenation (`MONEY-007`).
  Currency codes and symbols come from the money type, not from a
  translation.
- **L10N-005** Where Flutter has no built-in framework localizations
  (Material, Cupertino, Widgets) for a supported language, the framework's own
  strings (for example the back button tooltip and the date picker) fall back
  to English, while the app's own messages still show in the chosen language.
  The app never fails to start because a framework delegate is missing.
- **L10N-006** Translations never contain personal or financial data, in
  messages or in `@key` examples: placeholders, not names, dates or amounts
  (`HH-041`).

### The localization check

- **L10N-007** `dart run tool/check.dart` runs a localization check that
  reads `supported_locales` and `template_locale` from `factory/config.json`
  (never a second copy of the list) and fails if:
  1. any supported locale has no `app_<locale>.arb`, or an ARB exists for a
     locale that is not supported;
  2. any ARB is missing a message key the template has, or has a message key
     the template does not have (keys not starting with `@`, ignoring
     `@@locale` and other `@@` keys);
  3. any message's placeholder names differ from the template's (the set of
     `{name}` arguments, including the argument of a plural or select);
  4. any message is empty, or a plural message has no `other` form;
  5. an ARB's `@@locale` does not match its file name.
  Each failure names the file and the key, never the message text.
- **L10N-008** A translation that a machine drafted carries
  `"x-review": "machine"` in its `@key` metadata. A human translator who has
  reviewed it removes the marker. The template (`en`) never carries it. The
  check counts marked messages per locale and prints the counts; marked
  messages never make it fail.
- **L10N-009** When the English meaning of a message changes, every other
  locale's translation of it is either updated or marked
  `"x-review": "machine"` again in the same PR, so that no reviewed
  translation silently keeps an old meaning.

### Choosing the language

- **L10N-010** On a device with no stored language preference, the very
  first screen the app shows is the language picker: before the start screen
  (spec 10, `WO-0008`) and before the household first-run flow (`HH-031`).
  The picker is pre-selected with the first entry of the device's preferred
  locales whose language subtag (case-insensitive, region and script ignored)
  is supported; if none is, with `en`. The user confirms the choice with one
  action; nothing is stored until they do.
- **L10N-011** The picker lists every supported language by its own name
  (endonym), never translated into the current language, in the EU's protocol
  order. The names and order are in the table below and in
  `fixtures/l10n/endonyms.json`. Each entry's text is marked with its own
  locale, so screen readers pronounce it correctly.
- **L10N-012** While the picker is open, its own title, hint and button are
  shown in the language currently selected, and change as soon as the user
  selects another one.
- **L10N-013** The confirmed language is stored on the device, in the app's
  local preferences, and nowhere else: never in the journal, never in the
  ledger folder, never sent over the network. Each device keeps its own
  choice. Opening another ledger, or the same ledger on another device, never
  changes it.
- **L10N-014** On later starts the stored language is used and the picker is
  not shown. If the stored value is not a supported locale (for example after
  a manual edit), the app treats it as absent and shows the picker again
  (`L10N-010`).
- **L10N-015** The language can be changed at any time from Settings, using
  the same list as the picker (`L10N-011`). The change takes effect
  immediately, without restarting the app or losing what is on screen, and is
  stored as in `L10N-013`. Settings can be reached from the start screen and,
  once a ledger is open, from the home screen.

### Formats

- **L10N-020** Numbers, amounts and dates are formatted for the device's
  region: the formatting locale is the device's locale (language and region,
  for example `de_AT`) when the formatting data has it; otherwise it is the
  chosen app language. The app language decides the words, the formatting
  locale decides the digits, separators and date patterns. Formatting never
  feeds back into stored values (`MONEY-007`).
- **L10N-021** The start screen's example of the home screen (`UI-006`) is
  shown in the chosen language, like the rest of the app:
  1. The descriptive words of each example row's name ("Flat", "Mortgage",
     "P2P portfolio") come from ARB messages, as machine drafts marked under
     `L10N-008` in every non-English locale. Proper names of the sample
     ("Schwabing", "MSCI World ETF") and numbers in a name (an interest
     rate, a year) are placeholders filled in code, never part of a
     translation or of an `@key` example (`L10N-006`). A name that is only a
     proper name has no message.
  2. The sample net worth, row amounts, the repaid principal and every
     percentage are numbers held in code (amounts as `Money` values),
     formatted through `intl` for the formatting locale (`L10N-020`), with
     the currency taken from the `Money` value. No figure in the example is
     a string literal.
  3. Signs, arrows (`UI-004`) and the separator between the change amount
     and the change percentage are symbols in code, not messages.

### Drafts

- **L10N-030** Irish (`ga`) and Maltese (`mt`) ship as machine drafts marked
  under `L10N-008`, like any other language that has no human-reviewed
  translation yet. A language is never left out because its translations are
  still drafts.

### Endonyms (`L10N-011`)

Source: the EU's Interinstitutional Style Guide (language names and protocol
order), as used on europa.eu. `verified: false` until a human checks it.

| Order | Code | Endonym |
| ---: | :--- | :--- |
| 1 | bg | български |
| 2 | es | español |
| 3 | cs | čeština |
| 4 | da | dansk |
| 5 | de | Deutsch |
| 6 | et | eesti |
| 7 | el | ελληνικά |
| 8 | en | English |
| 9 | fr | français |
| 10 | ga | Gaeilge |
| 11 | hr | hrvatski |
| 12 | it | italiano |
| 13 | lv | latviešu |
| 14 | lt | lietuvių |
| 15 | hu | magyar |
| 16 | mt | Malti |
| 17 | nl | Nederlands |
| 18 | pl | polski |
| 19 | pt | português |
| 20 | ro | română |
| 21 | sk | slovenčina |
| 22 | sl | slovenščina |
| 23 | fi | suomi |
| 24 | sv | svenska |

## Out of scope for this spec

- Localizing the MCP server's messages (`apps/ownfolio_mcp/`). Its output is
  read by an LLM; a later work order decides which parts a user reads.
- Right-to-left layouts: no supported language needs one.
- Translating the household's own data (names, address lines): it is shown
  as the user typed it (`HH-012`).

## Decisions

Decided by the human on 2026-11-27 (issue #14).

- **Country and currency names.** Per-locale country and currency name
  tables are generated from Unicode CLDR data. The Unicode License v3 is
  approved for this data (to be recorded in ADR 0007 by `WO-0014`).
- **Framework strings without built-in support.** English for Flutter's own
  strings in a supported language Flutter does not cover, as `L10N-005`
  says, for now. Shipping our own Material and Cupertino delegates for
  those languages is later work.

The owner chose to translate the start screen's example ("Merge, then
translate samples", approving PR #22; issue #25). The spec writer settled
its details (`L10N-021`, `WO-0015`); the owner can overturn any of them in
review.

- **Proper names** stay as written in every language ("Schwabing",
  "MSCI World ETF"): they are sample data, not words to translate.
- **A year in a name** is passed as plain digits, not through number
  formatting, so it never gets a grouping separator ("2,034").
- **Minus and percent signs** are whatever `intl` produces for the
  formatting locale (minus character, space before `%`); the app does not
  post-process them.
- **The sample net worth** equals the sum of the four rows' amounts; a test
  checks this with the existing `Money` addition. No new money maths.

## Open questions

None.
