# Schemas

Machine-readable contracts, licensed **Apache-2.0** (each folder's
`LICENSE`), unlike the AGPL app, so anyone, including advisors, fintechs and
authors of closed-source import plugins, may read and write OwnFolio files
(app ADR [0007](../adr/app/0007-licensing-and-business-model.md)).

| File | What | Copied to |
| :--- | :--- | :--- |
| `app/journal-event.schema.json` | One line of a ledger journal file (`LEDGER`). | app `factory/schemas/` |
| `app/import-batch.schema.json` | What an import plugin hands to the app (app ADR 0006). | app |
| `app/events/household.schema.json` | Household and member event payloads (`HH`). | app |
| `app/events/account.schema.json` | Account, transaction and transfer event payloads (`ACCT`). | app |
| `app/mcp/` | MCP tool input and output schemas (`LLM`). | app |
| `bank-directory/shard.schema.json`, `manifest.schema.json` | The published bank directory contract (`SHARD`). The app reads these. | service `factory/schemas/` |
| `bank-directory/sources-manifest.schema.json` | Register files a build used (`DIR-008`); not published. | service |
| `bank-directory/overlay.schema.json` | Curated names, aliases and logo flags (`DIR-005`); not published. | service |
| `bank-directory/logo-sources.schema.json` | Where each logo master came from (`LOGO-002`); not published. | service |

The golden fixture format (`fixture.schema.json`) is test tooling and stays
in each product repository.
