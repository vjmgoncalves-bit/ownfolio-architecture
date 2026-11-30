# 08 · Import plugins

**Status:** draft · **ADRs:** 0006, 0007

## Model

```
broker / bank / P2P export  ──▶  plugin (separate process)  ──▶  import batch (JSON)
                                                                     │
                                         user reviews in the app ◀───┘
                                                     │ accept
                                                     ▼
                                            journal events appended
```

## Rules

- **IMPORT-001** A plugin communicates with the app only through import
  batches that validate against `schemas/import-batch.schema.json`, passed as
  a file or over stdout. The app never loads plugin code into its own process.
- **IMPORT-002** A batch identifies the plugin (id, version), the source file
  by SHA-256 hash, and contains proposed events in the journal payload format.
- **IMPORT-003** Nothing from a batch reaches the journal until the user has
  reviewed and accepted it in the app. Accepted events record the batch id
  and source hash so their origin can be traced.
- **IMPORT-004** Importing the same source file twice does not duplicate
  data: the app detects a batch whose source hash, or whose events'
  `externalId`s, were already imported, and shows only what is new.
- **IMPORT-005** A plugin receives only the source files the user selected
  (or the folder the user configured for watching). It is never given the
  ledger folder.
- **IMPORT-006** A plugin must not make network calls with the contents of
  source files. Plugins shipped or listed by the project declare their
  network use, and the app shows it to the user before running them.

## Open questions

- How does the app discover and launch plugins on each desktop OS, and how are
  they signed or verified?
- Can a plugin be sandboxed (macOS App Sandbox, Windows AppContainer) while
  still reading the user's download folder?
- Plugin distribution for paid plugins: a store inside the app, or separate
  downloads with a licence key?
- Which formats come first (for example a broker CSV, a P2P platform account
  statement, a bank OFX/CAMT.053 file)?
