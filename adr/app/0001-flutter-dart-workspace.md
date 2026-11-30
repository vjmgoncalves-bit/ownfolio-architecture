# 0001 · Flutter app in a Dart pub workspace

**Status:** accepted · **Date:** 2026-11-26

## Context

The starter kit assumed an npm/PWA stack. The project owner requires Flutter.
Local-first storage, file pickers on synced folders and a desktop-hosted MCP
server all work better natively than in a browser.

## Decision

- One repository, organised as a **Dart pub workspace** (`workspace:` in the
  root `pubspec.yaml`) with **melos** for scripts.
- `packages/ownfolio_core`: pure Dart (no Flutter), holding domain model and
  financial maths. Later packages (journal I/O, drift projection) are added by
  work orders.
- `apps/ownfolio_app`: the Flutter app for Android, iOS, macOS, Windows,
  Linux and (secondary) web.
- `apps/ownfolio_mcp`: a pure Dart CLI.

## Consequences

- Domain code is testable with plain `dart test`, fast enough for agents to run
  on every change.
- Flutter web is supported but second-class: no filesystem folder picking in
  all browsers, larger download, canvas rendering.
- The Dart SDK used by CI is pinned through the Flutter version in
  `.github/workflows/ci.yaml`.
