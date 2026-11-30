# 0002 · An append-only event journal is the canonical store

**Status:** accepted · **Date:** 2026-11-26

## Context

Users want their data in their own cloud storage. Syncing a live SQLite file
through Dropbox/Drive/OneDrive/iCloud is a well-known way to corrupt it (WAL
and journal side files, partial uploads, last-writer-wins on concurrent edits
from two devices). The kit's "every backend serialises to the same schema"
invariant also had nothing concrete to test.

## Decision

- Canonical data is JSON Lines event files, one per device, append-only
  (`specs/01-ledger-and-storage.md`).
- A local SQLite database (drift; on web via sqlite3 WASM) holds a projection
  rebuilt from the journal. It never leaves the device and is never synced.
- v1 has no cloud API adapters. The user picks a folder that their own sync
  client already syncs.

## Consequences

- Sync conflicts become merges of independent append-only files, which are
  deterministic.
- Portability is testable: rebuild the projection from the journal and compare.
- Files grow over time; compaction/snapshots are an open question.
- Google Drive / OneDrive API adapters, if ever added, need OAuth clients the
  project must register and maintain. iCloud Drive is reachable only through
  Apple platforms' file providers.
