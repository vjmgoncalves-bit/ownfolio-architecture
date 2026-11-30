# 0003 · The MCP server is a separate Dart CLI

**Status:** accepted · **Date:** 2026-11-26

## Context

The kit described "built-in MCP" inside a PWA. A browser tab cannot be an MCP
server for a desktop LLM client, and mobile apps cannot be launched as stdio
processes by one either.

## Decision

`apps/ownfolio_mcp` is a standalone Dart command-line program using the stdio
MCP transport. It depends on `ownfolio_core` (and later the journal package),
opens the ledger folder read-only, and applies the redaction level the user
starts it with (`specs/07-llm-interface.md`). It can be compiled to a native
executable with `dart compile exe`.

## Consequences

- One implementation of the maths for both the app and the LLM.
- Mobile-only users need a desktop to use the MCP server against their synced
  folder.
- The choice of Dart MCP library (community package vs. hand-written JSON-RPC)
  is left to the work order that implements it.
