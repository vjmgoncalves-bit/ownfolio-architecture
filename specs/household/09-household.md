# 09 · Household and owners

**Status:** draft · **ADRs:** 0002 · **Issues:** #4, #14, #63

## Model

A ledger belongs to one **household**: the people whose wealth it tracks.
Every asset and liability will eventually be owned by one or more household
**members**, so the household is set up before anything else and frames the
rest of the ledger (which countries matter, whose tax residence applies, how
old the owners are when planning).

```
household
  name                          "Almeida household"
  address history               [{effectiveFrom, address}]   (one address at a time)
    address                     country, postalCode, place? (locality, region)
  base currency                 ISO 4217 code reports total in  (one at a time)
  members
    memberId (ULID)
    fullName, preferredName?
    kind                        adult | dependent (always confirmed by the user)
    birthDate                   calendar date, no time zone
    tax residence history       [{effectiveFrom, countries[]}] (one or more countries at a time)
```

Like everything else, the household is built by replaying journal events
(`LEDGER-001`). Nothing is overwritten: an address change or a new tax
residence is a new event with an `effectiveFrom` date, so history is kept for
free and the state can be asked for "as of" any date.

### Event types

| Type | Payload | Schema |
| :--- | :--- | :--- |
| `household.created` | `name` | `schemas/events/household.schema.json` |
| `household.renamed` | `name` | `schemas/events/household.schema.json` |
| `household.addressChanged` | `effectiveFrom`, `address` | `schemas/events/household.schema.json` |
| `household.baseCurrencyChanged` | `currency` | `schemas/events/household.schema.json` |
| `member.added` | `memberId`, `fullName`, `preferredName?`, `birthDate`, `kind` | `schemas/events/household.schema.json` |
| `member.updated` | `memberId`, any of `fullName`, `preferredName`, `birthDate`, `kind` | `schemas/events/household.schema.json` |
| `member.taxResidenceChanged` | `memberId`, `effectiveFrom`, `countries` | `schemas/events/household.schema.json` |

## Rules

### Household

- **HH-001** A ledger has at most one household. The first `household.created`
  event in replay order (`LEDGER-004`) creates it; any later
  `household.created` event is ignored by the projection and reported as a
  replay warning, never as a crash.
- **HH-002** A household name is required. It is trimmed, must be 1 to 200
  characters after trimming, and is a display label only: no rule may depend
  on it.
- **HH-003** Household and member events that arrive before
  `household.created` in replay order, or that name an unknown `memberId`, are
  ignored by the projection and reported as replay warnings.

### Members

- **HH-010** A household has one or more members. A ledger whose household
  has no members is not set up (`HH-030`).
- **HH-011** Each member has a `memberId` (a ULID, the same format as event
  IDs) that never changes and is never reused. Later specs refer to owners by
  `memberId`, never by name. Adding a member with an existing `memberId` is
  ignored and reported as a replay warning.
- **HH-012** A member's name is one `fullName` string, as the person writes
  it, with an optional `preferredName` (what the app calls them). Names are
  never split into given and family name, never case-changed and never
  validated against an alphabet. `fullName` is trimmed and must be 1 to 200
  characters; `preferredName`, if present, the same. An empty `preferredName`
  is stored as absent.
- **HH-013** A birth date is a calendar date (`YYYY-MM-DD`, ISO 8601), with no
  time and no time zone. It must be a real date, not before `1900-01-01`, and
  not after the date it is entered on (the device's local date).
- **HH-014** `member.updated` sets only the fields it carries. It is used both
  for a correction (a typo) and for a real change (a new name after
  marriage); the projection does not distinguish them.
- **HH-015** A member's age on a date `d` is the number of whole years since
  the birth date. A birthday on 29 February counts as reached on 1 March in
  years that are not leap years. This definition is for display and planning
  only; it is not a legal age (see open questions).
- **HH-016** Each member has a `kind`: `adult` or `dependent`. It is required
  in `member.added` and can be changed with `member.updated` (`HH-014`), for
  example when a child grows up; the app never changes it by itself. A
  `member.added` without a valid `kind` is ignored and reported as a replay
  warning. The kind says how the household sees the member, nothing more: it
  is not a legal capacity, it never limits what a member may own (a
  dependent can be an account owner, `ACCT-005`), and no rule computes it.
  A household has at least one adult for its ledger to be set up (`HH-030`).
- **HH-017** Wherever a member is added (the first-run flow, `HH-031`, and
  later from Settings), the kind is suggested from the member's age on the
  entry date (`HH-015`): under 18 suggests `dependent`, 18 or over suggests
  `adult`. The suggestion is shown on the member's form and on the review
  step and is confirmed like every other default (`HH-034`). Changing the
  birth date updates the suggestion only while the user has not picked a
  kind themselves.

### Address

- **HH-020** An address is a `country` and a `postalCode`, with an optional
  *place*: a `locality` (city, town or village) and an optional `region`
  (state, province, county) that name where the postal code is. There are no
  street lines. Every text field is trimmed and is at most 200 characters; an
  empty optional field is stored as absent. The postal code is stored as
  written in the postal code table when the user picked a suggestion
  (`HH-063`), otherwise as typed; no postal code format is validated. The
  postal code is required when the country has a postal code table
  (`HH-060`) and optional otherwise (see open questions). (Amended in #63:
  the address was one to three `lines`, a required `locality`, an optional
  `region`, an optional `postalCode` and a `country`.)
- **HH-021** `country` (in addresses and tax residences) is an ISO 3166-1
  alpha-2 code in upper case from the table in `ownfolio_core`, plus `XK`
  (Kosovo, a user-assigned code in common administrative use). Other codes are
  rejected.
- **HH-022** The address belongs to the household, not to each member. The
  household has at most one address in effect on any date.
- **HH-023** The address in effect on date `d` is the one from the
  `household.addressChanged` event with the latest `effectiveFrom` on or
  before `d`. When two events have the same `effectiveFrom`, the later one in
  replay order wins. The projection exposes the full history sorted by
  `effectiveFrom`, so earlier addresses are never lost.

- **HH-027** Addresses written before #63 stay valid on replay: a
  `household.addressChanged` event whose address has `lines`, or no
  `postalCode`, is read as it is and never reported as a warning. The
  projection keeps its `country`, `postalCode`, `locality` and `region` and
  drops the `lines`, which are never shown, exported or passed to the MCP
  server again. The app never writes `lines`. The journal itself is not
  rewritten (`LEDGER-001`), so lines already written stay in the journal file
  (see open questions).

### Tax residence

- **HH-024** Tax residence belongs to each member. On any date a member has a
  set of one or more countries of tax residence. More than one country is
  allowed, because dual residence before treaty tie-breakers is real; the app
  never decides which one prevails.
- **HH-025** `member.taxResidenceChanged` replaces the member's whole set of
  countries from `effectiveFrom` onwards. Resolution on a date follows the
  same rule as addresses (`HH-023`). The `countries` list is non-empty, has no
  duplicates, and is stored sorted.
- **HH-026** The app records tax residence only. It does not compute tax and
  does not claim any tax treatment is correct for a jurisdiction (`CORE`
  non-goals).

### First run

- **HH-030** A ledger is *set up* once its household exists, has at least one
  member of whom at least one is an adult (`HH-016`), an address in effect today, a base currency (`HH-050`), and every
  member has a tax residence in effect today. (Amended in #14 to require the
  base currency.)
- **HH-031** When the user creates a new ledger, the app asks for the
  household (name, address, base currency, members with name, birth date and
  tax residence) before showing any other screen except the language picker
  (`L10N-010`), which comes first on a new device. The user cannot reach asset, account or
  import screens while the ledger is not set up.
- **HH-032** Opening an existing ledger that is already set up (for example on
  a second device, through the synced folder) never shows the first-run flow.
  Opening an existing ledger that is not set up shows it, pre-filled with what
  the journal already holds.
- **HH-033** Finishing the first-run flow writes the household as ordinary
  journal events (`household.created`, `household.addressChanged`,
  `household.baseCurrencyChanged`, then one `member.added` and one
  `member.taxResidenceChanged` per member), with every `effectiveFrom` equal
  to the entry date. (Amended in #14 to add the base currency event.) Nothing is written before the user
  confirms the review step, so abandoning the flow leaves the journal
  untouched.
- **HH-034** Defaults are suggestions, never silent facts: a member's tax
  residence is pre-filled with the address country, and the base currency
  with the address country's currency (`HH-053`); both are shown to the
  user, who can change them before confirming.

### Base currency

- **HH-050** A household has one *base currency* (reporting currency): the
  ISO 4217 code that totals and reports are expressed in. It must be a code
  in the `ownfolio_core` currency table (`MONEY-002`). It is a reporting
  choice only: no stored amount has it as a property, and no amount is in it
  unless that amount was recorded in that currency.
- **HH-051** The base currency is set by a `household.baseCurrencyChanged`
  event with payload `currency`. The event in effect is the latest in replay
  order (`LEDGER-004`). It has no `effectiveFrom`: the current base currency
  applies to every report, including reports as of past dates. The
  projection keeps the history of changes in replay order.
- **HH-052** Changing the base currency never rewrites, converts or
  re-labels any stored amount or event. Amounts keep the currency they were
  recorded in (`MONEY-001`, `MONEY-003`); turning them into the base
  currency for a report is a read-time conversion through an FX rate
  (`MONEY-006`), defined by the specs that report totals.
- **HH-053** The suggested base currency is the currency of the household
  *address* country (the address in effect on the entry date), never the
  members' tax residence, looked up in the country-to-currency table
  (`HH-054`). Examples: `DE` gives `EUR`, `PL` gives `PLN`, `SE` gives `SEK`.
  If the table has no currency for the country, nothing is suggested and the
  user must pick one before confirming. The user can always pick any other
  currency in the table.
- **HH-054** The country-to-currency table lives in `ownfolio_core` next to
  the country table (`HH-021`) and is data, changed only through a reviewed
  PR. It maps each country code to at most one ISO 4217 code, taken from
  ISO 4217 List One (the SIX maintenance agency's current list), ignoring
  fund codes (`BOV`, `CHE`, `CHW`, `CLF`, `COU`, `MXV`, `USN`, `UYI`, `UYW`)
  and `X` codes (`XDR`, `XAU`, ...) other than real circulating currencies
  (`XAF`, `XCD`, `XOF`, `XPF`). A country that uses another country's
  currency maps to that currency, including `XK` (Kosovo) and `ME`
  (Montenegro), which both map to `EUR`. A country for which List One gives
  more than one circulating currency, or none (for example `AQ`), has no
  entry until a human decides (open question). Every currency in the table
  is in the currency table (`MONEY-002`).
- **HH-055** Ignored base currency events are replay warnings, never
  crashes: a `household.baseCurrencyChanged` before `household.created`
  (`HH-003`), or one whose `currency` is not in the currency table
  (warning code `unknownCurrency`). An ignored event leaves the base currency
  as it was.
- **HH-056** In the first-run flow the base currency is shown, pre-filled
  under `HH-053` and editable, before the review step (`HH-034`). If the
  user changes the address country while the base currency still holds the
  suggestion, the suggestion follows the new country; once the user has
  picked a currency themselves, it is kept.
- **HH-057** The base currency can be changed later from Settings while a
  ledger is open. Confirming the change appends one
  `household.baseCurrencyChanged` event; the confirmation says that existing
  amounts are not converted or changed (`HH-052`). Choosing the current base
  currency again writes nothing.

### Personal data

- **HH-040** Names, birth dates, the address except its country (postal
  code, locality and region; and the address lines of events written before
  #63, `HH-027`) and a member's kind (`HH-016`) are *personal data*.
  (Amended in #63, which replaced address lines with the postal code and
  place.) The
  MCP server handles them under `LLM-007` and `LLM-008`. Country codes
  (address country, tax residence) are not personal data for this purpose.
- **HH-041** Personal data never appears in logs, crash messages, replay
  warnings or error text. Warnings refer to events by event ID and to members
  by `memberId`.

### Postal code places

- **HH-060** The app ships a *postal code table*: for each country it
  covers, the list of postal codes, each with one or more places (a
  `locality` and an optional `region`, named as the source writes them). It
  is data, split into one file per country, generated by a script from one
  pinned release of the source named in the Decisions, with the source's
  licence notice, and changed only through a reviewed PR, like the country
  table (`HH-054`). Which countries it covers is in the Decisions.
- **HH-061** Looking up a postal code happens entirely on the device. A
  postal code, or any part of one the user typed, is never sent anywhere. The
  native builds bundle the whole table. The web build may load one country's
  file at a time as a static file from the app's own origin, chosen by the
  address country only, never by anything the user typed; the country is not
  personal data (`HH-040`). If a country's file cannot be loaded, the field
  works as if the country had no table (`HH-063`).
- **HH-062** While the user types a postal code for the chosen country, the
  app suggests the places whose postal code starts with what was typed,
  compared without spaces and hyphens and ignoring case, from the first
  character typed. At most 8 suggestions are shown: exact matches first,
  then by postal code, then by locality. Each suggestion reads
  `<postal code> <locality>, <region>, <country name>`, leaving out an
  absent region; the country name is in the app's language (spec 11), the
  locality and region as the table writes them. Example: `10115` in Germany
  suggests `10115 Berlin, Berlin, Germany`.
- **HH-063** Picking a suggestion sets the postal code, `locality` and
  `region` from it. Typing a code with no suggestion, or a code in a country
  without a table, is allowed: the address is then saved with no place, and
  the field says the place could not be found, without blocking. Editing the
  postal code after picking clears the place until a suggestion is picked
  again. Changing the country clears the postal code and the place.
- **HH-064** Wherever an address is shown (the review step, the home screen,
  Settings), it reads `<postal code> <locality>, <region>, <country name>`,
  leaving out what is absent, so an address without a place reads
  `<postal code>, <country name>`.
- **HH-065** The postal code table is never used to check, correct or
  complete an address on its own: it only offers suggestions the user picks.
  A later change to the table never changes a stored address.

## Out of scope for this spec

- **Ownership of assets and liabilities.** Each asset or liability will list
  its owners by `memberId` with integer weights, and split values with the
  largest-remainder rule (`MONEY-005`). That rule belongs in the asset specs
  (03 to 06) and is added with the first asset work order.
- Tax identification numbers, national ID numbers, contact details, street
  addresses. Not collected (street address lines since #63, `HH-027`).
- Looking up a postal code through a network service. Ruled out by
  `HH-061`, because the request would carry the household's postal code.
- Members joining or leaving (birth, death, separation). See open questions.

## Decisions

- **Currencies for countries with more than one** (decided by the human,
  2026-11-27, issue #14). Countries for which ISO 4217 List One gives two
  circulating currencies (for example `BT`, `LS`, `NA`, `PA`) get no
  suggestion; the user picks (`HH-054`).

## Open questions

Questions 1 to 7 come from issue #63 (address as country and postal code).
Each lists the recommended option first; none is decided yet.

1. **Source and licence of the postal code table.** (a) GeoNames postal code
   dump, licensed CC BY 4.0: free, about 100 countries, a file per country,
   attribution required. CC BY is not MIT, BSD or Apache-2.0, so like CLDR
   (ADR 0007) it needs the owner's explicit approval, and the app must show
   the attribution (Settings, About). (b) OpenStreetMap-derived data: ODbL,
   share-alike on the derived database, so a harder fit for dual licensing.
   (c) National postal operators: mostly paid or restricted (for example
   Germany's). (d) A network lookup API: ruled out by `HH-061`.
   Recommended: (a).
2. **Countries covered.** (a) The 27 EU countries, the EEA (`IS`, `LI`,
   `NO`), `CH` and `GB`, the same Europe-first focus as the 24 languages;
   more on request. (b) Every country the source has. Recommended: (a); it
   keeps the native bundles small. `GB` in GeoNames' main dump has only the
   outward part of the code (for example `SW1A`); the full codes are a
   separate, larger file, so `GB` suggests from the outward part.
3. **How the web build gets the table.** (a) One file per country from the
   app's own origin when the country is picked; this tells the app's
   distribution, which keeps no logs, only the country. (b) The whole table
   in the web bundle; nothing is fetched later, but the first load is
   larger. Recommended: (a).
4. **Postal code required.** (a) Required when the country has a table,
   optional otherwise (countries without postal codes, or not covered yet).
   (b) Always optional. (c) Always required. Recommended: (a), written into
   `HH-020`.
5. **Street lines already in a ledger.** (a) Keep the old events, ignore
   their lines from now on (`HH-027`), and say in the release notes that
   they stay in the journal file. (b) Also offer to "forget" them, which
   would need a journal rewrite feature that does not exist
   (`LEDGER-001`). Recommended: (a); only the owner's test ledgers have
   lines today.
6. **Is the postal code personal data for the MCP server?** (a) Yes: with
   the locality and region, it is excluded without `--personal`, and the
   LLM still gets the country (`HH-040`, `LLM-007`). (b) No: share postal
   code and place by default, since they locate a whole town, not a home.
   Recommended: (a), the conservative default for household data.
7. **Region names in the user's language.** The source names regions in
   the local language (`Bayern`, not `Bavaria`). (a) Show them as the
   source writes them, like the locality. (b) Translate them with CLDR
   subdivision names, which cover few languages for most regions.
   Recommended: (a) for now.

- **Adults and dependents** (decided by the owner, 2026-11-30, release 0.1.0
  question 1): a stored, required kind, suggested from age and always
  confirmed; dependents may own accounts (`HH-016`, `HH-017`). Treating the
  kind as personal data (`HH-040`) follows the conservative default for
  anything about members; it only affects what the MCP server shares
  without `--personal`, which is outside 0.1.0.

- **Members leaving the household.** Death, separation or a child moving out:
  should there be `member.left` with an `effectiveFrom`, and what happens to
  that member's ownership shares? Needed before the first ownership rule.
- **Members living elsewhere.** A student child or a partner working abroad
  may live at a different address. Is one household address enough for v1, or
  do members need an optional address of their own?
- **Legal age.** If a later feature depends on legal age (pension access,
  minors' accounts), jurisdictions differ on 29 February birthdays and on the
  day a birthday is reached. Such a feature must define its own rule rather
  than reuse `HH-015`.
- **Primary tax residence.** When a member has two countries, will reports
  ever need one marked as primary (treaty residence)? Not needed until a
  feature reads tax residence.
- **Base currency and recorded FX rates.** `EQ-001` records the FX rate to
  the base currency at acquisition. After a base currency change, are those
  recorded rates kept and combined with a cross rate, or is a new rate
  recorded? `HH-052` forbids rewriting them. Decide before the first
  equities work order.
- **Birth date required.** Should a member be allowed without a birth date
  (for example while waiting for a document)? This spec requires it.
