# 0006 · Import plugins run as separate processes

**Status:** accepted · **Date:** 2026-11-26 · **Spec:** `08-import-plugins.md`

## Context

Getting data in is the main source of friction: users download statements and
exports from brokers, banks and P2P platforms. Plugins that parse these files,
or watch a download folder on desktop, remove most manual work. Some plugins
may be paid or closed source, and third parties should be able to write them.

If a plugin were loaded *into* the AGPL app (as a Dart package compiled in, or
a dynamically loaded library), it would arguably be a derivative work and have
to be AGPL too. That blocks closed plugins from anyone but the owner.

## Decision

- An import plugin is a **separate executable** (any language). The app
  launches it, or the user runs it, and they talk only through files or
  stdin/stdout using the documented **import batch** format
  (`schemas/import-batch.schema.json`, Apache-2.0).
- A plugin **proposes** events. It never writes to the journal. The app shows
  the proposed events, the user reviews and accepts them, and only then does
  the app append them (`IMPORT-003`).
- Plugins are **desktop-first** (macOS, Windows, Linux). On mobile, the same
  format is accepted as a file the user opens or shares into the app.
- Built-in parsers that ship with the app are AGPL like the app. They use the
  same batch format internally, so built-in and external plugins are tested
  the same way.

## Consequences

- Closed-source and paid plugins are possible, by the owner and by third
  parties, because the boundary is a documented data format and an "arm's
  length" process boundary. *Not legal advice: have a lawyer confirm this
  reading of the AGPL before selling plugins.*
- A plugin cannot corrupt the ledger; the worst case is a bad batch the user
  rejects.
- Mobile cannot run external plugins; it relies on imported batch files.
- Plugins that scrape bank or broker websites may break those sites' terms.
  The project only ships file parsers. Live bank connections (PSD2 / open
  banking aggregators) are out of scope (`CORE` non-goals).
