# Specs

Normative rules for OwnFolio, one section per domain. Each rule has a stable
ID (`AREA-NNN`) and is written as `- **AREA-NNN** text`. IDs are unique
across the whole repository, never reused or renumbered. A rule that is
withdrawn stays in its file, marked `(withdrawn)`.

Every spec has a **Status** (`draft`, `accepted`) and a list of **Open
questions**. An open question means *do not guess*.

File names keep the numbers they had in the product repositories, because
each product repository keeps an unchanged copy of its specs in its
`factory/specs/` (see [`../mirrors/`](../mirrors/)). Paths that a spec
mentions, such as `fixtures/…` or `schemas/…`, are relative to that copy.

| Section | File | Area | Status | Built in |
| :--- | :--- | :--- | :--- | :--- |
| Core | [core/00-manifest.md](core/00-manifest.md) | `CORE` | accepted | app |
| Core | [core/01-ledger-and-storage.md](core/01-ledger-and-storage.md) | `LEDGER` | draft | app |
| Core | [core/02-money.md](core/02-money.md) | `MONEY` | accepted | app |
| Household | [household/09-household.md](household/09-household.md) | `HH` | draft | app |
| Accounts | [accounts/12-accounts.md](accounts/12-accounts.md) | `ACCT` | draft | app |
| Securities | [securities/03-equities.md](securities/03-equities.md) | `EQ` | draft | app |
| Securities | [securities/06-bonds.md](securities/06-bonds.md) | `BOND` | draft | app |
| P2P lending | [p2p/05-p2p-lending.md](p2p/05-p2p-lending.md) | `P2P` | draft | app |
| Real estate | [real-estate/04-mortgage-real-estate.md](real-estate/04-mortgage-real-estate.md) | `MORT` | draft | app |
| Tax system | [tax/README.md](tax/README.md) | none yet | | |
| App-wide | [app/07-llm-interface.md](app/07-llm-interface.md) | `LLM` | draft | app |
| App-wide | [app/08-import-plugins.md](app/08-import-plugins.md) | `IMPORT` | draft | app |
| App-wide | [app/10-visual-identity.md](app/10-visual-identity.md) | `UI` | draft | app |
| App-wide | [app/11-localization.md](app/11-localization.md) | `L10N` | draft | app |
| App-wide | [app/13-web-hosting.md](app/13-web-hosting.md) | `WEB` | draft | app |
| Bank directory service | [services/bank-directory/00-service.md](services/bank-directory/00-service.md) | `SVC` | draft | bank directory |
| Bank directory service | [services/bank-directory/01-directory-data.md](services/bank-directory/01-directory-data.md) | `DIR` | draft | bank directory |
| Bank directory service | [services/bank-directory/02-shards.md](services/bank-directory/02-shards.md) | `SHARD` | draft | bank directory |
| Bank directory service | [services/bank-directory/03-logos.md](services/bank-directory/03-logos.md) | `LOGO` | draft | bank directory |
| Bank directory service | [services/bank-directory/04-hosting-and-operations.md](services/bank-directory/04-hosting-and-operations.md) | `OPS` | draft | bank directory |
| Bank directory service | [services/bank-directory/05-premium-tokens.md](services/bank-directory/05-premium-tokens.md) | `TOK` | draft | bank directory |

A new spec in the app takes the next free number (`13-…`); a new bank
directory spec takes `06-…`. A new domain section gets a folder here and a
line in [`../mirrors/`](../mirrors/).
