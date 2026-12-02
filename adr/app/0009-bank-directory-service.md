# 0009 · The bank directory is an OwnFolio-operated service

**Status:** proposed · **Date:** 2026-11-27 · **Spec:** `12-accounts.md` · **Issue:** #30

## Context

When a user adds a bank account, they type the bank's name and pick it from
suggestions that show the bank's logo (`ACCT-040` to `ACCT-049`). The list
holds a few thousand EU credit institutions and the logos of the banks
people use most. The list changes: banks merge, rename and close.

The project owner decided that the app should get this list from a service
instead of bundling it, so the app stays small and the list can be updated
without an app release. The service runs on AWS, preferably within free tier,
in its own repository (`ownfolio-bank-directory`) built with the same factory.

This is the first OwnFolio-operated server. `CORE-001` forbids any such server
receiving ledger data, and `CORE-005` makes every network access opt-in,
visible and free of holdings and balances. A naive design, one search request
per keystroke, would still tell the operator which bank a household is
looking up, from which IP address, and when: not ledger data, but close to it.

## Decision

- **Static shards, not a search API.** The service publishes the directory as
  static JSON files, one per two-letter prefix (`/v1/shards/sp.json` holds
  every bank with a name, alias or BIC word starting with "sp"), with small
  logos inline. The app downloads the shard for the first two letters of the
  first word typed and filters and ranks it on the device (`ACCT-041`,
  `ACCT-045`). The operator learns at most two letters per search, never the
  bank picked.
- **No identifiers.** Requests carry no cookies, tokens, account or device
  identifiers, query strings or household country, and a generic User-Agent.
  The service has no user accounts.
- **No query logs.** The service does not log request paths or IP addresses
  (CDN access logs off), and says so in its spec.
- **Opt-in and graceful offline.** Online search is opt-in per device with a
  one-line notice of what is sent (`ACCT-042`). Declined, offline or failing,
  the user types the bank name and gets a monogram (`ACCT-043`).
- **Logos are saved into the ledger.** When the user confirms a bank, its logo
  is written to the ledger's `attachments/` folder and referenced by hash
  (`ACCT-048`). Accounts never fetch their icon again, so the ledger shows
  correctly offline and on every device, and `UI-003` keeps a single, narrow
  exception.
- **Hosting.** The backend chooses its own AWS design in its ADRs; the static
  design fits S3 behind CloudFront with no per-request compute. The base URL
  is a build setting, so anyone can host the published files themselves.

## Alternatives considered

- **Bundle the directory in the app** (the first draft of `12-accounts.md`):
  no network at all, but the list goes stale between releases and adds about
  1 MB plus logos. Rejected by the owner in favour of the service.
- **A search API (Lambda and DynamoDB, one request per keystroke)**: simplest
  ranking on the server, but the operator sees every query. Rejected for
  privacy. It also costs more and needs rate limiting.
- **Download the whole directory once**: the most private, but several MB on
  first use for one search. It can still be offered later as an "offline
  copy" option on top of the shards.

## Consequences

- The project now operates a public endpoint: it needs uptime, cost alarms
  and a security review of its own (backend repository).
- The shard format is a contract between two repositories. Its schema and the
  normalization fixture live in the backend repository and are copied, with
  their source commit, into `factory/fixtures/bank-directory/` here.
- The app gains its first network dependency (`http`, BSD-3-Clause).
