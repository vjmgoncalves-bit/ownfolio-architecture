# 12 · Bank accounts (deposit accounts) and the bank directory

**Status:** draft · **ADRs:** 0002, 0004, 0009 · **Issue:** [#30](https://github.com/vjmgoncalves-bit/ownfolio-app/issues/30)

## Model

A **bank account** (in the data model, a *deposit account*) is a cash account
at one institution, in exactly one currency. It is the same concept as a
*Deposit Account* in Portfolio Performance: it holds deposits, withdrawals,
interest, fees and taxes, transfers to and from the household's other
accounts, and later the cash side of buying and selling securities (it is the
*reference account* of a securities account).

The app shows it as "bank account". The word *deposit account* is used in the
data model, the schemas and the MCP output, so that cash held elsewhere
(a broker's cash account, a P2P platform wallet) can reuse the same kind
later.

```
deposit account
  accountId (ULID)
  name                  user label: "Joint current account"
  currency              ISO 4217, fixed at opening
  institution?          snapshot of a bank directory entry, or a free-text name
  iban?                 optional, personal data
  owners                [{memberId, weight}]
  openedOn, closedOn?   calendar dates
  transactions          [{date, kind, amount, note?}]   amounts in the account currency
```

The bank is picked from the **bank directory service**, a separate OwnFolio
project (`ownfolio-bank-directory`, ADR 0009) that publishes the list of EU
banks with their logos. The app searches it as the user types and shows each
bank's icon so the user can tell banks with similar names apart. The app
bundles no bank list. To keep what the user types private, the app downloads
the whole *shard* of banks that share the first two letters of the first
word typed and filters it on the device; the service never sees more than
those two letters, and never any ledger data.

```
user types "spark k"
  app normalizes → first word "spark" → prefix "sp"
  app GETs  <service>/v1/shards/sp.json   (or uses its cached copy)
  app filters and ranks the shard locally  → "Sparkasse KölnBonn", ...
```

### Mapping to Portfolio Performance

| Portfolio Performance | OwnFolio `kind` | Effect on balance | Cash flow class (`ACCT-023`) |
| :--- | :--- | :--- | :--- |
| Deposit | `deposit` | + | external in |
| Removal | `withdrawal` | − | external out |
| Interest | `interest` | + | income |
| Interest charge | `interestCharge` | − | expense |
| Fees | `fee` | − | expense |
| Fees refund | `feeRefund` | + | income |
| Taxes | `tax` | − | expense |
| Tax refund | `taxRefund` | + | income |
| Transfer (outbound / inbound) | `transfer.recorded` event | − / + | internal (net worth unchanged) |
| Buy, Sell, Dividend | defined by `EQ`, not here | − / + / + | per `EQ` |
| (first deposit used as start value) | `openingBalance` | ± | none (start value) |

### Event types

| Type | Payload | Schema |
| :--- | :--- | :--- |
| `account.opened` | `accountId`, `kind` (`deposit`), `name`, `currency`, `openedOn`, `owners`, `institution?`, `iban?` | `schemas/events/account.schema.json` |
| `account.updated` | `accountId`, any of `name`, `institution`, `iban` | `schemas/events/account.schema.json` |
| `account.ownersChanged` | `accountId`, `effectiveFrom`, `owners` | `schemas/events/account.schema.json` |
| `account.closed` | `accountId`, `closedOn` | `schemas/events/account.schema.json` |
| `transaction.recorded` | `accountId`, `kind`, `date`, `amount`, `note?` | `schemas/events/account.schema.json` |
| `transfer.recorded` | `fromAccountId`, `toAccountId`, `date`, `amount`, `note?` | `schemas/events/account.schema.json` |
| `transaction.voided`, `transfer.voided` | (none; `refs` names the voided event) | `schemas/events/account.schema.json` |

`institution` is either `{directoryId, name, country, bic?, logo?}` (from the
directory, Premium; `logo` is the SHA-256 of the saved file in
`attachments/`) or `{name, country?, bic?}` (typed by the user, Standard, or
a bank the directory does not list).

## Rules

### Deposit accounts

- **ACCT-001** A deposit account has exactly one currency, from the currency
  table (`MONEY-002`), set when it is opened and never changed. Every amount
  recorded on it is in that currency (`MONEY-003`). An account at a bank that
  holds several currencies (for example EUR and USD "pockets") is recorded as
  one deposit account per currency.
- **ACCT-002** Each account has an `accountId` (a ULID) that never changes and
  is never reused. Other specs refer to accounts by `accountId`, never by name.
  Opening an account with an existing `accountId` is ignored and reported as a
  replay warning.
- **ACCT-003** The account `name` is a user label: trimmed, 1 to 100
  characters, never validated against an alphabet. It is display only; no rule
  depends on it. Two accounts may have the same name.
- **ACCT-004** The suggested currency for a new account is the household base
  currency (`HH-050`). It is a suggestion the user sees and can change before
  confirming (`HH-034`).
- **ACCT-005** An account has one or more owners, each a `memberId` of the
  household (`HH-011`) with a positive integer weight of at most 1,000,000
  (decided by the owner, 2026-11-27). A member appears at most once. A member's share of a balance is computed with the largest remainder
  rule (`MONEY-005`), owners in `memberId` order. `account.ownersChanged`
  replaces the whole owner list from `effectiveFrom` onwards, resolved on a
  date like an address (`HH-023`). When adding an account the user picks the
  owners from the household's members, all with weight 1 unless the user
  changes the weights; in a one-member household that member is picked
  already.
- **ACCT-006** The ledger stores a snapshot of the institution (`directoryId`,
  `name`, `country`, `bic`, `logo`) as it was when picked, not only a reference into
  the directory. The account stays readable, exportable (`CORE-004`) and
  queryable by the MCP server without the directory service, and a later
  directory update that renames or drops a bank never changes a stored
  account. An account may also have no institution (for example cash at home).
- **ACCT-007** If an IBAN is entered, it is stored in upper case without
  spaces and must pass the ISO 13616 check (country code known, length for
  that country, mod-97 remainder 1). It is optional and never required.
- **ACCT-008** `account.closed` hides the account from everyday lists from
  `closedOn`. Its history is kept and it still appears in reports for dates
  before `closedOn`. Transactions dated after `closedOn` are ignored and
  reported as replay warnings. An account can only be closed when its balance
  on `closedOn` is zero: the app offers to record a last withdrawal or
  transfer first, and the projection ignores, with a replay warning, an
  `account.closed` whose account balance on `closedOn` is not zero. If an
  event replayed after the close (a backdated transaction, transfer or void)
  makes the balance on `closedOn` non-zero, the account stays closed and the
  projection reports a `closedBalanceNotZero` warning, so the user can fix
  it (decided by the owner, 2026-11-27).

### Transactions

- **ACCT-020** A cash transaction (`transaction.recorded`) has an `accountId`,
  a `kind` from the table above, a `date` (a calendar date, `HH-013` format,
  the booking date; there is no separate value date), an `amount` in the
  account currency, and an optional free-text `note` (`LLM-005`). An
  `interest` transaction's `amount` is the gross interest and it may carry
  `taxWithheld` (in the same currency, from zero up to the gross amount); the
  balance rises by the net amount, and reports show gross, tax withheld and
  net separately, like dividends (`EQ-004`).
- **ACCT-021** `amount` is always positive, except for `openingBalance`, which
  may be any integer including negative (an overdrawn account) but not zero.
  The kind gives the sign: `deposit`, `interest`, `feeRefund` and `taxRefund`
  increase the balance; `withdrawal`, `interestCharge`, `fee` and `tax`
  decrease it.
- **ACCT-022** The balance of an account on date `d` is the exact sum of its
  signed transactions and transfers dated on or before `d`, in minor units.
  Computing a balance never rounds. A balance may be negative (an overdraft)
  and is then shown with a minus sign, never by colour alone (`UI-004`).
- **ACCT-023** For cash flow reports, `deposit` and `withdrawal` are flows into
  and out of the tracked wealth (salary in, spending out); `interest`,
  `feeRefund` and `taxRefund` are income; `interestCharge`, `fee` and `tax` are
  expenses; transfers between the household's own accounts are internal and
  change neither income, expense nor net worth (`FACTORY.md` invariant 4);
  `openingBalance` is the account's starting value and is none of these.
- **ACCT-024** A transfer (`transfer.recorded`) moves one positive `amount`
  from one deposit account to another of the same ledger on one `date`. Both
  accounts must have the amount's currency. It is one event, so one leg can
  never exist without the other. Transfers between accounts in different
  currencies are out of scope until the first FX work order (`MONEY-006`).
- **ACCT-025** At most one `openingBalance` per account, dated on `openedOn`.
  Opening an account with a non-zero opening balance writes `account.opened`
  and then the `openingBalance` transaction. A zero opening balance writes no
  transaction.
- **ACCT-026** Corrections are new events (`LEDGER-003`): a recorded
  transaction or transfer is corrected by voiding it (`transaction.voided` or
  `transfer.voided`, with `refs` naming it) and recording a new one. A voided
  event no longer affects any figure.
- **ACCT-027** The projection ignores, and reports as a replay warning (never a
  crash), any account event that: names an unknown `accountId` or `memberId`;
  arrives before `household.created`; has an amount in a currency other than
  the account's; has a non-positive amount where `ACCT-021` requires a
  positive one; is dated before `openedOn` or after `closedOn`; is a second
  `openingBalance`; is a transfer from an account to itself; has a
  `taxWithheld` above the gross interest; has an amount beyond `MONEY-008`;
  or closes an account whose balance is
  not zero (`ACCT-008`). Warnings name
  events by event ID and accounts by `accountId`, never by name, IBAN or note
  (`HH-041`).

### Settlement for securities

- **ACCT-030** A deposit account may be the reference (settlement) account of
  any number of securities accounts. The cash legs of buys, sells, dividends
  and their fees post to it as transactions defined by the `EQ` spec, under the
  same balance rule (`ACCT-022`). This spec only reserves the link; the `EQ`
  spec defines those transactions.

### Two ways to add a bank: Standard and Premium

- **ACCT-035** Adding a bank account comes in two levels. **Standard**, in
  every build and free: the user types the bank's name, and may add its
  country (`HH-021`) and BIC; the account gets a monogram icon
  (`ACCT-048`). A typed BIC is stored in upper case and must have the
  ISO 9362 form (4 letters, a country code, 2 letters or digits, and
  optionally 3 more), with its country code matching the typed country when
  both are given. Standard
  never makes a network call and never depends on the bank directory
  service. **Premium**: bank search with suggestions, details (legal name,
  country, BIC) and logos from the bank directory service (`ACCT-040` to
  `ACCT-049`). Premium is checked with anonymous tokens (`ACCT-038`).
- **ACCT-036** Both levels store everything in the ledger, in the same
  `account.opened` event and institution snapshot (`ACCT-006`); a Premium
  bank's logo is saved in `attachments/` (`ACCT-048`). An account added with
  Premium keeps its name, details and logo if Premium later lapses, on every
  device, and can be read by a build without Premium.
- **ACCT-037** Without Premium, the bank field is the Standard field, with a
  short, dismissible note that Premium adds bank search and logos. It never
  sends anything to the service, even if online search was once allowed
  (`ACCT-042`). With Premium, online search is still opt-in per device
  (`ACCT-042`).
- **ACCT-038** Premium is checked by the bank directory service with
  anonymous, single-use tokens (ADR 0010), so the service can refuse searches
  without Premium but cannot tell which buyer searched. The app shows proof of
  a purchase to OwnFolio's token issuer and receives a batch of tokens signed
  blindly (publicly verifiable blind RSA, the Privacy Pass design of RFC 9576
  and RFC 9578); the issuer never sees the tokens it signed, so a token spent
  later cannot be linked to the purchase. The app spends one token for a
  short-lived signature (15 minutes, the service's `TOK-001`) that lets it
  download shards; a cached shard needs neither. The app asks for a new
  batch ahead of need, at a random time and never in the same minute as a
  search, so timing does not link the two. Tokens are kept on the device
  only, never in the ledger or a backup, and are not synced. With no token
  left, the issuer unreachable or a token refused, the bank field works as
  the Standard field (`ACCT-043`). Purchase proof goes to the issuer only,
  never to the directory service.
- **ACCT-062** The desktop web build (release 0.2.0, draft) gets Premium
  free while the bank directory service's web beta is on (the service's
  `TOK-015` to `TOK-018`). It asks the issuer with the web beta request
  instead of a purchase proof, with at most 10 token requests per call,
  and otherwise follows `ACCT-038`: tokens ahead of need, at a random time
  and never in the same minute as a search, except its first batch on a
  device, which it asks for when the user turns online search on
  (`ACCT-042`), because a web beta request carries nothing about the user
  (the service's `TOK-015`); each signature checked under
  a key listed in `/v1/token-keys.json`; tokens kept only in the
  browser's storage for the build's own origin, never in the ledger, a
  backup or anything synced. Its requests to the issuer, the redeemer and
  the service send no cookies or credentials and no referrer, and no
  header but `Content-Type` on a POST, except that native builds send the
  same generic `User-Agent` as the search request (`ACCT-041`). When the
  issuer refuses the web beta request (the beta is off, or today's budget
  is spent), the bank field works as the Standard field (`ACCT-043`)
  without an error, and the build asks again no sooner than the next UTC
  day, at a random time in it, so its requests do not all arrive at
  midnight. Only the web build sends the web beta request, and, for
  testing, debug builds on desktop that are never distributed; those
  follow the same rules and keep their tokens in memory only.

### Bank directory service (Premium)

- **ACCT-040** Premium bank search (`ACCT-035`) uses the OwnFolio bank directory service (ADR 0009),
  maintained in its own repository under its own spec. The app bundles no bank
  list. The service's base URL is a build setting, so a self-hosted copy can
  be used. The service never receives ledger data (`CORE-001`).
- **ACCT-041** A search request carries only a *prefix*: the first two
  characters of the first word of the query, after normalization, that has at
  least two characters (`ACCT-045`; the service's `SHARD-004`), as the path of
  a static shard (`/v1/shards/<prefix>.json`). The app never sends the
  rest of the query, the household country, an account, a cookie or any
  identifier of the user, device or ledger, and uses a generic
  User-Agent (the web build sets none; its browser sends its own, which
  the app cannot change). Filtering and ranking happen on the device. A shard is cached on
  the device for the time the service's response allows, so typing more
  letters, or searching again, sends nothing new. The only other thing a
  request carries is the short-lived signature bought with an anonymous
  Premium token (`ACCT-038`).
- **ACCT-042** Online bank search is opt-in per device (`CORE-005`). The first
  time the bank field is used, the app says, in one short notice, that it
  will download the bank list from OwnFolio's bank directory, sending only the
  first two letters typed and nothing about the user's accounts or balances,
  with two choices: "Search online" and "Type the name myself". The choice is
  kept per device and can be changed in Settings.
- **ACCT-043** When search is declined, offline, slow (no answer within 5
  seconds) or failing, the bank field says that search is unavailable and
  works as a free-text field (`ACCT-047`). Adding an account never depends on
  the service.
- **ACCT-044** A directory entry, as the service publishes it, has a stable
  `directoryId`, a `legalName`, a `displayName` (the brand people know, for
  example "ING" for "ING-DiBa AG"), zero or more `aliases`, a `country`
  (`HH-021`), zero or more BICs, and an optional small logo. The service's
  attribution text for its sources is shown in Settings, under the app's
  licences.
- **ACCT-045** Search matches the query against `displayName`, `legalName`,
  `aliases` and BICs. Matching ignores case and diacritics (`ö` matches `o`,
  `ß` matches `ss`, `ł` matches `l`), and a query matches a name when every
  query word is a prefix of some word of the name. A query of fewer than 2
  characters returns nothing and sends nothing. Results are ordered by: match
  on `displayName` before `aliases` before `legalName` before BIC; then
  entries in the household address country (`HH-023`) first; then shorter
  `displayName`; then `displayName` alphabetically; then `directoryId`. At
  most 20 results. The same query and shard always give the same results.
  The normalization is the one the service uses to cut shards (its spec
  defines it; both sides test against the same fixture).
- **ACCT-046** Each result shows the bank's icon, its `displayName`, its
  country, and its `legalName` when that differs from the `displayName`, so
  that banks with similar names (savings banks, cooperative banks) can be told
  apart. Whenever results are shown, the list carries a small asterisk and a
  one-line footnote under it, "* Bank data: ECB, free of charge", in the
  app's language. The footnote uses the smallest body text style, covers no
  result, and is read by screen readers after the results (backend
  `DIR-013`). When the results hold a BIC, a small "Data sources" link next
  to the footnote shows the SWIFT notice the shard carries (backend
  `SHARD-011`), untranslated; the licences screen shows it too.
- **ACCT-047** The user can always continue with a bank that is not in the
  directory: the list ends with "Use “{query}” as the bank name", which
  switches to the Standard field (`ACCT-035`) with the name filled in.
- **ACCT-048** A bank's icon is the logo in its directory entry when it has
  one, otherwise a monogram: up to two letters from the `displayName` on a
  colour chosen deterministically from the `directoryId` (or from the name for
  a free-text bank) out of a fixed set of theme colours that meet `UI-008`
  contrast with their letters. Logos arrive inside the shard, so showing
  results makes no further request. When the user confirms the account, the
  logo is saved in the ledger's `attachments/` folder by its SHA-256 and the
  institution snapshot (`ACCT-006`) refers to that hash. After that the
  account's icon is always read from the ledger: it shows offline and on other
  devices, and is never fetched again.
- **ACCT-049** Bank names, legal names and BICs are data, shown as the
  directory has them and never translated, like currency codes (`L10N-003`).
  Every other piece of text around them is a localized message.

### Adding and using a bank account

- **ACCT-050** Once the ledger is set up (`HH-030`), the home screen has an
  Accounts section. With no accounts it shows an empty state whose main action
  is "Add a bank account".
- **ACCT-051** The add flow asks, in this order: the bank (Standard: its name,
  and optionally its country and BIC; Premium: search, `ACCT-041` to
  `ACCT-048`), the account name (pre-filled with the bank's
  `displayName`, editable), the currency (`ACCT-004`), the owners
  (`ACCT-005`), the opening date (default today; a date after today is
  refused at the field) and the opening balance
  (optional, default zero). An optional IBAN field comes last.
- **ACCT-052** Nothing is written until the user confirms. Confirming writes
  `account.opened` and, for a non-zero opening balance, one `openingBalance`
  transaction (`ACCT-025`). Cancelling writes nothing.
- **ACCT-053** The account screen shows the balance today, the bank icon and
  name, the owners, and the transactions newest first with the balance after
  each. Amounts follow `UI-005`.
- **ACCT-054** Amounts are typed in the device locale's format and parsed
  straight to minor units, never through `double` (`MONEY-001`). An amount
  with more decimals than the currency's exponent is rejected with a message,
  never rounded (`MONEY-004`).
- **ACCT-055** Recording a transaction asks for the kind, date, amount and an
  optional note. A transfer also asks for the other account, offering only
  open deposit accounts in the same currency. Removing a transaction asks for
  confirmation and voids it (`ACCT-026`); it is never deleted from the
  journal.

### Personal data and the LLM interface

- **ACCT-060** An IBAN and transaction notes are personal data for
  `HH-040` purposes. They never appear in logs, replay warnings or error text.
  The app shows an IBAN masked except for its country code and last four
  characters until the user asks to reveal it.
- **ACCT-061** The MCP server excludes IBANs at the `aggregated` and
  `relative` redaction levels (`LLM-004`, "no account numbers") and without
  `--personal` (`LLM-007`). Notes follow `LLM-005`. The institution snapshot
  (bank name, country, BIC) is not personal data and is always included.
  Account names are user labels that can hold personal data, so without
  `--personal` an account is labelled `Account 1`, `Account 2`, ... in
  `accountId` order, with its bank kept; with `--personal` its name is
  included (`LLM-007`, `LLM-008`).

## Out of scope for this spec

- Importing bank statements (CSV, CAMT.053, MT940). That is an import plugin
  (`IMPORT`) that proposes `transaction.recorded` events for review.
- Connecting to banks (PSD2 / Open Banking): a non-goal (`00-manifest.md`).
- Securities accounts, buys, sells and dividends (`EQ`); mortgage payments
  from a bank account (`MORT`).
- Recurring transactions and planned payments.
- Value dates separate from booking dates.
- Transfers between accounts in different currencies.

## Fixtures plan

| Fixture | Covers | Source of expected values |
| :--- | :--- | :--- |
| `fixtures/accounts/balance.json` | `ACCT-020` (interest with tax withheld), `ACCT-021`, `ACCT-022`, `ACCT-025`, `ACCT-026` | Definition (sums of made-up transactions), `verified: false` until a human checks |
| `fixtures/accounts/transfer.json` | `ACCT-024`, `ACCT-023` (net worth unchanged) | Definition |
| `fixtures/accounts/owner-shares.json` | `ACCT-005`, `MONEY-005` | `MONEY-005` worked by hand |
| `fixtures/accounts/replay-warnings.json` | `ACCT-002`, `ACCT-008`, `ACCT-027` | Definition |
| `fixtures/accounts/iban.json` | `ACCT-007` | The example IBANs in the SWIFT IBAN Registry (valid) and one-character changes of them (invalid) |
| `fixtures/bank-directory/search.json` | `ACCT-041`, `ACCT-045` | A small made-up shard inside the fixture; each case gives the query, the prefix requested (or none) and the ranked results. Copied from the service repository's normalization fixture, so both sides agree |

The fixtures are written with WO-0017 and WO-0018.

## Decisions

- **SWIFT notice** (decided by the owner, 2026-11-29, backend issue #1:
  "continue", taking the recommendations): shown behind a "Data sources"
  link next to the ECB footnote and in the licences screen, not under
  every list (`ACCT-046`).
- **Bank data footnote** (decided by the owner, 2026-11-29: "ok, but make it
  relatively non-obstructive like a * and a footer note"): the ECB's notice
  that its data is free is shown with the search results as an asterisk and
  a footnote, not as a banner or a dialog (`ACCT-046`).
- **Bank icons** (decided by the human, 2026-11-27, issue #30): hand-picked
  logos for the banks people use most, with monograms for every other bank
  (`ACCT-048`). First recorded as a logo pack bundled in the app; superseded
  the same day by the next decision, which moves the logos to the directory
  service. Bank logos are trademarks of their owners, used only to identify
  the bank; the service's logo notice says so.
- **The directory is a service** (decided by the human, 2026-11-27, issue
  #30): the app gets the bank list and logos from an OwnFolio-operated
  service on AWS (`ownfolio-bank-directory`) instead of bundling them. The
  privacy design (two-letter static shards, opt-in, logos saved into the
  ledger) is ADR 0009.

- **Open questions 3 to 11** (decided by the human, 2026-11-27, issue #30:
  "go with recommendations"): the user picks the owners, equal weights by
  default (`ACCT-005`); the IBAN is optional, masked and personal data
  (`ACCT-007`, `ACCT-060`, `ACCT-061`); the opening balance is its own kind
  (`ACCT-021`, `ACCT-025`); closing needs a zero balance (`ACCT-008`);
  transfers between currencies come later (`ACCT-024`); booking date only
  (`ACCT-020`); interest records gross, tax withheld and net like `EQ-004`
  (`ACCT-020`); account names are personal data in MCP output (`ACCT-061`);
  the household country stays on the device (`ACCT-041`, `ACCT-045`).

- **No future opening dates** (decided by the owner, 2026-11-29, issue #30):
  an account cannot be opened on a date after today. The add flow refuses
  it at the field and its date picker stops at today (`ACCT-051`).

## Open questions

- Questions 1 to 11 are decided above or moved to the bank directory
  service's spec.

12. **How Premium is unlocked**: decided 2026-11-27 by the owner, (c)
    anonymous tokens (`ACCT-038`, ADR 0010). The token issuer, purchase
    checks and token verification are designed in the bank directory
    service's repository.