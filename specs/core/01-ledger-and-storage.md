# 01 · Ledger and storage

**Status:** draft · **ADRs:** 0002

## Model

The ledger is an **append-only journal of events**. Each device writes only to
its own journal file. The current state (accounts, holdings, balances) is a
*projection* computed by replaying all events in a deterministic order. A local
SQLite database (drift) caches that projection for fast queries and can be
deleted at any time.

```
<ledger folder>/
  ownfolio.json                 # ledger manifest: format version, ledger id
  journal/<device-id>.jsonl      # one file per device, append-only
  attachments/                   # optional, content-addressed (sha256)
```

## Rules

- **LEDGER-001** The journal is the only source of truth. Nothing that is not
  in the journal may affect any figure shown to the user.
- **LEDGER-002** Each line of a journal file is one event that validates
  against `schemas/journal-event.schema.json`.
- **LEDGER-003** A device only ever appends to its own journal file. It never
  rewrites or deletes lines, in its own file or in another device's file.
  Corrections are new events (`*.amended`, `*.voided`) that refer to the
  original event ID.
- **LEDGER-004** Replay is deterministic: the same set of events produces the
  same projection regardless of the order in which files are read. Events are
  ordered by (`hlc`, `deviceId`, `seq`), where `hlc` is a hybrid logical clock
  timestamp.
- **LEDGER-005** The projection database can be deleted and rebuilt from the
  journal with an identical result. A test asserts this.
- **LEDGER-006** v1 storage is a folder the user picks. Syncing that folder
  (Dropbox, Google Drive, OneDrive or iCloud Drive desktop clients, iOS Files,
  Android Storage Access Framework) is the user's sync client's job, not
  OwnFolio's.
- **LEDGER-007** The reader tolerates a partially written last line (for
  example during a sync) by ignoring it until it is complete, and never
  crashes on it.
- **LEDGER-008** The manifest carries a `formatVersion`. A reader refuses to
  write to a ledger with a newer major version than it understands, and says
  so to the user.
- **LEDGER-009** Optional at-rest encryption, if enabled, encrypts journal
  lines with a key derived from a user passphrase. The format must stay
  documented so that the user can decrypt without OwnFolio. (Details are an
  open question.)

## Out of scope for v1

- Direct cloud API adapters (Google Drive API, Microsoft Graph). Possible later
  as optional modules. They require the project to register and maintain OAuth
  clients. iCloud Drive has no supported API outside Apple platforms.

## Open questions

- Encryption: which KDF and cipher (for example Argon2id + XChaCha20-Poly1305),
  and per-line or per-file?
- Conflict semantics when two devices amend the same event offline: last
  `hlc` wins, or surface both to the user?
- Journal compaction / snapshots once files get large.
